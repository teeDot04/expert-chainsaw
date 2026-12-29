# Android agent workstation: build spec v2

## 0. How to drive AI Studio

1. Attach this file and the ACP v1 `schema.json` (from agentclientprotocol.com).
2. First prompt: **"Read the spec. Write no code. Return: file tree, dependency list with versions, every requirement you cannot meet and why, and open questions."**
3. Then: **"Implement phase N only. Obey section 14."** One phase per turn, fix before advancing.
4. After each phase, export, push, let CI build, test on the phone, paste failures back verbatim.

---

## 1. Product

A sideloaded, single-user Android app with two top-level experiences:

- **Agent:** coding agents working in real Linux projects, with terminal, diffs, approvals and parallel tasks.
- **Chat:** fast plain LLM chat that works even if the Linux runtime is not installed.

Targets: arm64-v8a, minSdk 26, Kotlin, Compose, one module, one activity.

**Non-goals v1:** iOS, Play Store, multi-user, cloud sync, controlling other Android apps, on-device model inference (use an external OpenAI-compatible localhost server).

**Priority when in conflict:** data safety > correctness > resilience to process death > UX > features.

## 2. Parity map

| Capability | Provided by | Phase |
|---|---|---|
| Agent loop, file edit, shell, search | Engine | 4 |
| Plan/act modes, reasoning effort, model choice | Engine, via ACP modes/config options | 4 |
| Subagents, skills, hooks, `AGENTS.md`, compaction, slash commands | Engine; app edits its config | 7 |
| Permissions | Engine asks, app decides | 4 |
| Checkpoints and rollback | **App** (shadow git) | 5 |
| Diff review | ACP diffs + **app** git diff | 5 |
| Parallel agents (manager view) | **App** (one process + git worktree each) | 6 |
| Plans, walkthroughs, screenshots with comments | **App** (artifacts) | 6 |
| Browser verification | **App** MCP server over WebView | 7 |
| Scheduled and headless runs | **App** | 8 |
| Build and test via GitHub Actions | **App** | 8 |

If an engine does not advertise a capability, hide or disable the control with the reason. Never emulate it silently.

## 3. Architecture

```
Compose UI ── ViewModels ── Repositories (Room, DataStore)
                               │
        ┌──────────────────────┼───────────────────────┐
   ChatService            AgentOrchestrator        AppMcpServer
   (direct HTTPS)              │                   (127.0.0.1 HTTP)
                         AcpClient × N  ◄── JSON-RPC over stdio
                               │
                   proot → Debian rootfs → engine process
```

Packages: `core/`, `data/`, `runtime/`, `acp/`, `engine/`, `chat/`, `agent/`, `git/`, `terminal/`, `mcp/`, `update/`, `ui/{theme,components,chat,agent,projects,settings}`.

## 4. Core interfaces

```kotlin
interface RuntimeManager {
    val state: StateFlow<RuntimeState>   // NotInstalled, Installing(pct), Ready, Broken(reason)
    suspend fun install(spec: RootfsSpec)
    fun spawn(cmd: List<String>, cwd: String, env: Map<String, String>): LinuxProcess
    suspend fun repair()
}

interface LinuxProcess {
    val stdin: OutputStream
    val stdout: InputStream
    val stderr: InputStream
    suspend fun await(): Int
    fun killTree()
}

interface EngineAdapter {
    val manifest: EngineManifest
    suspend fun install(progress: (String) -> Unit)
    fun launchCommand(): List<String>
    fun env(secrets: SecretStore): Map<String, String>   // only this engine's keys
    suspend fun writeConfig(project: Project, policy: PermissionPolicy)
}

interface AgentSession {
    val events: Flow<AgentEvent>
    suspend fun prompt(blocks: List<ContentBlock>): StopReason
    suspend fun cancel()
    suspend fun setOption(id: String, value: String)
}

sealed interface AgentEvent {
    data class Text(val delta: String) : AgentEvent
    data class Thought(val delta: String) : AgentEvent
    data class ToolStarted(val call: ToolCall) : AgentEvent
    data class ToolUpdated(val id: String, val patch: ToolPatch) : AgentEvent
    data class Plan(val entries: List<PlanEntry>) : AgentEvent
    data class Permission(val request: PermissionRequest,
                          val reply: CompletableDeferred<PermissionOutcome>) : AgentEvent
    data class Unknown(val raw: JsonObject) : AgentEvent   // log, never crash
}
```

## 5. Engines

Engines are data, loaded from `engines.json`: `id, name, installCmd, launchCmd, version, envKeys, configPaths`.

| id | launch | role |
|---|---|---|
| opencode | `opencode acp` | default, multi-provider |
| dsh | `dsh --profile acp` | DeepSeek Harness, experimental |
| goose | `goose acp` | alternative |
| codex | `codex-acp` | OpenAI models |
| claude | `claude-agent-acp` | Claude Code behaviour, API key |

Verify package names and flags when pinning. Versions are exact, never `latest`. Updating an engine installs beside the old one, runs a smoke test (`initialize` + `session/new`), then switches. Keep one rollback.

## 6. ACP client

- Target **ACP v1**. Isolate the wire codec so v2 can be added without touching UI.
- Newline-delimited JSON-RPC 2.0. stdout is protocol only; stderr goes to a ring-buffer log.
- Handle concurrent requests in both directions, ids of either type, unknown fields and methods.
- `initialize`: record `loadSession`, prompt, MCP and session capabilities, and `authMethods`.
- `session/new {cwd, mcpServers}` with absolute guest paths.
- `session/prompt` ends with a `stopReason`; render each one distinctly.
- `session/update`: message, thought, tool_call, tool_call_update, plan, commands, mode/config updates.
- `session/request_permission`: show the options the agent sent. On cancel, answer all pending requests with `cancelled`.
- Advertise client `fs` and `terminal` capabilities as false in v1.
- Persist every update as it arrives. After process death, rebuild the UI from Room, then `session/load` if supported (suppress duplicate replay). Otherwise mark the session read-only with "Continue in new session".

## 7. Runtime (edge cases are the point)

- proot, its loader and libs ship as `lib*.so` in `jniLibs/arm64-v8a`, injected by CI. `useLegacyPackaging = true`.
- Set `PROOT_LOADER` to the loader in `nativeLibraryDir` and `PROOT_TMP_DIR` to app cache. Android blocks `execve` on app-data files at targetSdk 29+. If guest exec still fails on the test device, report it; fallback is targetSdk 28 (acceptable for sideloading).
- Rootfs: **Debian arm64** (Ubuntu ships Chromium only as a snap). Pinned URL + SHA-256. Resumable download, safe extraction (reject `..`, absolute and escaping symlinks), preserve modes and links, atomic rename when complete.
- Android 12+ phantom process killer can SIGKILL child processes. Detect exit 137, explain, and link to the developer option that disables child process restrictions. Cap concurrent engines (default 2).
- Foreground service type `specialUse`. `dataSync` is time-limited on Android 15+.
- Wake lock only while a turn runs. Ask for battery-optimization exemption once, with rationale.
- Projects live in app storage. SAF folders are import/export only, since proot cannot use content URIs.

## 8. Safety

**proot is not a sandbox.** The agent runs with the app's UID.

- Bind only the rootfs and the active project. Never bind app databases or shared preferences.
- Keys: Android Keystore encrypted; injected as env vars per process; never written to the rootfs, logs or exports. Redact known key strings from all output.
- Treat repo content, web pages and MCP results as untrusted. No auto-approve for actions that follow web fetches.
- Policy per project: `Ask` (default), `AutoEdit`, `Auto`. Regardless of mode, when the engine asks, require a tap for: recursive delete, force push, history rewrite, pipe-to-shell, access outside the project, publishing.
- The app can only gate what the engine asks about. `writeConfig` must set each engine to ask for shell and writes. Show a warning if an engine cannot.

**Checkpoints:** separate git dir per project (`--git-dir=<private> --work-tree=<project>`). Commit before every prompt. Restore per turn or per file, after showing what will be lost. Do not touch the user's `.git`. Exclude ignored files and files over 20 MB, and say so.

## 9. Data

Room: `Project, Session(engineId, acpSessionId, status, worktree), Event(sessionId, seq, type, json), Checkpoint, Artifact, ArtifactComment, ChatThread, ChatNode(parentId), Provider, Schedule, RunLog`.
Versioned migrations only. Export a session as Markdown and JSONL.

## 10. Screens

**Chat.** Thread drawer with search. Streaming markdown, highlighted code with copy/wrap/save-to-project, LaTeX, image and file attachments, edit, regenerate, branch switcher, model sheet, token and cost per message, "Send to Agent". Providers: OpenAI-compatible, Anthropic Messages, Gemini. No Linux dependency.

**Agent home.** Manager list grouped Needs approval / Running / Done / Failed, each with project, engine, current step, elapsed time.

**Agent session.** Timeline of prose, collapsible thought, tool cards (icon, one-line summary, status; expands to args and output, truncated with "open full"), live plan checklist. Composer: `@file`, `/command`, attach, voice, mode chip, model chip, context meter if reported, send morphing into stop. Follow-ups typed mid-run are queued and visible.

**Approval sheet.** Exact command or diff, risk label, the agent's options. Also actionable from the notification for low-risk requests only.

**Review.** File list with +/- counts, unified diff, horizontal scroll, per-hunk revert, line comments collected into one follow-up prompt.

**Terminal.** Use Termux `terminal-view` + `terminal-emulator` (Apache-2.0), which handle the PTY. Tabs, pinch zoom, paste confirmation for multi-line, extra keys (Esc Tab Ctrl Alt arrows `| / -`). If AI Studio cannot resolve them, isolate behind `TerminalHost` and leave CI to add it.

**Files and git.** Tree, editor with highlighting and find, clone, status, stage, commit, branch, push, open PR.

**Preview.** WebView for localhost, console drawer, screenshot to artifact.

**MCP.** Add stdio or HTTP servers, test button, tool list, per-project enable. The app's own MCP server (HTTP, random bearer token, only if the engine supports HTTP) exposes `browser_open, browser_click, browser_type, browser_screenshot, browser_console, notify_user`.

**Schedules.** Prompt, project, engine, cadence, constraints (charging, unmetered), max duration. Unattended runs deny anything that would need a tap.

**Actions.** List workflows and runs, dispatch, stream status, fetch failed-step logs, "Fix with agent".

**Onboarding.** Add a key → try chat → optionally install runtime (show size) → install engine → open sample project.

Every screen defines loading, empty, error (with retry and copyable detail) and offline states.

## 11. Design system (Metrolist feel, no copied code or assets)

- Dynamic color; fallback seed `#7C5CFF`; dark-first; pure-black toggle.
- Radius: 28 sheets, 20 cards, 12 inner, full pills. Spacing: 4/8/12/16/24. Tonal elevation, no outlines or drop shadows.
- Collapsing large titles. Grouped list rows with 20 outer and 4 inner radius.
- Floating pill nav (64dp): Chat, Agent, Projects, Settings.
- **Run bar** (72dp) above nav: status shape, step text, progress, stop. Drag or tap expands to full session with shared-element motion, like a mini player. Swipe horizontally between running sessions.
- Motion: springs (damping 0.8, stiffness 380); respect reduced motion. Haptics on send, approve, finish.
- Mono font bundled, code size adjustable. Font scaling to 200% without clipping.
- Two-pane above 600dp. Edge-to-edge, predictive back, TalkBack labels, 48dp targets.
- Use expressive Material components only if available in a stable or explicitly approved version.

## 12. Updates and CI

- `versions.lock`: proot, rootfs, engines, each with URL and SHA-256.
- `build.yml`: fetch and verify native files, unit tests, lint, signed release APK, checksums, GitHub Release.
- `bump.yml`: daily, opens a PR when a pinned component has a new release. Never auto-merge. Ignore releases younger than 7 days.
- In-app updater: check own repo releases, verify SHA-256 and signing certificate, install through `PackageInstaller`.
- Monotonic `versionCode` from run number. Keystore only in Actions secrets, backed up offline.

## 13. Testing

- `FakeRuntimeManager` and `FakeAcpAgent` replaying JSONL transcripts: success, permission, cancel, malformed line, crash mid-tool, 10k-event flood.
- Unit: framing, correlation, policy classification, extraction attacks, checkpoint restore, secret redaction.
- UI: timeline with 2,000 items stays smooth (lazy, stable keys, batched deltas).
- Device matrix in README: Android version, install, engine smoke test, 30-minute background run.

## 14. Rules for the builder

- Full files. No TODOs, empty lambdas or fake success.
- Do not invent APIs, flags or packages. Unsure means say so and stub behind an interface that fails loudly.
- No NDK code.
- Do not change earlier public interfaces without stating why.
- End every turn with: **Done / Faked / Untested / Needs CI or device**.

## 15. Phases

| # | Build | Passes when |
|---|---|---|
| 1 | Theme, nav, run bar, all screens on fakes | Fake run streams and expands |
| 2 | Chat, providers, key storage, Room | History survives force-stop |
| 3 | Runtime installer, proot spawn, service | On device: `uname -a` and `apt update` work |
| 4 | ACP client, OpenCode adapter, approvals | On device: agent edits a file and runs a command after approval |
| 5 | Checkpoints, review, terminal, files, git | Rollback restores exact tree; `vim` usable |
| 6 | Parallel sessions, worktrees, artifacts, notifications | Two agents, one repo, no clobbering |
| 7 | MCP, app browser tools, skills/hooks/config editors | Agent opens a dev server and reads a console error |
| 8 | Schedules, Actions, updater, second engine | App updates itself; dsh or goose passes phase 4 |

Phase 3 is the biggest risk. If AI Studio cannot do it, prove it first in a small hand-built spike before phases 4 to 8.
