# 📊 Company Database Management System (SQL Project)

## 📌 Project Overview

This project demonstrates a Company Database Management System built using MySQL.  
It includes:

- Database creation
- Table relationships
- Primary & Foreign Keys
- Sample data insertion
- Sorting and filtering queries
- Aggregate functions
- Group By
- Wildcards
- Union
- Joins
- Nested queries

The dataset is inspired by characters from the TV show *The Office*.

---

## 🗂 Database Setup

```sql
CREATE DATABASE company;
USE company;
```

---

## 🏢 Tables Included

### 1️⃣ Employee
Stores employee details.

- emp_id (Primary Key)
- first_name
- last_name
- birth_day
- sex
- salary
- super_id (Self-reference Foreign Key)
- branch_id (Foreign Key)

---

### 2️⃣ Branch
Stores branch details.

- branch_id (Primary Key)
- branch_name
- mgr_id (Foreign Key → employee)
- mgr_start_date

---

### 3️⃣ Client
Stores client details.

- client_id (Primary Key)
- client_name
- branch_id (Foreign Key)

---

### 4️⃣ Works_With
Stores sales made by employees.

- emp_id (Foreign Key)
- client_id (Foreign Key)
- total_sales
- Composite Primary Key (emp_id, client_id)

---

### 5️⃣ Branch_Supplier
Stores branch supplier details.

- branch_id (Foreign Key)
- supplier_name
- supply_type
- Composite Primary Key (branch_id, supplier_name)

---

## 🔗 Relationships

- Employee → Branch (Many-to-One)
- Employee → Employee (Supervisor relationship)
- Branch → Manager (Employee)
- Employee ↔ Client (Many-to-Many via works_with)
- Branch ↔ Supplier (Many-to-Many via branch_supplier)

---

## 📥 Sample Data

The project includes sample data for:

- Employees (David, Michael, Jim, Angela, etc.)
- Branches (Corporate, Scranton, Stamford, Buffalo)
- Clients (FedEx, Times Newspaper, etc.)
- Sales records
- Suppliers

---

## 🔎 SQL Operations Included

### ✅ Sorting
```sql
ORDER BY total_sales ASC;
ORDER BY total_sales DESC;
ORDER BY sex, salary;
```

### ✅ Limit
```sql
LIMIT 2;
LIMIT 5;
```

### ✅ Filtering
```sql
WHERE sex = 'M';
WHERE branch_id = 2;
WHERE salary > 80000;
```

### ✅ Aggregate Functions
```sql
COUNT()
AVG()
SUM()
GROUP BY
```

### ✅ Wildcards
```sql
LIKE '%FedEx';
LIKE '%Mill%';
```

### ✅ UNION
Combine employee and branch names.

### ✅ JOINS
- INNER JOIN
- LEFT JOIN
- RIGHT JOIN

### ✅ Nested Queries
Find employees with sales over 50,000.

---

## 🚀 How to Run

1. Install MySQL.
2. Open MySQL Workbench or Terminal.
3. Copy and execute the SQL script.
4. Verify using:

```sql
SHOW TABLES;
SELECT * FROM employee;
```

---

## 🎯 Learning Outcomes

- Understanding Primary & Foreign Keys
- Self-referencing relationships
- Many-to-Many relationships
- Aggregate Functions
- Filtering and Sorting
- Joins and Nested Queries
- SQL Best Practices

---

## 🛠 Technologies Used

- MySQL
- SQL (Structured Query Language)

---

## 📌 Conclusion

This project demonstrates a complete relational database design with proper constraints and practical SQL queries. It is ideal for beginners learning:



