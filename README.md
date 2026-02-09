**Read this in other languages:**
-[English](#library-management-system---oracle-sql-and-plsql)

# Library Management System - Oracle SQL and PL/SQL

This project consists of the design and implementation of a library management system using Oracle 11g and PL/SQL, focused on automating real-world processes such as book management, loans, returns, and audit tracking.

The system applies business rules, concurrency control, and automated processes to simulate the behavior of a real operational environment.

---

## Technologies Used

- Oracle Database 11g
- SQL
- PL/SQL
- Entity-Relationship Modeling
- Database normalization up to Third Normal Form

---

## Main Features

The system allows:

- Management of books, authors, genres, and editions
- Registration and tracking of physical and digital copies
- Full loan and return management
- Automatic auditing of critical operations
- Automated background processes using scheduled jobs
- Data retrieval through specialized views

---

## Technical Highlights

This project implements:

- Stored procedures and functions
- Triggers for auditing and data integrity
- Explicit and implicit cursors
- Exception handling
- Concurrency control using **FOR UPDATE SKIP LOCKED**
- Scheduled jobs for automated tasks
- Views for reporting and querying

---

## System Design

The system was developed following these stages:

1. Conceptual Model (ERD)
2. Logical Relational Model
3. Physical Model implemented in Oracle

---

## Project Structure

```
/sql
  tables.sql
  sequences.sql
  procedures.sql
  functions.sql
  triggers.sql
  views.sql
  jobs.sql
```
---

## How to Run the Project

1. Create the database user in Oracle with the required privileges.
2. Execute the scripts in the following order: 
  - tables
  - sequences
  - procedures and functions
  - triggers
  - views
  - jobs
3. Insert test data.
4. Execute sample queries or procedures.

---

## Technical Challenges Solved

During development the following technical challenges were addressed:

- Concurrency control during copy allocation
- Automatic auditing of critical operations
- Automation of overdue loan handling
- Enforcement of business rules at the database level

---

## Future Improvements

- Web-based user interface
- Advanced reporting
- Integration with external systems

---

## Authors

Jose J. Hernández L.
Edgard M. González P.

Information Systems Engineering Students