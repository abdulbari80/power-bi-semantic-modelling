# Enterprise CRM Data Modelling — Power BI Portfolio Project

## 📌 Overview

This project demonstrates end-to-end **data modelling** for an enterprise-grade Business Intelligence solution using **Power BI**. Starting from a raw, relational **CRM dataset of 23 interconnected tables**, the project follows a structured workflow — data segregation, cleaning, transformation, schema design, relationship building, DAX measure creation, and row-level security (RLS) — to produce a scalable **semantic data model** capable of supporting multiple enterprise reports and dashboards (Sales, Marketing/Campaign, Inventory, and beyond).

The final model follows a **galaxy (fact-constellation) schema**, chosen because the dataset contains multiple fact tables (Sales, Campaign, Inventory) that share common dimensions (Product, Customer, Location, Date) but are never directly related to one another — only through their shared dimension tables. This mirrors how real enterprise data warehouses are structured and reflects industry best practice for scalable, multi-subject-area BI models.

---

## 🛠️ Steps Followed

1. **Data Collection**
   - Sourced an enterprise CRM dataset consisting of 23 related tables/entities.

2. **Table Segregation (Fact / Dimension / Supporting)**
   - Classified all 23 tables into:
     - **Fact tables** — capturing transactions/events (e.g., Sales, Campaign, Inventory)
     - **Dimension tables** — capturing context/descriptive attributes (e.g., Product, Customer, Location)
     - **Supporting tables** — auxiliary tables required for lookups, mapping, or security
   - Classification was driven by common BI reporting requirements, ensuring the model would directly support downstream reports and dashboards rather than being a raw data dump.

3. **Data Cleaning, Formatting & Validation**
   - Applied Power Query transformations to clean inconsistent values, standardize formats (dates, text casing, data types), remove duplicates, and validate referential integrity across tables.

4. **Table Restructuring**
   - **Merged** tables where attributes were unnecessarily fragmented, to reduce model complexity.
   - **Split** tables where a single table mixed multiple grains/entities, to properly normalize the model.

5. **Normalization & Key Management**
   - Normalized dimension tables and added **primary keys** where missing, ensuring each dimension table has a clean, unique key to drive relationships.

6. **Semantic Model Design (Galaxy Schema)**
   - Built **one-to-many relationships** from dimension tables to fact tables.
   - Applied a **galaxy schema**: multiple fact tables coexist, each relating independently to shared dimensions, with **no direct fact-to-fact relationships**.

7. **Date Dimension**
   - Created a dedicated **Date dimension table** to standardize time intelligence and enable consistent trend, period-over-period, and calendar-based reporting across all fact tables.

8. **DAX Measures**
   - Authored **calculated measures** for key business metrics, designed for reusability across multiple purpose-built reports (e.g., totals, aggregations, and ratios feeding Sales/Campaign/Inventory dashboards).

9. **Row-Level Security (RLS)**
   - Implemented a dedicated **security/role-mapping table**.
   - Configured **role-based RLS**, restricting data access dynamically based on user role/identity — a critical requirement for enterprise deployment.

---

## 📂 Key Content

| Component | Description |
|---|---|
| **23 Source Tables** | Enterprise CRM entities spanning customers, products, locations, sales, campaigns, and inventory |
| **Fact Tables** | Sales, Campaign, Inventory (transactional/event-based) |
| **Dimension Tables** | Product, Customer, Location, and other descriptive/context tables |
| **Date Dimension** | Purpose-built calendar table for time intelligence |
| **Security Table** | Drives row-level security and role-based data access |
| **Relationships** | One-to-many, dimension → fact, galaxy schema structure |
| **DAX Measures** | Calculated metrics supporting quick, purpose-built report generation |
| **RLS Roles** | Role-based access rules restricting visible data per user |
| **Context Filtering** | Sale monitor data is filtered to year 2026 while sales by brand to year 2025 |


---

## 🚀 Features Used for a Scalable BI Solution

- **Galaxy (Fact Constellation) Schema** — supports multiple business processes (Sales, Campaign, Inventory) within a single unified model without fact-to-fact coupling.
- **Star-schema relationships at the fact level** — each fact table connects only to dimensions, preserving clean, predictable filter propagation.
- **Dedicated Date Dimension** — enables consistent time intelligence (YTD, MTD, period-over-period) across all fact tables from one shared table.
- **Normalized Dimension Tables** — reduces redundancy, improves data integrity, and simplifies maintenance as the model scales.
- **Reusable DAX Measures** — centralizes business logic so reports/dashboards stay consistent and fast to build.
- **Row-Level Security (RLS)** — enterprise-grade, role-based access control ensuring users only see data relevant to their role.
- **Query Folding-Friendly Transformations** — cleaning/shaping done in Power Query to support performant refreshes at scale.
- **Modular, Documented Model** — clear separation of fact/dimension/supporting tables makes the model easy to extend with new fact tables or dimensions in future.

---

## 🖼️ Data Model Diagram

![Data Model](images/data_model.png)

*Galaxy schema showing Sales, Campaign, and Inventory fact tables connected exclusively through shared dimensions (Product, Customer, Location, Date), with the security table enabling row-level access control.*

---

## 🖼️ Sample Sales Report

![Sales Report](images/sales_report1.png)

*Sales analysis demonstrating monthly sales against target, product category and brand wise sales volume and sales KPI monitor*

---

## 💡 Why This Project Matters

- **Enterprise-realistic scope**: 23 tables mirror the complexity of real CRM/ERP systems, not a toy dataset.
- **Best-practice schema design**: Deliberate choice of galaxy schema over a flat/single-fact star schema, reflecting real understanding of multi-fact-table modelling trade-offs.
- **Security-conscious**: RLS implementation shows awareness of enterprise data governance requirements, not just visualization skills.
- **Report-ready architecture**: Table segregation and DAX measures were designed with actual dashboard/report consumption in mind — not modelled in isolation.
- **Full BI lifecycle demonstrated**: Raw data → cleaning → transformation → modelling → security → measures, covering the complete Power BI data modelling workflow end to end.

---

## 🧰 Tools & Technologies

- **Power BI Desktop**
- **Power Query (M language)** — data cleaning, transformation, merging/splitting
- **DAX (Data Analysis Expressions)** — calculated measures
- **Row-Level Security (RLS)** — role-based access control

---

## 📬 Contact

Feel free to reach out to bari.a.au@gmail 0404 992 117 for questions or feedback on this project — happy to walk through the model design decisions in more detail.
