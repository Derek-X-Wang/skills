# Devin CLI (`devin`)

Last verified: 2026-11-27 with `devin` 3000.15.14 (Homebrew cask `devin-cli`), on the owner's Devin account. This route is experimental: its mode and limits are in the [registry](../../experimental.md#registry).

Treat Devin as a harness and the owner's Devin account as the entitlement. Only models that the live list marks Free are authorized, and among them only the Devin trial model in the [routing matrix](../routing-matrix.md#current-defaults). Every other listed model is billed per token, and the owner has not authorized that spend.

## Detection

Verify the executable and version, and the live model list (`devin models list`), at dispatch. Record the exact id you will pass and its Free label before launch. Pass that exact id with `--model`: a family alias can resolve to a paid model (on 2026-11-27, `swe` resolved to a paid SWE-1.7 model). A model that is unlisted, not marked Free, or refused at launch is unavailable. Version 3000.2.17 rejected the SWE-2.1 ids; when the installed CLI cannot select the exact free id, the route is unavailable, and an upgrade needs the owner's approval. Never print or persist a credential.

## One-shot print route

The proven route is a foreground, one-shot print run that the orchestrator owns and observes, like the [OpenCode one-shot route](opencode.md#one-shot-opencode-run-route). Read `devin --help` for the current flags. Run it from the task's worktree, and keep the config, export, stdout and stderr in the worker's private state folder ([worker checks](../../orchestration.md#worker-checks)), never in the checkout:

```bash
devin -p --prompt-file BRIEF --model ID --permission-mode accept-edits \
  --respect-workspace-trust false --process-model in-process \
  --config STATE/config.json --export STATE/conversation.json \
  > STATE/out.txt 2> STATE/err.txt
```

Facts from the 2026-11-27 checks:

- `--process-model in-process` keeps the agent inside this command; the default can use a shared background daemon. With it, the run left no Devin process behind.
- Print mode refuses an untrusted directory. `--respect-workspace-trust false` skips that check for one run; use it only in the dedicated worktree you created for the task. Leave the global trust setting unchanged.
- Headless mode cannot ask for a permission. A tool call that needs one is rejected at once, with a warning on stderr; the run does not hang. File edits ran under `accept-edits`. A shell command ran when an `Exec(...)` allow rule in the config named its prefix, and `git status` ran without a rule. A compound shell command did not match a single-command rule, so name the allowed commands in the brief.
- `--config FILE` replaces the user config for that run. Put the task's smallest allow list there (`{"permissions":{"allow":["Exec(<prefix>)"]}}`). The `dangerous` mode approves every tool and needs the owner's approval for that task.
- stdout is the final reply as text. One worker wrote "nothing blocked me" while stderr showed rejected calls. Check stderr for rejections before you accept a report. stderr can show account details: never copy it whole into a report or log.
- `--export` writes the conversation as JSON. Its `model_name` fields showed both the passed id and the display name. Before you accept the run, confirm that they match the recorded id and its live-list entry; a run whose export does not settle the model does not count toward promotion.
- Network access and the `--sandbox` flag were not tested. Treat network as on.

Resume (`--resume SESSION_ID`) was not tested. Do not promise a follow-up on the same session; send a fresh one-shot brief.

## Quota

Orca's account surface has no usage reading for Devin, and the CLI has no usage command. Use the Free label only to verify price: it says nothing about remaining quota. Usage is `unknown`, so admit each run under the [capacity policy](../../capacity-and-fleet.md#pluggable-quota-observations) for unknown usage, keep one worker at a time, and stop on the first rate-limit error.
