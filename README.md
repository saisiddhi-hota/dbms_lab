# DBMS Lab

Oracle SQL*Plus spooled lab scripts and outputs.

## Lab 1: `Lab_1.txt`
* **Schema:** `Student` (`roll_no`, `name`, `contact_no` / renamed from `ph_no`, `city`)
* **Operations:** `CREATE TABLE`, `ALTER TABLE` (`ADD`, `RENAME COLUMN`, `MODIFY`), `INSERT INTO`, `SELECT *`

## Lab 2: `Lab_2.txt`
* **Schema:** `CUSTOMER`, `BRANCH`, `ACCOUNT`, `LOAN`, `DEPOSITOR`, `BORROWER`
* **Operations:** Table creation, sample data insertion, and `SELECT *` verification queries

## How to View / Replay
Open the `.txt` spool logs directly, or run the SQL statements inside SQL*Plus (`@Lab_1.txt` / `@Lab_2.txt` after stripping `SQL>` prompts and output lines).
