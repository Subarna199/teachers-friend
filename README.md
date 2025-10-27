1. Problem Description

Teachers spend a lot of time managing student attendance, grades, and assignments manually — often using paper or spreadsheets. This process is time-consuming, prone to errors, and lacks quick insights into student performance.

2. Aspects Solvable by a Program

A digital tool can:

Record attendance automatically

Store and calculate grades

Provide quick overviews of student performance

Save time by automating repetitive tasks

3. How the Program Changes the Original Process

Instead of filling attendance sheets and manually calculating averages, teachers can enter data through a simple web interface. The program automatically stores and organizes the information, providing instant summaries and reports.

4. Requirements for the Program

The program should:

Allow teachers to log in securely

Add, view, and update student records

Record attendance

Input grades and calculate averages

Display class and student summaries

5. How the Operating Model Changes

Teachers will no longer manage data in notebooks or Excel files. The system will centralize all data in one place, accessible from any computer or phone. Collaboration becomes easier when multiple teachers share access.

6. Use Situations

Used by teachers in schools, colleges, or tutoring centers to manage daily classroom data.
It can be accessed from:

School computers (local network)

Personal laptops at home

Mobile devices (browser)

7. Technical Requirements

Server: Flask web server (can run locally or on school intranet)

Database: SQLite (simple, portable)

Interface: HTML, CSS, basic JS

Python 3.10 or later

8. Software Architecture

Backend: Flask (Python)

Frontend: HTML + Bootstrap

Database: SQLite

Architecture pattern: MVC (Model–View–Controller)

Model → Database and data logic

View → HTML templates

Controller → Flask routes and business logic

9. Ensuring Correct Functioning

Unit tests for attendance and grading functions

Input validation for all forms

Error messages for missing or incorrect data

Manual testing by teachers to confirm usability

10. Usability Aspects

Simple, clean, and responsive interface

Clear navigation (“Students,” “Attendance,” “Grades”)

Works on both desktop and mobile

Minimal typing needed for data entry

11. How the Program Should Be Used

Run the program: python app.py

Open browser and go to: http://127.0.0.1:5000

Add students

Mark attendance
tep 2: Simple Flask Program Code

Create these files in your GitHub repository:

📁 Folder structure

teachers-friend/
│
├── app.py
├── requirements.txt
├── templates/
│   ├── index.html
│   ├── students.html
│   └── add_student.html
└── README.md

app.py
from flask import Flask, render_template, request, redirect, url_for

app = Flask(__name__)

# Simple in-memory storage (for demo)
students = []

@app.route('/')
def index():
    return render_template('index.html')

@app.route('/students')
def view_students():
    return render_template('students.html', students=students)

@app.route('/add_student', methods=['GET', 'POST'])
def add_student():
    if request.method == 'POST':
        name = request.form['name']
        grade = request.form['grade']
        students.append({'name': name, 'grade': grade})
        return redirect(url_for('view_students'))
    return render_template('add_student.html')

if __name__ == '__main__':
    app.run(debug=True)

templates/index.html
<!DOCTYPE html>
<html>
<head>
  <title>Teacher's Friend</title>
</head>
<body>
  <h1>Welcome to Teacher's Friend</h1>
  <p><a href="/students">View Students</a></p>
  <p><a href="/add_student">Add Student</a></p>
</body>
</html>

templates/students.html
<!DOCTYPE html>
<html>
<head><title>Students</title></head>
<body>
  <h1>Student List</h1>
  <ul>
    {% for student in students %}
      <li>{{ student.name }} — Grade: {{ student.grade }}</li>
    {% endfor %}
  </ul>
  <a href="/">Back</a>
</body>
</html>

templates/add_student.html
<!DOCTYPE html>
<html>
<head><title>Add Student</title></head>
<body>
  <h1>Add New Student</h1>
  <form method="post">
    Name: <input type="text" name="name" required><br>
    Grade: <input type="text" name="grade" required><br>
    <button type="submit">Add</button>
  </form>
  <a href="/">Back</a>
</body>
</html>

requirements.txt
flask

Add grades

View student summaries
