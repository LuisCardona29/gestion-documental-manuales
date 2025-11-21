# System Manual
## Document Management System

---

### 1. Introduction
This document provides the technical documentation for the **Document Management System** developed in Django. It is intended for system administrators, developers, and technical personnel responsible for maintenance and operation.

---

### 2. System Architecture
The system follows a **Model–View–Template (MVT)** architecture using Django.  
Main components:

- **Models**: Represent the database structure (Document Types, Approval Flows, Tags, Change History).
- **Views**: Handle the logic and processing of requests.
- **Templates**: Render the user interface using HTML and Django template language.

---

### 3. Technologies Used
- **Python 3.x**
- **Django Framework**
- **SQLite / PostgreSQL** (configurable)
- **HTML5 / CSS / Bootstrap**
- **Ubuntu Linux Server**
- **GitHub for Version Control**

---

### 4. Installation Requirements
#### 4.1 Server Requirements
- Ubuntu 20.04 or newer  
- Python 3.10+  
- pip and venv  
- PostgreSQL (optional)

#### 4.2 Python Dependencies
Install with:

```bash
pip install -r requirements.txt
```

---

### 5. Deployment Instructions
1. Clone the repository:
```bash
git clone <repository-url>
```

2. Create and activate virtual environment:
```bash
python3 -m venv venv
source venv/bin/activate
```

3. Apply migrations:
```bash
python manage.py migrate
```

4. Start the server:
```bash
python manage.py runserver
```

---

### 6. Database Models Description
#### 6.1 DocumentType
- **name**: string  
- **description**: text  

#### 6.2 ApprovalFlow
- **document_type**: foreign key  
- **tag**: foreign key (optional)  
- **status**: choice field  
- **comments**: text  

#### 6.3 Tag
- **name**
- **description**
- **color**

#### 6.4 ChangeHistory
- **action**
- **timestamp**
- **comments**

---

### 7. Security Considerations
- Use strong passwords for Django admin.
- Limit access via firewall (UFW recommended).
- Keep software packages updated.
- Use HTTPS in production.

---

### 8. Backup Policy
- Daily automatic backups of the database.
- Weekly full system backup.
- Backup retention: 30 days.

---

### 9. Maintenance Procedures
- Log review every 48 hours.
- Validate database integrity weekly.
- Apply updates and patches monthly.

---

### 10. Troubleshooting
| Issue | Possible Cause | Solution |
|-------|----------------|----------|
| Server not running | Port busy | Kill process or change port |
| Migrations error | Missing migrations | Run `makemigrations` |
| 500 Internal Error | Code exception | Check logs |

---

### 11. Contact Information
For technical support, contact the system administrator or development team.
