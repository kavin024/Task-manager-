# Student Task Manager

A complete beginner-friendly full-stack task management application for students built with React, Flask, and MySQL.

## Description

The Student Task Manager allows students to add, view, edit, and delete tasks. It features a clean user interface with task filtering, search functionality, and completion tracking. The application demonstrates a full-stack architecture where the React frontend communicates with a Python Flask backend, which in turn interacts with a MySQL database.

## Features

- **Accounts & Authentication**: Register and sign in with email + password; each account only sees its own data
- **Daily Email Reminders**: Optional configurable daily summary email of pending, overdue and upcoming tasks
- **Add Tasks**: Create new tasks with title, description, status, priority, due date and project
- **View Tasks**: Display tasks in cards, kanban board, calendar and list views
- **Edit Tasks**: Modify task details including title, description, and status
- **Delete Tasks**: Remove tasks with confirmation dialog
- **Mark as Completed**: Change task status from Pending to Completed
- **Subtasks & Tags**: Break tasks down and organise them with colour-coded tags
- **Projects**: Group tasks into projects with progress tracking
- **Focus Mode**: Track focused work sessions and totals
- **Notes**: Keep project-linked notes
- **Analytics**: Completion rate, productivity trends and priority distribution
- **Filter & Search**: Filter by status and search across tasks, projects and notes
- **Dark / Light Theme**: System-aware theming
- **Responsive Design**: Works on desktop, tablet, and mobile devices

## Tech Stack

```
React
JavaScript
CSS
Python
Flask
MySQL
REST API
Axios
Bearer Token Auth
SMTP (daily reminders)
GitHub Actions (scheduled reminders)
Git
GitHub
```

## Architecture

```text
React Frontend (GitHub Pages)
       |
       | HTTPS / REST API + Bearer token
       ↓
Python Flask Backend (Render)
       |
       | SQL
       ↓
MySQL Database (FreeDB)

GitHub Actions (daily cron) ──POST──> /api/internal/send-daily-reminders
                                            |
                                            ↓
                                        SMTP email
```

The React frontend never connects directly to MySQL. All database operations go through the Flask REST API, and every data endpoint requires a valid session token.

## Project Structure

```text
student-task-manager/
│
├── frontend/
│   ├── src/
│   │   ├── components/        # UI: TaskForm, KanbanBoard, Calendar,
│   │   │                      #   FocusMode, Analytics, Projects, Notes,
│   │   │                      #   AuthScreen, AccountSettings, shells, ...
│   │   ├── context/           # AuthContext, ThemeContext, ToastContext
│   │   ├── services/
│   │   │   └── api.js         # Axios client + bearer token handling
│   │   ├── styles/            # tokens.css, components.css, layout.css, auth.css
│   │   ├── App.jsx
│   │   ├── main.jsx
│   │   └── index.css
│   │
│   ├── package.json
│   ├── .gitignore
│   └── README.md
│
├── backend/
│   ├── app.py                 # Flask app, all REST routes
│   ├── auth.py                # Password hashing, tokens, require_auth
│   ├── reminders.py           # Daily reminder builder + SMTP sender
│   ├── database.py            # MySQL connection helpers
│   ├── claim_legacy_data.py   # One-time: assign pre-auth rows to an account
│   ├── run_migrations.py      # Applies SQL files in database/migrations
│   ├── database/migrations/   # 001..013 additive SQL migrations
│   ├── test_*.py              # Standalone API/auth/reminder test scripts
│   ├── requirements.txt
│   ├── .env.example
│   └── .gitignore
│
├── .github/workflows/
│   ├── deploy.yml             # Builds frontend -> GitHub Pages
│   └── reminders.yml          # Daily cron -> reminder endpoint
│
├── .gitignore
└── README.md
```

## Prerequisites

Before running the application, ensure you have installed:

- **Node.js** (version 14 or higher)
- **Python** (version 3.8 or higher)
- **MySQL** (community server or workbench)
- **Git**

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/student-task-manager.git
cd student-task-manager
```

### 2. Database Setup

Create an empty database (MySQL will create the tables for you):

```sql
CREATE DATABASE student_task_manager;
```

Then apply all schema migrations from the backend folder:

```bash
cd backend
python run_migrations.py
```

Migrations are **additive** and safe to re-run; already-applied ones are skipped.

### 3. Backend Setup

```bash
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Copy .env.example and configure
copy .env.example .env

# Edit .env with your MySQL credentials
# DB_HOST=localhost
# DB_USER=root
# DB_PASSWORD=your_mysql_password
# DB_NAME=student_task_manager

# Apply the schema
python run_migrations.py

# Run the Flask backend
python app.py
```

The backend will run on `http://localhost:5000`

> Reminder emails are optional locally. Leave the `SMTP_*` variables blank and the
> reminder endpoint returns `503` instead of sending anything.

### 4. Frontend Setup

```bash
cd frontend

# Install npm dependencies
npm install

# Start the Vite development server
npm run dev
```

The frontend will run on `http://localhost:5173`

### 5. Running the Complete Application

You need two terminal windows:

**Terminal 1 - Backend:**
```bash
cd backend
venv\Scripts\activate
python app.py
```

**Terminal 2 - Frontend:**
```bash
cd frontend
npm run dev
```

Then open the React development URL (typically `http://localhost:5173`) in your web browser.

## Environment Variables

The backend reads configuration from `backend/.env` (see `.env.example`). Never commit the real `.env`.

```env
# Database
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=your_mysql_password
DB_NAME=student_task_manager

# Comma-separated browser origins allowed to call the API
CORS_ORIGINS=https://kavin024.github.io,http://localhost:5173,http://127.0.0.1:5173

# Public frontend URL used in the reminder email button
FRONTEND_URL=https://kavin024.github.io/Task-manager-/

# Daily reminder email delivery (leave blank to disable)
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USERNAME=your_smtp_username
SMTP_PASSWORD=your_smtp_password
SMTP_FROM_EMAIL=reminders@example.com

# Shared secret the scheduled GitHub Action sends as X-Reminder-Token
REMINDER_JOB_TOKEN=generate_a_long_random_string
```

## API Documentation

### GET /api/tasks

Retrieve all tasks.

- **Success**: `200 OK` - Returns JSON array of tasks
- **Error**: `500 Internal Server Error`

### GET /api/tasks/<id>

Retrieve a single task by ID.

- **Success**: `200 OK` - Returns JSON task object
- **Not Found**: `404 Not Found` - `{"error": "Task not found"}`

### POST /api/tasks

Create a new task.

**Request:**
```json
{
  "title": "Learn Flask",
  "description": "Build REST APIs using Flask",
  "status": "Pending"
}
```

- **Success**: `201 Created` - `{"message": "Task created successfully"}`
- **Validation Error**: `400 Bad Request` - `{"error": "Task title is required"}`

### PUT /api/tasks/<id>

Update an existing task.

**Request:**
```json
{
  "title": "Learn Flask",
  "description": "Complete Flask REST API",
  "status": "Completed"
}
```

- **Success**: `200 OK` - `{"message": "Task updated successfully"}`
- **Not Found**: `404 Not Found` - `{"error": "Task not found"}`

### DELETE /api/tasks/<id>

Delete a task.

- **Success**: `200 OK` - `{"message": "Task deleted successfully"}`
- **Not Found**: `404 Not Found` - `{"error": "Task not found"}`

## Authentication

Every data endpoint requires a session token. Pass it as:

```http
Authorization: Bearer <token>
```

| Method | Endpoint | Description |
| ------ | -------- | ----------- |
| POST | `/api/auth/register` | Create an account, returns a token |
| POST | `/api/auth/login` | Sign in, returns a token |
| POST | `/api/auth/logout` | Invalidate the current token |
| GET | `/api/auth/me` | Current user profile |
| GET | `/api/auth/preferences` | Reminder preferences |
| PUT | `/api/auth/preferences` | Update reminder preferences |

Registration body:

```json
{ "name": "Kavin", "email": "kavin@example.com", "password": "at-least-8-chars" }
```

- Passwords are hashed with `werkzeug.security`.
- Tokens are random strings; only their SHA-256 hash is stored, and they expire after 7 days.
- The frontend stores the raw token in `localStorage` and attaches it to every request.

## Reminders

- Every account gets **one daily email at 06:00 Asia/Kolkata (IST)** — a fixed schedule. Users can enable/disable reminders and choose the destination address, but the time and timezone are not configurable (the API rejects custom values with `400`).
- A GitHub Actions cron (`.github/workflows/reminders.yml`) calls the internal endpoint once a day at `00:30 UTC` (≈06:00 IST):

```http
POST /api/internal/send-daily-reminders
X-Reminder-Token: <REMINDER_JOB_TOKEN>
```

- The token is compared with `hmac.compare_digest`. A wrong or missing token returns `403`.
- If SMTP is not configured the endpoint returns `503` (no email is sent).
- **Delivery is best-effort at-most-once per IST day, not exactly-once.** A MySQL advisory lock (`GET_LOCK`) serializes overlapping runs and the workflow uses a `concurrency` group, so concurrent passes cannot both send. A `reminder_deliveries` row (`UNIQUE(user_id, reminder_date, status)`) makes a user be skipped once a `sent` row exists for the day; a send that fails is recorded as `failed` and may be retried the same day. SMTP gives no acknowledgement we can trust for a true exactly-once claim.
- The endpoint returns only aggregate counts (never recipient addresses), and the workflow logs only the HTTP status and those counts.

### Reminder schedule note

The schedule is intentionally fixed to satisfy a "free services only" daily 6 AM IST requirement — there is no per-user scheduler to run. If per-user times were ever needed, a free option is a single GitHub Actions cron that wakes every 15–30 minutes and lets the backend send to users whose chosen local time is due; that is deliberately **not** implemented here.


### Claiming pre-auth data

Rows created before authentication existed have `user_id = NULL` and are hidden from
all accounts. To hand them to one account, run once from `backend/`:

```bash
python claim_legacy_data.py you@example.com        # assign old rows
python claim_legacy_data.py you@example.com --dry-run
```

## Deployment

- **Backend (Render)**: set all variables from the `.env.example` list above. Add `tzdata` is already in `requirements.txt`.
- **Frontend (GitHub Pages)**: `.github/workflows/deploy.yml` builds with `secrets.VITE_API_URL`.
- **GitHub Actions secrets**: `REMINDER_JOB_TOKEN` (shared with the backend) and `VITE_API_URL`.
- The reminders workflow runs daily at `00:30 UTC` (≈06:00 IST) and can be triggered manually from the Actions tab.

## Testing

Automated backend tests are standalone scripts (no pytest needed). Run each from `backend/`:

```bash
python test_db.py
python test_api.py
python test_auth.py
python test_reminders.py
python test_notes.py
python test_focus.py
python test_analytics.py
python test_migrations.py
```

`test_migrations.py` is offline (no database): it checks the runner aborts on unexpected
SQL errors, the "already exists" whitelist stays narrow, and migrations 008–013 are
additive. `test_reminders.py` stubs SMTP so no real email is sent and verifies the
advisory lock, duplicate-delivery protection and invalid job tokens. `test_auth.py`
covers register/login/logout, token expiry, and cross-user ownership isolation.

> These scripts talk to whatever database `backend/.env` points at. If that is a
> production database, the test users/rows are created there — point `.env` at a
> scratch database when you can.

Manual CRUD checklist:

### Create
- [ ] Add valid task
- [ ] Empty title rejected
- [ ] Task appears in list
- [ ] Task saved in MySQL

### Read
- [ ] All tasks load
- [ ] Single task endpoint works
- [ ] Empty database handled

### Update
- [ ] Edit task
- [ ] Change title
- [ ] Change description
- [ ] Change status

### Delete
- [ ] Delete task
- [ ] Confirmation works
- [ ] Deleted task disappears

### Filter
- [ ] All
- [ ] Pending
- [ ] Completed

### Search
- [ ] Search title
- [ ] Search description
- [ ] No-result state

## Future Improvements

Possible features for future implementation:

- OAuth / social login
- Two-factor authentication
- Push notifications
- Recurring tasks
- Native mobile app
- Shared / collaborative task lists

## Git Setup

Initialize Git and create meaningful commits:

```bash
git init

# Stage 1: Initial project setup
git add .
git commit -m "Initial project setup"

# Stage 2: Create MySQL database
git add backend/database.py
git commit -m "Create MySQL database"

# Stage 3: Create Flask backend
git add backend/app.py
git commit -m "Create Flask backend"

# Stage 4: Add REST API CRUD operations
git add backend/app.py
git commit -m "Add REST API CRUD operations"

# Stage 5: Create React frontend
git add frontend/
git commit -m "Create React frontend"

# Stage 6: Add task components
git add frontend/src/components/
git commit -m "Add task components"

# Stage 7: Connect React with Flask API
git add frontend/src/services/api.js
git commit -m "Connect React with Flask API"

# Stage 8: Add search and filtering
git add frontend/src/App.jsx
git commit -m "Add search and filtering"

# Stage 9: Improve UI
git add frontend/src/index.css
git commit -m "Improve UI"

# Stage 10: Add validation and error handling
git commit -m "Add validation and error handling"

# Stage 11: Update README
git commit -m "Update README"

# Do NOT commit:
# - .env
# - venv/
# - node_modules/
```

## Repository

Repository name: `Task-manager-`


* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f1f5f9;
    color: #243247;
}

.container {
    max-width: 1050px;
    margin: 32px auto;
    padding: 0 16px;
}

h1 {
    font-size: 28px;
    margin-bottom: 24px;
}

h2 {
    font-size: 20px;
    margin: 0 0 20px;
}

.panel {
    background: white;
    padding: 24px;
    border: 1px solid #dce3eb;
    border-radius: 8px;
    margin-bottom: 24px;
}

.fields {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 16px;
}

label {
    display: block;
    font-size: 14px;
    font-weight: bold;
    margin-bottom: 14px;
}

input, select, textarea {
    display: block;
    width: 100%;
    padding: 10px;
    margin-top: 7px;
    border: 1px solid #b9c4d0;
    border-radius: 5px;
    font: inherit;
    font-weight: normal;
    background: white;
}

textarea {
    resize: vertical;
}

button {
    background: #2459a6;
    color: white;
    border: 0;
    border-radius: 5px;
    padding: 10px 20px;
    cursor: pointer;
    font: inherit;
}

button:hover {
    filter: brightness(0.9);
}

.heading {
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 10px;
}

.heading p {
    margin: 0 0 16px;
}

.table-wrap {
    overflow-x: auto;
}

table {
    width: 100%;
    border-collapse: collapse;
    font-size: 14px;
}

th, td {
    text-align: left;
    padding: 12px;
    border-bottom: 1px solid #e0e5eb;
    overflow-wrap: anywhere;
}

th {
    background: #edf2f7;
    white-space: nowrap;
}

.status {
    display: inline-block;
    padding: 5px 9px;
    border-radius: 5px;
    white-space: nowrap;
}

.pending {
    background: #fff0c2;
    color: #795000;
}

.in-progress {
    background: #dbeafe;
    color: #174a91;
}

.completed {
    background: #dcfce7;
    color: #166534;
}

.delete-btn {
    background: #b83232;
    padding: 7px 12px;
    font-size: 13px;
}

#error {
    color: #b83232;
    font-size: 14px;
}

.empty {
    text-align: center;
    color: #64748b;
}

@media (max-width: 600px) {
    .fields {
        grid-template-columns: 1fr;
        gap: 0;
    }

    .panel {
        padding: 16px;
    }

    h1 {
        font-size: 23px;
    }
}

