# Library Management System – Database Design

## Project Overview
This project focuses on designing a relational database schema for a simple **Library Management System**.  
The objective is to model core library operations such as managing members, books, and borrowing records using SQL and an ER diagram.

This task is part of the **SQL Developer Internship – Task 1**.

---

## Objectives
- Design a normalized database schema
- Define tables with primary and foreign keys
- Represent relationships using an ER diagram
- Provide a reusable SQL script for database creation

---

## Database Schema Description

### 1. Members Table
Stores information about library members.
- `member_id` (Primary Key)
- `name`
- `email`
- `phone`

### 2. Books Table
Stores details of books available in the library.
- `book_id` (Primary Key)
- `title`
- `author`
- `category`
- `available_copies`

### 3. Borrow Table
Tracks borrowing transactions between members and books.
- `borrow_id` (Primary Key)
- `member_id` (Foreign Key → Members)
- `book_id` (Foreign Key → Books)
- `borrow_date`
- `return_date`

---

## Entity Relationship (ER) Diagram
The ER diagram visually represents:
- Entities: Members, Books, Borrow
- Primary Keys and Foreign Keys
- One-to-Many relationships:
  - One member can borrow many books
  - One book can be borrowed many times

The ER diagram is provided as `ER_Diagram.png`.

---

## Files Included
- `schema.sql` – SQL script to create database tables
- `ER_Diagram.png` – ER diagram representation
- `README.md` – Project documentation

---

## How to Use
1. Open any SQL-compatible database tool (SQLite / MySQL).
2. Run the `schema.sql` file to create the database structure.
3. Use the schema for further development or testing.

---

## Conclusion
This project demonstrates a clear understanding of relational database design concepts including entities, relationships, primary keys, and foreign keys.  
The schema is simple, scalable, and suitable for basic library management operations.
