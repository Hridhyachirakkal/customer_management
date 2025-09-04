ShopDB

ShopDB is a simple Python project that demonstrates how to manage a shop’s customers and orders using MySQL . This project allows you to perform basic CRUD (Create, Read, Update, Delete) operations on a database containing customer and order information.


 Features
- Add, update, and delete customer information.
- Add, update, and delete orders linked to customers.
- Retrieve customer orders and perform queries using SQL.
- Connect Python with MySQL for database operations.
- Simple CLI-based interface for interacting with the database.

Technologies
- Python 3.x – Core programming language
- MySQL– Relational database management system
- mysql-connector-python** – Python package to connect MySQL with Python

Database Schema

 Customers Table
| Column | Type | Description |
|--------|------|-------------|
| id | INT, AUTO_INCREMENT, PRIMARY KEY | Unique ID of the customer |
| name | VARCHAR(50) | Name of the customer |
| address | VARCHAR(100) | Address of the customer |

Orders Table
| Column | Type | Description |
|--------|------|-------------|
| order_id | INT, AUTO_INCREMENT, PRIMARY KEY | Unique ID of the order |
| order_date | DATE | Date of the order |
| amount | DECIMAL(10,2) | Total order amount |
| customer_id | INT, FOREIGN KEY | ID of the customer who placed the order |


