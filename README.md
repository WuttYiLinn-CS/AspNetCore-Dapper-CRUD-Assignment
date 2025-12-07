# AspNetCore-Dapper-CRUD-Assignment
This is a **simple web application** created for the **Software Developer assignment**.  
It demonstrates **CRUD operations (Create, Read, Update, Delete)** on a `Products` table using **ASP.NET Core MVC**, **Dapper**, and **MSSQL Server**.

---

## **Features**

- Display a list of products on the homepage
- Add a new product
- Edit an existing product
- Delete a product
- Responsive UI using **Bootstrap**
- Data access with **Dapper ORM** (lightweight and fast)

---

## **Technologies Used**

- ASP.NET Core MVC (.NET 8)
- Dapper ORM
- Microsoft SQL Server
- Bootstrap 5
- HTML, CSS, JavaScript/jQuery

---

## **Database Setup**

1. Open **SQL Server Management Studio** (SSMS)
2. Run the following script:

```sql
CREATE DATABASE ProductDB;
GO

USE ProductDB;
GO

CREATE TABLE Products (
    Id INT IDENTITY(1,1) PRIMARY KEY,
    Name NVARCHAR(100) NOT NULL,
    Description NVARCHAR(255),
    Price DECIMAL(10,2) NOT NULL,
    CreatedDate DATETIME DEFAULT GETDATE()
);
