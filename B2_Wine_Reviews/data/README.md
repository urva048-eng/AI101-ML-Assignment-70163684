# Dataset Guide — B2: Wine Reviews (WineEnthusiast)

- **Source:** Kaggle (`zynicide/wine-reviews`, file `winemag-data-130k-v2.csv`)
- **URL:** https://www.kaggle.com/datasets/zynicide/wine-reviews
- **Citation:** Thoutt, Z. (2017). Wine Reviews Dataset (scraped from WineEnthusiast). Kaggle.
- **Licence:** CC BY-NC-SA 4.0

## How to Download
1. **Kaggle Notebooks:** Click **Add Input** and attach `zynicide/wine-reviews`.
2. **Colab / Local:**
   ```bash
   kaggle datasets download -d zynicide/wine-reviews -p data/ --unzip
   ```
   Ensure `winemag-data-130k-v2.csv` is inside `data/` (never commit CSV files to Git).
