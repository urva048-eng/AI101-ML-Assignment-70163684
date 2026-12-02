# Dataset Guide — C2: XSum (Extreme Summarisation of BBC News)

- **Source:** Hugging Face (`EdinburghNLP/xsum`)
- **URL:** https://huggingface.co/datasets/EdinburghNLP/xsum
- **Citation:** Narayan, S., Cohen, S. B., & Lapata, M. (2018). Don't give me the details, just the summary! Topic-aware convolutional neural networks for extreme summarization. *EMNLP 2018*.
- **Licence:** MIT / BBC non-commercial research use

## How to Load
The notebook downloads `EdinburghNLP/xsum` automatically via `datasets.load_dataset("EdinburghNLP/xsum")` and samples fixed-seed 20,000 train / 1,000 validation / 1,000 test articles. Run on Google Colab T4 GPU or Kaggle GPU.
