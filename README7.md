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

-Average Sales 123650.48 +- 19874.13232919322 95% CI
-Correation(Sales Marketing) -0.0422796203315888
-Marketing Affects Sale p= 3.882163217636673e-13

## Visualizations

**Distribution & Normality (Day 2)**
`<Figure size 640x480 with 1 Axes><img width="611" height="454" alt="image" src="https://github.com/user-attachments/assets/5805dc01-be42-4408-82ec-c4afe531ee8f" />
<Figure size 640x480 with 1 Axes><img width="593" height="454" alt="image" src="https://github.com/user-attachments/assets/311d62bf-1d96-4e42-96ac-b9cf42a7a9a1" />

**Correlation Heatmap (Day 3)**
``<Figure size 640x480 with 2 Axes><img width="515" height="434" alt="image" src="https://github.com/user-attachments/assets/6f6f1e0d-2db2-4be3-94aa-a9f4bfb773d5" />


**Regression Line (Day 6)**
`<Figure size 640x480 with 1 Axes><img width="590" height="454" alt="image" src="https://github.com/user-attachments/assets/d1584c26-ef30-4861-9602-d0fbc68d90a1" />


## Tech Stack

- Python 3
- pandas, numpy — data handling
- scipy — statistical tests
- matplotlib, seaborn — visualization

## Author

Yashika — The Developers Arena Internship Program
