# Contributing to SDFT

Thank you for your interest in contributing to SDFT! This document provides guidelines for contributions.

## Types of Contributions

### 1. Adding Failure Cases

To add a new failure case:

1. Fork this repository
2. Add an entry to `data/failure_cases.json` following the schema
3. Ensure your case includes:
   - Source citation (paper, documentation, or official report)
   - Clear description of the failure
   - Primary SDFT category (and secondary if applicable)
   - Severity rating (low/medium/high/critical)
4. Submit a Pull Request

**Example entry:**
```json
{
  "id": "NEW-001",
  "system": "System Name",
  "source": "Author et al. (2025), Section X",
  "description": "Clear description of what failed",
  "primary_category": "TR-1",
  "secondary_category": null,
  "severity": "medium",
  "mitigation": "How it was or could be addressed",
  "notes": "Additional context"
}
```

### 2. Improving the Codebook

If you encounter cases that don't fit existing categories:

1. Open an Issue describing the ambiguous case
2. Propose how it should be classified with rationale
3. Community discussion will determine if codebook updates are needed
4. Submit PR to `codebook/boundary_cases.md` with the resolution

### 3. Conducting IRR Studies

We especially welcome independent inter-rater reliability studies:

1. Use `data/failure_cases.json` as your dataset
2. Have 3+ independent coders classify cases
3. Calculate Cohen's κ (pairwise) or Fleiss' κ (multi-rater)
4. Share results via:
   - GitHub Issue with summary statistics
   - Pull Request adding your study to `validation/` directory

**Reporting template:**
```markdown
## IRR Study Report
- **Date**: YYYY-MM-DD
- **Coders**: N coders with [background description]
- **Dataset**: N cases from failure_cases.json
- **Results**:
  - Fleiss' κ (top-level): X.XX
  - Cohen's κ (subcategories): X.XX
- **Confusion patterns**: [Categories most often confused]
```

## Code of Conduct

- Be respectful and constructive
- Focus on improving the taxonomy, not criticizing systems
- Cite sources accurately
- Acknowledge uncertainty in ambiguous cases

## Questions?

Open an Issue or contact the maintainer at hiroshi.kohashiguchi@future-apps.jp

