# TaskMate

**TaskMate** is a PostgreSQL-powered task management web application that allows users to organize, manage and track their daily tasks through a personalized account. It combines a simple frontend with a Node.js and Express backend, session-based authentication and persistent PostgreSQL storage.

🌐 **Live Application:** [TaskMate](https://taskmate-l64em61du-pennidhi.vercel.app/)

---

## Overview

TaskMate was built to provide a simple and organized way to manage daily tasks while exploring the integration of PostgreSQL with a full-stack web application.

Users can register, log in and manage their personal tasks, including adding descriptions, setting due dates, updating task details, marking tasks as completed and deleting tasks.

The application stores user accounts, tasks and session data in PostgreSQL, ensuring that task data is associated with the appropriate user.

## Problem Statement

Managing daily activities without a centralized system can make it difficult to keep track of responsibilities, deadlines and task progress.

TaskMate addresses this problem by providing a personal task management platform where users can organize their tasks, track completion status and manage their daily activities through a single application.

## Features

- **User Registration and Login:** Create an account and authenticate using email and password.
- **Password Hashing:** Passwords are securely hashed using bcrypt.
- **Personalized Accounts:** Each user accesses and manages their own tasks.
- **Task Creation:** Add tasks with titles, descriptions and due dates.
- **Task Updates:** Edit existing task details.
- **Task Completion:** Mark tasks as pending or completed.
- **Task Deletion:** Delete tasks that are no longer required.
- **Task Filtering:** Organize tasks based on their status.
- **Dark and Light Mode:** Switch between visual themes.
- **Persistent Storage:** Store user accounts and tasks in PostgreSQL.
- **Session Management:** Maintain authenticated sessions using PostgreSQL session storage.

## How TaskMate Works

1. **Registration:** Users create an account by entering their name, email and password.
2. **Authentication:** The backend validates user credentials and manages authenticated sessions.
3. **Task Management:** Users create, update, complete and delete their tasks through the interface.
4. **Database Operations:** The backend executes SQL queries to store and retrieve task information.
5. **User-Specific Access:** Tasks are retrieved and modified based on the authenticated user's ID.
6. **Persistence:** User accounts, tasks and session data are stored in PostgreSQL.

## Architecture

TaskMate follows a client-server architecture in which the frontend communicates with the Express.js backend, which handles authentication, session management and task operations.

The backend connects to PostgreSQL hosted on Neon to store and retrieve application data.

```mermaid
flowchart TD
    A[User] --> B[TaskMate Frontend]
    B --> C[Node.js and Express Backend]
    C --> D[Authentication and Session Management]
    C --> E[Task Management API]
    D --> F[(Neon PostgreSQL)]
    E --> F
    D --> G[PostgreSQL Session Store]
    G --> F
    C --> H[Vercel Deployment
]
