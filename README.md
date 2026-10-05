# Cognifyz Technologies: Restaurant Data Analysis

Exploratory data analysis of a restaurant dataset, completed during my **Data Analysis internship at Cognifyz Technologies** (June 2025). The work follows the internship's levelled tasks: cleaning the data, answering business questions with pandas, and visualising the results with Matplotlib.

**Dataset:** `Dataset.csv`, 9,551 restaurants in 141 cities across 15 countries, with 21 columns including cuisines, city, price range, average cost, online delivery, table booking, aggregate rating and votes.

## Level 1 (`Level_1.ipynb`)

**Task 1: Top cuisines.** Using each restaurant's primary cuisine:

| Cuisine | Restaurants | Share |
|---|---|---|
| North Indian | 2,992 | 31% |
| Chinese | 855 | 9% |
| Fast Food | 672 | 7% |

**Task 2: City analysis.**
- **New Delhi** has the most restaurants: **5,473** (57% of the dataset).
- The highest average rating is **Inner City (4.9)**, though that is based on very few restaurants; large cities sit much lower (New Delhi averages 2.4).

**Task 3: Price range distribution** (1 = cheapest, 4 = most expensive)

| Price range | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Share of restaurants | 46.5% | 32.6% | 14.7% | 6.1% |

**Task 4: Online delivery.**
- **25.7%** of restaurants offer online delivery.
- Restaurants **with** delivery average **3.25**, those **without** average **2.47**.

## Level 3 (`Level_3.ipynb`)

**Task 1: Rating text.** The dataset has no free-text reviews, so the rating label is analysed instead:

| Label | Restaurants |
|---|---|
| Average | 3,737 |
| Not rated | 2,148 |
| Good | 2,100 |
| Very Good | 1,079 |
| Excellent | 301 |
| Poor | 186 |

Label length shows no relationship with the numeric rating.

**Task 2: Votes.**
- **Toit** has the most votes (10,934); a large group of restaurants has none.
- Votes and rating are only **weakly correlated (r = 0.314)**: popular places tend to rate a little higher, but votes alone don't predict quality.

**Task 3: Price range vs services.**

| Price range | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| Offer online delivery | 15.8% | 41.3% | 29.2% | 9.0% |
| Offer table booking | 0.0% | 7.7% | 45.7% | 46.8% |

- **Table booking rises sharply with price:** almost no budget places offer it, nearly half of premium ones do.
- **Online delivery peaks in the mid-range (2)** and is rare at the top end, where dining in is the point.

## Run locally
```bash
pip install -r requirements.txt
python -m notebook        # open Level_1.ipynb or Level_3.ipynb and run all cells
```

## Tech stack
Python · pandas · NumPy · Matplotlib · Jupyter

---
**Krish Mehta** · [krishmehta.xyz](https://www.krishmehta.xyz) · [LinkedIn](https://www.linkedin.com/in/-krish-mehta-01-05-/)
