🚀 Online Quiz & Assessment Platform

A Full Stack Microservices-Based Online Quiz & Assessment Platform built using Java Spring Boot, Spring Cloud, React.js, PostgreSQL, and JWT Authentication.

This project enables Admins to create and manage quizzes while allowing Users to securely attempt quizzes and view their results. The application follows a Microservices Architecture for better scalability, maintainability, and modular development.

📌 Project Overview

The Online Quiz & Assessment Platform is designed to provide a secure and efficient environment for conducting online quizzes.

The application consists of multiple independent microservices that communicate through REST APIs, Spring Cloud Gateway, Netflix Eureka, and Feign Client.

The frontend is built with React.js and Tailwind CSS, while the backend is powered by Spring Boot Microservices with PostgreSQL as the database.

🏗️ Project Architecture
                        React Frontend
                              │
                              │
                     Spring Cloud Gateway
                              │
     ┌───────────────┬───────────────┬───────────────┐
     │               │               │               │
 Auth Service   Question Service   Quiz Service   Result Service
     │               │               │               │
     └───────────────┴───────────────┴───────────────┘
                              │
                       PostgreSQL Database
                              │
                     Eureka Discovery Server
🚀 Tech Stack
Backend
Java 17
Spring Boot
Spring Cloud
Spring Data JPA
Spring Security
JWT Authentication
Netflix Eureka
Spring Cloud Gateway
OpenFeign
Maven
Frontend
React.js
Vite
Tailwind CSS
Axios
React Router DOM
Database
PostgreSQL
Tools
IntelliJ IDEA
VS Code
Postman
Git
GitHub

✨ Features
👨‍💼 Admin Module
Secure Login
Add Questions
Manage Questions
Create Quiz
View All Results
Dashboard

👨‍🎓 User Module
User Registration
Secure Login
JWT Authentication
View Available Quizzes
Attempt Quiz
Automatic Score Calculation
View Result History
User Profile

🔐 Authentication & Security
JWT Authentication
Role-Based Authorization
BCrypt Password Encryption
Protected REST APIs
Secure Login & Registration

⚙️ Microservices
Authentication Service
Question Service
Quiz Service
Result Service
API Gateway
Eureka Discovery Server

📂 Project Structure
Online-Quiz-Assessment-Platform
│
├── api-gateway
├── auth-service
├── question-service
├── quiz-service
├── result-service
├── frontend-react
└── README.md
