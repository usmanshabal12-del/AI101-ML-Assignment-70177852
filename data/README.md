# Dataset Download Instructions

Large dataset files are excluded from this repository per assignment guidelines. Use the commands below to reproduce the datasets:

## 1. Task A3: UCI Dry Bean Dataset (ID 602)
```python
from ucimlrepo import fetch_ucirepo
dry_bean = fetch_ucirepo(id=602)
X, y = dry_bean.data.features, dry_bean.data.targets
