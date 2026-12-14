<p align="center">
  <img src="Images/banner.svg" alt="Retail Insights — Customer Shopping Behavior" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PostgreSQL-15+-336791?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/pgAdmin-4-336791?style=flat-square&logo=postgresql&logoColor=white" alt="pgAdmin">
  <img src="https://img.shields.io/badge/Power%20BI-Dashboard-F2C811?style=flat-square&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=flat-square&logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License">
  <img src="https://img.shields.io/badge/Status-Active-brightgreen?style=flat-square" alt="Status">
</p>

<h1 align="center">Retail Insights — Customer Shopping Behavior</h1>
<p align="center">An end-to-end analytics portfolio project: raw retail data warehoused in PostgreSQL, cleaned with SQL, and surfaced in a three-page Power BI dashboard.</p>

<p align="center">
  <a href="#about">About</a> •
  <a href="#dashboard-preview">Dashboard</a> •
  <a href="#project-pipeline">Pipeline</a> •
  <a href="#folder-structure">Folder Structure</a> •
  <a href="#how-to-run">How to Run</a> •
  <a href="#sql-queries">SQL Queries</a> •
  <a href="#report">Report</a>
</p>

---

<a id="about"></a>
<img src="Images/headers/about.svg" alt="About" width="100%">

**Retail Insights** analyzes a customer shopping behavior dataset — demographics, purchase history, subscriptions, discounts, and fulfillment — to answer the kind of questions a retail analytics team asks every week: *Who are our customers? What are they buying, and when? Where are the gaps in revenue, retention, and fulfillment?*

The project takes the data through a full, realistic warehousing pipeline rather than loading a spreadsheet straight into a BI tool: a raw Excel export is loaded into **PostgreSQL**, cleaned and modeled with **SQL** in **pgAdmin**, and visualized in a polished, filterable **Power BI** report.

**The dashboard has three pages:**

| Page | Focus |
|---|---|
| **Executive Overview** | Total customers, purchase amount, average rating, category mix, subscription split, top products |
| **Customer Behavior** | Demographics, subscription profile by age group, purchase frequency matrix, purchase intervals |
| **Product Performance** | Seasonality, size/discount performance, shipping type, payment method mix, geographic reach |

---

<a id="dashboard-preview"></a>
<img src="Images/headers/dashboard-preview.svg" alt="Dashboard Preview" width="100%">

<table>
<tr>
<td align="center" width="33%">
<img src="Images/Executive%20Overview%20-%20Customer%20&%20Purchase%20Insights.png" alt="Executive Overview page" width="100%"><br>
<sub><b>Executive Overview</b></sub>
</td>
<td align="center" width="33%">
<img src="Images/Customer%20Behavior%20-%20Demographics%20&%20Engagement%20.png" alt="Customer Behavior page" width="100%"><br>
<sub><b>Customer Behavior</b></sub>
</td>
<td align="center" width="33%">
<img src="Images/Product%20Performance%20-Seasonality,%20Fulfillment%20&%20Geography.png" alt="Product Performance page" width="100%"><br>
<sub><b>Product Performance</b></sub>
</td>
</tr>
</table>

> Full-resolution screenshots live in [`Images/`](Images/). Open [`Customer_Shopping_Behavior.pbix`](Customer_Shopping_Behavior.pbix) in Power BI Desktop for the interactive version.

---

<a id="project-pipeline"></a>
<img src="Images/headers/project-pipeline.svg" alt="Project Pipeline" width="100%">

```mermaid
flowchart LR
    A["📊 Excel Raw Data<br/>(.xlsx)"] --> B["🖱️ Manual Import<br/>via pgAdmin UI"]
    B --> C["🐘 PostgreSQL<br/>(Data Warehouse)"]
    C --> D["🧹 pgAdmin<br/>(SQL data cleaning)"]
    D --> E["📈 Power BI<br/>(Executive Dashboard)"]

    style A fill:#E8A33D,stroke:#8a5f1f,color:#1a1a1a
    style B fill:#B9C4D6,stroke:#5a6b85,color:#1a1a1a
    style C fill:#1F7A6C,stroke:#0f3d35,color:#ffffff
    style D fill:#1F7A6C,stroke:#0f3d35,color:#ffffff
    style E fill:#F2C811,stroke:#8a6f00,color:#1a1a1a
```

1. **Excel Raw Data (.xlsx)** — the original customer shopping behavior export.
2. **Manual import via pgAdmin UI** — loaded into Postgres using pgAdmin's Import/Export tool (no scripted ETL step).
3. **PostgreSQL (Data Warehouse)** — the single source of truth the rest of the pipeline reads from.
4. **pgAdmin (SQL basic data cleaning)** — whitespace/casing normalization, null and range checks, de-duplication, and derived columns (e.g. age group) — see [`sql/customer_behavior_queries.sql`](sql/customer_behavior_queries.sql).
5. **Power BI (Executive Dashboard)** — the three-page report connected live/import to the cleaned Postgres tables.

---

<a id="folder-structure"></a>
<img src="Images/headers/folder-structure.svg" alt="Folder Structure" width="100%">

```
Customer Shopping Behaviour Dataset/
├── Data/                                              # Raw & supporting data files
├── Images/                                            # README banner + dashboard page screenshots
│   ├── banner.svg
│   ├── Customer Behavior - Demographics & Engagement .png
│   ├── Executive Overview - Customer & Purchase Insights.png
│   └── Product Performance -Seasonality, Fulfillment & Geography.png
├── Notebook/
│   └── customer_behavior.ipynb                        # Exploratory analysis / validation notebook
├── sql/
│   └── customer_behavior_queries.sql                   # Schema, cleaning & reporting SQL (see below)
├── customer_behavior.sql                               # Original Postgres query file
├── Customer_Shopping_Behavior_Theme_Minimal_Valid.json  # Power BI custom theme
├── Customer_Shopping_Behavior.pbix                      # Power BI report file
├── report.md                                            # Written analysis & findings
└── README.md
```

---

<a id="how-to-run"></a>
<img src="Images/headers/how-to-run.svg" alt="How to Run" width="100%">

### Prerequisites
- [PostgreSQL](https://www.postgresql.org/download/) 15+ and [pgAdmin 4](https://www.pgadmin.org/download/)
- [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (Windows)
- Python 3.11+

### 1. Clone the repository
```bash
git clone https://github.com/ahmadaliccodes-ship-it/Retail-Insights-Customer-Shopping-Behavior.git
cd "Customer Shopping Behaviour Dataset"
```

### 2. Set up the Python environment
```bash
# create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

# install dependencies
pip install -r requirements.txt

# run the exploratory notebook
jupyter notebook Notebook/customer_behavior.ipynb
```

### 3. Load the data warehouse
1. Open **pgAdmin** and create a database, e.g. `retail_insights`.
2. Import the raw Excel/CSV export through **pgAdmin → right-click table → Import/Export Data**.
3. Run the cleaning and modeling script against it:
   ```bash
   psql -U <your_user> -d retail_insights -f sql/customer_behavior_queries.sql
   ```
   (or paste it into pgAdmin's Query Tool)

### 4. Open the dashboard
Open **`Customer_Shopping_Behavior.pbix`** in Power BI Desktop, point the data source credentials at your local Postgres instance, and click **Refresh**.

---

<a id="sql-queries"></a>
<img src="Images/headers/sql-queries.svg" alt="SQL Queries" width="100%">

All warehouse SQL — schema creation, import validation, cleaning, derived columns, and reporting views used by the dashboard — is organized in [`sql/customer_behavior_queries.sql`](sql/customer_behavior_queries.sql), grouped into clearly commented sections:

1. Schema
2. Import validation
3. Data cleaning
4. Derived / modeling columns
5. Reporting views
6. Quick analytical queries

> This file is a structured rebuild based on the fields present in the dashboard. Swap in your original `customer_behavior.sql` content if you'd like the README to link to the exact queries you ran.

---

<a id="report"></a>
<img src="Images/headers/report.svg" alt="Report" width="100%">

The full written analysis — methodology, key findings, and recommendations — is available in [`report.md`](report.md).

---

<img src="Images/headers/license.svg" alt="License" width="100%">

This project is licensed under the [MIT License](LICENSE).

---

<p align="center"><sub>Built with PostgreSQL, pgAdmin, Power BI, and Python.</sub></p>
