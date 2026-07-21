# 🚀 Online Quiz & Assessment Platform

## Overview

The **Online Quiz & Assessment Platform** is a Full Stack Microservices-based web application designed to simplify the process of creating, managing, and attempting quizzes. The application provides separate functionalities for **Administrators** and **Users**, ensuring secure access through **JWT Authentication** and a scalable architecture using **Spring Cloud Microservices**.

The backend is built using **Spring Boot Microservices**, while the frontend is developed with **React.js** and **Tailwind CSS**. All services communicate through **Spring Cloud Gateway**, **Netflix Eureka**, and **OpenFeign**, with **PostgreSQL** used as the database.

---

# Key Features

## Admin Module

- Secure administrator login using JWT Authentication.
- Add new quiz questions.
- Manage question repository.
- Create quizzes from available questions.
- View all users' quiz results.
- Access a dedicated admin dashboard.

---

## User Module

- User registration and secure login.
- Browse available quizzes.
- Attempt quizzes.
- Automatic score calculation after quiz submission.
- View personal quiz history and results.
- Access user profile.

---

# Microservices

The application is divided into the following independent services:

| Service | Description |
|----------|-------------|
| Authentication Service | Handles user registration, login, JWT generation, and authentication. |
| Question Service | Manages question-related operations such as adding and retrieving questions. |
| Quiz Service | Creates quizzes, fetches quiz questions, and processes quiz attempts. |
| Result Service | Stores quiz scores and retrieves user and admin result data. |
| API Gateway | Routes all client requests to the appropriate microservice. |
| Eureka Server | Provides service discovery for all microservices. |

---

# Technology Stack

## Backend

- Java 17
- Spring Boot
- Spring Security
- Spring Data JPA
- Spring Cloud
- Netflix Eureka
- Spring Cloud Gateway
- OpenFeign
- JWT Authentication
- Maven

## Frontend

- React.js
- Vite
- Tailwind CSS
- Axios
- React Router DOM

## Database

- PostgreSQL

---

# Application Workflow

1. Users register or log in using secure JWT authentication.
2. Administrators create and manage quiz questions.
3. Administrators generate quizzes from available questions.
4. Users log in and view the list of available quizzes.
5. Users attempt quizzes and submit their answers.
6. The system automatically evaluates the responses and calculates the score.
7. Quiz results are stored in the Result Service.
8. Users can view their own quiz history, while administrators can view all users' results.

---

# Security

The application uses **JWT (JSON Web Token)** for authentication and authorization.

- Secure Login & Registration
- Role-Based Authorization (Admin/User)
- BCrypt Password Encryption
- Protected REST APIs

---

# System Architecture

```text
                          React Frontend
                                 │
                                 │
                                 ▼
                      Spring Cloud API Gateway
                                 │
        ┌──────────────┬──────────────┬──────────────┬──────────────┐
        ▼              ▼              ▼              ▼
 Authentication   Question Service   Quiz Service   Result Service
    Service
        │              │              │              │
        └──────────────┴──────────────┴──────────────┘
                        │
                        ▼
                  PostgreSQL Database

             Netflix Eureka Discovery Server
       (Registers and discovers all microservices)
```

---

# Project Structure

```text
Online-Quiz-Assessment-Platform
│
├── Eureka Server
├── API Gateway
├── Authentication Service
├── Question Service
├── Quiz Service
├── Result Service
└── Frontend (React)
```

---

# Functional Modules

### Authentication
- User Registration
- User Login
- JWT Token Generation
- Authorization

### Question Management
- Add Questions
- View Questions
- Manage Question Bank

### Quiz Management
- Create Quiz
- Fetch Quiz Questions
- Submit Quiz

### Result Management
- Save Quiz Result
- View User Results
- View All Results

---

# Learning Outcomes

This project helped in gaining practical experience with:

- Building scalable Microservices Architecture
- Spring Boot Development
- Spring Cloud Components
- Service Discovery using Netflix Eureka
- API Routing with Spring Cloud Gateway
- Inter-Service Communication using OpenFeign
- JWT Authentication & Authorization
- REST API Development
- PostgreSQL Database Integration
- React.js Frontend Development
- Full Stack Application Development

---

# Future Enhancements

- Cloud Deployment
- Docker Containerization
- Kubernetes Integration
- Quiz Timer
- Leaderboard
- Email Notifications
- Analytics Dashboard
- CI/CD Pipeline
- Performance Monitoring

---

## Current Status

✅ The complete application is successfully running on the local machine.

All microservices are communicating successfully through **Spring Cloud Gateway** and **Netflix Eureka**, with secure JWT authentication and PostgreSQL database integration.
