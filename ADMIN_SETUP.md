# Django Admin Setup Instructions

## Step 1: Create Superuser Account

Run this command in your terminal:

```bash
cd taskmanager
call ..\venv\Scripts\activate.bat
python manage.py createsuperuser
```

You'll be prompted to enter:
- Username: (e.g., admin)
- Email: (e.g., admin@example.com)
- Password: (enter twice)

## Step 2: Start the Server

```bash
python manage.py runserver
```

## Step 3: Access Admin Panel

Open your browser and go to:
- Admin Panel: http://127.0.0.1:8000/admin/
- Main App: http://127.0.0.1:8000/

Login with your superuser credentials.

## What You'll See in Admin:

✅ Custom header: "Task Manager Admin"
✅ Task list with columns: title, completed, created_at, updated_at
✅ Filter tasks by: completed status, creation date
✅ Search tasks by: title, description
✅ Quick edit: toggle completed status directly from list
✅ Organized form with fieldsets
✅ Collapsible timestamps section
✅ Tasks sorted by newest first

## Admin Features:

- **list_display** - columns shown in list view
- **list_filter** - sidebar filters
- **search_fields** - search functionality
- **list_editable** - edit fields directly in list
- **readonly_fields** - fields that can't be edited
- **ordering** - default sort order
- **fieldsets** - organized form sections
