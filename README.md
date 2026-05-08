# Event Management System

## Overview

The Event Management System is a web-based application developed using Java, JSP, Servlets, MySQL, and Apache Tomcat. The project helps users browse events, book events online, submit reviews, and send enquiries.

This project follows the MVC (Model View Controller) architecture for better code organization and maintainability.

---

# Features

## User Features

* User Registration and Login
* Browse Available Events
* Event Booking System
* Submit Reviews and Ratings
* Send Enquiries
* View Event Details

## Admin Features

* Add New Events
* Manage Event Details
* View Bookings
* Manage Customers
* View Reviews and Enquiries

---

# Technologies Used

## Frontend

* HTML
* CSS
* JavaScript
* JSP

## Backend

* Java
* Servlet
* JDBC

## Database

* MySQL

## Server

* Apache Tomcat

## Architecture

* MVC Architecture

---

# Software Requirements

* Java JDK 17 or 21
* Eclipse IDE
* Apache Tomcat 9/10
* MySQL Server
* MySQL Workbench

---

# Project Structure

```
Event/
│
├── src/
├── build/
├── src/main/webapp/
│   ├── WEB-INF/
│   ├── css/
│   ├── js/
│   ├── images/
│   └── *.jsp
│
├── database/
│   └── eventstable.sql
│
└── README.md
```

---

# Database Setup

## Step 1: Create Database

Run the following query in MySQL Workbench:

```sql
CREATE DATABASE event;
USE event;
```

## Step 2: Import SQL File

Open the SQL file:

```text
eventstable.sql
```

Execute the script to create all required tables.

---

# Configure JDBC Connection

Search for:

```java
DriverManager.getConnection
```

Update the database credentials:

```java
Connection con = DriverManager.getConnection(
"jdbc:mysql://localhost:3306/event",
"root",
"your_password"
);
```

---

# Add MySQL JDBC Driver

1. Download MySQL Connector/J
2. Extract the ZIP file
3. Copy:

```text
mysql-connector-j-x.x.x.jar
```

into:

```text
src/main/webapp/WEB-INF/lib
```

---

# How to Run the Project

## Step 1

Import project into Eclipse:

```text
File → Import → Existing Projects into Workspace
```

## Step 2

Add Apache Tomcat Server.

## Step 3

Run project:

```text
Right Click Project → Run As → Run on Server
```

## Step 4

Open browser:

```text
http://localhost:8080/event/
```

---

# MVC Architecture Used

## Model

Handles database operations using JDBC.

## View

JSP pages for frontend UI.

## Controller

Servlets handle requests and responses.

---

# Screenshots

Add your project screenshots here.

Example:

* Home Page
* Login Page
* Event Booking Page
* Admin Dashboard

---

# Future Enhancements

* Online Payment Integration
* Email Notifications
* QR Ticket Generation
* Event Analytics Dashboard
* Mobile Responsive UI
* Cloud Deployment

---

# Learning Outcomes

* Understanding MVC Architecture
* JDBC Database Connectivity
* Java Web Application Development
* Session Management
* Servlet and JSP Integration
* Apache Tomcat Configuration

---

# Author

Raghu Nandan N

Final Year CSE Student

Government Engineering College, KR Pete, Mandya

---

# License

This project is developed for educational purposes.
