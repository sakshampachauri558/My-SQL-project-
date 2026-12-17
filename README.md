# 📞 Call Center Data Analysis using MySQL

**Author:** Saksham Pachauri
**Repository:** [github.com/sakshampachauri558/My-SQL-project-](https://github.com/sakshampachauri558/My-SQL-project-)

---

## 📌 Overview

This project is a SQL-based analysis of a **call center dataset**. It covers the full workflow: creating a table, importing the data, viewing and preparing it, and then writing a series of queries (16 query files) to explore customer calls, satisfaction and call-center performance.

> 🔗 **For recruiters:** all SQL files are in the repository linked above. Each file below is also clickable and opens directly on GitHub.

---

## 🗂️ Dataset Structure

The data is stored in a table named `calls`, created in [`create dataset.sql`](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/create%20dataset.sql).

| Column | Type | Description |
|---|---|---|
| `ID` | CHAR(50) | Unique call identifier |
| `cust_name` | CHAR(50) | Customer name |
| `sentiment` | CHAR(20) | Customer sentiment for the call |
| `csat_score` | INT | Customer satisfaction (CSAT) score |
| `call_timestamp` | CHAR(10) | Date of the call |
| `reason` | CHAR(20) | Reason for the call |
| `city` | CHAR(20) | Customer's city |
| `state` | CHAR(20) | Customer's state |
| `channel` | CHAR(20) | Channel through which the call was handled |
| `response_time` | CHAR(20) | Response time category |
| `call_duration_minutes` | INT | Length of the call in minutes |
| `call_center` | CHAR(20) | Call center that handled the call |

---

## 📁 Project Files

### Dataset setup
| File | Purpose |
|---|---|
| [create dataset.sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/create%20dataset.sql) | Creates the `calls` table that the CSV data is imported into |
| [dataset.sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/dataset.sql) | Dataset file for the project |
| [view_dataset .sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/view_dataset%20.sql) | Queries to view / inspect the dataset |
| [work_dataset.sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/work_dataset.sql) | Working copy of the dataset used for the analysis |

### Analysis queries
| File | | File |
|---|---|---|
| [Query1.sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/Query1.sql) | | [Query 9.sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/Query%209.sql) |
| [Query 2.sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/Query%202.sql) | | [Query10.sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/Query10.sql) |
| [Query 3.sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/Query%203.sql) | | [Query11.sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/Query11.sql) |
| [Query 4.sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/Query%204.sql) | | [Query12.sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/Query12.sql) |
| [Query 5.sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/Query%205.sql) | | [Query13.sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/Query13.sql) |
| [Query 6.sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/Query%206.sql) | | [Query14.sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/Query14.sql) |
| [Query 7.sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/Query%207.sql) | | [Query15.sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/Query15.sql) |
| [Query 8.sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/Query%208.sql) | | [Query16.sql](https://github.com/sakshampachauri558/My-SQL-project-/blob/main/Query16.sql) |

---

## 🛠️ Tech Stack

- **Database:** MySQL
- **Language:** SQL
- **Data source:** CSV file imported into the `calls` table

---

## 🚀 How to Run

1. **Clone the repository**
   ```bash
   git clone https://github.com/sakshampachauri558/My-SQL-project-.git
   cd My-SQL-project-
   ```
2. **Create a database** in MySQL (for example `call_center`) and select it:
   ```sql
   CREATE DATABASE call_center;
   USE call_center;
   ```
3. **Create the table** by running `create dataset.sql`.
4. **Import the data** into the `calls` table (using the dataset file / MySQL Workbench's Table Data Import Wizard).
5. **Explore the data** with `view_dataset .sql`, then run `Query1.sql` through `Query16.sql` in order.

---

## 🎯 Skills Demonstrated

- Database and table design (`CREATE TABLE`, data types)
- Importing and preparing raw CSV data
- Writing analytical SQL queries on a real-world style dataset
- Structuring a project into clear, reusable SQL scripts

---

## 👤 About Me

**Saksham Pachauri**
📂 GitHub: [github.com/sakshampachauri558](https://github.com/sakshampachauri558)
🔗 Project: [My-SQL-project-](https://github.com/sakshampachauri558/My-SQL-project-)

Feel free to explore the files and reach out with any feedback!
