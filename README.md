# 🗄️ Python MySQL CRUD Management System

## 📌 Project Overview

This project is a simple **CRUD (Create, Read, Update, Delete) Management System** developed using **Python** and **MySQL**. It allows users to manage records through a command-line interface by performing database operations such as inserting, viewing, updating, and deleting records.

The application demonstrates how Python can interact with a MySQL database using the `mysql-connector-python` library.

---

## 🎯 Project Objectives

* Perform database operations using Python.
* Connect Python applications with MySQL databases.
* Manage customer/user records efficiently.
* Understand CRUD operations in real-world applications.
* Display data in a clean tabular format.

---

## 🛠 Technologies Used

| Technology             | Purpose                 |
| ---------------------- | ----------------------- |
| Python                 | Application Development |
| MySQL                  | Database Management     |
| mysql-connector-python | Database Connectivity   |
| Tabulate               | Table Formatting        |

---

## 📦 Required Libraries

Install the required packages before running the project:

```bash
pip install mysql-connector-python
pip install tabulate
```

---

## 🗃 Database Structure

### Database Name

```sql
mysql_project
```

### Table Name

```sql
data
```

### Table Schema

```sql
CREATE TABLE data (
    id INT AUTO_INCREMENT PRIMARY KEY,
    name VARCHAR(100),
    age INT,
    address VARCHAR(255),
    contact VARCHAR(20),
    mail VARCHAR(100)
);
```

---

## 🚀 Features

### 1. Insert Record

Users can add new records including:

* Name
* Age
* Address
* Contact Number
* Email Address

### 2. View Records

Displays all records stored in the database using a formatted table.

### 3. Update Record

Users can update:

* Name
* Age
* Address
* Contact Number
* Email Address

### 4. Delete Record

Allows users to remove records based on their ID.

### 5. Exit Program

Safely closes the application.

---

## 📋 Menu Interface

```text
1. Insert Record
2. Select Record
3. Update Record
4. Delete Record
5. Exit
```

---

## 🔄 CRUD Operations

### Create

Adds new records to the database.

### Read

Retrieves and displays all available records.

### Update

Modifies existing records based on user input.

### Delete

Removes records permanently from the database.

---

## 📊 Sample Output

```text
+----+----------+-----+-----------+------------+------------------+
| ID | NAME     | AGE | ADDRESS   | CONTACT    | MAIL             |
+----+----------+-----+-----------+------------+------------------+
| 1  | Vaishnav | 24  | Coimbatore| 9876543210 | demo@gmail.com   |
+----+----------+-----+-----------+------------+------------------+
```

---

## 📂 Project Structure

```text
Python-MySQL-CRUD-System/
│
├── main.py
├── README.md
└── Database (MySQL)
```

---

## 🎓 Learning Outcomes

Through this project, you will learn:

* Python Database Connectivity
* MySQL Query Execution
* CRUD Operations
* User Input Handling
* Data Presentation using Tabulate
* Database Transaction Management

---

## 🔮 Future Enhancements

* GUI using Tkinter
* Login Authentication
* Search Functionality
* Data Validation
* Export to Excel/PDF
* Error Handling & Logging
* Employee Management Module

---

## 👨‍💻 Author

**Vaishnav J**

Aspiring Data Analyst | Python Developer

### Skills

* Python
* MySQL
* Power BI
* SQL
* Data Analytics

---

## 📄 License

This project is created for educational and portfolio purposes.

---

⭐ If you found this project useful, consider giving it a star on GitHub.
