# Task 02 — Titanic Dataset: Data Cleaning & EDA

**Internship:** Prodigy InfoTech — Data Science  
**Dataset:** [Kaggle Titanic — Machine Learning from Disaster](https://www.kaggle.com/competitions/titanic/data)

---

## Objective

Perform data cleaning and exploratory data analysis (EDA) on the Titanic dataset to uncover survival patterns across passenger demographics and travel class.

---

## Data Cleaning

| Column | Strategy |
|---|---|
| `Age` | Group-wise median imputation (grouped by `Sex` and `Pclass`) |
| `Embarked` | Filled with mode |
| `Cabin` | Dropped; replaced with binary `HasCabin` flag |

---

## Feature Engineering

- **`FamilySize`** — `SibSp + Parch + 1`
- **`IsAlone`** — 1 if `FamilySize == 1`
- **`Title`** — extracted from passenger name, rare titles grouped as `Other`
- **`AgeBand`** — age binned into 5 equal-width categories

---

## Analysis Coverage

1. **Univariate distributions** — age, fare, family size, passenger class, embarkation port
2. **Bivariate survival relationships** — survival rate by sex, age band, class, title, and fare quartile
3. **Sex × Class interaction** — stacked bar chart of survival across the `Sex`–`Pclass` combination
4. **Correlation matrix** — heatmap of numeric feature correlations

---

## Files

```
Task_2/
├── Task02_Titanic_EDA.ipynb          # Main analysis notebook
├── train.csv                         # Kaggle training set
├── test.csv                          # Kaggle test set
├── gender_submission.csv             # Kaggle sample submission
├── 01_univariate_distributions.png   # Output chart
├── 02_bivariate_survival.png         # Output chart
├── 03_sex_class_interaction.png      # Output chart
└── 04_correlation_heatmap.png        # Output chart
```

---

## Tools

Python · pandas · numpy · matplotlib · seaborn · Jupyter Notebook
