# Cosmos DB → Delta Lake (Medallion Architecture)

An end-to-end Databricks project that ingests data from **Azure Cosmos DB (NoSQL API)** into a
three-layer lakehouse in the `cosmos_data` Unity Catalog catalog and visualizes it with an
**AI/BI dashboard**.

## Contents

| Path | Description |
| --- | --- |
| `notebooks/CosmosDB_to_Delta_Ingestion.ipynb` | Medallion pipeline: connect → explore → bronze → silver → gold, with validation and reconciliation at each layer boundary |
| `dashboard/Cosmos DB Analytics Dashboard.lvdash.json` | AI/BI dashboard over the silver and gold tables |
| `requirements.txt` | Python dependency (`azure-cosmos`) |

## Medallion layers

| Layer | Tables | Purpose |
| --- | --- | --- |
| Bronze | `cosmos_data.bronze.{customers, orders, payments}` | Raw documents verbatim (Cosmos system columns included) plus `source_database`, `source_container`, `ingested_at` |
| Silver | `cosmos_data.silver.{customers, orders, order_items, payments}` | Flattened, typed and standardized — nested maps expanded, ISO-8601 dates parsed, `orderid`/`order_id` coalesced, order items exploded into their own table |
| Gold | `cosmos_data.gold.{customer_360, order_reconciliation, payment_funnel}` | Business aggregates and per-order reconciliation |

## Pipeline stages

1. **Connect** — authenticates to Cosmos DB using credentials read from the Databricks
   secret scope `cosmosdb` (`cosmos_uri`, `cosmos_key`) — no plaintext secrets in code.
2. **Explore & source validation** — lists databases/containers, samples raw documents,
   and proves the two source problems (payments key-name inconsistency, `Products`
   container duplicate) before anything is landed.
3. **Bronze** — lands every document as-is; **validated** by cross-checking each table's
   row count against an independent Cosmos SDK count.
4. **Silver** — flatten, type and standardize; **validated** for completeness against
   Bronze, business-key uniqueness, and referential integrity.
5. **Gold** — Customer 360, order reconciliation (items − discount = total_amount) and
   payment funnel; **reconciled** against Silver (zero mismatch, funnel totals tie back,
   unpaid orders reported).

## What the dashboard shows

- KPI counters: collected revenue (₹163,000), pending (₹29,000), refunded (₹16,500), 5 orders
- Collected revenue by customer; payment amount by status
- Gross revenue by product; order value by delivery status; payment volume by gateway
- Customer 360 table (spend, collections, loyalty points per customer)

## Setup

1. **Secrets**
   ```bash
   databricks secrets create-scope cosmosdb
   databricks secrets put-secret cosmosdb cosmos_uri --string-value <COSMOS-URI>
   databricks secrets put-secret cosmosdb cosmos_key --string-value <COSMOS-KEY>
   ```
2. **Notebook** — run top-to-bottom on serverless compute. The first cell installs
   `azure-cosmos` and restarts Python (`dbutils.library.restartPython()`); the bronze
   cell creates the `bronze`, `silver` and `gold` schemas in `cosmos_data`.
3. **Dashboard** — import `dashboard/Cosmos DB Analytics Dashboard.lvdash.json` via
   Dashboards → *Import dashboard from file*, or open it from the workspace.

## Data-quality notes

- The `Products` container duplicates payments documents — excluded from every layer.
- Payments had inconsistent field naming (`order_id` vs `orderid`) — coalesced in Silver.
- Order `ORD005` is delivered but unpaid (flagged by the Gold reconciliation).
