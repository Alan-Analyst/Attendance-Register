Attendance Register
![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![Flask](https://img.shields.io/badge/Flask-web%20app-black)
![Django](https://img.shields.io/badge/Django-5.2%20LTS-0c4b33)
![SQLite](https://img.shields.io/badge/SQLite-database-003b57)
A multi-user school attendance system for teachers, which several teachers can use at the same time from school or from home.
I built it for my own classes. I teach computing to grades 1–9 in Kurdistan, with different classes on Fridays, Saturdays and Tuesdays, and I wanted a register that also warns me when a student is missing too many lessons.
It is available in three versions:
Version	Stack	Folder
Desktop app	Python, tkinter, SQLite	`desktop-tkinter/`
Web app	Python, Flask, SQLite	`flask-version/`
Web app	Python, Django, SQLite	`django-version/`
---
Screenshots
```markdown
![Attendance register](docs/screenshots/01.png)
![Dashboard](docs/screenshots/Screenshot%202026-12-22%20083809.png)
![Weekly printable report](docs/screenshots/weekly-report.png)
```
### Attendance register
![Attendance register](docs/screenshots/01.png)

### Dashboard
![Dashboard](docs/screenshots/dashboard.png)

### Weekly printable report
![Weekly printable report](docs/screenshots/weekly-report.png)

### Student attendance history
![Student page](docs/screenshots/student-page.png)
---
Features
Attendance
Separate pages for Friday, Saturday and Tuesday, each listing only that day’s classes. Classes can be added, renamed and deleted.
A register for every class with these columns: unique student number, name, Present, Absent, Excused absent and remarks.
One checkbox per student, with only one status allowed at a time.
Date picker that defaults to the most recent date for the class’s weekday.
“All present” button, and live counts of present, absent, excused and not marked.
Early-warning highlighting
A student’s name turns yellow at 2 absences and red at 3 or more, live as the boxes are ticked.
The same colours appear on the dashboard, the student page and the printed report.
Reports
Dashboard with filters (day, class, date range), summary cards, a table per student, a table per session, an attendance-rate bar chart and a list of all remarks.
Student page with the full attendance history of one student.
Weekly printable report (A4 landscape) for one class or all classes, with an option to include phone numbers and a signature line.
CSV export that opens correctly in Excel, including Kurdish and Arabic names.
Students
Student records with name, class, phone number and birth year (year only).
Add many students at once by pasting a list, with commas or tabs, so it works straight from Excel.
Move students between classes. Deleting a class keeps its students.
Right-to-left names (Kurdish and Arabic) display correctly.
Teachers and administrators
Login for every teacher, so several people can work at the same time.
Warning when two teachers edit the same register at once, showing who saved and when.
Administrators can add teachers, reset passwords and delete users, and download a backup of the database.
Teachers can change their own passwords.
Import of data from the older versions of the app.
Security
Passwords are stored only as secure hashes.
Protection against forged forms (CSRF), SQL injection and script injection.
Login lock after repeated wrong passwords.
HTTPS-only cookies on the live site, and browser security headers.
Student pages are not cached by the browser, which matters on shared computers.
Design
Works on computers and phones, with a layout that adapts to the screen.
No external libraries: every page loads only its own files.
Dates and times are shown in the school’s time zone (Asia/Baghdad).
---
Tech stack
Area	Technology
Language	Python 3
Desktop interface	tkinter
Web frameworks	Flask, Django
Database	SQLite
Front end	HTML, CSS, JavaScript, SVG
Hosting	PythonAnywhere
---
Run it locally
Flask version
```bash
cd flask-version
python -m venv venv && source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py add-user admin --admin
python app.py run
# open http://127.0.0.1:5000
```
Django version
```bash
cd django-version
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
DJANGO_DEBUG=1 python manage.py runserver             # Windows: set DJANGO_DEBUG=1
# open http://127.0.0.1:8000
```
Desktop version
```bash
cd desktop-tkinter
python attendance_register.py
```
---
Repository structure
```
attendance-register/
├── README.md
├── .gitignore
├── desktop-tkinter/
├── flask-version/
├── django-version/
└── docs/
    └── screenshots/
```
---
Privacy
This repository contains no real student data. The database and secret key are kept outside version control.
---
Author
[Alan], computing teacher, Kurdistan Region of Iraq
GitHub: alan-analyst
LinkedIn: your profile
Email: [your email]

# Easy to use POS system for a bookstore 

![DOGIMAGE!](/github_images/Screenshot 2026-12-22 083809.PNG)
![DOGIMAGE!](/github_images/02.PNG)
![DOGIMAGE!](/github_images/03.PNG)
![DOGIMAGE!](/github_images/04.PNG)
