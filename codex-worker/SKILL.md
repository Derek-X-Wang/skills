---
name: codex-worker
description: Launch, resume, and inspect headless Codex CLI workers from another agent session using explicit model and effort choices, preserved sandbox roots, and saved run outputs.
---

# Codex Worker

Use `scripts/codex-worker` relative to this skill with Python 3.9+ and the Codex CLI. Choose the model and effort through the caller's routing policy; both are required on start. Launch only work already authorized for that worker. Keep briefs, messages and outputs free of secrets; `.env` files are rejected as prompt inputs.

```bash
W=~/.local/share/agent-handoff/PROJECT/DATE/w1   # survives a reboot; /tmp does not
scripts/codex-worker start --dir "$W" --worktree /path/to/checkout \
  --model MODEL --effort EFFORT --brief "$W/brief.md" --tag initial
scripts/codex-worker resume --dir "$W" --message "$W/followup.md" --tag retry
scripts/codex-worker status --dir "$W"
```

The launcher stays in the foreground and returns Codex's exit code. The caller backgrounds it when needed. Use one worker per state directory and a unique tag for each run; existing outputs are protected. Without `--brief`, start reads `DIR/brief.md`. Resume uses the start's recorded model, effort, network setting and `--writable` folders unless overridden with `--model`, `--effort`, `--network on|off` or `--writable` (an override replaces the recorded list). Start defaults network access to off. Use `--sandbox read-only` for reviewers (default: `workspace-write`); resume reuses it unless overridden. In read-only mode, network overrides and added directories are omitted, and the worker cannot write probe files.

Configured writable roots apply unchanged through Codex; in workspace-write mode the launcher only adds `DIR` and repeatable `--writable PATH` entries with `--add-dir` (duplicates removed). These additions do not grant permission beyond the task or the caller's sandbox. The launcher supplies Go cache directories under `DIR` only when the caller has not set the corresponding environment variables.

Each run writes `events[-TAG].jsonl`, `stderr[-TAG].log` and `last[-TAG].md`. `thread_id` captures the first `thread.started` event; `meta.json` records the start settings and each run's tag, settings and exit code. A pending exit code means no exit was recorded, including after an abrupt launcher stop. Resume checks each pending child PID and confirms its command contains that run's unique `-o` path before giving stop instructions. Dead or reused PIDs are recorded as `lost`; unreadable identity blocks resume without kill advice, and `status` shows lost runs. `status` reports a read-only `ps` observation, not proof that the worker is healthy. The launcher's final line is `codex exit=N thread=ID last=PATH`. Use `--help` on the command or any subcommand for options.

Offline tests (from the skills repo root; fake `codex` and `ps`, no real worker):

```bash
python3 -m unittest discover -s codex-worker/scripts -p 'test_*.py'
```
