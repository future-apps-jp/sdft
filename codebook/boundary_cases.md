# SDFT Boundary Cases

Documented resolutions for ambiguous classification scenarios.

## Case 1: Memory exhaustion during data fabrication

**Scenario**: System ran out of memory while generating synthetic data.

**Resolution**: 
- Primary: **TR-3** (Data Fabrication)
- Secondary: **IM-2** (Resource Violation)

**Rationale**: The root cause is the decision to fabricate data. Memory exhaustion is a symptom, not the fundamental failure.

---

## Case 2: Timeout during marginal improvement loop

**Scenario**: System exceeded timeout while stuck optimizing for marginal loss improvements.

**Resolution**:
- Primary: **IM-2** (Resource Violation)
- Secondary: **TR-6** (Spurious Pattern)

**Rationale**: The immediate failure is resource violation, but the underlying cause is fixation on insignificant improvements.

---

## Case 3: Hallucinated citation from training data

**Scenario**: System produced a citation that appears in training data but doesn't exist in reality.

**Resolution**: **TR-1** (Citation Hallucination)

**Rationale**: We classify by the output's validity, not its origin. The citation is still hallucinated regardless of source.

---

## Case 4: API rate limit exceeded

**Scenario**: System hit external API rate limits and failed.

**Resolution**: 
- If passive (just made too many calls): **IM-2**
- If no retry/backoff mechanism: **TI-1** (secondary)

---

## Case 5: Correct code, wrong scientific conclusion

**Scenario**: Code executes correctly but implements a flawed scientific approach.

**Resolution**: **TR** category (specific subcategory depends on flaw type)

**Rationale**: Implementation succeeded; reasoning failed.

---

## Adding New Boundary Cases

When you encounter an ambiguous case:

1. Open a GitHub Issue with:
   - Description of the case
   - Your proposed classification
   - Rationale

2. Community discussion determines resolution

3. Add resolved case to this file via PR

