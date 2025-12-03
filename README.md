# README for SQL Learning Workspace

## Overview
This workspace is designed to help you learn SQL basics using Jupyter Lab with an in-memory SQLite database. The notebook demonstrates fundamental SQL operations including table creation, data insertion, and querying.

## Project Structure

```
learning_sql.ipynb          # Main Jupyter notebook with SQL examples
requirements.txt            # Python dependencies
readme.md                   # This file
```

## Prerequisites

Ensure you have Python 3.7+ installed on your system.

## Setup Instructions

1. **Install Dependencies**
   
   Install all required packages from `requirements.txt`:

   ```sh
   pip install -r requirements.txt
   ```

   Key packages include:
   - `pandas` - Data manipulation and analysis
   - `numpy` - Numerical computing
   - `jupyterlab` - Interactive notebook environment
   - `ipykernel` - IPython kernel for Jupyter
   - `ipython` - Enhanced interactive Python shell
   - `ipython-sql` - SQL magic commands for Jupyter
   - `sqlalchemy` - SQL toolkit and ORM
   - `pymysql` - MySQL connector
   - `psycopg2-binary` - PostgreSQL connector
   - `pyodbc` - ODBC support for MS SQL Server

2. **Launch Jupyter Lab**

   ```sh
   jupyter lab
   ```

   This opens the Jupyter Lab interface in your browser.

## Code Flow & Implementation

### Step 1: Load SQL Extension
```python
%load_ext sql
```
Loads the IPython SQL magic extension, enabling `%sql` and `%%sql` commands for direct SQL execution in Jupyter cells.

### Step 2: Connect to Database
```python
%sql sqlite:///newdb.db
```
Establishes a connection to a SQLite database named `newdb.db`. SQLite stores data locally in a file, making it ideal for learning without setting up external database servers.

### Step 3: Create Table
```sql
CREATE TABLE employees (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    salary DECIMAL(10,2)
);
```
Defines the `employees` table with three columns:
- `id` - Unique employee identifier (Primary Key)
- `name` - Employee name (up to 50 characters)
- `salary` - Employee salary (up to 10 digits with 2 decimal places)

### Step 4: Insert Data
```sql
INSERT INTO employees VALUES 
(3, 'Nikita', 10000),
(4, 'Harry', 50000);
```
Adds two employee records to the table with their respective IDs, names, and salaries.

### Step 5: Query Data
```sql
SELECT * FROM employees;
```
Retrieves all records from the `employees` table, displaying all columns for every row.

## Usage

1. Open `learning_sql.ipynb` in Jupyter Lab
2. Run cells sequentially (top to bottom) using `Shift + Enter`
3. Observe query results displayed below each cell

## Database Connection Options

This workspace supports multiple database backends through different connection strings:

- **SQLite**: `sqlite:///newdb.db` (local file-based)
- **MySQL**: `mysql+pymysql://user:password@localhost:3306/dbname`
- **PostgreSQL**: `postgresql+psycopg2://user:password@localhost:5432/dbname`
- **MS SQL Server**: `mssql+pyodbc://user:password@servername/dbname?driver=ODBC+Driver+17+for+SQL+Server`

## Next Steps

- Modify table structure and constraints
- Add more data with INSERT statements
- Practice filtering with WHERE clauses
- Explore JOINs with multiple tables
- Switch to MySQL, PostgreSQL, or MS SQL Server using different connection strings
- Practice with UPDATE and DELETE statements
- Learn about indexes and performance optimization