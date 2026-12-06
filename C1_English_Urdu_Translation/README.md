# Task C1: English-to-Urdu Neural Machine Translation (OPUS-100)

- **Student:** Muhammad Usman (Roll No: 70177852, Section A)
- **Institution:** Department of Intelligent Systems, The University of Lahore
- **Dataset:** OPUS-100 English–Urdu (`Helsinki-NLP/opus-100`, config `en-ur`; $753,913$ raw pairs $\rightarrow$ $431,215$ cleaned pairs after deduplication, Urdu-script validation, length $\le 30$, and ratio $\le 3$; $50,000$ train subset / $1,331$ val / $1,334$ test; joint $8,000$-subword SentencePiece BPE with $0.4886\%$ test OOV rate)
- **Models Evaluated (Tesla T4 GPU, $5.18$ min):**
  - **Model 1 (Scratch BiGRU + Bahdanau Attention):** **Test sacreBLEU = $5.59$**, **chrF = $20.68$** (Beam Search $k=4$ improves subset BLEU from $3.75$ to $4.54$)
  - **Model 2 (Pretrained `Helsinki-NLP/opus-mt-en-ur`):** **Test sacreBLEU = $25.06$**, **chrF = $43.85$**
- **Deliverables:**
  - `C1_notebook.ipynb` — Executed T4 GPU Colab notebook with filtering pipeline, SentencePiece BPE, BiGRU+Bahdanau attention training, Greedy vs. Beam ($k=4$) ablation, MarianMT evaluation, and 10 test translations
  - `70177852_C1_Report.pdf` — Two-page IEEE double-column technical report
  - `C1_eda_figure.png` — English and Urdu sentence length distributions and cross-lingual length alignment
  - `C1_results_figure.png` — Training/validation loss curves, BLEU by source-length bucket, and Bahdanau attention heatmap
