
# Active Mutual Fund Performance Analysis

## Project Overview

This research examines whether actively managed mutual funds outperformed the S&P 500 during the Dot-Com and AI investment cycles.

- Institution: Baruch College
- Course: ECO 3630 – Data Science for Economics and Finance
- Semester: Fall 2026
- My Role: Market Analysis Lead

## Research Objectives

- Compare active mutual fund returns against the S&P 500.
- Examine market performance during technological booms and downturns.
- Evaluate the relationship between technology exposure and fund performance.
- Assess risk-adjusted returns using econometric models.

## Technical Skills

- Python
- Pandas and NumPy
- Data Cleaning and Visualization
- Exploratory Data Analysis
- Financial Modeling
- Statistical Analysis
- Fama-French Three-Factor Model

## Research Dataset

The team analyzed 144,114 fund-month observations and over 3 million fund-day observations using financial data from Yahoo Finance and the Kenneth French Data Library.

## Key Market Findings

| Market Period | S&P 500 | Technology Proxy |
|---|---:|---:|
| Dot-Com Boom | 258.95% | 677.80% |
| Dot-Com Bust | -39.15% | -75.32% |
| AI Boom | 124.88% | 226.73% |

The AI boom market analysis covers October 2022 through September 2026.

## Market Analysis Visualizations

### 1. Dot-Com Era Cumulative Returns (1995–2002)

![Dot-Com Cumulative Returns](dotcom-cumulative.PNG)

### 2. Dot-Com Era Market Drawdown

![Dot-Com Market Drawdown](dotcom_drawdown.PNG)

### 3. AI Era Cumulative Returns (2022–2026)

![AI Era Cumulative Returns](ai_cumulative.PNG)

### 4. AI Era Market Drawdown

![AI Era Market Drawdown](ai_drawdown.PNG)


## My Individual Contributions

- Analyzed historical stock market performance.
- Calculated cumulative returns and market drawdowns.
- Examined technology-sector concentration and return contributions.
- Developed financial visualizations using Python.
- Interpreted market trends and their implications for active fund performance.


## Python Source Code

[View Market Analysis Python Script](02_market.py)

The Python script performs:

- Historical market return analysis
- Cumulative return calculations
- Market drawdown analysis
- Technology-sector performance comparisons
- Financial data validation
- Chart generation and CSV report exports

### How to Run the Analysis

Install the required Python libraries:

```bash
pip install pandas matplotlib pyarrow
```

The script requires the cleaned `fund_month.parquet` dataset from the original group project, placed in `data/clean/`.

Run the following command from the repository root:

```bash
python 02_market.py
```

The analysis generates market statistics, CSV tables and financial visualizations.

## Conclusion

Technology exposure played an important role in benchmark-relative performance. The team found limited evidence of consistent risk-adjusted active fund outperformance across both eras.

## Limitations

The research is subject to survivorship bias, an imperfect technology-sector proxy, and limited statistical evidence for the AI era.

## Full Research Report

The complete academic research report includes the methodology, statistical analysis, findings, and conclusions from our collaborative research project at Baruch College.

[View Final Research Report (PDF)](ECO%203630%20Final%20EDA%20Project%20Report%20.pdf)
## Original Group Project

This repository showcases my individual contributions to a collaborative academic research project.

[Original GitHub Repository](https://github.com/EemilioS18/eco3630-project-2026)

## Author

Richard Burton

Economics | Data Analytics | Financial Services
