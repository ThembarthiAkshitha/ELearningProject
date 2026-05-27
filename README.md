# Learning Management System (LMS)

A Full Stack Learning Management System built using:

- React JS
- Node JS
- Express JS
- SQLite
- CSS

This platform allows students to take quizzes, instructors to manage courses and quizzes, and admins to monitor the system.

---

# Features

## Student Features

- View all available courses
- View quizzes under each course
- Start quizzes
- Re-attempt failed quizzes
- View completed quizzes
- Track quiz analytics
- View quiz results
- Earn certificates after completing all quizzes in a course

---

## Instructor Features

- Create courses
- Create quizzes
- Add questions and options
- Update quizzes
- Delete quizzes
- Manage student quiz activities

---

## Admin Features

- Manage instructors
- Manage students
- Monitor platform activities

---

# Demo Login Credentials

## Admin

```txt
Email: akshitha@gmail.com
Password: akshitha123*
```

---

## Instructor

```txt
Email: priya@gmail.com
Password: priya123*
```

---

## Student

```txt
Email: hyma@gmail.com
Password: hyma123*
```

---

# Tech Stack

## Frontend

- React JS
- React Router DOM
- CSS

## Backend

- Node JS
- Express JS
- SQLite
- JWT Authentication
- bcrypt

---

# Folder Structure

```txt
project-root/
│
├── public/
├── src/
│   ├── components/
│   ├── App.js
│   └── index.js
│
├── sample_backend/
│   ├── server.js
│   ├── sample.db
│   └── package.json
│
├── package.json
└── README.md
```

---

# Installation

## Clone Repository

```bash
git clone <your-repository-url>
```

---

# Frontend Setup

Install dependencies:

```bash
npm install
```

Run frontend:

```bash
npm start
```

Frontend runs on:

```txt
http://localhost:3000
```

---

# Backend Setup

Go to backend folder:

```bash
cd sample_backend
```

Install dependencies:

```bash
npm install
```

Run backend server:

```bash
node index.js
```

Backend runs on:

```txt
http://localhost:3001
```

---

# Main Functionalities

## Authentication

- User Registration
- User Login
- JWT Authentication

---

## Course Management

- Create Courses
- Update Courses
- Delete Courses
- Display Courses

---

## Quiz Management

- Create Quizzes
- Update Quizzes
- Delete Quizzes
- Display Quizzes

---

## Question Management

- Add Questions
- Add Options
- Update Questions
- Delete Questions

---

## Quiz Attempt System

- Students can attempt quizzes
- Scores are calculated automatically
- Pass/Fail status generated
- Failed quizzes can be re-attempted
- Passed quizzes become completed

---

## Results & Analytics

- Total Courses
- Total Quizzes
- Completed Quizzes
- Pending Quizzes
- Average Score
- Recent Quiz Results

---

## Certificates

Certificates are automatically generated when:

- A student completes all quizzes in a course
- All quizzes are passed successfully

---

# API Endpoints

## Authentication

| Method | Endpoint | Description |
|---|---|---|
| POST | `/register/` | Register user |
| POST | `/login/` | Login user |

---

## Users

| Method | Endpoint |
|---|---|
| GET | `/users/` |
| GET | `/users/:userId/` |

---

## Courses

| Method | Endpoint |
|---|---|
| GET | `/courses/` |
| POST | `/courses/` |
| PUT | `/courses/:courseId/` |
| DELETE | `/courses/:courseId/` |

---

## Quizzes

| Method | Endpoint |
|---|---|
| GET | `/quizzes/` |
| GET | `/quizzes/:quizId/` |
| POST | `/quizzes/` |
| PUT | `/quizzes/:quizId/` |
| DELETE | `/quizzes/:quizId/` |

---

## Questions

| Method | Endpoint |
|---|---|
| GET | `/quizzes/:quizId/questions/` |
| POST | `/questions/` |
| PUT | `/questions/:questionId/` |
| DELETE | `/questions/:questionId/` |

---

## Results

| Method | Endpoint |
|---|---|
| GET | `/results/:studentId` |

---

## Certificates

| Method | Endpoint |
|---|---|
| GET | `/certificates/:studentId` |

---

# Database

Database used:

```txt
SQLite
```

Database file:

```txt
sample.db
```

---

# Future Improvements

- Quiz Timer
- Leaderboard
- PDF Certificate Download
- Email Notifications
- Dark Mode
- Charts and Graph Analytics
- Course Enrollment System
- Mobile Responsive Design

---

# Author

Akshitha

---