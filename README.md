# 🎓 StudyIQ – Smart Study Planner

![Python](https://img.shields.io/badge/Python-3.9%2B-blue)
![GUI](https://img.shields.io/badge/GUI-Tkinter-orange)
![Database](https://img.shields.io/badge/Database-SQLite3-lightgrey)
![Charts](https://img.shields.io/badge/Charts-Matplotlib-green)
![Status](https://img.shields.io/badge/Status-Academic%20Project-informational)

**StudyIQ** is an offline desktop app that tells students **what to study next**. You enter your subjects, exam dates and topics; StudyIQ scores every unfinished topic with a transparent **Smart Priority Engine** and builds a daily study plan that fits the hours you have.

No internet, no cloud account, no subscription – all data stays in a local SQLite file.

<!-- Add screenshots here after you upload them to the repo, for example:
![Dashboard](screenshots/dashboard.png)
![Smart Planner](screenshots/planner.png)
-->

---

## 📌 Table of Contents

- [Why StudyIQ?](#-why-studyiq)
- [Features](#-features)
- [Smart Priority Engine](#-smart-priority-engine)
- [Tech Stack](#-tech-stack)
- [Getting Started](#-getting-started)
- [Project Structure](#-project-structure)
- [Database Schema](#-database-schema)
- [Roadmap](#-roadmap)
- [Known Limitations](#-known-limitations)
- [Contributing](#-contributing)
- [License](#-license)
- [Author](#-author)

---

## 💡 Why StudyIQ?

Students juggling several subjects often:

- don't know which topic to start with as exams approach,
- spend time on topics they already know while weak ones get postponed,
- don't track study time or test marks, so progress is invisible,
- keep paper timetables that go out of date as soon as something changes.

StudyIQ replaces guesswork with a ranked, explainable plan that updates whenever your exam dates, preparation levels or test scores change.

---

## ✨ Features

| Module | What it does |
|---|---|
| **Authentication** | Sign up / log in with SHA-256 hashed passwords; each student has a private account. |
| **Dashboard** | Eight live metric cards (subjects, topics, completed topics, overall preparation %, today's study time, upcoming exam, top-priority topic, study streak) and smart alert banners. |
| **Subject Manager** | Add, edit, search and delete subjects with exam date, difficulty and importance. |
| **Topic Manager** | Topics per subject with difficulty, weightage, preparation %, estimated minutes, priority badges and a completion toggle. |
| **Smart Planner** | Generates a ranked daily timetable from the hours you have available. |
| **Study Sessions** | Live stopwatch (start / pause / save) plus manual session logging. |
| **Test Tracker** | Records marks obtained vs. total and feeds the results back into topic priority. |
| **Statistics** | Embedded Matplotlib charts for subject preparation, topic completion and weekly study hours. |
| **Report Export** | Monthly progress report as **PDF, HTML, text or CSV**. |
| **Validation** | Checks dates (`YYYY-MM-DD`), percentage ranges, marks limits and empty fields before saving. |

---

## 🧮 Smart Priority Engine

For every unfinished topic, the engine calculates:

```
Priority Score = (Urgency × 2.5) + (Difficulty × 8) + (Weakness × 0.8) + (Weightage × 6)
```

| Factor | How it is calculated |
|---|---|
| **Urgency** | `30 − days until exam` (minimum 1; 30 if the exam is today or overdue; 1 if more than 30 days away) |
| **Difficulty** | Topic rating, 1–5 |
| **Weakness** | `0.6 × (100 − preparation %) + 0.4 × (100 − average test %)`. If no test is logged yet, the test gap defaults to 50. |
| **Weightage** | Topic importance, 1–5 |

**Priority tiers**

| Tier | Score |
|---|---|
| 🔴 High | ≥ 120 |
| 🟠 Medium | 70 – 119.9 |
| 🟢 Low | < 70 |

**Example** (default weightage 3, no test logged): an exam in 3 days, difficulty 5 and 10% preparation gives
`(27 × 2.5) + (5 × 8) + (74 × 0.8) + (3 × 6) = 184.7` → 🔴 High.

**Daily plan:** topics are added in rank order while their estimated durations fit in the available time. If 15 minutes or more remain, the next topic is added as a shorter partial session.

---

## 🛠 Tech Stack

- **Language:** Python 3.9+
- **GUI:** Tkinter / ttk
- **Database:** SQLite3 (single local file)
- **Charts:** Matplotlib
- **PDF reports:** ReportLab (HTML, text and CSV export work without it)

---

## 🚀 Getting Started

### Prerequisites

- Python **3.9 or higher** with Tkinter (included in the standard Windows and macOS installers).
- On Debian / Ubuntu, install Tkinter separately:

```bash
  sudo apt install python3-tk
```

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/StudyIQ.git
cd StudyIQ

# 2. (Recommended) create a virtual environment
python -m venv .venv

# Windows
.venv\Scripts\activate
# macOS / Linux
source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt
```

### Run the app

```bash
python main.py
```

On first launch the database (`database/studyiq.db`) is created automatically. Choose **Sign Up** to create your account.

### Try the demo (no GUI)

```bash
python run_demo.py
```

This fills the database with sample data, then prints priority scores, a generated daily plan and dashboard analytics in the terminal.

---

## 📁 Project Structure

```
StudyIQ/
├── main.py             # App entry point: window shell, sidebar navigation
├── database.py         # SQLite connection, schema creation, CRUD
