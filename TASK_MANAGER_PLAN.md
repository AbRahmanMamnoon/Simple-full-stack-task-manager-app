# Task Manager - Django Learning Project

## Project Overview
A simple CRUD application to manage tasks with server-side rendering using Django templates.

## Features
1. **Create** - Add new tasks
2. **Read** - View all tasks and individual task details
3. **Update** - Edit existing tasks
4. **Delete** - Remove tasks

## Tech Stack
- Django (Python web framework)
- SQLite (default database)
- Django Templates (server-side rendering)
- Bootstrap (optional, for basic styling)

## Project Structure
```
taskmanager/
├── manage.py
├── taskmanager/          # Project settings
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
└── tasks/                # App for task management
    ├── models.py         # Task model
    ├── views.py          # View functions
    ├── urls.py           # URL routing
    ├── forms.py          # Django forms
    └── templates/        # HTML templates
        └── tasks/
            ├── task_list.html
            ├── task_detail.html
            ├── task_form.html
            └── task_confirm_delete.html
```

## Database Model
**Task Model:**
- id (auto-generated)
- title (CharField)
- description (TextField)
- completed (BooleanField)
- created_at (DateTimeField)
- updated_at (DateTimeField)

## Implementation Steps

### Step 1: Project Setup
- Create Django project
- Create tasks app
- Configure settings

### Step 2: Create Model
- Define Task model
- Run migrations

### Step 3: Create Views & URLs
- List view (show all tasks)
- Detail view (show single task)
- Create view (add new task)
- Update view (edit task)
- Delete view (remove task)

### Step 4: Create Templates
- Base template
- Task list template
- Task form template (for create/update)
- Task detail template
- Delete confirmation template

### Step 5: Add Forms
- Create ModelForm for Task

### Step 6: Testing
- Test all CRUD operations

## Learning Outcomes
- Django project structure
- Models and ORM
- Views (function-based)
- URL routing
- Template rendering
- Forms and validation
- Database migrations
