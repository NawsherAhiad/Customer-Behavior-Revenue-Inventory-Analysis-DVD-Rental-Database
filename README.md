# 🎬 Advanced SQL Case Study: DVD Rental Database (44 Business Problems Solved)

## 📌 Project Overview

This project explores the DVD Rental database using PostgreSQL to solve 40+ real-world business problems. The analysis focuses on customer behavior, revenue trends, inventory management, and data integrity.

---

## 🎯 Objectives

* Analyze customer rental behavior
* Identify revenue patterns and high-value customers
* Explore inventory usage and film performance
* Detect data inconsistencies and orphan records
* Apply advanced SQL techniques to solve business problems

---

## 🛠️ Tools & Technologies

* PostgreSQL
* pgAdmin
* SQL (Joins, Subqueries, CTEs, Window Functions, Aggregations)

---

## 🗂️ Database Description

The DVD Rental database simulates a real-world DVD rental store system.

### Key Tables:

* `customer` – customer details
* `rental` – rental transactions
* `payment` – payment records
* `film` – movie details
* `inventory` – stock tracking
* `category` – film categories
* `actor` – actor information
* `address`, `city`, `country` – location hierarchy

---

## 🔍 Key Analysis Areas

### 1. Customer Insights

* Identified active customers and their store preferences
* Analyzed customer rental frequency
* Ranked customers by total spending

---

### 2. Revenue Analysis

* Calculated total and average payments
* Identified high-paying customers
* Analyzed payment distribution and trends

---

### 3. Film & Inventory Analysis

* Found most rented films
* Identified films never rented
* Compared rental rates across categories
* Analyzed inventory utilization

---

### 4. Advanced SQL Techniques Used

* Multi-table JOINs
* Subqueries & Correlated Subqueries
* Common Table Expressions (CTEs)
* Window Functions (RANK, DENSE_RANK)
* Aggregations (SUM, AVG, COUNT)
* Filtering with LIKE, BETWEEN, IN
* Data integrity checks (orphan records)

---

## 📊 Sample Business Questions Solved

* Which customers generate the most revenue?
* Which films are most frequently rented?
* Are there customers with no rentals?
* Which films perform above category average?
* What are the top 3 customers in each country?
* Are there any data inconsistencies in the system?

---

## 📁 Project Structure

```
dvd-rental-sql-analysis/
│
├── README.md
├── queries/
│   ├── basic_queries.sql
│   ├── intermediate_queries.sql
│   └── advanced_queries.sql
├── screenshots/
└── results/
```

---

## 📸 Screenshots

(Add screenshots of query outputs or pgAdmin results here)

---

## 🚀 Key Outcomes

* Developed strong SQL problem-solving skills
* Gained experience with real-world relational data
* Improved ability to translate business questions into SQL queries
* Practiced writing optimized and structured queries

---

## 💡 What I Learned

* Writing efficient joins across multiple tables
* Using window functions for ranking and comparison
* Handling edge cases like NULL values and orphan records
* Thinking from a business perspective, not just technical

---

## 🔗 How to Run

1. Install PostgreSQL
2. Load the DVD Rental sample database
3. Open pgAdmin
4. Run the queries from the `/queries` folder

---

## 📌 Conclusion

This project demonstrates the ability to solve real-world business problems using SQL, making it highly relevant for data analyst and data engineer roles.

---
