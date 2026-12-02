# Dataset Guide — C3: Flickr8k Image Captioning

- **Source:** Kaggle (`adityajn105/flickr8k`)
- **URL:** https://www.kaggle.com/datasets/adityajn105/flickr8k
- **Citation:** Hodosh, M., Young, P., & Hockenmaier, J. (2013). Framing image description as a ranking task: Data, models and evaluation metrics. *JAIR*, 47, 853–899.
- **Licence:** Flickr terms / academic research use

## How to Download
1. **Kaggle Notebooks:** Click **Add Input** and attach `adityajn105/flickr8k`.
2. **Colab / Local:**
   ```bash
   kaggle datasets download -d adityajn105/flickr8k -p data/ --unzip
   ```
   The notebook expects `captions.txt` and the `Images/` directory inside `data/` (or auto-detects `/kaggle/input/flickr8k`). Run on a GPU runtime.
