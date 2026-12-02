# AI-101 Machine Learning Assignment — Complete Portfolio (Core + All 6 Bonus Tasks)

- **Student Name:** Muhammad Usman
- **Roll Number:** `70177852`
- **Section:** A
- **Course:** AI-101 — Introduction to Artificial Intelligence / Machine Learning
- **Department:** Department of Intelligent Systems, The University of Lahore
- **Repository Scope:** **3 Core Graded Tasks (`A3`, `B1`, `C2`) + All 6 Bonus Tasks (`A1`, `A2`, `B2`, `B3`, `C1`, `C3`)**

---

## Complete Task Matrix (All 9 Tasks Completed)

| Task ID | Tier | Domain & Problem Statement | Benchmark Dataset | Best Model / Key Result | Folder & Deliverables |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **A1** | Bonus (+5) | **Medical Tabular Classification:** Breast Cancer Diagnosis | UCI Breast Cancer Wisconsin (ID 17, $N=569$) | Calibrated RBF-SVM / MLP ($\text{ROC-AUC} = 0.996$, high sensitivity screening) | `A1_Breast_Cancer_Diagnosis/` (`A1_notebook.ipynb`, `70177852_A1_Report.pdf`, 2 figures) |
| **A2** | Bonus (+5) | **Engineering Tabular Regression:** Concrete Compressive Strength | UCI Concrete Strength (ID 165, $N=1,030$) | Gradient Boosting Regressor ($R^2 > 0.91$, $\text{RMSE} \approx 4.6\text{ MPa}$) | `A2_Concrete_Compressive_Strength/` (`A2_notebook.ipynb`, `70177852_A2_Report.pdf`, 2 figures) |
| **A3** | **Core** | **Multi-Class Tabular Classification:** Dry Bean Grain Varieties | UCI Dry Bean Dataset (ID 602, $N=13,611$) | RBF-SVM / Gradient Boosting ($7$-class morphological classification) | `A3_*` (`A3_notebook.ipynb`, `70177852_A3_Report.pdf`, 2 figures) |
| **B1** | **Core** | **Imbalanced Text Classification:** Fake Job Posting Detection | EMSCAD Recruitment Corpus ($N=17,880$) | Hybrid TF-IDF + Metadata Classifier ($\text{PR-AUC}$ & threshold tuned) | `B1_*` (`B1_notebook.ipynb`, `70177852_B1_Report.pdf`, 2 figures) |
| **B2** | Bonus (+5) | **Fine-Grained NLP:** Aspect-Based Sentiment Analysis (ABSA) | SemEval-2014 Restaurant Reviews | Hybrid Aspect-Window + TF-IDF LinearSVC / Ridge Classifier | `B2_Aspect_Based_Sentiment/` (`B2_notebook.ipynb`, `70177852_B2_Report.pdf`, 2 figures) |
| **B3** | Bonus (+5) | **Cost-Sensitive NLP:** Spam & Phishing SMS Detection | UCI SMS Spam Collection (ID 228, $N=5,169$ unique) | Calibrated LinearSVC Hybrid ($\text{Acc} = 98.97\%$, $\text{F1} = 0.9583$, $\text{PR-AUC} = 0.9889$) | `B3_Spam_Phishing_Detection/` (`B3_notebook.ipynb`, `70177852_B3_Report.pdf`, 2 figures) |
| **C1** | Bonus (+5) | **Biometric Computer Vision:** Multi-Class Face Recognition | AT&T Olivetti Faces ($N=400$, $40$ subjects) | HOG + PCA ($k=80$) + RBF-SVM ($\text{Val Acc} = 97.50\%$, $\text{Test Acc} = 100.0\%$) | `C1_Multi_Class_Visual_Recognition/` (`C1_notebook.ipynb`, `70177852_C1_Report.pdf`, 2 figures) |
| **C2** | **Core** | **Sequence-to-Sequence NLP:** News Article Summarization | BBC XSum Summarization Benchmark | Extractive & Abstractive Summarization (ROUGE-1 / ROUGE-2 / ROUGE-L) | `C2_*` (`C2_notebook.ipynb`, `70177852_C2_Report.pdf`, 2 figures) |
| **C3** | Bonus (+5) | **Industrial Computer Vision:** Steel Surface Defect Detection | UCI Steel Plates Faults (ID 198, $N=1,941$) | Gradient Boosting ($\text{Test Acc} = 82.88\%$) & Balanced RF ($\text{Macro-F1} = 0.8336$) | `C3_Visual_Quality_Inspection/` (`C3_notebook.ipynb`, `70177852_C3_Report.pdf`, 2 figures) |

---

## Engineering & Methodological Standards Across All 9 Tasks

1. **Zero Data Leakage:** All datasets were partitioned via stratified splitting (`train_test_split` with fixed `SEED = 42`) prior to fitting scalers, vectorizers, PCA projections, or threshold policies. Exact text deduplication was enforced in NLP tasks (`B3`) to prevent cross-split memorization.
2. **Multi-Family Benchmarking & Ablation:** Every task compares **4 distinct model families** (linear, kernel, bagged/boosted tree ensembles, and neural/graph baselines) alongside systematic **feature-modality or dimensionality ablations**.
3. **Domain-Aligned Evaluation Metrics:** Imbalanced classification tasks prioritize **PR-AUC, Macro-F1, and asymmetric cost matrices** rather than raw accuracy alone; regression tasks report **RMSE, MAE, and $R^2$**; summarization reports **ROUGE-1/2/L**.
4. **Strict 2-Page IEEE Documentation:** Every task directory includes a compiled **2-page IEEE double-column technical report (`70177852_<TaskID>_Report.pdf`)** with high-resolution (`300 DPI`) exploratory and experimental figures.

---

## Reproducibility Instructions

```bash
git clone [https://github.com/usmanshabal12-del/AI101-ML-Assignment-70177852.git](https://github.com/usmanshabal12-del/AI101-ML-Assignment-70177852.git)
cd AI101-ML-Assignment-70177852
pip install -r requirements.txt
