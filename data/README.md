# Dataset Download Instructions

Large dataset files are excluded from this repository per assignment guidelines. All notebooks (`A1` through `C3`) automatically download and cache their respective benchmark datasets at runtime, or you can reproduce them manually using the commands and sources below:

## Category A: Tabular Classification & Regression

### 1. Task A1 (Bonus): Breast Cancer Wisconsin (Diagnostic) Dataset (ID 17)
- **Command:** `from ucimlrepo import fetch_ucirepo; data = fetch_ucirepo(id=17)`
- **Source:** https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic

### 2. Task A2 (Bonus): Concrete Compressive Strength Dataset (ID 165)
- **Command:** `from ucimlrepo import fetch_ucirepo; data = fetch_ucirepo(id=165)`
- **Source:** https://archive.ics.uci.edu/dataset/165/concrete+compressive+strength

### 3. Task A3 (Core): UCI Dry Bean Dataset (ID 602)
- **Command:** `from ucimlrepo import fetch_ucirepo; dry_bean = fetch_ucirepo(id=602)`
- **Source:** https://archive.ics.uci.edu/dataset/602/dry+bean+dataset

---

## Category B: Natural Language Processing & Text Analytics

### 4. Task B1 (Core): EMSCAD Fake Job Postings Dataset
- **Command:** `kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p data/`
- **Source:** https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction

### 5. Task B2 (Bonus): SemEval-2014 Aspect-Based Sentiment Analysis (ABSA)
- **Command:** `from datasets import load_dataset; absa = load_dataset("jakartaresearch/semeval-absa", "restaurant")`
- **Source:** https://huggingface.co/datasets/jakartaresearch/semeval-absa

### 6. Task B3 (Bonus): UCI SMS Spam Collection Dataset (ID 228)
- **Command:** `urllib.request.urlretrieve("https://archive.ics.uci.edu/ml/machine-learning-databases/00228/smsspamcollection.zip", "data/smsspamcollection.zip")`
- **Source:** https://archive.ics.uci.edu/dataset/228/sms+spam+collection

---

## Category C: Computer Vision & Sequence Modeling

### 7. Task C1 (Bonus): AT&T Olivetti Faces Recognition Dataset
- **Command:** `from sklearn.datasets import fetch_olivetti_faces; faces = fetch_olivetti_faces(shuffle=True, random_state=42)`
- **Source:** https://scikit-learn.org/stable/modules/generated/sklearn.datasets.fetch_olivetti_faces.html

### 8. Task C2 (Core): BBC XSum Summarisation Dataset
- **Command:** `from datasets import load_dataset; xsum = load_dataset("EdinburghNLP/xsum")`
- **Source:** https://huggingface.co/datasets/EdinburghNLP/xsum

### 9. Task C3 (Bonus): UCI Steel Plates Faults Dataset (ID 198)
- **Command:** `pd.read_csv("https://archive.ics.uci.edu/ml/machine-learning-databases/00198/Faults.NNA", sep=r"\s+", header=None)`
- **Source:** https://archive.ics.uci.edu/dataset/198/steel+plates+faults
