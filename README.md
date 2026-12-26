# Python Data Analytics Portfolio

**End-to-end Jupyter notebooks demonstrating Data Cleaning, Exploratory Data Analysis, Publication-Style Visualization, Statistical Analysis, Hypothesis Testing, and Business Analytics using Python.**

Every notebook follows a consistent analytical structure:
1. Business Problem · 2. Dataset Description · 3. Data Inspection · 4. Cleaning · 5. Exploratory Analysis · 6. Visualizations · 7. Statistical Findings · 8. Interpretation · 9. Conclusion

---

## Notebooks

| # | Notebook | Dataset Source | Core Libraries & Techniques |
| :-: | :--- | :--- | :--- |
| 01 | [`01_data_cleaning.ipynb`](./01-Data-Cleaning/01_data_cleaning.ipynb) | Seeded synthetic dirty retail orders *(explicitly labeled)* | Deduplication, string normalization, date parsing, IQR capping, grouped median imputation |
| 02 | [`02_exploratory_data_analysis.ipynb`](./02-Exploratory-Data-Analysis/02_exploratory_data_analysis.ipynb) | Real bundled **UCI Wine** (`sklearn.datasets.load_wine`) | Summary stats, class balance, distributions, feature correlations |
| 03 | [`03_data_visualization.ipynb`](./03-Data-Visualization/03_data_visualization.ipynb) | Real bundled **Breast Cancer Wisconsin** (`load_breast_cancer`) | Multi-panel Matplotlib/Seaborn storytelling: KDE, violin, scatter, masked heatmap |
| 04 | [`04_statistical_analysis.ipynb`](./04-Statistical-Analysis/04_statistical_analysis.ipynb) | Real bundled **Diabetes** (`load_diabetes`, unscaled) | Skewness, IQR outliers, Shapiro-Wilk, `t`-CI vs bootstrap CI, Pearson/Spearman |
| 05 | [`05_hypothesis_testing.ipynb`](./05-Hypothesis-Testing/05_hypothesis_testing.ipynb) | Real **UCI Wine** + seeded synthetic A/B test *(labeled)* | Welch's `t`-test, Mann-Whitney U, Cohen's `d`, ANOVA, Kruskal-Wallis, 2-proportion `z`, chi-square |
| 06 | [`06_business_analytics.ipynb`](./06-Business-Analytics/06_business_analytics.ipynb) | Sibling `SQL-Data-Analytics-Portfolio` SQLite DB *(synthetic educational)* | SQL-to-Pandas extraction, Pareto 80/20 curve, discount margin erosion, RFM summary |

## Verified Execution Highlights

All 6 notebooks were executed end-to-end with embedded Matplotlib/Seaborn PNG figures:
- **01 Data Cleaning:** `305` raw rows → `298` clean rows (`5` exact duplicates removed, `2` malformed dates dropped, `2` negative quantities corrected, `1` extreme outlier capped at IQR fence `12.0`, `0` missing values remaining).
- **02 EDA (UCI Wine, n=178):** Strongest negative correlations with cultivar index: `flavanoids (-0.847)`, `od280/od315 (-0.788)`, `total_phenols (-0.719)`, `proline (-0.634)`.
- **03 Visualization (Breast Cancer, n=569):** Benign vs. Malignant median `worst radius` `13.35` vs `20.59`; `worst concave points` `0.074` vs `0.182`.
- **04 Statistical Analysis (Diabetes, n=442):** Mean target `152.13`, analytical 95% `t`-CI `[144.93, 159.34]` vs. bootstrap 95% CI `[145.07, 159.54]`; `bmi` (`r=+0.586`) and `s5` (`r=+0.566`) strongest positive predictors.
- **05 Hypothesis Testing:** Wine alcohol differs significantly across cultivars (ANOVA `F=135.078`, `p=3.32e-36`; Kruskal-Wallis `H=109.510`, `p=1.66e-24`; Cohen's `d=2.923` for 0 vs 1). Illustrative A/B checkout test: `10.70%` vs `12.95%` (`z=2.203`, `p=0.0276`).
- **06 Business Analytics:** `$194,334.80` completed/shipped net revenue (`612` line items); gross margin declines from `65.01%` (0% discount) to `60.27%` (5–10%) and `57.54%` (15–25%) — matching SQL portfolio outputs identically.

## Installation & Execution

```bash
git clone https://github.com/Rajvardhan-21/Python-Data-Analytics-Portfolio.git
cd Python-Data-Analytics-Portfolio
python -m venv .venv
pip install -r requirements.txt
jupyter notebook
```

## Author & License

**Rajvardhan Yadav** · B.Sc. Data Science Student, VSIT Mumbai  
[GitHub](https://github.com/Rajvardhan-21) · [LinkedIn](https://www.linkedin.com/in/rajvardhan-yadav-496926370/) · [Portfolio](https://rajvardhan-phi.vercel.app/)  
Licensed under the [MIT License](./LICENSE).
