# Project Report: Productivity Management System Using Python

**Student Name:** Vaishnavi  
**Roll Number:** 2601060106  
**Course:** BCA (AI & Data Science) — Semester 1  
**Project Type:** Python Task & Productivity Tracking Application  

---

## 1. Objective & Problem Statement
Students frequently juggle overlapping academic assignments, project milestones, and personal commitments across multiple deadlines. Without structured tracking, it is difficult to prioritize urgent work or measure actual completion progress. The objective of this project is to build a single, self-contained Python application that enables users to record, update, search, and delete tasks while analyzing completion trends through Pandas statistics and Matplotlib charts.

---

## 2. Phase-Wise System Design & Implementation

### Phase 1: Planning & Data Design
Each task is modeled as a Python dictionary stored inside a list and persisted to `tasks.json`. The schema captures:
* **`name`**: Task title
* **`description`**: Optional notes describing the task
* **`category`**: Academic, Personal, Project, or custom category
* **`priority`**: High, Medium, or Low
* **`deadline`**: Target deadline (e.g., `YYYY-MM-DD` or `5 Dec`)
* **`status`**: Pending, In Progress, or Completed

### Phase 2: Core Functionality & File Storage
The application (`task_manager.py`) is organized into modular user-defined functions:
* `load_tasks()` and `save_tasks()` read and write records in JSON (`tasks.json`) format so data persists across sessions.
* `add_task()`, `view_tasks()`, `update_task()`, `delete_task()`, and `search_task()` implement full CRUD and keyword filtering workflows through an interactive menu loop (1–8).

### Phase 3: Productivity Analysis & Visualization
Using **Pandas**, `view_productivity_report()` converts stored task dictionaries into a DataFrame to compute:
* Total tasks, completed count, pending count, and in-progress count
* Overall completion rate percentage
* Category-wise task counts

Using **Matplotlib**, `generate_charts()` produces visual analytics:
1. **Task Status Distribution**: Pie chart comparing Completed, Pending, and In Progress tasks.
2. **Tasks by Category**: Bar chart showing workload across categories.
3. **Priority & Completion Scatter Plot**: Point graph plotting tasks across Priority levels (`Low`, `Medium`, `High`) and tracking completed tasks over time.

### Phase 4: Testing & Exception Handling
Defensive validation and `try-except` blocks ensure the program never crashes on unexpected user input or file issues:
* **Invalid Menu Choice / Task Number**: Handles out-of-range menu numbers, non-numeric inputs, and invalid task numbers with clear error messages.
* **Missing or Corrupt Files**: Safely initializes an empty task list if `tasks.json` does not exist or encounters a `JSONDecodeError`.

---

## 3. Sample Execution Results & Analysis
Using a sample student dataset of 5 active tasks across Project (3 tasks) and Academic (2 tasks):
* **Total Tasks:** 5
* **Completed Tasks:** 2 (Capstone data handling, Capstone web dev)
* **In Progress Tasks:** 2 (Presentation in communication skills class, Maths worksheet solve)
* **Pending Tasks:** 1 (Capstone submission Python)
* **Completion Rate:** 40.0%
* **Priority Breakdown:** 4 High-priority tasks, 1 Medium-priority task, and 0 Low-priority tasks.

**Key Insight:** High-priority capstone deliverables accounted for 80% of the workload, with 66.7% of Project tasks completed on schedule while Academic tasks remained in progress—highlighting the need to allocate dedicated study blocks for coursework alongside project work.

---

## 4. Conclusion & Future Enhancements
The Productivity Management System fulfills all project requirements within a single unified Python script. It demonstrates practical use of Python data structures, JSON file handling, exception handling, Pandas data aggregation, and Matplotlib charting. Future enhancements could include automated deadline reminders, recurring task scheduling, and an interactive web dashboard.
