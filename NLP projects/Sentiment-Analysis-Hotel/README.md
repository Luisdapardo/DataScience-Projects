# Sentiment Analysis for Hotel Reviews

## Project Overview
This project applies Natural Language Processing (NLP) techniques to classify hotel reviews as positive, neutral or negative.

The goal is to analyze customer feedback and extract sentiment information to better understand customer satisfaction in the hospitality industry.

---

## Data

"Trip Advisor Hotel Reviews" (Kaggle): 20,491 reviews with a 1–5 rating, grouped into positive, neutral and negative sentiment. The classes are unbalanced (15,093 positive reviews).

---

## Approach

- Text preprocessing (cleaning, tokenization, normalization)
- Conversion of text into numerical features (TF-IDF)
- Train / validation / test split, with SMOTE to balance the training set
- Comparison of Logistic Regression, Decision Tree and Random Forest

---

## Results

Logistic Regression performed best. On the test set (4,099 reviews):

- Accuracy: 83.5%, weighted F1 score: 0.84
- Positive reviews: F1 0.92
- Negative reviews: F1 0.75
- Neutral reviews: F1 0.36, the hardest class and also the smallest one (2,184 reviews).

---

## Technologies Used

- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- NLP techniques  

---

## Repository Structure

```text
Sentiment-Analysis-Hotel/
├── README.md
└── sentiment_analysis_model.ipynb
```

---

## How to run

The notebook downloads the data itself from Kaggle with `kagglehub`, so no local files are needed.

**Google Colab (no installation):** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Luisdapardo/DataScience-Projects/blob/main/NLP%20projects/Sentiment-Analysis-Hotel/sentiment_analysis_model.ipynb)

Open it and choose Runtime → Run all. The first cell installs the packages the notebook needs. Random seeds are fixed, so the results should match the ones above. Tested from a fresh Colab session on 12 December 2026.

**Locally:**

```bash
pip install -r requirements.txt
jupyter notebook
```

If Kaggle asks for authentication, create a free API token in your Kaggle account settings.
