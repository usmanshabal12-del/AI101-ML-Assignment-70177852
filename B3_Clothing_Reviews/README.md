# Task B3: Predicting Star Ratings of E-Commerce Clothing Reviews

- **Student:** Muhammad Usman (Roll No: 70177852, Section A)
- **Institution:** Department of Intelligent Systems, The University of Lahore
- **Dataset:** Women's E-Commerce Clothing Reviews (`nicapotato/womens-ecommerce-clothing-reviews`; $23,486$ raw records $\rightarrow$ $22,641$ non-empty reviews after dropping $845$ empty review texts; strictly excluding `Recommended IND` to prevent target leakage; stratified $70\%/15\%/15\%$ split into $15,848$ train / $3,396$ val / $3,397$ test)
- **Best 5-Class Model:** Class-Balanced Multinomial Logistic Regression ($C = 0.5$) achieving **Test Macro-F1 = $0.4600$**, **Weighted-F1 = $0.6322$**, **Accuracy = $62.26\%$**, and **Ordinal MAE = $0.4901$** (outperforming unweighted Logistic Regression Macro-F1 = $0.3931$)
- **3-Class Business Re-Framing:** Collapsing ratings into Negative ($1$--$2\star$), Neutral ($3\star$), and Positive ($4$--$5\star$) achieves **Test Accuracy = $79.81\%$** and **Macro-F1 = $0.6254$**
- **Deliverables:**
  - `B3_notebook.ipynb` — Executed Colab notebook with leak-free `ColumnTransformer` pipeline, class-weighting comparison, modality ablation, 3-class business re-framing, and concrete misclassification analysis
  - `70177852_B3_Report.pdf` — Two-page IEEE double-column technical report
  - `B3_eda_figure.png` — Skewed 5-star rating distribution, review word length by rating, and mean ratings across garment departments
  - `B3_results_figure.png` — $5 \times 5$ confusion matrix, feature modality ablation, and class-weighting vs. 3-class re-framing comparison
