# Task B3: Spam & Phishing SMS Detection with Cost-Sensitive Thresholding

- **Dataset:** UCI SMS Spam Collection (ID 228; $5,572$ raw messages deduplicated to $N = 5,169$ unique messages: $4,516$ ham, $653$ spam)
- **Best Overall Model:** Calibrated LinearSVC with Hybrid Word + Char-wb TF-IDF + Structural Features ($\text{Test Accuracy} = 98.97\%$, $\text{F1} = 0.9583$, $\text{ROC-AUC} = 0.9966$, $\text{PR-AUC} = 0.9889$)
- **Feature Ablation & Cost Analysis:** Adding character subwords and structural phishing indicators improves F1 from $0.8901$ to $0.9583$, while calibrated $\tau = 0.50$ limits false positives to $2/678$ ham messages ($\text{Asymmetric Cost} = 16$)
- **Deliverables:** `B3_notebook.ipynb`, `70177852_B3_Report.pdf`, `B3_eda_figure.png`, `B3_results_figure.png`
