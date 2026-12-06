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
* **`deadline`**: Target deadline (e.g., `YYYY-MM-DD` or specific date/routine)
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
Using the student dataset of 5 active tasks across Project (2 tasks), Academic (2 tasks), and Personal (1 task):

| Task Name | Description | Category | Priority | Deadline | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Python Capstone Project** | Complete code and README | Project | High | 10 Dec | In Progress |
| **Math Assignment** | Solve calculus problems | Academic | High | 6 Dec | Completed |
| **Gym Workout** | Chest and triceps routine | Personal | Medium | Daily | Completed |
| **Database Schema Design** | SQL tables setup | Project | Medium | 8 Dec | Pending |
| **Physics Lab Report** | Write down observation tables | Academic | Low | 9 Dec | Pending |

* **Total Tasks:** 5
* **Completed Tasks:** 2 (Math Assignment, Gym Workout)
* **In Progress Tasks:** 1 (Python Capstone Project)
* **Pending Tasks:** 2 (Database Schema Design, Physics Lab Report)
* **Completion Rate:** 40.0%
* **Priority Breakdown:** 2 High-priority tasks, 2 Medium-priority tasks, and 1 Low-priority task.

**Key Insight:** High-priority workloads span both demanding coding capstones and immediate academic deadlines (like the Math assignment). Maintaining a balanced completion rate across different categories helps manage daily personal routines alongside heavy project milestones.

---

## 4. Conclusion & Future Enhancements
The Productivity Management System fulfills all project requirements within a single unified Python script. It demonstrates practical use of Python data structures, JSON file handling, exception handling, Pandas data aggregation, and Matplotlib charting. Future enhancements could include automated deadline reminders, recurring task scheduling, and an interactive web dashboard.
