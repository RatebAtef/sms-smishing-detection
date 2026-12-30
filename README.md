# Detecting SMS Spam and Smishing with Machine Learning

Rateb AbuHawiela and Mohammed Naqrash, AI and Data Analytics (15350), PSUT.

We classify SMS messages as ham (legitimate), spam or smishing (SMS phishing). We compare overall performance and check how often phishing messages pass as legitimate.

## Run in Google Colab

1. Download [Mishra and Soni's SMS Phishing Dataset, version 1](https://data.mendeley.com/datasets/f45bkkt8pr/1) and extract Dataset_5971.csv.
2. Open smishing_detection.ipynb in [Google Colab](https://colab.research.google.com/). The notebook uses Colab for file uploads and downloads. Its Python dependencies are listed in requirements.txt.
3. Select Runtime → Run all. Upload Dataset_5971.csv when prompted. Allow the browser to download the four PNG figures.

## Method

After normalizing case and whitespace for duplicate detection, we kept the first copy of each text. This removed 140 of 5,971 rows. For 34 texts, duplicate labels disagreed. We used a stratified split with seed 42 (4,081 training, 875 validation, 875 test). We fitted text features on training data only.

We compared word-count Multinomial Naive Bayes, character TF-IDF with a linear SVM, and word TF-IDF with logistic regression using link, number and length features. Class-weighted logistic regression had the highest validation macro F1 (0.873), ahead of resampled logistic regression (0.871). An earlier experiment used the same test set before we added the word-count baseline and SVM. Future evaluation should use fresh data.

## Test results (macro averages)

| Model | Precision | Recall | F1 | ROC AUC |
|---|---:|---:|---:|---:|
| Naive Bayes | 0.917 | 0.867 | 0.888 | 0.964 |
| Linear SVM | 0.915 | 0.882 | 0.898 | 0.990 |
| Class-weighted logistic regression | 0.928 | 0.907 | 0.917 | 0.989 |

Logistic regression identified 72 of 81 smishing messages. It labeled six as spam and three as ham.

## AI assistance

We used Claude and ChatGPT for planning, coding, debugging, error analysis and drafting and revising the report and documentation.
