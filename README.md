# To_Do_App
A simple and user-friendly Task Management Web Application built using Django.
This application allows users to manage their daily tasks efficiently with authentication and CRUD functionality.

🚀 Features
🔐 User Login Authentication
➕ Add Tasks
📋 View Tasks
❌ Delete Tasks
👤 User-specific task management

🧠 Tech Stack
Backend: Django (Python)
Frontend: HTML, CSS
Database: SQLite
Version Control: Git & GitHub

📂 Project Structure
to_do/
│
├── todo/
│   ├── models.py
│   ├── views.py
│   ├── templates/
│   │   ├── login.html
│   │   └── dashboard.html
│
├── todo_project/
│   ├── settings.py
│   ├── urls.py
│
├── manage.py

⚙️ Installation & Setup
Clone the repository:
git clone https://github.com/your-username/To_Do_App.git
cd To_Do_App
Create virtual environment:
python -m venv venv
venv\Scripts\activate
Install dependencies:
pip install django
Run migrations:
python manage.py makemigrations
python manage.py migrate
Create superuser:
python manage.py createsuperuser
Run the server:
python manage.py runserver
Open in browser:
http://127.0.0.1:8000/login/

🎯 How It Works
Users log in using Django authentication
Tasks are stored in the database using Django ORM
Users can add and delete tasks from dashboard
Each user manages their own tasks

📌 Future Improvements
✔️ Mark tasks as completed
✔️ Edit tasks
✔️ Better UI with Bootstrap
✔️ Due dates and reminders

🧠 Learning Outcome
Understood Django MVT architecture
Implemented authentication system
Worked with models, views, and templates
Used Django ORM for database operations

👩‍💻 Author

Gayithri N
