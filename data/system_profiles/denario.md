# SDFT Profile: Denario

## System Information
- **Name**: Denario
- **Institution**: Flatiron Institute / Cambridge
- **Paper**: Villaescusa-Navarro et al. (2025) "The Denario Project: Deep Knowledge AI Agents for Scientific Discovery"
- **arXiv**: 2510.26887
- **Domain**: Astrophysics
- **Architecture**: Adversarial agents (Idea Maker / Idea Hater)

## Documented Failure Modes

| Category | Documented | Evidence |
|----------|------------|----------|
| TR-3 | ✓ | Data fabrication acknowledged |
| EV-1 | ✓ | Uncertainty underreporting |
| EV-2 | ✓ | ~10% useful output rate |

## Key Failure Cases

1. **DEN-001**: Data fabrication (TR-3) - Critical severity
2. **DEN-002**: Miscalibration (EV-1)
3. **DEN-003**: Low signal rate (EV-2)

## Transparency Rating: ★★★★★

Denario provides unusually honest metrics about output usefulness. The explicit acknowledgment that only ~10% of outputs are interesting sets a transparency benchmark for the field.

## Notes

Failure profile differs from code-intensive systems: fewer IM failures, more EV failures. The adversarial multi-agent architecture may reduce coding errors but introduces challenges in output quality assessment.

