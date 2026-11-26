# Statistical Techniques for Data Analysis

**Student:** Gabriel Francisco Barbosa Silva
**Student ID:** 2026444
**Institution:** CCT College Dublin

This repository contains my CA1 and CA2 statistical analysis projects, developed using Python and Jupyter Notebook.

## CA1 – Hotel Booking Statistical Analysis

This project explores hotel booking data using descriptive statistics, probability distributions and visualisations.

- **Notebook:** Data_Analatycs.ipynb
- **Dataset used:** H2.csv from the Hotel Booking Demand dataset
- **Dataset size:** 79,330 bookings and 31 variables

## CA2 – Statistical Analysis of Restaurant Bills and Tips

This project investigates whether higher restaurant bills are associated with larger tips. My experience working in bars and restaurants motivated my interest in tipping patterns.

- **Notebook:** GabrielBarbosa_Statistics_CA2.ipynb
- **Dataset:** tips.csv
- **Dataset size:** 244 transactions and 7 variables
- **Source:** https://github.com/mwaskom/seaborn-data/blob/master/tips.csv

### Analysis

The notebook includes:

- Data quality checks and descriptive statistics.
- Visualisations of bills, tips and group differences.
- Confidence intervals for the mean tip at 90%, 95% and 99%.
- Five inferential statistical tests:
  1. Welch’s t-test: total bills at lunch and dinner.
  2. Mann–Whitney U test: tips at lunch and dinner.
  3. Kruskal–Wallis test: tips by day.
  4. Spearman correlation: total bill and tip.
  5. Chi-square test: smoking status and meal time.
- Holm’s adjustment for multiple testing.
- Further exploration of tip percentages.
- Discussion, limitations, conclusion and references.

### Main Findings

After Holm’s adjustment, two results remained statistically significant:

- Mean total bills differed between lunch and dinner, with higher average bills at dinner.
- Higher bills were associated with larger tip amounts.

The other three tests were not statistically significant after adjustment. These findings do not establish causation and may not generalise beyond the restaurant studied.

### How to Run the CA2 Notebook

1. Download GabrielBarbosa_Statistics_CA2.ipynb and tips.csv into the same folder.
2. Install the required Python packages:

   pip install pandas matplotlib seaborn scipy statsmodels jupyter

3. Open the notebook in Jupyter.
4. Restart the kernel and run all cells in order.

### Video Presentation

To be added after recording.

## References

Dataset sources and statistical references are provided in the notebooks.
