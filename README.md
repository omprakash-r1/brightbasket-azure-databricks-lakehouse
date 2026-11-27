# BrightBasket Lakehouse — Medallion Architecture on Azure Databricks

An end-to-end **Bronze, Silver, and Gold** lakehouse built on **Azure Databricks** (Unity Catalog), **ADLS Gen2**, **Lakeflow Spark Declarative Pipelines (CDC)**, **Lakeflow Jobs**, and **Power BI Desktop** for **BrightBasket**, a US online retailer operating across Web, Mobile App, and Marketplace channels, three warehouses (`DFW1`, `RNO1`, `ATL2`), and five carriers.

## Target Architecture

![BrightBasket Architecture Diagram](architecture_diagram.png)

- **Storage & Unity Catalog Governance:** Provisioned ADLS Gen2 account `stbbomv4c1dl` (`landing`, `external`, `managed` containers) in resource group `rg-brightbasket-omv4c1` with lifecycle management rules, governed via Unity Catalog storage credential `bb_omv4c1_adls_cred` (Access Connector `dbac-brightbasket-omv4c1`), external locations (`bb_omv4c1_landing`, `bb_omv4c1_external`, `bb_omv4c1_managed`), and catalog `bb_omv4c1` (`bronze`, `silver`, `gold`).
- **Bronze Ingestion:** Implemented batch, streaming, and reference ingestion (`customers`, `products`, `carriers`, `orders`, `shipments_cdc`) using `read_files`, CTAS, `COPY INTO`, Auto Loader, and Lakeflow streaming tables while preserving `source_file` and `ingested_at` lineage metadata.
- **Silver Transformations & CDC:** Built cleansed, deduplicated, and quarantined entities (`customers`, `products`, `carriers`, `orders`, `order_items`, `orders_quarantine`) using PySpark window and array functions, `MERGE` upserts, Change Data Feed (CDF), `CHECK` constraints, and SCD Type 1 / Type 2 shipment CDC logic (`shipments_cdc_clean`, `shipments`, `shipments_history`).
- **Gold Layer & Reporting:** Modeled `dim_customer`, `dim_product`, `fact_sales`, `daily_sales_summary`, `order_status_transitions`, and `carrier_delivery_kpis` for built-in notebook visualizations and a two-page Power BI report (`BrightBasket_omv4c1.pbix` — **Sales Overview** and **Delivery Performance**).
- **End-to-End Orchestration:** Automated multi-day data drops and refreshes via Lakeflow Job `bb_omv4c1_daily_medallion` on cluster `bb-omv4c1-dev` and Lakeflow pipeline `bb_omv4c1_shipments_pipeline`.

## Engineering Practices

- **Secrets Safety:** Credentials are stored in secret scope `bb-omv4c1-secrets` and read at runtime, with no keys, SAS tokens, client secrets, or credentials in notebooks or outputs.
- **Idempotency & Reruns:** Ingestion steps, Auto Loader checkpoints, `MERGE` upserts, and orchestration tasks are safe to rerun across initial, day-2, and day-3 drops without duplicating records.
- **Delta Lake Operations:** Implemented version history inspection, time travel, `RESTORE`, Change Data Feed consumption, `OPTIMIZE` / `ZORDER BY`, and `VACUUM`.

## Repository Contents

This repository contains the project notebooks, pipeline source, architecture diagram, and supporting files for `bb_omv4c1`.
