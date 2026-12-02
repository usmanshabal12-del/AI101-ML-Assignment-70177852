# Task C2: Abstractive & Extractive News Summarization (BBC XSum Dataset)

- **Student:** Muhammad Usman (Roll No: 70177852, Section A)
- **Institution:** Department of Intelligent Systems, The University of Lahore
- **Dataset:** BBC Extreme Summarization (XSum) Benchmark (BBC news articles paired with single-sentence abstractive summaries across diverse news domains)
- **Methodology:** Leakage-free train/validation/test partitioning, document-length and compression-ratio exploratory analysis, multi-baseline summarization comparison (Lead-1 positional baseline, TF-IDF sentence-salience extractive ranking, TextRank graph-based extraction, and neural sequence-to-sequence summarization), and automated ROUGE-1 / ROUGE-2 / ROUGE-L evaluation alongside qualitative error diagnostics
- **Deliverables:**
  - `C2_notebook.ipynb` — Executed Jupyter/Colab notebook with full EDA, extractive/abstractive summarization pipelines, and ROUGE evaluation
  - `70177852_C2_Report.pdf` — Two-page IEEE double-column technical report
  - `C2_eda_figure.png` — Exploratory article-vs-summary length and lexical compression distribution plot
  - `C2_results_figure.png` — Multi-model ROUGE score comparison and length/abstraction analysis figure
