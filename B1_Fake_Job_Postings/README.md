# Task B1: Fraudulent Job Posting Detection (EMSCAD Recruitment Dataset)

- **Student:** Muhammad Usman (Roll No: 70177852, Section A)
- **Institution:** Department of Intelligent Systems, The University of Lahore
- **Dataset:** Employment Scam Aegean Dataset (EMSCAD; $N = 17,880$ job postings across $18$ textual and structured metadata attributes, exhibiting severe class imbalance with $\approx 4.84\%$ fraudulent listings)
- **Methodology:** Leakage-free stratified train/validation/test partitioning, hybrid TF-IDF lexical representation fused with structured missingness and corporate-profile indicators, class-imbalance handling (`class_weight='balanced'`), multi-model benchmarking (Multinomial Naive Bayes, Logistic Regression, LinearSVC, Random Forest), and Precision-Recall (PR-AUC) / decision-threshold optimization
- **Deliverables:**
  - `B1_notebook.ipynb` — Executed Jupyter/Colab notebook with full EDA, text/metadata feature engineering, model training, and evaluation
  - `70177852_B1_Report.pdf` — Two-page IEEE double-column technical report
  - `B1_eda_figure.png` — Exploratory class distribution and metadata missingness/fraud-rate comparison plot
  - `B1_results_figure.png` — Multi-model benchmark comparison and Precision-Recall / confusion matrix diagnostics
