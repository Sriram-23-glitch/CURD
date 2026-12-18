# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date: 18/12/2026
## AIM

To develop a Django-based web application that performs CRUD (Create, Read, Update, and Delete) operations on student records.

## ALGORITHM

1. Create a Django project and an application.
2. Define the `Student` model with the required fields (Name and Email).
3. Run migrations to create the database table.
4. Configure URL routing for Home, Add, Update, and Delete operations.
5. Create the `home()` view to retrieve and display all student records.
6. Create the `add()` view to insert a new student record into the database.
7. Create the `update()` view to modify an existing student record using its ID.
8. Create the `delete()` view to remove a student record using its ID.
9. Design the HTML page with separate forms/buttons for Add, View, Update, and Delete operations.
10. Run the Django development server and perform all CRUD operations through the web browser.

## PROGRAM



## OUTPUT

Python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'students',
]
students/models.py
Python
from django.db import models

class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField()

    def __str__(self):
        return self.name
students/views.py
Python
from django.shortcuts import render, redirect, get_object_or_404
from .models import Student

def home(request):
    students = Student.objects.all()
    edit_student = None
    edit_id = request.GET.get('edit')
    if edit_id:
        edit_student = get_object_or_404(Student, id=edit_id)
    return render(request, 'index.html', {'students': students, 'edit_student': edit_student})

def add(request):
    if request.method == 'POST':
        Student.objects.create(
            name=request.POST['name'],
            email=request.POST['email']
        )
    return redirect('home')

def update(request, id):
    student = get_object_or_404(Student, id=id)
    if request.method == 'POST':
        student.name = request.POST['name']
        student.email = request.POST['email']
        student.save()
    return redirect('home')

def delete(request, id):
    student = get_object_or_404(Student, id=id)
    student.delete()
    return redirect('home')
studentproject/urls.py
Python
from django.contrib import admin
from django.urls import path
from students import views

urlpatterns = [
    path('admin/', admin.site.urls),
    path('', views.home, name='home'),
    path('add/', views.add, name='add'),
    path('update/<int:id>/', views.update, name='update'),
    path('delete/<int:id>/', views.delete, name='delete'),
]
students/templates/index.html
HTML
<!DOCTYPE html>
<html>
<head>
    <title>Student CRUD</title>
</head>
<body>
    <h2 align="center">Student Management System</h2>

    {% if edit_student %}
    <form method="POST" action="{% url 'update' edit_student.id %}" align="center">
        {% csrf_token %}
        <fieldset style="width: 320px; margin: auto; text-align: left;">
            <legend><b>Update Student</b></legend>
            <p>Name: <input type="text" name="name" value="{{ edit_student.name }}" required></p>
            <p>Email: <input type="email" name="email" value="{{ edit_student.email }}" required></p>
            <button type="submit">Update</button>
            <a href="{% url 'home' %}">Cancel</a>
        </fieldset>
    </form>
    {% else %}
    <form method="POST" action="{% url 'add' %}" align="center">
        {% csrf_token %}
        <fieldset style="width: 320px; margin: auto; text-align: left;">
            <legend><b>Add Student</b></legend>
            <p>Name: <input type="text" name="name" required></p>
            <p>Email: <input type="email" name="email" required></p>
            <button type="submit">Add</button>
        </fieldset>
    </form>
    {% endif %}

    <br>

    <table border="1" cellpadding="8" cellspacing="0" align="center">
        <tr bgcolor="#e0e0e0">
            <th>ID</th>
            <th>Name</th>
            <th>Email</th>
            <th>Actions</th>
        </tr>
        {% for s in students %}
        <tr>
            <td>{{ s.id }}</td>
            <td>{{ s.name }}</td>
            <td>{{ s.email }}</td>
            <td>
                <a href="{% url 'home' %}?edit={{ s.id }}">Update</a> |
                <form method="POST" action="{% url 'delete' s.id %}" style="display:inline;">
                    {% csrf_token %}
                    <button type="submit">Delete</button>
                </form>
            </td>
        </tr>
        {% endfor %}
    </table>
</body>
</html>

## RESULT
<img width="2688" height="1512" alt="ex crud" src="https://github.com/user-attachments/assets/741c6f62-d062-4af3-9077-6034e1d3cdb4" />


A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


