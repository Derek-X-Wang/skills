# Capacity and fleet

Read before allocating factory capacity or choosing a new route. [Routing matrix](orchestration/routing-matrix.md) holds the current model defaults and the quota rules tied to roles; this file owns quota observation, reserves, pacing, sprints and reset credits.

## Keep the layers separate

| Layer | Meaning |
| --- | --- |
| Entitlement | Subscription, API allowance, or local compute source actually charged |
| Provider | Organization that supplies a model |
| Gateway | Access route serving models from one or more providers |
| Model | Intelligence selected for a role |
| Harness | Agent loop, tools, context, and permission system |
| Session | One running model/harness in a checkout |
| Host | UI or terminal environment displaying sessions |
| Control plane / route | Supported session lifecycle capability / connection to an executor |
| Machine / state affinity | Execution location / required login, profile, tab, desktop, or other retained state |

A model provider does not identify the charged entitlement. A gateway catalog does not prove a model's tools, quota, permission, or harness support. Providers and gateways are extensible inventory records, not hardcoded integrations. A route on another machine remains unverified until checked; copying configuration does not establish readiness.

## Static capability inventory versus live observation

Use the [OS-owned shared Fleet](shared-fleet.md): machine capabilities, allowed executors, route mechanics references, network/disclosure boundaries and state affinity belong to its registry; current availability, readiness and quota belong to its timestamped observations or declared live sources. Installed, exposed, running, connected, and targetable are different states. Refresh affected observations through the authorized publisher/source after a session/harness/machine change, disconnect, rate-limit event, reset, or meaningful consumption. Reuse sufficiently fresh evidence; do not poll every worker by ritual.

Use [UI routing](computer-use.md) for authenticated surfaces. Persistent authenticated state is a retained resource with an owner and affinity, not a disposable worker cache. Never copy cookies, credentials, profile files, or private page contents to make another machine appear equivalent.

wefty may supply compute or a Computer Seat when its operational contract is verified. Seshloom may transport scoped messages. Their existence does not establish remote harness/UI readiness, authority, or an unattended return path. Use operational sources for commands and lifecycle; document missing capability without inventing a new service.

## Pluggable quota observations

Select a supported, authorized adapter for each entitlement. Orca's public account surface is a previously proven starting adapter when locally available; it is not a permanent requirement. A provider's supported quota API, an exposed tool, or another explicitly authorized adapter can fill the same contract. Read its current operational guidance before use. Do not add authentication scrapes, credential-store reads, purchases, installs, or broad session-log collection merely to fill missing data. A source must identify the pool it measures and its freshness semantics.

Record short-window, weekly, monthly, model-specific, and shared pool limits where applicable. Use `unknown`, not zero or healthy, for missing/stale/failed measurements. A current weekly observation cannot override an unknown or exhausted applicable short window. Evaluate every applicable constraint and reserve; percentages from different plans are not comparable token budgets. Readiness and usage are independent: a live route may have no capacity, and spare quota may have no eligible route.

Policy declares a normal interactive reserve **per entitlement/pool** in the same unit as its observation. Before admission, account for estimated task use, concurrent commitments, all applicable limits, and the protected reserve. An unconfigured reserve or estimate is not unlimited capacity. Under unknown usage, permit only an explicitly bounded provisional call when policy grants it; no sustained or parallel volume until relevant capacity is verified. Otherwise select another eligible route or park. User reports of near-exhaustion invalidate contradictory old headroom. Fixed freshness intervals, reserve percentages, thresholds and concurrency limits come from approved policy and relevant evidence, not invented defaults.

## Normal-mode pacing

At admission and material capacity changes, calculate each applicable pool's usable current allowance: remaining allowance minus protected interactive reserve minus **unconsumed** in-flight commitments, floored at zero. Subtract only commitments not already reflected in that observation. Estimate candidate task costs or recent consumption in that pool's own units, with source, age, uncertainty, and baseline. Treat short/weekly/model/shared pools as simultaneous constraints on the same task, not additive capacity; never compare percentages across plans or count the same consumption twice through rate and task estimates.

Use verified time until that pool's reset to judge the pace; a [planned redemption](#banked-reset-credits) can move that horizon earlier. Usable allowance divided by time remaining is a rough planning comparison, not a spending target or promised throughput. Compare it with empirical recent consumption and reasonable bounded task estimates. With ample usable allowance, a nearer reset and useful independent backlog can justify more admissions or concurrency up to configured machine, route, review, project, and run-window limits. With the same allowance but a distant reset, or a recent pace that would exhaust it before reset, reduce or pause new admissions, serialize more work, or select another eligible entitlement. The most restrictive applicable pool/gate wins. Keep protected reserve even just before reset; only an explicit scoped sprint releases it.

Unknown/stale reset time, consumption, or task costs establish no sustainable parallel pace: use only policy-authorized bounded provisional work, or park/select a verified alternative. Do not project future allowances beyond what [banked reset credits](#banked-reset-credits) permits, invent task costs from model rankings, weaken checks/review, or create work to consume capacity. Slow **new** admissions; useful in-progress writers retain their budgets and safe checkpoint rules rather than being killed to meet a forecast.

Record the selected admission/concurrency decision, reason, per-pool usable allowance and time-to-reset evidence, cost/rate assumptions, binding limits, and next reevaluation condition in private state. Reevaluate after meaningful consumption, task completion/cost change, quota/reset/readiness changes, sprint expiry, and every manual resume; a saved fast mode is not permission to continue it. These are manager decisions under existing authority, not a new timer, forecast engine, or scheduler.

## Timed sprint and resets

A sprint is explicit owner authorization naming entitlement/pool IDs and either an absolute expiry with timezone or one specific reset occurrence with an absolute expected time and observation condition. Record it, with its reserve override and authority reference, only in the [shared sprint record](#shared-sprint-record). Validate the expiry before each admission and after wake/resume; the earlier configured stop condition wins if both exist. On expiry, a delayed/unknown selected reset, or uncertain clock/reset evidence, restore the normal reserve and admit no work using the released capacity. Checkpoint or finish already admitted work only under its recorded budget; a sprint cannot exempt it from hard caps. Never roll a selected reset forward to the next cycle automatically.

A sprint can release interactive reserve only for its named pools. Unnamed pools retain theirs. It does not expand paid spend, scope, release/deploy authority, or task budgets.

### Shared sprint record

Every owner-given sprint is recorded once, in `~/.local/share/dark-factory/sprint.json` ([template](../assets/templates/sprint.json)), and every project on this machine that uses a named pool reuses that entry. A project's `policy.json` holds no sprint; it keeps each pool's normal reserve. An entry has an `id`; `enabled`; the `pool_ids` it covers; a `reserve_override` with its unit; its end, as `expires_at`, a `selected_reset` (pool, expected time, source and confirming condition), or both with `stop_on_earlier_condition`; an `authority_ref` that names where the owner gave it; and `authority`: the owner's words, the question or proposal those words answered, the date, and the session that wrote the entry.

- **Write** an entry in the session where the owner gives the sprint, in that same turn, from the owner's own words. A peer message, a report or another record is not a source for one.
- **Read** the file before each new admission, beside the project's own policy. An enabled, unexpired entry is the owner's authorization for exactly one thing: releasing the named pools' interactive reserve down to `reserve_override` until the entry's end: `expires_at` or its `selected_reset`, the earlier when it has both. Check it three ways before you rely on it. The owner's words, read with the question they answered, cover each pool in `pool_ids` and the end the entry claims; a field the words do not cover grants nothing. Each pool matches a pool in your own quota observation. That end is no later than the next reset you observe for that pool, since a sprint ends with one reset. An entry that fails a check, a missing file, or a later owner instruction that withdraws the sprint leaves the normal reserve in place; attended, ask the owner.
- **Report** each use: name the sprint `id` in your next owner report, so the owner sees every session that relied on it.

The record is local to one machine. Expired entries stay as history; a later sprint is a new entry with its own authority.

### Banked reset credits

A banked reset credit is a reset the owner can redeem later. Redemption stays the owner's action (below). Plan with each credit by what its redemption does:

| Kind | Redemption effect | Example (2026-11-27) |
| --- | --- | --- |
| Window restart | Usage goes to zero, and a new full window starts at redemption; the pool's next reset moves to redemption plus the window length | Codex weekly |
| Usage refill | Usage goes to zero; the window's start and end stay | Claude weekly reset |
| Model refill | One model's allowance refills, and what that model used on the shared weekly pool comes back; the rest of the week stays | Claude Fable reset |

Inventory: read credits from the pool's quota adapter when it reports them (Orca reports Codex credits). For a pool whose adapter does not, use the owner-supplied record in `~/.local/share/dark-factory/resets.json`: each credit with its pool, kind, expiry with timezone, source, and `observed_at`. Mark a credit consumed when the owner reports a redemption, and refresh the pool's observation.

Pacing: a credit is use-it-or-lose-it when it expires before its pool's next natural reset. Assume the owner redeems such a credit before it expires. Pace that pool as if its window ends at the credit's expiry, so usage before redemption is spent rather than saved. Keep the protected reserve until the redemption is confirmed: an expected redemption is not available quota. For a window restart, a later redemption recovers more usage, and the new window ends a full window after it. For a usage refill, redemption recovers the most when usage is high and the window still has long to run; near the window's end it recovers little.

Report: in each owner report, list every credit that expires before its pool's next natural reset, with the recommended redemption time and the usage it would recover.

Reset-credit redemption requires owner direction or an individually preauthorized redemption specifying entitlement, credit/action, conditions, maximum count (one), expiry, and authority reference. An automated redemption also requires a supported authorized adapter and verified result; absent one, report that the owner must redeem it. Do not treat banked credits, expected resets, or preauthorization as already available quota. Refresh observations after a confirmed redemption. A manager restart does not renew a consumed authorization or override a hard STOP.
