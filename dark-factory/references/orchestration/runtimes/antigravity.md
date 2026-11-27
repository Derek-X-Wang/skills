# Antigravity CLI (`agy`)

Last verified: 2026-11-27 with `agy` 1.5.18, on the owner's Google subscription. This route is experimental: its mode and limits are in the [registry](../../experimental.md#registry).

Treat Antigravity as a harness and the Google subscription as the entitlement. Only the Gemini trial model in the [routing matrix](../routing-matrix.md#current-defaults) is authorized on this route. The model list also shows Claude and GPT-OSS models; which entitlement pays for them is unverified, so they are not a route.

## Detection

Verify the executable and version, and the live model list (`agy models`), at dispatch. The effort is part of the model id; take the id from the Gemini trial row and confirm the list shows it. Never print or persist a credential. The owner switched Google accounts on 2026-11-27: a model that the list does not show is unavailable, not renamed.

## One-shot print route

The proven route is a foreground, one-shot print run that the orchestrator owns and observes, like the [OpenCode one-shot route](opencode.md#one-shot-opencode-run-route). Read `agy --help` for the current flags.

Facts from the 2026-11-27 checks:

- JSON output gives `status`, `response`, `conversation_id`, token `usage`, and `denied_actions`. Success needs `status: SUCCESS`, the required response, and the expected repository evidence. An empty `response` with `denied_actions` is a blocked run, not a pass.
- Headless mode cannot ask for a permission. A tool call that needs one is denied at once and listed in `denied_actions`; the run does not hang. File edits ran under the accept-edits mode. Shell commands ran only when an allow rule in the session settings named them.
- The sandbox flag did not block network access. Treat network as on, and do not rely on that flag for an isolation guarantee.
- The worker's reply used the owner's verification-line format, so it loads the owner's global rules (the `~/.gemini/GEMINI.md` link). Still check each report against the dispatch's return format.
- Give an editing worker a dedicated worktree and the smallest allow list the task needs. Auto-approving every tool needs the owner's approval for that task.

Capture the `conversation_id` before you promise a follow-up. Verify that resuming by that id works before you rely on it.

## Quota

No quota measurement yet. On 2026-11-27, `fuelcheck antigravity` returned no data because the Antigravity app was not running, and `fuelcheck gemini` was refused (403). Record the pool's usage as `unknown` until a check returns a measurement. Under [capacity policy](../../capacity-and-fleet.md#pluggable-quota-observations), the owner's 2026-11-27 registration is the policy grant for explicitly bounded provisional calls on this pool: one at a time, within the [registry](../../experimental.md#registry) limits. No sustained or parallel volume until usage is measured.
