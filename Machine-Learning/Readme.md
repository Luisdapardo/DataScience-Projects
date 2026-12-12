# Resale Price Estimation of Flats in Singapore

## Project Overview
This project builds an end-to-end machine learning pipeline to estimate the resale price of flats in Singapore.

The objective is to support real-estate decision-making by predicting property prices based on features such as location, flat type, floor area, lease information, and other housing attributes.

---

## Dataset
The project combines two resale flat price datasets from Singapore's Housing & Development Board (HDB), obtained via Kaggle ("Resale HDB Flat Prices"), covering:
- 2015–2016
- 2017 onwards

After preprocessing and merging, the final dataset contains 206,737 rows and 11 columns.

---

## Approach
- Data collection and merging of two historical datasets
- Data cleaning and preprocessing
- Feature encoding and train/validation/test split
- Model comparison using:
  - Linear Regression
  - Decision Tree Regressor
  - Random Forest Regressor
- Hyperparameter tuning with GridSearchCV

---

## Results
The Random Forest model achieved the best performance.

### Validation set
- MSE: 954,298,482.51
- RMSE: 30,891.72
- R²: 0.9651

### Test set
- MSE: 902,634,034.72
- RMSE: 30,043.87
- R²: 0.9673

These results show strong predictive performance and good generalization.

---

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

---

## Repository Structure
```text
Machine-Learning/
├── Readme.md
├── requirements.txt
└── resale_price_prediction.ipynb
```

---

## How to run

The notebook downloads the data itself from Kaggle with `kagglehub` ("Resale HDB Flat Prices", CC0), so no local files are needed.

**Google Colab (no installation):** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Luisdapardo/DataScience-Projects/blob/main/Machine-Learning/resale_price_prediction.ipynb)

Open it and choose Runtime → Run all. The first cell installs the packages the notebook needs. The hyperparameter search (GridSearchCV with Random Forest) can take a while. Before the final model, a cell frees the earlier Random Forests from memory so the notebook fits in the RAM of the free Colab tier; results are not affected. Tested from a fresh Colab session on 12 December 2026 (validation and test metrics identical to the ones above).

**Locally:**

```bash
pip install -r requirements.txt
jupyter notebook
```

If Kaggle asks for authentication, create a free API token in your Kaggle account settings.
