# AI-101 Machine Learning Assignment — Three Data Modalities

| Field | Value |
| --- | --- |
| **Student Name** | Urva Khan |
| **Roll Number** | 70163684 |
| **Section** | B |
| **Course** | Introduction to Artificial Intelligence (AI-101), Fall 2026 |
| **Primary Graded Tasks (3)** | `A1`, `B1`, `C1` *(1 per pool; change if needed before CR submission)* |
| **Bonus Attempt** | Yes — All 9 tasks (`A1`–`A3`, `B1`–`B3`, `C1`–`C3`) |

---

## Repository Structure

| Pool | ID | Task | Notebook | Report (PDF & TeX) | Data Guide |
| --- | --- | --- | --- | --- | --- |
| Pool A (Numerical) | **A1** *(Primary)* | Breast Cancer Diagnosis | [A1_notebook.ipynb](A1_Breast_Cancer/A1_notebook.ipynb) | [70163684_A1_Report.tex](A1_Breast_Cancer/report/source/70163684_A1_Report.tex) | [data/README.md](A1_Breast_Cancer/data/README.md) |
| Pool A (Numerical) | **A2** *(Bonus)* | Concrete Compressive Strength | [A2_notebook.ipynb](A2_Concrete_Strength/A2_notebook.ipynb) | [70163684_A2_Report.tex](A2_Concrete_Strength/report/source/70163684_A2_Report.tex) | [data/README.md](A2_Concrete_Strength/data/README.md) |
| Pool A (Numerical) | **A3** *(Bonus)* | Dry Bean Variety Recognition | [A3_notebook.ipynb](A3_Dry_Bean/A3_notebook.ipynb) | [70163684_A3_Report.tex](A3_Dry_Bean/report/source/70163684_A3_Report.tex) | [data/README.md](A3_Dry_Bean/data/README.md) |
| Pool B (Mixed) | **B1** *(Primary)* | Fraudulent Job Postings | [B1_notebook.ipynb](B1_Fake_Job_Postings/B1_notebook.ipynb) | [70163684_B1_Report.tex](B1_Fake_Job_Postings/report/source/70163684_B1_Report.tex) | [data/README.md](B1_Fake_Job_Postings/data/README.md) |
| Pool B (Mixed) | **B2** *(Bonus)* | Wine Critic-Score Prediction | [B2_notebook.ipynb](B2_Wine_Reviews/B2_notebook.ipynb) | [70163684_B2_Report.tex](B2_Wine_Reviews/report/source/70163684_B2_Report.tex) | [data/README.md](B2_Wine_Reviews/data/README.md) |
| Pool B (Mixed) | **B3** *(Bonus)* | Clothing Review Star Ratings | [B3_notebook.ipynb](B3_Clothing_Reviews/B3_notebook.ipynb) | [70163684_B3_Report.tex](B3_Clothing_Reviews/report/source/70163684_B3_Report.tex) | [data/README.md](B3_Clothing_Reviews/data/README.md) |
| Pool C (Seq2Seq) | **C1** *(Primary)* | English → Urdu NMT | [C1_notebook.ipynb](C1_English_Urdu_NMT/C1_notebook.ipynb) | [70163684_C1_Report.tex](C1_English_Urdu_NMT/report/source/70163684_C1_Report.tex) | [data/README.md](C1_English_Urdu_NMT/data/README.md) |
| Pool C (Seq2Seq) | **C2** *(Bonus)* | BBC News Summarisation (XSum) | [C2_notebook.ipynb](C2_News_Summarisation/C2_notebook.ipynb) | [70163684_C2_Report.tex](C2_News_Summarisation/report/source/70163684_C2_Report.tex) | [data/README.md](C2_News_Summarisation/data/README.md) |
| Pool C (Seq2Seq) | **C3** *(Bonus)* | Image Captioning (Flickr8k) | [C3_notebook.ipynb](C3_Image_Captioning/C3_notebook.ipynb) | [70163684_C3_Report.tex](C3_Image_Captioning/report/source/70163684_C3_Report.tex) | [data/README.md](C3_Image_Captioning/data/README.md) |

---

## How to Run the Code

1. **Create a Python 3.11 environment** (or upload notebooks to Google Colab / Kaggle):
   ```bash
   python -m venv venv
   source venv/bin/activate   # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. **Download datasets** following each task's `data/README.md` (datasets are excluded from Git via `.gitignore`).
   - Pool A datasets download automatically via `scikit-learn` / `ucimlrepo`.
   - Pool B & C3 Kaggle datasets can be attached directly in Kaggle Notebooks or fetched via `kagglehub` / Kaggle CLI.
   - Pool C1 & C2 datasets download automatically via Hugging Face `datasets`.
3. **Run each notebook top-to-bottom** (`Run All`) with fixed random seed `42`. All figures are saved automatically to `<TaskFolder>/figures/`, and a summary table is printed for direct inclusion in the report.
4. **Compile reports on Overleaf** (or locally with `pdflatex` / `xelatex` for C1 Urdu script) and place the resulting PDF at `<TaskFolder>/report/70163684_<TaskID>_Report.pdf`.

---

## Submission Notes

- Make at least **5 meaningful commits per task** as you execute notebooks, commit figures, and compile final PDFs.
- Tag the final commit before submission:
  ```bash
  git tag -a submission -m "Final submission - AI101 ML Assignment"
  git push origin submission
  ```
- Switch repository visibility to **Public** before submitting the link to the Class Representative (CR).
