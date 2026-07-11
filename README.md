# 🍔 Foodie-Kart

[![Hosted App](https://img.shields.io/badge/Hosted-InfinityFree-brightgreen?style=for-the-badge)](https://foodkart.42web.io/?i=1)
[![PHP](https://img.shields.io/badge/Language-PHP-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Bootstrap](https://img.shields.io/badge/Styling-Bootstrap_5-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)

An advanced, responsive, and feature-rich full-stack **Restaurant & Table Reservation Web Application** built using **PHP, JavaScript, and MySQL**. Foodie-Kart brings a premium, modern dining experience online, allowing users to explore curated menus, order dishes dynamically, sign up for verification-token accounts, and book dining tables with real-time validation constraints.

🔗 **Live Demonstration:** [https://foodkart.42web.io/](https://foodkart.42web.io/?i=1)

---

## 🌟 Key Features

*   **⚡ Dynamic Food Menu:** Explore a categorized food menu (Featured Dishes, Appetizers, Main Course, Desserts) fetched dynamically from the database.
*   **🛒 AJAX-powered Shopping Cart:** Add or remove dishes to/from the shopping cart instantly without page reloads, using clean asynchronous requests.
*   **📅 Intelligent Table Reservation:** A fully validated booking portal where users can reserve a table. Built-in JS constraints restrict booking dates to within 10 days from today and enforce valid 12-hour formatting.
*   **🔒 Secure User Authentication:** Sign up and login modules featuring bcrypt-hashed passwords (`password_hash`), form validation, and a real-time password strength meter.
*   **📬 Contact & Messaging Service:** A dedicated communication channel that logs user inquiries directly into the database.
*   **📋 Orders & Bookings Tracking:** Structured databases to store user orders, specific order items (quantities and itemized pricing), and table reservation statuses.

---

## 📸 Application Screenshots

### 🏠 Landing & Hero Page
A visually striking hero section styled with premium typography, custom gradients, and scroll animations (AOS).
![Home Page](assets/home.png)

---

### 🍽️ Dynamic Food Menu & Ordering
Categorized dishes (with descriptions, imagery, and pricing) that users can order instantly.
![Food Menu](assets/menu.png)

---

### 📅 Real-Time Table Reservation
A smart table booking form with validation checks on date ranges and guest counts.
![Table Reservation](assets/booking.png)

---

### 🔐 Secure Sign-Up & Login
Forms with modern input groups, error handling, and client-side password strength evaluation.
<p align="center">
  <img src="assets/signup.png" width="49%" alt="Sign Up" />
  <img src="assets/login.png" width="49%" alt="Login" />
</p>

---

### 📞 Contact & Support Interface
A simple contact portal for users to send feedback and messages directly to management.
![Contact Us](assets/contact.png)

---

## 📐 System Architecture

The following diagram illustrates the client-server interaction model, database queries, and static asset delivery:

```mermaid
sequenceDiagram
    autonumber
    actor User as Client (Browser)
    participant Server as Apache Server (PHP)
    participant Database as MySQL Database

    User->>Server: HTTP Request (Home/Menu/Booking/Login)
    activate Server
    Server->>Server: Process Sessions & Cookies
    
    rect rgb(240, 248, 255)
        note right of Server: Database Operations (if needed)
        Server->>Database: SQL Query (Select Menu / Insert Booking)
        activate Database
        Database-->>Server: Query Results (Data/Confirmation)
        deactivate Database
    end

    Server-->>User: Rendered HTML5 + CSS3 + Bootstrapped View
    deactivate Server

    rect rgb(255, 240, 245)
        note left of User: Client-Side Interactivity (JS)
        User->>Server: Asynchronous Cart Update (fetch API)
        Server->>Database: Save Cart/Order details
        Server-->>User: JSON Status Response
    end
```

---

## 🗂️ Database Schema (ER Diagram)

Foodie-Kart utilizes a relational MySQL schema. Below is the ER diagram representing the tables and their corresponding foreign key relationships:

```mermaid
erDiagram
    users {
        int id PK
        varchar email UNIQUE
        varchar password
        timestamp created_at
        int user_id
    }
    
    bookings {
        int id PK
        varchar name
        varchar email
        int people
        date reservation_date
        time reservation_time
        text special_requests
        datetime booking_time
        varchar status
        int user_id FK
    }

    orders {
        int id PK
        int user_id FK
        decimal total_price
        datetime created_at
    }

    order_items {
        int id PK
        int order_id FK
        varchar item_name
        decimal item_price
        int item_quantity
    }

    menu_items {
        int id PK
        varchar name
        text description
        decimal price
        varchar image_url
        varchar category
    }

    contact_us {
        int id PK
        varchar name
        varchar email
        text message
        timestamp submitted_at
    }

    users ||--o{ bookings : "makes"
    users ||--o{ orders : "places"
    orders ||--|{ order_items : "contains"
```

---

## 🛠️ Technology Stack

*   **Frontend (UI/UX):**
    *   **HTML5** & **CSS3** for structural layout and core design tokens.
    *   **Bootstrap 5** for modern UI components, flexbox layouts, and grids.
    *   **JavaScript (ES6+)** for asynchronous form validations, modal state handling, and dynamic cart AJAX updates.
    *   **AOS (Animate On Scroll)** for premium scroll-triggered page entrance transitions.
    *   **Google Fonts** (Lobster for elegant headings, Arial/Outfit sans-serif for UI clarity).
*   **Backend (Core Logic):**
    *   **PHP 8.x** for server-side processing, secure SQL prepared statements, and session tracking.
*   **Database:**
    *   **MySQL / MariaDB** for persistent relational storage.

---

## 🚀 Setup & Installation Guide

Follow these steps to run the Foodie-Kart application locally:

### 1. Prerequisites
Ensure you have a local web server environment installed:
*   [XAMPP](https://www.apachefriends.org/) (includes Apache, MySQL, PHP) or WAMP.

### 2. Clone the Repository
Clone this repository to your local server directory (`htdocs` for XAMPP):
```bash
git clone https://github.com/nobii24/Foodie-Kart.git
```

### 3. Database Initialization
1.  Start **Apache** and **MySQL** in your XAMPP Control Panel.
2.  Open your browser and navigate to **phpMyAdmin** (`http://localhost/phpmyadmin`).
3.  Create a new database named `foodwebsite`.
4.  Select the `foodwebsite` database, click on the **Import** tab.
5.  Choose the `foodwebsite.sql` file present in the project root directory.
6.  Click **Go** (or Import) to execute and seed the database.

### 4. Configuration
Review the database credentials in `db_connection.php`. Adjust them if your MySQL server uses a password:
```php
$servername = "localhost";
$username = "root";
$password = ""; // Default empty password for XAMPP
$dbname = "foodwebsite";
```

### 5. Running the Application
Access the app by opening your browser and visiting:
`http://localhost/Foodie-Kart/index.php` (or path matching your subfolder configuration).

---

## 📄 License & Contact
This project is open-source. For inquiries or feedback, contact:
*   **Sameer Patel** (MCA student at RV College of Engineering)
*   **GitHub:** [@nobii24](https://github.com/nobii24)
