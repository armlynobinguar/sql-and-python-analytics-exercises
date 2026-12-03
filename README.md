# sql_drop

A collection of SQL and Python exercise code saved while working through online courses on SQL, SQL Server, data structures and Python analytics in 2022.

![SQL](https://img.shields.io/badge/SQL-4479A1?logo=postgresql&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)

## About

This repository is a personal study log, a place to "drop" practice code. Each file is named after a course or lesson and contains the queries or code written for its exercises, often saved step by step, so the same snippet can appear several times as it was refined. The file names follow online course titles, and the first `SQL` file opens with a DataCamp sample query. The files have no extensions: the SQL files are plain SQL and the others are plain Python.

The exercises run against course-provided databases and datasets (for example `films`, `fortune500`, `renting`, `matches_germany`, `CapitalBikeShare`, `late_shipments` and `moma.csv`). Those datasets are not included here.

## Repository at a glance

| | |
|---|---|
| Created | August 9, 2022 |
| Last content update | September 28, 2022 |
| Commits (before this README) | 840 |
| Main language | SQL and Python (files have no extensions) |
| License | GPL-3.0 |
| Status | Archived learning project, no longer maintained |

## What's inside

### SQL

| File | What it covers |
|---|---|
| `SQL` | SQL basics: `SELECT`, `DISTINCT`, `COUNT`, filtering with `WHERE` |
| `SQL Foundations` | Selecting columns, aliases and creating a view |
| `Intermediate SQL` | `CASE` statements, subqueries and aggregations on football match data |
| `Joining Data in SQL` | Inner, outer and self joins, set operations and subqueries |
| `Exploratory Data Analysis in SQL` | Profiling tables, missing values, summary statistics and text and date handling on Fortune 500 data |
| `Data-Driven Decision Making in SQL` | Filtering, aggregation, joins and OLAP-style queries on a movie rental database |
| `Time Series Analysis in SQL Server` | Date parts and date math, window functions (`OVER`, `LAG`, `LEAD`) and CTEs |
| `Improving Query Performance in SQL Server` | Query formatting, filtering, sub-queries and joins, and checking query cost |
| `Writing Functions and Stored Procedures in SQL Server` | Date handling, user-defined functions and stored procedures |
| `Transactions and Error Handling in SQL Server` | `TRY`/`CATCH`, raising and throwing errors, transactions and isolation levels |
| `Building and Optimizing Triggers in SQL Server` | DML triggers (`AFTER`, `INSTEAD OF`), DDL and logon triggers |

### Python

| File | What it covers |
|---|---|
| `Augmenting Pandas with SQLite` | Loading CSV data in chunks into SQLite with pandas and querying it |
| `Introductions to Parallel Processing` | `multiprocessing` and `concurrent.futures`, timing runs and a map-reduce pattern |
| `Linked Lists` | Building a doubly linked list and a queue from scratch |
| `Dictionaries` | Implementing a hash-table dictionary with buckets |
| `Introduction to Binary Trees` | Tree nodes, a binary search tree and an AVL node |
| `Overview of Recursion`, `Overview of Recursion(1)` | Recursive list functions, Tower of Hanoi and merge sort (two saved versions of the same lesson) |
| `Code` | Hypothesis testing: z-scores, p-values, t-tests, ANOVA and proportion tests on a shipments dataset |
| `Intermediate Predictive Analytics in Python` | Building a base table, timeline-aware targets, feature engineering and AUC with logistic regression on donation data |

## Topics covered

- SQL querying, joins, aggregation, subqueries, CTEs and window functions
- T-SQL in SQL Server: functions, stored procedures, transactions, error handling and triggers
- Query performance
- Data structures in Python: linked lists, queues, hash tables, binary search trees, recursion
- Parallel processing in Python
- Statistics and predictive analytics with pandas, SciPy and scikit-learn

## Getting started

There is nothing to install or run as a project. To reuse a snippet, copy it into a SQL client (the SQL Server files use T-SQL) or a Python session. You will need your own copy of the datasets the exercises refer to.

## Commit history

The files were written directly in the GitHub editor, which is why there are many small commits.

- **Aug 2022:** SQL basics, then joins, intermediate SQL, exploratory analysis, time series in SQL Server, data-driven decision making, query performance, transactions and triggers.
- **Sep 2022:** Python files on SQLite with pandas, parallel processing, linked lists, dictionaries, recursion and binary trees; then stored procedures, hypothesis testing and predictive analytics.

## License

Released under the GNU General Public License v3.0. See [LICENSE](LICENSE).

## Author

Armielyn Obinguar ([@armlynobinguar](https://github.com/armlynobinguar))
