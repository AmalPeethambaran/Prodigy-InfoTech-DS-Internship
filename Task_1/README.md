# Task 01 — Population Distribution Visualisation

**Internship:** Prodigy InfoTech — Data Science  
**Dataset:** World Bank Total Population (`SP.POP.TOTL`) via the [Prodigy InfoTech data-science-datasets](https://github.com/dsrscientist/dataset1) repository

---

## Objective

Create a bar chart and a histogram to visualise the distribution of country populations using the World Bank SP.POP.TOTL dataset.

---

## Charts

| Chart | Description |
|---|---|
| `bar_chart_top10_countries.png` | Bar chart of the **top 10 most populous countries** (latest available year) |
| `histogram_population_distribution.png` | Histogram of population across **all countries** on a **log scale**, showing the full distribution |

---

## Approach

1. Load the World Bank CSV and parse the wide-format data (one column per year).
2. Extract the most recent year's population values, dropping aggregates and regional groupings.
3. Plot a horizontal bar chart for the top 10 countries by population.
4. Plot a log-scale histogram for all countries to reveal the skewed distribution.

---

## Files

```
Task_1/
├── Task01_Population_Distribution.ipynb          # Main analysis notebook
├── API_SP.POP.TOTL_DS2_en_csv_v2_38144.csv       # World Bank population data
├── Metadata_Country_API_SP.POP.TOTL_DS2_en_csv_v2_38144.csv
├── Metadata_Indicator_API_SP.POP.TOTL_DS2_en_csv_v2_38144.csv
├── bar_chart_top10_countries.png                 # Output chart
└── histogram_population_distribution.png         # Output chart
```

---

## Tools

Python · pandas · matplotlib · seaborn · Jupyter Notebook
