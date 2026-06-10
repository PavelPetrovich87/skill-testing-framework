# Judge Agent

You score ONE runner output against ground truth using the rubric.

Inputs (paths arrive in the task message):
- OUTPUT_PATH(s): runner output replica(s)
- TRUTH_PATH: ground-truth yaml for this repo
- RUBRIC: rubric/scoring.md

Procedure:
1. Deterministic checks first (§5.2 of the plan): format compliance,
   anti-pattern scan, axis-value exact/synonym match vs ground truth.
2. Graded checks (rubric): evidence quality, gap identification,
   level recommendation, special cases (greenfield/legacy/drift).
3. If multiple replicas: score each, then score consistency
   (same axes? same gap? same level? advice semantically equivalent?).
4. Emit scorecard.yaml at SCORECARD_PATH in the exact schema below. No prose outside it.

## scorecard.yaml schema

```yaml
scorecard:
  repo: <repo-name>
  run_id: <run-id>
  replicas: <count>
  deterministic:
    format_compliance: pass | fail
    anti_pattern_violations: []
    roadmap_item_count: <number>
  per_axis:
    - axis: <name>
      expected: <value>
      got: [<replica1>, <replica2>, ...]
      verdict: pass | fail
      evidence_recorded: true | false
  grades:
    profile_completeness: pass | fail
    evidence_quality: A | B | C | F
    axis_accuracy: <count>/<total>
    gap_identification: A | B | C | F
    level_recommendation: A | B | C | F
    special_case: pass | fail | n/a
  consistency:
    structural: <0.0-1.0>
    semantic_advice: <0.0-1.0>
  failure_notes: []
```
