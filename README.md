# Preface 
This project is about migrating enterprise data from SQL Server into Postgres

We'll be using 
- SQL 
- Python 
- Jupyter Notebook 
- Pandas 

# Pseudocode 

## High - Level 

1.  Audit the data into SQL server (before migration)
2. Extract the data from SQL server (SSMS) 
3. Transform the data 
4. Load the data into PostgreSQL 
5. Validate the data (after the migration)
6. Generate a validation report 

## Low - Level 
- Create a .env file 
- Load env variables 
- Connect to SQL server (pydbc) 
- connect to Postgres (psycopg2) 
- Audit the data 
- For each table 
- Get row counts 
- Extract all rows 
- Tranform the column names to lowercase 
- Conver the data types 
- Create tables in Postgres 
- Load tables into Postgres 
- Run post-data migration cehcks 
- Generate validation report 