# 🛒 E-commerce Store Database (MySQL)

## 📌 Project Overview
This project implements a **relational database management system (RDBMS)** for an **E-commerce Store** using **MySQL**.  
The database is designed to manage **customers, products, orders, and payments**, ensuring **data consistency, reliability, and scalability** for real-world applications.  

The schema follows **best practices in database design**, including **normalization**, **constraints**, and **relationships** (one-to-many & many-to-many).

---

## 🎯 Objectives
- Build a complete relational database with multiple entities.
- Implement **PRIMARY KEY**, **FOREIGN KEY**, **NOT NULL**, and **UNIQUE** constraints.
- Establish **relationships** between entities such as:
  - Customers ↔ Orders  
  - Orders ↔ Products  
  - Orders ↔ Payments  
- Provide a structure that supports **efficient queries and transactions**.

---

## 🗂️ Database Schema

### Entities & Attributes

1. **Customers**
   - Stores customer details.
   - Attributes: `customer_id`, `first_name`, `last_name`, `email`, `phone`, `address`.

2. **Products**
   - Stores available products.
   - Attributes: `product_id`, `product_name`, `product_description`, `price`, `stock_quantity`.

3. **Orders**
   - Represents customer orders.
   - Attributes: `order_id`, `customer_id`, `order_date`, `status`.

4. **OrderDetails**
   - Junction table for **many-to-many relationship** between Orders and Products.
   - Attributes: `order_id`, `product_id`, `quantity`.

5. **Payments**
   - Stores payment details for orders.
   - Attributes: `payment_id`, `order_id`, `amount`, `payment_date`, `payment_method`.

---

## 🔗 Relationships
- **One-to-Many**:  
  - A `customer` can place multiple `orders`.
  - An `order` can have multiple `payments`.
- **Many-to-Many**:  
  - `orders` can contain multiple `products` via the **OrderDetails** table.
  - A `product` can appear in multiple `orders`.

---

## 🛠️ SQL Implementation

### Create Database
```sql
CREATE DATABASE ecommerceDB;
USE ecommerceDB;
```

### Create Tables
```sql
-- Customers Table
CREATE TABLE Customers (
    customer_id INT AUTO_INCREMENT PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    phone VARCHAR(20),
    address VARCHAR(255)
);

-- Products Table
CREATE TABLE Products (
    product_id INT AUTO_INCREMENT PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    product_description TEXT,
    price DECIMAL(10,2) NOT NULL,
    stock_quantity INT NOT NULL
);

-- Orders Table
CREATE TABLE Orders (
    order_id INT AUTO_INCREMENT PRIMARY KEY,
    customer_id INT NOT NULL,
    order_date DATE NOT NULL,
    status VARCHAR(20) DEFAULT 'Pending',
    FOREIGN KEY (customer_id) REFERENCES Customers(customer_id)
);

-- OrderDetails Table (Many-to-Many)
CREATE TABLE OrderDetails (
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (order_id) REFERENCES Orders(order_id),
    FOREIGN KEY (product_id) REFERENCES Products(product_id)
);

-- Payments Table
CREATE TABLE Payments (
    payment_id INT AUTO_INCREMENT PRIMARY KEY,
    order_id INT NOT NULL,
    amount DECIMAL(10,2) NOT NULL,
    payment_date DATE NOT NULL,
    payment_method VARCHAR(50),
    FOREIGN KEY (order_id) REFERENCES Orders(order_id)
);
```

---

## ✅ Key Features

- Normalization up to 3NF for eliminating redundancy.

Constraints:

- PRIMARY KEY ensures unique record identification.
- FOREIGN KEY maintains referential integrity.
- NOT NULL ensures mandatory fields are filled.
- UNIQUE enforces no duplicate emails.

- Scalable Design suitable for growing datasets.

---

## 📂 Deliverables

ecommerceDB.sql → contains:

- CREATE DATABASE statement
- CREATE TABLE statements
- Relationship constraints

---

## 🚀 How to Use

1. Clone/download this project.
2. Open MySQL Workbench or CLI.
3. Run:
```sql
SOURCE ecommerceDB.sql;
```
4. Database is ready to use! 🎉

---

## 📌 Next Steps (Future Work)

- Add Triggers (e.g., auto-update stock after order).
- Add Stored Procedures for complex queries.
- Add Views for reporting (e.g., Sales Report, Inventory St- tus).
- Integrate with an E-commerce frontend application.

---

## 👨‍💻 Author

Designed & implemented by Gideon Udeh 💡
Passionate about Database Systems, Research, and Capacity Building.

---

## 🤝 Acknowledgement

- I wish to thank my wonderful instructors at the PLP-Database-Design Team for the insightful and truly engaging sessions and assignments that has really empowered me to design databses such as this one.

- I also wish to acknowledge my helpful coding assistant, ChatGPT, for beinf a great tool for debugging and doubt clearing.