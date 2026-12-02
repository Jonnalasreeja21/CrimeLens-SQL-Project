# CrimeLens – Crime Management System

CrimeLens is a MySQL database project for storing, managing, and analysing crime-related information. It models records for crimes, victims, suspects, police officers, cases, and evidence.

## Project objectives

- Organise crime-related records in a relational database
- Maintain victim, suspect, officer, case, and evidence information
- Track case and evidence relationships
- Explore crime data by type, location, severity, and status
- Practise SQL database design and reporting concepts

## Technology

- MySQL
- SQL
- MySQL Workbench
- Git and GitHub

## Database tables

The project defines these tables:

1. `crimes`
2. `victims`
3. `suspects`
4. `officers`
5. `cases`
6. `evidence`
7. `crime_audit`

## SQL concepts

- Database and table creation
- Primary keys, foreign keys, and constraints
- INSERT, SELECT, WHERE, GROUP BY, and ORDER BY
- Aggregate functions and joins
- Subqueries
- Views
- Stored procedures and functions
- Triggers
- Transactions
- Indexes and reports

## Relationships

- A crime can be associated with multiple victims.
- A crime can be associated with multiple suspects.
- A crime can have multiple cases.
- An officer can handle multiple cases.
- A crime can have multiple evidence records.
- The audit table records supported crime-related activity.

## Run the SQL project

### 1. Install MySQL

Install MySQL Server and, optionally, MySQL Workbench.

### 2. Open the SQL script

Open `sql project.sql` in MySQL Workbench, or use the MySQL command-line client from the repository directory.

### 3. Execute the script

Run the script to create the `crimelens` database, tables, sample records, views, procedures, functions, triggers, indexes, and report queries. The script is an instructional SQL setup and is not designed as a repeatable migration for an already populated database.

### 4. Verify the database

Run:

```sql
USE crimelens;
SHOW TABLES;
```

## Repository

[View CrimeLens on GitHub](https://github.com/Jonnalasreeja21/CrimeLens-SQL-Project)

## Author

Sreeja Jonnala
