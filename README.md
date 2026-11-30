# TaskMate

TaskMate is a PostgreSQL-powered task management web application for organizing, managing and tracking daily tasks.

TaskMate helps users manage their daily activities through a personalized task dashboard.

The application supports user authentication, task creation, editing, deletion, completion tracking, due dates and task filtering.

The project also uses PostgreSQL to persist user accounts, tasks and session data.

## 🚀 Live Demo

https://taskmate-l64em61du-pennidhi.vercel.app/

## 📌 Problem

Managing daily activities without a centralized system can make it difficult to keep track of responsibilities, deadlines and task progress.

This process can become disorganized.

TaskMate aims to simplify this process by allowing the user to:

- Create and organize tasks
- Add task descriptions
- Set task deadlines
- Track completed and pending tasks
- Manage daily activities through a personalized dashboard

The application then uses the task management workflow to help users organize and track their daily work.

## 💡 Solution

TaskMate combines:

- HTML, CSS and JavaScript for the web application
- Node.js and Express.js for backend functionality
- PostgreSQL for persistent data storage
- Neon for hosted PostgreSQL and database management
- bcrypt for password hashing
- Express sessions for authentication
- Vercel for deployment

The application stores user accounts, tasks and session information so that task data can persist across sessions and remain associated with the appropriate user.

## ✨ Features

### User Authentication

Users can register and log in using their name, email and password.

Passwords are hashed using bcrypt before being stored in PostgreSQL.

### Task Management

Users can provide:

- Task title
- Task description
- Due date

### Task Operations

Users can:

- Create tasks
- Edit existing tasks
- Delete tasks
- Mark tasks as completed or pending

### Task Filtering

Users can filter tasks based on their completion status.

### Dark and Light Mode

The application supports dark and light themes for a customizable dashboard experience.

### Personalized Task Management

Tasks are associated with the authenticated user's account so that users can manage their own task data.

### Persistent Storage

User accounts, tasks and session information are stored in PostgreSQL so that application data persists beyond individual browser sessions.

## 🏗️ Architecture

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
                       │       through Neon   │
                       └──────────┬───────────┘
                                  │
                 ┌────────────────┼────────────────┐
                 │                │                │
                 ▼                ▼                ▼
               users             tasks       taskmate_sessions
```

## 🗄️ PostgreSQL Database

PostgreSQL is used as the persistent relational database for the application.

Neon provides the hosted PostgreSQL database and dashboard used by the project.

### Database Tables

### 1. users

Stores registered user account information.

Important fields include:

- `id`
- `name`
- `email`
- `password`
- `created_at`

### 2. tasks

Stores the user's task information.

Important fields include:

- `id`
- `user_id`
- `title`
- `description`
- `status`
- `due_date`
- `created_at`

### 3. taskmate_sessions

Stores session information used by the application's authentication system.

Important session data includes:

- `sid`
- `sess`
- `expire`

### Database Relationship

```text
users
    │
    ▼
   tasks
```

Each user can have multiple tasks, and each task belongs to a single user through the `user_id` foreign key.

The session table stores authenticated session information separately through PostgreSQL session storage.

## 🔄 How the PostgreSQL Workflow Works

When a user starts using TaskMate:

```text
1. User registers or logs in
                ↓
2. Express.js validates the credentials
                ↓
3. Authenticated session is created
                ↓
4. Session information is stored in PostgreSQL
                ↓
5. User creates or manages tasks
                ↓
6. Backend executes PostgreSQL queries
                ↓
7. Task information is inserted or updated
                ↓
8. Tasks are retrieved based on the authenticated user ID
```

This allows the application to maintain persistent records instead of keeping task information only in browser state.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML | Frontend structure |
| CSS | Styling |
| JavaScript | Application functionality |
| Node.js | Backend runtime environment |
| Express.js | Backend framework |
| PostgreSQL | Persistent relational database |
| Neon | Hosted PostgreSQL database |
| pg | PostgreSQL connectivity |
| bcrypt | Password hashing |
| express-session | Session management |
| connect-pg-simple | PostgreSQL session storage |
| dotenv | Environment variable management |
| Vercel | Deployment |
| GitHub | Source code and version control |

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

## 🔌 API Routes

The application uses Express.js API routes to communicate with the database and authentication workflow.

### `/api/register`

Registers a new user and stores their account information in PostgreSQL.

### `/api/login`

Authenticates the user using their email address and password.

### `/api/me`

Retrieves information about the currently authenticated user.

### `/api/logout`

Destroys the authenticated user's session.

### `GET /api/tasks`

Retrieves tasks associated with the authenticated user.

### `POST /api/tasks`

Stores a new task in PostgreSQL.

### `PATCH /api/tasks/:id`

Updates an existing task associated with the authenticated user.

### `DELETE /api/tasks/:id`

Deletes a task associated with the authenticated user.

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

Create a `.env` file.

Add:

```env
DATABASE_URL=your_postgresql_connection_string
SESSION_SECRET=your_session_secret
```

Replace the values with your actual PostgreSQL connection string and a secure session secret.

Never commit database credentials or session secrets to GitHub.

### Run Locally

Start the application:

```bash
npm start
```

Open:

```text
http://localhost:3000
```

## 🚀 Deployment

The application is deployed using Vercel.

### Production Application

https://taskmate-l64em61du-pennidhi.vercel.app/

The production deployment uses environment variables for the PostgreSQL database configuration.

## 🎥 Demo Videos

### TaskMate Application Demo

This video demonstrates the complete TaskMate application, including user registration, authentication, task management, task updates and the overall user experience.

Watch the Application Demo:

https://youtu.be/VsKTo3rLEy4?si=yWjTrN9Nbps7lZNW

### PostgreSQL Database Demo

This video demonstrates the PostgreSQL database used by the application through Neon, including the stored user records, task data and database tables.

Watch the PostgreSQL Demo:

https://youtu.be/z69o4PXpNtg?si=ihE0TVRGKB6o2AfV

## 🐘 PostgreSQL Database Demo

The PostgreSQL database can be viewed through the Neon dashboard.

The demonstration will show the application creating, updating and deleting records and those records being stored in PostgreSQL.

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

Screenshots or a video of the PostgreSQL tables will be included as part of the project demonstration.

## 🔐 Security

Passwords are hashed using bcrypt before being stored in PostgreSQL.

Environment variables are used for sensitive configuration.

Session data is stored using PostgreSQL session storage.

HTTP-only cookies are used to prevent direct JavaScript access to session cookies.

Secure cookies are enabled in production.

Task operations are restricted to authenticated users.

Database queries associate task operations with the authenticated user's ID.

Never commit database credentials or session secrets to GitHub.

## 📚 What I Learned

Building this project helped me understand:

- PostgreSQL database design
- Relational database relationships
- Connecting a Node.js application to PostgreSQL
- Using Neon as a hosted PostgreSQL platform
- Creating Express.js API routes
- Implementing CRUD operations
- Session-based authentication
- Password hashing using bcrypt
- Persisting application data
- Managing user-specific task operations
- Deploying a database-backed application on Vercel

## 🔮 Future Improvements

Possible future improvements include:

- Task priority levels
- Task categorization
- Search functionality
- Reminders and notifications
- Improved dashboard analytics
- Additional task organization features

## 🔗 Links

### Live Demo

https://taskmate-l64em61du-pennidhi.vercel.app/

### GitHub Repository

https://github.com/pennidhiramch-boop/Taskmate

### Medium Article

https://medium.com/@pennidhichalkapalli/building-taskmate-exploring-postgresql-beyond-the-basics-3123720c3db7?sharedUserId=pennidhichalkapalli

## 👩‍💻 Author

Pennidhi Chalkapalli

B.Tech CSE Student

GitHub:

https://github.com/pennidhiramch-boop

## ⭐ Project

If you find this project interesting, feel free to explore the repository and try the live demo.
