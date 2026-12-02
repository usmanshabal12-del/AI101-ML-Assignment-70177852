# Task A1: Breast Cancer Diagnosis from Cell-Nucleus Measurements

- **Dataset:** Breast Cancer Wisconsin (Diagnostic) (UCI ID 17, $N = 569$ samples, $30$ cell-nucleus features)
- **Best Overall Model:** RBF Support Vector Machine ($\text{Test ROC-AUC} = 0.9957$, $\text{Test F1} = 0.9756$, $\text{Accuracy} = 98.25\%$, $\text{Precision} = 100.00\%$)
- **Feature-Group Ablation:** Using only the $10$ "worst" nucleus descriptors achieves $\text{Test ROC-AUC} = 0.9970$ and $\text{Test F1} = 0.9756$, outperforming all $30$ features combined
- **Deliverables:** `A1_notebook.ipynb`, `70177852_A1_Report.pdf`, `A1_eda_figure.png`, `A1_results_figure.png`
