# DBMS Lab

Oracle SQL*Plus spooled lab scripts, queries, and execution outputs[cite: 18, 19].

| Lab | File | Schema / Focus | Key SQL Operations |
| :--- | :--- | :--- | :--- |
| Lab 1 | `Lab_1.txt` | `Student` (`roll_no`, `name`, `contact_no`, `city`)[cite: 19] | `CREATE TABLE`, `ALTER TABLE` (`ADD`, `RENAME COLUMN`, `MODIFY`), `INSERT INTO`, `SELECT *`[cite: 19] |
| Lab 2 | `Lab_2.txt` | Banking schema (`CUSTOMER`, `BRANCH`, `ACCOUNT`, `LOAN`, `DEPOSITOR`, `BORROWER`)[cite: 19] | Table creation, sample data insertion, `SELECT *` verification[cite: 19] |

## How to View / Replay
* Read the `.txt` spool logs directly to inspect exact SQL*Plus prompts, row counts, and `spool off` output[cite: 19].
* To replay statements in SQL*Plus, strip `SQL>` prompts and output lines before running `@Lab_1.txt` or `@Lab_2.txt`[cite: 19].
