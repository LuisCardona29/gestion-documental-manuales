# 📗 System Manual  
## Document Management System (DMS)

---

## 1. Introduction

This document describes the **technical details** of the *Document Management System* implemented using **Django** and **PostgreSQL**.

The purpose of this manual is to guide developers and system administrators through the architecture, configuration, database design and deployment process.

---

## 2. Technologies Used

- **Programming language:** Python 3.12
- **Web framework:** Django 5.2.8
- **Database:** PostgreSQL
- **Frontend:** Django templates + Bootstrap 5
- **Environment variables:** `python-decouple`
- **Version control:** Git + GitHub

---

## 3. Project Structure

The main project folder is `django2025-main` and contains the following structure:

```text
django2025-main/
├── sitedocument/
│   ├── manage.py
│   ├── .env
│   ├── requirements.txt
│   ├── myapps/
│   │   ├── document_types/
│   │   ├── approval_flows/
│   │   ├── tags/
│   │   └── histories/
│   └── sitedocument/
│       ├── settings.py
│       ├── urls.py
│       ├── wsgi.py
│       └── asgi.py
```

Each folder inside `myapps` represents a functional module of the DMS.

---

## 4. Environment Configuration

All sensitive data is stored in the `.env` file and loaded using `python-decouple` inside `settings.py`.

Example of `.env` configuration:

```env
DATABASE_ENGINE=postgresql

POSTGRES_NAME=gestion_documental_django
POSTGRES_USER=postgres
POSTGRES_PASSWORD=Sala8101!
POSTGRES_HOST=127.0.0.1
POSTGRES_PORT=5432
```

In `settings.py` the database is configured as:

```python
from decouple import config

DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': config('POSTGRES_NAME'),
        'USER': config('POSTGRES_USER'),
        'PASSWORD': config('POSTGRES_PASSWORD'),
        'HOST': config('POSTGRES_HOST'),
        'PORT': config('POSTGRES_PORT'),
    }
}
```

The `.env` file is **not committed** to Git and is included in `.gitignore` for security.

---

## 5. Database Design

The database is restored from the SQL script `gestion_documental_pg.sql`.  
Tables are created and filled with sample data (around 100 records per table).

The main logical entities are:

- `document_types` → types of documents used in the organization.
- `approval_flows` → workflows that describe how documents are approved.
- `tags` → labels assigned to documents.
- `histories` → log or change history.

Example of the `document_types` table mapping:

```python
class DocumentType(models.Model):
    id = models.AutoField(primary_key=True)
    name = models.CharField(max_length=100)
    description = models.CharField(max_length=255, blank=True, null=True)

    class Meta:
        db_table = 'document_types'
        managed = False
```

`managed = False` indicates that Django **does not create or modify** this table; it already exists in PostgreSQL.

Similar mappings are defined for:

- `ApprovalFlow` → table `approval_flows`
- `Tag` → table `tags`
- `History` → table `histories`

---

## 6. Application Modules

Each module is implemented as a Django app under `myapps/`:

### 6.1 `document_types`

- Model: `DocumentType`
- Views: `DocumentTypeListView`, `DocumentTypeCreateView`, `DocumentTypeUpdateView`, `DocumentTypeDeleteView`
- Templates:
  - `documenttype_list.html`
  - `documenttype_form.html`
  - `documenttype_confirm_delete.html`
- URL configuration:

  ```python
  app_name = 'document_types'

  urlpatterns = [
      path('', DocumentTypeListView.as_view(), name='list'),
      path('nuevo/', DocumentTypeCreateView.as_view(), name='create'),
      path('<int:pk>/editar/', DocumentTypeUpdateView.as_view(), name='update'),
      path('<int:pk>/eliminar/', DocumentTypeDeleteView.as_view(), name='delete'),
  ]
  ```

### 6.2 `approval_flows`

Similar structure with the `ApprovalFlow` model and its corresponding CRUD views and templates.

### 6.3 `tags`

Implements management of labels that can be attached to documents.

### 6.4 `histories`

Handles the change log, storing information such as `version_id`, `change_log` and `created_at`.

---

## 7. URL Routing

The project-level `urls.py` includes all module routes:

```python
from django.contrib import admin
from django.urls import path, include
from django.views.generic import TemplateView

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', TemplateView.as_view(template_name='document_types/home.html'), name='home'),
    path('document-types/', include('myapps.document_types.urls')),
    path('approval-flows/', include('myapps.approval_flows.urls')),
    path('tags/', include('myapps.tags.urls')),
    path('histories/', include('myapps.histories.urls')),
]
```

This provides a clean separation between project configuration and app-specific routes.

---

## 8. Templates and Frontend

A base template is used across the system (`base.html`).  
It contains the main navigation bar and references to Bootstrap:

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <title>{% block title %}Gestión Documental{% endblock %}</title>
  <link rel="stylesheet"
        href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css">
</head>
<body>
  <nav class="navbar navbar-expand-lg navbar-dark bg-dark mb-4">
    <!-- navbar content -->
  </nav>

  <div class="container">
    {% block content %}{% endblock %}
  </div>
</body>
</html>
```

Each module template extends this base:

```html
{% extends "document_types/base.html" %}
{% block content %}
  <!-- module specific content -->
{% endblock %}
```

---

## 9. Running the Project Locally

1. Create and activate the virtual environment:

   ```bash
   cd sitedocument
   python3 -m venv .venv
   source .venv/bin/activate
   ```

2. Install dependencies:

   ```bash
   pip install -r myapps/requirements.txt
   ```

3. Restore the PostgreSQL database:

   ```bash
   sudo -u postgres createdb gestion_documental_django
   sudo -u postgres psql -d gestion_documental_django -f /path/to/gestion_documental_pg.sql
   ```

4. Run migrations for Django internal apps:

   ```bash
   python manage.py migrate
   ```

5. Start the development server:

   ```bash
   python manage.py runserver
   ```

6. Open the browser at `http://127.0.0.1:8000/`.

---

## 10. Security Considerations

- `.env` file is ignored via `.gitignore` and never pushed to GitHub.
- Database credentials are read using `config()` from `python-decouple`.
- `DEBUG` should be set to `False` and `ALLOWED_HOSTS` configured correctly in production.

---

## 11. Deployment Notes

For deployment on a production server:

- Use a WSGI server such as **Gunicorn** or **uWSGI**.
- Place a reverse proxy (e.g. **Nginx**) in front of the Django application.
- Configure static and media files with `collectstatic` and proper Nginx rules.
- Use a managed PostgreSQL instance or a dedicated database server.

---

## 12. Conclusion

The Document Management System is built in a modular way, leveraging Django best practices and PostgreSQL as a robust relational database.

The architecture allows easy extension with new modules and integration points, while keeping a clear separation between presentation, business logic and data access.
