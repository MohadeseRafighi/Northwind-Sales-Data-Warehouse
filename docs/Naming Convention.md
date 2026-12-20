# Naming Conventions

## 1. Introduction

This document defines the naming conventions used in the Northwind Data Warehouse project.

The purpose of these conventions is to maintain consistency, readability, and maintainability across database objects, tables, columns, keys, and stored procedures.

## 2. Database Naming

Database names use descriptive PascalCase or lowercase naming, depending on their role in the project.

| Database | Purpose |
|---|---|
| `Northwind` | Operational source database |
| `stage_dw` | Staging database |
| `dds` | Data Warehouse database |

## 3. Schema Naming

Schemas are used to logically organize database objects.

| Schema | Purpose |
|---|---|
| `dbo` | Default schema and date dimension |
| `stage` | Staging tables and ETL-related objects |
| `sale` | Sales-related dimensions and fact tables |

## 4. Table Naming

Table names use lowercase words separated by underscores (snake_case).

### Staging Tables

Staging tables use the `northwind_` prefix to identify their source.

Examples:

- `northwind_customers`
- `northwind_orders`
- `northwind_products`
- `northwind_order_details`

### Dimension Tables

Dimension tables use the `dim_` prefix.

Examples:

- `dim_customer`
- `dim_employee`
- `dim_supplier`
- `dim_product`
- `dim_shipper`
- `dim_geography`
- `dim_date`

### Fact Tables

Fact tables use the `fact_` prefix.

Example:

- `fact_order`

## 5. Column Naming

Column names use lowercase snake_case.

Examples:

- `customer_id`
- `product_id`
- `order_date`
- `unit_price`
- `quantity`
- `discount_rate`
- `gross_amount`
- `net_amount`

Technical columns use descriptive names that indicate their purpose.

Example:

- `dwh_inserted_at`

## 6. Key Naming

Surrogate keys use the `_key` suffix.

Examples:

- `customer_key`
- `employee_key`
- `supplier_key`
- `product_key`
- `shipper_key`
- `geography_key`

Date dimension references use descriptive role-based names:

- `order_date_key`
- `required_date_key`
- `shipped_date_key`

Business or source-system identifiers retain their original meaning and use the `_id` suffix where applicable.

## 7. Stored Procedure Naming

Stored procedures use descriptive names that indicate their operation and target data.

Examples:

- `usp_load_stg_northwind_full`
- `usp_load_dim_northwind`
- `usp_load_fact_order_full`

The `usp_` prefix identifies user-defined stored procedures, while `load` indicates a data-loading operation.

## 8. ETL and Technical Object Naming

ETL-related objects use descriptive names.

Examples:

- `etlrun_log`
- `dwh_inserted_at`

Names should clearly communicate the purpose of each object.

## 9. General Naming Guidelines

The following principles are applied throughout the project:

- Use meaningful and descriptive names.
- Prefer lowercase snake_case for table and column names.
- Use consistent prefixes for dimension and fact tables.
- Use `_key` for warehouse surrogate keys.
- Use `_id` for business or source identifiers.
- Avoid unnecessary abbreviations.
- Maintain consistent naming across related database objects.

## 10. Summary

These naming conventions provide a consistent structure for the Northwind Data Warehouse and improve the readability, maintainability, and organization of its SQL implementation.
