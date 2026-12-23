######## Industrial Production Management System ###########

# Project Overview

The **Industrial Production Management System** is a Python-based project designed to manage and monitor the production process in a manufacturing company.

This project helps manage customer orders, raw material availability, production batches, quality inspections, and finished goods dispatch.

The main purpose of this project is to make industrial production management easier, organized, and more efficient.

# Project Objectives

- Manage customer orders.
- Check raw material availability before production.
- Create and track production batches.
- Perform quality inspections.
- Calculate rejected and accepted production quantities.
- Dispatch finished goods.
- Generate daily production reports.
- Monitor remaining raw material stock.

# Technologies Used

- **Programming Language:** Python
- **Platform:** Jupyter Notebook
- **Concepts Used:**
  - Variables and Data Types
  - Lists and Dictionaries
  - Functions
  - Conditional Statements (if-elif-else)
  - While Loop and For Loop
  - User Input and Output
  - Keyword Arguments (`**kwargs`)
  - Variable-Length Arguments (`*args`)
  - Arithmetic Operators

# Main Features

 1. Add Customer Order
- Enter customer name.
- Select product name.
- Enter order quantity.
- Enter due date.
- Automatically generates an Order ID.

 2. View All Orders
- Displays all customer orders.
- Shows Order ID, customer name, product, quantity, and due date.

 3. Check Raw Material Availability
- Checks the required raw material for a selected product.
- Compares required material with available stock.
- Displays material shortage if stock is insufficient.

4. Create Production Batch
- Select an existing customer order.
- Enter planned production quantity.
- Checks remaining order quantity.
- Verifies raw material availability.
- Records produced quantity.
- Updates raw material stock.
- Generates a Batch ID.

 5. Quality Inspection
- Enter the batch ID.
- Enter rejected production quantity.
- Calculates rejection percentage.
- Calculates accepted production quantity.
- Updates batch status:
  - **ACCEPTED:** Rejection percentage is 5% or less.
  - **QUALITY HOLD:** Rejection percentage is greater than 5%.

 6. Dispatch Finished Goods
- Only accepted batches can be dispatched.
- Checks available finished goods.
- Prevents dispatching more than the available quantity.
- Generates a Dispatch ID.

 7. Daily Production Report
Displays:
- Total orders received.
- Total customer order quantity.
- Total planned production.
- Total produced quantity.
- Total rejected quantity.
- Accepted production.
- Batches on quality hold.
- Dispatch completed.
- Finished goods available.
- Pending dispatch.
- Remaining raw material stock.

# Products and Raw Materials

The project includes three products:

| Product | Raw Material | Material Required |
|---|---|---|
| Coupling A | Steel Rod | 0.5 kg/unit |
| Bracket B | Steel Sheet | 0.3 kg/unit |
| Housing C | Aluminium | 0.8 kg/unit |

# Initial Raw Material Stock

| Raw Material | Available Stock |
|---|---:|
| Steel Rod | 500 kg |
| Steel Sheet | 300 kg |
| Aluminium | 400 kg |

# How to Run the Project

1. Download or clone this repository.
2. Open the project in Jupyter Notebook.
3. Make sure Python is installed on your system.
4. Open the `.ipynb` file.
5. Run the code cell.
6. Select an option from the main menu.
7. Follow the instructions displayed on the screen.

# Main Menu

```text
INDUSTRIAL PRODUCTION MANAGEMENT SYSTEM

1. Add Customer Order
2. View All Orders
3. Check Raw Material Availability
4. Create Production Batch
5. Enter Quality Inspection Result
6. Dispatch Finished Goods
7. View Daily Production Report
8. Exit
```

# Learning Outcomes

Through this project, I learned how to:

- Develop a menu-driven Python application.
- Use functions to divide a program into smaller modules.
- Manage data using lists and dictionaries.
- Apply loops and conditional statements.
- Validate user input.
- Calculate production and quality-related information.
- Manage raw material inventory.
- Understand the basic workflow of a manufacturing industry.
  
 **Thank you for visiting my project!**
