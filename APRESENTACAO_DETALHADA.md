# 📱 Poker Dice - Documentação Detalhada do Projeto

## 🎯 Visão Geral da Arquitetura

Este projeto Android implementa um jogo de **Poker Dice** multiplayer usando **Kotlin**, **Jetpack Compose**, e **Coroutines** para programação assíncrona. A arquitetura segue o padrão **MVVM (Model-View-ViewModel)** com separação clara de responsabilidades.

---

## 🏗️ Estrutura do Projeto

```
app/src/main/java/com/pdm/pokerdice/
├── domain/           # Modelos de dados e regras de negócio
│   ├── user/        # User, Token, AuthInfo, etc.
│   ├── lobby/       # Lobby, LobbySettings, LobbyEvent
│   └── game/        # Game, Round, Turn, Dice, Hand
├── service/         # Camada de serviços (HTTP)
│   ├── HttpLobbyService.kt
│   ├── HttpGameService.kt
│   └── HttpUserAuthService.kt
├── lobbies/         # Tela de listagem de lobbies
├── lobby/           # Tela de lobby individual
├── game/            # Tela do jogo
├── login/           # Tela de login
└── signUp/          # Tela de registo
```

---

## 🔑 ViewModels - Análise Detalhada

### 1️⃣ **LoginScreenViewModel**

**Responsabilidade:** Gerir o processo de autenticação de utilizadores.

#### Estados:
```kotlin
interface LoginScreenState {
    object Idle : LoginScreenState
    data class LoginInProgress(val tentativeCredentials: UserCredentials) : LoginScreenState
    data class LoginSuccess(val authInfo: AuthInfo) : LoginScreenState
    data class LoginError(val errorMessage: String) : LoginScreenState
}
```

#### Uso de Coroutines:
```kotlin
fun login(credentials: UserCredentials) {
    viewModelScope.launch {  // ⭐ Coroutine no escopo do ViewModel
        currentState = LoginScreenState.LoginInProgress(credentials)
        currentState = when (val result = loginUseCase(credentials, service, authRepo)) {
            is Either.Failure -> LoginScreenState.LoginError("Login failed: ${result.value}")
            is Either.Success -> LoginScreenState.LoginSuccess(result.value)
        }
    }
}
```

**Pontos-chave:**
- ✅ `viewModelScope.launch`: Garante cancelamento automático quando o ViewModel é destruído
- ✅ `Either` monad pattern para gestão de erros (Success/Failure)
- ✅ Estados imutáveis para segurança em UI reativa

---

### 2️⃣ **LobbiesViewModel**

**Responsabilidade:** Listar lobbies disponíveis e permitir que o utilizador se junte a um.

#### Estados:
```kotlin
sealed interface LobbiesScreenState {
    data object Loading : LobbiesScreenState
    data class ViewLobbies(val lobbies: List<Lobby>) : LobbiesScreenState
    data class JoinLobby(val lobby: Lobby, val user: UserExternalInfo) : LobbiesScreenState
    data class Error(val message: String, val lastState: LobbiesScreenState?) : LobbiesScreenState
}
```

#### Uso de Coroutines e Flow:
```kotlin
private val _state = MutableStateFlow<LobbiesScreenState>(LobbiesScreenState.Loading)
val state: StateFlow<LobbiesScreenState> = _state.asStateFlow()

init {
    viewModelScope.launch {  // ⭐ Collect flow no init
        service.lobbies
            .distinctUntilChanged()  // ⭐ Evita emissões duplicadas
            .collect { lobbies ->
                _state.value = LobbiesScreenState.ViewLobbies(lobbies)
            }
    }
}
```

**Pontos-chave:**
- ✅ `StateFlow`: Estado reativo que a UI observa
- ✅ `distinctUntilChanged()`: Otimização para evitar recomposições desnecessárias
- ✅ Flow infinito de lobbies (polling a cada 2s no serviço)

#### Join Lobby com Error Handling:
```kotlin
fun joinLobby(lobbyId: Int) {
    viewModelScope.launch {
        val user = service.getLoggedUser() ?: run {
            _state.value = LobbiesScreenState.Error("User not logged in", _state.value)
            return@launch  // ⭐ Early return em coroutines
        }
        when (val lobby = service.joinLobby(user, lobbyId)) {
            is Either.Success -> {
                _state.value = LobbiesScreenState.JoinLobby(lobby.value, user)
            }
            is Either.Failure -> {
                _state.value = LobbiesScreenState.Error(
                    "Failed to join lobby: ${lobby.value}",
                    _state.value
                )
            }
        }
    }
}
```

---

### 3️⃣ **LobbyViewModel** ⭐ (Mais Complexo)

**Responsabilidade:** Gerir lobby individual, countdown, eventos SSE, polling, e criação de jogos.

#### Estados Múltiplos:
```kotlin
// Estado de saída
private val _leaveLobbyState = MutableStateFlow<LeaveLobbyState>(LeaveLobbyState.Idle)
val leaveLobbyState = _leaveLobbyState.asStateFlow()

// Estado de criação de jogo
private val _createGameState = MutableStateFlow<CreateGameState>(CreateGameState.Idle)
val createGameState = _createGameState.asStateFlow()

// Countdown timer
private val _countdown = MutableStateFlow<LobbyCountdown?>(null)
val countdown = _countdown.asStateFlow()

// Notificação de jogo iniciado
private val _gameStarted = MutableStateFlow<Pair<Int, Int>?>(null)  // (lobbyId, gameId)
val gameStarted = _gameStarted.asStateFlow()

// Lobby atualizado
private val _lobbyUpdated = MutableStateFlow<Lobby?>(null)
val lobbyUpdated = _lobbyUpdated.asStateFlow()
```

#### Jobs para Gestão de Coroutines:
```kotlin
private var countdownJob: Job? = null
private var monitoringJob: Job? = null
private var pollingJob: Job? = null
```

**Por que Jobs separados?**
- Permitem cancelamento individual de tarefas assíncronas
- Evitam memory leaks e trabalho desnecessário

#### 🔴 SSE (Server-Sent Events) Monitoring:
```kotlin
fun startMonitoringLobby(lobbyId: Int) {
    monitoringJob?.cancel()  // ⭐ Cancela job anterior
    monitoringJob = viewModelScope.launch {
        try {
            lobbyService.monitorLobbyEvents(lobbyId).collect { event ->  // ⭐ Flow infinito
                when (event) {
                    is LobbyEvent.CountdownStarted -> {
                        handleCountdownStarted(event.countdown)
                    }
                    is LobbyEvent.GameStarted -> {
                        _gameStarted.value = event.lobbyId to event.gameId
                        stopCountdown()
                    }
                    is LobbyEvent.LobbyUpdated -> {
                        _lobbyUpdated.value = event.lobby
                    }
                    is LobbyEvent.ConnectionLost -> {
                        stopCountdown()
                    }
                }
            }
        } catch (e: Exception) {
            e.printStackTrace()
            stopCountdown()
        }
    }
    startPollingLobby(lobbyId)  // ⭐ Fallback com polling
}
```

#### 🔴 Polling como Fallback:
```kotlin
private fun startPollingLobby(lobbyId: Int) {
    pollingJob?.cancel()
    pollingJob = viewModelScope.launch {
        while (true) {  // ⭐ Loop infinito
            try {
                delay(2000)  // ⭐ Suspende coroutine por 2s
                when (val result = lobbyService.getLobby(lobbyId)) {
                    is Either.Success -> {
                        _lobbyUpdated.value = result.value
                    }
                    is Either.Failure -> { /* Ignora erro */ }
                }
            } catch (e: Exception) {
                e.printStackTrace()
            }
        }
    }
}
```

**Por que polling + SSE?**
- SSE pode falhar (timeout, network issues)
- Polling garante que a UI nunca fica desatualizada

#### 🔴 Countdown Timer Local:
```kotlin
private fun handleCountdownStarted(countdown: LobbyCountdown) {
    val initialUpdate = countdown.updateRemaining()
    _countdown.value = initialUpdate

    countdownJob?.cancel()
    countdownJob = viewModelScope.launch {
        while (true) {
            delay(100)  // ⭐ Atualiza a cada 100ms para precisão
            val current = _countdown.value ?: break
            val updated = current.updateRemaining()  // Recalcula baseado no tempo atual
            _countdown.value = updated

            if (updated.isExpired) {
                _countdown.value = null
                break  // ⭐ Sai do loop quando expira
            }
        }
    }
}
```

**Por que countdown local?**
- UX suave: UI atualiza a cada 100ms em vez de esperar eventos do servidor
- Preciso: Recalcula baseado em `expiresAt` absoluto, não relativo

#### Limpeza de Recursos:
```kotlin
fun stopMonitoring() {
    monitoringJob?.cancel()
    pollingJob?.cancel()
    stopCountdown()
}

override fun onCleared() {
    super.onCleared()
    stopMonitoring()  // ⭐ Sempre limpa quando ViewModel é destruído
}
```

---

### 4️⃣ **GameViewModel** ⭐⭐ (Mais Complexo do Projeto)

**Responsabilidade:** Gerir toda a lógica do jogo - rounds, turns, dice rolling, ante, etc.

#### Estados Complexos:
```kotlin
sealed class GameScreenState {
    object Loading : GameScreenState()
    
    data class SettingAnte(
        val game: Game,
        val isMyTurn: Boolean
    ) : GameScreenState()
    
    data class Playing(
        val game: Game,
        val myUserId: Int,
        val isMyTurn: Boolean,
        val currentRollCount: Int,
        val heldDiceIndexes: Set<Int>,        // ⭐ Dados selecionados
        val rolledDice: List<Dice> = emptyList(),  // ⭐ Dados efêmeros
        val currentHandRank: HandRank? = null,
        val isRolling: Boolean = false,
        val opponentDice: List<Dice> = emptyList(),
        val opponentHandRank: HandRank? = null
    ) : GameScreenState()
    
    data class MatchEnded(
        val winnerName: String,
        val finalScore: Int
    ) : GameScreenState()
    
    data class Error(val message: String) : GameScreenState()
}
```

#### Variáveis de Controlo:
```kotlin
var screenState by mutableStateOf<GameScreenState>(GameScreenState.Loading)
    private set
var lastWinnerNotification by mutableStateOf<String?>(null)
    private set
private var currentGame: Game? = null
private var myUserId: Int = -1
private var monitoringJob: Job? = null
private var isTransactionInProgress = false  // ⭐ Evita race conditions
private var lastObservedRoundNumber = 0      // ⭐ Detecção de mudança de round
```

#### 🔴 Polling do Jogo:
```kotlin
fun initialize(gameId: Int) {
    viewModelScope.launch {
        val authInfo = authRepo.getAuthInfo()
        if (authInfo == null) {
            screenState = GameScreenState.Error("User not logged in")
            return@launch
        }
        myUserId = authInfo.userId
        startMonitoring(gameId)
    }
}

private fun startMonitoring(gameId: Int) {
    monitoringJob?.cancel()
    monitoringJob = viewModelScope.launch {
        service.monitorGame(gameId)  // ⭐ Inicia polling no serviço
        service.currentGame.collect { game ->  // ⭐ Observa StateFlow
            if (game != null && !isTransactionInProgress) {
                detectRoundWinner(game)
                currentGame = game
                updateScreenState(game)
            }
        }
    }
}
```

**Por que `isTransactionInProgress`?**
- Evita atualizações de estado enquanto uma ação está a decorrer (ex: roll dice)
- Previne "flashing" na UI devido a atualizações intermédias

#### 🔴 Detecção de Vencedor de Round:
```kotlin
private fun detectRoundWinner(newGame: Game) {
    val newRound = newGame.currentRound ?: return
    val currentRoundNum = newRound.number

    if (lastObservedRoundNumber in 1..<currentRoundNum) {  // ⭐ Round mudou
        val previousPlayers = currentGame?.players ?: emptyList()
        val winners = newGame.players.filter { p ->
            val prev = previousPlayers.find { it.id == p.id }
            p.moneyWon > (prev?.moneyWon ?: 0)  // ⭐ Dinheiro aumentou
        }

        if (winners.isNotEmpty()) {
            lastWinnerNotification = "Round $lastObservedRoundNumber Winner: ${winners.joinToString { it.name }}"
            viewModelScope.launch {
                delay(5000)  // ⭐ Mostra notificação por 5s
                lastWinnerNotification = null
            }
        }
    }
    lastObservedRoundNumber = currentRoundNum
}
```

#### 🔴 Roll Dice com Optimistic Update:
```kotlin
fun rollDice() {
    val game = currentGame ?: return
    val state = screenState as? GameScreenState.Playing ?: return
    if (!state.isMyTurn) return

    viewModelScope.launch {
        isTransactionInProgress = true
        screenState = state.copy(isRolling = true)  // ⭐ Mostra animação

        val result = service.rollDice(game.id)  // ⭐ Chama API

        delay(500)  // ⭐ Pausa para animação

        if (result is Either.Success) {
            val newDice = result.value.map { faceStr ->
                Dice(parseFace(faceStr))
            }

            // ⭐ Atualização otimista local (não espera pelo polling)
            val currentRound = game.currentRound!!
            val newTurn = currentRound.turn.copy(rollsRemaining = currentRound.turn.rollsRemaining - 1)
            val newRound = currentRound.copy(turn = newTurn)
            val newGame = game.copy(currentRound = newRound)
            currentGame = newGame

            val newState = screenState as? GameScreenState.Playing
            if (newState != null) {
                screenState = newState.copy(
                    game = newGame,
                    rolledDice = newDice,
                    currentRollCount = 3 - newTurn.rollsRemaining,
                    isRolling = false
                )
            }
        }
        isTransactionInProgress = false
    }
}
```

**Por que Optimistic Update?**
- Resposta imediata na UI (UX melhorada)
- Polling sincroniza com servidor posteriormente

#### 🔴 Hold Dice (Travar Dados):
```kotlin
fun holdDice() {
    val game = currentGame ?: return
    val state = screenState as? GameScreenState.Playing ?: return
    if (!state.isMyTurn || state.heldDiceIndexes.isEmpty()) return

    viewModelScope.launch {
        isTransactionInProgress = true

        // 1. Obter dados selecionados
        val heldDiceList = state.rolledDice.filterIndexed { index, _ -> 
            index in state.heldDiceIndexes 
        }
        val heldFacesStr = heldDiceList.map { faceToCharString(it.face) }

        // 2. Enviar para backend
        val result = service.updateTurn(game.id, heldFacesStr)

        if (result is Either.Success) {
            // 3. Atualizar estado local (travar dados)
            val currentRound = game.currentRound!!
            val newLocked = currentRound.turn.currentDice + heldDiceList
            val newTurn = currentRound.turn.copy(currentDice = newLocked)
            val newRound = currentRound.copy(turn = newTurn)
            val newGame = game.copy(currentRound = newRound)
            currentGame = newGame

            // 4. Remover dados travados dos rolados
            val remainingRolled = state.rolledDice.filterIndexed { index, _ -> 
                index !in state.heldDiceIndexes 
            }

            // 5. Atualizar UI
            screenState = state.copy(
                game = newGame,
                rolledDice = remainingRolled,
                heldDiceIndexes = emptySet()
            )
        }
        isTransactionInProgress = false
    }
}
```

#### Toggle Hold Die (UI Interativa):
```kotlin
fun toggleHoldDie(index: Int) {
    val currentState = screenState as? GameScreenState.Playing ?: return
    if (!currentState.isMyTurn) return

    val currentHolds = currentState.heldDiceIndexes.toMutableSet()
    if (currentHolds.contains(index)) {
        currentHolds.remove(index)
    } else {
        currentHolds.add(index)
    }

    screenState = currentState.copy(heldDiceIndexes = currentHolds)
    // ⭐ Sem chamada de API - apenas estado local para UI reativa
}
```

---

## 🌐 Camada de Serviços - HTTP com Coroutines

### **HttpLobbyService**

#### Flow de Lobbies (Polling):
```kotlin
override val lobbies: Flow<List<Lobby>> = flow {
    while (true) {  // ⭐ Loop infinito
        try {
            val token = getToken()
            if (token != null) {
                val response = client.get("api/lobbies") {
                    header("Authorization", "Bearer $token")
                }.body<LobbiesListDto>()

                val list = (response.lobbies ?: emptyList())
                    .filterNotNull()
                    .mapNotNull { it.toDomain() }
                emit(list)  // ⭐ Emite nova lista
            } else {
                emit(emptyList())
            }
        } catch (e: Exception) {
            emit(emptyList())
        }
        delay(2000)  // ⭐ Polling a cada 2s
    }
}
```

#### SSE (Server-Sent Events):
```kotlin
override suspend fun monitorLobbyEvents(lobbyId: Int): Flow<LobbyEvent> = flow {
    val token = getToken() ?: run {
        emit(LobbyEvent.ConnectionLost)
        return@flow
    }
    try {
        client.sse(  // ⭐ Ktor SSE plugin
            urlString = "api/lobbies/$lobbyId/listen",
            request = {
                header("Authorization", "Bearer $token")
            }
        ) {
            incoming.collect { serverSentEvent ->  // ⭐ Flow de eventos
                val eventType = serverSentEvent.event ?: "unknown"
                val data = serverSentEvent.data ?: return@collect

                when (eventType) {
                    "countdown-started" -> {
                        val dto = gson.fromJson(data, CountdownStartedDto::class.java)
                        emit(LobbyEvent.CountdownStarted(dto.toDomain()))
                    }
                    "game-started" -> {
                        val dto = gson.fromJson(data, GameStartedDto::class.java)
                        emit(LobbyEvent.GameStarted(dto.lobbyId, dto.gameId))
                    }
                    "lobby-updated" -> {
                        val dto = gson.fromJson(data, LobbyDto::class.java)
                        emit(LobbyEvent.LobbyUpdated(dto.toDomain()))
                    }
                }
            }
        }
    } catch (e: Exception) {
        emit(LobbyEvent.ConnectionLost)
    }
}
```

**Tecnologias:**
- ✅ **Ktor Client**: Cliente HTTP assíncrono
- ✅ **SSE Plugin**: Para eventos em tempo real
- ✅ **Gson**: Parsing JSON

---

### **HttpGameService**

#### Polling de Jogo:
```kotlin
private val _currentGame = MutableStateFlow<Game?>(null)
override val currentGame: Flow<Game?> = _currentGame.asStateFlow()

private var pollingJob: Job? = null
private val mutex = Mutex()  // ⭐ Sincronização thread-safe

override suspend fun monitorGame(gameId: Int) {
    pollingJob?.cancel()
    pollingJob = scope.launch {
        while (true) {
            try {
                val authInfo = authRepo.getAuthInfo()
                if (authInfo != null) {
                    val gameDto = client.get("api/games/$gameId") {
                        header("Authorization", "Bearer ${authInfo.authToken}")
                    }.body<GameDto>()
                    
                    mutex.withLock {  // ⭐ Lock para evitar race conditions
                        _currentGame.value = gameDto.toDomain(authInfo.userId)
                    }
                }
            } catch (e: Exception) {
                e.printStackTrace()
            }
            delay(1000)  // ⭐ Poll a cada 1s (mais rápido que lobbies)
        }
    }
}
```

**Por que Mutex?**
- `_currentGame` pode ser escrito por polling e lido por outros métodos
- Garante que não há corrupção de dados em concorrência

---

## 🔄 Padrões de Coroutines Usados

### 1. **viewModelScope.launch**
```kotlin
viewModelScope.launch {
    // Coroutine é cancelada automaticamente quando ViewModel é destruído
}
```

### 2. **Flow Infinito**
```kotlin
flow {
    while (true) {
        emit(data)
        delay(interval)
    }
}
```

### 3. **StateFlow para Estado Reativo**
```kotlin
private val _state = MutableStateFlow(initialValue)
val state: StateFlow = _state.asStateFlow()
```

### 4. **Job Management**
```kotlin
private var job: Job? = null

fun start() {
    job?.cancel()  // Cancela anterior
    job = viewModelScope.launch { /* ... */ }
}

fun stop() {
    job?.cancel()
}
```

### 5. **Error Handling com Either**
```kotlin
when (val result = service.doSomething()) {
    is Either.Success -> { /* use result.value */ }
    is Either.Failure -> { /* handle error */ }
}
```

### 6. **Mutex para Thread Safety**
```kotlin
private val mutex = Mutex()

mutex.withLock {
    // Código thread-safe
}
```

### 7. **delay() para Throttling/Debouncing**
```kotlin
delay(500)  // Espera 500ms antes de continuar
```

---

## 🎨 Jetpack Compose + ViewModels

### Observar StateFlow:
```kotlin
@Composable
fun MyScreen(viewModel: MyViewModel) {
    val state by viewModel.state.collectAsState()
    
    when (state) {
        is Loading -> LoadingView()
        is Success -> SuccessView(state.data)
        is Error -> ErrorView(state.message)
    }
}
```

### LaunchedEffect para Side Effects:
```kotlin
LaunchedEffect(lobbyId) {
    viewModel.startMonitoring(lobbyId)
}

DisposableEffect(Unit) {
    onDispose {
        viewModel.stopMonitoring()
    }
}
```

---

## 📊 Fluxo de Dados Completo

### Exemplo: Juntar-se a um Lobby

```
[UI] → Click "Join" 
  ↓
[LobbiesViewModel] → joinLobby(lobbyId)
  ↓
[viewModelScope.launch] → Coroutine inicia
  ↓
[HttpLobbyService] → POST api/lobbies/{id}/join
  ↓
[Ktor Client] → HTTP Request (suspend function)
  ↓
[Backend Response] → LobbyDto
  ↓
[Either.Success/Failure] → Pattern matching
  ↓
[StateFlow Update] → _state.value = JoinLobby(...)
  ↓
[UI Recomposition] → Navegação para LobbyScreen
```

---

## 🚀 Vantagens das Coroutines no Projeto

1. **Código Sequencial para Operações Assíncronas**
   - Sem callbacks aninhados
   - Lê-se como código síncrono

2. **Structured Concurrency**
   - viewModelScope garante cancelamento automático
   - Sem memory leaks

3. **Flow para Streams de Dados**
   - Polling, SSE, updates de estado
   - Backpressure handling

4. **Suspend Functions**
   - Integração natural com Ktor
   - Composable para reutilização

5. **Job Management**
   - Controlo fino de tarefas assíncronas
   - Cancelamento seletivo

---

## 🔧 Tecnologias Utilizadas

- **Kotlin Coroutines**: Programação assíncrona
- **StateFlow/Flow**: Reactive streams
- **Ktor Client**: HTTP + SSE
- **Jetpack Compose**: UI declarativa
- **ViewModels**: Gestão de estado com ciclo de vida
- **Gson**: JSON parsing
- **Either Monad**: Error handling funcional

---

## 💡 Pontos a Destacar na Apresentação

1. **Arquitetura limpa com separação de camadas**
   - Domain, Service, ViewModel, View

2. **Uso extensivo de Coroutines para:**
   - HTTP requests
   - Polling
   - SSE (Server-Sent Events)
   - Timers (countdown)
   - Flow transformations

3. **Gestão de estado complexo:**
   - Múltiplos StateFlows por ViewModel
   - Optimistic updates no GameViewModel
   - Transaction flags para evitar race conditions

4. **Real-time features:**
   - SSE para eventos de lobby
   - Polling como fallback
   - Countdown timer local

5. **Error handling robusto:**
   - Either monad
   - Try-catch em coroutines
   - Estados de erro explícitos

---

## 📝 Possíveis Perguntas

**P: Por que polling se há SSE?**  
**R:** SSE pode falhar (timeout, rede instável). Polling garante que a UI nunca fica desatualizada.

**P: Como evitam race conditions no GameViewModel?**  
**R:** Flag `isTransactionInProgress` + Mutex no serviço de polling.

**P: Por que StateFlow em vez de LiveData?**  
**R:** StateFlow é mais integrado com Coroutines, tem melhor performance, e funciona melhor com Compose.

**P: Como garantem que coroutines não causam memory leaks?**  
**R:** viewModelScope garante cancelamento quando ViewModel é destruído. Jobs são cancelados manualmente em onCleared().

**P: Optimistic updates podem causar inconsistências?**  
**R:** Sim, mas o polling corrige automaticamente. É um trade-off entre UX e consistência.

---

## 🎯 Conclusão

Este projeto demonstra uso **profissional** de:
- ✅ Kotlin Coroutines para programação assíncrona
- ✅ Flows para streams reativos
- ✅ ViewModels com gestão complexa de estado
- ✅ Integração HTTP com Ktor
- ✅ Jetpack Compose para UI moderna
- ✅ Padrões de arquitetura (MVVM, Repository, Either)

**Complexidade:** Média-Alta  
**Qualidade:** Produção-ready com error handling e optimizações  
**Destaques:** GameViewModel e LobbyViewModel com múltiplas coroutines concorrentes

