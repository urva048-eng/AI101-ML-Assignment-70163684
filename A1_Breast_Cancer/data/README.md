# Dataset Guide — A1: Breast Cancer Wisconsin (Diagnostic)

- **Source:** UCI ML Repository (ID 17) / `sklearn.datasets.load_breast_cancer`
- **URL:** https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic
- **Citation:** Street, W. N., Wolberg, W. H., & Mangasarian, O. L. (1993). Nuclear feature extraction for breast tumor diagnosis. *IS&T/SPIE International Symposium on Electronic Imaging*.
- **Licence:** CC BY 4.0

## How to Load
The notebook loads the dataset directly via `sklearn.datasets.load_breast_cancer(as_frame=True)` (no manual download required). Note that we remap `target` so `1 = malignant` (positive class) and `0 = benign`.
