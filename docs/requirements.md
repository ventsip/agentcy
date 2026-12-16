# Software Requirements Specification (v1 — Finalized Scope)

> [!NOTE]
> Scoped and scenario-tested requirements for v1 of a self-hosted, team-oriented AI coding agent orchestrator (**Go** backend + **PostgreSQL** + **React/TypeScript** Agent Operations Console).

---

## 1. Product Vision & Scope

Build a self-hosted **AI Agent Execution Control Plane** that coordinates external coding CLI agents (**Claude Code** and **Gemini CLI** in v1) across a **fleet of execution machines/VMs** while fitting naturally into how engineers plan, code, and course-correct:
1. **Interactive Lead Sessions + Parallel Fleet Fan-Out**: Engineers can collaboratively define epics, explore code, break down tasks, and even implement core slices **inside an interactive Claude Code session**—running either **locally on their laptop** (connected via remote Orchestrator MCP) or **interactively in the browser on an execution VM**—while fanning out parallel subtasks to background VM workers.
2. **Tracker-native planning & mid-flight course correction**: Task breakdowns, dependencies (`blocks` / `is blocked by`), and progress tracking live directly in **Jira** (via a pluggable `WorkTracker` interface, extensible to **GitHub Issues** / **Linear**). When unexpected discoveries surface mid-implementation, agents pause for discussion, humans drop directly into the live transcript to collaborate, and Lead sessions update Jira breakdowns and steer sibling workers on the fly.
3. **Continuous multi-turn reactive sessions**: Both **Implementer agents** (iterating on code, Jira Q&A, CI failures, and PR feedback until merge) and **Persistent GitHub PR Reviewer agents** (reviewing initial diffs and incremental commits in one transcript until merge) run as event-driven sessions that release compute and subscription seats whenever idle.

### Target Deployment & Scale
- **Deployment model**: Single-team self-hosted control plane (5–50 developers) orchestrating a static pool of execution VMs, plus remote MCP connectivity for developers' local coding CLIs.
- **Concurrency target**: Dozens of concurrent active agent turns—plus hundreds of dormant `WaitingForEvent` / parked interactive sessions—across multiple VMs, epics, and repositories.
- **Primary interfaces**:
  - **Local CLI (via Remote Orchestrator MCP) & Browser Interactive Sessions**: Collaborative epic definition, initial implementation, and mid-flight orchestration.
  - **Jira & GitHub**: Source of truth for epics, stories, dependencies, async ticket Q&A, and PR code review/merge.
  - **Web Operations Console + API**: Runtime console for interactive VM sessions, live agent takeover/steering, risky-command approvals, shared epic channels, VM fleet ops, subscription pools, and cost/budget controls.

---

## 2. Functional Requirements

### FR-1: Tracker-Native Planning, Interactive Lead Sessions & Reactive Engine
- **Pluggable `WorkTracker` backend engine (Jira in v1; GitHub Issues / Linear extensible)**:
  - Used by the **Go control plane** for deterministic scheduling & lifecycle sync—normalizing: **(1) Epic/Parent grouping**, **(2) `BlockedBy` dependency checks**, **(3) deterministic status/PR-link transitions** (`Ready -> InProgress -> WaitingHuman -> InReview -> Done`), and **(4) comment webhooks** to wake dormant sessions.
  - **No duplicated internal DAG editor or custom Jira MCP wrapper**: Jira remains the single source of truth, and agents that create/edit tickets use the **native Atlassian/Jira MCP server** directly.
- **Three seamless ways to plan & kick off work**:
  1. **Local Laptop Interactive Session (Native Jira MCP + Remote Orchestrator MCP)**: Developers run `claude` (or `gemini`) locally connected to both the **native Jira MCP** (under their own Jira login) and the **Remote Orchestrator MCP**—exploring code interactively, creating/updating the Jira Epic and child tickets via native Jira MCP, implementing slices locally if desired, and marking remaining tickets `Ready` for VM workers.
  2. **Browser-Hosted Interactive VM Session**: Developers launch an interactive VM session from the Web Console (pre-wired with Native Jira MCP + Orchestrator MCP) to define the epic, publish Jira tickets, optionally implement part or all of the epic **in that exact same VM context**, and switch to **`Autonomous`** mode at any point.
  3. **Unattended Planner Trigger**: Labeling/transitioning a Jira Epic (e.g., `AI: Plan`) runs a background Planner session (with Native Jira MCP authenticated as a scoped Jira Bot) that inspects the repo and creates `Draft` child Jira tickets + `blocks` links for human review in Jira.
- **Mid-implementation discovery, interactive takeover & course correction**:
  - **Discovery escalation (`NeedsDiscussion`)**: Autonomous workers encountering architectural surprises invoke `request_discussion` on Orchestrator MCP—cleanly parking the turn (releasing their seat), mirroring the question to their Jira ticket, and alerting the Epic Channel and Slack.
  - **Drop-in interactive takeover**: From the Web Console, a developer can drop into **any** VM session, chat back-and-forth interactively **in its existing CLI transcript**, and switch it back to **`Autonomous`** mode.
  - **Lead-session course correction**: Interactive Lead sessions reshape Jira tickets/`blocks` links via **Native Jira MCP** and pause, resume, or steer sibling worker sessions via **Orchestrator MCP**.
- **Dependency-aware scheduling & session state machine**:
  - Dispatch `Ready` tickets when all upstream `is blocked by` tickets are `Done` (PR merged), alongside standalone webhook-triggered sessions (e.g., GitHub PR Reviews).
  - Persist states across `Queued`, `Running (Autonomous)`, `Running (Interactive)`, `NeedsDiscussion`, `WaitingForEvent` *(dormant; zero seat/slot usage)*, `AwaitingApproval`, `Paused`, `Completed`, `Failed`, and `Canceled`.
- **Event coalescing, stale-turn cancellation & loop guardrails**:
  - Debounce burst webhooks (e.g., rapid `git push` commits); cancel in-flight turns superseded by a newer SHA (preserving prior completed turns in the transcript) and resume cleanly on latest `HEAD`.
  - Filter self/bot events and enforce max automated iteration caps (CI/review-fix rounds, peer channel wakeups) before escalating to `NeedsDiscussion`.

### FR-2: External Coding CLI Supervision, Discovery & Single-Writer Locking (`claude` & `gemini`)
- **Pluggable `AgentAdapter` layer**: Wrap **Claude Code (`claude`)** and **Gemini CLI (`gemini`)** in both non-interactive structured turn mode and interactive terminal/chat mode.
- **Detached supervision & restart resilience**: Wrap active VM turns in a detached `agent-shim` so running agents survive both orchestrator and runner restarts without losing output or state.
- **Multi-turn `$HOME`-rooted persistence & multi-repo (`0..N` worktrees) support**:
  - Support launching sessions in `$HOME` (mirroring standard local CLI workflows) where a single session may dynamically create and work across **0, 1, or multiple Git worktrees and PRs spanning multiple repositories**.
  - Preserve native CLI session transcripts on the session's home VM across turns (`--resume <cli_session_id>`) and override default 30-day CLI transcript auto-deletion (`cleanupPeriodDays` / `sessionRetention`).
  - **Decoupled skills & memory**: Per-turn credential injection preserves the VM user's native `$HOME/.claude` and `$HOME/.gemini` (`CLAUDE.md`, `skills/`, `rules/`, `agents/`, auto-memory) untouched—so the orchestrator works out of the box without depending on any custom skills/memory sync subsystem (while remaining compatible with teams managing `$HOME` via a dotfiles/skills Git repo externally).
  - **Lean Postgres metadata (`sessions`, `session_turns`, `session_worktrees`)**: Store lightweight session/turn metadata, `0..N` repo/worktree/PR bindings, leases, and token/cost rollups in PostgreSQL while streaming `.jsonl` transcripts and terminal logs on demand from `orch-runner` on the home VM.
- **Fleet-wide session discovery (Control Plane, SSH, VS Code & Optional Laptop)**:
  - `orch-runner` discovers and indexes **all running and offline sessions** on Execution VMs (including SSH and VS Code Remote-SSH), inferring repo/worktree/PR bindings from transcript activity (`git worktree`, `EnterWorktree`, `gh pr`) rather than assuming startup `cwd` is a single repo.
  - Optional lightweight laptop hook (`orch laptop init`) reports developer laptop sessions once they touch a worktree matching a registered team `git remote`.
- **Single-writer transcript protection**:
  - Enforce a Postgres partial unique index (`one_active_turn_per_session`) for control-plane turns.
  - **Claude native lock**: Use `$HOME/.claude/sessions/` natively (keeping per-seat auth files isolated from `$HOME/.claude`) so Claude Code's built-in active-session registry prevents concurrent writes across orchestrated turns, SSH terminals, and VS Code Remote.
  - **Gemini lock parity**: `GeminiAdapter` enforces an equivalent OS `flock` lockfile per chat session JSON.

### FR-3: Multi-Machine Execution Fleet & Workspaces
- **Single fleet transport — Outbound Runner Daemon (`orch-runner`)**:
  - Single static Go daemon on each execution VM dials *out* to the orchestrator over authenticated TLS (NAT-friendly, zero inbound VM ports), with an optional one-time SSH bootstrapper (`orch vm bootstrap --ssh user@host`).
- **VM-pinned session lifecycle & initial VM placement (Homogeneous Fleet)**:
  - **Pinned home VM**: Once placed on Turn 1, a session (its worktrees, untracked build caches, and CLI transcript) stays **pinned to that VM** for its lifetime. If a VM permanently fails, humans can spawn a fresh replacement session on another VM seeded from pushed Git branches and PR/Jira history.
  - **Initial placement scheduler**: Late-bind `machine_id` when Turn 1 is ready to run across healthy, non-draining homogeneous VMs above minimum free-disk floor—scoring by free active slots (counting discovered external SSH/VS Code runs) and dormant pinned-session footprint, with **soft epic affinity** (co-locating sibling sessions of the same Epic on one VM while capacity permits, spilling over when busy, plus optional manual VM selection for interactive sessions).
- **Workspace isolation & lifecycle (v1 — Git Worktrees behind `WorkspaceProvider`)**:
  - Maintain base repo mirrors on each VM (`~/repos/...`) and isolated per-session **Git worktrees** (`~/worktrees/<session>/...`), retained across dormant/parked intervals and garbage-collected once the session reaches terminal completion. Extensible to Docker containers / cloud sandboxes in v2.

### FR-4: Multi-Subscription & Credential Pool Management
- **Multi-account pool (`claude` & `gemini`)**:
  - **OAuth CLI subscriptions**: Centrally stored (encrypted at rest) and leased with **strict `concurrency = 1` exclusive access** while active.
  - **API keys**: Centrally stored (encrypted at rest) with configurable **`concurrency = N`** active caps.
- **Per-turn & idle-parked credential leasing**:
  - Autonomous sessions acquire a seat lease **per active turn** and release it immediately upon entering `WaitingForEvent`, `NeedsDiscussion`, `AwaitingApproval`, or `Paused`.
  - **Interactive VM session inactivity parking**: Browser-based interactive VM sessions automatically park after **15–20 minutes of human inactivity**—wiping the ephemeral auth credential file while keeping the `$HOME` transcript intact, and **releasing the OAuth seat**—then re-lease any available seat and `--resume` when the developer sends their next message.
- **OAuth refresh sync & startup seat failover**:
  - Sync refreshed OAuth tokens back to the central encrypted store whenever a turn ends or parks.
  - **Startup auth failover**: If a leased OAuth seat fails immediately at turn startup due to expired auth, mark the seat `AuthExpired`, alert admins via UI/Slack, and **automatically retry startup on another healthy seat/API key**.

### FR-5: Slim Orchestrator MCP, Native External MCPs & Multi-Layer Communication
- **Slim Orchestrator MCP Server (strictly orchestrator-owned tools — zero duplicated Jira CRUD)**:
  - **Worker-scoped tools**: `epic_channel_read`, `epic_channel_post`, `request_discussion` *(parks session & mirrors question to bound Jira ticket)*, plus scoped PR Review tools for Reviewer sessions.
  - **Lead-scoped tools** (human-authenticated local laptop CLIs and interactive VM Lead sessions): `epic_sessions_status`, `worker_pause`, `worker_steer`, `worker_resume`.
- **Native Jira MCP + Configurable Per-Role External MCP Profiles**:
  - **Default v1 posture**: Attach the **native Atlassian/Jira MCP server** to **Laptop Lead**, **Interactive VM Lead**, and **Planner** sessions; keep unattended coding **Worker** sessions **credential-free for Jira** by default (the Go control plane injects Jira ticket context/comments into prompts and transitions statuses/PR links deterministically).
  - **Extensible per-role MCP config**: Support configurable external MCP attachments per role/repository so teams can optionally enable Native Jira MCP (using a scoped Jira Bot service account) on unattended coding Worker sessions without code changes.
- **Two complementary communication channels**:
  1. **Jira Ticket Comments**: Async Human <-> Agent progress milestones, PR links, and blocking questions (waking dormant sessions via webhook on human reply).
  2. **Epic-Scoped Shared Channel**: Live cross-VM Agent <-> Agent + Human technical feed (streamed in Web Console and accessible via Orchestrator MCP from both VM agents and local laptop CLIs). `@mentions` wake idle VM peers via `--resume` or queue for active turn boundaries (with wakeup loop caps).

### FR-6: Continuous Implementer (Multi-Repo) & Persistent PR Review Workflows
- **Target branch strategy**: PRs target `main` by default, or an optional `feature/<epic-key>` branch (per affected repo) for atomic multi-task epics.
- **Continuous Implementer Session Lifecycle (supports `1..N` repos/PRs per session)**:
  - Creates dedicated worktree(s) across one or more repositories, opens GitHub PR(s), links all PRs to Jira (`In Review`), releases its seat, and enters `WaitingForEvent`.
  - Wakes (`--resume`) on **CI check failures** or **PR review feedback / `REQUEST_CHANGES`** on *any* of its open PRs, **Jira comment replies**, or **Epic Channel `@mentions`**; marks `Completed` and cleans up worktrees once **all** linked PRs are merged (moving Jira to `Done` and unblocking downstream tickets).
- **Persistent PR Reviewer Session Lifecycle**:
  - Triggered on `pull_request.review_requested` (human or agent PRs); reviews repo + diff in a dedicated worktree, posts inline comments via a **dedicated Reviewer GitHub App/Bot identity**, records `last_reviewed_sha`, releases seat, and enters `WaitingForEvent`.
  - Wakes (`--resume`) on **new commits pushed**, **author thread replies**, and **re-review requests**; submits `APPROVE` when concerns are resolved and tears down on `pull_request.closed`.

### FR-7: Configurable Human-in-the-Loop (HITL) Governance
- **Interactive mid-run risky-command gates (with seat-starvation protection)**:
  - CLI pre-tool hooks (`claude`/`gemini`) intercept configured risky commands and alert the Console Approval Inbox + Slack.
  - Block live for **5–10 minutes** for quick approval; on timeout, park the turn in `AwaitingApproval` (**releasing the OAuth seat**) and `--resume` with an allow-token once approved.
- **Optional milestone gates & live takeover**: Configurable Pre-PR / Pre-Approve / Pre-Merge gates, plus instant Pause, Steer, or full Interactive Takeover on any VM session.

### FR-8: External Developer Tool Integrations
- **GitHub**: GitHub OAuth login (with org/team allowlist) + personal MCP tokens for local laptop CLIs; repo mirror/worktree management; branch/PR/CI webhooks; dedicated Reviewer GitHub App/Bot identity.
- **Jira (`WorkTracker` backend + Native Jira MCP)**: Go backend handles webhooks + deterministic dependency scheduling, status transitions, multi-PR linking, and comment wakeups; interactive/Planner agents use Native Jira MCP directly.
- **Outbound Slack / Discord / Generic Webhooks**: Deep-linked alerts for `NeedsDiscussion` escalations, risky-command approvals, ticket questions, failed/loop-capped sessions, expired OAuth seats, and budget limits.

### FR-9: Observability & Budget Controls
- **Focused Agent Operations Console**: Active/dormant/interactive session console (showing `0..N` linked worktrees/PRs per session), browser-based Interactive VM Session launcher & takeover view (`xterm.js` + structured timeline + mode toggle), Approval Inbox, Live Epic Channels, and Fleet/Subscription dashboards.
- **Usage & budget enforcement**: Track tokens, runtime, and USD cost (API keys) / token usage (OAuth seats) across all turns of a session and across an Epic; enforce per-session and per-epic soft warnings and hard pause caps.

---

## 3. End-to-End Reference Scenarios

### Scenario A: Persistent GitHub PR Code Review Automation
1. **Trigger & Turn-1 Placement**: A developer (or coding agent) requests review on GitHub PR `#205` (`pull_request.review_requested`). The orchestrator creates a Reviewer session, late-binds it to a healthy VM (`VM-1`), leases an available subscription (`Claude-Seat-1`), and checks out PR `HEAD` (`sha_1`) in a dedicated worktree.
2. **Initial Full-Context Review & Seat Release**: The Reviewer agent explores surrounding callers, types, and tests in the repo, posts inline line-level comments + a `REQUEST_CHANGES` or `COMMENT` summary via the **dedicated Reviewer GitHub App identity**, records `last_reviewed_sha = sha_1`, wipes its ephemeral auth file, **releases `Claude-Seat-1` immediately**, and enters `WaitingForEvent` (pinned to `VM-1`).
3. **Incremental Re-Review in the Same Transcript**:
   - Hours or days later, the author pushes `sha_2` (`pull_request.synchronize`) or replies to a review thread. *(If rapid pushes arrive while a review turn is already running on `sha_1`, the orchestrator debounces, cancels the stale in-flight turn preserving prior turns, and restarts on latest `HEAD`.)*
   - `VM-1` fetches `sha_2`, leases **whichever healthy seat is free now** (e.g., `Claude-Seat-2`), and runs `claude --resume <cli_session_id>` with the incremental delta (`sha_1..sha_2` + thread replies) so the agent remembers its prior reasoning without re-reviewing from scratch.
4. **Approval & Teardown**: Once all concerns are resolved, the agent submits formal `APPROVE` and returns to `WaitingForEvent` (re-verifying if post-approval commits land). When `pull_request.closed` (merged/closed) arrives, the session marks `Completed` and cleans up its worktree.

### Scenario B: Interactive `$HOME` Epic Planning, Partial Implementation & Fleet Fan-Out
1. **Interactive Exploration from `$HOME`**: An engineer starts `claude` in `$HOME`—either on their **local laptop** or in a **Browser-Hosted Interactive VM Session**—connected to **Native Jira MCP + Slim Orchestrator MCP**.
2. **Multi-Repo Breakdown Published to Jira**: After exploring both `backend-api` and `frontend-web` interactively with Claude, the engineer asks Claude to publish Epic `PROJ-410`, child Stories `PROJ-411..413`, and `blocks` dependency links directly to Jira via **Native Jira MCP**.
3. **Same-Session Implementation + Parallel Fan-Out**:
   - Because the interactive session already holds full design context, the engineer keeps working **in that exact same session**—creating dedicated worktrees in one or both repos (`~/worktrees/...`) to build the foundational contract (`PROJ-411`), while marking `PROJ-412` and `PROJ-413` `Ready for AI` so background VM workers pick them up once unblocked.
   - If running as a Browser Interactive VM Session: walking away for **15–20 minutes** automatically parks the session and **releases the OAuth seat** (transparently re-leasing a seat and `--resume`-ing on the next message), or the engineer clicks **Switch to Autonomous** so the VM session finishes pushing PR(s), CI fixes, and review rounds unattended.

### Scenario C: Parallel Jira Epic Execution, Mid-Flight Discovery, Risky-Command Gate & Seat Failover
1. **Soft-Affinity Dispatch & Startup Seat Failover**:
   - Once `PROJ-411` merges (`Done` in Jira), `PROJ-412 (Backend)` and `PROJ-413 (Frontend)` become unblocked. The placement scheduler co-locates them on `VM-2` via **soft epic affinity** (spilling over to `VM-3` if `VM-2` slots are full) and transitions Jira to `In Progress`.
   - `PROJ-413` leases an OAuth seat whose token expired overnight (`AuthExpired` on startup). Instead of failing the ticket, the orchestrator marks that seat unhealthy, alerts Slack/UI, and **transparently retries startup on another healthy seat**.
2. **Cross-Agent Coordination & `NeedsDiscussion` Course Correction**:
   - Sibling workers coordinate API payloads on the **`PROJ-410` Shared Epic Channel** (`@mentions` wake dormant peers or queue for active turn boundaries).
   - `PROJ-412` hits an unexpected legacy DB constraint and calls `request_discussion` on Orchestrator MCP—cleanly parking into `NeedsDiscussion` (**releasing its seat**), mirroring the question onto Jira `PROJ-412`, and alerting Slack.
   - The engineer **drops interactively into `PROJ-412`'s live transcript** in the Web Console (or steers from their laptop Lead session), agrees on an HTTP 202 async polling design, updates `PROJ-413`'s Jira spec via Native Jira MCP, steers `PROJ-413` via Orchestrator MCP, and resumes `PROJ-412` in `Autonomous` mode.
3. **Risky-Command Hook with Seat-Starvation Timeout**:
   - During local migration testing, `PROJ-412` runs a command matching a risky pattern (`DROP TABLE ...`). The CLI pre-tool hook blocks live for **5–10 minutes** and alerts Slack/Console. If the engineer is away, the hook times out cleanly into `AwaitingApproval` (**releasing the exclusive OAuth seat**) and automatically `--resume`s with an allow-token once approved later.
4. **Multi-Repo Post-PR Loop to Merge**:
   - Each Implementer opens `1..N` GitHub PRs (to `main` or `feature/proj-410`), transitions Jira to `In Review`, releases its seat, and enters `WaitingForEvent`.
   - When CI fails or a Reviewer (human or Scenario A's AI Reviewer) requests changes on *any* linked PR, the Implementer wakes (`--resume`) to push fixes (bounded by max automated round caps). Once **all** linked PRs merge, the session cleans up its worktrees, transitions Jira to `Done`, and unblocks downstream tickets.

### Scenario D: External SSH / VS Code Session Discovery & Single-Writer Transcript Protection
1. **Out-of-Band Launch**: An engineer connects directly to `VM-2` via SSH or VS Code Remote-SSH, starts `claude` in `$HOME` without using the Web Console, and creates worktrees in two repositories.
2. **Automatic Discovery**: `orch-runner` detects the running session via `$HOME/.claude/sessions/` and parses transcript tool activity (`git worktree` / `EnterWorktree` / `gh pr`) to list the session in the Web Console as `Running (External)` with its linked repos/PRs—counting it toward `VM-2`'s active concurrency load.
3. **Single-Writer Safety**: While the engineer's SSH/VS Code process is attached, Claude's native `$HOME/.claude/sessions/` lock (and `GeminiAdapter`'s `flock` + Postgres `one_active_turn_per_session`) prevents any orchestrated wakeup from double-writing to the transcript—queuing incoming webhooks cleanly until the external process exits.

---

## 4. Non-Functional Requirements

| Category | Requirement |
| :--- | :--- |
| **Reliability & Crash Recovery** | Lean metadata (`sessions`, `session_turns`, `session_worktrees`), external bindings, epic channels, approvals, and seat leases persist in PostgreSQL; native CLI transcripts persist on their pinned home VM. Restarts cleanly reconcile active `agent-shim` processes across all VMs. |
| **Streaming & Interactive Latency** | Low-latency (<100ms overhead) bidirectional PTY/chat streaming for interactive browser VM sessions, and sub-second fan-out of structured events and epic-channel messages. |
| **Security & Privilege Separation** | AES-256-GCM encrypted central secret store; ephemeral per-turn auth credentials wiped on park/exit without clobbering `$HOME/.claude` or `$HOME/.gemini`; scoped Orchestrator MCP tokens (**Lead** vs. **Worker**); credential-free Jira default for unattended coding workers; distinct Author vs. Reviewer GitHub App identities; TLS for `orch-runner` and remote MCP. |
| **Deployability** | Single Go control-plane binary (embedded React UI + slim remote MCP endpoint) + PostgreSQL via Docker Compose; single static `orch-runner` + `agent-shim` binary for execution VMs (+ optional SSH bootstrapper). |
| **Extensibility** | Clean Go interfaces (`WorkTracker`, `AgentAdapter`, `WorkspaceProvider`, `VcsProvider`, `Notifier`) + configurable per-role external MCP attachments. |

---

## 5. Explicitly Deferred to v1.5 / v2

- **Cross-VM session mobility & laptop-to-VM transcript teleportation** (sessions stay pinned to their home VM for their lifetime; if a VM dies permanently, a fresh session can be spawned on another VM from Git/PR/Jira history).
- **Built-in skills/memory Git-sync subsystem** (orchestrator preserves native `$HOME/.claude` and `$HOME/.gemini` untouched; teams may optionally sync `$HOME` config externally via Git/dotfiles without orchestrator coupling).
- **Internal DAG builder / Jira clone UI & custom Jira MCP CRUD wrappers** (eliminated in favor of Native Jira MCP + backend `WorkTracker` sync).
- **GitHub Issues & Linear `WorkTracker` adapters** (`WorkTracker` interface built in v1; Jira shipped first).
- **Docker container & cloud sandbox drivers** (`WorkspaceProvider` interface built in v1; Git worktrees shipped first).
- **SSH runtime transport, Automated Stacked PRs, Interactive Slack buttons, and Mid-turn rate-limit seat migration**.

---

## 6. Finalized Decisions Summary

| Area | Final v1 Decision |
| :--- | :--- |
| **Stack & Lean Storage** | Go backend + **very lean PostgreSQL** (`sessions`, `session_turns`, `session_worktrees` for `0..N` repos/PRs per session) + React/TypeScript Console; `.jsonl` transcripts remain on their home VM |
| **`$HOME` Workflow & Multi-Repo** | Sessions can start in `$HOME` and create **multiple worktrees/PRs across repos** in one session; native `$HOME/.claude` & `$HOME/.gemini` skills/memory stay untouched and decoupled |
| **Interactive Planning & Coding** | **Both** local laptop `claude` (with **Native Jira MCP + Slim Orchestrator MCP**) AND **browser-hosted interactive VM sessions** (which can toggle directly to `Autonomous` mode) |
| **MCP Division of Labor** | **Native Jira MCP** for Lead/Planner ticket CRUD (optional config toggle to enable on Workers later); **Slim Orchestrator MCP** strictly for Epic Channel, `request_discussion`, and Lead worker pause/steer; **Go `WorkTracker`** for deterministic Jira webhooks/status sync |
| **Mid-Flight Course Correction** | Workers escalate discoveries via **`NeedsDiscussion`**; humans **drop into any VM session interactively** to chat/adjust; Leads reshape Jira via Native Jira MCP & steer sibling workers via Orchestrator MCP |
| **First-class CLIs & Locking** | Claude Code (`claude`, using native `$HOME/.claude/sessions/` lock) and Gemini CLI (`gemini`, with OS `flock` parity) + full discovery of SSH / VS Code / optional laptop sessions |
| **Continuous Sessions** | Implementers (`1..N` PRs) and PR Reviewers share `Running <-> WaitingForEvent` (`--resume`) lifecycle until all linked PRs merge |
| **Fleet, Pinning & Placement** | Outbound `orch-runner` daemon; homogeneous VMs; **sessions pinned to home VM**; late-bound Turn-1 placement with **soft epic affinity** + active/dormant load balancing |
| **Multi-Subscription Pool** | Central encrypted store; `concurrency = 1` OAuth seat / `concurrency = N` API key leases released on dormancy + **15–20 min idle parking for interactive VM sessions** + **startup `AuthExpired` failover** |
| **Risky-Command Gates** | Pre-tool CLI hook blocks live for **5–10 min**; on timeout, parks in `AwaitingApproval` (**releasing OAuth seat**) and `--resume`s once approved |
| **GitHub Identities** | Separate Coding Author vs. Reviewer GitHub App/Bot identities + scoped PR Review MCP tool |
