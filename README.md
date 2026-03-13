# Enterprise Finance Operations Data Mart

I built this project to understand how finance data is prepared for reporting.

In many companies, finance data comes from different source systems. Before it can be used for reports, it needs to be cleaned, checked, joined with master data, and organized properly.

This project shows that process.

## What I did

In this project, I created:

- finance master data
- source transaction data
- raw data layer
- cleaned and enriched data layer
- KPI summary table
- exception queue
- SLA summary
- vendor scorecard
- department summary
- daily operations report

## Why I did this project

I did this project to learn how companies handle finance data step by step and prepare it for reporting.

## Main data used

This project uses:

- Vendors
- Cost Centers
- Profit Centers
- GL Accounts
- Source Transactions

## Project layers

### Bronze Layer
Raw source transaction data.

### Silver Layer
Cleaned and enriched data with:
- vendor details
- cost center details
- profit center details
- GL account details
- SLA flags
- overdue flags
- hold flags
- issue reasons

### Gold Layer
Final reporting data with KPI tables and summaries.

## Tools I used

- Python
- pandas
- NumPy
- matplotlib
- Google Colab / Jupyter Notebook

## Output files

After running the notebook, it creates files like:

- `vendors.csv`
- `cost_centers.csv`
- `profit_centers.csv`
- `gl_accounts.csv`
- `source_transactions.csv`
- `bronze_transactions.csv`
- `silver_enriched_transactions.csv`
- `gold_finance_kpi_mart.csv`
- `finance_exception_queue.csv`
- `sla_summary.csv`
- `vendor_operations_scorecard.csv`
- `department_operations_summary.csv`
- `daily_finance_operations_queue.csv`

## What I learned

From this project, I learned how to:

- process finance data
- clean and enrich source data
- handle data issues
- track SLA problems
- build KPI tables
- prepare data for reporting

## How to run

1. Open the notebook in Google Colab
2. Install the required libraries
3. Run all cells
4. Review the output files
5. Upload the notebook and outputs to GitHub
