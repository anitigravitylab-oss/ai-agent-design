# Claude Code Architecture

## Overview

This codebase is the TypeScript source snapshot for Claude Code, a Bun/Node-based coding-agent CLI that can run as an interactive Ink terminal UI, a non-interactive print/SDK runner, an MCP server, and a bridge-controlled remote worker. The core loop accepts user input, builds a `ToolUseContext`, streams Claude API messages, executes model-requested tools through a permission and hook pipeline, persists/restores session state, and renders results back to the CLI or structured transports (`src/entrypoints/cli.tsx:33`, `src/main.tsx:585`, `src/query.ts:219`, `src/Tool.ts:158`).

## Directory Map

`src/` has 35 direct child directories in this snapshot.

| Directory | Role |
| --- | --- |
| `src/assistant/` | Assistant-mode session helpers, currently session history support for assistant/remote flows (`src/assistant/sessionHistory.ts:1`). |
| `src/bootstrap/` | Process-wide runtime state such as session IDs, cwd/project root, token/cost counters, and startup state consumed by `main.tsx`, `query.ts`, and tools (`src/bootstrap/state.ts:1`). |
| `src/bridge/` | Remote-control bridge implementation: environment registration, polling for work, spawning child sessions, session ID compatibility, bridge UI/status, and REPL bridge helpers (`src/bridge/bridgeMain.ts:141`, `src/bridge/sessionRunner.ts:1`, `src/bridge/replBridge.ts:1`). |
| `src/buddy/` | Companion/buddy feature state, sprites, prompts, and notification hooks shown through REPL AppState fields (`src/state/AppStateStore.ts:162`, `src/buddy/companion.ts:1`). |
| `src/cli/` | Non-UI CLI utilities and handlers: background sessions, structured I/O, update logic, print output, transports, and command handlers (`src/cli/structuredIO.ts:1`, `src/cli/print.ts:1`, `src/cli/handlers/mcp.tsx:1`). |
| `src/commands/` | Built-in slash command implementations such as `/config`, `/doctor`, `/mcp`, `/memory`, `/review`, `/skills`, and `/vim`; registered centrally in `commands.ts` (`src/commands.ts:1`, `src/commands.ts:258`). |
| `src/components/` | Ink/React UI components used by the REPL: prompt input, messages, permission dialogs, task panels, feedback, spinners, and status elements (`src/components/PromptInput/PromptInput.tsx:1`, `src/components/Messages.tsx:1`). |
| `src/constants/` | Product, prompts, beta headers, XML tags, tool constants, and other shared constants (`src/constants/prompts.ts:1`, `src/constants/tools.ts:1`). |
| `src/context/` | React contexts for notifications, FPS metrics, mailbox, overlays, and other UI-level providers (`src/context/notifications.tsx:1`). |
| `src/coordinator/` | Coordinator/multi-agent mode helpers and restrictions used when feature-gated coordinator mode is active (`src/coordinator/coordinatorMode.ts:1`, `src/tools.ts:140`). |
| `src/entrypoints/` | Public process entrypoints: CLI bootstrap, MCP server, and SDK type/runtime surface (`src/entrypoints/cli.tsx:33`, `src/entrypoints/mcp.ts:35`, `src/entrypoints/agentSdkTypes.ts:1`). |
| `src/hooks/` | React hooks and tool/permission hooks for REPL behavior, MCP management, keybindings, IDE integration, queue processing, permissions, and voice (`src/hooks/useQueueProcessor.ts:1`, `src/hooks/useCanUseTool.tsx:1`). |
| `src/ink/` | Vendored/custom Ink renderer and terminal primitives: reconciler, DOM, layout, keyboard/paste/resize events, terminal output, hooks, and styling (`src/ink/ink.tsx:1`, `src/ink/render-node-to-output.ts:1`). |
| `src/keybindings/` | User keybinding schema, parser, resolver, defaults, provider setup, and display formatting (`src/keybindings/KeybindingProviderSetup.tsx:1`, `src/keybindings/resolver.ts:1`). |
| `src/memdir/` | Memory-directory helpers for persistent project/session memory integration (`src/memdir/memdir.ts:1`, `src/memdir/findRelevantMemories.ts:1`). |
| `src/migrations/` | Configuration/session migration utilities run during startup or settings handling (`src/migrations/migrateAutoUpdatesToSettings.ts:1`, `src/migrations/migrateReplBridgeEnabledToRemoteControlAtStartup.ts:1`). |
| `src/moreright/` | UI layout helper used to render some terminal content farther right without disturbing core prompt/message layout (`src/moreright/useMoreRight.tsx:1`). |
| `src/native-ts/` | TypeScript bindings/shims for native modules, including Yoga layout used by Ink (`src/native-ts/yoga-layout/index.ts:1`). |
| `src/outputStyles/` | Output style definitions and loading for model response formatting/personality (`src/outputStyles/loadOutputStylesDir.ts:1`). |
| `src/plugins/` | Built-in plugin registry and plugin command/skill integration (`src/plugins/builtinPlugins.ts:1`, `src/plugins/bundled/index.ts:1`). |
| `src/query/` | Query-adjacent helpers split out of the main query loop, including config, dependency injection, stop hooks, and token-budget handling (`src/query/config.ts:1`, `src/query/deps.ts:1`). |
| `src/remote/` | Remote session manager, WebSocket sessions, permission bridge, and SDK message adapter (`src/remote/RemoteSessionManager.ts:1`, `src/remote/SessionsWebSocket.ts:1`). |
| `src/schemas/` | Generated/shared schemas for hooks and SDK-facing types (`src/schemas/hooks.ts:1`). |
| `src/screens/` | Top-level Ink screens: main REPL, doctor screen, and resume conversation picker (`src/screens/REPL.tsx:572`, `src/screens/Doctor.tsx:1`). |
| `src/server/` | Detached/direct-connect session support and HTTP/unix-socket manager types (`src/server/createDirectConnectSession.ts:1`, `src/server/directConnectManager.ts:1`). |
| `src/services/` | Cross-cutting services: Claude API client, analytics/GrowthBook, MCP, compacting, LSP, voice, rate limits, plugins, settings sync, token estimation, and tool orchestration (`src/services/api/claude.ts:1`, `src/services/tools/toolOrchestration.ts:1`). |
| `src/skills/` | Skill loading/registration layer for bundled, file-based, plugin, dynamic, and MCP skills (`src/skills/loadSkillsDir.ts:1`, `src/skills/bundledSkills.ts:1`). |
| `src/state/` | AppState type/default store and React store provider used by the REPL (`src/state/AppStateStore.ts:89`, `src/state/AppState.tsx:1`). |
| `src/tasks/` | Background task abstractions for local agents, in-process teammates, remote agent tasks, and task display state (`src/tasks/types.ts:1`, `src/tasks/LocalAgentTask/LocalAgentTask.tsx:1`). |
| `src/tools/` | Built-in tool implementations and prompts: Bash, file read/edit/write, search, web, tasks, agents, teams, MCP wrappers, skills, worktrees, etc. (`src/tools.ts:1`, `src/tools/BashTool/BashTool.tsx:1`). |
| `src/types/` | Shared TypeScript domain types for commands, permissions, hooks, logs, IDs, plugins, and text input (`src/types/command.ts:1`, `src/types/permissions.ts:1`). |
| `src/upstreamproxy/` | Relay/proxy support for upstream service communication (`src/upstreamproxy/upstreamproxy.ts:1`, `src/upstreamproxy/relay.ts:1`). |
| `src/utils/` | Large utility layer: auth, config, filesystem, messages, permissions, session storage, system prompt construction, tool result storage, MCP helpers, telemetry, and shell helpers (`src/utils/messages.ts:1`, `src/utils/permissions/permissions.ts:1`). |
| `src/vim/` | Vim input mode implementation: motions, operators, text objects, transitions, and shared types (`src/vim/motions.ts:1`, `src/vim/operators.ts:1`). |
| `src/voice/` | Voice UI/control components around the lower-level voice service (`src/voice/voiceModeEnabled.ts:1`, `src/services/voice.ts:1`). |

## Module Dependency Diagram

```mermaid
flowchart TD
  CLI[src/entrypoints/cli.tsx] --> Main[src/main.tsx]
  Main --> REPL[src/screens/REPL.tsx]
  Main --> Print[src/cli/print.ts]
  Main --> MCPServe[src/entrypoints/mcp.ts]
  Main --> Server[src/server]
  REPL --> AppState[src/state/AppStateStore.ts]
  REPL --> Commands[src/commands.ts]
  REPL --> ToolsPool[src/tools.ts]
  REPL --> PromptSubmit[src/utils/handlePromptSubmit.ts]
  PromptSubmit --> ProcessInput[src/utils/processUserInput/processUserInput.ts]
  ProcessInput --> Query[src/query.ts]
  Query --> ClaudeAPI[src/services/api/claude.ts]
  Query --> ToolOrch[src/services/tools/toolOrchestration.ts]
  ToolOrch --> ToolExec[src/services/tools/toolExecution.ts]
  ToolExec --> ToolInterface[src/Tool.ts]
  ToolsPool --> BuiltinTools[src/tools/*]
  ToolsPool --> MCPTools[src/services/mcp/client.ts]
  Commands --> Skills[src/skills/loadSkillsDir.ts]
  Commands --> BundledSkills[src/skills/bundledSkills.ts]
  BridgeCLI[src/entrypoints/cli.tsx remote-control] --> Bridge[src/bridge/bridgeMain.ts]
  Bridge --> SessionRunner[src/bridge/sessionRunner.ts]
  Bridge --> ChildCLI[child claude --sdk-url]
  REPL --> ReplBridge[src/hooks/useReplBridge.tsx]
```

## Entry Points

### CLI

The executable entry is `src/entrypoints/cli.tsx`. It deliberately uses dynamic imports to keep fast paths cheap. `--version` returns before loading the full CLI; special paths dispatch to Chrome/MCP helpers, daemon workers, bridge mode, daemon mode, background sessions, template jobs, environment runners, and self-hosted runners (`src/entrypoints/cli.tsx:33`, `src/entrypoints/cli.tsx:43`, `src/entrypoints/cli.tsx:94`, `src/entrypoints/cli.tsx:116`). If no fast path matches, it starts early input capture and imports `src/main.tsx` (`src/entrypoints/cli.tsx:240`).

`src/main.tsx` initializes process safety and signal handling, rewrites special URL/assistant/SSH invocations, configures Commander, and registers the root `claude [prompt]` command (`src/main.tsx:585`, `src/main.tsx:602`, `src/main.tsx:968`). The root command supports interactive mode by default and print mode with `-p/--print` (`src/main.tsx:968`, `src/main.tsx:976`). In interactive mode it constructs REPL props and renders `REPL` via `replLauncher.tsx`; in print mode it bypasses the Ink UI and streams or prints structured output through `cli/print.ts` and structured I/O (`src/replLauncher.tsx:20`, `src/main.tsx:2584`, `src/cli/print.ts:1`).

### MCP

The MCP server entry is `startMCPServer(cwd, debug, verbose)` in `src/entrypoints/mcp.ts`. It creates a `@modelcontextprotocol/sdk` `Server`, exposes built-in tools from `getTools(getEmptyToolPermissionContext())`, converts Zod schemas to JSON Schema for `ListTools`, and handles `CallTool` by looking up the tool, validating input, building a minimal non-interactive `ToolUseContext`, then invoking `tool.call(...)` (`src/entrypoints/mcp.ts:35`, `src/entrypoints/mcp.ts:55`, `src/entrypoints/mcp.ts:86`, `src/entrypoints/mcp.ts:106`). The CLI command `claude mcp serve` is registered in `main.tsx` and calls this entrypoint (`src/main.tsx:3894`).

### SDK

The public SDK type surface lives in `src/entrypoints/agentSdkTypes.ts`. This file re-exports serializable core types, runtime types, settings types, tool types, control protocol types, and declares SDK functions such as `query`, `tool`, `createSdkMcpServer`, `unstable_v2_createSession`, `unstable_v2_resumeSession`, and `unstable_v2_prompt` (`src/entrypoints/agentSdkTypes.ts:1`, `src/entrypoints/agentSdkTypes.ts:39`, `src/entrypoints/agentSdkTypes.ts:112`). The implementations in this snapshot are declaration stubs that throw, so runtime SDK execution is wired by the packaged SDK/CLI bridge rather than this type file alone (`src/entrypoints/agentSdkTypes.ts:47`, `src/entrypoints/agentSdkTypes.ts:120`).

## Tool System

### Interface

Every tool conforms to the `Tool<Input, Output, Progress>` type in `src/Tool.ts`. A tool has identity and schema fields (`name`, optional `aliases`, `inputSchema`, optional `outputSchema`/`inputJSONSchema`), lifecycle methods (`call`, `description`, `prompt`), safety/permission methods (`validateInput`, `checkPermissions`, `isReadOnly`, `isDestructive`, `isConcurrencySafe`, `isOpenWorld`), display hooks (`renderToolUseMessage`, `renderToolResultMessage`, `userFacingName`, summaries), and runtime flags for MCP/LSP/deferred loading (`src/Tool.ts:362`, `src/Tool.ts:379`, `src/Tool.ts:397`, `src/Tool.ts:489`). `ToolUseContext` is the execution envelope passed to tools: it carries commands, tools, MCP clients/resources, model/thinking config, app-state accessors, file state cache, notifications, permission callbacks, and progress setters (`src/Tool.ts:158`).

`buildTool` fills safe defaults for common methods so individual tool files can stay focused on their behavior. Defaults are conservative for concurrency and read-only status: not concurrency-safe and not read-only unless explicitly overridden (`src/Tool.ts:721`, `src/Tool.ts:749`).

### Built-in Tools

`src/tools.ts` is the source of truth for built-in tool assembly. `getAllBaseTools()` returns the exhaustive feature/environment-dependent list; `getTools(permissionContext)` applies simple mode, deny-rule filtering, REPL-tool hiding, and `isEnabled()` checks; `assembleToolPool()` merges built-ins with MCP tools while keeping built-ins as the stable prefix for prompt-cache behavior (`src/tools.ts:198`, `src/tools.ts:269`, `src/tools.ts:329`).

Tools present in the base list or conditional branches include:

| Tool | Primary files | Notes |
| --- | --- | --- |
| Agent | `src/tools/AgentTool/AgentTool.ts`, `runAgent.ts` | Spawns subagents/agents and streams nested messages. |
| TaskOutput | `src/tools/TaskOutputTool/TaskOutputTool.ts` | Reads background task output. |
| Bash | `src/tools/BashTool/BashTool.ts` | Shell execution with bash permission/security helpers. |
| Glob / Grep | `src/tools/GlobTool/GlobTool.ts`, `src/tools/GrepTool/GrepTool.ts` | File discovery/search, omitted when embedded search tools are available (`src/tools.ts:207`). |
| ExitPlanMode | `src/tools/ExitPlanModeTool/ExitPlanModeV2Tool.ts` | Plan-mode exit and allowed prompt handling. |
| Read / Edit / Write / NotebookEdit | `src/tools/FileReadTool/FileReadTool.ts`, `src/tools/FileEditTool/FileEditTool.ts`, `src/tools/FileWriteTool/FileWriteTool.ts`, `src/tools/NotebookEditTool/NotebookEditTool.ts` | File and notebook operations. |
| WebFetch / WebSearch | `src/tools/WebFetchTool/WebFetchTool.ts`, `src/tools/WebSearchTool/WebSearchTool.ts` | Web retrieval/search. |
| TodoWrite | `src/tools/TodoWriteTool/TodoWriteTool.ts` | Todo state updates. |
| TaskStop | `src/tools/TaskStopTool/TaskStopTool.ts` | Stops background tasks. |
| AskUserQuestion | `src/tools/AskUserQuestionTool/AskUserQuestionTool.ts` | Interactive user-question tool. |
| Skill | `src/tools/SkillTool/SkillTool.ts` | Invokes slash-command skills. |
| EnterPlanMode | `src/tools/EnterPlanModeTool/EnterPlanModeTool.ts` | Switches to plan permission mode. |
| Config / Tungsten | `src/tools/ConfigTool/ConfigTool.ts`, `src/tools/TungstenTool/TungstenTool.ts` | Ant-only config and tmux/terminal capture tools (`src/tools.ts:221`). |
| LSP | `src/tools/LSPTool/LSPTool.ts` | Enabled by `ENABLE_LSP_TOOL` (`src/tools.ts:233`). |
| EnterWorktree / ExitWorktree | `src/tools/EnterWorktreeTool/EnterWorktreeTool.ts`, `src/tools/ExitWorktreeTool/ExitWorktreeTool.ts` | Enabled by worktree mode (`src/tools.ts:234`). |
| SendMessage | `src/tools/SendMessageTool/SendMessageTool.ts` | Routes messages to named agents/teammates. |
| TeamCreate / TeamDelete | `src/tools/TeamCreateTool/TeamCreateTool.ts`, `src/tools/TeamDeleteTool/TeamDeleteTool.ts` | Agent-swarm mode (`src/tools.ts:236`). |
| TaskCreate / TaskGet / TaskUpdate / TaskList | `src/tools/TaskCreateTool/*`, `src/tools/TaskGetTool/*`, `src/tools/TaskUpdateTool/*`, `src/tools/TaskListTool/*` | Todo/task v2 tools (`src/tools.ts:224`). |
| ToolSearch | `src/tools/ToolSearchTool/ToolSearchTool.ts` | Deferred tool discovery, included optimistically when tool search may be enabled (`src/tools.ts:255`). |
| ListMcpResources / ReadMcpResource / MCP / McpAuth | `src/tools/ListMcpResourcesTool/*`, `src/tools/ReadMcpResourceTool/*`, `src/tools/MCPTool/MCPTool.ts`, `src/tools/McpAuthTool/McpAuthTool.ts` | MCP resource and dynamic MCP tool wrappers. |
| Brief, Sleep, Cron, RemoteTrigger, Monitor, WebBrowser, Workflow, PowerShell, Snip, SyntheticOutput | Corresponding subdirectories under `src/tools/` | Feature-gated or environment-gated tools imported conditionally in `tools.ts` (`src/tools.ts:13`, `src/tools.ts:126`, `src/tools.ts:243`). |

### Execution Flow

The model returns `tool_use` blocks from the Claude API stream. `query.ts` collects those blocks and calls `runTools(...)` unless a streaming executor is already handling them (`src/query.ts:659`, `src/query.ts:824`, `src/query.ts:1382`). `runTools` partitions tool calls into concurrency-safe batches versus serial batches, runs safe batches with bounded concurrency, and applies any context modifiers after a batch (`src/services/tools/toolOrchestration.ts:17`, `src/services/tools/toolOrchestration.ts:70`, `src/services/tools/toolOrchestration.ts:109`).

Each individual tool call is handled by `runToolUse` in `toolExecution.ts`. That layer performs lookup, schema parsing, pre-tool hooks, permission decisions, telemetry, progress messages, actual `tool.call`, post-tool hooks, result storage/truncation, and error conversion into user/tool-result messages (`src/services/tools/toolExecution.ts:1`, `src/services/tools/toolExecution.ts:118`). The general permission decision function is passed in as `CanUseToolFn` and is backed in interactive mode by `useCanUseTool` and permission dialogs (`src/hooks/useCanUseTool.tsx:1`, `src/screens/REPL.tsx:2392`).

## Skill System

Slash commands and skills share the `Command` abstraction. Built-in slash commands are imported and memoized in `src/commands.ts`; `COMMANDS()` contains the core list, and `getCommands(cwd)` merges bundled skills, built-in plugin skills, filesystem skills, workflow commands, plugin commands, plugin skills, and built-ins, then applies availability and `isEnabled()` filters (`src/commands.ts:258`, `src/commands.ts:308`, `src/commands.ts:354`).

File-based skills are loaded by `src/skills/loadSkillsDir.ts`. `parseSkillFrontmatterFields` reads frontmatter such as description, `allowed-tools`, `argument-hint`, `arguments`, `when_to_use`, `model`, `disable-model-invocation`, `user-invocable`, hooks, `context: fork`, agent, effort, and shell settings (`src/skills/loadSkillsDir.ts:130`). `createSkillCommand` turns parsed markdown into a prompt command; on invocation it prepends the skill base directory, substitutes arguments, expands `${CLAUDE_SKILL_DIR}` and `${CLAUDE_SESSION_ID}`, and executes trusted inline shell snippets for non-MCP skills (`src/skills/loadSkillsDir.ts:294`, `src/skills/loadSkillsDir.ts:343`).

Bundled skills are registered programmatically through `registerBundledSkill`, which creates `Command` objects and optionally extracts reference files to a private bundled-skill directory on first invocation (`src/skills/bundledSkills.ts:25`, `src/skills/bundledSkills.ts:49`, `src/skills/bundledSkills.ts:91`). `initBundledSkills()` registers shipped skills such as update-config, keybindings, verify, debug, lorem-ipsum, skillify, remember, simplify, batch, stuck, and feature-gated skills like loop or Claude API (`src/skills/bundled/index.ts:19`).

Dispatch happens through normal command handling for user-entered slash commands and through `SkillTool` for model-invoked skills. `SkillTool` gathers local commands and MCP skills, validates that the named skill exists or can be loaded through experimental remote skill search, and then either executes inline command prompt content or forks an isolated subagent when the command has `context: 'fork'` (`src/tools/SkillTool/SkillTool.ts:78`, `src/tools/SkillTool/SkillTool.ts:332`, `src/tools/SkillTool/SkillTool.ts:581`, `src/tools/SkillTool/SkillTool.ts:623`). Forked execution uses `runAgent` with a prepared command context (`src/tools/SkillTool/SkillTool.ts:122`).

## Bridge System

The bridge path begins in the CLI bootstrap. When `BRIDGE_MODE` is compiled in and the user runs `claude remote-control`, `claude rc`, `claude remote`, `claude sync`, or `claude bridge`, `entrypoints/cli.tsx` enables config, checks OAuth login, GrowthBook gating, minimum version, and policy limits, then calls `bridgeMain(args.slice(1))` (`src/entrypoints/cli.tsx:94`, `src/entrypoints/cli.tsx:125`, `src/entrypoints/cli.tsx:151`).

`bridgeMain.ts` contains the long-running worker loop. `runBridgeLoop` maintains active sessions, session start times, work IDs, JWT ingress tokens, worktrees, timers, and completed work IDs (`src/bridge/bridgeMain.ts:141`, `src/bridge/bridgeMain.ts:160`). It polls the bridge API for work, heartbeats active work items, handles at-capacity behavior, decodes work secrets, optionally registers CCR v2 workers, creates per-session worktrees, spawns child Claude sessions through `SessionSpawner`, and reports completion or stop status back to the server (`src/bridge/bridgeMain.ts:604`, `src/bridge/bridgeMain.ts:786`, `src/bridge/bridgeMain.ts:923`, `src/bridge/bridgeMain.ts:977`).

Bridge communication is not a raw socket between the local CLI and web UI. The CLI registers/polls a remote bridge API; work items carry a secret/JWT; the spawned child receives SDK/CCR URLs and streams session events through the session ingress/remote infrastructure (`src/bridge/bridgeApi.ts:1`, `src/bridge/workSecret.ts:1`, `src/bridge/sessionRunner.ts:1`, `src/services/api/sessionIngress.ts:1`). The interactive REPL also has an always-on bridge surface controlled by `replBridge*` AppState fields and hooks like `useReplBridge` (`src/state/AppStateStore.ts:134`, `src/screens/REPL.tsx:742`, `src/hooks/useReplBridge.tsx:1`).

### Bridge Sequence

```mermaid
sequenceDiagram
  participant User
  participant CLI as entrypoints/cli.tsx
  participant Bridge as bridgeMain.ts
  participant API as Bridge API
  participant Child as spawned claude session
  participant Web as Web/Desktop client

  User->>CLI: claude remote-control
  CLI->>CLI: check auth, feature gate, version, policy
  CLI->>Bridge: bridgeMain(args)
  Bridge->>API: register environment/worker
  loop poll loop
    Bridge->>API: pollForWork(environmentId)
    API-->>Bridge: work item + secret/JWT
    Bridge->>Bridge: decodeWorkSecret, capacity/worktree checks
    Bridge->>Child: spawn claude with bridge/session args
    Child->>API: stream session events/results
    Web->>API: send prompt/control for session
    Bridge->>API: heartbeatWork(active work)
    Child-->>Bridge: exit/done callback
    Bridge->>API: complete/stop/archive work
  end
```

## UI Layer

The UI is an Ink/React terminal app. `src/ink/` provides renderer internals and terminal primitives, while application components live in `src/components/`. `replLauncher.tsx` mounts `<REPL {...replProps} />` (`src/replLauncher.tsx:20`). `REPL` is the central screen component and imports the prompt input, message list, permission dialogs, command queue, MCP manager hooks, IDE/remote/SSH hooks, task panels, and tool/query machinery (`src/screens/REPL.tsx:48`, `src/screens/REPL.tsx:58`, `src/screens/REPL.tsx:141`, `src/screens/REPL.tsx:154`, `src/screens/REPL.tsx:572`).

`REPL` reads much of its global state through `useAppState` selectors: permissions, verbosity, MCP state, plugins, agent definitions, file history, initial messages, tasks, elicitation queue, bridge flags, and overlays (`src/screens/REPL.tsx:618`). It combines base tools with MCP tools through `useMergedTools`, combines local/plugin/MCP commands through `useMergedCommands`, keeps the message transcript in local React state, and synchronizes durable/shared state through `setAppState` (`src/screens/REPL.tsx:811`, `src/screens/REPL.tsx:832`, `src/screens/REPL.tsx:1182`, `src/screens/REPL.tsx:1198`).

Submitting input flows through `handlePromptSubmit`, then `processUserInput`, then the query loop. `REPL` constructs the `ProcessUserInputContext` with current tools, commands, model, MCP clients, AppState accessors, message setters, permission handling, and notification callbacks (`src/screens/REPL.tsx:2392`, `src/screens/REPL.tsx:3490`, `src/utils/handlePromptSubmit.ts:140`, `src/utils/processUserInput/processUserInput.ts:85`). `Messages` renders the transcript and `PromptInput` handles editing modes, queued commands, keybindings, and active prompt state (`src/components/Messages.tsx:1`, `src/components/PromptInput/PromptInput.tsx:1`).

## State Management

The central state shape is `AppState` in `src/state/AppStateStore.ts`. It is mostly immutable (`DeepImmutable`) but explicitly permits mutable maps/objects where function-containing runtime state is needed, such as tasks and agent registries (`src/state/AppStateStore.ts:89`, `src/state/AppStateStore.ts:158`). AppState includes settings, model/session flags, permission context, bridge state, MCP connections/tools/commands/resources, plugin state, agent definitions, file history, attribution, todos, notifications, elicitation queue, thinking/prompt-suggestion flags, session hooks, tmux/browser panel state, skill improvement state, inbox, worker sandbox permissions, initial messages, and plan verification (`src/state/AppStateStore.ts:109`, `src/state/AppStateStore.ts:173`, `src/state/AppStateStore.ts:185`, `src/state/AppStateStore.ts:222`, `src/state/AppStateStore.ts:404`).

`getDefaultAppState()` builds initial values from settings and environment. It sets teammate plan mode when required, initializes bridge booleans to disconnected/disabled, creates empty MCP/plugin/notification queues, enables thinking and prompt suggestions from service defaults, and seeds task/file-history/attribution containers (`src/state/AppStateStore.ts:456`, `src/state/AppStateStore.ts:487`, `src/state/AppStateStore.ts:500`, `src/state/AppStateStore.ts:512`, `src/state/AppStateStore.ts:564`).

The store is exposed to React through `src/state/AppState.tsx`, while tool execution receives state through `ToolUseContext.getAppState` and `setAppState` (`src/state/AppState.tsx:1`, `src/Tool.ts:173`). This lets tools and services update shared UI/runtime state without coupling directly to React components.

## Services

`src/services/api/claude.ts` converts internal messages/tools/system prompts into Anthropic Beta Messages API requests, applies model/beta/effort/tool-search/context-management configuration, normalizes stream events, updates usage/cost/rate-limit state, and surfaces API errors (`src/services/api/claude.ts:1`). `src/query.ts` is the higher-level agent loop around that API service: it adds context, handles compaction, streams assistant messages, detects tool-use boundaries, executes tools, and yields messages back to UI/print/SDK consumers (`src/query.ts:219`, `src/query.ts:659`, `src/query.ts:1382`).

MCP services are concentrated under `src/services/mcp/`. `client.ts` supports stdio, SSE, streamable HTTP, WebSocket, and in-process transports; it builds MCP tool wrappers, handles OAuth/session expiry, resource/prompt listing, elicitations, output truncation/persistence, and optional MCP skills (`src/services/mcp/client.ts:1`, `src/services/mcp/client.ts:118`). `MCPConnectionManager.tsx` provides reconnect/toggle functions to the React tree via context and delegates connection lifecycle to `useManageMCPConnections` (`src/services/mcp/MCPConnectionManager.tsx:1`).

Tool services under `src/services/tools/` orchestrate tool concurrency, permission/hook execution, telemetry, and result conversion (`src/services/tools/toolOrchestration.ts:17`, `src/services/tools/toolExecution.ts:118`, `src/services/tools/toolHooks.ts:1`). Compacting services under `src/services/compact/` perform auto/micro/session-memory compaction and cleanup (`src/services/compact/compact.ts:1`, `src/services/compact/microCompact.ts:1`). LSP services manage language-server processes and diagnostics (`src/services/lsp/LSPServerManager.ts:1`, `src/services/lsp/LSPDiagnosticRegistry.ts:1`). Voice services handle push-to-talk recording through native audio capture or SoX/ALSA fallbacks and provide dependency/probe helpers (`src/services/voice.ts:1`, `src/services/voiceStreamSTT.ts:1`). Rate limiting is centralized in `rateLimitMessages.ts` and `claudeAiLimits.ts` (`src/services/rateLimitMessages.ts:1`, `src/services/claudeAiLimits.ts:1`). Analytics and feature flags live in `services/analytics` (`src/services/analytics/index.ts:1`, `src/services/analytics/growthbook.ts:1`).

## Data Flow

The normal interactive data path is:

1. User edits/submits text in `PromptInput` inside `REPL` (`src/components/PromptInput/PromptInput.tsx:1`, `src/screens/REPL.tsx:3490`).
2. `handlePromptSubmit` decides whether the input is a slash command, queued command, local JSX command, or model prompt, and delegates to input processing (`src/utils/handlePromptSubmit.ts:140`).
3. `processUserInput` runs user-prompt-submit hooks, expands references/attachments, builds messages, and calls `query(...)` with a `ProcessUserInputContext`/`ToolUseContext` (`src/utils/processUserInput/processUserInput.ts:85`, `src/utils/processUserInput/processUserInput.ts:490`).
4. `query.ts` builds system/user context, calls the Claude API streaming layer, yields assistant deltas/messages, and watches for `tool_use` blocks (`src/query.ts:219`, `src/query.ts:659`, `src/query.ts:824`).
5. Tool-use blocks are executed by `runTools` and `runToolUse`, which validate schemas, run permissions/hooks, call the selected tool, and emit tool-result/user/progress messages (`src/query.ts:1382`, `src/services/tools/toolOrchestration.ts:17`, `src/services/tools/toolExecution.ts:118`).
6. Tool results are appended to the conversation and the loop continues until the assistant stops, compacts, errors, or waits for more user input (`src/query.ts:1019`, `src/query.ts:1267`).
7. `REPL` receives yielded messages through its message handlers, updates local transcript state, updates AppState where needed, logs/persists session data, and renders via `Messages` (`src/screens/REPL.tsx:2578`, `src/screens/REPL.tsx:2619`, `src/components/Messages.tsx:1`).

```mermaid
flowchart LR
  User[User terminal input] --> PromptInput[src/components/PromptInput]
  PromptInput --> Submit[src/utils/handlePromptSubmit.ts]
  Submit --> Process[src/utils/processUserInput/processUserInput.ts]
  Process --> Query[src/query.ts]
  Query --> API[src/services/api/claude.ts]
  API --> Claude[Anthropic Messages API]
  Claude --> API
  API --> Query
  Query -->|assistant text| REPL[src/screens/REPL.tsx]
  Query -->|tool_use| Orchestrator[src/services/tools/toolOrchestration.ts]
  Orchestrator --> Executor[src/services/tools/toolExecution.ts]
  Executor --> Tool[src/tools/* via Tool.ts]
  Tool --> Executor
  Executor --> Query
  Query --> Messages[src/components/Messages.tsx]
  Messages --> Terminal[Ink terminal output]
```

## Development Navigation Notes

- To add a new built-in tool, implement it under `src/tools/<Name>Tool/`, export a `Tool` via `buildTool`, then include it in `getAllBaseTools()` or a feature-gated branch in `src/tools.ts` (`src/Tool.ts:758`, `src/tools.ts:198`).
- To add a slash command, create a command under `src/commands/` and add it to the `COMMANDS()` list in `src/commands.ts`; to add a skill, prefer a `SKILL.md` directory loaded by `loadSkillsDir.ts` or a bundled registration in `src/skills/bundled/index.ts` (`src/commands.ts:258`, `src/skills/loadSkillsDir.ts:367`, `src/skills/bundled/index.ts:19`).
- To debug model/tool behavior, start with `src/query.ts`, then follow into `src/services/api/claude.ts` for API payload/streaming and `src/services/tools/toolExecution.ts` for tool permissions/hooks/results (`src/query.ts:219`, `src/services/api/claude.ts:1`, `src/services/tools/toolExecution.ts:118`).
- To debug UI state, inspect `src/screens/REPL.tsx` selectors and `src/state/AppStateStore.ts` defaults before changing component-local state (`src/screens/REPL.tsx:618`, `src/state/AppStateStore.ts:456`).
