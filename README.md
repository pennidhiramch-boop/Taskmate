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
## PostgreSQL Database

TaskMate uses PostgreSQL hosted on Neon for persistent data storage.

The application initializes its database tables through the backend during startup using `CREATE TABLE IF NOT EXISTS` statements.

### 1. Users Table

The `users` table stores registered user account information.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `id` | SERIAL | PRIMARY KEY | Unique user identifier |
| `name` | VARCHAR(100) | NOT NULL | User's name |
| `email` | VARCHAR(255) | UNIQUE, NOT NULL | User's email address |
| `password` | VARCHAR(255) | NOT NULL | Hashed password |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Account creation timestamp |

### 2. Tasks Table

The `tasks` table stores task information and associates each task with its respective user.

| Column | Data Type | Constraints | Description |
|---|---|---|---|
| `id` | SERIAL | PRIMARY KEY | Unique task identifier |
| `user_id` | INTEGER | FOREIGN KEY, NOT NULL | References the associated user |
| `title` | VARCHAR(255) | NOT NULL | Task title |
| `description` | TEXT | DEFAULT '' | Task description |
| `status` | VARCHAR(20) | DEFAULT 'pending', CHECK | Task completion status |
| `due_date` | DATE | Nullable | Task deadline |
| `created_at` | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP | Task creation timestamp |

The `status` column is restricted to `pending` or `completed`.

The `user_id` column references the `users` table and uses `ON DELETE CASCADE`, ensuring that tasks associated with a deleted user are automatically removed.

### 3. Sessions Table

TaskMate uses the `taskmate_sessions` table to store session information through `connect-pg-simple`.

The session store uses PostgreSQL to persist session data and supports session management across application requests.

### Database Relationships

- A user can have multiple tasks.
- Each task belongs to a specific user.
- The `user_id` column in the `tasks` table references the `id` column in the `users` table.
- The relationship is maintained through a foreign key.
- Deleting a user automatically deletes their associated tasks through `ON DELETE CASCADE`.

### Database Workflow

```mermaid
flowchart TD
    A[User Action] --> B[Express Backend]
    B --> C{Authenticated User?}
    C -->|Yes| D[Execute SQL Query]
    C -->|No| E[Reject or Redirect]
    D --> F[(PostgreSQL)]
    F --> G[Return Query Result]
    G --> H[Update Application Interface]
