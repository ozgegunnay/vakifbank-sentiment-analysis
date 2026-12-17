# VakıfBank Sentiment Analysis

NLP project from my AI internship at VakıfBank Headquarters, R&D and Innovation (August to September 2025).

Customer reviews about VakıfBank were collected from X (Twitter) and Google Play, cleaned, classified as positive, negative or neutral, and grouped into banking service categories, so the most common complaint topics could be reported to the right teams.

## Problem

- Customer feedback is spread across different platforms, so it is hard to analyze as a whole
- Slang, emojis, abbreviations and typos make Turkish reviews hard to process
- Complaints are noticed late, which hurts customer satisfaction

## Approach

| Week | Step |
|---|---|
| 1 | Collected reviews from X and Google Play |
| 2 | Cleaned and preprocessed the data (removed emojis, URLs and noise, kept Turkish reviews, tokenization) and vectorized it with TF-IDF |
| 3 | Built and compared models, grouped reviews into categories and reported the findings |

## Models and results

- **Dataset:** 7,000+ customer reviews
- **Classical models:** TF-IDF (1 to 3 grams) with Naive Bayes, Linear SVM and Logistic Regression; class imbalance handled with SMOTE and oversampling
- **Best classical model:** 88% test accuracy and 0.94 F1 on the negative (complaint) class
- **Transformer model:** a BERT-based Turkish sentiment model with Hugging Face Transformers, compared with the classical baselines
- **Categories:** reviews mapped to 10 banking service categories (mobile app, ATM, cards, transfers, customer service and more), and complaint impact visualized for management

## Tech stack

Python, pandas, NumPy, scikit-learn, imbalanced-learn, Hugging Face Transformers, matplotlib, seaborn, Google Colab

## Future work

- **More data sources:** Ekşi Sözlük, Şikayetvar and the App Store
- **Better models:** RoBERTa and DistilBERT
- **Live monitoring:** real-time dashboards
- **MLOps:** a scalable pipeline for integration with internal systems

## Note

The code and data from the internship are not published in this repository.

**Related:** my senior thesis extends this work to 10 Turkish banks: [turkish-bank-review-nlp](https://github.com/ozgegunnay/turkish-bank-review-nlp)
