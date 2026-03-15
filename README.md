# 📒 Address Book System in C

## 📌 Overview
The **Address Book System** is a console-based application developed in the **C programming language** that allows users to efficiently manage contact information. The system keeps track of contacts by storing **name, mobile number, and email address**, and provides functionality to **add, view, search, edit, store, and delete contacts**.

The program uses a **menu-driven interface** that allows users to interact with the system through simple console options. All contacts are stored in a file so that data is **preserved even after the program terminates**. When the application starts again, the saved contacts are automatically loaded.

This project demonstrates the practical implementation of several important **C programming concepts** such as **pointers, functions, structures, input validation, file handling, and menu-driven programming**.

---

# ✨ Features

## ➕ Add Contact
- Add a new contact by providing:
  - Name
  - Mobile number
  - Email address
- The system validates all inputs before storing them.

## 🔍 Search Contact
Users can search for contacts using:
- 👤 Name  
- 📱 Mobile number  
- 📧 Email address  

## ✏️ Edit Contact
Existing contacts can be modified by editing:
- Name
- Mobile number
- Email address

## ❌ Delete Contact
Users can remove contacts from the address book using:
- Name
- Mobile number
- Email address

## 📋 List All Contacts
Displays all saved contacts stored in the address book.

## 💾 Save Contacts
All contacts are stored in a file so that they **remain available even after the program closes**.

## 🔄 Load Contacts
When the program starts, it automatically **loads all previously saved contacts**.

## 🚪 Exit Application
Allows the user to safely exit the program.

---

# ✅ Input Validation

To maintain **data integrity**, strict validation rules are implemented:

### 👤 Name Validation
- Names must contain **only alphabets and spaces**.

### 📱 Mobile Number Validation
- Must contain **exactly 10 digits**.
- Must start with **6, 7, 8, or 9**.

### 📧 Email Validation
- Must follow a **valid email format**.
- Must end with **“.com”**.

### 🔒 Duplicate Protection
- The system ensures that **no two contacts have the same mobile number or email address**.

---

# ⚠️ Error Handling
The application provides **clear error messages and success notifications**.  
Messages are displayed with **color-coded output** to improve readability and user interaction.

---

# 🧠 Concepts Used

This project demonstrates several fundamental **C programming concepts**, including:

- 🧩 Structures
- 🔁 Functions
- 📍 Pointers
- 📂 File Handling
- ✔ Input Validation
- 📜 Standard I/O operations
- 📋 Menu-driven program design

---

# 🏗 Project Implementation Details

The project is implemented using **standard C programming features**, without using advanced Abstract Data Types (ADTs) such as linked lists. Instead, it focuses on core C concepts including:

- Command line interaction
- Input parsing
- File operations
- Data validation
- Modular function design

As an advanced extension, the project can be enhanced using **ADTs like linked lists and more efficient search algorithms** for better performance and optimal resource usage.

---

# 📑 Example Menu Interface

---

# 🎯 Learning Outcomes

By implementing this project, the following programming skills are strengthened:

- Understanding **structured data using structures**
- Designing **modular programs using functions**
- Implementing **file-based data storage**
- Performing **input validation and parsing**
- Building **menu-driven CLI applications**
- Applying **pointers and memory handling**

---

# 🚀 Applications
This type of system can be used for:
- Personal contact management
- Basic CRM systems
- Learning **data handling in C**
- Understanding **file persistence in applications**

---

# 👨‍💻 Author
**Pranav Prasad**
