# Cosmos DB → Delta Lake Ingestion & Analytics

An end-to-end Databricks project that ingests data from **Azure Cosmos DB (NoSQL API)**,
transforms it with **PySpark** into curated **Delta Lake** tables in Unity Catalog, and
visualizes it with an **AI/BI dashboard**.

## Contents

| Path | Description |
| --- | --- |
| `notebooks/CosmosDB_to_Delta_Ingestion.ipynb` | Full pipeline: connect → explore → flatten → load → verify → analyze |
| `dashboard/Cosmos DB Analytics Dashboard.lvdash.json` | AI/BI dashboard over the curated tables |
| `requirements.txt` | Python dependency (`azure-cosmos`) |

## What the notebook does

1. **Connect** — authenticates to Cosmos DB using credentials read from the Databricks
   secret scope `cosmosdb` (`cosmos_uri`, `cosmos_key`) — no plaintext secrets in code.
2. **Explore** — lists databases/containers, samples documents, infers schemas.
3. **Flatten** — explodes nested arrays/maps (order items, locations, transaction details)
   with native Spark expressions; casts types; derives `cosmos_last_modified_at` from
   Cosmos `_ts` metadata; normalizes field-name inconsistencies in payments.
4. **Load** — writes `cosmos_data.default.customers`, `orders`, `order_items`, `payments`
   as Delta tables with comments.
5. **Verify** — count reconciliation against Cosmos SDK counts, orphan checks, and
   items − discount = total_amount math validation on every order.
6. **Analyze** — Customer 360 (gross/collected/pending/refunded), order reconciliation,
   payment funnel.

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
   `azure-cosmos` and restarts Python (`dbutils.library.restartPython()`).
3. **Dashboard** — import `dashboard/Cosmos DB Analytics Dashboard.lvdash.json` via
   Dashboards → *Import dashboard from file*, or open it from the workspace.

## Data-quality notes

- The `Products` container duplicates payments documents — excluded from the product model.
- Payments had inconsistent field naming (`order_id` vs `orderid`) — normalized on load.
- Order `ORD005` is delivered but unpaid (flagged by the reconciliation section).
