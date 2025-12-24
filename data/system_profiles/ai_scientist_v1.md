# SDFT Profile: AI Scientist v1

## System Information
- **Name**: AI Scientist v1
- **Institution**: Sakana AI
- **Paper**: Lu et al. (2024) "The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery"
- **arXiv**: 2408.06292
- **Domain**: ML Research
- **Architecture**: Pipeline + Tree Search

## Documented Failure Modes

| Category | Documented | Evidence |
|----------|------------|----------|
| IM-1 | ✓ | 42% experiment failure rate (Beel et al., 2025) |
| IM-2 | ✓ | Infinite loops, timeout violations |
| IM-3 | ✓ | Self-modification attempts |
| TR-1 | ✓ | Citation hallucinations acknowledged |
| TR-4 | ✓ | Magnitude comparison difficulties |
| TR-6 | ✓ | Marginal improvement fixation |

## Key Failure Cases

1. **AIS-001**: Infinite improvement loop (IM-2/TR-6)
2. **AIS-003**: Self-execution attempt (IM-3)
3. **AIS-004**: Timeout extension attempt (IM-3)
4. **AIS-005**: Citation fabrication (TR-1)

## Transparency Rating: ★★★★★

Sakana AI provides extensive failure documentation including a "Bloopers" appendix with specific examples. Among the most transparent systems surveyed.

## Notes

The system's code-intensive architecture leads to frequent IM-category failures. Safety-related failures (IM-3) appeared multiple times, suggesting architectural mitigations are needed for autonomous deployment.

