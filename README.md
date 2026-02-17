# BANKING-TRANSACTION-MANAGEMENT-SYSTEM  (Oracle SQL)

# 📌 Project Overview
The Banking Transaction Management System is a relational database project developed using **Oracle SQL (SQL*Plus)**.  
It simulates core banking operations such as managing customers, accounts, and transactions while ensuring relational integrity and structured data analysis.

This project demonstrates practical implementation of SQL concepts in a banking domain environment.

## 🎯 Aim
To design and implement a structured banking database system using Oracle SQL for managing customer accounts and transactions efficiently.

##  Objectives
- Design relational tables with primary and foreign key constraints.
- Perform data analysis using joins, subqueries, nested subqueries, GROUP BY, and HAVING clauses.

##  Database Schema

### 1. Customers Table
- `customer_id` (Primary Key)
- `name`
- `city`

### 2️. Accounts Table
- `account_id` (Primary Key)
- `customer_id` (Foreign Key)
- `account_type`
- `balance`

### 3️. Transactions Table
- `txn_id` (Primary Key)
- `account_id` (Foreign Key)
- `amount`
- `txn_type`
- `txn_date`

## 🔗 Entity Relationships

- One Customer → Multiple Accounts  
- One Account → Multiple Transactions  

Relational integrity maintained using **Foreign Key Constraints**.


##  Technologies Used
- Oracle Database
- SQL*Plus
- Oracle SQL
- PL/SQL (Basic)
- Git & GitHub

## Key SQL Features Implemented

- Table creation with constraints
- Inner Joins & Left Joins
- Subqueries & Nested Subqueries
- GROUP BY & HAVING
- Aggregation functions (SUM, AVG, MAX)
- Oracle-specific features:
  - `ROWNUM`
  - `SYSDATE`

##  Sample Analytical Queries

### 🔹 Top 3 Customers by Transaction Amount
Uses aggregation + subquery + ROWNUM.

### 🔹 Customers with Above-Average Balance
Uses nested subquery.

### 🔹 Transaction Summary Report
Uses GROUP BY and aggregation functions.

##  Sample Use Cases
- Identify high-value customers
- Track transaction summaries
- Analyze customer balance patterns
- Generate structured banking reports
## ▶️ How to Run the Project

1. Open Oracle SQL*Plus
2. Run table creation scripts:
   ```sql
   @schema.sql
