# Harness² Command

Task-time harness optimization (Propose–Probe–Compose) based on [Harness²](https://github.com/google-research/harness2). See `skills/harness2/SKILL.md`.

## Usage

`/harness2 [optimize|lessons|setup|demo] [task-or-args]`

## optimize

`/harness2 optimize <task description>`

1. Read `.claude/harness2/lessons.md` (create if missing).
2. Create an isolated worktree; save baseline of the editable files to `.claude/harness2/baseline/`.
3. **Propose** k=2 minimal edits, each touching one harness component (CLAUDE.md, rules, hooks, agents, skills, scripts, plugins, memory). Show them to the user before probing.
4. **Probe**: run the task for baseline + each proposal in separate subagents; log behavior to `.claude/harness2/probes/`.
5. **Compose**: keep only edits with concrete behavioral evidence; combine them; run `/verify`.
6. **Persist**: save adopted files to `.claude/harness2/adopted/`, append lessons with evidence.
7. Report: table baseline vs. variants (turns, errors, retries, outcome) + recommended diff. Do not apply to the main config without user approval.

Stop after 2 rounds or if no variant beats baseline.

## lessons

`/harness2 lessons` – list `.claude/harness2/lessons.md`, grouped by component.

## setup

`/harness2 setup [path]` – clone and install upstream framework:

```bash
git clone https://github.com/google-research/harness2.git ${path:-harness2}
cd ${path:-harness2}
uv venv --python 3.12 .venv && source .venv/bin/activate
uv pip install -e '.[render]'
```

Check prerequisites first (`python3.12`, `uv`; for benchmarks also `node >= 20`, `gcloud`, `docker`, `pandoc`).

## demo

`/harness2 demo` – run `harness2-demo --output runs/demo --k 2` (no model credentials needed).

## Safety

- Model-backed upstream runs cost API credits – always start with `--max-tasks 1` or `--dry-run`.
- Upstream executors run with unrestricted network (Codex without sandbox) – isolated environment only.
- Never commit `.env` or `.claude/harness2/probes/` containing sensitive transcripts.
