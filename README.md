# Task Master: Flask To-Do App

A simple to-do list web app built while learning **Flask**. You can add, edit and delete tasks, and each task shows when it was added.

**Tech:** Python, Flask, Flask-SQLAlchemy, SQLite, Jinja2, HTML, CSS

## Features

- Add, update and delete tasks (full CRUD)
- Tasks are saved in a SQLite database with SQLAlchemy
- Empty tasks are rejected
- Jinja2 templates with a shared base layout

## Run it

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```

Then open http://127.0.0.1:5000. The database file is created automatically in `instance/`.

## What I learned

- Routes, forms and redirects in Flask
- Defining a model and running queries with SQLAlchemy
- Template inheritance with Jinja2
