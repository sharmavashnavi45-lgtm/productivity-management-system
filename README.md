<div align="center">

# ⚡ Productivity Management System

**Turn daily chaos into structured, data-driven execution.**  
*A Python CLI Capstone Project powered by JSON persistence, Pandas analytics, Matplotlib visual dashboards, and robust exception handling.*

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Analytics-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visuals-11557c?style=for-the-badge)
![Status](https://img.shields.io/badge/Build-Passing-2ea44f?style=for-the-badge)

</div>

---

## 🎯 About the Project

The **Productivity Management System** bridges daily task execution with personal analytics. It provides a structured, menu-driven command-line interface for complete task lifecycle management while calculating performance metrics, rendering colorful visual charts, and handling runtime exceptions safely.

---

## ✨ Core Features & Modules

| Module | Feature | Description |
| :--- | :--- | :--- |
| **Task Engine** | **Full CRUD Operations** | Add, view, update status/priority, and delete tasks with instant disk sync. |
| **Smart Search** | **Keyword Filtering** | Case-insensitive instant lookup matching task names and categories. |
| **Storage Layer** | **JSON Persistence** | Auto-creates and safely loads `tasks.json` with robust file-read error handling. |
| **Analytics** | **Pandas Report** | Computes total tasks, completion rates (`%`), and category-wise distributions. |
| **Visualizer** | **Colorful Matplotlib Graphs** | Renders dynamic colorful status distribution (Pie chart) and category breakdown (Bar chart). |

---

## 📊 Graphs & Visual Analytics (Option 7)

Powered by **Matplotlib**, the system converts your task dataset into colorful interactive visual charts to help you evaluate your workflow balance at a glance:
* **Task Status Distribution (Pie Chart):** Visualizes the exact proportion of *Completed*, *Pending*, and *In Progress* tasks using vibrant color palettes and drop shadows.
* **Category Breakdown (Bar Chart):** Plots a clean colorful bar graph comparing task volume across different categories (*Academic*, *Personal*, *Project*).
* **Graceful Exit:** Closing the chart window instantly restores the main application menu without crashing the session.

---

## 🧪 Testing & Exception Handling Summary

| Test ID | Test Case | Input Given | Expected & Observed Outcome | Status |
| :---: | :--- | :--- | :--- | :---: |
| **TC-01** | Valid Task Entry | "Python Study", Academic, High, Pending | Saved to `tasks.json` with auto-assigned structure | ✅ Pass |
| **TC-02** | Invalid Input Type | Text in numeric or choice fields | Caught by validation loops; clean error printed | ✅ Pass |
| **TC-03** | Boundary Check | Out of range selection or empty fields | Rejected; enforces proper category and priority limits | ✅ Pass |
| **TC-04** | Invalid Task ID/Index | "xyz" or 999 in Update/Delete | Handled gracefully without crashing session | ✅ Pass |
| **TC-05** | Invalid Menu Choice | 9 at main menu prompt | Prompts user to enter a valid number from 1 to 8 | ✅ Pass |

---

## 🛡️ Exception Handling & Error Management

To ensure high reliability and prevent sudden application crashes, the system incorporates robust error handling across critical user inputs and file I/O operations:
* **JSON Corruption Recovery (`json.JSONDecodeError`):** If the `tasks.json` file gets accidentally corrupted or emptied incorrectly, the loader catches the exception, prints a clear warning, and safely initializes an empty list so the app continues running.
* **Menu Choice Validation:** Non-numeric entries or invalid menu options (`< 1` or `> 8`) are safely intercepted by conditional checks and handled with clean error prompts.
* **Index & Type Safety (`ValueError`):** Task update and deletion menus catch invalid numbers (e.g., entering text instead of an integer or picking a non-existent task index) and guide the user back gracefully.

---

## 💡 Detailed Menu Guide

| Option | Menu Action | Description & Usage |
| :---: | :--- | :--- |
| **1** | **Add New Task** | Enter task name, description, category (*Academic, Personal, Project*), priority (*High, Medium, Low*), deadline, and status. |
| **2** | **View All Tasks** | Display a beautifully formatted list of all saved tasks in the system. |
| **3** | **Update Task** | Select a task number to dynamically update its status or priority on the fly. |
| **4** | **Delete Task** | Remove unwanted or completed tasks safely from your task record. |
| **5** | **Search Task** | Instantly search and filter tasks by typing their name or category keyword. |
| **6** | **View Productivity Report** | Analyze your overall workflow trends, task counts, and completion percentage via Pandas. |
| **7** | **Generate Charts** | Open clean colorful Matplotlib visual graphs for status distribution and category breakdown. |
| **8** | **Exit** | Safely close the application with automatic local data saving. |

---

## 🏗️ System Architecture & Workflow

1. **Startup (`load_tasks`)** → Checks for `tasks.json`, handles potential read exceptions, and loads existing records into memory.
2. **Interactive Loop (`main`)** → Routes user choices (`1–8`) with input validation so invalid keys never crash the app.
3. **Auto-Save (`save_tasks`)** → Every add, update, or delete immediately writes formatted JSON (`indent=4`) to disk.
4. **Data Pipeline (`Pandas` + `Matplotlib`)** → Converts raw task dictionaries into a DataFrame on demand for statistical summaries and visual plots.

---

## 📂 Repository Layout

```text
productivity-management-system/
├── main.py              # Core CLI engine, CRUD logic, Pandas & Matplotlib modules
├── requirements.txt     # Project dependencies (pandas, matplotlib)
├── .gitignore           # Excludes __pycache__/ and local tasks.json
├── tasks.json           # Auto-generated local database (created on first run)
└── README.md            # Project documentation
