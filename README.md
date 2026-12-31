# Wenlei Zheng

Data and AI developer (MSc Data Science and AI for Business, École Polytechnique & HEC Paris). I build data pipelines and LLM tools whose output can be checked. Based in Paris, looking for a full-time data role starting January 2027.

Website: [wenleizheng.github.io](https://wenleizheng.github.io)

## Start here

<table>
<tr>
<td width="50%" valign="top"><a href="https://github.com/WenleiZheng/filing-rag"><img src="https://raw.githubusercontent.com/WenleiZheng/filing-rag/main/docs/results.png" alt="RAG over SEC filings: Is a wrong answer the fault of the search or the model?"></a><br><b><a href="https://github.com/WenleiZheng/filing-rag">RAG over SEC filings</a></b><br>Is a wrong answer the fault of the search or the model?</td>
<td width="50%" valign="top"><a href="https://github.com/WenleiZheng/judge-audit"><img src="https://raw.githubusercontent.com/WenleiZheng/judge-audit/main/reports/figures/pooled_vs_within.png" alt="Auditing LLM judges: A judge that never reads the answer can score as well as the best one."></a><br><b><a href="https://github.com/WenleiZheng/judge-audit">Auditing LLM judges</a></b><br>A judge that never reads the answer can score as well as the best one.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://github.com/WenleiZheng/payment-event-pipeline"><img src="https://raw.githubusercontent.com/WenleiZheng/payment-event-pipeline/main/docs/reconciliation.png" alt="Streaming payments: Totals stay exact after a crash and a full replay."></a><br><b><a href="https://github.com/WenleiZheng/payment-event-pipeline">Streaming payments</a></b><br>Totals stay exact after a crash and a full replay.</td>
<td width="50%" valign="top"><a href="https://github.com/WenleiZheng/lgd-backtest"><img src="https://raw.githubusercontent.com/WenleiZheng/lgd-backtest/main/reports/figures/term_leak.png" alt="Loss given default: Three published loan fields appear to leak the outcome."></a><br><b><a href="https://github.com/WenleiZheng/lgd-backtest">Loss given default</a></b><br>Three published loan fields appear to leak the outcome.</td>
</tr>
</table>

## Data engineering

| Project | What it does | Result |
|---|---|---|
| [subscription-status-history](https://github.com/WenleiZheng/subscription-status-history) | dbt: status history from duplicated and corrected events, every customer reported once | On synthetic data, the obvious inner-join query misses 119 of 784 organisations |
| [payment-event-pipeline](https://github.com/WenleiZheng/payment-event-pipeline) | Kafka, PySpark and Airflow pipeline, checked against a known answer | Ingest killed half-way and resumed: 0 differences on 206,000 synthetic messages |
| [complete-extract](https://github.com/WenleiZheng/complete-extract) | Extraction from an awkward paginated API, plus an API version migration dry run in Dagster | In 7 simulated scenarios, a usual paging loop silently loses data in 6, a sturdier one in 1, the extractor in none |
| [multi-country-dbt](https://github.com/WenleiZheng/multi-country-dbt) | Compliance rules for several countries with one dbt model set and a row of configuration per country | Boundary days unit-tested; a country without a rule fails the build |
| [lgd-backtest](https://github.com/WenleiZheng/lgd-backtest) | Out-of-time loss severity backtest on 1.38M public SBA loans | Found that three published fields appear to leak the outcome |

## LLM systems and evaluation

| Project | What it does | Result |
|---|---|---|
| [filing-rag](https://github.com/WenleiZheng/filing-rag) | RAG over SEC filings with page citations, each stage measured on FinanceBench | Narrowing to the right filing raises recall@5 from 0.40 to 0.56; 14 of 35 numeric test questions answered correctly |
| [scoped-analyst](https://github.com/WenleiZheng/scoped-analyst) | Text-to-SQL agent where PostgreSQL row-level security, not the prompt, decides who sees what | Attack tests send SQL straight to the database, bypassing the application's checks |
| [verified-sql-agent](https://github.com/WenleiZheng/verified-sql-agent) | A model's query must pass deterministic checks before a human approves it | 22 planted bugs: execution alone catches 0, the checks catch 20 (no live model run yet) |
| [judge-audit](https://github.com/WenleiZheng/judge-audit) | Audit of LLM hallucination judges against human annotations | A baseline that never reads the answer matches the best judge's pooled AUROC |
| [lora-financial-sentiment](https://github.com/WenleiZheng/lora-financial-sentiment) | LoRA fine-tuning of a 0.5B model against prompting and TF-IDF | With 500 examples, macro-F1 0.815 against 0.758 for TF-IDF trained on 9,543 |
| [solar-ops-mcp](https://github.com/WenleiZheng/solar-ops-mcp) | MCP server giving agents tested analytics tools for a simulated solar fleet | Finds both injected faults and nothing on the healthy site |

## Statistics and modelling

| Project | What it does | Result |
|---|---|---|
| [uplift-email-campaign](https://github.com/WenleiZheng/uplift-email-campaign) | A/B test analysis, CUPED and uplift models on a randomised e-mail experiment | A one-line rule is as good as the best of five uplift models |
| [industry-factor-backtest](https://github.com/WenleiZheng/industry-factor-backtest) | Industry momentum on 49 US industries, 1927 to 2026 | 12-1 momentum: Sharpe 0.47 before costs, 0.22 since 2000; its alpha is not significant once momentum is controlled for |
| [rough-vol-lab](https://github.com/WenleiZheng/rough-vol-lab) | Rough Bergomi pricing, Hurst estimation and volatility forecasting on simulated data | Shows how measurement noise distorts Hurst estimates and forecast comparisons |
| [climate-yield-model](https://github.com/WenleiZheng/climate-yield-model) | Walk-forward test of weather features for French wheat yields | A random forest does not clearly beat the department's historical mean |

## Tools

SQL, Python, dbt, Snowflake, Airflow, Databricks and PySpark, PostgreSQL, scikit-learn, PyTorch, Docker, Git.
