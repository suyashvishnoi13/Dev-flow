
# DevFlow – Team Task & Workflow Management Platform

DevFlow is a full-stack collaborative project and task management platform designed to help teams organize projects, assign responsibilities, track progress, and manage workflows efficiently.

The platform provides a centralized workspace for project management, team collaboration, task prioritization, deadline monitoring, and activity tracking, with secure authentication and role-based access control.

## Key Features

- **Secure Authentication:** User registration and login using JWT authentication and bcrypt password hashing.
- **Project Management:** Create and manage projects with dedicated project owners and members.
- **Task Management:** Create, update, assign, and organize tasks with priorities and deadlines.
- **Kanban Board:** Visualize task progress through structured workflow stages.
- **List View:** View and manage tasks through a structured list interface.
- **Advanced Filtering:** Filter tasks by project, status, priority, assignee, and search queries.
- **Team Collaboration:** Add project members and assign responsibilities.
- **Comments & Activity Tracking:** Maintain task discussions and track activity history.
- **Dashboard & Analytics:** Monitor project summaries, task statistics, and overdue tasks.
- **Access Control:** Enforce project-level authorization and membership validation.
- **Workflow Validation:** Prevent invalid task status transitions through backend business logic.

## Technology Stack

| Layer | Technologies |
|-------|-------------|
| Frontend | React 18, JavaScript, Vite, React Router, CSS |
| Backend | Python, FastAPI, Pydantic v2 |
| Database | PostgreSQL 16 |
| ORM | SQLAlchemy 2 |
| Authentication | JWT, PyJWT, bcrypt |
| API Communication | REST APIs |
| Testing | Pytest, FastAPI TestClient |
| Containerization | Docker, Docker Compose |
| Version Control | Git, GitHub |

## System Architecture

```text
                  DevFlow
                     |
              React.js + Vite
                     |
                 REST APIs
                     |
                  FastAPI
                     |
          Authentication & Authorization
                     |
            Business Logic Layer
                     |
                 SQLAlchemy
                     |
                 PostgreSQL
```

The application follows a layered architecture that separates the frontend, API endpoints, authentication, business logic, and database operations to improve maintainability and testability.

## Application Workflow

### 1. User Authentication

- Users register and log in securely.
- Passwords are protected using bcrypt hashing.
- JWT tokens authenticate subsequent API requests.

### 2. Project Management

- Authenticated users can create projects.
- The project creator automatically becomes the project owner.
- Project owners can add team members.

### 3. Task Management

- Create tasks with titles, descriptions, priorities, assignees, and due dates.
- Tasks can only be assigned to members of the corresponding project.
- Users can filter and search tasks based on multiple parameters.

### 4. Task Workflow

Tasks progress through four predefined stages:

```text
To Do
  |
  v
In Progress
  |
  v
In Review
  |
  v
Done
```

Backend validation ensures that invalid workflow transitions are rejected with an HTTP 422 response.

### 5. Collaboration & Progress Tracking

- Team members can participate in task discussions.
- Activity history records task-related changes.
- Dashboard summaries provide insights into pending, completed, and overdue tasks.

## Getting Started

### Prerequisites

Ensure the following tools are installed:

- Node.js 20 LTS or later
- Python 3.11 or later
- PostgreSQL 16
- Docker and Docker Compose (optional)
- Git

### Installation Using Docker

Clone the repository:

```bash
git clone https://github.com/suyashvishnoi13/dashborad-task-management.git
cd dashborad-task-management
```

Configure the environment:

```bash
cp .env.example .env
```

Build and start the application:

```bash
docker compose up --build
```

Access the application:

| Service | URL |
|---------|-----|
| Frontend | http://localhost:5173 |
| Backend | http://localhost:8000 |
| Swagger API Documentation | http://localhost:8000/docs |

The backend initializes the database schema and seeds demonstration data on the first startup.

## Manual Installation

### Backend Setup

```bash
cd backend

python -m venv .venv
```

Activate the virtual environment.

**Windows:**

```bash
.venv\Scripts\activate
```

**Linux/macOS:**

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Configure the environment variables.

**Linux/macOS:**

```bash
export DATABASE_URL="postgresql+psycopg://workflow:workflow@localhost:5432/workflow"
export SECRET_KEY="dev-secret-change-me"
```

**Windows PowerShell:**

```powershell
$env:DATABASE_URL="postgresql+psycopg://workflow:workflow@localhost:5432/workflow"
$env:SECRET_KEY="dev-secret-change-me"
```

Ensure the PostgreSQL database and corresponding user exist before starting the backend.

```bash
uvicorn app.main:app --reload --port 8000
```

### Frontend Setup

Open a separate terminal:

```bash
cd frontend

npm install

cp .env.example .env

npm run dev
```

For Windows PowerShell, use `Copy-Item .env.example .env` instead of `cp` if needed.

## Environment Variables

| Variable | Description |
|----------|-------------|
| DATABASE_URL | PostgreSQL database connection URL |
| SECRET_KEY | Secret key used for JWT signing |
| CORS_ORIGINS | Allowed frontend origins |
| VITE_API_BASE_URL | Backend API base URL |

Use a strong secret key in production and never commit actual credentials or `.env` files to version control.

## Demo Accounts

The following accounts are available for local demonstration and testing.

| Email | Password | Role |
|-------|----------|------|
| admin@example.com | admin123 | Administrator |
| lead@example.com | lead123 | Project Owner |
| dev@example.com | dev123 | Project Member |

**Note:** Demo credentials are intended for local development only. Disable or replace them before production deployment.

## REST API Endpoints

### Authentication

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register a user |
| POST | `/api/auth/token` | Authenticate a user |
| GET | `/api/auth/me` | Get current user |
| GET | `/api/users` | Retrieve users |

### Project Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/projects` | Create a project |
| GET | `/api/projects` | Retrieve accessible projects |
| GET | `/api/projects/{id}` | Retrieve project details |
| POST | `/api/projects/{id}/members` | Add project members |
| GET | `/api/projects/{id}/summary` | Retrieve project statistics |

### Task Management

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/projects/{id}/tasks` | Create a task |
| GET | `/api/tasks` | Retrieve and filter tasks |
| GET | `/api/tasks/{id}` | Retrieve task details |
| PATCH | `/api/tasks/{id}` | Update task information |
| POST | `/api/tasks/{id}/comments` | Add a task comment |

### Dashboard

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/dashboard/summary` | Retrieve dashboard statistics |

Interactive API documentation is available through Swagger UI at `/docs`.

## Project Structure

```text
dashborad-task-management/
|
|-- frontend/
|   |-- src/
|   |-- package.json
|   |-- .env.example
|
|-- backend/
|   |-- app/
|   |   |-- api/
|   |   |-- core/
|   |   |-- db/
|   |   |-- models/
|   |   |-- schemas/
|   |   |-- services/
|   |
|   |-- tests/
|   |-- requirements.txt
|
|-- docker-compose.yml
|-- .env.example
|-- README.md
```

## Security

DevFlow implements backend security mechanisms to protect user information and project resources.

- Secure password hashing using bcrypt.
- JWT-based authentication.
- Project-level role and membership validation.
- Server-side input validation using Pydantic.
- Task assignment authorization.
- Workflow transition validation.
- Unauthorized project access returns HTTP 404 to prevent resource disclosure.
- Environment-based configuration for sensitive credentials.

## Testing

The backend includes automated tests using Pytest and FastAPI TestClient.

Run the test suite:

```bash
cd backend
pytest -q
```

### Test Coverage Areas

- User authentication
- Project creation
- Project membership authorization
- Task assignment validation
- Task workflow transitions
- Comments and activity tracking
- Dashboard summaries
- Overdue task detection

The test suite uses an in-memory SQLite database, eliminating the need for a running PostgreSQL instance during testing.

## Engineering Highlights

- Layered backend architecture with separation of concerns.
- RESTful API design using FastAPI.
- Relational database management using PostgreSQL and SQLAlchemy.
- Project-level authorization and access control.
- Structured workflow and business rule validation.
- Automated backend testing.
- Containerized development environment using Docker Compose.

## Future Enhancements

- Real-time collaboration using WebSockets.
- Email and in-app notifications.
- Drag-and-drop Kanban interactions.
- Recurring tasks and automated reminders.
- Advanced project analytics.
- File attachments and document sharing.
- Database migrations using Alembic.
- CI/CD pipeline integration.

## Project Objectives

- Develop a practical full-stack project management platform.
- Implement secure authentication and authorization.
- Design maintainable REST APIs and backend services.
- Implement relational database models and business logic.
- Improve application reliability through automated testing.
- Simplify application deployment using containerization.

## Attribution

A learning and demonstration project built using React, FastAPI, PostgreSQL, and Docker.

---

**DevFlow — Plan, Collaborate, and Get Things Done.**
