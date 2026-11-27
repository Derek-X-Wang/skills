# Dated model observations

Last reviewed: 2026-10-01 for the Codex Sol default; earlier capability observations retain their stated dates.

These are Derek's observed working defaults. They are not vendor claims, universal rankings, or permanent truths. Keep capability judgments separate from quota, route convenience, and other operating preferences.

Attach each observation to the exact model version, harness, effort, task class, date, and evidence when available.

Assess these dimensions separately:

- Orchestration, intent, and synthesis.
- Implementation quality.
- Self-correction after implementation.
- Fresh independent review of another agent's work.
- Tool use and persistence.

Do not infer fresh-review quality from self-correction quality.

The capability evidence for older versions comes from Derek's project work and explicit judgments through 2026-09-10, not a formal benchmark. The 2026-09-23 model replacements establish routing preferences, not measured capability or savings. The [current defaults](routing-matrix.md#current-defaults) list the retired models.

| Originating provider | Exact model observed | Routing alias or model ID | Conditions | Observed strengths | Observed limits | Current role fit | Evidence and confidence |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OpenAI | GPT-6.1 Sol | `gpt-6.1-sol` (verify the resolved model at dispatch) | Codex; high effort for normal workers is Derek's provisional routing choice. [Official model documentation](https://developers.openai.com/api/docs/models/gpt-6.1-sol) supports high effort | Official docs describe complex coding and agentic work; local task quality has not yet been evaluated | Do not transfer GPT-6 Sol rankings or reviewer performance to this version. R1/R2 still require independent review | Provisional new Codex orchestrator and normal implementation/research worker at high; reviewer only when independently sufficient for the actual scope | Official API model ID and high effort verified 2026-10-01; Codex route and local task evidence pending |
| OpenAI | GPT-6 Astra | `gpt-6-astra` (verify the resolved model at dispatch) | Codex; 2026-09-09 preferences use high for bounded repo audit and important review, targeted xhigh escalation, and conditional high/xhigh takeover | Roughly Fable-level strength in Derek's judgment; strong computer use; strong scope and boundary judgment; coding quality close to Fable | Derek reports excessive weekly Codex allowance consumption from routine medium workers (2026-09-08). No measured savings comparison or verified pricing | Specialist-only (Derek, 2026-09-12), not a routine worker or automatic orchestrator fallback. Medium remains available for an explicit request or a specifically identified difficult implementation scope with concrete unresolved reasoning, bounded evidence, and stop conditions. Important review or bounded difficult judgment; full orchestration handoff only under the root skill's explicit authorization or capability-loss rules. Conditional high/xhigh takeover worker under [worker-takeover.md](worker-takeover.md); sole bounded [audit-repo](patterns/repo-audit.md) auditor and fresh reviewer at high by default, with targeted xhigh under the audit and [review policies](review-policy.md); never displaces a healthy active orchestrator | Derek's capability judgment, 2026-09-05, medium confidence; worker reversion (2026-09-08) and specialist effort choices (2026-09-09) are Derek's operating preferences, not new capability rankings or measured quality/savings comparisons |
| Anthropic | Claude Fable 5 | `fable` | Claude Code; high effort | Strong difficult orchestration, intent, and synthesis in Derek's 2026-09-05 judgment | Fresh review is less tested; do not infer its quality from older comparisons with retired models | Scarce difficult judgment or explicitly authorized difficult-orchestration handoff, not an automatic new-orchestration default. Review is escalation-only under [review-policy.md](review-policy.md), with required independence intact | Historical local judgment through 2026-09-05; no new comparison with Opus 5.5 or GPT-6 Sol |
| Anthropic | Claude Opus 5.5 | `opus` only if it resolves to `claude-opus-5-5`; verify at dispatch | Claude Code; [Anthropic documentation](https://platform.claude.com/docs/en/build-with-claude/effort) lists medium as its default and supports max | Available in the official API; local task quality has not yet been evaluated | Do not transfer Opus 5 rankings or review results to 5.5. Higher effort can use substantially more tokens | Provisional normal Claude Code orchestrator, research and implementation worker. Provisional Astra-authored R2 reviewer at max only when independently sufficient and route/quota eligible | Official API model ID and effort verified 2026-09-23; Claude Code route and local task evidence pending |
| Anthropic | Claude Sonnet 5 | `sonnet` | Claude Code; current default effort | Useful for bounded implementation and chore work | Not strong enough for review in Derek's current use | Bounded implementer or chore worker only; never select as reviewer | Bounded work and review attempts; high confidence in the reviewer exclusion |
| Z.ai | GLM-5.3-Flash | `opencode-go/glm-5.3-flash` | OpenCode 1.18.25 with OpenCode Go; effort not yet standardized | Capable implementation and fresh review in Derek's 2026-09-05 judgment | Comparisons with retired frontier models do not rank it against the new lineup. GLM-5.3 (non-Flash) is a different, untested configuration; do not silently substitute it or inherit Flash evidence | Cost-efficient implementer and eligible independent reviewer; Derek's preferred default for ordinary bounded work when sufficient, authorized, and route/quota eligible | Dated local operating judgment, 2026-09-05; medium confidence |
| DeepSeek | DeepSeek V4 Flash | `opencode-go/deepseek-v4-flash` | OpenCode 1.18.25 with OpenCode Go; effort not yet standardized; a data-location consent gate was observed on 2026-08-28 | Implementation quality comparable to Sonnet and possibly stronger in Derek's current judgment | Not approved for fresh review. Verify current consent state through the supported route; changing the account's data-location choice requires Derek's explicit approval. A routing preference does not change that choice | Historical: the chore default until DeepSeek V4.1 Flash replaced it on 2026-11-19 (owner decision); never select as reviewer | Derek's operating judgment and 2026-09-05 chore preference for this exact version; medium confidence |

## New versions start unranked

A routing alias may resolve to a newer model. When it does, mark the old observation stale instead of inheriting its ranking. Mark any other model or materially changed version as `untested` until representative work supplies evidence. A new version inherits no quality judgement, review eligibility, or consent state from the version it replaces. Newly listed OpenCode Go models start untested; only representative work changes that. The explicitly approved bounded trials below may proceed without claiming prior operational validation. Record vendor-documented context, tools, or aliases as facts, but do not convert marketing claims into a capability ranking.

## Bounded-worker candidates

Derek requested proactive consideration of cost-conscious candidates on 2026-09-10 and replaced Luna's version on 2026-09-23. Use them for decision-complete, readily verifiable bounded implementation or chore tasks with clear acceptance checks, bounded ownership, and a stop contract — the same bounded standard as any worker, not a blanket small-only gate. They remain locally untested bounded trials until representative work provides evidence, with no automatic eligibility for hard or high-risk judgment; do not require an unrelated benchmark run before every bounded trial. They do not replace the ordinary bounded implementation default or the default Codex implementer in the [current defaults](routing-matrix.md#current-defaults). Required independent review still uses an existing sufficient eligible reviewer; neither candidate is approved as a reviewer. Record the actual model, route, effort, result, verification, and material rework in the task handoff; do not silently promote a default or edit shared profiles after a single success.

| Candidate | Catalog and documentation evidence | Bounded use and limits |
| --- | --- | --- |
| DeepSeek V4.1 Flash | OpenCode 1.18.30 local catalog, 2026-09-10: an earlier same-day read listed `opencode-go/deepseek-flash` for DeepSeek V4.1 Flash; a later same-day read of the exact catalog lists `opencode-go/deepseek-v4.1-flash` with the same display name, image input, tool calling, and low/high/max variants. Verify the resolved ID at dispatch; alias drift makes the earlier evidence stale; [OpenCode Go documentation](https://opencode.ai/docs/go/) lists the model and gateway ID | Chore default since 2026-11-19 (owner decision): small, clear, readily verifiable implementation and chore tasks when eligible, falling back to GLM-5.3-Flash or Sonnet. Consider other bounded implementation trials, including supplied-image interpretation where relevant. Select and record an actually supported effort for the task; no standardized default or measured local quality/savings yet. Verify current data-location consent before use; changing consent requires Derek's explicit approval. The previous DeepSeek reviewer exclusion remains. |
| GPT-6 Luna at max | [Official OpenAI documentation](https://developers.openai.com/api/docs/models/gpt-6-luna) supports max and identifies `gpt-6-luna`. Verify the resolved model and effort in Codex; do not assume OpenCode Go offers this version | Consider bounded implementation/chore trials at explicit max through an eligible route, balancing the actual entitlement consumed. Do not silently map max to high/xhigh, inherit older Luna results, or infer local quality or allowance from API specifications. |

DeepSeek V4.1 Flash is a new configuration: do not inherit V4 Flash's implementation ranking or silently use `deepseek-v4-flash` or `deepseek-v4-flash-vision-exp` as substitutes. The V4 row above is historical evidence for that exact version, not proof that it remains served unchanged. Vision metadata establishes advertised image-input support, not tested screenshot accuracy, hosted web search, or a usable browser/desktop adapter. Live UI work still requires [computer-use routing](../computer-use.md) and executing-session readiness. Both OpenCode candidates retain the owned-foreground/attended-route restrictions; new models or bonus quota do not make that route AFK-capable.

## DeepSWE evidence use

Use DeepSWE on demand, not reflexively: consult or refresh its dated source evidence when an unfamiliar model or configuration, stale evidence, or an uncertain decision warrants a refresh, and skip it for routine or trivial dispatches. Official board: https://deepswe.datacurve.ai/. Methodology: https://deepswe.datacurve.ai/blog/deepswe.

- Preserve the benchmark version, exact model, effort, harness, date, and stated uncertainty with every figure. Effort labels are exact source configurations; verify the actual serving harness supports the value and do not translate max/xhigh/high across harnesses by guesswork.
- A DeepSWE long-horizon implementation score in mini-swe-agent is not proof of local-harness implementation quality, tiny chores, routine research, review, orchestration, or computer use. Benchmark dollar cost is not subscription quota usage.
- Qualitative source claims stay attached to the exact evaluated version, not to all descendants.

The 2026-09-05 comparison covered older model versions. It provides no ranking for GPT-6 Sol, GPT-6.1 Sol, GPT-6 Luna, or Opus 5.5. Refresh the exact-version board evidence only when it can change a route choice.

## Dated preference notes, 2026-09-05

- **Kimi (family-level note; no exact version verified):** Derek judges capability good but the allowance scarce, so reserve it for justified specialist needs. Verify the exact version, effort, task evidence, and the actual entitlement pool before routing. Do not invent per-model quota and do not grant reviewer eligibility automatically.
- **DeepSeek Pro:** no routine routing. Derek currently judges its value insufficient for the cost — a value judgment, not a claim about intelligence.

Fable and Astra price parity is a Derek-reported operating assumption (2026-09-05), not verified pricing. Never invent prices.

## Dated capability support

[OpenAI's GPT-6 Sol](https://developers.openai.com/api/docs/models/gpt-6-sol) and [Luna](https://developers.openai.com/api/docs/models/gpt-6-luna) pages identify their model IDs and support high and max effort. [Anthropic's Opus 5.5 overview](https://platform.claude.com/docs/en/models/opus-5-5/overview) identifies `claude-opus-5-5`; its [effort documentation](https://platform.claude.com/docs/en/build-with-claude/effort) supports max and says medium is the default. [OpenAI's GPT-6.1 Sol page](https://developers.openai.com/api/docs/models/gpt-6.1-sol) identifies `gpt-6.1-sol` and supports high effort as of 2026-10-01. These official API facts do not establish local harness availability, task quality, review sufficiency, or subscription allowance consumption. [Routing-matrix.md](routing-matrix.md) owns quota and route checks; budgets and stop conditions still apply at max.

## Default history

When a row of the [current defaults](routing-matrix.md#current-defaults) changes, add a dated line here: the change, the reason, and who decided.

- 2026-09-05: GLM-5.3-Flash is Derek's preferred capability, price, and allowance balance for ordinary bounded implementation; recheck its sufficiency against the task rather than assuming a ranking against the Codex default.
- 2026-09-06: Derek preferred Opus at max for R2 review of Astra-authored work. The role carried forward provisionally to Opus 5.5 on 2026-09-23; Opus 5.5 review quality in this role has not been locally validated.
- 2026-09-08: Derek's dated operating preference: web work prefers Codex or Claude sessions with verified hosted search tools. Preference only, not fresh capability-test evidence or a provider-superiority claim.
- 2026-10-01: The Codex default changed to GPT-6.1 Sol (Derek's provisional routing choice). The normal orchestrator roles and the Sol-high worker role carry forward as provisional transfers of dated role preferences, not measured quality or savings claims for the new models.
- 2026-11-19: DeepSeek V4.1 Flash replaced V4 Flash as the bounded-chore default (owner decision). It is a routing choice and inherits no V4 ranking.
- 2026-11-19: Claude Sonnet 5.5 replaced Sonnet 5, and Claude Fable 5.2 replaced Fable 5, in their rows (owner decision: these are the current releases). The owner kept each row's role and limits. Both start unranked: the Sonnet 5 and Fable 5 profile rows are evidence for the older versions only.
- 2026-11-19: Claude Code work uses Opus 5.5 at high effort by default (owner decision). The R2 row keeps its own effort.
- 2026-11-20: GPT-6.2 Sol replaced GPT-6.1 Sol as the Codex orchestrator and default Codex implementer, at high (owner decision: the current release, OpenAI model id verified in the official docs). The row keeps its role. It starts unranked: the GPT-6.1 Sol profile row is evidence for that version only.
- 2026-11-20: GPT-6.2 Astra replaced GPT-6 Astra in the specialist row (owner decision: the current release, released with GPT-6.2 Sol). The row keeps its role, effort rules and limits. It starts unranked: the GPT-6 Astra profile row and Derek's 2026-09-05 Astra judgment are evidence for that version only.
- 2026-11-27: Gemini 4 Neon became callable as an experimental Gemini trial through the Antigravity CLI on the owner's Google subscription (owner decision: the model looks valuable). It starts untested and is not a reviewer. The route was checked headless the same day: replies, file edits, and allowed shell commands worked.

During normal project work, report a profile-update candidate only when a run materially contradicts or strengthens a current observation. Do not edit this shared file unless the task explicitly includes skill maintenance.
