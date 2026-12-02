# Task A3: Multi-Class Agricultural Grain Classification (UCI Dry Bean Dataset)

- **Student:** Muhammad Usman (Roll No: 70177852, Section A)
- **Institution:** Department of Intelligent Systems, The University of Lahore
- **Dataset:** UCI Dry Bean Dataset (ID 602; $N = 13,611$ grain samples across $16$ geometric & shape morphology features and $7$ dry bean varieties: *Seker, Barbunya, Bombay, Cali, Horoz, Sira, Dermason*)
- **Methodology:** Leakage-free stratified train/validation/test partitioning with training-only feature standardization (`StandardScaler`), multi-model benchmarking (Logistic Regression, RBF-SVM, Random Forest, Gradient Boosting), feature-importance/ablation analysis, and per-class confusion diagnostics
- **Deliverables:**
  - `A3_notebook.ipynb` — Executed Jupyter/Colab notebook with full EDA, preprocessing, model training, and evaluation
  - `70177852_A3_Report.pdf` — Two-page IEEE double-column technical report
  - `A3_eda_figure.png` — Exploratory class distribution and morphological feature separation plot
  - `A3_results_figure.png` — Multi-model benchmark comparison and confusion matrix figure
