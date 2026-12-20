# Northwind Data Warehouse
### SQL Server Data Warehouse Implementation for Sales Analytics

**Microsoft SQL Server • T-SQL • Star Schema • ETL • Dimension & Fact Modeling**

---

## 📌 Overview

This repository contains the design and implementation of a Sales Data Warehouse based on the **Northwind sample database** using Microsoft SQL Server.

The main purpose of this project is to transform operational data into a structured analytical environment that supports sales analysis and business intelligence reporting.

The project follows a multi-layer Data Warehouse architecture consisting of:

- Source Database
- Staging Layer
- Dimension Tables
- Fact Table
- Date Dimension

The implementation includes database and table creation, data extraction, staging, data cleaning, transformation, surrogate key generation, and loading data into dimension and fact tables.

The final Data Warehouse is designed to provide a consistent structure for analytical queries and future BI reporting.

---

## 🗂️ Repository Structure

The repository is organized into three main folders: `Dataset`, `Scripts`, and `docs`.

```text
Northwind-Data-Warehouse/
│
├── Dataset/
│   └── Northwind.sql
│
├── Scripts/
│   ├── stage_CreateTables.sql
│   ├── stage_InsertIntoStage.sql
│   ├── stage_SP_loadStage.sql
│   ├── dds_Northwind_Sale_CreateTables.sql
│   ├── dds_sale.usp_load_dim_northwind.sql
│   ├── dim_date.sql
│   └── sale.usp_load_fact_order_full.sql
│
├── docs/
│   ├── Data Catalog.md
│   └── Naming Convention.md
│
└── README.md
```

### Folder Description

| Folder / File | Description |
|---|---|
| `Dataset/` | Contains the Northwind source database script. |
| `Scripts/` | Contains SQL scripts for database creation, staging, dimensions, date dimension, and fact loading. |
| `docs/` | Contains project documentation and database naming standards. |
| `README.md` | Provides an overview of the project, architecture, and execution instructions. |

---

## 🏗️ Data Warehouse Architecture

The project follows a layered architecture to separate source data, data preparation, and analytical structures.

### Overall Data Flow

```text
       Northwind Source Database
                  |
                  |
                  v
       Staging Database
            (stage_dw)
                  |
                  |
                  v
       Data Warehouse Database
               (dds)
                  |
          +-------+-------+
          |               |
          v               v
    Dimension Tables   Fact Table
          |               |
          +-------+-------+
                  |
                  v
          Sales Analytics
```

### 1. Source Layer

The Northwind sample database is used as the original operational data source.

It contains business entities and transactional data such as:

- Customers
- Employees
- Products
- Suppliers
- Categories
- Orders
- Order Details
- Shippers

### 2. Staging Layer

The staging layer is implemented in the `stage_dw` database under the `stage` schema.

Its primary responsibility is to receive and temporarily store data extracted from the source database before further transformation.

Staging tables include:

- `northwind_categories`
- `northwind_customers`
- `northwind_employees`
- `northwind_suppliers`
- `northwind_products`
- `northwind_shippers`
- `northwind_orders`
- `northwind_order_details`

A technical column named `dwh_inserted_at` is used to record the insertion timestamp of staging records.

### 3. Data Warehouse Layer

The analytical database is implemented in the `dds` database.

It contains dimension tables, a fact table, and a separate date dimension.

The warehouse is designed around a dimensional model to simplify analytical queries.

---

## 🧱 Database Design

### Database Overview

| Database | Schema | Responsibility |
|---|---|---|
| `Northwind` | dbo | Original operational source database |
| `stage_dw` | stage | Staging and temporary data storage |
| `dds` | sale | Sales dimensions and fact table |
| `dds` | dbo | Date dimension |

### Dimension Tables

The Data Warehouse contains the following dimension tables:

| Dimension Table | Description |
|---|---|
| `dim_customer` | Stores customer-related descriptive information. |
| `dim_employee` | Stores employee information associated with business operations. |
| `dim_supplier` | Contains supplier-related attributes. |
| `dim_product` | Stores product information, including category-related attributes. |
| `dim_shipper` | Contains shipping company information. |
| `dim_geography` | Stores geographical information used for analytical purposes. |
| `dim_date` | Provides calendar attributes for time-based analysis. |

### Fact Table

**`sale.fact_order`**

The central fact table stores sales transaction details derived from the Northwind orders and order details data.

It connects transactional records to their related dimensions through surrogate keys.

### Fact Table Grain

The grain of `fact_order` is:

**One record per order and product combination.**

In other words, each row represents a product line within an order.

### Measures

The fact table includes the following measures:

| Measure | Description |
|---|---|
| `unit_price` | Unit selling price of a product. |
| `quantity` | Number of units sold. |
| `discount_rate` | Discount rate applied to the product line. |
| `gross_amount` | Sales amount before discount. |
| `discount_amount` | Discount value. |
| `net_amount` | Sales amount after discount. |
| `freight_amount` | Freight amount associated with the order. |

### Sales Calculations

The main financial calculations are:

```sql
Gross Amount = Unit Price * Quantity

Discount Amount = Gross Amount * Discount Rate

Net Amount = Gross Amount - Discount Amount
```

---

## ⭐ Dimensional Modeling

The project uses a dimensional modeling approach based on dimension and fact tables.

### Key Design Decisions

**1. Star Schema**

The analytical model is centered around the `fact_order` table, which connects to descriptive dimension tables.

**2. Surrogate Keys**

Dimension tables use warehouse-generated surrogate keys to establish relationships between dimensions and facts.

Examples include:

- `customer_key`
- `employee_key`
- `supplier_key`
- `product_key`
- `shipper_key`
- `geography_key`

**3. Denormalized Product Dimension**

Product category attributes are included directly in `dim_product` rather than being maintained in a separate category dimension.

This design reduces the number of joins required for common product analyses.

**4. Date Dimension**

The date dimension is maintained separately in `dds.dbo.dim_date`.

It contains both Gregorian and Persian calendar attributes, supporting different calendar-based reporting requirements.

**5. Unknown Members**

Unknown member records are used in dimension tables to provide a default reference when a matching dimension record cannot be resolved.

---

## 🔧 ETL Process

The ETL implementation is developed using SQL scripts and stored procedures.

The main workflow consists of three stages.

### Step 1: Staging Data Load

The source data is extracted from Northwind and loaded into the staging database.

Main scripts:

- `stage_CreateTables.sql`
- `stage_InsertIntoStage.sql`
- `stage_SP_loadStage.sql`

The staging stored procedure supports full data loading and includes execution logging and error handling.

### Step 2: Dimension Loading

Source data is cleaned and transformed before being loaded into the dimension tables.

Main script:

`dds_sale.usp_load_dim_northwind.sql`

The transformation process includes:

- Handling NULL and empty values.
- Removing unnecessary spaces using `LTRIM` and `RTRIM`.
- Standardizing text values.
- Generating surrogate keys.
- Removing duplicate records using `ROW_NUMBER()`.
- Loading dimension records using `MERGE`.

The dimension loading logic follows a **Type 1 update approach (SCD Type 1)**, meaning that updated attribute values replace existing values without maintaining historical versions.

### Step 3: Date Dimension Loading

The date dimension is created and populated using:

`dim_date.sql`

This table provides calendar information in both Gregorian and Persian formats.

### Step 4: Fact Table Loading

The fact table is populated using:

`sale.usp_load_fact_order_full.sql`

The fact loading process includes:

- Extracting order and order-detail records.
- Preparing and cleaning transactional data.
- Resolving dimension surrogate keys.
- Retrieving the appropriate date keys.
- Calculating sales measures.
- Loading the final records into `fact_order`.

---

## 🔄 ETL Loading Strategy

The current implementation uses a **Full Load** approach.

This means that the target staging or analytical tables are refreshed through full data loading rather than processing only newly inserted or modified records.

The current implementation does not include an incremental loading or CDC mechanism.

---

## 📅 Date Dimension

The date dimension is implemented as a separate table:

`dds.dbo.dim_date`

One of its main characteristics is supporting both Gregorian and Persian calendar attributes.

The fact table uses three date references:

- `order_date_key`
- `required_date_key`
- `shipped_date_key`

These keys support different types of date-based analysis, such as:

- Sales by order date.
- Analysis by required delivery date.
- Analysis by actual shipping date.

---

## 📊 Analytical Use Cases

The Data Warehouse structure can support different sales analysis scenarios, including:

| Analysis Area | Example |
|---|---|
| Sales Performance | Total gross and net sales |
| Product Analysis | Quantity sold by product |
| Customer Analysis | Sales by customer |
| Employee Analysis | Sales associated with employees |
| Supplier Analysis | Product and supplier analysis |
| Shipping Analysis | Freight and shipping analysis |
| Time Analysis | Sales by year, month, and date |
| Discount Analysis | Total discount and discount rate analysis |

### Example KPI Calculations

| KPI | Calculation |
|---|---|
| Gross Sales | `SUM(gross_amount)` |
| Net Sales | `SUM(net_amount)` |
| Total Discount | `SUM(discount_amount)` |
| Total Quantity Sold | `SUM(quantity)` |
| Order Count | `COUNT(DISTINCT order_id)` |

**Note:** Freight is stored at the order level in the source system, while the fact table grain is at the order-product level. Therefore, freight aggregation should be handled carefully to avoid double counting.

---

## 🧰 Technologies and Tools

| Technology | Purpose |
|---|---|
| Microsoft SQL Server | Database platform |
| T-SQL | Data definition, transformation, and loading |
| SQL Server Management Studio (SSMS) | Database development and execution |
| Stored Procedures | Reusable ETL operations |
| Markdown | Project documentation |
| GitHub | Source code management and project documentation |

---

## 🚀 Getting Started

### Prerequisites

Before running the project, make sure you have:

- Microsoft SQL Server installed.
- SQL Server Management Studio (SSMS).
- Permission to create databases, tables, schemas, and stored procedures.
- The Northwind source database script.

### Execution Steps

Follow the steps below to execute the project.

**1. Create the Source Database**

Run the script located in:

`Dataset/Northwind.sql`

This creates the Northwind source database.

**2. Create Staging Tables**

Execute:

`Scripts/stage_CreateTables.sql`

This creates the staging database and its tables.

**3. Load Data into Staging**

You can use the staging stored procedure approach:

- Execute `stage_SP_loadStage.sql` to create the procedure.
- Execute the procedure to load the source data into staging.

Alternatively, `stage_InsertIntoStage.sql` provides a direct data-loading script.

Use one loading approach for a given run to avoid unintentionally duplicating data.

**4. Create Data Warehouse Tables**

Execute:

`Scripts/dds_Northwind_Sale_CreateTables.sql`

This creates the Data Warehouse database structures, including dimension and fact tables.

**5. Create and Populate the Date Dimension**

Execute:

`Scripts/dim_date.sql`

**6. Create and Execute Dimension Loading Procedure**

Execute:

`Scripts/dds_sale.usp_load_dim_northwind.sql`

Then run the dimension loading procedure.

**7. Create and Execute Fact Loading Procedure**

Execute:

`Scripts/sale.usp_load_fact_order_full.sql`

Then run the fact loading procedure.

**8. Verify the Loaded Data**

Check the dimension and fact tables to ensure that the loading process has completed successfully.

---

## 📖 Project Documentation

Additional documentation is available in the `docs/` directory.

| Document | Description |
|---|---|
| `Data Catalog.md` | Describes database objects, tables, data elements, and their purposes. |
| `Naming Convention.md` | Defines the naming standards used throughout the project. |

---

## ⚠️ Implementation Notes

- The current ETL implementation follows a full-load strategy.
- Dimension loading uses Type 1 update logic.
- Product category attributes are maintained within `dim_product`.
- The date dimension includes Gregorian and Persian calendar information.
- The fact table stores order-product-level records.
- Freight aggregation requires attention because freight originates at the order level.
- Geography key mapping should be verified across the relevant dimension tables before relying on geographical analysis.

---

## 🔮 Future Improvements

Potential extensions to the current project include:

- Implementing incremental data loading.
- Adding Slowly Changing Dimension Type 2 to maintain historical changes.
- Improving data quality and validation procedures.
- Enhancing ETL monitoring and logging.
- Creating analytical views for reporting.
- Connecting the Data Warehouse to Power BI.
- Optimizing ETL performance for larger datasets.

---

## 👤 Project Information

**Project Name:** Northwind Data Warehouse

**Domain:** Sales Analytics

**Database Platform:** Microsoft SQL Server

**Programming Language:** T-SQL

**Architecture:** Staging and Dimensional Data Warehouse

**Modeling Approach:** Star Schema

**ETL Strategy:** Full Load

---

*This project was developed for educational and practical purposes to demonstrate the design and implementation of a SQL Server-based Data Warehouse using the Northwind sample database.*
