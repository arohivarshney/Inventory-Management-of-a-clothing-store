# Clothing Store Inventory Management System

### Python + MySQL | Database Management System Project

A database-driven inventory management system designed to manage a clothing store's products, shopping cart, stock availability, and checkout operations.

The project uses **Python** for application logic and **MySQL** for database management, allowing product information and inventory records to be managed efficiently.

## Project Overview

Managing clothing inventory manually can lead to stock errors, inefficient product tracking, and difficulties during checkout.

This project provides a system where users can browse available clothing items, filter and sort products, manage their shopping cart, and complete purchases while maintaining accurate inventory records.

## Features

- **Product Management:** Store product details including ID, name, size, color, price, brand, and availability.
- **Product Filtering:** Filter products based on available attributes.
- **Product Sorting:** Organise products according to selected criteria.
- **Shopping Cart:** Add, remove, and update items in the cart.
- **Stock Verification:** Check product availability before processing purchases.
- **Checkout System:** Process purchases and update inventory accordingly.
- **Database Integration:** Maintain product and cart information using MySQL.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Application logic |
| MySQL | Database management |
| SQL | Database queries and operations |

## Database Design

The project uses a MySQL database with an `inventory` table to manage clothing products and shopping cart quantities.

| Column | Description |
|---|---|
| ProductCode | Product identifier |
| SubProductCode | Product variant identifier |
| ProductCategory | Clothing category |
| Brand | Brand name |
| Color | Product colour |
| Size | Available clothing size |
| Quantity | Available stock |
| cart | Quantity added to cart |

SQL queries are used to retrieve products, apply filters, sort inventory, manage cart quantities, and update stock during checkout.

**Cart Table**
- Maintains shopping cart entries
- Supports adding, removing, and updating cart contents

## Project Workflow

1. Retrieve product information from the database.
2. Display available clothing products.
3. Allow users to filter and sort products.
4. Add selected products to the shopping cart.
5. Update or remove cart entries when required.
6. Verify stock availability during checkout.
7. Process purchases and update inventory.

## Project Structure

```text
Inventory-Management-of-a-clothing-store/
│
├── ArohiProjectSQL.py
├── export.sql
├── Project flow diagram.png
├── Arohi Varshney Inventory Management Reference Document.docx
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/arohivarshney/Inventory-Management-of-a-clothing-store.git
cd Inventory-Management-of-a-clothing-store
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Set Up MySQL

- Install and start MySQL Server.
- Import the provided `export.sql` file into MySQL.
- Configure your database connection credentials in the Python application.

### 4. Run the Application

```bash
python ArohiProjectSQL.py
```

### Prerequisites

- Python 3.x
- MySQL Server
- MySQL Connector for Python
## Learning Outcomes

Through this project, I explored:

- Relational database design
- SQL queries and database operations
- Python-MySQL connectivity
- Inventory management logic
- Data validation and stock handling
- Implementation of a basic shopping cart and checkout workflow

---
## System Architecture

The project follows a simple Python-MySQL architecture.

1. **User Interface:** Users interact with the application through the Python program.
2. **Application Logic:** Python handles product searches, filtering, sorting, cart operations, and checkout.
3. **Database Layer:** MySQL stores product information and inventory quantities.
4. **Data Retrieval:** SQL queries retrieve and update information in the database.
5. **Inventory Updates:** Stock quantities are updated as part of the checkout process.

### Application Flow

```text
       User
        |
        v
  Python Application
        |
        v
  Product Operations
        |
        v
   MySQL Database
        |
        v
  Inventory Updates
        |
        v
     Checkout
```
## Project Flow Diagram

![Project Flow Diagram](Project%20flow%20diagram.png)

**Developed by Arohi Varshney**
