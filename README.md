* Sales Insights with SQL & Power BI

* Overview

AtliQ Hardware, a nationwide supplier of computer components and
peripherals, has been dealing with declining sales and poor visibility
into performance. Leadership often struggles to extract meaningful
insights from spreadsheets, which slows down decision-making and creates
frustration.

The absence of clear reporting means:

-   Sales patterns are hidden.
-   Customer demands are not fully understood.
-   Marketing efforts are misaligned.
-   Stock and distribution management lack precision.

To address these issues, the project applies SQL for data exploration
and Power BI for visualization, transforming scattered records into
actionable insights that support business growth.

Project Blueprint – AIMS Grid

-   Purpose – Reveal actionable sales insights, automate manual
    processes, and provide a single source of truth for the sales team.
-   Stakeholders – Sales Director, Marketing division, Customer Support,
    IT, Data & Analytics team.
-   Expected Deliverable – A Power BI dashboard with live sales metrics
    to support quick and data-driven decisions.
-   Success Indicators –
    -   20% reduction in manual reporting effort
    -   10% savings on overall sales costs
    -   Instant access to refreshed sales insights for the management
        team

* SQL-Based Data Analysis

The raw dataset (db_dump.sql) was analyzed in MySQL Workbench: - Data
imported and validated across multiple tables. - Redundant/garbage
entries identified. - Complex queries executed to expose hidden patterns
and summarize business performance.

* ETL Workflow

A structured ETL pipeline was applied to prepare the data for
visualization: - Integration – Link MySQL database with Power BI
Desktop. - Data Load – Pull all relevant tables into the BI
environment. - Transformation – Use Power Query to clean records, fix
inconsistencies, resolve nulls, and create a tidy dataset ready for
analysis.

This ensured that decision-making was powered by accurate and reliable
data.

* Dashboard Development

In Power BI: - Data models were established. - DAX measures were written
for KPIs like profit margin, contribution %, and revenue trends. -
Dashboards and reports were designed to help management explore revenue,
customer performance, product profitability, and regional trends
interactively.

* Key Findings

-   Overall (4 years): Revenue ₹985M, Profit ₹24.7M (2.5% margin), Sales
    Qty ₹2M.
-   2020: Revenue ₹142M, 350K units sold, Profit ₹2.1M.
-   Regions:
    -   Delhi NCR → ₹520M revenue (52.8% share) but just 2.3% profit
        margin.
    -   Bhubaneshwar → Highest profit margin in 2020 at 10.48%.
    -   Mumbai → Highest profit contribution (23.89%).
    -   Bengaluru → Weakest performer with -20.8% margin and -0.3%
        profit contribution.
-   Top Customers & Products:
    -   Electricalsara Stores → Biggest customer (₹413M in 4 years).
    -   Prod318 → Top product (₹69M in 4 years).
-   Product Categories: Distribution and Own Brand products each
    generated ₹494M.
-   Trend Insight: June 2020 saw a sharp revenue fall; April 2020
    reported the lowest margin.

* Tech Stack

-   Database – MySQL Server + Workbench
-   Visualization – Microsoft Power BI
-   Processing – Power Query Editor
-   Analytics Language – DAX

* Resources

-   Codebasics Webinar
-   Intro to DAX – SQLBI
-   MySQL Docs
