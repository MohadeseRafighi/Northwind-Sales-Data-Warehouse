# Data Catalog

## 1. Introduction

This document describes the structure and purpose of the database objects implemented in the Northwind Data Warehouse project.

It provides an overview of the source database, staging tables, dimension tables, fact table, and their roles within the analytical environment.

The Data Warehouse is implemented in Microsoft SQL Server using a layered architecture.

## 2. Database Overview

| Database | Schema | Description |
|---|---|---|
| `Northwind` | `dbo` | Original operational database and source of transactional data. |
| `stage_dw` | `stage` | Temporary storage for extracted source data. |
| `dds` | `sale` | Analytical dimensions and sales fact table. |
| `dds` | `dbo` | Calendar and date-related information. |

## 3. Source Database

The Northwind database is the original transactional data source.

| Source Table | Description |
|---|---|
| `Categories` | Stores product category information. |
| `Customers` | Contains customer information. |
| `Employees` | Stores employee information. |
| `Suppliers` | Contains supplier information. |
| `Products` | Stores product details. |
| `Shippers` | Contains shipping company information. |
| `Orders` | Stores order header information. |
| `Order Details` | Contains individual product lines within orders. |

## 4. Staging Layer

**Database:** `stage_dw`

**Schema:** `stage`

The staging layer stores extracted source data before transformation and loading into the Data Warehouse.

| Table | Description |
|---|---|
| `northwind_categories` | Staging records for product categories. |
| `northwind_customers` | Staging records for customers. |
| `northwind_employees` | Staging records for employees. |
| `northwind_suppliers` | Staging records for suppliers. |
| `northwind_products` | Staging records for products. |
| `northwind_shippers` | Staging records for shippers. |
| `northwind_orders` | Staging records for order headers. |
| `northwind_order_details` | Staging records for order line items. |
| `etlrun_log` | Stores ETL execution information. |

### Technical Columns

| Column | Description |
|---|---|
| `dwh_inserted_at` | Records the insertion timestamp of staging records. |

## 5. Data Warehouse Dimensions

**Database:** `dds`

Dimension tables contain descriptive attributes used to analyze sales transactions.

| Table | Schema | Description |
|---|---|---|
| `dim_customer` | `sale` | Stores customer attributes. |
| `dim_employee` | `sale` | Stores employee attributes. |
| `dim_supplier` | `sale` | Stores supplier attributes. |
| `dim_product` | `sale` | Stores product attributes and category-related information. |
| `dim_shipper` | `sale` | Stores shipping company attributes. |
| `dim_geography` | `sale` | Stores geographical attributes for analytical analysis. |
| `dim_date` | `dbo` | Stores calendar attributes in Gregorian and Persian formats. |

### Dimension Key Convention

Dimension tables use warehouse-generated surrogate keys.

Examples:

| Key | Related Dimension |
|---|---|
| `customer_key` | `dim_customer` |
| `employee_key` | `dim_employee` |
| `supplier_key` | `dim_supplier` |
| `product_key` | `dim_product` |
| `shipper_key` | `dim_shipper` |
| `geography_key` | `dim_geography` |
| `date_key` | `dim_date` |

## 6. Fact Table

**Table:** `dds.sale.fact_order`

The fact table stores sales transaction records at the order-product level.

### Fact Table Grain

One row represents one product within one order.

### Measures

| Column | Description |
|---|---|
| `unit_price` | Unit selling price of the product. |
| `quantity` | Number of units sold. |
| `discount_rate` | Discount rate applied to the product line. |
| `gross_amount` | Sales amount before discount. |
| `discount_amount` | Discount value. |
| `net_amount` | Sales amount after discount. |
| `freight_amount` | Freight amount associated with the order. |

### Foreign Key References

The fact table uses dimensional keys to connect transactional data to descriptive dimensions.

Examples include:

- `customer_key`
- `employee_key`
- `supplier_key`
- `product_key`
- `shipper_key`
- `geography_key`
- `order_date_key`
- `required_date_key`
- `shipped_date_key`

## 7. Date Dimension

**Table:** `dds.dbo.dim_date`

The date dimension provides calendar attributes for time-based analysis.

It supports both Gregorian and Persian calendar information.

### Date Roles in the Fact Table

| Date Key | Description |
|---|---|
| `order_date_key` | References the order date. |
| `required_date_key` | References the required delivery date. |
| `shipped_date_key` | References the actual shipping date. |

These date references enable analysis of sales and shipping activities across different calendar periods.

## 8. Relationships and Dimensional Model

The Data Warehouse uses a Star Schema approach.

The `fact_order` table is the central transactional table and connects to the relevant dimension tables through surrogate keys.

The main relationships support:

- Customer-based sales analysis.
- Employee-based sales analysis.
- Product and supplier analysis.
- Shipping analysis.
- Geographical analysis.
- Time-based sales analysis.

## 9. Data Transformation and Loading

The ETL process prepares source data before loading it into the analytical model.

Key transformation operations include:

- Handling NULL and empty values.
- Trimming unnecessary spaces.
- Standardizing text values.
- Removing duplicate records.
- Generating surrogate keys.
- Resolving dimension references.
- Calculating sales measures.
- Loading data into dimension and fact tables.

Dimension updates follow a Type 1 approach (SCD Type 1).

The current ETL strategy uses Full Load processing.

## 10. Important Data Considerations

- Product category attributes are maintained within `dim_product`.
- The date dimension supports Gregorian and Persian calendar analysis.
- Unknown dimension members provide default references for unresolved records.
- The fact table grain is one row per order-product combination.
- Freight originates at the order level and requires careful aggregation to avoid double counting.

## 11. Documentation Scope

This Data Catalog provides a logical description of the database structure and the purpose of its main objects.

For a complete physical catalog, column-level data types, nullability, primary keys, foreign keys, and default constraints should be documented directly from the final SQL table definitions.
