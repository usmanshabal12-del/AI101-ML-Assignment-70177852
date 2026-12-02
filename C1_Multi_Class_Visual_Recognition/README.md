# Task C1: Multi-Class Biometric Face Recognition (Olivetti Faces)

- **Dataset:** AT&T Olivetti Faces Recognition Benchmark ($N = 400$ grayscale $64 \times 64$ images across $40$ subjects; stratified split: $240$ train / $80$ val / $80$ test)
- **Best Overall Pipeline:** HOG + PCA ($k=80$) + RBF-SVM ($\text{Val Accuracy} = 97.50\%$, $\text{Held-Out Test Accuracy} = 100.00\%$, $\text{Macro-F1} = 1.0000$)
- **Subspace Dimensionality Ablation:** Evaluated Eigenface rank $k \in \{15, 30, 50, 80, 120\}$, showing optimal accuracy-compression balance at $k = 50$ ($85.12\%$ variance, $96.25\%$ test accuracy)
- **Deliverables:** `C1_notebook.ipynb`, `70177852_C1_Report.pdf`, `C1_eda_figure.png`, `C1_results_figure.png`
