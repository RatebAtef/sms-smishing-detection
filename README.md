# SMS Spam and Smishing Detection

Course project, AI and Data Analytics (15350), Princess Sumaya University for Technology.
By Rateb AbuHawiela and Mohammed Naqrash.

## Problem
Classify an SMS message as **ham** (normal), **spam** or **smishing** (SMS phishing).

## Dataset
SMS Phishing Dataset by Mishra and Soni (5,971 messages), not included in this repository.
Download: https://data.mendeley.com/datasets/f45bkkt8pr/1
The file used here is `Dataset_5971.csv`.

## How to run
1. Open `smishing_detection.ipynb` in Google Colab (https://colab.research.google.com).
2. Choose Runtime, then Run all.
3. When the first cell asks for a file, upload `Dataset_5971.csv`.

The notebook uses `google.colab` for uploading and downloading files, so run it in Colab.

## Method
Remove duplicates, split 70/15/15 (stratified), then compare TF-IDF + Naive Bayes (baseline)
with TF-IDF + Logistic Regression with class weights and three extra features.

## Test results (macro average)
| Model | Precision | Recall | F1 | ROC AUC |
|---|---|---|---|---|
| Naive Bayes | 0.918 | 0.603 | 0.668 | 0.962 |
| Logistic Regression | 0.928 | 0.907 | 0.917 | 0.989 |

## AI use
We used Claude (Anthropic) for planning, code, explaining results and drafting text.
