# 🔐 Student Management System with Authentication (Django + MySQL)

## 🚀 Project Overview

This project is a full-stack web application built using Django and MySQL that includes authentication along with CRUD operations on student data.

Users must register and log in to access the system, ensuring secure data handling.

---

## 🛠️ Tech Stack

* Python
* Django
* MySQL
* HTML

---

## ✨ Features

* User Registration (Sign Up)
* Login & Logout functionality
* Protected routes (only authenticated users can access)
* Add, View, Update, Delete student data (CRUD)
* Search students by name or roll number

---

## 🔐 Authentication Flow

* New users can register
* Existing users can log in
* Only logged-in users can access student dashboard
* Logout option to securely exit

---

## ⚙️ Setup Instructions

1. Clone the repository:

```id="y1h7zq"
git clone https://github.com/kiran123-gi/Student-Management-System-with-Authentication-Django-MySQL-.git
```

2. Navigate to project folder:

```id="q3g9kd"
cd student_managemt_system
```

3. Install dependencies:

```id="t8x2np"
pip install -r requirements.txt
```

4. Configure MySQL database in `settings.py`

5. Run migrations:

```id="z6p4ru"
python manage.py makemigrations
python manage.py migrate
```

6. Start the server:

```id="p2k8ls"
python manage.py runserver
```

---

## 📸 Output

* Register Page
* Login Page
* Protected Student Dashboard
* CRUD Operations + Search

---

## 🚧 Future Enhancements

* User-specific data (each user sees only their records)
* Password validation & reset
* Bootstrap UI improvements
* REST API integration (Django REST Framework)

---

## 🙌 Conclusion

This project helped me understand authentication, session management, and secure access control in Django along with CRUD operations.

⭐ If you like this project, give it a star!
