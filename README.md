# Django Task Manager

A simple CRUD application built with Django for learning purposes. Features user authentication and task management with server-side rendering.

## Features

- ✅ User Registration & Authentication
- ✅ Create, Read, Update, Delete (CRUD) tasks
- ✅ Mark tasks as completed
- ✅ User-specific tasks (each user sees only their tasks)
- ✅ Django Admin panel
- ✅ Server-side rendering with Django templates
- ✅ Unit tests

## Tech Stack

- **Backend:** Django 6.0.2
- **Database:** SQLite
- **Frontend:** Django Templates, HTML, CSS
- **Authentication:** Django built-in auth

## Installation

### Prerequisites
- Python 3.8+

### Setup

1. **Clone the repository**
```bash
git clone <your-repo-url>
cd Django-practice
```

2. **Create virtual environment**
```bash
python -m venv venv
```

3. **Activate virtual environment**
- Windows:
```bash
venv\Scripts\activate
```
- Mac/Linux:
```bash
source venv/bin/activate
```

4. **Install dependencies**
```bash
pip install django
```

5. **Navigate to project directory**
```bash
cd taskmanager
```

6. **Run migrations**
```bash
python manage.py migrate
```

7. **Create superuser (optional)**
```bash
python manage.py createsuperuser
```

8. **Run the development server**
```bash
python manage.py runserver
```

9. **Open browser**
- Main app: http://127.0.0.1:8000/
- Admin panel: http://127.0.0.1:8000/admin/

## Usage

1. **Register** a new account at `/register/`
2. **Login** with your credentials
3. **Create tasks** using the "Add Task" button
4. **View tasks** on the home page
5. **Edit or Delete** tasks using the action links
6. **Mark tasks as completed** by editing them

## Project Structure

```
taskmanager/
├── manage.py
├── taskmanager/          # Project settings
│   ├── settings.py
│   ├── urls.py
│   └── wsgi.py
└── tasks/                # Tasks app
    ├── models.py         # Task model
    ├── views.py          # View functions
    ├── auth_views.py     # Authentication views
    ├── urls.py           # URL routing
    ├── forms.py          # Django forms
    ├── admin.py          # Admin configuration
    ├── tests.py          # Unit tests
    └── templates/        # HTML templates
        └── tasks/
            ├── base.html
            ├── task_list.html
            ├── task_detail.html
            ├── task_form.html
            ├── task_confirm_delete.html
            ├── login.html
            └── register.html
```

## Running Tests

```bash
python manage.py test
```

## Learning Outcomes

This project covers:
- Django project structure (project vs apps)
- Models & ORM (database operations)
- Function-based views
- Django templates (server-side rendering)
- URL routing and named URLs
- Forms & ModelForms
- User authentication & authorization
- Admin interface customization
- Database migrations
- Unit testing with Django TestCase

## Future Enhancements

- [ ] Add task categories/tags
- [ ] Add due dates and priority levels
- [ ] Add pagination
- [ ] Add filtering and sorting
- [ ] Add success messages
- [ ] Convert to REST API with Django REST Framework
- [ ] Add React frontend

## License

This is a learning project and is free to use.

## Author

Built while learning Django coming from Node.js/Express background.
