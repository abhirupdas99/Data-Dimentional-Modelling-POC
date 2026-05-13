# Sales Data Warehouse — Dimensional Modelling

A hands-on implementation of a star schema data warehouse on
Databricks SQL. Models a sales order system as a fact table
surrounded by four conformed dimensions, with a three-layer
architecture (staging → transformation → core).

## Architecture

**Source layer** — `sales.Orders`: a denormalized OLTP-style table
holding raw order records. Loaded from a CSV stored in a Unity
Catalog Volume (`workspace.sales.myvolume`) and ingested via PySpark
with an explicit schema.

**Staging layer** — `orderdwh.staging`: a full copy of source
orders, isolating downstream transformations from source changes.

**Transformation layer** — Views (`dimcustomerview`,
`dimproductview`, `dimorderview`, `dimregionview`) that deduplicate
source attributes and generate surrogate keys via `ROW_NUMBER()`.

**Core layer** — Star schema:

- Fact table: `fact` (measures + dimension surrogate keys)
- Dimensions: `dimcustomer`, `dimproduct`, `dimorder`, `dimregion`

## Data model

![Star schema](diagrams/star_schema.png)

## Key concepts demonstrated

- Star schema design with conformed dimensions
- Surrogate key generation using `ROW_NUMBER()`
- Layered warehouse architecture (staging / transformation / core)
- Separation of business keys (source IDs) from surrogate keys
- PySpark ingestion with explicit schema and `DecimalType` for currency
- Unity Catalog Volume as the landing zone for source files
- Delta Lake as the managed table format

## Tools

Azure Databricks, Apache Spark (PySpark), Databricks SQL, Delta Lake,
Unity Catalog

## Setup

Before running the notebook:

1. Upload `data/Datademo.csv.csv` to a Unity Catalog Volume in your
   Databricks workspace (e.g. `workspace.sales.myvolume`).
2. Confirm the path in Cell 1 of the notebook matches your Volume
   path. The default expects
   `/Volumes/workspace/sales/myvolume/Datademo.csv.csv`.
3. Run cells top to bottom.

## Repository structure

\```
.
├── data/
│ └── Datademo.csv.csv
├── notebooks/
│ └── 01_dimensional_modelling.ipynb
├── diagrams/
│ └── star_schema.png
├── .gitignore
└── README.md
\```

## About

Built by Abhirup Das as part of an Azure data engineering portfolio.
