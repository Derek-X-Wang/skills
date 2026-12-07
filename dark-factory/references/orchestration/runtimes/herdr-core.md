# herdr-core terminal layer (`hc`)

Last verified: 2026-12-07 with `hc` 0.1.21 to 0.1.23. Since 2026-12-07 it is a normal route, unattended runs included (owner decision, after it ran an always-on orchestrator unattended for several days on a remote machine, with workers on two other machines).

herdr-core runs programs and coding agents in persistent terminals. Any agent can start native CLI workers (Claude Code, Codex, OpenCode, `agy`) with `hc run --bg`, talk to them with `hc send`, and watch them with `hc ls`, `hc read` and `hc wait`. The owner can read or attach to any worker, or watch them in the Herdr desktop or mobile app. Read `hc --help` for current flags.

Verified for all four harnesses: launch, status, follow-up, read, stop with no process left, and the full [new-harness test](../routes.md#new-worker-harness), plus an end-to-end run. Also verified: recovery after a reboot, an agent resumed in a pinned session, `hc send --if idle`, and status polling every 30 s. Per-harness gaps live in [OpenCode](opencode.md#herdr-core-terminal-route) and [Antigravity](antigravity.md#herdr-core-terminal-route).

## Unattended runs

Unattended runs may use this route. Every rule of [unattended operation](../../unattended.md) and [blocked workers](../../orchestration.md#blocked-workers) still applies.

## Limits

- **Its own terminals only.** `hc` sees and controls only the terminals its own server runs. A worker in Orca or a plain terminal is outside its reach.
- **`hc send` targets a terminal, not a session.** It types into whatever program is in front. After a reboot, a kept terminal comes back as a plain shell, and the `hc` server starts only on the first `hc` command. Before you send, read the terminal and confirm that the agent, not a shell, is in front; restart the agent with its own resume option (for example a pinned session id). Use `hc send --if idle` so a note never lands in a busy agent.
- **A turn can finish between two polls.** The same state with a higher turn count is a finished turn.
- **Start-up screens.** Codex and Claude Code report no agent status on a start-up screen (folder trust, update, sign-in). A worker with no status for about 2 minutes may be waiting there: read its screen.
- **Claude Code can report done before its reply is on screen.** If the first read finds nothing, read again a minute later.

Upstream issues go to github.com/herdrdev/herdr-core, a third-party repo: draft them privately and file only with owner approval.
