# DevFlow – Team Task & Workflow Management Platform

DevFlow is a collaborative project and task management platform designed to help teams organize projects, assign responsibilities, track progress, and manage their work efficiently.

It provides a centralized workspace where team members can collaborate on projects, manage tasks, monitor deadlines, and track activities through a structured workflow.

## Project Overview

Managing multiple projects and coordinating tasks across team members can become challenging without a proper workflow. DevFlow aims to simplify this process by providing an organized platform for project management, task tracking, and team collaboration.

The application follows a structured workflow where projects are created, team members are added, tasks are assigned, and progress is monitored through different stages.

## Key Features

- **User Authentication:** Secure registration and login using JWT authentication.
- **Project Management:** Create projects and manage project members.
- **Task Management:** Create, update, assign, and organize tasks.
- **Kanban Board:** Track tasks through different workflow stages.
- **Task Prioritization:** Set task priorities and due dates.
- **Team Collaboration:** Manage project members and task assignments.
- **Comments & Activity Tracking:** Maintain task discussions and activity history.
- **Dashboard:** View project summaries, task statistics, and overdue tasks.
- **Access Control:** Ensure project-level authorization and membership validation.

## Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | React.js, JavaScript, Vite |
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Authentication | JWT, bcrypt |
| API Communication | REST APIs |
| Testing | Pytest |
| Containerization | Docker, Docker Compose |

## Application Workflow

1. **User Registration & Login**
   - Users register and securely sign in.
   - JWT authentication is used to manage authenticated sessions.

2. **Project Creation**
   - Users create new projects.
   - The project creator becomes the project owner.

3. **Team Collaboration**
   - Project owners add members to their projects.
   - Access is controlled based on project membership and roles.

4. **Task Management**
   - Users create tasks with descriptions, priorities, due dates, and assignees.
   - Tasks can only be assigned to members of the respective project.

5. **Task Workflow**
   - Tasks move through four predefined stages:
     - To Do
     - In Progress
     - In Review
     - Done
   - Invalid workflow transitions are rejected by the backend.

6. **Progress Tracking**
   - Users can filter tasks and view them in Kanban or list format.
   - Comments and activity history help track discussions and changes.
   - Project summaries provide an overview of completed, pending, and overdue tasks.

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
       Business Logic Layer
                 |
             SQLAlchemy
                 |
            PostgreSQL
```

## Project Goals

- Build a practical full-stack web application.
- Implement secure authentication and authorization.
- Understand REST API development and backend architecture.
- Work with relational databases and ORM-based data management.
- Implement structured business logic and workflow validation.
- Improve application reliability through backend testing.

---

**DevFlow – Plan, Collaborate, and Get Things Done.**
