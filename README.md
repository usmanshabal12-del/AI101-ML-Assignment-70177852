# AI-101: Machine Learning Assignment (Roll No: 70177852)

- **Student Name:** Muhammad Usman
- **Roll Number:** 70177852 | **Section:** A
- **Course:** AI-101 Introduction to Artificial Intelligence (Department of Intelligent Systems, The University of Lahore)

## Selected Tasks & Summary Results

| Pool | Task | Dataset | Best Model | Primary Metric |
| :--- | :--- | :--- | :--- | :--- |
| **Pool A** | Task A3: Dry Bean Variety Recognition | UCI Dry Bean (13,611 samples, 7 classes) | Class-Balanced RBF SVM ($C=50$) | **Macro-F1 = 0.9379** (Acc: 92.61%) |
| **Pool B** | Task B1: Fake Job Postings Detection | EMSCAD (17,880 rows, 4.84% fraud) | Calibrated Linear SVM (Combined) | **Fraud-F1 = 0.8619** (PR-AUC: 0.9327) |
| **Pool C** | Task C2: Abstractive News Summarisation | BBC XSum (20k / 1k / 1k split) | Fine-tuned `t5-small` | **ROUGE-1 = 27.89** (ROUGE-L: 21.82) |

## Repository Contents
- **Notebooks:** `A3_notebook.ipynb`, `B1_notebook.ipynb`, `C2_notebook.ipynb`
- **Reports (IEEE 2-Page PDFs):** `70177852_A3_Report.pdf`, `70177852_B1_Report.pdf`, `70177852_C2_Report.pdf`
- **Figures:** High-resolution EDA and evaluation PNG plots for all three tasks.
