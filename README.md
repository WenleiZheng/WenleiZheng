# Wenlei Zheng

Data and AI developer (École Polytechnique & HEC Paris, MSc Data Science and AI for Business). I build reliable data pipelines and turn business problems into models and agent workflows. Based in Paris, looking for a full-time data role starting January 2027.

Website: [wenleizheng.github.io](https://wenleizheng.github.io) · CV text: [data-cv](https://github.com/WenleiZheng/data-cv)

## Selected projects

Each project has tests, linting and CI, and a README that states what the results do and do not show.

| Project | What it does | Main finding |
|---|---|---|
| [uplift-email-campaign](https://github.com/WenleiZheng/uplift-email-campaign) | A/B test analysis, CUPED and uplift models (S/T/X/DR learners, Qini) on a randomised e-mail campaign | For the women's e-mail, half the list carries about 86% of the effect, but a one-line rule ranks as well as five models |
| [industry-factor-backtest](https://github.com/WenleiZheng/industry-factor-backtest) | Industry momentum on 49 US industries, 1927 to 2026: costs, subperiods, Fama-French attribution | Sharpe about 0.5, and the alpha vanishes once the momentum factor is controlled for |
| [lora-financial-sentiment](https://github.com/WenleiZheng/lora-financial-sentiment) | LoRA fine-tuning of a 0.5B LLM for financial tweet sentiment, against zero-shot, few-shot and TF-IDF | 500 labelled examples are enough to beat TF-IDF trained on 19 times more data |
| [subscription-status-history](https://github.com/WenleiZheng/subscription-status-history) | dbt: status history from duplicated and corrected events, every customer reported once | On synthetic data, the obvious inner-join query misses 119 of 784 organisations |
| [complete-extract](https://github.com/WenleiZheng/complete-extract) | Extraction from an awkward paginated API, plus an API version migration dry run in Dagster | Across 7 simulated scenarios, a usual paging loop silently loses data in 6, the extractor in none |
| [databricks-lakehouse-ecommerce-analytics](https://github.com/WenleiZheng/databricks-lakehouse-ecommerce-analytics) | Bronze-Silver-Gold lakehouse on real UK retail transactions with data quality checks and KPI marts | |
| [sme-banking-risk-compliance-analytics](https://github.com/WenleiZheng/sme-banking-risk-compliance-analytics) | Synthetic alert pipeline, reusable SQL risk views and a dashboard for investigation queues | |

## Other work

- [climate-yield-model](https://github.com/WenleiZheng/climate-yield-model): random forest for French wheat yield from climate features
- [solvency2-ai-agent](https://github.com/WenleiZheng/solvency2-ai-agent): Streamlit app for volatility and VaR with LLM-written risk notes

## Tools

SQL, Python, dbt, Snowflake, Airflow, Databricks and PySpark, scikit-learn, PyTorch, Docker, Git.
