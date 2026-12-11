# Excel Finance & Data Projects

A collection of Excel workbooks covering portfolio tracking, portfolio optimisation, and customer churn analysis. Each workbook focuses on structured data preparation, clear reporting, and repeatable formulas.

*(Note: To view or test full formulas, Power Query workflows, and Solver setups, download the raw `.xlsx` / `.xlsm` files and open them in desktop Excel.)*

---

## 1. Personal Portfolio Tracker (`Trading212_Portfolio_TrackerNEWSAFE`)

A personal investment workbook built to track Trading 212 holdings, asset values, cash balances, and card spending alongside an S&P 500 benchmark.

* **What it does:** Consolidates raw transaction logs, FX rates, and historical S&P 500 pricing into structured tables (`tblHoldings`, `Cash_Ledger`, `Benchmark_SP500_Units`) to calculate total portfolio value, unrealised P/L, percentage gain, and asset allocation.
* **Key tools:** Power Query (automated data cleaning and refreshable workflows), structured Excel tables, lookup formulas, and dashboard charts.
* *(Note: This workbook served as the initial prototype before I rebuilt the tracker in Python and Streamlit.)*

<img width="3072" height="1828" alt="image" src="https://github.com/user-attachments/assets/fc01cf40-7fd4-40b8-b62e-f7fff314702a" />


---

## 2. Financial Markets & Portfolio Optimisation (`Financial_Markets_Pr...`)

University coursework examining risk, return, and portfolio construction across five asset classes: S&P 500, Government Bonds, Corporate Bonds, Gold, and Treasury Bills.

* **What it does:** Calculates log and excess returns, descriptive statistics, covariance and correlation matrices, and monthly Sharpe ratios. Uses Excel Solver to construct minimum variance, maximum Sharpe, and target-return portfolios across both standard and bull/bear market regimes, plotting the resulting 5-asset Efficient Frontier.
* **Key tools:** Excel Solver (constrained optimisation), matrix functions, statistical formulas, and scatter/frontier charting.

<img width="3072" height="1920" alt="image" src="https://github.com/user-attachments/assets/ad4df7a5-4a1e-445f-8c64-df7cd470084e" />


---

## 3. Customer Churn Analysis (`NovaConnect_Churn`)

An exploratory data analysis of over 7,000 telecom customers designed to identify the main drivers of customer attrition and turn those findings into practical retention steps.

* **What it does:** Breaks down churn rates by contract type, customer tenure, and pricing tiers using PivotTables and summary charts. Highlights where attrition is concentrated, such as month-to-month contracts (43% churn) compared to two-year contracts (3%), and customers within their first six months (53% churn).
* **Key tools:** PivotTables, data cleaning, calculated churn metrics, and summary charts.

<img width="3072" height="1826" alt="image" src="https://github.com/user-attachments/assets/b1f7ec76-cae5-44ad-b4c8-8dce6dcb5970" />

