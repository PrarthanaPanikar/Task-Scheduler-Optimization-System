# 🚀 Task Scheduler Optimization System

## 📌 Overview

The **Task Scheduler Optimization System** is a Data Structures & Algorithms (DSA) and Optimization-based project designed to intelligently schedule tasks while minimizing delays and maximizing productivity.

The system considers multiple constraints such as:

* Task Priority
* Deadlines
* Execution Time
* Task Dependencies
* Resource Skills
* Resource Availability
* Capacity Constraints

Using **Greedy Algorithms**, **Priority Queues (Heap)**, and **CP-SAT Optimization (Google OR-Tools)**, the system generates an optimized execution plan and provides performance analytics.

---

## 🎯 Problem Statement

Managing multiple tasks manually becomes difficult when deadlines, priorities, dependencies, and resource constraints are involved.

The Task Scheduler Optimization System solves this problem by:

* Selecting the most important tasks first
* Respecting task dependencies
* Assigning compatible resources
* Reducing deadline violations
* Improving overall schedule efficiency

---

## 🌟 Features

### Core Features

✅ Task Creation & Management

✅ Priority-Based Scheduling

✅ Deadline-Aware Planning

✅ Dependency Handling

✅ Resource Skill Matching

✅ Capacity Constraints

✅ Greedy Scheduling Algorithm

✅ CP-SAT Optimization Solver

✅ Schedule Visualization

✅ Performance Metrics

✅ What-If Scenario Analysis

✅ CSV-Based Data Management

✅ Report Generation

---

## 🏗️ Project Architecture

```text
Task Input
     │
     ▼
Data Validation
     │
     ▼
Task Sorting
(Priority + Deadline)
     │
     ▼
Scheduling Engine
 ├── Greedy Algorithm
 └── CP-SAT Solver
     │
     ▼
Resource Assignment
     │
     ▼
Optimized Schedule
     │
     ▼
Performance Analysis
     │
     ▼
Reports & Dashboard
```

---

## ⚙️ Workflow

```text
Tasks CSV
     │
     ▼
Load Tasks
     │
     ▼
Check Dependencies
     │
     ▼
Assign Resources
     │
     ▼
Run Scheduler
     │
     ▼
Generate Plan
     │
     ▼
Calculate KPIs
     │
     ▼
Export Reports
```

---

## 🧠 DSA Concepts Used

### 1. Priority Queue (Heap)

Used to efficiently select the next highest-priority task.

### 2. Greedy Algorithm

Chooses the best feasible scheduling decision at every step.

### 3. Sorting Algorithms

Tasks are sorted based on:

* Priority
* Deadline
* Execution Time

### 4. Graph Theory

Task dependencies form a Directed Acyclic Graph (DAG).

### 5. Queue

Used during dependency resolution and topological scheduling.

### 6. Optimization Techniques

CP-SAT Solver generates near-optimal schedules.

---

## 🛠️ Tech Stack

### Backend

* Python 3.x
* FastAPI

### Optimization

* Google OR-Tools (CP-SAT)

### Database

* SQLite

### Frontend

* React.js

### Data Storage

* CSV Files

### Testing

* PyTest

---

## 📂 Folder Structure

```text
Task-Scheduler-Optimization-System/
│
├── data/
│   ├── tasks.csv
│   └── resources.csv
│
├── src/
│   ├── greedy.py
│   ├── cpsat_solver.py
│   ├── metrics.py
│   ├── app.py
│   └── test_sched.py
│
├── outputs/
│   ├── reports/
│   └── schedules/
│
├── images/
│   ├── architecture.png
│   ├── dashboard.png
│   └── output.png
│
├── docs/
│   └── project_report.pdf
│
├── README.md
├── requirements.txt
├── .gitignore
└── main.py
```

---

## 📊 Input Dataset

### tasks.csv

```csv
task_id,duration_h,deadline_h,priority,skill,depends_on
T1,4,24,3,backend,
T2,6,32,2,frontend,T1
T3,2,20,5,qa,T1
T4,8,40,1,backend,
```

### resources.csv

```csv
res_id,skills,shift_start_h,shift_end_h,max_hours_per_day
R1,backend|qa,9,17,8
R2,frontend,10,18,8
```

---

## ▶️ Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/task-scheduler-optimization-system.git

cd task-scheduler-optimization-system
```

### Create Virtual Environment

#### Windows

```bash
python -m venv venv

venv\Scripts\activate
```

#### Linux / Mac

```bash
python3 -m venv venv

source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 📦 Required Libraries

```txt
fastapi
uvicorn
ortools
pytest
pandas
```

---

## ▶️ Run Project

### Run FastAPI Server

```bash
uvicorn app:app --reload
```

### API Endpoint

```bash
http://127.0.0.1:8000/docs
```

---

## 🔄 Solve Schedule

### Request

```json
{
  "engine": "cpsat",
  "horizon": 72,
  "objective": "lateness"
}
```

### Response

```json
{
  "plan": [
    {
      "task_id": "T1",
      "res_id": "R1",
      "start": 9,
      "end": 13
    }
  ]
}
```

---

## 📈 KPIs Generated

The system calculates:

* On-Time Completion %
* Total Lateness Hours
* Resource Utilization
* Missed Deadlines
* Schedule Efficiency

Example:

```json
{
  "on_time_pct": 95.0,
  "total_lateness_h": 3,
  "utilization_h": {
    "R1": 12,
    "R2": 8
  }
}
```

---

## 📸 Screenshots to Add

### Project Folder Structure

```text
images/project_structure.png
```

### Task Dataset

```text
images/tasks_dataset.png
```

### Priority Queue Output

```text
images/priority_queue.png
```

### Optimized Schedule

```text
images/schedule_output.png
```

### KPI Dashboard

```text
images/dashboard.png
```

### GitHub Repository Preview

```text
images/github_preview.png
```

---

## 🌍 Real-World Applications

### IT Project Management

Sprint planning and task assignment.

### Cloud Computing

Job scheduling and resource allocation.

### Operating Systems

CPU scheduling and process management.

### Manufacturing

Production scheduling.

### Logistics

Workforce planning and route scheduling.

### Universities

Exam and timetable scheduling.

---

## 🔬 Future Enhancements

* Multi-Skill Task Assignment
* AI-Based Scheduling Recommendations
* Real-Time Re-Optimization
* Calendar & Holiday Support
* Employee Leave Management
* Travel Time Optimization
* Advanced Gantt Charts
* Machine Learning Predictions

---

## 🎓 Learning Outcomes

By completing this project, I gained hands-on experience with:

* Data Structures & Algorithms
* Priority Queues & Heaps
* Greedy Algorithms
* Graph Theory
* Constraint Programming
* OR-Tools CP-SAT Solver
* FastAPI Development
* React Dashboard Integration
* Software Architecture Design
* Optimization Techniques

---

## 💼 Interview Value

This project demonstrates:

* Strong DSA Fundamentals
* Problem Solving Skills
* Optimization Techniques
* Backend Development
* System Design Thinking
* Industry-Oriented Project Development

---

## 👨‍💻 Author

**Prarthana Panikar**

B.Tech CSE (Honors in Blockchain) | M.Tech

Passionate about:

* Data Structures & Algorithms
* Software Development
* Backend Engineering
* Optimization Systems
* Artificial Intelligence

---

## 🙏 Acknowledgement

Special Thanks to **Umesh Yadhav Sir** for his continuous guidance, mentorship, and support throughout the development of this project.

---

## ⭐ If you found this project useful, don't forget to Star the repository!
