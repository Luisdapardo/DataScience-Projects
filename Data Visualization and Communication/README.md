# Ramen Market: Data Visualization for a Market Entry

Fictional case study with real data: a new brand, "DeliRamen", wants to enter the ramen market with high-quality products. The goal is to turn 4,000+ product ratings into clear, decision-ready charts.

## Business question

What should a new entrant learn from the best-rated ramen products: where to launch, which competitors to benchmark, and what to offer?

## Data

"Top Ramen Ratings 2022" (Kaggle, A. Hore): 4,120 rated products (brand, variety, packaging style, country, star rating). After cleaning (non-numeric and missing ratings removed, split ratings such as "5/4" averaged): 4,113 products.

## Seven questions answered

1. How is quality distributed across the market?
2. Which countries have the most reviews and the best average rating?
3. Which brands have the most exposure?
4. Which brands have the most top-rated ("Amazing", 5-star) products?
5. Which terms appear most in top-rated product names? (word cloud)
6. Which varieties are most common among top-rated products?
7. Which packaging styles do top-rated products use?

## Key findings

- About 20% of rated products reach 5 stars; low-rated products are about 17%.
- Japan and the USA have the most reviews; Malaysia, Indonesia and Singapore average above 4 stars.
- Nissin leads both in exposure (500+ reviewed products) and in 5-star products (100+).
- Over 60% of 5-star products come in packs, followed by bowls (about 20%) and cups (about 12%).

## Recommendations for the new entrant

- Launch from markets with high exposure and high quality (Japan, USA, South Korea, Southeast Asia).
- Benchmark Nissin, Maruchan, MyKuali, Myojo, Nongshim and Samyang Foods.
- Build a broad portfolio with popular preparations and ingredients (e.g. spicy, beef, chicken, tonkotsu).
- Prefer packs and bowls.

## Limitations

No sales or profit data, and ratings may depend on factors not in the dataset, so the recommendations point to where to look next rather than guarantee a 5-star rating.

## Visualization approach

Decluttered charts (unnecessary labels and data points removed) and color used strategically to highlight the key message in each chart.

## Tools

Python, pandas, matplotlib, seaborn, plotly, wordcloud

## How to run

The notebook downloads the data itself from Kaggle with `kagglehub`, so no local files are needed.

**Google Colab (no installation):** [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Luisdapardo/DataScience-Projects/blob/main/Data%20Visualization%20and%20Communication/Exploring%20and%20visualizing%20data%20from%20the%20Ramen%20market.ipynb)

Add a first cell with `!pip install -q kagglehub "kaleido==0.2.1" wordcloud`, restart the session (Runtime → Restart session) and then run all cells. Kaleido 0.2.1 is needed to export the Plotly charts as images; newer Kaleido versions are not compatible with Plotly 5 and need Chrome. Tested in Google Colab on 12 December 2026.

**Locally:**

```bash
pip install -r requirements.txt
jupyter notebook
```

If Kaggle asks for authentication, create a free API token in your Kaggle account settings.
