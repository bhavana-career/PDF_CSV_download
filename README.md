# PDF_CSV_download

A Django-based web application developed as part of FSD Lab Program 8.
This project demonstrates how to generate and download CSV and PDF files dynamically from database models using Django.

-------------------------------------------------------------------------------

# PROJECT OVERVIEW

The application manages course details and allows users to:

- View available courses
- Download course data as a CSV file
- Download course data as a PDF file
- Manage course entries using Django Admin Panel

Technologies Used:
- Python
- Django
- HTML/CSS
- SQLite3
- ReportLab

-------------------------------------------------------------------------------

# FEATURES

- Course List Display
- CSV File Generation
- PDF File Generation
- Django Admin Support
- SQLite Database Integration

-------------------------------------------------------------------------------

# PROJECT STRUCTURE

PROGRAM_8_ML/
# PDF_CSV_download

A Django-based web application developed as part of FSD Lab Program 8.
This project demonstrates how to generate and download CSV and PDF files dynamically from database models using Django.

-------------------------------------------------------------------------------

# PROJECT OVERVIEW

The application manages course details and allows users to:

- View available courses
- Download course data as a CSV file
- Download course data as a PDF file
- Manage course entries using Django Admin Panel

Technologies Used:
- Python
- Django
- HTML/CSS
- SQLite3
- ReportLab

-------------------------------------------------------------------------------

# FEATURES

- Course List Display
- CSV File Generation
- PDF File Generation
- Django Admin Support
- SQLite Database Integration

-------------------------------------------------------------------------------

# PROJECT STRUCTURE

PROGRAM_8_ML/
```
│
├── myproject/
│   ├── env/
│   ├── myproject/
│   │   ├── __pycache__/
│   │   ├── settings.py
│   │   ├── urls.py
│   │   ├── wsgi.py
│   │
│   ├── pdf_file/
│   │   ├── migrations/
│   │   ├── templates/
│   │   │   ├── basic_page.html
│   │   │   ├── course_list.html
│   │   ├── admin.py
│   │   ├── apps.py
│   │   ├── models.py
│   │   ├── urls.py
│   │   ├── views.py
│   │
│   ├── db.sqlite3
│   ├── manage.py
│
├── extract_pdf.py
├── fsd_text.txt
├── README.md
```
-------------------------------------------------------------------------------

# INSTALLATION AND SETUP

## 1. Clone Repository

git clone https://github.com/bhavana-career/PDF_CSV_download.git

-------------------------------------------------------------------------------

## 2. Move Into Project Folder

cd PDF_CSV_download

-------------------------------------------------------------------------------

## 3. Open VS Code

code .

-------------------------------------------------------------------------------

## 4. Create Virtual Environment

python -m venv env

If the above command does not work on Windows, use:

py -m venv env

-------------------------------------------------------------------------------

## 5. Activate Virtual Environment

Windows:

env\Scripts\activate

After activation terminal should look like:

(env) PS C:\...

-------------------------------------------------------------------------------

## 6. Install Required Packages

pip install django
pip install reportlab

-------------------------------------------------------------------------------

# DATABASE MIGRATION

Run the following commands:

python manage.py makemigrations
python manage.py migrate

-------------------------------------------------------------------------------

# CREATE ADMIN USER

python manage.py createsuperuser

Enter:
- Username
- Email
- Password

-------------------------------------------------------------------------------

# RUN THE PROJECT

python manage.py runserver

If the above command fails, use:

py manage.py runserver

-------------------------------------------------------------------------------

# OPEN IN BROWSER

http://127.0.0.1:8000/courses/

-------------------------------------------------------------------------------

# ADMIN PANEL

http://127.0.0.1:8000/admin

Login using your superuser credentials.

-------------------------------------------------------------------------------

# ADDING COURSE DATA

Inside admin panel:

1. Click Course1
2. Click Add
3. Enter:
   - Course Code
   - Course Name
   - Credits
4. Save

Example:

| Course Code | Course Name        | Credits |
|-------------|-------------------|----------|
| CS101       | Machine Learning  | 4        |
| CS102       | Full Stack Dev    | 4        |
| CS103       | Data Science      | 3        |

-------------------------------------------------------------------------------

# PROGRAM FUNCTIONALITY

1. COURSE LIST PAGE

Displays all course records stored in the database.

Fields:
- Course Code
- Course Name
- Credits

-------------------------------------------------------------------------------

2. CSV DOWNLOAD

When the user clicks:

COURSE LIST CSV DOWNLOAD

The application:
- Fetches all course data
- Converts it into CSV format
- Downloads course_data.csv automatically

-------------------------------------------------------------------------------

3. PDF DOWNLOAD

When the user clicks:

COURSE LIST PDF DOWNLOAD

The application:
- Fetches all course data
- Uses ReportLab library
- Creates PDF table
- Downloads course_data.pdf automatically

-------------------------------------------------------------------------------


# SCREENSHOTS

HOME PAGE

<img width="1919" height="968" alt="image" src="https://github.com/user-attachments/assets/3fc0c054-cfcb-4947-bff1-9dde520bcea6" />


-------------------------------------------------------------------------------

CSV DOWNLOAD

<img width="1914" height="970" alt="image" src="https://github.com/user-attachments/assets/31e4040a-fae9-4d56-8290-14884e4c310c" />


-------------------------------------------------------------------------------

PDF DOWNLOAD

<img width="1915" height="972" alt="image" src="https://github.com/user-attachments/assets/76f572d3-f364-4152-9f7c-09dd56567682" />


-------------------------------------------------------------------------------

# HOW TO TEST

1. Run the project:

python manage.py runserver

2. Open browser:

http://127.0.0.1:8000/courses/

3. Add sample course data from admin panel

4. Test:
- CSV Download
- PDF Download

-------------------------------------------------------------------------------

# COMMON ERRORS AND FIXES

1. ERROR:

ModuleNotFoundError: No module named 'django'

FIX:

pip install django

-------------------------------------------------------------------------------

2. ERROR:

ModuleNotFoundError: No module named 'reportlab'

FIX:

pip install reportlab

-------------------------------------------------------------------------------

3. ERROR:

127.0.0.1 refused to connect

FIX:

Run:

python manage.py runserver

-------------------------------------------------------------------------------

4. ERROR:

'env\\Scripts\\activate' cannot be loaded

FIX:

Run:

Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

Then activate environment again.

-------------------------------------------------------------------------------

# CONCEPTS USED

- Django Models
- Django Views
- URL Routing
- Django Templates
- SQLite Database
- CSV File Handling
- PDF Generation using ReportLab
- Admin Interface

-------------------------------------------------------------------------------

# LEARNING OUTCOMES

Through this project, the following concepts are understood:

- Django project structure
- Database migrations
- Model creation
- Admin panel usage
- CSV file generation
- PDF generation
- Template rendering
- HTTP responses
- Backend development using Django

-------------------------------------------------------------------------------

# FSD LAB PROGRAM REFERENCE

This project is based on:

FSD Lab Program 8
“Develop example Django app that performs CSV and PDF generation for models.”

-------------------------------------------------------------------------------

