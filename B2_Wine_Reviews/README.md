# Task B2: Predicting Wine Critic Scores from Tasting Notes and Metadata

- **Student:** Muhammad Usman (Roll No: 70177852, Section A)
- **Institution:** Department of Intelligent Systems, The University of Lahore
- **Dataset:** Wine Enthusiast Reviews (`winemag-data-130k-v2.csv`, Kaggle: `zynicide/wine-reviews`; $129,971$ raw reviews $\rightarrow$ $119,955$ unique reviews after exact text deduplication; split $80\%/10\%/10\%$ into $95,964$ train / $11,995$ val / $11,996$ test)
- **Best Model:** Tuned Multimodal Ridge Regression ($\alpha = 3.0$) achieving **Test MAE = $1.1565$**, **Test RMSE = $1.4758$**, and **$R^2 = 0.7728$** (outperforming metadata-only $R^2 = 0.5392$ and text-only $R^2 = 0.7049$)
- **Deliverables:**
  - `B2_notebook.ipynb` — Executed Colab notebook with deduplication, EDA, `ColumnTransformer` multimodal pipeline, 4 regression models, modality ablation, and score-band error analysis
  - `70177852_B2_Report.pdf` — Two-page IEEE double-column technical report
  - `B2_eda_figure.png` — Critic score distribution, $\log(1+\text{price})$ correlation ($r = 0.617$), and top-8 wine-producing countries
  - `B2_results_figure.png` — Predicted vs. actual scatter, modality ablation RMSE/$R^2$, and score-band MAE (`80-84` to `95-100`)
