# EX.No: 03 DEVELOP A DJANGO-BASED CRUD APPLICATION
## Date:03-12-2026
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
Name:Gopinath n
Ref no:26007691
```
from django.db import models


class Student(models.Model):
    name = models.CharField(max_length=100)
    email = models.EmailField(unique=True)

    def __str__(self):
        return self.name
from django.shortcuts import get_object_or_404, redirect, render
from .models import Student


def home(request):
    students = Student.objects.all().order_by("id")
    return render(request, "students/home.html", {"students": students})


def add(request):
    if request.method == "POST":
        name = request.POST.get("name", "").strip()
        email = request.POST.get("email", "").strip()

        if name and email:
            Student.objects.create(name=name, email=email)
            return redirect("home")

    return render(request, "students/form.html", {"title": "Add Student"})


def update(request, student_id):
    student = get_object_or_404(Student, id=student_id)

    if request.method == "POST":
        name = request.POST.get("name", "").strip()
        email = request.POST.get("email", "").strip()

        if name and email:
            student.name = name
            student.email = email
            student.save()
            return redirect("home")

    return render(
        request,
        "students/form.html",
        {"title": "Update Student", "student": student},
    )


def delete(request, student_id):
    student = get_object_or_404(Student, id=student_id)

    if request.method == "POST":
        student.delete()

    return redirect("home")
from django.urls import path
from . import views

urlpatterns = [
    path("", views.home, name="home"),
    path("add/", views.add, name="add"),
    path("update/<int:student_id>/", views.update, name="update"),
    path("delete/<int:student_id>/", views.delete, name="delete"),
]from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("", include("students.urls")),
]
<!DOCTYPE html>
<html>
<head>
    <title>Student Records</title>
</head>
<body>
    <h1>Student Records</h1>
    <p><a href="{% url 'add' %}">Add Student</a></p>

    <table border="1" cellpadding="8">
        <thead>
            <tr>
                <th>ID</th>
                <th>Name</th>
                <th>Email</th>
                <th>Actions</th>
            </tr>
        </thead>
        <tbody>
            {% for student in students %}
            <tr>
                <td>{{ student.id }}</td>
                <td>{{ student.name }}</td>
                <td>{{ student.email }}</td>
                <td>
                    <a href="{% url 'update' student.id %}">Update</a>
                    <form method="post" action="{% url 'delete' student.id %}"
                          style="display:inline">
                        {% csrf_token %}
                        <button type="submit">Delete</button>
                    </form>
                </td>
            </tr>
            {% empty %}
            <tr><td colspan="4">No student records found.</td></tr>
            {% endfor %}
        </tbody>
    </table>
</body>
</html>
<!DOCTYPE html>
<html>
<head>
    <title>{{ title }}</title>
</head>
<body>
    <h1>{{ title }}</h1>

    <form method="post">
        {% csrf_token %}
        <label for="name">Name:</label>
        <input id="name" type="text" name="name"
               value="{{ student.name|default:'' }}" required>

        <br><br>

        <label for="email">Email:</label>
        <input id="email" type="email" name="email"
               value="{{ student.email|default:'' }}" required>

        <br><br>

        <button type="submit">Save</button>
    </form>

    <p><a href="{% url 'home' %}">Back to student records</a></p>
</body>
</html>
******
```


## OUTPUT
<img width="1736" height="860" alt="Screenshot 2026-12-02 234728" src="https://github.com/user-attachments/assets/b5a21d6d-0f7d-4db4-903f-bafd482c15c7" />
<img width="1567" height="803" alt="Screenshot 2026-12-02 234615" src="https://github.com/user-attachments/assets/ca973ca0-3f29-4fac-9ff3-455779a6acc1" />




## RESULT

A Django-based CRUD web application was successfully developed to perform Create, Read, Update, and Delete operations on student records using SQLite as the backend database.


