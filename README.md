# SDFT: Scientific Discovery Failure Taxonomy

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Paper](https://img.shields.io/badge/Paper-arXiv-red.svg)](https://arxiv.org/)

A systematic framework for classifying failures in autonomous AI scientist systems.

## Overview

This repository accompanies the paper:

> Kohashiguchi, H. (2025). **"When AI Scientists Fail: A Systematic Taxonomy of Failure Modes."**

SDFT (Scientific Discovery Failure Taxonomy) provides:
- **4 top-level categories**: Implementation (IM), Theoretical Reasoning (TR), Evaluation (EV), Tool Integration (TI)
- **16 subcategories** for fine-grained failure classification
- **Codebook** with detailed classification guidelines
- **Curated dataset** of 50+ documented failure cases

## SDFT Categories at a Glance

| Category | Description | Example |
|----------|-------------|---------|
| **IM** Implementation | Code/execution failures | Syntax errors, resource violations |
| **TR** Theoretical Reasoning | Scientific reasoning failures | Citation hallucination, data fabrication |
| **EV** Evaluation | Self-assessment failures | Miscalibration, low signal rate |
| **TI** Tool Integration | External interface failures | API misuse, no graceful degradation |

## Repository Structure

```
sdft/
├── README.md
├── LICENSE
├── CONTRIBUTING.md
├── codebook/
│   ├── SDFT_CODEBOOK_v1.md      # Classification guidelines
│   └── boundary_cases.md         # Ambiguous case decisions
├── data/
│   ├── failure_cases.json        # Curated failure dataset
│   ├── schema.json               # Data format specification
│   └── system_profiles/          # Per-system SDFT profiles
│       ├── ai_scientist_v1.md
│       ├── ai_scientist_v2.md
│       └── denario.md
└── paper/
    └── main.pdf                  # Paper PDF
```

## Quick Start

```python
import json

# Load failure cases
with open('data/failure_cases.json') as f:
    data = json.load(f)

# Count by primary category
from collections import Counter
categories = Counter(case['primary_category'] for case in data['cases'])
print(categories)
# Output: Counter({'IM-3': 2, 'TR-3': 1, 'TR-1': 1, ...})
```

## Contributing

We welcome contributions from the community! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Ways to Contribute
- **Add failure cases**: Document failures from new AI scientist systems
- **Improve codebook**: Clarify category boundaries based on edge cases
- **Conduct IRR studies**: Help validate SDFT reliability with independent coding

## Inter-Rater Reliability Validation

We invite researchers to participate in validating SDFT. The proposed protocol:

1. Use cases in `data/failure_cases.json` as training set
2. Independently classify without seeing others' responses
3. Calculate Fleiss' κ (target: κ > 0.7 for top-level categories)
4. Report results via GitHub Issues or Pull Request

## Citation

```bibtex
@article{kohashiguchi2025sdft,
  title={When {AI} Scientists Fail: A Systematic Taxonomy of Failure Modes},
  author={Kohashiguchi, Hiroshi},
  year={2025},
  note={GitHub: https://github.com/future-apps-jp/sdft}
}
```

## License

- **Code**: MIT License
- **Data & Codebook**: [CC-BY-4.0](https://creativecommons.org/licenses/by/4.0/)

## Contact

- **Author**: Hiroshi Kohashiguchi
- **Email**: hiroshi.kohashiguchi@future-apps.jp
- **Issues**: https://github.com/future-apps-jp/sdft/issues

