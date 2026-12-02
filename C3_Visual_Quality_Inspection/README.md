# Task C3: Industrial Visual Quality Inspection & Steel Surface Defect Detection

- **Dataset:** UCI Steel Plates Faults Benchmark (ID 198; $N = 1,941$ inspected steel plates, $27$ camera-extracted geometric & optical features across $7$ surface defect classes; stratified split: $1,358$ train / $291$ val / $292$ test)
- **Best Overall Classifiers:** Gradient Boosting ($\text{Test Accuracy} = 82.88\%$, $\text{Weighted-F1} = 0.8280$) and Class-Balanced Random Forest ($\text{Val Accuracy} = 79.04\%$, $\text{Macro-F1} = 0.8336$, achieving $1.0000$ F1 on minority `Dirtiness` defects)
- **Modality Ablation:** Multi-modal fusion of geometric morphology ($81.16\%$) and optical luminosity ($60.62\%$) achieves $82.88\%$ held-out test accuracy
- **Deliverables:** `C3_notebook.ipynb`, `70177852_C3_Report.pdf`, `C3_eda_figure.png`, `C3_results_figure.png`
