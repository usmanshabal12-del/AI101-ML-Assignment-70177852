# Task C3: Automated Image Captioning on Flickr8k

- **Student:** Muhammad Usman (Roll No: 70177852, Section A)
- **Institution:** Department of Intelligent Systems, The University of Lahore
- **Dataset:** Flickr8k ($8,091$ valid images $\times$ $5$ captions = $40,455$ captions; strictly split by unique image into $6,000$ train / $1,000$ val / $1,091$ test with zero image overlap; $2,566$-word vocabulary at $\text{min\_freq} \ge 5$)
- **Models Evaluated (Frozen MobileNetV3-Small $576$-d Backbone):**
  - **Model 1 (Merge LSTM Architecture, Greedy):** **BLEU-1 = $52.60$**, **BLEU-2 = $34.48$**, **BLEU-3 = $21.20$**, **BLEU-4 = $13.21$**, **Distinct Words = $119$**
  - **Model 2 (Inject-Context LSTM, Greedy):** **BLEU-1 = $52.20$**, **BLEU-2 = $32.41$**, **BLEU-3 = $18.43$**, **BLEU-4 = $11.02$**, **Distinct Words = $59$**
  - **Beam Search Ablation ($100$-Image Subset):** Greedy BLEU-4 = **$10.23$** $\rightarrow$ Beam ($k=3$) = **$13.13$** $\rightarrow$ Beam ($k=5$) = **$13.54$**
- **Deliverables:**
  - `C3_notebook.ipynb` — Executed Colab notebook with image-level split, MobileNetV3-Small feature caching, Merge vs. Inject-Context LSTM training, Greedy/Beam ($k=3,5$) BLEU-1..4 evaluation, and 6 visual examples
  - `70177852_C3_Report.pdf` — Two-page IEEE double-column technical report
  - `C3_eda_figure.png` — Caption word-length distribution and top $15$ frequent training words
  - `C3_results_figure.png` — Training/validation loss curves, test corpus BLEU-1..4 comparison, and 6 qualitative examples (3 good, 3 poor)
