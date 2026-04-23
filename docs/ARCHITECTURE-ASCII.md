# Paseo Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           CLIENT LAYER                                  │
│                                                                         │
│  ┌──────────────┐   ┌──────────────┐   ┌──────────────┐               │
│  │  Mobile App   │   │   CLI Tool   │   │ Desktop App  │               │
│  │  (Expo/React) │   │ (Commander)  │   │ (Electron)   │               │
│  │  iOS/Android  │   │              │   │ macOS/Linux/ │               │
│  │  + Web        │   │              │   │  Windows     │               │
│  └──────┬───────┘   └──────┬───────┘   └──────┬───────┘               │
│         │                  │                   │                        │
│         │   WebSocket      │   WebSocket       │   WebSocket           │
│         │   (direct/relay) │   (direct)        │   (local/relay)       │
└─────────┼──────────────────┼───────────────────┼───────────────────────┘
          │                  │                   │
          ▼                  ▼                   ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        DAEMON LAYER  (packages/server)                  │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    Paseo Daemon (Node.js)                       │    │
│  │                 Port 127.0.0.1:6767                            │    │
│  │                                                                 │    │
│  │  ┌─────────────┐  ┌──────────────┐  ┌──────────────────────┐  │    │
│  │  │ WebSocket    │  │ Agent        │  │ MCP Server           │  │    │
│  │  │ Server       │  │ Manager      │  │ (agent-to-agent      │  │    │
│  │  │              │  │ (state       │  │  control)            │  │    │
│  │  │ - hello/     │  │  machine)    │  │                      │  │    │
│  │  │   welcome    │  │              │  │  ┌────────────────┐  │  │    │
│  │  │ - binary     │  │  ┌─────────┐ │  │  │ Sub-Agent     │  │  │    │
│  │  │   muxing     │  │  │ Agent 1 │ │  │  │ Lifecycle     │  │  │    │
│  │  │ - session    │  │  └────┬───┘ │  │  └────────────────┘  │  │    │
│  │  │   management │  │   ... │     │  │                      │  │    │
│  │  └──────┬───────┘  └───┬───┘     │  └──────────┬───────────┘  │    │
│  │         │              │         │             │                │    │
│  │  ┌──────▼───────┐  ┌──▼────────▼──┐           │                │    │
│  │  │ Session      │  │ Timeline     │           │                │    │
│  │  │ State        │  │ Store        │           │                │    │
│  │  │              │  │ (append-only │           │                │    │
│  │  │ - client     │  │  events)     │           │                │    │
│  │  │   sessions   │  │              │           │                │    │
│  │  │ - subscriptions│ └────────────┘           │                │    │
│  │  │ - compaction │                              │                │    │
│  │  └──────────────┘   ┌──────────────┐          │                │    │
│  │                      │ Permission   │          │                │    │
│  │                      │ Manager      │◄─────────┘                │    │
│  │                      │ (approve/    │                           │    │
│  │                      │  deny)       │                           │    │
│  │                      └──────────────┘                           │    │
│  │                                                                 │    │
│  │  ┌─────────────────────────────────────────────────────────┐    │    │
│  │  │              Provider Adapters Layer                    │    │    │
│  │  │  ┌──────────┐  ┌──────────┐  ┌──────────────────┐     │    │    │
│  │  │  │ Claude   │  │  Codex   │  │    OpenCode      │     │    │    │
│  │  │  │ (Agent   │  │ (App     │  │    (CLI)         │     │    │    │
│  │  │  │  SDK)    │  │  Server) │  │                  │     │    │    │
│  │  │  └──────────┘  └──────────┘  └──────────────────┘     │    │    │
│  │  └─────────────────────────────────────────────────────────┘    │    │
│  └─────────────────────────────────────────────────────────────────┘    │
│                                                                         │
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    Storage Layer                                │    │
│  │  $PASEO_HOME/                                                   │    │
│  │  ├── agents/{cwd}/ {agent-id}.json  (agent state + config)     │    │
│  │  ├── projects/  projects.json         (project registry)        │    │
│  │  ├── projects/  workspaces.json       (workspace registry)      │    │
│  │  └── daemon.log                       (trace logs)              │    │
│  └─────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
          │
          │  ┌──────────────────────────────────────────────────────┐
          │  │              RELAY LAYER (packages/relay)            │
          │  │  ┌──────────────────────────────────────────────┐    │
          │  │  │  ECDH Key Exchange + AES-256-GCM Encryption  │    │
          │  │  │  ┌──────────┐        ┌──────────┐           │    │
          │  │  │  │ Client   │◄──────►│ Daemon   │           │    │
          │  │  │  │ Channel  │  E2E   │ Channel  │           │    │
          │  │  │  │          │  Enc.  │          │           │    │
          │  │  │  └──────────┘        └──────────┘           │    │
          │  │  │  Zero-knowledge relay server (routes bytes)  │    │
          │  │  └──────────────────────────────────────────────┘    │
          │  └──────────────────────────────────────────────────────┘
          │
          ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                        AGENT LAYER                                      │
│                                                                         │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐                │
│  │  Claude Code  │  │   Codex      │  │   OpenCode   │                │
│  │  (Claude SDK) │  │ (OpenAI)     │  │  (CLI)       │                │
│  │              │  │              │  │              │                │
│  │  - Reads     │  │  - Reads     │  │  - Reads     │                │
│  │    workspace │  │    workspace │  │    workspace │                │
│  │  - Writes    │  │  - Writes    │  │  - Writes    │                │
│  │    files     │  │    files     │  │    files     │                │
│  │  - Runs      │  │  - Runs      │  │  - Runs      │                │
│  │    commands  │  │    commands  │  │    commands  │                │
│  └──────────────┘  └──────────────┘  └──────────────┘                │
│         │              │                   │                           │
│         └──────────────┴───────────────────┘                           │
│                      ▼                                                  │
│              ┌──────────────┐                                          │
│              │   Local File │                                          │
│              │   System     │                                          │
│              └──────────────┘                                          │
└─────────────────────────────────────────────────────────────────────────┘


                              DEPLOYMENT MODELS

  ┌─────────────────────┐  ┌─────────────────────┐  ┌─────────────────────┐
  │   Local Daemon      │  │   Managed Desktop   │  │   Remote + Relay   │
  │                     │  │                     │  │                    │
  │  ┌─────────┐        │  │  ┌───────────────┐  │  │  ┌──────────────┐  │
  │  │ CLI/App │        │  │  │  Electron     │  │  │  │  Firewall    │  │
  │  │  Mobile │◄────────┼─►│  │  + Daemon     │  │  │  │             │  │
  │  │  Web    │        │  │  │  (managed)    │  │  │  │  ┌────────┐  │  │
  │  └─────────┘        │  │  └──────┬───────┘  │  │  │  │ Daemon │  │  │
  │                     │  │         │          │  │  │  └───┬────┘  │  │
  │  127.0.0.1:6767    │  │    ┌────▼────┐     │  │  │     │       │  │
  │  Direct connection   │  │    │ Daemon  │     │  │  │  ┌──▼──────▼┐ │
  │                     │  │    │ (subproc)│     │  │  │  │ Relay   │ │
  │                     │  │    └─────────┘     │  │  │  │ Server  │ │
  └─────────────────────┘  └─────────────────────┘  │  │  └───┬────┘ │
                                                      │  │      │       │
  ┌─────────────────────┐  ┌─────────────────────┐  │  │  ┌──▼──────▼┐ │
  │   Marketing Site    │  │   Website Package    │  │  │  │ Client  │ │
  │                     │  │                     │  │  │  │ Channel │ │
  │  paseo.sh           │  │  TanStack Router    │  │  │  └─────────┘ │
  │  Cloudflare Works   │  │  + CF Workers       │  │  │              │
  └─────────────────────┘  └─────────────────────┘  │  │              │
                                                      │  │              │
                                                      └──┴──────────────┘
```

```
AGENT LIFECYCLE STATE MACHINE

  ┌─────────────┐
  │  starting   │
  └──────┬──────┘
         │ spawn
         ▼
  ┌─────────────┐     prompt      ┌──────────┐
  │   idle      │────────────────►│ running  │
  └──────┬──────┘                 └────┬─────┘
         │                             │
         │  turn complete              │ turn complete
         │  awaits next prompt         ▼
         │                    ┌──────────┐
         └────────────────────│  idle    │
                              └────┬─────┘
                                   │ error / done
                                   ▼
                              ┌──────────┐
                              │ closed   │
                              └──────────┘

  Timeline: append-only, epoch-based
  ┌──────┬──────┬──────┬──────┬──────┬──────┬──────┐
  │Epoch 1: run 1 events (items 1-42)           │
  ├──────────────────────────────────────────────┤
  │Epoch 2: run 2 events (items 43-89)          │
  └──────┴──────┴──────┴──────┴──────┴──────┴──────┘
```

```
DATA FLOW: creating & running an agent

  Client              Daemon Session           Agent Manager     Provider
   │                      │                        │               │
   │ CreateAgentRequest   │                        │               │
   ├─────────────────────►│                        │               │
   │                      │ create()               │               │
   │                      ├───────────────────────►│               │
   │                      │                        │ spawn agent   │
   │                      │                        ├──────────────►│
   │                      │                        │               │
   │                      │ AgentStreamEvent       │               │
   │                      │◄───────────────────────┤               │
   │                      │                        │               │
   │                      │ broadcast to           │               │
   │                      │ all subscribed clients │               │
   │                      │                        │               │
   │  agent_stream ──────►│                        │               │
   │  agent_stream ──────►│                        │               │
   │  ...                 │                        │               │
   │                      │                        │               │
   │                      │ AgentStreamEvent       │               │
   │                      │◄───────────────────────┤               │
   │                      │                        │               │
   │ agent_permission_    │                        │               │
   │ request ────────────►│                        │               │
   │                      │                        │ tool call     │
   │                      │                        ├──────────────►│
   │                      │                        │               │
   │  permission_response │                        │               │
   │◄─────────────────────┤                        │               │
   │                      │ grant/deny             │               │
   │                      ├───────────────────────►│               │
   │                      │                        │ continue...   │
```

```
PACKAGE LAYOUT

  packages/
  ├── server/          Daemon: agent lifecycle, WebSocket API, MCP server
  │   ├── providers/   Claude, Codex, OpenCode provider adapters
  │   ├── agent/       AgentManager, AgentStorage, MCP server
  │   ├── client/      Daemon client library
  │   └── relay-transport.ts  E2E relay transport
  │
  ├── app/             Mobile + web client (Expo/React Native)
  │   ├── contexts/    DaemonRegistry, Session
  │   ├── streams/     Timeline with compaction & dedup
  │   └── components/ UI components
  │
  ├── cli/             Command-line client (Commander.js)
  │   ├── agent/       agent ls/run/stop/logs/inspect/wait/send
  │   ├── daemon/      daemon start/stop/restart/status
  │   └── permit/      permit allow/deny/ls
  │
  ├── relay/           E2E encrypted relay (ECDH + AES-256-GCM)
  │   ├── client/      Client channel
  │   └── server/      Relay server
  │
  ├── desktop/         Electron desktop wrapper
  │   ├── daemon/      Bundled daemon management
  │   └── main/        Electron main process
  │
  ├── website/         Marketing site (paseo.sh)
  │   └── TanStack Router + Cloudflare Workers
  │
  ├── highlight/       Syntax highlighting utilities
  └── expo-two-way-audio  Audio library for voice features
```

```
COMMUNICATION PROTOCOL (WebSocket)

  Client ───────────────────────────────────────► Daemon

  Handshake:
    Client ── WSHelloMessage ─────────────────► │
    │                                        ◄── WSWelcomeMessage
    │                                          (sessionId, capabilities)

  Channels (binary multiplexing):
    Channel 0: Control messages (agent_update, agent_stream, etc.)
    Channel 1: Terminal data (stdin/stdout)

  Control message types:
    ◄── agent_update        (status, title, labels changed)
    ◄── agent_stream        (new timeline event)
    ◄── workspace_update    (workspace state changed)
    ◄── agent_permission_request  (tool call approval needed)
    ◄── agent_prompt_request    (awaiting user prompt)
    Client ── agent_prompt_response ──► (user response)
    Client ── permission_response ──► (approve/deny)

  Message format:
    ┌──────────┬──────────┬──────────────────────┐
    │ Channel  │  Flags   │     Payload          │
    │ (1 byte) │ (1 byte) │  (variable length)   │
    └──────────┴──────────┴──────────────────────┘
```
