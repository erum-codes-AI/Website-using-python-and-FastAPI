# ✔ Sample Task App

A lightweight, 4-page task manager web application built with **FastAPI** and **Python 3**. Everything—routing, HTML templates, CSS styling, and in-memory data storage—lives inside a single Python file (`main.py`).

## ✨ Features

* **Single-File Architecture:** Zero external HTML/CSS folders required; uses inline Jinja2 templates.
* **Task Management:** Add new tasks, toggle completion status, and delete tasks.
* **4 Complete Pages:**
  * `/` — **Home:** Welcome screen and quick navigation.
  * `/tasks` — **Tasks:** Interactive task list with live progress tracking.
  * `/about` — **About:** Overview of the project.
  * `/contact` — **Contact:** Interactive contact form.
* **Clean UI:** Responsive card layout with modern styling.

## 📋 Prerequisites

* Python 3.8 or higher

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com
   cd your-repo-name
   ```

2. **Create a virtual environment (optional, recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install fastapi uvicorn jinja2 python-multipart
   ```
   *(Note: `python-multipart` is required by FastAPI to handle HTML form submissions.)*

4. **Run the application**
   ```bash
   uvicorn main:app --reload
   ```

5. **Open in your browser**
   Visit [http://127.0.0.1:8000](http://127.0.0.1:8000) to view the app.

## 🛣️ Routes Overview

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/` | Home page |
| `GET` | `/tasks` | View all tasks and completion count |
| `POST` | `/tasks/add` | Add a new task |
| `POST` | `/tasks/{task_id}/toggle` | Mark a task as done or undone |
| `POST` | `/tasks/{task_id}/delete` | Delete a task |
| `GET` | `/about` | About page |
| `GET` / `POST` | `/contact` | Contact form page |

## ⚠️ Note on Data Storage

This project uses an in-memory Python list to store tasks and contact messages. **All added or modified data will reset whenever the server restarts.**

## 🛠️ Built With

* [FastAPI](https://tiangolo.com) — Web framework
* [Jinja2](https://palletsprojects.com) — HTML templating
* [Uvicorn](https://uvicorn.org) — ASGI web server
