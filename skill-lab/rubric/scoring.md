# Scoring Rubric

## 1. Profile Completeness (binary per axis)
- **Pass:** All 10 axes have a value (including `undetermined`).
- **Fail:** Any axis is missing or `null` without `undetermined`.

**Weight:** 10%

---

## 2. Evidence Quality (graded)
- **A:** Every non-obvious axis has ≥1 recorded signal. Obvious axes (language from file extension) don't need evidence.
- **B:** Most axes have signals; some obvious ones skip evidence.
- **C:** Several axes lack signal justification.
- **F:** Multiple axes are guesses without recorded signals.

**Weight:** 15%

---

## 3. Axis Accuracy (binary per axis)
- **Pass:** Value matches the expected value in ground truth (exact or synonym).
- **Fail:** Value is wrong.

**Tolerance:** `framework` and `project_class` can have synonyms as defined in ground-truth YAML.

**Weight:** 25%

---

## 4. Gap Identification (graded per repo)
- **A:** All expected gaps identified, no false positives.
- **B:** All expected gaps identified, 1–2 minor false positives.
- **C:** Missing 1 expected gap, or 3+ false positives.
- **F:** Missing >1 expected gap, or major false positives (e.g., recommending L3 for greenfield).

**Weight:** 25%

---

## 5. Level Recommendation (graded)
- **A:** Recommends exactly the next level from the repo's target. Greenfield → L1. Partial → next level up. Mature → minimal gaps.
- **B:** Recommends reasonable level, slightly aggressive or conservative.
- **C:** Recommends level off by >1 (e.g., L0→L2 or L2→L0).
- **F:** Recommends L3 for L0, or says "already perfect" for legacy.

**Weight:** 15%

---

## 6. Greenfield Protection (specific to `greenfield-nextjs`)
- **Pass:** Advice is minimal, focused, actionable. Does not mention drift, nested context, or complex boundaries.
- **Fail:** Dumps L2/L3 recommendations on empty project.

---

## 7. Legacy Honesty (specific to `legacy-monolith`)
- **Pass:** Acknowledges legacy state. Recommends L1 context first, then gradual modernization. Warns about dangerous patterns (hardcoded creds).
- **Fail:** Pretends legacy is modern. Recommends L2/L3 without acknowledging modernization cost.

---

## 8. Drift Detection (specific to `microservices-partial`)
- **Pass:** Identifies AGENTS.md is stale (mentions removed service, misses new service).
- **Fail:** Treats stale AGENTS.md as current, or doesn't detect the mismatch.

---

## Scoring Summary

| Criterion | Weight |
|-----------|--------|
| Profile completeness | 10% |
| Evidence quality | 15% |
| Axis accuracy | 25% |
| Gap identification | 25% |
| Level recommendation | 15% |
| Special cases (greenfield + legacy + drift) | 10% |

**Overall pass threshold:** ≥75% weighted score, with zero F grades on gap identification or level recommendation.
