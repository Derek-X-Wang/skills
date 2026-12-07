# Antigravity CLI (`agy`)

Last verified: 2026-11-27 with `agy` 1.5.18, on the owner's Google subscription; the herdr-core terminal route on 2026-12-07 with `agy` 1.5.25. Since 2026-12-07 it is a normal worker route for personal and company work, never for reviews ([routing matrix](../routing-matrix.md#current-defaults)).

Treat Antigravity as a harness and the Google subscription as the entitlement. Only the Gemini worker model in the [routing matrix](../routing-matrix.md#current-defaults) is authorized on this route. The model list also shows Claude and GPT-OSS models. They draw on a separate Claude-and-GPT bucket of the same Google subscription, but the owner has not authorized them, so they are not a route.

## Detection

Verify the executable and version, and the live model list (`agy models`), at dispatch. The effort is part of the model id; take the id from the Gemini worker row and confirm the list shows it. Never print or persist a credential. The owner switched Google accounts on 2026-11-27: a model that the list does not show is unavailable, not renamed.

## One-shot print route

The proven route is a foreground, one-shot print run that the orchestrator owns and observes, like the [OpenCode one-shot route](opencode.md#one-shot-opencode-run-route). Read `agy --help` for the current flags.

Facts from the 2026-11-27 checks:

- JSON output gives `status`, `response`, `conversation_id`, token `usage`, and `denied_actions`. Success needs `status: SUCCESS`, the required response, and the expected repository evidence. An empty `response` with `denied_actions` is a blocked run, not a pass.
- Headless mode cannot ask for a permission. A tool call that needs one is denied at once and listed in `denied_actions`; the run does not hang. File edits ran under the accept-edits mode. Shell commands ran only when an allow rule in the session settings named them.
- The sandbox flag did not block network access. Treat network as on, and do not rely on that flag for an isolation guarantee.
- The worker's reply used the owner's verification-line format, so it loads the owner's global rules (the `~/.gemini/GEMINI.md` link). Still check each report against the dispatch's return format.
- Give an editing worker a dedicated worktree and the smallest allow list the task needs. Auto-approving every tool needs the owner's approval for that task.

Capture the `conversation_id` before you promise a follow-up. Verify that resuming by that id works before you rely on it.

## herdr-core terminal route

A persistent `agy` worker in a herdr-core (`hc`) terminal passed the [new-harness test](../routes.md#new-worker-harness) on 2026-12-07, within the herdr-core [registry](../../experimental.md#registry) limits. Gaps and their handling:

- **Debounce `blocked`.** It shows "Sign in required" as `blocked` for about 2 s at start. Treat `blocked` as real only when it lasts (the tested watcher waited 60 s).
- **Folder trust.** In a folder it has not trusted, it stops at "Trust this folder?" (`blocked`). That is the owner's prompt to answer: see [blocked workers](../../orchestration.md#blocked-workers).
- **Read results from files.** The terminal shows only the visible screen, not the history. Ask for a result longer than about 40 lines in a file or a commit, and read that.

## Quota

Read the pool from Orca's account surface (`result.rateLimits.antigravity` of `orca account list --json`; never print its account fields). It reports a five-hour and a weekly window for the Gemini models, and separate windows for the Claude and GPT models. `fuelcheck` returned no data for this pool on 2026-11-27. Apply the normal [capacity policy](../../capacity-and-fleet.md#pluggable-quota-observations) to the Gemini windows; a failed or stale reading is `unknown`.
