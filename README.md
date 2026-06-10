# Skill Testing Framework

An automated **test-and-evolve** harness for the `agent-harness-p2` skill, built on
OpenClaw's sub-agent orchestration. An **Orchestrator** spawns isolated **Runner**
sub-agents (skill under test, clean room) against a 6-repo corpus, then **Judge**
sub-agents score the outputs against ground truth. The orchestrator aggregates a
weighted score, detects regressions, and — per policy — proposes or applies a
`SKILL.md` patch and re-runs.

## The runbook you must follow

| Document | Purpose |
|---|---|
| [`docs/testing/OpenClaw Skill Evolution Loop — Implementation Plan.md`](docs/testing/OpenClaw%20Skill%20Evolution%20Loop%20—%20Implementation%20Plan.md) | **Master plan.** §7 Build Phases 0→8 is the order of work. |
| [`docs/testing/Test Corpus Workflow.md`](docs/testing/Test%20Corpus%20Workflow.md) | Decision gates (SIGNAL/NOISE, PASS/FIX/STOP) per phase. |
| [`docs/testing/Test Corpus Specification.md`](docs/testing/Test%20Corpus%20Specification.md) | Ground-truth + rubric source. |

Phase mapping: Plan **Phase 2** = Workflow **Phase B (P2 walking skeleton)** = the first real test.

## Repository layout

```
skill-lab/
├── skill/         # submodule → harness-validator (the skill under test, versioned)
├── corpus/        # submodule → harness-test-corpus (6 test repos, tag corpus-v1)
├── ground-truth/  # expected values per repo (JUDGE-ONLY — runner must never read)
├── rubric/        # scoring.md + anti-patterns.txt
├── runner-ws/     # harness-runner workspace (clean room); skills/ symlinks the skill
├── judge-ws/      # harness-judge workspace
├── runs/          # one folder per eval cycle (append-only)
├── golden/        # approved baselines per skill SHA (regression source)
└── reports/       # history.jsonl longitudinal tracking
```

Submodule remotes:
- skill → https://github.com/PavelPetrovich87/harness-validator
- corpus → https://github.com/PavelPetrovich87/harness-test-corpus

## Bootstrap a test VM

```bash
# 1. Clone WITH submodules (corpus + skill are submodules; a plain clone leaves them empty)
git clone --recurse-submodules https://github.com/PavelPetrovich87/skill-testing-framework.git
cd skill-testing-framework
# if already cloned without submodules:
git submodule update --init --recursive

# 2. Verify the three pieces landed
ls skill-lab/corpus/                                       # 6 repos
cat skill-lab/skill/skills/agent-harness-p2/SKILL.md       # the skill
cat skill-lab/runner-ws/skills/agent-harness-p2/SKILL.md   # symlink must resolve to the same file

# 3. Create the ~/skill-lab symlink (REQUIRED — all docs and configs use this path)
#    Point it at the skill-lab directory inside wherever you cloned the repo.
#    Example if cloned to /root/.openclaw/workspace/skill-testing-framework/:
ln -s /root/.openclaw/workspace/skill-testing-framework/skill-lab ~/skill-lab
#    Or if you cloned elsewhere, adjust the source path accordingly.
#    Verify: ls ~/skill-lab/corpus  # must show 6 repos

# 4. Configure OpenClaw agents
cp openclaw.example.json5 ~/.openclaw/openclaw.json   # then edit <target-model> / <judge-model>
```

If step 2's third command fails, the symlink didn't resolve — confirm
`git config core.symlinks` is `true` and the `skill` submodule is populated.

## Running the loop

You interact only with the **`harness-orchestrator`** agent in chat. Runners and judges
are spawned by it via `sessions_spawn` — never addressed directly.

| Surface | Where | Purpose |
|---|---|---|
| Natural-language commands | chat with `harness-orchestrator` | drive the loop |
| `/tools` | inside each agent session | verify deny-lists hold (Phase 0 gate) |
| `/subagents list \| log \| info \| kill` | orchestrator session | inspect/intervene on runs |

### Phase 0 — prove the clean room (do this first)

From a spawned **runner** session, attempt:

```bash
cat ~/skill-lab/ground-truth/greenfield-nextjs.yaml   # MUST fail (sandbox isolation)
```

If the runner can read ground truth, every score is worthless. Also run `/tools` in the
runner session and confirm `sessions_*`, `web_*`, and `message` are absent.

### Phase 2 — walking skeleton (first real test)

Drive ONE cell manually from the orchestrator chat:

1. Spawn runner on `greenfield-nextjs` → writes `runs/<RUN_ID>/greenfield-nextjs/r1/output.md`.
2. Spawn judge → writes `runs/<RUN_ID>/greenfield-nextjs/scorecard.yaml`.
3. Apply the Workflow Phase B gate:
   - **SIGNAL** (all deterministic pass + gap/level = A + greenfield protection pass) → proceed.
   - **NOISE** (any deterministic fail, or gap/level < A, or greenfield protection fail) → **STOP**; fix the skill/ladder before building the loop.

See the Implementation Plan §4 for the exact `sessions_spawn` task payloads and §5 for the
`scorecard.yaml` schema.

## Status / not yet built

- `skill-lab/skills/skill-eval-loop/SKILL.md` — the orchestrator's own loop skill
  (Plan §4 / Phase 3). Required only once you automate beyond the manual walking skeleton.
