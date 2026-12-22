Day 1 Starter Kit — Saturday, 19 December 2026
Goal for 30 minutes: a public GitHub repo exists with a real README. Nothing else.
Do not start the Fabric trial today. Do not download data today.
Dataset decision (already made for you)
Use the Olist Brazilian E-Commerce dataset on Kaggle:
https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce
Why this one: it has separate orders, order items, customers and products tables
(about 100k orders, 2016–2018), so your Bronze → Silver → Gold build and star
schema look like real data engineering, not one flat file split apart.
Use only these 5 files at first — ignore the rest for now:
`olist_orders_dataset.csv`
`olist_order_items_dataset.csv`
`olist_customers_dataset.csv`
`olist_products_dataset.csv`
`product_category_name_translation.csv`
Skip geolocation, reviews, payments and sellers until the core pipeline works.
Note: you will need a free Kaggle account to download it — that is a Day 3 task, not today.
Your 30 minutes, minute by minute
0–5 min: Go to github.com → New repository → name it `retail-lakehouse`,
Public, tick "Add a README file", Create.
5–20 min: Open the README, click the pencil (edit), delete what's there,
paste the README below, commit with message: `Day 1: project README and architecture`
20–25 min: In the repo, create folders by adding placeholder files if you like
(`fabric/README.md`, `databricks/README.md`, `docs/README.md`) — or skip this.
Folders are optional; the README is the deliverable.
25–30 min: Reply to Muse: done + your repo link. That link is your proof
and lets me check your work as the project grows.
If GitHub asks you to sign up / verify email and eats the 30 minutes, that still
counts as Day 1 done. Tell me where you got stuck.
Paste-ready README
Copy everything between the lines into your repo README, then change nothing
except adding your name if you want it there.
---
Retail Lakehouse — Microsoft Fabric to Databricks
An end-to-end data engineering project built in 30 minutes a day: raw retail
e-commerce data turned into a governed, analytics-ready lakehouse, first in
Microsoft Fabric and then replicated in Databricks.
Problem
Raw order data arrives as separate, messy files — orders, order items,
customers and products. Analysts cannot trust it directly: types are
inconsistent, duplicates and missing values creep in, and every report ends up
re-cleaning the same data. This project builds one reliable pipeline that lands
raw data unchanged, cleans it with explicit rules, and models it as a star
schema for Power BI.
Architecture
```
Raw CSVs (Olist e-commerce)
        |
        v
Bronze  — raw Delta tables, ingestion timestamp + source file, nothing changed
        |
        v
Silver  — cleaned, typed, deduplicated, data-quality checks
        |
        v
Gold    — star schema: fact_orders, dim_customer, dim_product, dim_date
        |
        v
Power BI semantic model + report (Direct Lake)
```
Incremental loads use Delta `MERGE` so re-running the pipeline is idempotent —
no duplicates. The same logic is then rebuilt in Databricks (Unity Catalog,
Auto Loader, Jobs) to compare the two platforms honestly.
Tech stack
Microsoft Fabric: Lakehouse (OneLake), Notebooks (PySpark + SQL), Data Factory pipelines
Delta Lake: MERGE, time travel, schema evolution
Power BI: semantic model, DAX measures
Databricks (phase 2): Unity Catalog, Auto Loader, Delta, Jobs
GitHub for version control and project log
Data
Brazilian E-Commerce Public Dataset by Olist (Kaggle): ~100k anonymised orders
from 2016–2018 across orders, order items, customers and products tables.
Raw data is not committed to this repo; download it from Kaggle and land it in
the Lakehouse Files area.
Key decisions
Medallion architecture so raw data is always recoverable and every
transformation is auditable.
Star schema in Gold because the end consumer is BI — this is where my
MicroStrategy schema and dashboard experience carries over.
No new certification until this project is finished: hands-on proof first.
Project log
Day	Built	Interview point
1	Repo + README + dataset decision	Why medallion, and why keep Bronze raw
About me
Data professional with ~4 years of MicroStrategy reporting — dashboards,
schema, development and validations — plus PL-300, DP-600 and DP-700.
This project is my hands-on bridge into data engineering.
---
One interview point to be able to say after Day 1
"Bronze keeps raw data exactly as it arrived, with ingestion metadata, so any
cleaning mistake in Silver can be replayed from source instead of being lost."
That's it. Tomorrow's nudge at 11 AM will give you Day 2.
