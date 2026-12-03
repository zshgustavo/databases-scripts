# databases-scripts

A collection of common SQL scripts for students who want to practice DBMS basics: creating tables, inserting rows, and comparing how the same ideas look in different engines.

Clone the repository, open the script that matches your database, paste or run it in your local client, and start querying the sample data.

## How to use

1. Install a local database engine (SQL Server, MySQL, or PostgreSQL 15).
2. Open the corresponding folder below in your client (Azure Data Studio / SSMS, MySQL Workbench, or `psql` / pgAdmin).
3. Run the script against an empty test database.
4. Use `SELECT` statements to explore the tables.

## Repository layout

| Path | Engine | Contents |
| --- | --- | --- |
| `artists_albums.sql` | Generic SQL | Sample artists and albums tables at the repository root. |
| `MySQLWorkbench/database_table_about_cars.sql` | MySQL | Sample tables about cars. |
| `MySQLWorkbench/db_tables_customers_and_orders.sql` | MySQL | Customers and orders tables. |
| `PostgreSQL15/create_with_insert_into_scripts/create_insert_table_agents.sql` | PostgreSQL 15 | Agents table with insert statements. |
| `PostgreSQL15/create_with_insert_into_scripts/create_insert_table_customer.sql` | PostgreSQL 15 | Customer table with insert statements. |
| `PostgreSQL15/create_with_insert_into_scripts/create_insert_table_orders.sql` | PostgreSQL 15 | Orders table with insert statements. |
| `MSSQLServer/count_rows_deltas/db_count_rows_and_deltas.py` | SQL Server | Python helper that counts rows and deltas across tables. |
| `MSSQLServer/count_rows_deltas/log_result.py` | SQL Server | Companion logging helper for the row-count script. |

The file `MSSQLServer/count_rows_deltas/LEIA.txt` is currently empty and reserved for notes.

## Notes

These scripts are teaching samples. Run them only on a local or disposable database; they are not a migration tool for production data.
