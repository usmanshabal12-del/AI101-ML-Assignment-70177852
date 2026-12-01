# Dataset Download Instructions

Large dataset files are excluded from this repository per assignment guidelines. Use the commands below to reproduce the datasets:

## 1. Task A3: UCI Dry Bean Dataset (ID 602)
- Command: from ucimlrepo import fetch_ucirepo; dry_bean = fetch_ucirepo(id=602)
- Source: https://archive.ics.uci.edu/dataset/602/dry+bean+dataset

## 2. Task B1: EMSCAD Fake Job Postings Dataset
- Command: kaggle datasets download -d shivamb/real-or-fake-fake-jobposting-prediction --unzip -p data/
- Source: https://www.kaggle.com/datasets/shivamb/real-or-fake-fake-jobposting-prediction

## 3. Task C2: BBC XSum Summarisation Dataset
- Command: from datasets import load_dataset; xsum = load_dataset("EdinburghNLP/xsum")
- Source: https://huggingface.co/datasets/EdinburghNLP/xsum
