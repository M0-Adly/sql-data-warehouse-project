# Sales Data Warehouse | SQL Server

I use this warehouse to bring CRM sales records and ERP reference data into one SQL Server database. The challenge is matching records across the two systems. A CRM product key, for example, contains both a category code and the product number used on sales orders. I split those values in Silver so each can join to the right source.

[Setup](#run-the-warehouse) · [Data model](#gold-data-model) · [Quality checks](#quality-checks) · [Data catalog](https://github.com/M0-Adly/sql-data-warehouse-project/blob/main/docs/data_catalog.md)

## Architecture

I keep ingestion, cleanup and modeling in separate schemas so I can trace a sales line back to its source when a quality check fails.

[![Data Architecture](docs/data_architecture.png)](https://github.com/M0-Adly/sql-data-warehouse-project/blob/main/docs/data_architecture.png)

| Layer | How it works |
| --- | --- |
| [Bronze](https://github.com/M0-Adly/sql-data-warehouse-project/tree/main/scripts/bronze) | Loads the six source CSVs with SQL Server `BULK INSERT`. Each file maps to one table. |
| [Silver](https://github.com/M0-Adly/sql-data-warehouse-project/tree/main/scripts/silver) | Keeps the latest customer record per non-null ID, standardizes codes, converts dates and recalculates inconsistent sales amounts from quantity and price. |
| [Gold](https://github.com/M0-Adly/sql-data-warehouse-project/tree/main/scripts/gold) | Combines the cleaned records into three views that form a star schema. |

The pipeline uses full refreshes. Each load replaces the previous Bronze and Silver contents. Gold reflects the latest load and does not preserve snapshots of earlier runs.

## Gold data model

| View | Grain | Key fields and purpose |
| --- | --- | --- |
| `gold.dim_customers` | One row per customer | Combines CRM customer details with ERP country and birthdate. CRM gender takes precedence when available. |
| `gold.dim_products` | One row per current product | Keeps products with no end date and adds ERP category, subcategory and maintenance information. |
| `gold.fact_sales` | One row per sales order line | Links customer and product keys to order, shipping and due dates, quantity, price and sales amount. |

An order can contain several products, so `order_number` can repeat. I use `COUNT(DISTINCT order_number)` to count orders and `COUNT(*)` to count lines. The dimension views generate keys with `ROW_NUMBER()`, so those keys can change after a refresh.

## Run the warehouse

Use SQL Server and a client that supports `GO` batch separators, such as SQL Server Management Studio. The setup account needs permission to create the database, schemas and objects and to perform bulk imports.

> [!WARNING]
> [init_database.sql](https://github.com/M0-Adly/sql-data-warehouse-project/blob/main/scripts/init_database.sql) disconnects active users and drops any existing `DataWarehouse` database before recreating it. Use a disposable development instance.

1. Make the [CRM](https://github.com/M0-Adly/sql-data-warehouse-project/tree/main/datasets/source_crm) and [ERP](https://github.com/M0-Adly/sql-data-warehouse-project/tree/main/datasets/source_erp) folders readable by the SQL Server service account. In a local copy of [proc_load_bronze.sql](https://github.com/M0-Adly/sql-data-warehouse-project/blob/main/scripts/bronze/proc_load_bronze.sql), replace the six Windows paths with paths on the database server. Match filename case on Linux.
2. Run [init_database.sql](https://github.com/M0-Adly/sql-data-warehouse-project/blob/main/scripts/init_database.sql). Select `DataWarehouse` for all remaining scripts.
3. Run [ddl_bronze.sql](https://github.com/M0-Adly/sql-data-warehouse-project/blob/main/scripts/bronze/ddl_bronze.sql), then the local copy of `proc_load_bronze.sql`.
4. Run [ddl_silver.sql](https://github.com/M0-Adly/sql-data-warehouse-project/blob/main/scripts/silver/ddl_silver.sql), then [proc_load_silver.sql](https://github.com/M0-Adly/sql-data-warehouse-project/blob/main/scripts/silver/proc_load_silver.sql).
5. Execute the load commands below. Check the messages from each procedure for errors before continuing.
6. Run [ddl_gold.sql](https://github.com/M0-Adly/sql-data-warehouse-project/blob/main/scripts/gold/ddl_gold.sql) to create the dimension and fact views.

```sql
USE DataWarehouse;
GO
EXEC bronze.load_bronze;
GO
EXEC silver.load_silver;
GO
```

For subsequent refreshes with the same file paths and schema, rerun the two procedures in order. The Gold views read directly from Silver.

## Quality checks

I check the cleaned tables first, then verify the joins in the final model.

- [Silver checks](https://github.com/M0-Adly/sql-data-warehouse-project/blob/main/tests/quality_checks_silver.sql) cover duplicate IDs, whitespace, invalid dates and inconsistent sales calculations. Review the distinct-value queries separately from checks expecting zero rows.
- [Gold checks](https://github.com/M0-Adly/sql-data-warehouse-project/blob/main/tests/quality_checks_gold.sql) look for duplicate dimension keys and sales lines without a matching customer or product. All three queries should return zero rows.

The bundled CRM sales file contains **60,398 order lines**. This reconciliation query helps locate missing rows or joins that multiply records. With the supplied files, all three counts should match.

```sql
SELECT 'Bronze' AS layer, COUNT(*) AS sales_lines FROM bronze.crm_sales_details
UNION ALL
SELECT 'Silver', COUNT(*) FROM silver.crm_sales_details
UNION ALL
SELECT 'Gold', COUNT(*) FROM gold.fact_sales;
```

## Repository guide

| Directory | Contents |
| --- | --- |
| [datasets/](https://github.com/M0-Adly/sql-data-warehouse-project/tree/main/datasets) | Source CSV files grouped by CRM and ERP |
| [scripts/](https://github.com/M0-Adly/sql-data-warehouse-project/tree/main/scripts) | Database initialization, table definitions, load procedures and views |
| [tests/](https://github.com/M0-Adly/sql-data-warehouse-project/tree/main/tests) | SQL quality checks for Silver and Gold |
| [docs/](https://github.com/M0-Adly/sql-data-warehouse-project/tree/main/docs) | Architecture, data flow, integration diagrams, [field definitions](https://github.com/M0-Adly/sql-data-warehouse-project/blob/main/docs/data_catalog.md) and [naming conventions](https://github.com/M0-Adly/sql-data-warehouse-project/blob/main/docs/naming_conventions.md) |
