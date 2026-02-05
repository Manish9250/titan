# TITAN // Personal Life OS

Titan is a comprehensive "Heads-Up Display" for personal productivity, designed specifically for Ubuntu (GNOME). It integrates task management, habit tracking ("The Grind"), and long-term project planning ("Janus 2.0") directly into the operating system environment.

Unlike standard to-do apps, Titan turns the Linux desktop into a dynamic dashboard.

## 🏗 Architecture

Titan consists of three modular components:

1.  **The Brain (Backend):**
    * **Tech:** Python, FastAPI, SQLModel (SQLite).
    * **Role:** Manages the database, handles logic (urgency calculations, streak tracking), and serves the Local Web Interface.
2.  **The Canvas (Dashboard):**
    * **Tech:** Python (Matplotlib/PIL).
    * **Role:** Programmatically generates a "Data-Heavy" wallpaper containing productivity metrics (LeetCode heatmaps, Gym splits, Project burn-down charts) and updates the desktop background in real-time.
3.  **The Controller (Notification Bar):**
    * **Tech:** GNOME Shell Extension.
    * **Role:** Displays the current active task and a countdown timer in the top bar. Provides quick actions (Complete, Defer) without opening windows.

## 📂 Project Structure

```text
titan/
├── backend/            # FastAPI Application & Database Logic
│   ├── models.py       # SQLModel Schemas (Tasks, Projects, DailyLogs)
│   ├── database.py     # SQLite Connection & Session handling
│   └── main.py         # API Endpoints
├── dashboard/          # Wallpaper Generation Scripts (Matplotlib/PIL)
├── extension/          # GNOME Shell Extension (JS/GJS)
└── init_titan.py       # Database Initialization Script
```

## 🚀 Installation & Setup
#### Prerequisites
- Ubuntu (with GNOME Desktop Environment)

- Python 3.10+

- Git

#### 1. Clone the Repository
```Bash

git clone [https://github.com/YOUR_USERNAME/titan.git](https://github.com/YOUR_USERNAME/titan.git)
cd titan
```
#### 2. Set up Virtual Environment
```Bash

python3 -m venv venv
source venv/bin/activate
```
#### 3. Install Dependencies
```Bash

pip install fastapi uvicorn sqlmodel
# (More dependencies like matplotlib/pillow to be added later)
```
#### 4. Initialize the Database
This creates titan.db and populates the default configuration (Habits, Core Projects).

```Bash

python3 init_titan.py
```

## 🛠 Roadmap
[x] Phase 1: The Backbone

[x] Database Schema Design (Project, Task, DailyLog)

[x] ORM Setup (SQLModel)

[ ] Backend API (FastAPI) implementation

[ ] Phase 2: The Control Center

[ ] Web Interface for adding tasks/logs

[ ] Task Hierarchy Logic (Milestones vs Daily Tasks)

[ ] Phase 3: The Canvas

[ ] Matplotlib/PIL script to generate dashboard images

[ ] Auto-update wallpaper logic

[ ] Phase 4: The Integration

[ ] GNOME Shell Extension for Top Bar

[ ] "Virtual Task" logic (Habits appearing as tasks)

## 🤝 Contributing
This is a personal tool, but ideas for new metrics or visualizations are welcome.

## 📜 License
MIT
