# What is driving customer complaints?

An analysis of 741,000 U.S. banking, credit card and payment-app complaints from the Consumer Financial Protection Bureau's public [Consumer Complaint Database](https://www.consumerfinance.gov/data-research/consumer-complaints/), January 2023 to October 2026.

The whole project is in one notebook: **[cfpb_complaints_analysis.ipynb](cfpb_complaints_analysis.ipynb)**. It is set up as a mock work assignment: a brief from a Head of Customer Experience, the analysis that answers it, and a memo with recommendations. The data is real; the employer and brief are a scenario.

## Findings

1. Complaints have grown 19% to 33% a year in each of the last three years. The raw numbers (+75% in 2025, then -9% in 2026) are distorted by one event.
2. A 19-day surge in January 2025 brought about 63,000 excess complaints, 8 times normal volume. A simple daily alert flags it two days before its peak.
3. Two specific problems account for about half of 2026's net growth: unresolved credit card purchase disputes (up 94%) and debit or ATM card problems (up 67%).
4. Payment-app complaints end in monetary relief about half as often as credit card complaints. The gap holds after adjusting for channel, year, customer group and company.
5. Eight companies produce more than half of all late responses.

## Methods

- **Data:** downloaded from the CFPB API, with data-quality checks that stop the notebook if they fail
- **SQL (DuckDB):** CTEs, window functions (`LAG`, `RANK`, rolling averages), filtered aggregates
- **Anomaly detection:** same-weekday median baseline with a robust (MAD) z-score
- **Statistics:** chi-square tests with Cramér's V, Wilson and two-proportion confidence intervals, logistic regression with a company-controlled robustness check
- **Output:** summary tables in `dashboard_data/` for a Tableau or Power BI dashboard

## Run it

```
pip install pandas duckdb scipy statsmodels matplotlib jupyter
jupyter notebook cfpb_complaints_analysis.ipynb
```

The first run downloads about 210 MB and takes several minutes because the API is rate-limited. Numbers will shift slightly over time because the CFPB updates the database daily.
