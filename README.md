
# 🎓 Student Management System

A relational database project designed to manage student information, academic records, teachers, classes, subjects, and parent details.

This project was developed using **PostgreSQL** as part of an academic database project at **Haramaya University**. It demonstrates relational database design, schema management, table creation, primary keys, foreign keys, and data relationships.

## 🛠️ Technologies & Tools

[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=sqlite&logoColor=white)](https://www.w3schools.com/sql/)
[![Database Design](https://img.shields.io/badge/Database-Design-00897B?style=flat-square&logo=databricks&logoColor=white)](https://www.postgresql.org/)

## 📚 Table of Contents

- [Project Overview](#-project-overview)
- [Key Features](#-key-features)
- [Database Structure](#-database-structure)
- [Database Tables](#-database-tables)
- [Database Relationships](#-database-relationships)
- [Installation and Setup](#-installation-and-setup)
- [SQL Concepts Demonstrated](#-sql-concepts-demonstrated)
- [Future Improvements](#-future-improvements)
- [Author](#-author)

---

## 📌 Project Overview

The Student Management System is a database solution designed to organize and manage essential academic information within an educational institution.

The database provides a structured way to store and maintain information about:

- Student registration and personal details.
- User login information.
- Parent and guardian details.
- Teacher information.
- Class assignments.
- Academic subjects.
- Subject tutors and teaching assignments.

The database uses relational structures and foreign key constraints to maintain relationships and data integrity across different entities.

## 🚀 Key Features

### 👨‍🎓 Student Management
- Store student personal information.
- Maintain student registration details.
- Assign students to specific classes.
- Associate students with their parent or guardian records.
- Maintain unique student registration IDs.

### 👨‍🏫 Teacher Management
- Store teacher personal and contact information.
- Maintain teacher registration details.
- Assign teachers as class teachers.
- Assign teachers to academic subjects.

### 👨‍👩‍👧 Parent Management
- Store father and mother information.
- Maintain parent contact details.
- Record parent occupations and email addresses.
- Associate parents with student records.

### 🏫 Class Management
- Create and manage academic classes.
- Assign teachers to classes.
- Maintain class year information.

### 📖 Subject Management
- Store academic subject information.
- Associate subjects with specific class years.
- Assign subject heads from the teacher records.

### 🔗 Subject Tutor Management
- Associate teachers with academic subjects.
- Assign tutors to specific classes.
- Maintain teaching assignment relationships.

### 🔐 User Management
- Store user account information.
- Maintain login credentials and registration dates.
- Store user email addresses and personal details.

---

## 🗄️ Database Structure

**Database Schema:** `student_management`

The project consists of seven relational tables:

| Table Name | Description |
|---|---|
| `user_login` | Stores user account and login information |
| `parent_details` | Stores student parent and guardian information |
| `teachers` | Stores teacher information |
| `class_details` | Stores class information and assigned class teachers |
| `student_details` | Stores student information and class assignments |
| `subject` | Stores academic subject information |
| `subject_tutors` | Manages teacher and subject assignments |

## 📊 Database Tables

### 1. User Login (`user_login`)

Stores user account information.

| Column | Data Type | Constraint |
|---|---|---|
| user_id | TEXT | Primary Key |
| user_password | TEXT | - |
| first_name | TEXT | - |
| last_name | TEXT | - |
| sign_up_on | DATE | - |
| email_id | TEXT | - |

### 2. Parent Details (`parent_details`)

Stores father and mother information associated with students.

Includes:
- Parent ID (Primary Key).
- Father's first name, last name, email, mobile number, and occupation.
- Mother's first name, last name, email, mobile number, and occupation.

### 3. Teachers (`teachers`)

Stores teacher information and registration details.

| Column | Data Type | Constraint |
|---|---|---|
| teacher_id | TEXT | Primary Key |
| first_name | TEXT | - |
| last_name | TEXT | - |
| date_of_birth | DATE | - |
| email_id | TEXT | - |
| contact | TEXT | - |
| registration_date | DATE | - |
| registration_id | TEXT | Unique |

### 4. Class Details (`class_details`)

Stores academic class information and class teacher assignments.

| Column | Data Type | Constraint |
|---|---|---|
| class_id | TEXT | Primary Key |
| class_teacher | TEXT | Foreign Key |
| class_year | TEXT | - |

### 5. Student Details (`student_details`)

Stores student personal information, registration details, and relationships with classes and parents.

| Column | Data Type | Constraint |
|---|---|---|
| student_id | TEXT | Primary Key |
| first_name | TEXT | - |
| last_name | TEXT | - |
| date_of_birth | DATE | - |
| class_id | TEXT | Foreign Key |
| roll_no | TEXT | - |
| email_id | TEXT | - |
| parent_id | TEXT | Foreign Key |
| registration_date | DATE | - |
| registration_id | TEXT | Unique |

### 6. Subject (`subject`)

Stores academic subject information and subject head assignments.

| Column | Data Type | Constraint |
|---|---|---|
| subject_id | TEXT | Primary Key |
| subject_name | TEXT | - |
| class_year | TEXT | - |
| subject_head | TEXT | Foreign Key |

### 7. Subject Tutors (`subject_tutors`)

Manages the relationships between subjects, teachers, and classes.

| Column | Data Type | Constraint |
|---|---|---|
| row_id | SERIAL | Primary Key |
| subject_id | TEXT | Foreign Key |
| teacher_id | TEXT | Foreign Key |
| class_id | TEXT | Foreign Key |

---

## 🔗 Database Relationships

The database uses primary keys and foreign keys to establish relationships between tables.

| Parent Table | Referencing Table | Relationship |
|---|---|---|
| teachers | class_details | Class teacher assignment |
| class_details | student_details | Student class assignment |
| parent_details | student_details | Parent-student association |
| teachers | subject | Subject head assignment |
| subject | subject_tutors | Subject tutor assignment |
| teachers | subject_tutors | Teacher tutor assignment |
| class_details | subject_tutors | Class tutor assignment |

These relationships help maintain referential integrity and organize academic information consistently.

## ⚙️ Installation and Setup

Follow these steps to create the database and execute the SQL script.

### Prerequisites

Ensure you have installed:

- PostgreSQL
- pgAdmin 4 (optional)
- SQL editor or PostgreSQL command-line tools

### 1. Clone the Repository

```bash
git clone <repository-url>
```

Navigate to the project directory:

```bash
cd <project-folder>
```

### 2. Create a PostgreSQL Database

Open PostgreSQL or pgAdmin and create a database.

```sql
CREATE DATABASE student_management_db;
```

### 3. Connect to the Database

Using PostgreSQL command-line tools:

```bash
psql -U postgres -d student_management_db
```

### 4. Execute the SQL Script

Run the SQL file containing the database schema.

```bash
psql -U postgres -d student_management_db -f student_management.sql
```

Alternatively, open the SQL file in pgAdmin Query Tool and execute the script.

### 5. Verify Database Creation

Check whether the schema was created:

```sql
SELECT schema_name
FROM information_schema.schemata
WHERE schema_name = 'student_management';
```

View the tables:

```sql
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'student_management';
```

---

## 💡 SQL Concepts Demonstrated

This project demonstrates practical PostgreSQL and relational database concepts, including:

- **Schema Management:** Creating and managing database schemas.
- **DDL (Data Definition Language):** Using `CREATE`, `DROP`, and other database definition statements.
- **Primary Keys:** Uniquely identifying records.
- **Foreign Keys:** Establishing relationships between tables.
- **Unique Constraints:** Preventing duplicate registration IDs.
- **Serial Data Types:** Automatically generating sequential identifiers.
- **Referential Integrity:** Maintaining valid relationships between related records.
- **Relational Database Design:** Organizing academic data into related tables.

## 🔮 Future Improvements

Potential enhancements for this project include:

- Add attendance management.
- Implement student grade and examination records.
- Add course enrollment management.
- Introduce academic semester management.
- Add database views for academic reports.
- Implement stored procedures and triggers.
- Add role-based access control.
- Improve data validation and enforce additional constraints.

## 🎯 Learning Objectives

Through this project, the following database development skills are demonstrated:

- Understanding relational database design.
- Creating structured PostgreSQL schemas.
- Designing tables with appropriate data types.
- Implementing primary and foreign key relationships.
- Applying database constraints.
- Organizing academic information efficiently.
- Understanding referential integrity.

## 👨‍💻 Author

**Muleta Sisay**

Haramaya University

