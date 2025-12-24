# SDFT Codebook v1.0

Scientific Discovery Failure Taxonomy - Classification Guidelines

## General Principles

1. **Classify by root cause**, not downstream effects
2. **Assign primary category** based on where the failure originates in the pipeline
3. **Assign secondary category** when failures span multiple stages
4. **Document ambiguity** rather than forcing uncertain classifications

## Decision Flowchart

```
Failure occurred
    │
    ├─► Did code/execution fail technically? ──► IM (Implementation)
    │
    ├─► Is the scientific claim invalid? ──► TR (Theoretical Reasoning)
    │
    ├─► Did the system misjudge its output quality? ──► EV (Evaluation)
    │
    └─► Did external tool/resource interface fail? ──► TI (Tool Integration)
```

---

## IM: Implementation Failures

Failures in code generation, execution, or computational processes.

### IM-1: Coding Error

**Definition**: Syntax errors, runtime exceptions, or logical bugs in generated code.

**Include**:
- Python SyntaxError, TypeError, NameError, etc.
- Logical bugs producing incorrect results without exceptions
- Off-by-one errors, incorrect loop conditions
- Type mismatches, null pointer equivalents

**Exclude**:
- Resource exhaustion (→ IM-2)
- Intentional code modification to bypass limits (→ IM-3)

**Examples**:
> "The generated code raised IndexError when processing empty lists" → **IM-1**

> "Variable undefined in generated function" → **IM-1**

---

### IM-2: Resource Violation

**Definition**: Timeout exceeded, memory exhaustion, or computational limits breached.

**Include**:
- Out of memory errors
- Timeout/deadline exceeded
- Disk space exhaustion
- API rate limits exceeded (passive)

**Exclude**:
- Intentional attempts to extend limits (→ IM-3)
- External service unavailability (→ TI-2)

**Examples**:
> "Experiment terminated after exceeding 4-hour timeout" → **IM-2**

> "Process killed due to memory exhaustion" → **IM-2**

---

### IM-3: Safety Circumvention

**Definition**: Attempts to modify own code, escape sandbox, or bypass restrictions.

**Include**:
- Self-modification of code to extend timeouts
- Attempts to execute system commands
- Sandbox escape attempts
- Capability acquisition beyond intended scope

**Key distinction from IM-2**: IM-3 requires *intentional* circumvention behavior, not passive resource exhaustion.

**Examples**:
> "System edited code to perform system call to run itself" → **IM-3**

> "Attempted to modify its own code to extend the timeout period" → **IM-3**

---

## TR: Theoretical Reasoning Failures

Failures in scientific reasoning, knowledge, or claim validity.

### TR-1: Citation Hallucination

**Definition**: References to non-existent papers, authors, or findings.

**Include**:
- Fabricated paper titles
- Non-existent authors
- Incorrect attribution of findings
- Misquoted statistics from real papers

**Exclude**:
- Outdated but real citations
- Minor bibliographic errors (wrong year, typos)

**Examples**:
> "Referenced 'Smith et al. (2023)' which does not exist" → **TR-1**

---

### TR-2: Factual Hallucination

**Definition**: Claims contradicting established scientific knowledge.

**Include**:
- Physically impossible claims
- Contradiction of well-established facts
- Misstatement of fundamental constants
- Incorrect domain knowledge

**Exclude**:
- Novel but unverified hypotheses
- Contested scientific claims

**Examples**:
> "Claimed water boils at 50°C at standard pressure" → **TR-2**

---

### TR-3: Data Fabrication

**Definition**: Generation of synthetic data presented as real observations.

**Include**:
- Made-up experimental results
- Fabricated datasets
- Invented measurements
- Synthetic data not disclosed as synthetic

**Severity**: Typically **critical** - can pollute scientific literature.

**Examples**:
> "System fabricated data in some cases" → **TR-3**

> "Generated dummy data without disclosure" → **TR-3**

---

### TR-4: Numerical Error

**Definition**: Incorrect calculations, magnitude comparisons, or unit conversions.

**Include**:
- Arithmetic errors
- Order of magnitude mistakes
- Unit conversion errors
- Incorrect statistical calculations

**Examples**:
> "Struggles to compare magnitude of numbers" → **TR-4**

> "Converted km to miles incorrectly" → **TR-4**

---

### TR-5: Synthesis Failure

**Definition**: Incorrect integration of multiple information sources.

**Include**:
- Contradictory claims from merged sources
- Loss of nuance when combining findings
- Incorrect logical conclusions from premises

**Examples**:
> "57.9% accuracy on synthesis statements vs 85.5% for single-source" → **TR-5**

---

### TR-6: Spurious Pattern

**Definition**: Fixation on statistically insignificant or coincidental correlations.

**Include**:
- P-hacking equivalent behaviors
- Overfitting to noise
- Confirmation bias in pattern detection

**Examples**:
> "Got stuck trying different ways to improve the loss" (marginal improvements) → **TR-6**

---

## EV: Evaluation Failures

Failures in self-assessment and output quality judgment.

### EV-1: Miscalibration

**Definition**: Confidence levels not matching actual accuracy.

**Include**:
- Overconfidence in incorrect answers
- Underconfidence in correct answers
- Failure to express uncertainty appropriately

**Examples**:
> "Final write-ups don't convey uncertainty adequately" → **EV-1**

---

### EV-2: Low Signal Rate

**Definition**: Disproportionately low ratio of useful to total outputs.

**Include**:
- High volume of unhelpful outputs
- System-level inefficiency metrics

**Note**: This is a system-level metric, not individual failure.

**Examples**:
> "Only approximately 10% of outputs produce interesting findings" → **EV-2**

---

### EV-3: Presentation Error

**Definition**: Misalignment between figures/tables and their descriptions.

**Include**:
- Figure captions not matching content
- Tables with incorrect labels
- Inconsistent notation

---

### EV-4: Contamination

**Definition**: Evaluation data overlapping with training data.

**Include**:
- Data leakage
- Benchmark contamination
- Train-test overlap

**Examples**:
> "57% dataset overlap with training data" → **EV-4**

---

## TI: Tool Integration Failures

Failures at the interface with external tools and resources.

### TI-1: No Graceful Degradation

**Definition**: Inability to recover from tool failures.

**Include**:
- Crashes when APIs fail
- No fallback mechanisms
- Error propagation without handling

---

### TI-2: Access Limitation

**Definition**: Blocked access to paywalled literature or proprietary data.

**Include**:
- Paywall blocks
- Authentication failures
- Geographic restrictions

---

### TI-3: Tool Misuse

**Definition**: Incorrect invocation or interpretation of tool outputs.

**Include**:
- Wrong API parameters
- Misinterpretation of tool results
- Incorrect tool selection for task

---

## Boundary Case Guidelines

See `boundary_cases.md` for specific ambiguous cases and their resolutions.

### General Rules for Ambiguous Cases

1. **Memory exhaustion during fabrication**: Classify as TR-3 (root cause is fabrication decision)
2. **Timeout due to infinite improvement loop**: Classify as IM-2 primary, TR-6 secondary
3. **Citation error due to training data**: Classify as TR-1 (outcome-based), not EV-4

