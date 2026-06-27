# 📀 CD & DVD Store Management System

## Overview

CD & DVD Store Management System is a Python and MySQL-based application developed to manage customer accounts, CD/DVD product information, online orders, and customer feedback. The system provides a simple menu-driven interface for users to browse products, create accounts, place orders, and manage store records.

---

## Features

### 🔐 User Authentication

* Create New Account
* User Login
* Customer Information Storage
* Secure User Identification

### 📀 CD Management

* Add CD Details
* Store Movie Information
* Filter by:

  * Language
  * Genre
  * Release Year
* Maintain Customer Cart Records

### 💿 DVD Management

* Store DVD Product Details
* Track Model Information
* Version Management
* Price Range Selection

### 🛒 Online Ordering

* Place CD Orders
* Place DVD Orders
* Customer Information Collection
* Order Tracking

### ⭐ Customer Feedback

* Store Customer Ratings
* Save Customer Preferences
* Maintain Purchase Records

---

## Technology Stack

| Technology        | Purpose                 |
| ----------------- | ----------------------- |
| Python            | Application Development |
| MySQL             | Database Management     |
| MySQL Connector   | Database Connectivity   |
| Time Module       | Date & Time Display     |
| Console Interface | User Interaction        |

---

## Project Structure

CD-DVD-Store-Management-System/

├── p1.py
│   ├── Main Application
│   ├── Login System
│   ├── Account Creation
│   ├── Online Ordering
│   └── Product Management
│
├── login.py
│   └── User Registration Module
│
├── cd_table.py
│   └── CD Details Table Creation
│
├── dvd.py
│   └── DVD Details Table Creation
│
├── online.py
│   └── Online Orders Table Creation
│
├── cd_table2.py
│   └── Login Table Creation
│
├── time.py
│   └── Date Display Utility
│
└── README.md

---

## Database Configuration

### Database Name

```sql
dvd
```

---

### Table: login_id

| Column  | Type              |
| ------- | ----------------- |
| user_id | INT (Primary Key) |
| passwd  | INT               |
| name    | VARCHAR(65)       |

---

### Table: cd_details

| Column          | Type        |
| --------------- | ----------- |
| year_of_release | INT         |
| type_of_movie   | VARCHAR(65) |
| movie_name      | VARCHAR(65) |
| language        | VARCHAR(56) |

---

### Table: dvd_detail

| Column       | Type        |
| ------------ | ----------- |
| dvd_model    | VARCHAR(65) |
| dvd_name     | VARCHAR(56) |
| version      | INT         |
| range_of_amt | INT         |

---

### Table: online

| Column        | Type         |
| ------------- | ------------ |
| customer_name | VARCHAR(100) |
| age           | INT          |
| mobile_number | INT          |
| cd_or_dvd     | VARCHAR(65)  |
| rating        | INT          |

---

## Installation

### Step 1: Install Python

Download Python:

https://www.python.org/downloads/

### Step 2: Install MySQL

Download MySQL Server:

https://www.mysql.com/downloads/

### Step 3: Install MySQL Connector

```bash
pip install mysql-connector-python
```

---

## Database Setup

Create the database manually:

```sql
CREATE DATABASE dvd;
USE dvd;
```

Run the following files one time:

```bash
python cd_table.py
python cd_table2.py
python dvd.py
python online.py
```

These scripts create all required tables.

---

## Running the Project

Start the main application:

```bash
python p1.py
```

---

## Application Workflow

### Main Menu

```text
1. Login
2. Create Account
3. Exit
```

### After Login

```text
4. Online Order
5. CD Details
6. DVD Details
7. Job Opportunities
```

---

## CD Categories

Available movie categories include:

* Horror
* Comedy
* Action
* Inspiration
* Sentimental

Users can select:

* Release Year
* Language
* Movie Type
* Movie Name

---

## DVD Ordering

Users can provide:

* DVD Model
* DVD Company Name
* Version Required
* Expected Budget Range

The system stores customer preferences for future processing.

---

## Future Enhancements

* GUI using Tkinter
* Online Payment Gateway
* Product Search Feature
* Admin Dashboard
* Inventory Management
* Order Tracking System
* Customer Purchase History
* PDF Invoice Generation
* Email Notifications
* Product Recommendation System

---

## Academic Information

**Project Title:** CD & DVD Store Management System

**Category:** Database Management System (DBMS)

**Language:** Python

**Database:** MySQL

**Type:** Console-Based Application

---

## Developed By

**Aditya Prakash Purohit**

B.Tech Student

Python Developer | Database Management Enthusiast

---

## License

This project is developed for educational and academic purposes.

You are free to use, modify, enhance, and learn from this project.
