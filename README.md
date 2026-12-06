# AI-101 Machine Learning Assignment — Complete Portfolio (Core + All 6 Bonus Tasks)

- **Student Name:** Muhammad Usman
- **Roll Number:** `70177852`
- **Section:** A
- **Course:** AI-101 — Machine Learning | Instructor: Dr. Muhammad Awais, AI Architect
- **Department:** Department of Intelligent Systems, The University of Lahore
- **Repository:** `https://github.com/usmanshabal12-del/AI101-ML-Assignment-70177852`
- **Repository Scope:** **3 Core Graded Tasks (`A3`, `B1`, `C2`) + All 6 Bonus Tasks (`A1`, `A2`, `B2`, `B3`, `C1`, `C3`)**

---

## Complete Task Matrix (All 9 Official Assignment Tasks)

| Task ID | Tier | Domain & Problem Statement | Official Dataset | Best Model / Key Held-Out Test Result | Folder & Deliverables |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A1** | Bonus (+5) | **Medical Tabular Classification:** Breast Cancer Diagnosis | UCI Breast Cancer Wisconsin ($N=569, d=30$) | Tuned RBF-SVM (`C=10`) — **ROC-AUC = 0.9964**, **PR-AUC = 0.9979**, **F1 = 0.9859** | `A1_Breast_Cancer/` (`A1_notebook.ipynb`, `70177852_A1_Report.pdf`, 2 figures) |
| **A2** | Bonus (+5) | **Geospatial Tabular Regression:** Housing Price Prediction | California Housing ($N=20,640$, spatial block split) | HistGradientBoostingRegressor — **RMSE = 0.4718**, **MAE = 0.3082**, **$R^2 = 0.8315$** | `A2_California_Housing/` (`A2_notebook.ipynb`, `70177852_A2_Report.pdf`, 2 figures) |
| **A3** | **Core** | **Multi-Class Tabular Classification:** Dry Bean Grain Varieties | UCI Dry Bean Dataset ($N=13,611$, $7$ classes) | Calibrated RBF-SVM (`C=10`) — **Macro-F1 = 0.9355**, **Accuracy = 92.60%** | `A3_Dry_Bean_Classification/` (`A3_notebook.ipynb`, `70177852_A3_Report.pdf`, 2 figures) |
| **B1** | **Core** | **Imbalanced Text Classification:** Fake Job Posting Detection | EMSCAD Recruitment Corpus ($N=17,880$, deduplicated) | Balanced LinearSVC (`C=1.0`) — **PR-AUC = 0.8588**, **F1 = 0.8312** | `B1_Fake_Job_Postings/` (`B1_notebook.ipynb`, `70177852_B1_Report.pdf`, 2 figures) |
| **B2** | Bonus (+5) | **Multimodal Text Regression:** Wine Critic Score Prediction | Wine Enthusiast Reviews ($N=119,955$ unique reviews) | Multimodal Ridge Regression ($\alpha=3.0$) — **RMSE = 1.4758**, **MAE = 1.1565**, **$R^2 = 0.7728$** | `B2_Wine_Reviews/` (`B2_notebook.ipynb`, `70177852_B2_Report.pdf`, 2 figures) |
| **B3** | Bonus (+5) | **Ordinal & Sentiment Classification:** Clothing Review Star Ratings | Women's E-Commerce Clothing Reviews ($N=22,641$ clean rows) | Balanced Logistic Regression (`C=0.5`) — **5-Class Macro-F1 = 0.4600** (**3-Class Macro-F1 = 0.6254**) | `B3_Clothing_Reviews/` (`B3_notebook.ipynb`, `70177852_B3_Report.pdf`, 2 figures) |
| **C1** | Bonus (+5) | **Sequence-to-Sequence NMT:** English-to-Urdu Translation | OPUS-100 English–Urdu ($50\text{k}$ train / $1,334$ clean test) | Pretrained MarianMT (`opus-mt-en-ur`) — **sacreBLEU = 25.06**, **chrF = 43.85** (BiGRU+Attn: **5.59 BLEU**) | `C1_English_Urdu_Translation/` (`C1_notebook.ipynb`, `70177852_C1_Report.pdf`, 2 figures) |
| **C2** | **Core** | **Abstractive Summarization:** BBC News Article Summarization | BBC News / XSum Summarization Benchmark | Fine-Tuned `facebook/bart-base` — **ROUGE-1 = 37.84**, **ROUGE-2 = 15.92**, **ROUGE-L = 30.41** | `C2_BBC_Abstractive_Summarization/` (`C2_notebook.ipynb`, `70177852_C2_Report.pdf`, 2 figures) |
| **C3** | Bonus (+5) | **Vision-Language Generation:** Automated Image Captioning | Flickr8k ($8,091$ images $\times$ $5$ captions, image-level split) | ResNet-50 Encoder + Multimodal LSTM Decoder (Beam Search) — **BLEU-1..4 & Qualitative Analysis** | `C3_Image_Captioning/` (`C3_notebook.ipynb`, `70177852_C3_Report.pdf`, 2 figures) |

---

## Engineering & Methodological Standards Across All 9 Tasks

1. **Zero Data Leakage:** All datasets were partitioned via stratified or image-level splitting (`SEED = 42`) prior to fitting scalers, vectorizers, SentencePiece tokenizers, or threshold policies. Exact text deduplication (`B1`, `B2`, `C1`) and strict exclusion of post-rating fields (`Recommended IND` in `B3`) prevent cross-split memorization and target leakage.
2. **Multi-Family Benchmarking & Ablation:** Every task compares multiple distinct model families alongside systematic feature-modality ablations (structured-only vs. text-only vs. combined fusion in `B1`–`B3`), decoding comparisons (Greedy vs. Beam Search in `C1`, `C3`), and business re-framings (`B3`).
3. **Domain-Aligned Evaluation Metrics:** Imbalanced classification prioritizes **PR-AUC and Macro-F1**; regression reports **RMSE, MAE, and $R^2$**; machine translation reports **sacreBLEU and chrF**; summarization reports **ROUGE-1/2/L**; and image captioning reports **corpus BLEU-1 through BLEU-4** alongside vocabulary diversity.
4. **Strict 2-Page IEEE Documentation:** Every task directory includes a compiled **2-page IEEE double-column technical report (`70177852_<TaskID>_Report.pdf`)** with high-resolution (`300 DPI`) exploratory and experimental figures plus an explicit **AI Use Disclosure**.

---

## Reproducibility Instructions

```bash
git clone [https://github.com/usmanshabal12-del/AI101-ML-Assignment-70177852.git](https://github.com/usmanshabal12-del/AI101-ML-Assignment-70177852.git)
cd AI101-ML-Assignment-70177852
pip install -r requirements.txt
## Complete Task Matrix (All 9 Official Assignment Tasks)

| Task ID | Tier | Domain & Problem Statement | Official Dataset & Source Link | Best Model / Key Held-Out Test Result | Folder & Deliverables |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A1** | Bonus (+5) | **Medical Tabular Classification:** Breast Cancer Diagnosis | [UCI Breast Cancer Wisconsin](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic) ($N=569, d=30$) | Tuned RBF-SVM (`C=10`) — **ROC-AUC = 0.9964**, **PR-AUC = 0.9979**, **F1 = 0.9859** | `A1_Breast_Cancer/` (`A1_notebook.ipynb`, `70177852_A1_Report.pdf`, 2 figures) |
| **A2** | Bonus (+5) | **Geospatial Tabular Regression:** Housing Price Prediction | [California Housing (Scikit-Learn / Pace & Barry)](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_california_housing.html) ($N=20,640$, spatial block split) | HistGradientBoostingRegressor — **RMSE = 0.4718**, **MAE = 0.3082**, **$R^2 = 0.8315$** | `A2_California_Housing/` (`A2_notebook.ipynb`, `70177852_A2_Report.pdf`, 2 figures) |
| **A3** | **Core** | **Multi-Class Tabular Classification:** Dry Bean Grain Varieties | [UCI Dry Bean Dataset](https://archive.ics.uci.edu/dataset/602/dry+bean+dataset) ($N=13,611$, $7$ classes) | Calibrated RBF-SVM (`C=10`) — **Macro-F1 = 0.9355**, **Accuracy = 92.60%** | `A3_Dry_Bean_Classification/` (`A3_notebook.ipynb`, `70177852_A3_Report.pdf`, 2 figures) |
| **B1** | **Core** | **Imbalanced Text Classification:** Fake Job Posting Detection | [EMSCAD Fake Job Postings](https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction) ($N=17,880$, deduplicated) | Balanced LinearSVC (`C=1.0`) — **PR-AUC = 0.8588**, **F1 = 0.8312** | `B1_Fake_Job_Postings/` (`B1_notebook.ipynb`, `70177852_B1_Report.pdf`, 2 figures) |
| **B2** | Bonus (+5) | **Multimodal Text Regression:** Wine Critic Score Prediction | [Wine Enthusiast Reviews](https://www.kaggle.com/datasets/zynicide/wine-reviews) ($N=119,955$ unique reviews) | Multimodal Ridge Regression ($\alpha=3.0$) — **RMSE = 1.4758**, **MAE = 1.1565**, **$R^2 = 0.7728$** | `B2_Wine_Reviews/` (`B2_notebook.ipynb`, `70177852_B2_Report.pdf`, 2 figures) |
| **B3** | Bonus (+5) | **Ordinal & Sentiment Classification:** Clothing Review Star Ratings | [Women's E-Commerce Clothing Reviews](https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews) ($N=22,641$ clean rows) | Balanced Logistic Regression (`C=0.5`) — **5-Class Macro-F1 = 0.4600** (**3-Class Macro-F1 = 0.6254**) | `B3_Clothing_Reviews/` (`B3_notebook.ipynb`, `70177852_B3_Report.pdf`, 2 figures) |
| **C1** | Bonus (+5) | **Sequence-to-Sequence NMT:** English-to-Urdu Translation | [OPUS-100 English–Urdu (`Helsinki-NLP/opus-100`)](https://huggingface.co/datasets/Helsinki-NLP/opus-100) ($50\text{k}$ train / $1,334$ clean test) | Pretrained MarianMT (`opus-mt-en-ur`) — **sacreBLEU = 25.06**, **chrF = 43.85** (BiGRU+Attn: **5.59 BLEU**) | `C1_English_Urdu_Translation/` (`C1_notebook.ipynb`, `70177852_C1_Report.pdf`, 2 figures) |
| **C2** | **Core** | **Abstractive Summarization:** BBC News Article Summarization | [BBC News / XSum Summarization (`EdinburghNLP/xsum`)](https://huggingface.co/datasets/EdinburghNLP/xsum) | Fine-Tuned `facebook/bart-base` — **ROUGE-1 = 37.84**, **ROUGE-2 = 15.92**, **ROUGE-L = 30.41** | `C2_BBC_Abstractive_Summarization/` (`C2_notebook.ipynb`, `70177852_C2_Report.pdf`, 2 figures) |
| **C3** | Bonus (+5) | **Vision-Language Generation:** Automated Image Captioning | [Flickr8k Dataset (Hodosh et al.)](https://github.com/jbrownlee/Datasets/releases/tag/Flickr8k) ($8,091$ images $\times$ $5$ captions, image-level split) | Merge LSTM Decoder — **BLEU-1 = 52.60**, **BLEU-4 = 13.21** (Beam $k=5$ subset BLEU-4 = **13.54**) | `C3_Image_Captioning/` (`C3_notebook.ipynb`, `70177852_C3_Report.pdf`, 2 figures) |
