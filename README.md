# When Does Cardano Diversify a Stock Portfolio?
**HEC Lausanne · Advanced Data Analytics · Autumn 2026**  
Individual project by Faysal Fouzi

---

## Research question

Can market and macroeconomic data predict whether Cardano will diversify a stock portfolio next month, better than simply assuming that next month will be like this one?

A month is "diversifying" when the correlation between the daily returns of Cardano and world stocks is below 0.3. Bitcoin is analysed in the same way.

---

## Dataset

Daily data from 1 November 2017 to 30 November 2026.

| File | Content | Source |
|---|---|---|
| `ada_usd.csv` | Cardano price in USD | [Yahoo Finance, ADA-USD](https://finance.yahoo.com/quote/ADA-USD) |
| `btc_usd.csv` | Bitcoin price in USD | [Yahoo Finance, BTC-USD](https://finance.yahoo.com/quote/BTC-USD) |
| `acwi.csv` | World stocks (ACWI ETF) | [Yahoo Finance, ACWI](https://finance.yahoo.com/quote/ACWI) |
| `dgs10.csv` | 10-year US Treasury yield | [FRED, DGS10](https://fred.stlouisfed.org/series/DGS10) |
| `t10y2y.csv` | Yield curve (10-year minus 2-year) | [FRED, T10Y2Y](https://fred.stlouisfed.org/series/T10Y2Y) |
| `dtwexbgs.csv` | US dollar index | [FRED, DTWEXBGS](https://fred.stlouisfed.org/series/DTWEXBGS) |

After cleaning, the data are summarised in **one row per month**: 107 months, from December 2017 to October 2026.

---

## Project structure

```
cardano-diversification/
│
├── code/
│   ├── helpers.py               # Settings used by several notebooks
│   ├── 01_get_data.ipynb        # Download of the prices and check of the raw files
│   ├── 02_clean_data.ipynb      # Cleaning + monthly dataset
│   ├── 03_eda.ipynb             # Exploratory data analysis
│   └── 04_models.ipynb          # Models + evaluation
│
├── data/
│   ├── raw/                     # 3 FRED files (the 3 price files are downloaded)
│   └── clean/                   # cardano_monthly.csv (daily_clean.csv is created)
│
├── figures/                     # 14 figures made by the notebooks
├── paper.pdf                    # Research paper
├── recording.mp4                # Recorded presentation (about 15 minutes)
├── requirements.txt
├── .gitignore
└── README.md
```

---

## How to run

1. Install the packages:

```
pip install -r requirements.txt
```

2. Open the notebooks in `code/` and run all the cells, in order from 01 to 04.

The complete code takes about two minutes. An internet connection is needed for notebook 1, which downloads the prices.

---

## Notebooks overview

| # | Notebook | Content | Produces |
|---|---|---|---|
| 1 | Get Data | Sources, download of the prices, check of the 6 files | `data/raw/` (3 price files) |
| 2 | Clean Data | Trading days, missing values, publication lags, returns, monthly features and target | `data/clean/` |
| 3 | EDA | Target distribution, evolution over time, persistence, features and target, correlations | `figures/` 01–08 |
| 4 | Models | Benchmark, logistic regression, bagged trees, diagnostics, robustness, interpretation | `figures/` 09–14 |

---

## Methods

**Data cleaning**
- Only stock trading days are kept
- Missing FRED values are filled with the last known value
- Publication lags: 1 trading day for the yields, 6 for the dollar index

**Features** (measured in month *t*)
- Past correlation with world stocks, volatility, Bitcoin return
- 10-year yield, yield curve, change of the dollar index

**Target**
- 1 if the correlation in month *t+1* is below 0.3, otherwise 0

**Models**
- Benchmark: next month has the same status as this month
- Logistic regression, with standardised features
- Bagged decision trees (100 trees)
- Data split: chronological, train on past years and test on the next one, from 2021 to 2026
- Settings chosen on a validation set (last 12 months of the training data)
- Metrics: accuracy and AUC
- Interpretation: coefficients and partial dependence plots

---

## Key results

Results on the 71 test months:

| | Cardano: accuracy | Cardano: AUC | Bitcoin: accuracy | Bitcoin: AUC |
|---|---:|---:|---:|---:|
| **Benchmark** | **0.507** | **0.527** | **0.648** | **0.613** |
| Logistic regression | 0.380 | 0.356 | 0.465 | 0.520 |
| Bagged trees | 0.380 | 0.349 | 0.465 | 0.410 |

**The answer is no:** no model beats the benchmark. The link between cryptocurrencies and stocks became stronger around 2020, so the past years are a poor guide for the next ones. The answer is the same with other settings, test periods and thresholds, and with weekly data.

---

## Data access and licence

- **Yahoo Finance** (Cardano, Bitcoin, ACWI): the [terms of Yahoo](https://legal.yahoo.com/us/en/yahoo/terms/otos/index.html) do not allow redistribution without permission. The price files are therefore **not included**. Notebook 1 downloads them, and notebook 2 creates `daily_clean.csv`, which also contains prices. These files are listed in `.gitignore`.
- **FRED** (yields and dollar index): the series can be downloaded freely, and a copy is in `data/raw/`.

---

## Paper and presentation

- Paper: [paper.pdf](paper.pdf)
- Recording: [recording.mp4](recording.mp4)

---

## Author

Faysal Fouzi, HEC Lausanne, University of Lausanne
