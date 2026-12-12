# Chocolate Bar Market: What Makes an Outstanding Bar

Fictional case study with real data: a new premium brand, "Chocoprize", wants to create a top-rated chocolate bar.

## Business question

What do the best-rated bars have in common, and which competitors should a premium entrant study?

## Data

"Chocolate Bar 2020" (Kaggle): 2,224 bars reviewed between 2006 and 2020 on a 1–5 scale (highest observed: 4.0). Cleaning: duplicate index removed, "fourth taste" dropped (89% missing), missing second and third tastes set to "None".

## Six questions answered

1. Do cocoa percentage and number of ingredients drive the rating?
2. How do bars fall into the five quality categories?
3. Which tastes recur in Outstanding bars?
4. Which ingredients do Outstanding bars use?
5. Where do their beans come from?
6. Which companies lead the Outstanding segment?

## Key findings

- Cocoa percentage, number of ingredients and review year show no meaningful correlation with rating.
- Only 101 of 2,224 bars (about 5%) are Outstanding (4.0+).
- Most recurring tastes among them: creamy (36), cocoa (18), nutty (17).
- All use sugar and none use salt or sugar-free sweeteners; 79 use cocoa butter, few use lecithin (24) or vanilla (13).
- Top bean origins: Venezuela (Chuao), Madagascar and Peru (Piura).
- Soma (12.9%), Bonnat (7.9%) and Arete (5.9%) hold the largest share of Outstanding bars.

## Recommendations for the new entrant

- Aim for a creamy, cocoa or nutty profile with cocoa beans, cocoa butter and sugar.
- Source beans from origins such as Chuao or Madagascar.
- Benchmark Soma, Bonnat and Arete.

## Limitations

No sales or profit data, and ratings may depend on factors not in the dataset.

## Tools

Python, pandas, matplotlib

## How to run

The notebook downloads the data itself from Kaggle with `kagglehub`, so no local files are needed.

**Google Colab (no installation):** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Luisdapardo/DataScience-Projects/blob/main/Exploratory%20Analysis/Outstanding%20in%20the%20chocolate%20bar%20market.ipynb)

Open it and choose Runtime → Run all. The first cell installs the packages the notebook needs. Tested from a fresh Colab session on 12 December 2026.

**Locally:**

```bash
pip install -r requirements.txt
jupyter notebook
```

If Kaggle asks for authentication, create a free API token in your Kaggle account settings.
