📝 Task Manager – Full Stack PHP & MySQL Web App
📌 Overview

Task Manager is a full-stack web application built with PHP, MySQL, HTML, CSS, and JavaScript.
It allows users to register, log in, and manage their daily tasks. The app demonstrates end-to-end development skills — frontend UI, backend logic, and database design.

🚀 Features

🔐 User Authentication – Register, Login, Logout with secure password handling

🗂️ Task Management (CRUD) – Create, Read, Update, Delete tasks

📅 Due Dates – Track deadlines for each task

🏷️ Task Status – Mark tasks as Pending or Completed

📊 Categorization – Organize tasks into categories (Work, Personal, etc.)

📱 Responsive UI – Mobile-friendly design using Bootstrap

🛠️ Tech Stack

Frontend: HTML, CSS, Bootstrap, JavaScript

Backend: PHP

Database: MySQL

Tools: XAMPP/WAMP, Git, VS Code

📂 Project Structure
task-manager/
│── index.php           # Dashboard – view tasks
│── login.php           # User login
│── register.php        # User signup
│── logout.php          # Logout functionality
│── add-task.php        # Create new task
│── edit-task.php       # Update task
│── delete-task.php     # Delete task
│── includes/           # Config, header, footer
│── assets/             # CSS, JS, Images
│── database/taskdb.sql # MySQL schema

🗄️ Database Schema
CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  name VARCHAR(100),
  email VARCHAR(100) UNIQUE,
  password VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE tasks (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT,
  title VARCHAR(255),
  description TEXT,
  status ENUM('Pending','Completed') DEFAULT 'Pending',
  due_date DATE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (user_id) REFERENCES users(id)
);

▶️ How to Run

Install XAMPP/WAMP.

Clone this repository inside the htdocs/ folder.

git clone https://github.com/your-username/task-manager.git


Import database/taskdb.sql into MySQL.

Start Apache & MySQL from XAMPP.

Open in browser:

http://localhost/task-manager/

📌 Future Improvements

✅ Add priority levels (High, Medium, Low)

✅ Add progress dashboard using Chart.js

✅ Add email reminders for upcoming deadlines

✅ Multi-user collaboration (shared task lists)

📜 License

This project is open-source and available under the MIT License.

