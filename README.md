# 🚀 Productivity Management System

> A feature-rich, command-line based Python application designed to help users efficiently manage daily tasks, track productivity metrics, and visualize workflow analytics using Pandas and Matplotlib.

---

## 📋 Table of Contents
- [About the Project](#-about-the-project)
- [Key Features](#-key-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Prerequisites & Installation](#-prerequisites--installation)
- [How to Run](#-how-to-run)
- [Menu Guide](#-menu-guide)
- [Data Persistence](#-data-persistence)

---

## 🎯 About the Project
The **Productivity Management System** is built as a Python capstone project to demonstrate core programming logic, data structures, file handling, and external data visualization libraries. It provides a structured, menu-driven interface for complete task lifecycle management.

---

## ✨ Key Features

1. **Add New Task:** Create tasks with custom names, detailed descriptions, categories (*Academic, Personal, Project*), priorities (*High, Medium, Low*), deadlines, and statuses (*Completed, Pending, In Progress*).
2. **View All Tasks:** Display a formatted list of all active and recorded tasks in the system.
3. **Update Task:** Modify task statuses or priorities dynamically on the fly.
4. **Delete Task:** Remove unwanted or completed tasks safely from the record.
5. **Search Task:** Instantly look up tasks by keyword matching their name or category.
6. **Productivity Report:** Powered by **Pandas** to calculate total task metrics, completion rates, and category-wise distributions.
7. **Visual Charts:** Generates clean **Matplotlib** graphs—including a status distribution pie chart and a category breakdown bar chart.
8. **Exit & Save:** Safely exit the application with automatic local data saving.

---

## 🛠️ Tech Stack

* **Language:** Python 3.x 🐍
* **Data Analysis:** Pandas 🐼
* **Data Visualization:** Matplotlib 📊
* **Data Storage:** JSON (JavaScript Object Notation) 🗂️

---

## 📂 Project Structure

```text
productivity-management-system/
│
├── main.py              # Main application script with menu logic & core functions
├── requirements.txt     # External dependencies list (pandas, matplotlib)
├── .gitignore           # Git ignore file for cache and local database
├── tasks.json           # Local database file (auto-generated on first task creation)
└── README.md            # Project documentation
```

---

## ⚙️ Prerequisites & Installation

Make sure you have **Python** installed on your system. 

1. Clone the repository:
   ```bash
   git clone [https://github.com/your-username/productivity-management-system.git](https://github.com/your-username/productivity-management-system.git)
   cd productivity-management-system
   ```

2. Install the required external libraries:
   ```bash
   pip install -r requirements.txt
   ```

---

## 🚀 How to Run

Execute the main script from your terminal or command prompt:

```bash
python main.py
```

---

## 💡 Menu Guide

| Option | Action | Description |
| :--- | :--- | :--- |
| **1** | Add New Task | Enter title, category, priority, deadline, and status. |
| **2** | View All Tasks | View all currently logged tasks in detail. |
| **3** | Update Task | Modify status or priority for any specific task number. |
| **4** | Delete Task | Remove a task permanently from the list. |
| **5** | Search Task | Find tasks quickly using name or category keywords. |
| **6** | View Report | Analyze productivity trends and completion rates via Pandas. |
| **7** | Generate Charts | Open Matplotlib visual graphs for status & categories. |
| **8** | Exit | Close the application safely. |

---

## 💾 Data Persistence
The system uses a local `tasks.json` file to store all task records automatically. Your data remains saved even after closing the program or restarting your terminal.

---
*Developed with ❤️ as a Python Capstone Project.*
