# Fake News Detection using Writing Style and Text Features

**Full write-up:** [Writing style vs. word importance in fake news detection (paper, PDF)](https://github.com/Luisdapardo/Fake-news-detection/blob/main/Writing%20Style%20vs%20Word%20Importance_Fake%20News_NLP%20project.pdf), with the full methodology, results and business implications.

## Project Overview
This project addresses the fake news detection problem using two different approaches:

- A traditional word-based model (TF-IDF)
- A lightweight writing-style-based model using linguistic features such as sentence length, capitalization ratio, punctuation density, and sentiment score

The objective is to evaluate whether a computationally simpler model can achieve competitive performance compared to traditional NLP techniques.

---
## Approaches

### 1. Writing Style Model
- Feature extraction based on writing style characteristics
- Includes structural and linguistic patterns (e.g., Sentence length, capitalization ratio, punctuation frequency and density and sentiment
score)
- Focus on how something is written rather than what is written

Notebook: [Writing Style Model](./writing_style_model.ipynb)

---

### 2. Word Importance Model
- Feature extraction using text-based representations (e.g., Bag of Words / TF-IDF)
- Focus on word frequency and importance
- Traditional NLP classification approach

Notebook: [Word Importance Model](./word_importance_model.ipynb)

---

## Technologies Used
- Python
- Pandas, NumPy
- Scikit-learn
- NLP techniques (tokenization, feature extraction)

## Dataset

The project uses the ISOT Fake News Dataset, which contains labeled news articles classified as fake or true.  
The dataset includes features such as title, text, subject, and publication date.

## Results & Key Insights

- Word-based model (TF-IDF): F1-score ≈ 0.99  
- Writing-style model: F1-score ≈ 0.92  

While the word-based model achieves higher accuracy, the writing-style model offers:

- Significantly lower computational cost  
- Faster training time  
- Reduced feature complexity (5 vs. 5000 features)

This highlights a trade-off between performance and efficiency, making writing-style approaches a promising alternative in resource-constrained environments.

---

## Conclusion

The results show that while traditional word-based approaches achieve higher accuracy, writing-style features provide a lightweight and 
computationally efficient alternative. Combining both approaches could further improve fake news detection systems.

---

## Repository Structure

```text
Fake-News-Detection/
├── README.md
├── requirements.txt
├── writing_style_model.ipynb
└── word_importance_model.ipynb
```

---

## How to run

Both notebooks download the data themselves from Kaggle with `kagglehub` ("Fake News Detection" by B. Jikadara, a copy of the ISOT dataset, CC BY 4.0), so no local files are needed.

**Google Colab (no installation):**

- Writing style model: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Luisdapardo/DataScience-Projects/blob/main/NLP%20projects/Fake-News-Detection/writing_style_model.ipynb)
- Word importance model: [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Luisdapardo/DataScience-Projects/blob/main/NLP%20projects/Fake-News-Detection/word_importance_model.ipynb)

Open a notebook and choose Runtime → Run all. The first cell installs the packages the notebook needs. In the word importance notebook the hyperparameter search is optional (`RUN_SEARCH = False` by default) because it takes about 5 hours on free Colab; the final model uses the hyperparameters found by the original search.

Tested from a fresh Colab session on 12 December 2026: same data and split (test set of 2,121 true and 2,348 fake articles). With newer library versions (mainly XGBoost) the test F1 was 92.56% for the writing style model and 99.87% for the word importance model, compared with 92.37% and 99.85% in the original run.

**Locally:**

```bash
pip install -r requirements.txt
jupyter notebook
```

If Kaggle asks for authentication, create a free API token in your Kaggle account settings.
