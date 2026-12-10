# Arquitectura de SA:COOP — Documentación técnica completa

## Índice

1. [Resumen general del proyecto](#1-resumen-general-del-proyecto)
2. [Estructura del repositorio](#2-estructura-del-repositorio)
3. [Proceso de compilación y dependencias](#3-proceso-de-compilación-y-dependencias)
4. [Arquitectura de red](#4-arquitectura-de-red)
5. [Arquitectura del cliente (sa_coop)](#5-arquitectura-del-cliente-sa_coop)
6. [Arquitectura del servidor (sa_coop_server)](#6-arquitectura-del-servidor-sa_coop_server)
7. [Protocolo de red y paquetes](#7-protocolo-de-red-y-paquetes)
8. [Sistema de sincronización](#8-sistema-de-sincronización)
9. [Sistema de hooks e ingeniería inversa del motor de GTA SA](#9-sistema-de-hooks-e-ingeniería-inversa-del-motor-de-gta-sa)
10. [Sistema de comandos de script (SCM / Opcodes)](#10-sistema-de-comandos-de-script-scm--opcodes)
11. [Historia y misiones](#11-historia-y-misiones)
12. [SDK / API de plugins](#12-sdk--api-de-plugins)
13. [GUI y renderizado](#13-gui-y-renderizado)
14. [Archivo de configuración](#14-archivo-de-configuración)
15. [Anexo: Tabla completa de paquetes](#15-anexo-tabla-completa-de-paquetes)
16. [Anexo: Tabla completa de hooks](#16-anexo-tabla-completa-de-hooks)

---

## 1. Resumen general del proyecto

**SA:COOP** (*San Andreas Cooperative*) es un mod multijugador cooperativo para **Grand Theft Auto: San Andreas (1.0 US)** que permite a varios jugadores jugar juntos en un mundo compartido:

- **Completar misiones de la historia** en modo cooperativo (incluyendo los scripts originales `main.scm`).
- **Sincronizar NPCs (peatones), vehículos, proyectiles y pickups** entre todos los jugadores.
- **Utilizar el chat de voz** (Opus + PortAudio + sonido 3D a través de DirectSound / OpenAL / XAudio2).
- **Ampliar la funcionalidad del servidor mediante plugins C/C++** (SDK).
- **Conectar mediante IP directa o a través de la lista maestra de servidores** (Master Server List).

### Características clave

| Parámetro | Valor |
|---|---|
| Versión objetivo del juego | GTA: San Andreas 1.0 US (`gta_sa.exe`) |
| Lenguaje de desarrollo | C++17 |
| Arquitectura objetivo | Win32 (x86) para el cliente; Win32 / Linux (x86/x64) para el servidor |
| Biblioteca de red | RakNet (UDP, protocolo confiable) |
| Framework de enganche (hooking) | Plugin-SDK + Injector |
| Códec de voz | Opus 48 kHz + PortAudio + sonido posicional 3D |
| Interfaz de usuario | Dear ImGui + DirectX 9 |
| Formato del cliente | Biblioteca ASI (`sa_coop.asi`) cargada mediante ASI Loader |
| Formato del servidor | Aplicación de consola (`sa_coop_server.exe` / binario de Linux) |

---

## 2. Estructura del repositorio

```
sa-coop/
├── sa_coop.sln                  # Solución de Visual Studio
├── project.lua                  # Script de generación de proyecto Premake5
├── LICENSE
├── README.md
│
├── client/                      # Código fuente del cliente (sa_coop.asi)
│   ├── src/
│   │   ├── main.cpp             # Punto de entrada DLLMain, inicialización de hooks y del hilo principal
│   │   ├── CCore.h / .cpp       # Núcleo del cliente: ciclo de actualización, renderizado, conexión
│   │   ├── CNetwork.h / .cpp    # Capa de red del cliente (RakPeerInterface, envío/recepción de paquetes)
│   │   ├── CNetworkPlayer.h / .cpp     # Representación de un jugador remoto en el mundo del juego
│   │   ├── CNetworkPed.h / .cpp        # Representación de un NPC remoto
│   │   ├── CNetworkVehicle.h / .cpp    # Representación de un vehículo remoto
│   │   ├── CPlayerManager.h / .cpp     # Almacenamiento y gestión de jugadores remotos
│   │   ├── CPedManager.h / .cpp        # Almacenamiento y gestión de NPCs sincronizados
│   │   ├── CVehicleManager.h / .cpp    # Almacenamiento y gestión de vehículos sincronizados
│   │   ├── CLocalPlayer.h / .cpp       # Lógica del jugador local, detección de cambios
│   │   ├── CPad.h / .cpp               # Emulación de controles (teclas/gamepad) para jugadores remotos
│   │   ├── CChat.h / .cpp              # Chat dentro del juego (ImGui) y registro de mensajes
│   │   ├── CMenu.h / .cpp              # Menú principal / navegador de servidores / ajustes (ImGui)
│   │   ├── CNametag.h / .cpp           # Renderizado de nombres y barras de vida/blindaje sobre los jugadores
│   │   ├── CNetStats.h / .cpp          # Estadísticas de red (ping, pérdida de paquetes, tráfico)
│   │   ├── CVoiceChat.h / .cpp         # Captura de micrófono, codificación Opus, reproducción 3D
│   │   ├── CMasterServer.h / .cpp      # Consulta HTTP a la lista maestra de servidores
│   │   ├── CConfig.h / .cpp            # Lectura/escritura de sa_coop.ini (inih / mINI)
│   │   ├── CScriptCommands.h / .cpp    # Invocación de opcodes de GTA SA desde C++
│   │   ├── CMissionManager.h / .cpp    # Gestión de misiones cooperativas y estados de script
│   │   ├── CDebug.h / .cpp             # Herramientas de depuración en pantalla
│   │   ├── Hooks/                      # Módulos de intercepción de funciones del motor
│   │   │   ├── HookManager.h / .cpp    # Instalación centralizada de todos los hooks
│   │   │   ├── PedHooks.h / .cpp       # Hooks de creación/eliminación/daño/tareas de peatones
│   │   │   ├── VehicleHooks.h / .cpp   # Hooks de vehículos (entrada/salida, explosión, daño)
│   │   │   ├── PlayerHooks.h / .cpp    # Hooks del jugador local (aparecer, morir, armas)
│   │   │   ├── ScriptHooks.h / .cpp    # Hooks de CRunningScript (opcodes, inicio de misiones)
│   │   │   ├── WorldHooks.h / .cpp     # Hooks del mundo (clima, hora, tráfico, disparos, explosiones)
│   │   │   ├── AudioHooks.h / .cpp     # Hooks de audio y sonido 3D
│   │   │   └── RenderHooks.h / .cpp    # Hooks de DirectX 9 (EndScene, Reset) y WndProc
│   │   └── Utils/                      # Utilidades auxiliares
│   │       ├── Math.h / .cpp           # Cuaterniones, matrices, interpolación (Lerp/Slerp)
│   │       ├── Memory.h / .cpp         # Parches de memoria, llamadas a funciones del juego
│   │       └── CrashHandler.h / .cpp   # Manejador SEH de excepciones y volcados de fallos (crash dumps)
│
├── server/                      # Código fuente del servidor (sa_coop_server)
│   ├── src/
│   │   ├── main.cpp             # Punto de entrada, bucle principal de actualización (tick loop)
│   │   ├── CServer.h / .cpp     # Núcleo del servidor: red, ticks, broadcast, transmisión de mundo (streaming)
│   │   ├── CPlayer.h / .cpp     # Datos del jugador conectado en el servidor
│   │   ├── CPed.h / .cpp        # Estado del NPC en el servidor y propietario de sincronización (syncer)
│   │   ├── CVehicle.h / .cpp    # Estado del vehículo en el servidor y propietario de sincronización (syncer)
│   │   ├── CConfig.h / .cpp     # Configuración del servidor (server.ini)
│   │   ├── CConsole.h / .cpp    # Entrada/salida de consola, comandos del administrador
│   │   ├── CMasterAnnouncer.h / .cpp   # Envío de latidos (heartbeat) al servidor maestro
│   │   └── CPluginManager.h / .cpp     # Carga y gestión de plugins (.dll / .so)
│
├── shared/                      # Código y definiciones compartidas entre cliente y servidor
│   ├── Packets.h                # Enumeración de IDs de paquetes (PacketID) y estructuras de datos
│   ├── CBitStream.h             # Envoltorio sobre RakNet::BitStream con tipos comprimidos
│   ├── Limits.h                 # Constantes de límites (MAX_PLAYERS, MAX_PEDS, MAX_VEHICLES, etc.)
│   ├── MathTypes.h              # CVector, CQuaternion, CMatrix (independientes del SDK de GTA)
│   └── Version.h                # Versión del protocolo y compatibilidad
│
├── sdk/                         # SDK para desarrolladores de plugins del servidor
│   ├── sacoopsdk.h              # Funciones API exportadas y callbacks de eventos
│   └── plugin_example/          # Ejemplo de plugin
│
└── vendor/                      # Dependencias de terceros
    ├── raknet/                  # RakNet 4.x
    ├── plugin-sdk/              # DK22Pac Plugin-SDK para GTA SA
    ├── imgui/                   # Dear ImGui
    ├── opus/                    # libopus
    ├── portaudio/               # PortAudio
    └── ini/                     # Analizador sintáctico de INI
```

---

## 3. Proceso de compilación y dependencias

### Árbol de dependencias

```
sa_coop.asi (Cliente, Win32 x86)
 ├── Plugin-SDK (estructuras de clases de GTA SA 1.0 US, Injector)
 ├── RakNet (pila de red UDP)
 ├── Dear ImGui (backend DX9 + Win32)
 ├── libopus (compresión de audio de voz)
 ├── PortAudio (captura de audio desde el micrófono)
 └── DirectX 9 SDK (d3d9.lib, d3dx9.lib, dsound.lib)

sa_coop_server (Servidor, Win32 x86/x64 | Linux x86/x64)
 ├── RakNet (pila de red UDP)
 └── Biblioteca estándar de C++17 (std::filesystem, std::thread, dlopen/LoadLibrary)
```

### Generación del proyecto mediante Premake5

```bash
# Generar solución para Visual Studio 2022
premake5 vs2022

# Generar Makefiles para Linux (solo servidor)
premake5 gmake2
```

Variables de entorno necesarias para compilar el cliente:
- `PLUGIN_SDK_DIR` — ruta a la raíz del `plugin-sdk` compilado.
- `DIRECTX9_SDK_DIR` — ruta al Microsoft DirectX SDK (June 2010).

---

## 4. Arquitectura de red

### Topología y modelo de autoridad

SA:COOP utiliza una arquitectura **Cliente-Servidor con autoridad distribuida sobre las entidades** (*Distributed Entity Ownership / Syncer Model*):

```
                    ┌─────────────────────────┐
                    │     sa_coop_server      │
                    │  (Retransmisor y árbitro│
                    │   de estado del mundo)  │
                    └────┬───────┬───────┬────┘
                         │       │       │
            UDP / RakNet │       │       │ UDP / RakNet
                         ▼       ▼       ▼
                    ┌────────┐┌────────┐┌────────┐
                    │Cliente1││Cliente2││Cliente3│
                    │ (Host) ││        ││        │
                    └────────┘└────────┘└────────┘
```

#### Principios fundamentales del modelo:

1. **El servidor no ejecuta una instancia de GTA SA.** El servidor es un proceso ligero que mantiene el estado abstracto del mundo (coordenadas, vida, propietario de cada entidad, estado de las misiones), valida los paquetes y los retransmite a los demás clientes según la distancia (streaming).
2. **Jugador anfitrión (Host / Líder de misión):** El primer jugador conectado (o el designado explícitamente) es el encargado de iniciar las misiones de la historia y sincronizar los scripts globales.
3. **Propietario de entidad (Syncer):**
   - Cada jugador es siempre el único responsable (syncer) de su propio personaje (`CLocalPlayer`).
   - Para cada NPC (`CPed`) y vehículo (`CVehicle`), el servidor asigna un **único syncer** (normalmente el jugador que creó la entidad o el jugador más cercano).
   - Solo el syncer envía actualizaciones de posición, velocidad y estado de esa entidad; los demás clientes reciben estos datos y los aplican mediante interpolación.
   - Si el syncer se aleja más allá del radio de streaming o se desconecta, el servidor **reasigna automáticamente** un nuevo syncer entre los jugadores cercanos (`ID_ENTITY_SET_SYNCER`).

### Frecuencia de actualización (Tick Rates)

| Flujo de datos | Frecuencia (Hz) | Intervalo (ms) | Canal RakNet | Confiabilidad |
|---|---|---|---|---|
| Sincronización a pie (`PLAYER_ONFOOT`) | 30 Hz | ~33 ms | Canal 0 | `UNRELIABLE_SEQUENCED` |
| Sincronización en vehículo (`PLAYER_INCAR`) | 30 Hz | ~33 ms | Canal 0 | `UNRELIABLE_SEQUENCED` |
| Sincronización de NPC (`PED_SYNC`) | 20 Hz | 50 ms | Canal 1 | `UNRELIABLE_SEQUENCED` |
| Sincronización de vehículo vacío (`VEHICLE_SYNC`) | 20 Hz | 50 ms | Canal 1 | `UNRELIABLE_SEQUENCED` |
| Disparos y proyectiles (`BULLET_SYNC`) | Por evento | 0 ms | Canal 2 | `RELIABLE_ORDERED` |
| Eventos de mundo, misiones, chat | Por evento | 0 ms | Canal 3 | `RELIABLE_ORDERED` |
| Datos de voz (`VOICE_DATA`) | 50 Hz (trama de 20 ms) | 20 ms | Canal 4 | `UNRELIABLE_SEQUENCED` |

---

## 5. Arquitectura del cliente (`sa_coop`)

### Ciclo de vida de `sa_coop.asi`

```
[Inicio de gta_sa.exe]
        │
        ▼
   DllMain(DLL_PROCESS_ATTACH)
        │  ├─ Instalación de CrashHandler (SetUnhandledExceptionFilter)
        │  ├─ Lectura de sa_coop.ini (CConfig)
        │  └─ Instalación de parches básicos e inicio de HookManager
        ▼
[Carga del motor de GTA SA (RwEngineInit / CGame::Initialise)]
        │
        ├─ Desactivación de peatones/tráfico aleatorios (opcionalmente gestionados por el host)
        ├─ Parcheo de límites de pools (PedPool, VehiclePool, BuildingPool)
        ├─ Bloqueo de pausa al perder el foco de la ventana (Alt-Tab)
        └─ Inicialización de DirectX 9 -> RenderHooks::OnDeviceInit() -> ImGui::CreateContext()
        │
        ▼
[Bucle principal del juego (CGame::Process -> Hook: CCore::Process)]
        │
        ├─ 1. CNetwork::Process()          -> Lectura de paquetes entrantes de RakNet
        ├─ 2. CMissionManager::Process()   -> Sincronización de misiones y scripts
        ├─ 3. CLocalPlayer::Process()      -> Recopilación y envío del estado del jugador local
        ├─ 4. CPlayerManager::Process()    -> Interpolación y actualización de jugadores remotos
        ├─ 5. CPedManager::Process()       -> Actualización/envío de NPCs sincronizados
        ├─ 6. CVehicleManager::Process()   -> Actualización/envío de vehículos sincronizados
        └─ 7. CVoiceChat::Process()        -> Procesamiento de flujos de audio
        │
        ▼
[Renderizado de fotograma (IDirect3DDevice9::EndScene -> Hook: RenderHooks::OnEndScene)]
        │
        ├─ CNametag::Render()   -> Nombres y barras de vida sobre las cabezas (WorldToScreen)
        ├─ CChat::Render()      -> Ventana de chat
        ├─ CNetStats::Render()  -> Superposición de estadísticas de red (F5)
        └─ CMenu::Render()      -> Menú principal / lista de servidores (ESC / F9)
```

### Componentes clave del cliente

#### 5.1 `CCore`
Clase singleton central que coordina todos los subsistemas del cliente. Mantiene el estado actual de la conexión (`DISCONNECTED`, `CONNECTING`, `CONNECTED`, `IN_GAME`), gestiona la transición desde el menú principal al mundo multijugador y controla la limpieza de entidades al desconectarse.

#### 5.2 `CNetwork`
Encapsula `RakNet::RakPeerInterface`.
- Administra el hilo o sondeo sin bloqueo (`Receive()`) en cada fotograma.
- Serializa las estructuras de paquetes en `CBitStream` utilizando compresión de vectores (`WriteNormVector`) y cuantificación de ángulos para ahorrar ancho de banda.
- Maneja los eventos del sistema de RakNet: `ID_CONNECTION_REQUEST_ACCEPTED`, `ID_CONNECTION_ATTEMPT_FAILED`, `ID_DISCONNECTION_NOTIFICATION`, `ID_CONNECTION_LOST`.

#### 5.3 `CLocalPlayer`
Supervisa al jugador controlado por el usuario (`FindPlayerPed()`):
- Compara el estado actual con el último estado enviado (posición, rotación, velocidad, salud, chaleco, arma en mano, teclas presionadas `CPad`, estado de apuntado).
- Determina si el jugador está a pie o dentro de un vehículo (`bInVehicle`), eligiendo el tipo de paquete adecuado (`ID_PLAYER_ONFOOT` o `ID_PLAYER_INCAR`).
- Realiza un seguimiento de los cambios de estado importantes (muerte, reaparición, cambio de arma, entrada/salida de un vehículo) y envía paquetes confiables de eventos.

#### 5.4 `CNetworkPlayer`
Representa a otro jugador conectado en el mundo de GTA SA:
- Crea un objeto `CPlayerPed` en la memoria del juego a través de las funciones internas del motor (`CPlayerPed::SetupPlayerPed`), asignándole un índice libre en `CWorld::Players[]` (o utilizando un `CCivilianPed` especial con IA desactivada).
- **Emulación de entrada (`CPad`):** Para que las animaciones de correr, saltar, apuntar y disparar se reproduzcan de forma natural mediante el motor de GTA SA, los estados de las teclas recibidos del jugador remoto se escriben en su propia estructura `CPad` antes de llamar a `CPed::ProcessControl()`, restaurándose después.
- **Interpolación:** La posición y los ángulos de rotación se suavizan mediante interpolación lineal (`Lerp`) y esférica (`Slerp`) entre la última posición recibida y la posición objetivo, compensando los saltos de red (jitter).

#### 5.5 `CNetworkPed` y `CPedManager`
Gestionan todos los NPCs sincronizados en el mundo:
- Cada NPC sincronizado tiene un identificador de red único de 16 bits (`NetworkID`, de `0` a `65534`).
- Si el cliente local es el **syncer** de un NPC, lee sus coordenadas, velocidad, salud, arma y tarea actual (`CTask`) y los envía al servidor.
- Si el cliente local **no es el syncer**, desactiva la IA estándar de generación de decisiones del NPC para evitar conflictos con las coordenadas entrantes, aplicando las posiciones recibidas y reproduciendo sus animaciones y disparos.

#### 5.6 `CNetworkVehicle` y `CVehicleManager`
Gestionan todos los vehículos sincronizados:
- Cada vehículo tiene un `NetworkID` único de 16 bits.
- Sincroniza: posición, matriz de rotación (comprimida en un cuaternión), vector de velocidad lineal, velocidad angular, salud del motor (`fHealth`), estado de deformación de paneles y puertas (`CDamageManager`), estado de las sirenas, luces, tren de aterrizaje (aviones), torreta (tanques/camiones de bomberos) y color.
- Si un jugador remoto conduce el vehículo, la física se calcula en el lado del conductor y los demás clientes aplican la posición y el ángulo de giro de las ruedas (`m_fSteerAngle`).

---

## 6. Arquitectura del servidor (`sa_coop_server`)

### Estructura interna del servidor

```
┌────────────────────────────────────────────────────────────────┐
│                       sa_coop_server                           │
│                                                                │
│  ┌──────────────┐   ┌──────────────┐   ┌────────────────────┐  │
│  │   RakNet     │   │ CPluginMgr   │   │  CMasterAnnouncer  │  │
│  │  (UDP Socket)│   │ (SDK Events) │   │  (HTTP Heartbeat)  │  │
│  └──────┬───────┘   └──────▲───────┘   └─────────▲──────────┘  │
│         │                  │                     │             │
│         ▼                  │                     │             │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │                     CServer (Core)                       │  │
│  │                                                          │  │
│  │  ┌────────────────┐ ┌────────────────┐ ┌──────────────┐  │  │
│  │  │  Players Pool  │ │   Peds Pool    │ │Vehicles Pool │  │  │
│  │  │  [0..MAX_PL]   │ │  [0..MAX_PEDS] │ │ [0..MAX_VEH] │  │  │
│  │  └────────────────┘ └────────────────┘ └──────────────┘  │  │
│  │                                                          │  │
│  │  ┌────────────────────────────────────────────────────┐  │  │
│  │  │        Streaming & Syncer Assignment Engine        │  │  │
│  │  └────────────────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
```

### Bucle principal del servidor (`CServer::Process`)

El servidor funciona con un intervalo de tick configurable (por defecto `5 ms`, es decir, hasta `200` iteraciones por segundo):

1. **Recepción de paquetes de red:** Lee todos los paquetes acumulados en la cola de `RakPeerInterface`.
2. **Validación y procesamiento de paquetes:** Comprueba la validez del remitente, actualiza las estructuras internas (`CPlayer`, `CPed`, `CVehicle`), dispara los callbacks correspondientes en los plugins y reenvía los datos a los destinatarios.
3. **Actualización de streaming y asignación de syncers (cada 250 ms):**
   - Para cada entidad (`CPed`, `CVehicle`), calcula la distancia a todos los jugadores conectados.
   - Si el syncer actual está desconectado o se encuentra fuera del radio de streaming (`STREAM_DISTANCE`, por defecto `300.0` unidades), busca el jugador más cercano dentro del radio y le envía `ID_ENTITY_SET_SYNCER`.
   - Si una entidad no tiene ningún jugador cerca, pasa al estado *unstreamed* (suspendida) hasta que alguien se acerque.
4. **Anuncio al servidor maestro (cada 30 segundos):** Envía información actualizada (nombre del servidor, número de jugadores, mapa/modo, puerto) al Master Server.
5. **Procesamiento de comandos de consola:** Lee la entrada estándar (`stdin`) de forma asíncrona sin bloquear el hilo de red.

---

## 7. Protocolo de red y paquetes

Todos los paquetes comienzan con un byte `PacketID` (después de `ID_USER_PACKET_ENUM` de RakNet). Para reducir el consumo de tráfico, se emplean tipos comprimidos en `CBitStream`:
- **Cuaterniones de rotación:** Se comprimen a 4-6 bytes (`WriteNormQuat`) en lugar de 36 bytes de una matriz de rotación completa `3x3`.
- **Vectores de velocidad:** Se escriben como enteros con signo de 16 bits escalados (`int16_t`, rango `[-32.768, +32.767]`).
- **Salud y blindaje:** Se comprimen en `uint8_t` (0–255) o `uint16_t` (para vehículos, donde la salud máxima es `1000.0`).

### Estructuras principales de paquetes

#### `ID_PLAYER_JOIN_DATA` (Cliente -> Servidor)
Se envía inmediatamente después de establecer la conexión RakNet:
```cpp
struct PlayerJoinData {
    uint32_t protocolVersion;   // Versión del protocolo para comprobar compatibilidad
    char     nickname[24];      // Nombre del jugador
    uint32_t serialHash;        // Identificador único del cliente
};
```

#### `ID_PLAYER_ONFOOT` (Cliente <-> Servidor)
Se envía cuando el jugador está a pie (30 Hz):
```cpp
struct OnFootSyncData {
    uint16_t playerId;          // Rellenado por el servidor al retransmitir
    uint16_t keys;              // Máscara de bits de teclas presionadas (CPad)
    CVector  position;          // Coordenadas X, Y, Z (12 bytes)
    float    rotationZ;         // Ángulo de giro (heading) en radianes
    int16_t  velocity[3];       // Vector de velocidad comprimido (6 bytes)
    uint8_t  health;            // Salud (0-200)
    uint8_t  armor;             // Blindaje (0-200)
    uint8_t  currentWeapon;     // ID del arma activa (0-46)
    uint16_t ammo;              // Munición en el cargador
    uint8_t  specialAction;     // Acción especial (jetpack, agachado, saltando, etc.)
    // Si el jugador está apuntando:
    bool     isAiming;
    CVector  aimTarget;         // Punto al que apunta la cámara/arma
    CVector  cameraPos;         // Posición de la cámara (para calcular el vector de disparo)
};
```

#### `ID_PLAYER_INCAR` (Cliente <-> Servidor)
Se envía cuando el jugador conduce un vehículo (30 Hz):
```cpp
struct InCarSyncData {
    uint16_t playerId;
    uint16_t vehicleNetId;      // ID de red del vehículo
    uint16_t keys;              // Teclas de conducción (acelerador, freno, dirección, bocina)
    CVector  position;          // Coordenadas X, Y, Z
    int16_t  quat[4];           // Cuaternión de rotación comprimido (8 bytes)
    int16_t  velocity[3];       // Velocidad lineal
    int16_t  turnSpeed[3];      // Velocidad angular
    uint16_t vehicleHealth;     // Salud del vehículo (0-1000)
    uint8_t  playerHealth;      // Salud del conductor
    uint8_t  playerArmor;       // Blindaje del conductor
    uint8_t  currentWeapon;     // Arma para Drive-By
    bool     sirenState;        // Sirena encendida/apagada
    float    landingGear;       // Posición del tren de aterrizaje / hidráulica
};
```

#### `ID_BULLET_SYNC` (Cliente <-> Servidor)
Se envía en el momento del disparo (`RELIABLE_ORDERED`):
```cpp
struct BulletSyncData {
    uint16_t shooterId;         // ID del tirador (jugador o NPC)
    bool     isPedShooter;      // true si disparó un NPC, false si fue un jugador
    uint8_t  weaponId;          // Tipo de arma
    uint8_t  hitType;           // 0 = aire, 1 = jugador, 2 = vehículo, 3 = NPC, 4 = objeto
    uint16_t hitEntityId;       // ID de red del objetivo impactado
    CVector  origin;            // Punto de salida de la bala
    CVector  target;            // Punto de impacto
    CVector  centerOfHit;       // Desplazamiento relativo al centro de la entidad impactada
};
```

---

## 8. Sistema de sincronización

### 8.1 Sincronización de NPCs (Peatones)

Uno de los aspectos más complejos de los mods cooperativos de GTA SA es la sincronización de NPCs de misiones y peatones ambientales:

1. **Creación de un NPC:**
   - Cuando el script de una misión o el generador ambiental del jugador anfitrión crea un `CPed` (a través del opcode `009A: create_char` o mediante `CPopulation::AddPed`), el hook `PedHooks::OnPedCreate` intercepta el evento.
   - Si el NPC no fue creado por un paquete de red entrante, el cliente asigna un ID temporal y envía `ID_PED_CREATE` al servidor con los parámetros: modelo (`modelId`), tipo de peatón (`pedType`), coordenadas, rotación y misión asociada.
   - El servidor asigna un `NetworkID` permanente, nombra al creador como syncer y envía `ID_PED_CREATE` a todos los demás clientes.
   - Los demás clientes crean el mismo NPC localmente y vinculan su puntero `CPed*` con el `NetworkID` recibido.

2. **Sincronización de estado y tareas (`PED_SYNC`):**
   - El syncer envía periódicamente la posición, rotación, velocidad, salud y estado de combate del NPC.
   - **Importante:** En los clientes que no son syncers, se intercepta `CPedIntelligence::Process()` para evitar que la IA local envíe al NPC en una dirección distinta a la del syncer.

3. **Daño y muerte:**
   - Cuando un jugador dispara a un NPC o lo atropella, se envía `ID_PED_DAMAGE` / `ID_PED_DEATH` con el ID del atacante y el arma utilizada. Esto garantiza que los contadores de muertes requeridos por los scripts de las misiones (por ejemplo, *"Elimina a todos los miembros de la banda"*) se actualicen correctamente en todos los clientes.

### 8.2 Sincronización de vehículos

- **Creación:** Interceptada mediante `VehicleHooks::OnVehicleCreate` (opcode `00A5: create_car` o aparición en tráfico). Se transmite el `modelId`, coordenadas, rotación, colores primario/secundario y modificaciones (tuning).
- **Entrada y salida:**
  - Al comenzar la animación de entrada (`CTaskComplexEnterCarAsDriver` / `AsPassenger`), el cliente envía `ID_VEHICLE_ENTER` indicando el asiento (`seatId`: `0` = conductor, `1..3` = pasajeros).
  - Si un jugador ocupa el asiento del conductor (`seatId == 0`), el servidor lo convierte automáticamente en el **nuevo syncer** de ese vehículo.
  - Los pasajeros ven el movimiento del vehículo calculado por el conductor y pueden disparar por la ventana (Drive-By).
- **Daño de componentes:** Los cambios en `CDamageManager` (puertas arrancadas, neumáticos pinchados, capó abierto, luces rotas) se comparan mediante una máscara de bits y se sincronizan en cuanto cambian.

### 8.3 Interpolación y predicción de movimiento

Para evitar el movimiento entrecortado (teletransporte) con un ping de 50–150 ms:

$$\vec{P}_{\text{render}}(t) = \vec{P}_{\text{prev}} + (\vec{P}_{\text{target}} - \vec{P}_{\text{prev}}) \cdot \alpha + \vec{V}_{\text{target}} \cdot \Delta t$$

donde:
- $\alpha = \min\left(1.0,\ \frac{t - t_{\text{recv}}}{T_{\text{interp}}}\right)$ es el factor de interpolación ($T_{\text{interp}} \approx 65\text{ ms}$).
- $\vec{V}_{\text{target}} \cdot \Delta t$ es la extrapolación lineal basada en el vector de velocidad recibido, que compensa el retraso de red.
- Si la distancia $|\vec{P}_{\text{current}} - \vec{P}_{\text{target}}| > 10.0\text{ m}$ (por ejemplo, tras un teletransporte de misión o un interior), la posición se aplica instantáneamente sin interpolación.

---

## 9. Sistema de hooks e ingeniería inversa del motor de GTA SA

El proyecto utiliza la biblioteca **Injector** (parte de Plugin-SDK) para redirigir llamadas (`MakeCALL`, `MakeJMP`) y aplicar parches de bytes en la memoria de `gta_sa.exe` (versión 1.0 US).

### Parches críticos del motor para el modo multijugador

| Dirección (1.0 US) | Descripción del parche | Motivo |
|---|---|---|
| `0x53E981` | Desactivación de pausa al perder el foco (`Alt-Tab`) | El juego debe seguir procesando paquetes de red aunque la ventana esté en segundo plano |
| `0x53BEE0` | Redirección del bucle principal (`CGame::Process`) | Punto de actualización de toda la lógica de red de `CCore::Process` |
| `0x7F99B0` | Hook en `IDirect3DDevice9::EndScene` | Renderizado de la interfaz ImGui, chat y nombres de jugadores |
| `0x7F9A90` | Hook en `IDirect3DDevice9::Reset` | Liberación y recreación de recursos de ImGui al cambiar resolución o Alt-Tab |
| `0x614490` | Intercepción de `CPopulation::AddPed` | Control sobre la aparición de peatones ambientales para evitar duplicados |
| `0x421440` | Intercepción de `CCarCtrl::GenerateOneRandomCar` | Control sobre la aparición de tráfico ambiental |
| `0x469F00` | Intercepción de `CRunningScript::ProcessOneCommand` | Seguimiento y sincronización de comandos de script (opcodes) |
| `0x4D3AA0` | Bloqueo de `CGameLogic::RestorePlayerStuffDuringResurrection` | Control personalizado de la reaparición tras morir o ser arrestado, evitando el reinicio del estado global |
| `0x5684A0` | Parche en `CWorld::Players` | Ampliación de la lógica de procesamiento para soportar múltiples `CPlayerPed` simultáneos |
| `0x736480` | Hook en `CBulletInfo::AddBullet` | Captura de trayectoria de balas e impactos para `ID_BULLET_SYNC` |
| `0x737C80` | Hook en `CExplosion::AddExplosion` | Sincronización de explosiones entre jugadores |

### Gestión segura de `CPlayerPed` remotos

En el motor original de GTA SA, muchas funciones internas asumen que solo existe un jugador activo en `CWorld::Players[0]` (accedido mediante `FindPlayerPed()`). Cuando el motor actualiza un `CPlayerPed` remoto, podría leer por error las teclas del teclado local o cambiar la cámara hacia ese jugador.

**Solución implementada en SA:COOP (Context Switching):**
Antes de llamar a `remotePlayerPed->ProcessControl()`:
1. Se guarda el puntero original de `CWorld::Players[0].m_pPed` y el estado de `CPad::GetPad(0)`.
2. Se sustituye temporalmente `CPad::GetPad(0)` por los datos de entrada recibidos por red del jugador remoto.
3. Se ejecuta `ProcessControl()` del jugador remoto.
4. Se restauran inmediatamente los datos del jugador local.

De este modo, el motor nativo de GTA SA ejecuta todas las físicas, animaciones, escalada de muros, natación y colisiones del jugador remoto con total precisión sin afectar al jugador local.

---

## 10. Sistema de comandos de script (SCM / Opcodes)

SA:COOP incluye un motor de invocación directa de opcodes de GTA SA (`CScriptCommands`), que permite ejecutar funciones nativas del lenguaje de scripts del juego (SCM) directamente desde C++.

### Mecanismo de ejecución (`CommandProcess`)

GTA SA utiliza la clase `CRunningScript` para interpretar el bytecode de `main.scm`. Para ejecutar un opcode desde C++:

```cpp
// Ejemplo de llamada interna a un opcode desde C++
template <typename... Args>
bool CScriptCommands::CallOpcode(uint16_t opcodeId, Args... args) {
    CRunningScript script;
    memset(&script, 0, sizeof(CRunningScript));
    strcpy(script.m_szName, "sacoop");
    script.m_bIsMission = false;
    script.m_bUseMissionCleanup = false;
    script.m_bNotFlag = (opcodeId & 0x8000) != 0;

    // Empaquetado de argumentos en el buffer de bytecode simulado
    uint8_t bytecodeBuffer[256];
    PackArguments(bytecodeBuffer, opcodeId, args...);
    script.m_pCurrentIP = bytecodeBuffer;

    // Ejecución a través del despachador nativo del motor
    script.ProcessOneCommand();

    // Extracción de valores de retorno de CTheScripts::ScriptParams
    UnpackReturnValues(args...);
    return script.m_bCondResult;
}
```

### Ejemplos de opcodes utilizados por el mod

- `0247` (`REQUEST_MODEL`) / `0248` (`HAS_MODEL_LOADED`) — Carga asíncrona de modelos de skins, vehículos y armas antes de crear entidades remotas.
- `009A` (`CREATE_CHAR`) — Creación de NPCs sincronizados.
- `00A5` (`CREATE_CAR`) — Creación de vehículos sincronizados.
- `01B2` (`GIVE_WEAPON_TO_CHAR`) — Entrega de armas con munición a jugadores o NPCs.
- `016A` (`DO_FADE`) — Control de fundidos de pantalla durante transiciones de misión.
- `04BB` (`SET_AREA_VISIBLE`) / `0860` (`LINK_CHAR_TO_INTERIOR`) — Sincronización de interiores (edificios, tiendas, casas).

---

## 11. Historia y misiones

Uno de los pilares de SA:COOP es permitir jugar la campaña original de GTA San Andreas en cooperativo.

### Arquitectura de sincronización de misiones (`CMissionManager`)

```
[Jugador Anfitrión (Host)]                         [Otros Jugadores (Clientes)]
         │                                                      │
         ├─ Entra en el marcador rojo de misión                 │
         ├─ El script lanza el inicio de misión                 │
         │  (Hook en CRunningScript::ProcessOneCommand)         │
         │                                                      │
         ├─────── ID_MISSION_START (missionId, scriptName) ────►│
         │                                                      ├─ Carga el mismo script de misión
         │                                                      ├─ Teletransporta cerca del anfitrión (si es necesario)
         │                                                      │
         ├─ Los NPCs y vehículos de misión reciben NetworkID    │
         ├─────── ID_PED_CREATE / ID_VEHICLE_CREATE ───────────►├─ Vincula las entidades de su script local
         │                                                      │  con los NetworkID recibidos
         │                                                      │
         ├─ Avance de objetivos / escenas (cutscenes)           │
         ├─────── ID_MISSION_STATE / ID_CUTSCENE_SYNC ─────────►├─ Sincroniza cinemáticas y estados
         │                                                      │
         ├─ Misión completada / fallida                         │
         ├─────── ID_MISSION_END (result: PASSED / FAILED) ────►├─ Muestra cartel de misión completada y otorga dinero/respeto
```

### Resolución de conflictos habituales en las misiones de GTA SA

1. **Duplicación de actores de misión:** Cuando dos jugadores ejecutan el mismo script de misión en paralelo, ambos scripts intentan crear los mismos personajes (por ejemplo, Big Smoke, Ryder, Sweet). `CMissionManager` intercepta los opcodes de creación de entidades dentro de los hilos de misión (`m_bIsMission == true`) y los empareja por orden de aparición con los `NetworkID` creados por el anfitrión, eliminando los duplicados locales.
2. **Cinemáticas (Cutscenes):** Cuando el anfitrión activa una cinemática (`02E7: start_cutscene`), se envía `ID_CUTSCENE_START` con el nombre de la escena (`cutsceneName`). Todos los clientes cargan e inician simultáneamente la misma cinemática; al finalizar, se sincroniza el posicionamiento posterior de todos los jugadores.
3. **Condiciones de fracaso individuales:** Si uno de los jugadores muere durante una misión, en lugar de abortar inmediatamente toda la sesión, puede reaparecer cerca de sus compañeros (siempre que quede al menos un jugador vivo en el equipo), o bien reiniciar la misión desde el último punto de control si todo el equipo cae.

---

## 12. SDK / API de plugins

El servidor (`sa_coop_server`) permite cargar bibliotecas dinámicas externas (`.dll` en Windows, `.so` en Linux) ubicadas en la carpeta `plugins/`.

### Interfaz del plugin (`sacoopsdk.h`)

Cada plugin debe exportar las siguientes funciones estándar:

```cpp
extern "C" {
    // Llamada al cargar el plugin; recibe una tabla de punteros a funciones del servidor
    EXPORT bool OnPluginLoad(SacoopAPI_t* api);

    // Llamada al descargar el plugin o apagar el servidor
    EXPORT void OnPluginUnload();

    // Llamada en cada tick del servidor (opcional)
    EXPORT void OnServerTick();
}
```

### Funciones disponibles en `SacoopAPI_t`

| Categoría | Funciones API |
|---|---|
| **Gestión de jugadores** | `GetPlayerName`, `GetPlayerPos`, `SetPlayerPos`, `GetPlayerHealth`, `SetPlayerHealth`, `GivePlayerWeapon`, `KickPlayer`, `SendClientMessage`, `BroadcastMessage` |
| **Vehículos y NPCs** | `CreateVehicle`, `DestroyVehicle`, `GetVehiclePos`, `SetVehiclePos`, `CreatePed`, `DestroyPed`, `SetPedHealth` |
| **Mundo y misiones** | `SetWeather`, `SetTime`, `StartMission`, `GetHostPlayerId` |
| **Registro de eventos (Callbacks)** | `RegisterCallback(EventID, CallbackFn)` |

### Eventos soportados para plugins (`EventID`)

- `EVENT_PLAYER_CONNECT` / `EVENT_PLAYER_DISCONNECT`
- `EVENT_PLAYER_SPAWN` / `EVENT_PLAYER_DEATH`
- `EVENT_PLAYER_TEXT` (mensajes del chat y comandos `/...`)
- `EVENT_PLAYER_COMMAND`
- `EVENT_VEHICLE_ENTER` / `EVENT_VEHICLE_EXIT`
- `EVENT_MISSION_START` / `EVENT_MISSION_END`

---

## 13. GUI y renderizado

Toda la interfaz gráfica del cliente está construida sobre **Dear ImGui** utilizando el backend `imgui_impl_dx9` y `imgui_impl_win32`:

- **Menú principal (`CMenu`, tecla `F9` o `ESC`):**
  - **Conexión rápida:** Entrada de IP:Puerto y apodo del jugador.
  - **Navegador de servidores:** Consulta HTTP asíncrona al servidor maestro, mostrando nombre del servidor, número de jugadores (`jugadores/máx`), ping y modo de juego.
  - **Ajustes:** Configuración de micrófono, volumen del chat de voz, distancia de renderizado de nombres y teclas de acceso rápido.
- **Chat (`CChat`, tecla `T` o `F6`):**
  - Soporta códigos de color incrustados en formato `{RRGGBB}`.
  - Historial de mensajes enviados (navegación con flechas arriba/abajo) y comandos de cliente (por ejemplo, `/q`, `/tp`, `/skin`, `/veh`, `/weather`, `/time`).
- **Etiquetas de nombre (`CNametag`):**
  - Proyecta las coordenadas 3D de la cabeza del jugador (`Bone ID: 8` — `BONE_HEAD`) a coordenadas de pantalla 2D mediante `CSprite::CalcScreenCoors`.
  - Dibuja el apodo del jugador, el ID, el icono de actividad de voz (si está hablando) y las barras de salud y blindaje, escalando según la distancia.

---

## 14. Archivo de configuración

### Configuración del cliente (`sa_coop.ini`)

```ini
[General]
Nickname = Player
MasterServerURL = http://master.sacoop.org/servers.json

[Network]
LastIP = 127.0.0.1
LastPort = 7777
InterpolationTime = 65

[Voice]
Enabled = true
InputDevice = -1
PushToTalkKey = 88 ; Tecla X
VoiceVolume = 1.0
3DAudio = true
MaxVoiceDistance = 50.0

[Graphics]
ShowNametags = true
NametagDistance = 100.0
ChatLines = 10
```

### Configuración del servidor (`server.ini`)

```ini
[Server]
Hostname = SA:COOP Official Server
Port = 7777
MaxPlayers = 16
Password =
Announce = true
TickRate = 5

[World]
StreamDistance = 300.0
SyncTraffic = true
SyncPedestrians = true
FriendlyFire = false
StartWeather = 1
StartHour = 12
StartMinute = 0

[Plugins]
Plugins = admin_tools.dll mission_helper.dll
```

---

## 15. Anexo: Tabla completa de paquetes

| ID | Nombre del paquete | Dirección | Canal / Confiabilidad | Descripción |
|---|---|---|---|---|
| `0x86` | `ID_PLAYER_JOIN_DATA` | C -> S | `RELIABLE_ORDERED` | Datos iniciales del jugador al conectarse |
| `0x87` | `ID_PLAYER_JOIN_ACCEPT` | S -> C | `RELIABLE_ORDERED` | Confirmación de entrada, asignación de `playerId` y lista de jugadores actuales |
| `0x88` | `ID_PLAYER_CONNECTED` | S -> C | `RELIABLE_ORDERED` | Notificación de conexión de un nuevo jugador |
| `0x89` | `ID_PLAYER_DISCONNECTED` | S -> C | `RELIABLE_ORDERED` | Notificación de desconexión de un jugador |
| `0x8A` | `ID_PLAYER_ONFOOT` | C <-> S | `UNRELIABLE_SEQUENCED` | Sincronización de posición, teclas y estado a pie |
| `0x8B` | `ID_PLAYER_INCAR` | C <-> S | `UNRELIABLE_SEQUENCED` | Sincronización de posición y estado dentro de un vehículo |
| `0x8C` | `ID_PLAYER_PASSENGER` | C <-> S | `UNRELIABLE_SEQUENCED` | Sincronización de jugador en asiento de pasajero |
| `0x8D` | `ID_PLAYER_SPAWN` | C <-> S | `RELIABLE_ORDERED` | Aparición/reaparición del jugador con skin y coordenadas |
| `0x8E` | `ID_PLAYER_DEATH` | C <-> S | `RELIABLE_ORDERED` | Muerte del jugador (causa, asesino) |
| `0x8F` | `ID_PLAYER_SKIN` | C <-> S | `RELIABLE_ORDERED` | Cambio de modelo (skin) del jugador |
| `0x90` | `ID_PLAYER_INTERIOR` | C <-> S | `RELIABLE_ORDERED` | Cambio de interior del jugador |
| `0x91` | `ID_BULLET_SYNC` | C <-> S | `RELIABLE_ORDERED` | Sincronización de disparos e impactos |
| `0x92` | `ID_CHAT_MESSAGE` | C <-> S | `RELIABLE_ORDERED` | Mensaje de chat o comando |
| `0x93` | `ID_PED_CREATE` | C <-> S | `RELIABLE_ORDERED` | Creación de un NPC sincronizado |
| `0x94` | `ID_PED_DESTROY` | C <-> S | `RELIABLE_ORDERED` | Eliminación de un NPC sincronizado |
| `0x95` | `ID_PED_SYNC` | C <-> S | `UNRELIABLE_SEQUENCED` | Actualización de posición y estado de un NPC por su syncer |
| `0x96` | `ID_PED_DAMAGE` | C <-> S | `RELIABLE_ORDERED` | Daño infligido a un NPC |
| `0x97` | `ID_VEHICLE_CREATE` | C <-> S | `RELIABLE_ORDERED` | Creación de un vehículo sincronizado |
| `0x98` | `ID_VEHICLE_DESTROY` | C <-> S | `RELIABLE_ORDERED` | Eliminación de un vehículo sincronizado |
| `0x99` | `ID_VEHICLE_SYNC` | C <-> S | `UNRELIABLE_SEQUENCED` | Actualización de posición y estado de un vehículo desocupado |
| `0x9A` | `ID_VEHICLE_ENTER` | C <-> S | `RELIABLE_ORDERED` | Inicio de entrada en un vehículo (asiento) |
| `0x9B` | `ID_VEHICLE_EXIT` | C <-> S | `RELIABLE_ORDERED` | Salida de un vehículo |
| `0x9C` | `ID_VEHICLE_DAMAGE` | C <-> S | `RELIABLE_ORDERED` | Sincronización de daños visuales (puertas, ruedas, paneles) |
| `0x9D` | `ID_ENTITY_SET_SYNCER` | S -> C | `RELIABLE_ORDERED` | Asignación o retirada de autoridad de sincronización sobre una entidad |
| `0x9E` | `ID_WORLD_TIME_WEATHER` | S -> C | `RELIABLE_ORDERED` | Sincronización de hora y clima del mundo |
| `0x9F` | `ID_EXPLOSION_SYNC` | C <-> S | `RELIABLE_ORDERED` | Creación de una explosión |
| `0xA0` | `ID_MISSION_START` | C <-> S | `RELIABLE_ORDERED` | Inicio de misión cooperativa |
| `0xA1` | `ID_MISSION_END` | C <-> S | `RELIABLE_ORDERED` | Finalización de misión cooperativa |
| `0xA2` | `ID_CUTSCENE_SYNC` | C <-> S | `RELIABLE_ORDERED` | Inicio/fin de cinemática de historia |
| `0xA3` | `ID_VOICE_DATA` | C <-> S | `UNRELIABLE_SEQUENCED` | Trama de audio comprimida con Opus |

---

## 16. Anexo: Tabla completa de hooks

| Módulo | Función / Dirección objetivo | Tipo de hook | Propósito |
|---|---|---|---|
| `RenderHooks` | `IDirect3DDevice9::EndScene` (`0x7F99B0`) | VTable / JMP | Renderizado de ImGui, chat y etiquetas de nombre |
| `RenderHooks` | `IDirect3DDevice9::Reset` (`0x7F9A90`) | VTable / JMP | Reinicio de recursos gráficos tras cambiar resolución |
| `RenderHooks` | `WndProc` (`0x747EB0`) | SetWindowLong | Captura de entrada de teclado y ratón para ImGui |
| `WorldHooks` | `CGame::Process` (`0x53BEE0`) | CALL | Bucle principal de actualización de `CCore` |
| `WorldHooks` | `CClock::Update` (`0x53BFBD`) | NOP / CALL | Control centralizado del reloj del juego |
| `WorldHooks` | `CWeather::Update` (`0x72B630`) | NOP / CALL | Control centralizado del clima |
| `WorldHooks` | `CExplosion::AddExplosion` (`0x737C80`) | JMP | Interceptar explosiones locales y replicarlas en red |
| `WorldHooks` | `CBulletInfo::AddBullet` (`0x736480`) | CALL | Interceptar disparos y calcular impactos para `ID_BULLET_SYNC` |
| `PlayerHooks` | `CPlayerPed::ProcessControl` (`0x60EA90`) | VTable | Aislamiento de entrada (`CPad`) para jugadores remotos |
| `PlayerHooks` | `CGameLogic::Update` (`0x442AD0`) | CALL | Gestión personalizada de muerte y arresto sin reiniciar el mundo |
| `PedHooks` | `CPed::CPed` (`0x5E8030`) | CALL | Registro de creación de nuevos NPCs |
| `PedHooks` | `CPed::~CPed` (`0x5E8620`) | CALL | Limpieza y envío de `ID_PED_DESTROY` al eliminar un NPC |
| `PedHooks` | `CPedIntelligence::Process` (`0x608260`) | CALL | Desactivación de IA autónoma en NPCs controlados por otro syncer |
| `PedHooks` | `CEventDamage::AffectsPed` (`0x4B35A0`) | CALL | Captura de daño infligido a NPCs y jugadores |
| `VehicleHooks` | `CVehicle::CVehicle` (`0x6D5F10`) | CALL | Registro de creación de nuevos vehículos |
| `VehicleHooks` | `CVehicle::~CVehicle` (`0x6E2B40`) | CALL | Limpieza y envío de `ID_VEHICLE_DESTROY` |
| `VehicleHooks` | `CTaskComplexEnterCarAsDriver` (`0x6402F0`) | CALL | Detección del momento en que un jugador intenta entrar a un vehículo |
| `VehicleHooks` | `CTaskComplexLeaveCar` (`0x63B8C0`) | CALL | Detección de salida de un vehículo |
| `ScriptHooks` | `CRunningScript::ProcessOneCommand` (`0x469F00`) | CALL | Interceptación de opcodes de misiones y sincronización de scripts |
| `AudioHooks` | `CAEAudioHardware::PlaySound` (`0x4D8870`) | CALL | Integración del flujo de audio 3D del chat de voz |