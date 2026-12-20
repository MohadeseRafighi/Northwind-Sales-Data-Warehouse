# Northwind Data Warehouse

### SQL Server Data Warehouse Implementation for Sales Analytics

**Microsoft SQL Server | T-SQL | ETL | Star Schema | Dimensional Modeling**

---

## 📌 1. Project Overview

This project presents the design and implementation of a Sales Data Warehouse using Microsoft SQL Server and the Northwind sample database.

The primary objective is to transform operational transactional data into a structured analytical environment that supports business intelligence, sales analysis, and reporting.

The solution follows a layered Data Warehouse architecture, consisting of:

- **Source Database:** Original Northwind operational database.
- **Staging Layer:** Temporary storage and preparation of extracted source data.
- **Dimension Tables:** Descriptive data structures for analytical analysis.
- **Fact Table:** Central repository for sales transactions and numerical measures.
- **Date Dimension:** Calendar dimension supporting both Gregorian and Persian date attributes.

The implementation covers database development, data extraction, staging, data cleaning, transformation, surrogate key generation, and loading data into dimension and fact tables.

The final Data Warehouse provides a consistent dimensional structure for analytical queries and future integration with BI tools such as Microsoft Power BI.

---

## 🗂️ 2. Repository Structure

The repository is organized into three main directories: `Dataset`, `Scripts`, and `docs`.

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

| Directory / File | Description |
|---|---|
| `Dataset/` | Contains the Northwind source database SQL script. |
| `Scripts/` | Contains SQL scripts for database creation, staging, ETL, dimensions, date dimension, and fact loading. |
| `docs/` | Contains technical documentation, including the Data Catalog and Naming Convention. |
| `README.md` | Provides project information, architecture, database design, and execution instructions. |

---

## 🏗️ 3. Data Warehouse Architecture

The project follows a layered architecture that separates operational data, data preparation, and analytical structures.

### Overall Data Flow

```text
       Northwind Source Database
                  |
                  v
          Staging Database
              (stage_dw)
                  |
                  v
        Data Transformation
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

### 3.1 Source Layer

The Northwind sample database serves as the original operational data source.

It contains transactional and business-related entities, including:

- Customers
- Employees
- Products
- Suppliers
- Categories
- Orders
- Order Details
- Shippers

### 3.2 Staging Layer

The staging layer is implemented in the `stage_dw` database under the `stage` schema.

Its primary responsibility is to receive and temporarily store extracted source data before further transformation and loading into the Data Warehouse.

Staging tables include:

- `northwind_categories`
- `northwind_customers`
- `northwind_employees`
- `northwind_suppliers`
- `northwind_products`
- `northwind_shippers`
- `northwind_orders`
- `northwind_order_details`

A technical column named `dwh_inserted_at` records the insertion timestamp of staging records.

### 3.3 Data Warehouse Layer

The analytical database is implemented in the `dds` database.

It contains dimension tables, a central sales fact table, and a separate date dimension.

The warehouse uses dimensional modeling to organize descriptive attributes and transactional measures for analytical purposes.

---

## 🧱 4. Database Design

### 4.1 Database Overview

| Database | Schema | Responsibility |
|---|---|---|
| `Northwind` | `dbo` | Original operational source database |
| `stage_dw` | `stage` | Staging and temporary data storage |
| `dds` | `sale` | Sales dimensions and fact table |
| `dds` | `dbo` | Date dimension |

### 4.2 Dimension Tables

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

### 4.3 Fact Table

**Table:** `sale.fact_order`

The central fact table stores sales transaction details derived from the Northwind `Orders` and `Order Details` tables.

It connects transactional records to their corresponding dimensions through surrogate keys.

#### Fact Table Grain

The grain of `fact_order` is:

**One record per Order ID and Product ID combination.**

Each row represents an individual product line within an order.

#### Measures

| Measure | Description |
|---|---|
| `unit_price` | Unit selling price of a product. |
| `quantity` | Number of units sold. |
| `discount_rate` | Discount rate applied to the product line. |
| `gross_amount` | Sales amount before discount. |
| `discount_amount` | Discount value. |
| `net_amount` | Sales amount after discount. |
| `freight_amount` | Freight amount associated with the order. |

#### Sales Calculations

The main financial calculations are:

```text
Gross Amount = Unit Price * Quantity

Discount Amount = Gross Amount * Discount Rate

Net Amount = Gross Amount - Discount Amount
```

---

## ⭐ 5. Dimensional Modeling

The project uses dimensional modeling based on a Star Schema architecture, with the `fact_order` table at its center and descriptive dimension tables surrounding it.

### Key Design Decisions

**1. Star Schema**

The analytical model is centered around the `fact_order` table, which connects transactional measures to descriptive dimensions.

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

Product category attributes are maintained directly within `dim_product` rather than being stored in a separate category dimension.

This approach reduces the number of joins required for common product analyses.

**4. Date Dimension**

The date dimension is maintained separately in `dds.dbo.dim_date`.

It contains both Gregorian and Persian calendar attributes, supporting different calendar-based reporting requirements.

**5. Unknown Members**

Unknown member records are used in dimension tables to provide default references when matching dimension records cannot be resolved.

---

## 🔧 6. ETL Process

The ETL workflow is implemented using T-SQL scripts and stored procedures.

It consists of four main steps.

### Step 1: Staging Data Load

Source data is extracted from the Northwind database and loaded into the staging database.

Main scripts:

- `stage_CreateTables.sql`
- `stage_InsertIntoStage.sql`
- `stage_SP_loadStage.sql`

The staging stored procedure supports full data loading and includes execution logging and error handling.

### Step 2: Dimension Loading

Source data is cleaned and transformed before being loaded into the dimension tables.

**Main script:**

`dds_sale.usp_load_dim_northwind.sql`

The transformation process includes:

- Handling NULL and empty values.
- Removing unnecessary spaces using `LTRIM` and `RTRIM`.
- Standardizing text values.
- Generating surrogate keys.
- Removing duplicate records using `ROW_NUMBER()`.
- Loading dimension records using `MERGE`.

The dimension loading logic follows a **Slowly Changing Dimension Type 1 (SCD Type 1)** approach. Updated attribute values replace existing values without maintaining historical versions.

### Step 3: Date Dimension Loading

The date dimension is created and populated using:

`dim_date.sql`

This table provides calendar attributes in both Gregorian and Persian formats.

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

## 🔄 7. ETL Loading Strategy

The current implementation uses a **Full Load** approach.

This means that target staging or analytical tables are refreshed through full data loading rather than processing only newly inserted or modified records.

The current implementation does not include an incremental loading or Change Data Capture (CDC) mechanism.

---

## 📅 8. Date Dimension

The date dimension is implemented as a separate table:

`dds.dbo.dim_date`

One of its main characteristics is supporting both Gregorian and Persian calendar attributes.

The fact table uses three date references:

- `order_date_key`
- `required_date_key`
- `shipped_date_key`

These keys support different types of time-based analysis, including:

- Sales by order date.
- Analysis by required delivery date.
- Analysis by actual shipping date.

---

## 📊 9. Analytical Use Cases

The Data Warehouse supports several sales analysis scenarios.

| Analysis Area | Example |
|---|---|
| Sales Performance | Total gross and net sales |
| Product Analysis | Quantity sold by product |
| Customer Analysis | Sales by customer |
| Employee Analysis | Sales associated with employees |
| Supplier Analysis | Product and supplier analysis |
| Shipping Analysis | Freight and shipping analysis |
| Geography Analysis | Sales by geographical attributes |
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

**Important Note:** Freight is stored at the order level in the source system, while the fact table grain is at the order-product level. Therefore, freight aggregation should be handled carefully to avoid double counting.

---

## 🧰 10. Technologies and Tools

| Technology | Purpose |
|---|---|
| Microsoft SQL Server | Database platform |
| T-SQL | Data definition, transformation, and loading |
| SQL Server Management Studio (SSMS) | Database development and execution |
| Stored Procedures | Reusable ETL operations |
| Markdown | Project documentation |
| GitHub | Source code management and project documentation |

---

## 🚀 11. Getting Started

### Prerequisites

Before running the project, make sure you have:

- Microsoft SQL Server installed.
- SQL Server Management Studio (SSMS).
- Permission to create databases, tables, schemas, and stored procedures.
- The Northwind source database SQL script.

### Execution Steps

Follow the steps below to execute the project.

**1. Create the Source Database**

Run:

`Dataset/Northwind.sql`

This creates the Northwind source database.

**2. Create Staging Tables**

Execute:

`Scripts/stage_CreateTables.sql`

This creates the staging database and its tables.

**3. Load Data into Staging**

Execute:

`Scripts/stage_SP_loadStage.sql`

Create the staging stored procedure and execute it to load source data into staging.

Alternatively, `Scripts/stage_InsertIntoStage.sql` provides a direct data-loading script.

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

## 📖 12. Project Documentation

Additional technical documentation is available in the `docs/` directory.

| Document | Description |
|---|---|
| `Data Catalog.md` | Describes database objects, tables, data elements, and their purposes. |
| `Naming Convention.md` | Defines the naming standards used throughout the project. |

---

## ⚙️ 13. Implementation Notes

- The current ETL implementation follows a Full Load strategy.
- Dimension loading uses Type 1 update logic (SCD Type 1).
- Product category attributes are maintained within `dim_product`.
- The date dimension includes Gregorian and Persian calendar information.
- The fact table stores order-product-level records.
- Freight aggregation requires attention because freight originates at the order level.
- Surrogate keys are used to establish relationships between fact and dimension tables.

---

## 🔮 14. Future Improvements

Potential extensions to the current project include:

- Implementing incremental data loading.
- Adding Slowly Changing Dimension Type 2 (SCD Type 2) to maintain historical changes.
- Improving data quality and validation procedures.
- Enhancing ETL monitoring and logging.
- Creating analytical views for reporting.
- Connecting the Data Warehouse to Microsoft Power BI.
- Optimizing ETL performance for larger datasets.

---

## 👤 15. Project Information

| Attribute | Description |
|---|---|
| Project Name | Northwind Data Warehouse |
| Domain | Sales Analytics |
| Database Platform | Microsoft SQL Server |
| Programming Language | T-SQL |
| Architecture | Staging and Dimensional Data Warehouse |
| Modeling Approach | Star Schema |
| ETL Strategy | Full Load |
| Source Dataset | Northwind Sample Database |

This project was developed for educational and practical purposes to demonstrate the design and implementation of a SQL Server-based Data Warehouse using dimensional modeling and ETL techniques.
