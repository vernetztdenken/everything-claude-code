---
name: harness2
description: Task-time harness optimization based on Harness² (google-research/harness2). Use when improving Claude Code's own harness (CLAUDE.md, rules, hooks, agents, skills, commands, plugins) for a recurring task via Propose–Probe–Compose, or when installing and running the upstream Harness² framework and benchmarks.
---

# Harness² Skill

Integration of [Harness²](https://github.com/google-research/harness2) – "Recursive Agent Harnessing for an Open World" (Google Research, Apache-2.0) – into Everything Claude Code.

A **harness** is everything around the model that turns it into an agent: prompts, tools, memory, skills, orchestration. Harness² improves the harness **at task time**, with model weights fixed and **without ground-truth feedback**.

This skill has two parts:

1. **Native mode** – apply the Harness² method to *this* toolkit's Claude Code components.
2. **Upstream mode** – install and run the original Python framework.

---

## Concept: two levels of recursion

| Level | Upstream | Here (native mode) |
|-------|----------|--------------------|
| Task-level | Propose–Probe–Compose: propose harness edits, probe them on the same task, compose a refined harness from behavioral contrasts | Same loop, applied to Claude Code config files in a sandbox branch/worktree |
| Harnessing-level | Persistent *improvement harness* that keeps adopted harnesses and evidence-backed lessons | `.claude/harness2/lessons.md` + `.claude/harness2/adopted/` |

## Component mapping

Harness² edits eight harness components. They map 1:1 onto this repo:

| Harness² component | Claude Code / this repo |
|--------------------|-------------------------|
| System prompt | `CLAUDE.md`, `contexts/` |
| Guardrails | `rules/`, `PreToolUse` hooks, permissions in `settings.json` |
| Memory | `hooks/memory-persistence/`, `skills/continuous-learning/` |
| Tool guidance | `rules/`, tool notes in `CLAUDE.md` |
| Subagents | `agents/` |
| Skills | `skills/` |
| Scripts | `scripts/`, `hooks/` scripts |
| Plugins | `.claude-plugin/`, `mcp-configs/` |

---

## Native mode: Propose–Probe–Compose

Use for a **recurring, representative task** (e.g. "fix failing build", "write E2E test for a page") where Claude's behavior is inconsistent.

### 0. Freeze the baseline
- Work in a git worktree or throwaway branch: `git worktree add ../h2-probe HEAD`
- Copy the current harness state to `.claude/harness2/baseline/` (only the files you may edit).
- Write the task as a short, repeatable prompt in `.claude/harness2/task.md`.

### 1. Propose (k candidates, default k=2)
Draft **k small, independent edits**, each to one component from the table above. Each proposal states:
```markdown
## Proposal P1
Component: guardrails
Edit: rules/testing.md – require running the single failing test before full suite
Hypothesis: fewer wasted full-suite runs, faster convergence
Expected observable: test command sequence in transcript
```
Rules: one component per proposal, minimal diff, observable hypothesis.

### 2. Probe
Run the same task once per variant (baseline + each proposal), each in a fresh subagent or session:
- **parallel**: all variants side by side (worktrees, `/orchestrate`)
- **sequential**: one after another, each probe may use the previous result

Record per run in `.claude/harness2/probes/<id>.md`: steps taken, tool calls, errors, retries, tokens/turns, final state. **Do not** use hidden answers or rubrics – compare behavior only.

### 3. Compose
Contrast the transcripts:
- What did the better variant do that the others did not?
- Which edit caused it (evidence: concrete step/turn)?
- Do edits conflict or combine?

Compose a refined harness from edits with **clear behavioral evidence**. Drop edits without evidence. Verify once more with `/verify` and, if present, `/eval check`.

### 4. Persist (harnessing-level recursion)
- Copy adopted files to `.claude/harness2/adopted/<date>-<task>/`.
- Append evidence-backed lessons to `.claude/harness2/lessons.md`:
```markdown
- [2026-12-03][guardrails] Requiring the single failing test first cut build-fix turns 9 → 5 (probe P1 vs baseline). Scope: TS monorepos.
```
- Read `lessons.md` at the start of every future Propose step.
- Merge the adopted change into the real config only via normal PR review.

### Stop criteria
- No variant beats baseline on observable behavior → keep baseline, record a "negative" lesson.
- Max 2 rounds per task without user confirmation (cost control).

---

## Upstream mode: original framework

Requirements (per upstream README): Linux, Python 3.12, `uv`. For model-backed runs additionally Node.js 20+, Google Cloud CLI and Vertex AI access; LAB needs Pandoc + Poppler; WorkBuddy-Bench needs Docker.

### Install + local demo (no model credentials)
```bash
git clone https://github.com/google-research/harness2.git
cd harness2
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -e '.[render]'
harness2-demo --output runs/demo --k 2
```

### Model-backed benchmark (costs API credits)
```bash
cp .env.example .env            # set Vertex AI project + model IDs
gcloud auth application-default login
harness2-setup lab              # or: jb | wb (wb: --subset office|web|code)
harness2-check --bench lab
harness2 --bench lab --k 1 --mode parallel \
  --only-domains antitrust-competition --max-tasks 1
harness2-judge  --bench lab --k 1 --mode parallel
harness2-report --bench lab --k 1 --mode parallel
```
- `--mode sequential` for sequential recursion
- `--dry-run` previews task selection without model calls
- `--substrate cx` switches executor from OpenCode to Codex
- Results go to `runs/` (`HARNESS2_RUNS_DIR`); re-run the same command to resume

### Security notes
- Upstream: executor network access is unrestricted and Codex runs **with its sandbox disabled**. Run only in an isolated VM/container.
- Benchmark rubrics may be public online – restrict network before evaluation (upstream `docs/EXPERIMENTS.md#web-access`).
- Never commit `.env`.
- Upstream executors are OpenCode/Codex, not Claude Code; models in the examples are Vertex AI models. Claude Code integration is the native mode above.

## Related
- `skills/eval-harness/` – define evals used to confirm composed harnesses
- `skills/continuous-learning/` – complementary pattern extraction
- `commands/harness2.md` – `/harness2` entry point

## Attribution
Method and framework: Harness², google-research/harness2, Apache License 2.0. "Not an officially supported Google product." This skill contains no upstream code; it describes the method and wraps the CLI.
