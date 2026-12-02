# Task B2: Aspect-Based Sentiment Analysis (ABSA) on Restaurant Reviews

- **Dataset:** SemEval-2014 Task 4 Restaurants ABSA ($N = 3,602$ aspect-polarity pairs across $1,976$ sentences; sentence-grouped split: $2,273$ train / $610$ val / $719$ test)
- **Best Overall Model:** Aspect-Window Hybrid LinearSVC ($\text{Test Accuracy} = 71.07\%$, $\text{Macro-F1} = 0.5954$, $\text{Weighted-F1} = 0.7008$)
- **Multi-Aspect Conflict Analysis:** Local $\pm 4$-word context window improves accuracy on conflicting-sentiment sentences from $43.09\%$ (aspect-unaware) to $49.17\%$
- **Deliverables:** `B2_notebook.ipynb`, `70177852_B2_Report.pdf`, `B2_eda_figure.png`, `B2_results_figure.png`
