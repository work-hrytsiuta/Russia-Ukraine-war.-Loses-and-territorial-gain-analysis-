# Russian Losses vs Territorial Gains (2024–2026)

An exploratory data analysis of the relationship between Russian military personnel losses and territorial gains in Ukraine, based on open-source data.

## What this project does

The notebook combines two independent datasets to answer one question: **how many soldiers does Russia lose per 1 km² of captured territory — and how has that changed over time?**

The analysis covers July 2024 through February 2026 and includes monthly breakdowns, trend visualization, and a scatter plot showing whether higher losses actually correlate with more territory captured.

## Key findings

- Average cost of advance: **~131 soldiers per km²**
- Most expensive month: **March 2025** (~342 soldiers/km²)
- Most efficient month: **July 2025** (~57 soldiers/km²)
- Weak positive correlation between losses and gains — the relationship is noisy, not linear

## Data sources

| Dataset | Source |
|---|---|
| Personnel losses | Ukrainian General Staff (via Kaggle) |
| Occupied territory | DeepStateMap snapshots by zsoltlazar (Kaggle) |

> Both sources carry inherent uncertainty. Personnel figures are estimates; territorial data depends on DeepStateMap's update frequency.

## Tech stack

- `pandas` — data loading, grouping, merging
- `geopandas` + `shapely` — geospatial area calculation (reprojected to EPSG:32636 for accurate km²)
- `matplotlib` + `seaborn` — visualization

## Project structure

```
├── notebook.ipynb       # Main analysis
└── README.md
```

## How to run

The notebook is designed to run on Kaggle with the original datasets attached. Clone or fork it directly:

```
https://www.kaggle.com/code/kamehbwuk/notebook-improved
```

To run locally, download the datasets from Kaggle and update the file paths in the notebook.

## Author

**Oleksandr Hrytsiuta**  
[GitHub](https://github.com/work-hrytsiuta) · [LinkedIn](https://www.linkedin.com/in/oleksandr-hrytsiuta-1942ba209)
