# Screenshots

> **Note:** All screenshots show development environment with mock/test data. No real user data is displayed.

## Project Dashboard

The main dashboard showing project cards with status badges, team members, and quick actions.

![Project Dashboard](screenshots/project_dashboard.png)

---

## User Information Card

Detailed user view showing allocation information, supervisor hierarchy, and project assignments.

![User Info Card](screenshots/user_info_card.png)

---

## Edit Allocation Modal

Modal interface for editing work allocations with date pickers and percentage inputs.

![Edit Allocation Modal](screenshots/edit_allocation_modal.png)

---

## New Project Form

Project creation form with validation and research unit selection.

![New Project Form](screenshots/new_project.png)

---

## Email Notification Template

Email notification sent via Django-Q async system, viewed in Mailpit during development. Shows the rejection notification template with SAMK branding.

![Email Template in Mailpit](screenshots/mailpit_rejected_template.png)

---

## Development Environment

VS Code Dev Container setup showing Docker services running: Django API, PostgreSQL, Django-Q worker, pgAdmin, Mailpit, and React dev server.

![Docker Dev Environment](screenshots/docker_dev.png)

---

## Tech Stack Visible in Screenshots

- **Frontend:** React 19 + TypeScript + Tailwind CSS + shadcn/ui
- **Backend:** Django REST Framework API
- **Email:** Django-Q async + Mailpit (dev)
- **DevOps:** Docker Compose + VS Code Dev Containers
