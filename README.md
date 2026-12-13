# Student Performance Analytics Platform

A web-based academic management and analytics platform developed with Django. The system helps manage student information, courses, grades, and attendance while providing insights into academic performance through data visualization.

## Project Overview

The Student Performance Analytics Platform aims to simplify academic data management and transform educational data into meaningful insights.

In addition to academic management features, the platform includes a blog module where users can create, publish, and manage educational articles.

## Features

### 1. Student Management
- Add, update, view, and delete student records.
- Store student information, including names and email addresses.
- Manage student profiles.

### 2. Course Management
- Create and manage courses.
- Store course descriptions.
- Associate students' grades and attendance records with specific courses.

### 3. Grade Management
- Record student grades for different courses.
- Track academic performance.
- Calculate average grades.

### 4. Attendance Management
- Record student attendance.
- Track present and absent statuses.
- Analyze attendance rates.

### 5. Analytics Dashboard
- Display key academic performance indicators.
- Visualize average grades and attendance statistics.
- Identify students who may need academic support.
- Present educational data through charts and statistics.

### 6. Blog Module
- Create, edit, and delete blog posts.
- Organize articles into categories.
- Associate posts with authors.
- Display publication and update dates.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Django | Web framework |
| SQLite | Database management |
| HTML5 | Page structure |
| CSS3 | Styling |
| Bootstrap | Responsive interface |
| Chart.js | Data visualization |
| Pandas | Data analysis |

## Project Structure

```text
student_platform/
│
├── config/
├── accounts/
├── students/
├── courses/
├── analytics/
├── blog/
├── templates/
├── static/
├── manage.py
└── db.sqlite3
```

## 1. Environment Setup and Django Installation

Open **Anaconda Prompt** and create a new Conda environment:

```bash
conda create -n student_platform python=3.13
conda activate student_platform
```

Check the installed Python version and install Django:

```bash
python --version
pip install django
python -m django --version
```

## 2. Create the Django Project

1. Create a new project folder on your computer.
2. Copy the folder's path.
3. Return to Anaconda Prompt and navigate to that folder:

```bash
cd /d "YOUR_FOLDER_PATH"
```

4. Create the Django project:

```bash
django-admin startproject config .
```

5. Start the development server to check whether the project works:

```bash
python manage.py runserver
```

6. Press `CTRL + C` to stop the server and return to the command line.

## 3. Create Django Applications

Create the required applications using:

```bash
python manage.py startapp blog
```

Additional applications can be created in the same way:

```bash
python manage.py startapp students
python manage.py startapp courses
python manage.py startapp analytics
```

## 4. Open the Project in Visual Studio Code

1. Open Visual Studio Code.
2. Select **File → Open Folder**.
3. Navigate to the project folder you created.
4. Select the folder and open it in VS Code.

You can now manage your Django project and edit its files in Visual Studio Code.
## Project Goals

- Develop practical skills in Python and Django.
- Understand relational database design and model relationships.
- Implement CRUD operations.
- Apply data analysis techniques to educational datasets.
- Develop interactive dashboards and data visualizations.
- Build a full-stack web application.

## Future Improvements

- Advanced student performance analysis.
- Interactive filtering and reporting.
- Export academic reports to CSV and Excel.
- User authentication and role-based access control.
- Additional data visualization features.

## Author

Developed as a personal project to improve practical skills in Python, Django, database management, and Data Analytics.

---

**Note:** This project is under development, and new features and improvements will be added progressively.
