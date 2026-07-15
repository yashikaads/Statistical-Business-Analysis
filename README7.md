# Week 7: Statistical Business Analysis

Statistical analysis project completed as part of **The Developers Arena** internship program. This project applies descriptive statistics, normality testing, correlation analysis, hypothesis testing, confidence intervals, and regression analysis to two business datasets to uncover actionable insights.

## Project Goals

- Conduct hypothesis tests on sales data
- Analyze correlations between marketing spend and revenue
- Provide statistical insights that support business decisions

## Datasets

| File | Description | Rows | Columns |
|------|-------------|------|---------|
| `sales_data.csv` | Basic sales data for analysis practice | 100 | 5 |
| `customer_churn.csv` | Customer churn data | 500 | 4 |

## Repository Structure

```
├── statistical_analysis.ipynb     # Main notebook - all analysis, Day 1 to Day 7
├── sales_data.csv                 # Sales dataset
├── customer_churn.csv             # Customer churn dataset
├── statistical_report.pdf         # Full written report with methodology & insights
├── hypothesis_tests_results.txt   # Results of all hypothesis tests
├── requirements.txt                # Python dependencies
└── README.md                      # This file
```

## Setup Instructions

1. Clone this repository
   ```
   git clone https://github.com/yashikaads/[repo-name].git
   ```
2. Install dependencies
   ```
   pip install -r requirements.txt
   ```
3. Launch Jupyter and open the notebook
   ```
   jupyter notebook statistical_analysis.ipynb
   ```
4. Run all cells in order (Day 1 through Day 7)

## Methodology

| Day | Task | Technique Used |
|-----|------|-----------------|
| 1 | Descriptive Statistics | Mean, median, mode, standard deviation |
| 2 | Distribution Analysis | Histograms, Q-Q plots, Shapiro-Wilk test |
| 3 | Correlation Analysis | Pearson correlation, heatmap |
| 4 | Hypothesis Testing | Independent t-test, one-way ANOVA |
| 5 | Confidence Intervals | 95% CI using t-distribution, margin of error |
| 6 | Regression Analysis | Linear regression, R-squared |
| 7 | Business Insights | Translating results into recommendations |

## Key Findings

*[ Insert your top 3-4 findings here once you've run the full analysis, e.g.: ]*

- Average sales: **[ INSERT ]** ± **[ INSERT ]** (95% CI)
- Correlation between marketing spend and revenue: **[ INSERT ]**
- Marketing spend's effect on revenue: **p = [ INSERT ]** — **[ significant / not significant ]**
- Churned customers **[ do / do not ]** show significantly different monthly charges (p = **[ INSERT ]**)

## Visualizations

*[ Add screenshots of your charts below ]*

**Distribution & Normality (Day 2)**
`[ screenshot: histogram + Q-Q plot ]`

**Correlation Heatmap (Day 3)**
`[ screenshot: heatmap ]`

**Regression Line (Day 6)**
`[ screenshot: scatter plot with fitted line ]`

## Tech Stack

- Python 3
- pandas, numpy — data handling
- scipy — statistical tests
- matplotlib, seaborn — visualization

## Author

Yashika — The Developers Arena Internship Program
