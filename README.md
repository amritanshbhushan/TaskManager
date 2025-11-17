✅ TaskManager App

The TaskManager App is a full-stack web application that helps users manage daily tasks through a simple and secure to-do list system.
It includes user login, task creation, task updates, and task tracking, with all data stored in an H2 in-memory database.

📁 Project Structure
TaskManager/
├─ java/               # Spring Boot backend (API + authentication)
├─ taskManagers/       # Angular frontend (UI)
├─ .gitignore
└─ README.md

🚀 Features

📝 Create and manage tasks – Add, update, and delete to-do items easily.

🔐 User authentication – Secure login before accessing the task dashboard.

📂 Database integration – Stores all user tasks in an H2 database.

⚡ Full-stack architecture – Angular frontend + Spring Boot backend.

📡 RESTful APIs – Smooth communication between frontend and backend.

📊 Real-time updates – Tasks update instantly on the UI.

🛠️ Technologies Used
Layer	Technology
Frontend	Angular, TypeScript
Backend	Java, Spring Boot
Database	H2 Database
Communication	REST API
Version Control	Git + GitHub
🧰 Prerequisites

Make sure you have installed:

Java 17+

Node.js

Angular CLI

Maven

Git

🛠️ Setup Instructions
1. Clone the Repository
git clone https://github.com/amritanshbhushan/TaskManager.git
cd TaskManager

2. Backend Setup (Java + Spring Boot)
cd java
mvn clean install
mvn spring-boot:run


✅ Backend will run on:
http://localhost:8080

H2 Console (optional for debugging):
http://localhost:8080/h2-console

3. Frontend Setup (Angular)
cd ../taskManagers
npm install
ng serve


✅ Frontend will run on:
http://localhost:4200

📡 API Endpoints (Sample)
✔ Get All Tasks

GET /api/tasks

✔ Add Task

POST /api/tasks

✔ Update Task

PUT /api/tasks/{id}

✔ Delete Task

DELETE /api/tasks/{id}

🧪 Development Workflow
Run Backend:
cd java
mvn spring-boot:run

Run Frontend:
cd taskManagers
ng serve


Open in browser:
👉 http://localhost:4200

📦 Deployment Tips

Package Spring Boot using mvn package and deploy the JAR on a server.

Host Angular build on Netlify, Vercel, or Apache/Nginx.

Use GitHub Actions for CI/CD.

🔑 Notes

H2 database resets on restart (in-memory).

Set spring.jpa.hibernate.ddl-auto=update if needed.

Do NOT expose environment configs or credentials.

📜 License

This project is created for learning and practice purposes.
You may use, modify, or extend it freely with attribution.

👨‍💻 Author

Amritansh Bhushan
Full-Stack Developer | Java + Angular Enthusiast

💡 Future Improvements

📱 Add mobile-responsive UI

🔔 Add task reminders and notifications

🌙 Add dark/light theme toggle

📦 Add persistent DB (MySQL/PostgreSQL)

👥 Add multi-user roles and permissions