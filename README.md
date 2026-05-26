# ODBC SQL CSV Export Project

This project demonstrates how to connect a SQL Server database using ODBC in Python, retrieve data from a table, and export the data into a CSV file.

## Project Description

The application uses the `pyodbc` library to establish a connection with SQL Server through an ODBC driver. After fetching records from the database, the data is written into a CSV file using Python’s built-in `csv` module.

## Features

- Connects to SQL Server using ODBC
- Retrieves data from a database table
- Exports database records into a CSV file
- Simple and beginner-friendly Python project

## Technologies Used

- Python
- pyodbc
- SQL Server
- ODBC Driver 18 for SQL Server
- CSV Module

## Modules Used

python
import pyodbc
import csv

```python
import pyodbc
import csv
