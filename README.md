📝 TaskManager – To-Do List Web App

A full-stack Task Management Application built with Angular (frontend) and Spring Boot + PostgreSQL (backend).
It enables users to securely log in and manage their daily tasks — add, update, delete, and track progress with ease.

⭐ Features

🔐 User Authentication – Secure login system

📝 Task Management – Create, edit, delete, and view tasks

🗄️ PostgreSQL Database – Persistent storage for all tasks

⚡ RESTful API – Smooth communication between frontend & backend

🎨 Clean UI – Responsive Angular interface

🚀 Full-Stack Architecture – Java Spring Boot + Angular

📁 Project Structure
TaskManager/
├─ java/               # Spring Boot backend
├─ taskManagers/       # Angular frontend
├─ .gitignore
└─ README.md

🛠️ Tech Stack
| Layer    | Technology            |
| -------- | --------------------- |
| Frontend | Angular, TypeScript   |
| Backend  | Java 17+, Spring Boot |
| Database | PostgreSQL            |
| API      | REST API              |
| Tools    | Git, Maven, Node.js   |

🧰 Prerequisites

Before setting up the project, install:

Java 17+

Node.js & npm

Angular CLI

PostgreSQL 13+

Maven

🗄️ Database Configuration (PostgreSQL)

Your backend uses the following configuration:

spring.datasource.url=jdbc:postgresql://localhost:5432/Task_Manager
spring.datasource.username=postgres
spring.datasource.password=password


Create the database manually if not present:

CREATE DATABASE Task_Manager;

🚀 Setup Instructions
1️⃣ Clone the Repository
git clone https://github.com/amritanshbhushan/TaskManager.git
cd TaskManager

2️⃣ Backend Setup (Spring Boot)
cd java
mvn clean install
mvn spring-boot:run


Backend is available at:
👉 http://localhost:8080

3️⃣ Frontend Setup (Angular)
cd ../taskManagers
npm install
ng serve


Frontend is available at:
👉 http://localhost:4200

📡 API Endpoints (Examples)
✔ Fetch All Tasks
GET /api/tasks

✔ Create Task
POST /api/tasks

✔ Update Task
PUT /api/tasks/{id}

✔ Delete Task
DELETE /api/tasks/{id}

✔ User Login
POST /api/auth/login

🧪 Development Workflow

Run backend:

cd java
mvn spring-boot:run


Run frontend:

cd taskManagers
ng serve


Open the app in your browser:
👉 http://localhost:4200

📦 Deployment Notes

Use mvn package to generate the backend JAR

Host Angular on Netlify / Vercel / Nginx / Apache

Use environment variables for production DB credentials

GitHub Actions recommended for CI/CD

🔑 Best Practices

❌ Do not commit your application.properties with credentials

✔ Use .env or environment variables for secrets

✔ Commit only the Angular /dist output for deployment

✔ Use feature branches for new modules

👨‍💻 Author

Amritansh Bhushan
Full-Stack Developer | Java + Angular Enthusiast

🚧 Future Improvements

📱 Mobile-friendly responsive UI

🌓 Dark Mode

📂 Task Categories

🔔 Notifications & Reminders

👥 Multi-User roles

🗃️ Migration to MySQL/PostgreSQL with Flyway