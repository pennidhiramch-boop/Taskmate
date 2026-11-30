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
    C --> H[Vercel Deployment]
```

## PostgreSQL Database

TaskMate uses PostgreSQL as its relational database and Neon as its cloud database provider.

The database contains three main tables:

### 1. Users Table

Stores registered user information.

| Column | Data Type | Description |
|---|---|---|
| `id` | SERIAL | Primary key |
| `name` | VARCHAR(100) | User's name |
| `email` | VARCHAR(255) | Unique email address |
| `password` | VARCHAR(255) | Hashed password |
| `created_at` | TIMESTAMP | Account creation timestamp |

### 2. Tasks Table

Stores task information associated with individual users.

| Column | Data Type | Description |
|---|---|---|
| `id` | SERIAL | Primary key |
| `user_id` | INTEGER | Foreign key referencing users |
| `title` | VARCHAR(255) | Task title |
| `description` | TEXT | Task description |
| `status` | VARCHAR(20) | Pending or completed |
| `due_date` | DATE | Task deadline |
| `created_at` | TIMESTAMP | Task creation timestamp |

### 3. Sessions Table

The `taskmate_sessions` table is used by PostgreSQL session storage to maintain authenticated user sessions.

| Column | Description |
|---|---|
| `sid` | Session identifier |
| `sess` | Session data |
| `expire` | Session expiration timestamp |

The session table is managed through `connect-pg-simple`.

## Database Relationships

- Each user can have multiple tasks.
- Each task belongs to a single user.
- The `user_id` column in the tasks table references the `id` column in the users table.
- Deleting a user removes their associated tasks through the `ON DELETE CASCADE` constraint.

```mermaid
erDiagram
    USERS ||--o{ TASKS : owns

    USERS {
        SERIAL id PK
        VARCHAR name
        VARCHAR email UK
        VARCHAR password
        TIMESTAMP created_at
    }

    TASKS {
        SERIAL id PK
        INTEGER user_id FK
        VARCHAR title
        TEXT description
        VARCHAR status
        DATE due_date
        TIMESTAMP created_at
    }
```

## API Endpoints

TaskMate uses REST API endpoints to handle authentication and task management.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/register` | Register a new user |
| POST | `/api/login` | Authenticate a user |
| GET | `/api/me` | Retrieve the current user's information |
| POST | `/api/logout` | Log out the user |
| GET | `/api/tasks` | Retrieve the authenticated user's tasks |
| POST | `/api/tasks` | Create a new task |
| PATCH | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |

## Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Application structure |
| CSS3 | Styling and responsive interface |
| JavaScript | Frontend functionality |
| Node.js | Backend runtime environment |
| Express.js | Backend framework and API handling |
| PostgreSQL | Relational database |
| Neon | Cloud PostgreSQL hosting |
| `pg` | PostgreSQL database connectivity |
| `bcrypt` | Password hashing |
| `express-session` | Session-based authentication |
| `connect-pg-simple` | PostgreSQL session storage |
| `dotenv` | Environment variable management |
| Vercel | Application deployment |

## Project Structure

```text
TaskMate/
│
├── public/
│   ├── login.html
│   ├── script.js
│   └── style.css
│
├── views/
│   └── index.html
│
├── .gitignore
├── README.md
├── db.js
├── package-lock.json
├── package.json
├── server.js
└── vercel.json
```

## Installation and Setup

Follow these steps to run TaskMate locally.

### Prerequisites

- Node.js
- npm
- PostgreSQL database
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/pennidhiramch-boop/Taskmate.git
```

### 2. Navigate to the Project Directory

```bash
cd Taskmate
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory.

```env
DATABASE_URL=your_postgresql_connection_string
SESSION_SECRET=your_session_secret
```

Replace the values with your actual PostgreSQL connection string and a secure session secret.

### 5. Start the Application

```bash
npm start
```

### 6. Access the Application

Open the following URL in your browser:

```text
http://localhost:3000
```

## Security

- Passwords are hashed using bcrypt before being stored in the database.
- Session-based authentication is implemented using Express sessions.
- Session data is stored in PostgreSQL.
- HTTP-only cookies are used to prevent direct JavaScript access to session cookies.
- Secure cookies are enabled in production.
- Task operations are restricted to authenticated users.
- Database queries associate task operations with the authenticated user's ID.
- User-associated tasks are deleted when their corresponding account is deleted.

## Demo Video

<escape>[YouTube Demo – Coming Soon](YOUR_YOUTUBE_VIDEO_LINK)</escape>

The demo video will showcase the application, its features, user authentication and PostgreSQL database operations.

## Challenges Faced

- Integrating PostgreSQL with the Node.js backend.
- Implementing session-based authentication and persistent session storage.
- Ensuring tasks remain associated with the correct authenticated user.
- Implementing CRUD operations using PostgreSQL queries.
- Configuring the application for deployment using Vercel.
- Managing environment variables and database connectivity across local and production environments.

## What I Learned

- Integrating PostgreSQL into a web application using Node.js and Express.js.
- Designing relational database tables and implementing foreign key relationships.
- Building REST APIs for CRUD operations.
- Implementing authentication and session management.
- Using bcrypt for password hashing.
- Managing user-specific database operations.
- Connecting a cloud-hosted PostgreSQL database using Neon.
- Deploying a full-stack application using Vercel.
- Understanding the interaction between frontend, backend, database and deployment environments.

## Future Improvements

- Add task priority levels.
- Add reminders and notifications.
- Implement search functionality.
- Add task categorization.
- Improve dashboard analytics and productivity tracking.
- Introduce additional customization options.

## Project Links

- **GitHub Repository:** [TaskMate](https://github.com/pennidhiramch-boop/Taskmate)
- **Live Application:** [TaskMate](https://taskmate-l64em61du-pennidhi.vercel.app/)
- **Demo Video:** <escape>[YouTube Link – Coming Soon](YOUR_YOUTUBE_VIDEO_LINK)</escape>

---

## Author

**Pennidhi Chalkapalli**

Built as part of the PostgreSQL Challenge to explore database integration, backend development, authentication and deployment through a hands-on project.
