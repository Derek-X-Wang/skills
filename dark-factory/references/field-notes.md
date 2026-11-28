# Field notes

Evidence index for maintainers, not instructions. Each line is a rule from a real run, under the instruction file that owns it, with its date and evidence. When a lesson has no owner yet, write its rule here in full and mark it **only here**, so that it is not lost before it is promoted; none is open now.

The full narratives (2026-10-30 to 2026-11-05) are in the private log `~/.local/share/dark-factory/logs/field-notes-archive-2026-11-19.md` on the machine where they were written, and in this file's git history. New notes go to private run storage ([records](records.md)) and reach this file only by promotion ([continuous improvement](continuous-improvement.md#field-notes)).

## [unattended.md](unattended.md)

- No tool that waits for a human once the owner leaves → 2026-10-30: a pre-departure dialog would have stopped the run.
- No blocking question at nightfall; evening handoff on time → 2026-11-02: one dialog held merges 9 hours.
- Pick the right option, not the most reversible; record the revert → 2026-10-30: weak choices.
- Short ordered decision list → 2026-11-01: a brief owner window answered two decisions.
- Same seam twice: stop patching, replan → 2026-11-04: six rounds on one seam; a redesign fixed it.
- Contract-preserving fix first; mixed-version checks only for a deployed release → 2026-11-02: a new error code broke contract tests; 2026-11-04: four rounds on unreleased state.
- Research pass before a test-side fix → 2026-11-01: a "test hang" was a product hang.
- A chat reply approves only what it clearly answers → owner, 2026-11-02 and 2026-11-11.
- Recovery never resumes a hard STOP → 2026-11-01: the guard rightly stayed idle.
- Unbilled spend at a worst-case bound → 2026-11-01: billing lag blocked a paid run.
- Tracked watchers, one final line → 2026-10-30: `&` helpers ran twice, silently.
- Re-read IDs just before starting a watcher → 2026-11-02: a stale remembered ID.
- Log each action at once; keep watcher IDs in a file → 2026-11-01: a compacted session resumed cleanly.
- State to a file as well as a message; check delivery → 2026-11-02: a held status message.
- Verify delivery under the real permission modes → 2026-11-02, Claude Code: six messages held for a click.
- Re-prove the sandbox after a mode change → 2026-11-02: a blocked call succeeded.
- One scheduled wake; completion, due time and delivery apart → 2026-11-02: a timer kept a finished run open.
- Fixed-clock checks as timers → 2026-11-02: a capture step was missed; 2026-11-22: no wake was set after 02:25 and the 07:00 morning report was missed.
- Unknown usage is not healthy → 2026-10-30: the dashboard stayed stale all run.
- One heavy test job at a time; start stress tests small → 2026-10-30: load passed the limit twice.
- Others' load is not yours to kill → 2026-10-30: load 24 from another project.
- Each test gets its own temp root → 2026-11-01: a test would have swept the installed product's temp folder.
- `rm -rf "${var:?}"` only → 2026-11-01: the guard stopped an unset-variable delete.
- Deliverables outside caches; run a retained entry point → 2026-11-01: a 14 GiB cleanup.
- Check the text a peer posts publicly → 2026-10-30: a private name nearly went public.
- Refuse peer advice that breaks a guardrail → 2026-11-01: a suggested force-push rebase.
- Know every idle and expiry clock in the system under test → 2026-11-02: an idle timeout ended a session.

## [orchestration.md](orchestration.md#worker-checks)

- Worker output folder; check stray files → 2026-11-01: six stray files.
- A worker that cannot commit drafts the message → 2026-11-01: the sandbox blocked the Git lock.
- Absolute gate paths; ran-nothing is NOT-RUN → 2026-11-01: zero tests looked green.
- Preflight the environment; an environment failure is not a product failure → 2026-11-01: path names differed.
- Compare plan base with main before dispatch → 2026-11-04: a slice already merged.
- Worker state folders survive a reboot; caches go at task close → 2026-11-26: a reboot wiped one lead's briefs, logs and worker state kept in its scratchpad; 2026-11-24: old worker folders had grown to about 38 GB.
- Acceptance gates run the code under test → 2026-11-04: rehearsals ran the pinned release.
- One primary checkout per ticket (dispatch contract), removed after its PR merged and a check for local changes and unpushed commits ([cleanup](orchestration/cleanup.md)) → 2026-10-30 to 2026-11-02: held up well.

## [orchestration/review-policy.md](orchestration/review-policy.md)

- The orchestrator runs checks for a read-only reviewer → 2026-11-04: about 8 blocked reviews.
- The lead's conditions go through review; a proof signal must imply the cause → 2026-11-01: review blocked a condition a wrong limit would pass. A finding may replace the lead's mechanism if it keeps the lead's goal.

## [orchestration/cleanup.md](orchestration/cleanup.md)

- Stop writers before purging a root → 2026-11-02: a watcher wrote during a purge.

## [orchestration/message-layer.md](orchestration/message-layer.md)

- Reply to the latest sender address → 2026-11-01: the lead restarted under a new address.

## [experimental.md](experimental.md#give-feedback)

- One log line per use, not per status poll → 2026-11-23: 47 wefty log lines in one day, many of them waits and log reads of the same few runs.

## [ci.md](ci.md)

- Read every main failure log → 2026-11-01: 5 failures held 2 product bugs.
- Rerun once and hold the queue; draft the issue meanwhile → 2026-10-30 and 2026-11-01.
- Filing thresholds; 14-day watch list → 2026-10-30; owner, 2026-11-02.
- File an issue to keep missing logs → owner, 2026-11-02.
- Reproduce a timing flake with injected delay; widen only the cases that end early on success → 2026-11-01.
- Set a timing bound from measured slack, not a blind retry → 2026-10-30: tight bounds failed on shared runners.
- Probe the exact resource from the consumer's network → 2026-11-04: false "healthy" probes.
- An exception covers the merge, not the upgrade → 2026-11-04.
- A fake enforces the real side's validation → 2026-11-02: fakes hid a missing field.
- Split only the critical path; merge-free sample windows → 2026-11-01: contended samples.
- Pin runner images → 2026-11-04: a `-latest` label broke three workflows.
- Remove the timing source from a test rather than prove the timing afterwards → 2026-11-01.

## [merge-gate.md](merge-gate.md)

- Batch test with bisection → owner, 2026-11-10, after six serial merges took 8.5 hours.
- Pre-agree outage-repair merges → 2026-11-04: two night exceptions.
- Full SHAs in gate commands → 2026-10-30.
- Same-package changes in the notice → 2026-11-01.
- Simulate the remaining queue → 2026-11-02: two conflicts found early.
- Refresh only with a merge commit → 2026-11-01.
- Record the CI base SHA → 2026-11-01.
- `UNKNOWN` is not clean → 2026-11-02.
- Wait until every required workflow exists → 2026-11-02: a watcher exited on an empty list.
- Confirm slow-lane legs ran → 2026-11-01.
- zsh: one run ID per call → 2026-11-02.

## [report-template.md](report-template.md)

- A late scheduled job is NOT-RUN → 2026-10-30: cron fired hours late.

## [plan-template.md](plan-template.md)

- Whether a peer shares the merge gate or only resources → 2026-11-01.
- Hard stops and a fallback queue of unfinished work → 2026-11-01: the fallback item had already merged.
- Each peer's standing restrictions, their source and the authorized fallback → 2026-11-04: a peer refused planned work.

## [worker.md](worker.md)

- In zsh, `"${A}:path"` whenever a colon follows a variable → 2026-11-02.
- Never subtract monotonic readings from different processes → 2026-11-02.

## [SKILL.md](../SKILL.md#talk-to-the-owner)

- A long command for the owner goes in a short script file → 2026-11-02: a pasted command was cut.

## [capacity-and-fleet.md](capacity-and-fleet.md#banked-reset-credits)

- Reset kinds and pacing to an expiring credit → 2026-11-27: the owner explained that a Codex reset restarts the week while a Claude reset only zeroes usage, and asked to use Codex harder before a credit that expires in three days.

## [orchestration/runtimes/devin.md](orchestration/runtimes/devin.md)

- Pass an exact free model id, never a family alias → 2026-11-27: `--model swe` resolved to a paid SWE-1.7 model.
- Check stderr and the export before accepting a report → 2026-11-27: a worker wrote "nothing blocked me" while stderr showed two rejected shell calls.
