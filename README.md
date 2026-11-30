# TaskMate

> A PostgreSQL-powered task management web application for organizing, managing and tracking daily tasks.

TaskMate is a full-stack task management application that allows users to create personalized accounts and manage their daily tasks through an organized dashboard.

The application supports user authentication, task creation, editing, deletion, completion tracking, due dates and task filtering.

The project uses PostgreSQL to persist user accounts, tasks and session data, ensuring that task information remains associated with the authenticated user.

---

## 🚀 Live Demo

https://taskmate-l64em61du-pennidhi.vercel.app/

---

## 📌 Problem

Managing daily activities without a centralized system can make it difficult to keep track of responsibilities, deadlines and task progress.

Keeping track of tasks manually can lead to missed deadlines, disorganized activities and difficulty identifying completed work.

TaskMate aims to simplify daily task management by providing a personalized platform where users can:

- Create and organize tasks.
- Add descriptions and due dates.
- Update tasks when priorities or details change.
- Track completed and pending tasks.
- Manage their activities through a single dashboard.

---

## 💡 Solution

TaskMate combines:

- HTML, CSS and JavaScript for the frontend.
- Node.js and Express.js for backend functionality.
- PostgreSQL for relational database storage.
- Neon for hosted PostgreSQL database management.
- bcrypt for password hashing.
- Express sessions for user authentication.
- PostgreSQL session storage for persistent session management.
- Vercel for deployment.

The application allows users to manage their tasks through a personalized dashboard while storing their information in a relational PostgreSQL database.

---

## ✨ Features

### User Authentication

Users can register and log in using their email address and password.

Passwords are hashed using bcrypt before being stored in the database.

### Personalized Dashboard

Each authenticated user accesses their own task dashboard.

Tasks are associated with the logged-in user's ID to ensure that users can manage their own task data.

### Task Management

Users can:

- Create new tasks.
- Add task descriptions.
- Set due dates.
- Edit existing tasks.
- Delete tasks.
- Mark tasks as completed or pending.

### Task Filtering

Users can organize and view their tasks based on their completion status.

### Dark and Light Mode

The application supports dark and light themes to provide a customizable viewing experience.

### Session Management

Authenticated sessions are maintained using Express sessions and PostgreSQL session storage.

### Persistent Database Storage

User accounts, tasks and session data are stored in PostgreSQL, allowing application data to persist beyond individual browser sessions.

---

## 🏗️ Architecture

TaskMate follows a client-server architecture in which the frontend communicates with the Node.js and Express.js backend.

The backend handles authentication, session management, task operations and database communication.

The application uses PostgreSQL hosted on Neon for persistent storage.

```text
                         ┌──────────────────────┐
                         │        USER          │
                         │   Task Management    │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │   TaskMate Frontend  │
                         │    HTML, CSS, JS     │
                         └──────────┬───────────┘
                                    │
                                    ▼
                         ┌──────────────────────┐
                         │   Node.js & Express  │
                         │      Backend         │
                         └──────────┬───────────┘
                                    │
                    ┌───────────────┴───────────────┐
                    │                               │
                    ▼                               ▼
          ┌──────────────────┐           ┌──────────────────┐
          │ Authentication   │           │ Task Management  │
          │ Session Handling│           │    API Routes    │
          └────────┬─────────┘           └────────┬─────────┘
                   │                              │
                   └──────────────┬───────────────┘
                                  │
                                  ▼
                       ┌──────────────────────┐
                       │     PostgreSQL       │
                       │       Neon           │
                       └──────────┬───────────┘
                                  │
                    ┌─────────────┴─────────────┐
                    │                           │
                    ▼                           ▼
                  users                       tasks

                         session storage
                               │
                               ▼
                         PostgreSQL
```

---

## 🗄️ PostgreSQL Database

PostgreSQL is used as the persistent relational database for the application.

Neon provides the hosted PostgreSQL database used by the project.

### Database Tables

#### 1. `users`

Stores registered user account information.

Important fields include:

- `id`
- `name`
- `email`
- `password`
- `created_at`

#### 2. `tasks`

Stores task information associated with individual users.

Important fields include:

- `id`
- `user_id`
- `title`
- `description`
- `status`
- `due_date`
- `created_at`

#### 3. `taskmate_sessions`

Stores authenticated session information using PostgreSQL session storage.

The session table is managed through `connect-pg-simple`.

Important session data includes:

- `sid`
- `sess`
- `expire`

### Database Relationship

```text
        users
          │
          │ 1
          │
          │
          │ N
          ▼
        tasks

  taskmate_sessions
          │
          ▼
     Session Storage
```

Each user can have multiple tasks.

Each task belongs to a single user through the `user_id` foreign key.

Deleting a user removes their associated tasks through the `ON DELETE CASCADE` constraint.

---

## 🔄 How the PostgreSQL Workflow Works

When a user interacts with TaskMate:

```text
1. User registers or logs in
              ↓
2. Backend validates user credentials
              ↓
3. Authenticated session is created
              ↓
4. Session data is stored in PostgreSQL
              ↓
5. User creates or manages tasks
              ↓
6. Backend executes PostgreSQL queries
              ↓
7. Tasks are stored or updated
              ↓
8. Tasks are retrieved based on user ID
              ↓
9. Dashboard displays the user's tasks
```

TaskMate uses PostgreSQL to maintain persistent records of user accounts, tasks and sessions.

The database ensures that task operations are associated with the authenticated user instead of relying only on frontend state.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Frontend structure |
| CSS3 | Application styling |
| JavaScript | Frontend functionality |
| Node.js | Backend runtime environment |
| Express.js | Backend framework and API handling |
| PostgreSQL | Relational database |
| Neon | Hosted PostgreSQL database |
| pg | PostgreSQL connectivity |
| bcrypt | Password hashing |
| express-session | Session-based authentication |
| connect-pg-simple | PostgreSQL session storage |
| dotenv | Environment variable management |
| Vercel | Application deployment |
| GitHub | Source code and version control |

---

## 📂 Project Structure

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

---

## 🔌 API Routes

The application uses Express.js API routes to handle authentication, session management and task operations.

### `/api/register`

Registers a new user.

Validates registration details, hashes the password using bcrypt and stores the user information in PostgreSQL.

### `/api/login`

Authenticates a user using their email address and password.

Creates an authenticated session after successful login.

### `/api/me`

Retrieves information about the currently authenticated user.

### `/api/logout`

Logs out the authenticated user and destroys their session.

### `/api/tasks`

Retrieves tasks associated with the authenticated user.

### `/api/tasks`

Creates a new task for the authenticated user.

### `/api/tasks/:id`

Updates an existing task.

### `/api/tasks/:id`

Deletes a task associated with the authenticated user.

---

## 💻 Getting Started

### Prerequisites

Make sure you have installed:

- Node.js
- npm
- PostgreSQL
- Git

### Clone the Repository

```bash
git clone https://github.com/pennidhiramch-boop/Taskmate.git
```

Move into the project directory:

```bash
cd Taskmate
```

Install dependencies:

```bash
npm install
```

### Environment Variables

Create a `.env` file in the project root directory.

Add:

```env
DATABASE_URL=your_postgresql_connection_string
SESSION_SECRET=your_session_secret
```

Replace the values with your actual PostgreSQL connection string and a secure session secret.

> Never commit database credentials, session secrets or sensitive environment variables to GitHub.

### Run Locally

Start the application:

```bash
npm start
```

Open:

```text
http://localhost:3000
```

---

## 🚀 Deployment

The application is deployed using Vercel.

### Production Application

https://taskmate-l64em61du-pennidhi.vercel.app/

The production application connects to the hosted PostgreSQL database through environment variables configured in the deployment environment.

---

## 🎥 Demo Video

### TaskMate Application and PostgreSQL Demo

This video demonstrates the TaskMate application, including user authentication, task management features and PostgreSQL database operations.

Watch the Demo:

[YouTube Video Link]

---

## 🐘 PostgreSQL Database Demo

The PostgreSQL database is hosted using Neon.

The demonstration will showcase the application's database tables and how user accounts, tasks and session data are stored and managed.

The demo will cover:

```text
User Registration / Login
          ↓
       users
          ↓
    User Sessions
          ↓
 taskmate_sessions
          ↓
     Task Creation
          ↓
        tasks
          ↓
 Task Updates / Completion / Deletion
```

The database demonstration will show how the application interacts with PostgreSQL and how task data is associated with individual users.

---

## 🔐 Security

Passwords are hashed using bcrypt before being stored in PostgreSQL.

Environment variables are used to manage sensitive configuration values.

Authenticated sessions are stored in PostgreSQL through `connect-pg-simple`.

HTTP-only cookies are used to prevent direct JavaScript access to session cookies.

Secure cookies are enabled in production.

Task operations are restricted to authenticated users.

Database queries associate task operations with the authenticated user's ID.

User-associated tasks are deleted when their corresponding account is deleted through the database foreign key constraint.

---

## 📚 What I Learned

Building this project helped me understand:

- PostgreSQL database design and relational data management.
- Creating database tables and implementing foreign key relationships.
- Connecting PostgreSQL with Node.js using the `pg` library.
- Building REST API endpoints using Express.js.
- Implementing authentication and session management.
- Using bcrypt for password hashing.
- Managing user-specific database operations.
- Implementing CRUD operations using PostgreSQL.
- Using Neon as a hosted PostgreSQL database.
- Deploying a database-connected application using Vercel.
- Managing environment variables across development and deployment environments.

---

## 🔮 Future Improvements

Possible future improvements include:

- Task priority levels.
- Task categorization.
- Search functionality.
- Reminders and notifications.
- Improved dashboard analytics.
- Additional task organization features.

---

## 🔗 Links

### Live Demo

https://taskmate-l64em61du-pennidhi.vercel.app/

### GitHub Repository

https://github.com/pennidhiramch-boop/Taskmate

### YouTube Demo

[YouTube Video Link]

---

## 👩‍💻 Author

Pennidhi Chalkapalli

B.Tech CSE Student

GitHub:

https://github.com/pennidhiramch-boop

---


## ⭐ Project

If you find this project interesting, feel free to explore the repository and try the live application.
