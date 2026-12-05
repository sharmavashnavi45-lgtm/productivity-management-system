<div align="center">

# ⚡ Productivity Management System

**Turn daily chaos into structured, data-driven execution.**  
*A Python CLI Capstone Project powered by JSON persistence, Pandas analytics, and Matplotlib visualizations.*

![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Analytics-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visuals-11557c?style=for-the-badge)
![Status](https://img.shields.io/badge/Build-Passing-2ea44f?style=for-the-badge)

</div>

---

## 🎯 About the Project

The **Productivity Management System** bridges daily task execution with personal analytics. It provides a structured, menu-driven command-line interface for complete task lifecycle management while calculating performance metrics and rendering visual charts instantly.

---

## ✨ Core Features & Modules

| Module | Feature | Description |
| :--- | :--- | :--- |
| **Task Engine** | **Full CRUD Operations** | Add, view, update status/priority, and delete tasks with instant disk sync. |
| **Smart Search** | **Keyword Filtering** | Case-insensitive instant lookup matching task names and categories. |
| **Storage Layer** | **JSON Persistence** | Auto-creates and safely loads `tasks.json` with corrupt-file error handling. |
| **Analytics** | **Pandas Report** | Computes total tasks, completion rates (`%`), and category-wise distributions. |
| **Visualizer** | **Matplotlib Dashboard** | Renders visual status distribution (Pie chart) and category breakdown (Bar chart). |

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
| **7** | **Generate Charts** | Open clean Matplotlib visual graphs for status distribution and category breakdown. |
| **8** | **Exit** | Safely close the application with automatic local data saving. |

---

## 🏗️ System Architecture & Workflow

1. **Startup (`load_tasks`)** → Checks for `tasks.json` and loads existing records into memory.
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
```

---

## ⚡ Quick Start & Installation

### 1. Clone the Repository
```bash
git clone [https://github.com/your-username/productivity-management-system.git](https://github.com/your-username/productivity-management-system.git)
cd productivity-management-system
```

### 2. Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. Launch the Application
```bash
python main.py
```

---

## 🔮 Future Roadmap
- [ ] Export productivity reports directly to CSV / Excel
- [ ] Deadline reminder alerts for overdue tasks
- [ ] Color-coded terminal output using `rich` or `colorama`

---

<div align="center">
  <sub>Built as a Python Capstone Project • Clean Code • Data-Driven Productivity</sub>
</div>
