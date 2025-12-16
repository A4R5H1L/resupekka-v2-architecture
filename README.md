# Resupekka V2 - Modernized Architecture

> **Team-developed evolution with modern DevOps practices**

[![Django](https://img.shields.io/badge/Django-5.2.9-092E20?logo=django)](https://www.djangoproject.com/)
[![Python](https://img.shields.io/badge/Python-3.13-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![React](https://img.shields.io/badge/React-19.2-61DAFB?logo=react&logoColor=black)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-336791?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat)](LICENSE)

![Project Dashboard](screenshots/project_dashboard.png)

> 📸 [View all screenshots](SCREENSHOTS.md) • *Screenshots show development environment with mock data*

## Project Status

| Metric | Status |
|--------|--------|
| **Current Phase** | Final development, preparing for production |
| **Development Model** | Team collaboration (2 developers) |
| **Target Deployment** | Q1 2026 |
| **Architecture** | Decoupled REST API + React SPA |
| **Test Coverage** | 48 backend tests + additional frontend tests |
| **Task Management** | GitHub Projects with issue tracking |

**Recent Activity:**
- ✅ Production Docker Compose with security hardening complete
- ✅ 8-step LDAP V2 import with multi-pass retry logic
- ✅ Comprehensive test suites (40 LDAP tests + 8 workflow automation tests)
- 🔄 UI testing in progress - multiple issues created for teammate
- 📋 GitHub Projects actively used for sprint planning

**Upcoming:**
- 🚀 Production deployment to SAMK infrastructure
- 🔗 Integration with existing V1 user base (582 users)
- 📊 Data migration from V1 to V2

## Overview

Resupekka V2 is the modernized evolution of a resource allocation management system for SAMK (Satakunta University of Applied Sciences) research units. This version represents a significant architectural shift from solo development to **team-based collaboration** with modern DevOps practices.

**Key Architectural Change:** Unlike V1's monolithic Django templates, V2 uses a **decoupled REST API backend** with a **React SPA frontend**, enabling independent development, testing, and scaling of each layer.

## Version Comparison

| Aspect | V1 (Production) | V2 (Modernized) |
|--------|-----------------|-----------------|
| **Development** | Solo developer | Team (2 developers) |
| **Deployment** | Development mode | Production-ready with Docker Compose |
| **Testing** | Manual testing | Automated test suites (23+ files) |
| **Frontend** | Django templates | React 19 + TypeScript |
| **Workflow** | Direct commits | GitHub Projects + feature branches |
| **DevOps** | Local setup | Dev Containers + Docker Compose |
| **API** | Monolithic views | REST API (Django REST Framework) |
| **Background Tasks** | None | Django-Q (email, LDAP sync) |

## Tech Stack

### Backend
- **Framework:** Django 5.2.9 + Django REST Framework 3.16.1
- **Database:** PostgreSQL 16
- **Background Tasks:** Django-Q2 1.9.0
- **Audit Trail:** django-simple-history 3.10.1
- **Authentication:** Custom LDAP backend (python-ldap 3.4.5)
- **WSGI Server:** Gunicorn (production)

### Frontend
- **Framework:** React 19.2.1 + TypeScript 5.9
- **Build Tool:** Vite 7.2.6
- **Package Manager:** Bun
- **Routing:** TanStack Router 1.140.0
- **State Management:** TanStack Query 5.90.12
- **UI Components:** Radix UI + shadcn/ui
- **Styling:** Tailwind CSS 4.1.17

### DevOps & Infrastructure
- **Development:** VS Code Dev Containers
- **Containerization:** Docker + Docker Compose
- **Web Server:** Nginx 1.29 (production)
- **Proxy Manager:** NPM (Nginx Proxy Manager) + Let's Encrypt
- **Monitoring:** Uptime Kuma
- **API Testing:** Bruno REST client (47+ endpoints)

## Key Modernizations

1. **🏗️ Microservices Architecture**
   - Separate backend API and frontend SPA
   - Independent scaling of services
   - Clear separation of concerns

2. **🔄 Background Task Processing**
   - Django-Q cluster for async operations
   - Email notifications with template system
   - Scheduled LDAP synchronization
   - Independent worker service

3. **🧪 Comprehensive Testing**
   - 23+ automated test files
   - API integration tests
   - LDAP authentication testing
   - Validation and workflow tests
   - Bruno collections for manual API testing

4. **🐳 Production-Ready Deployment**
   - Multi-container Docker Compose setup
   - Health checks on all services
   - Security hardening (read-only containers, capability drops)
   - Automated SSL with Let's Encrypt
   - Database backups via Makefile commands

5. **👨‍💻 Developer Experience**
   - VS Code Dev Containers for consistent environments
   - Hot-reload for both backend and frontend
   - Comprehensive Makefile automation
   - Environment templates (.env.example)
   - Integrated debugging tools (pgAdmin, Mailpit)

6. **🔐 Security Enhancements**
   - Read-only container filesystems
   - Security policies (no-new-privileges)
   - Capability dropping (cap_drop: ALL)
   - Custom LDAP authentication backend
   - Token-based email approvals

7. **📊 Performance Optimizations**
   - Database-level filtering (7s → 1s dashboard load)
   - Hybrid query optimization
   - Enhanced select_related to prevent N+1 queries
   - 85% performance improvement

8. **🎨 Modern Frontend Patterns**
   - File-based routing with TanStack Router
   - Server state management with TanStack Query
   - Type-safe API client
   - Responsive design with Tailwind CSS v4
   - React 19 compiler optimization

## Team Structure

### Contributors

| Role | Contributions |
|------|---------------|
| **Backend Developer** | Django REST API, LDAP V2 with 8-step import, multi-pass supervisor retry logic, Django-Q async email system, 48 automated tests (40 LDAP + 8 workflow), dev container setup, production deployment, Makefile automation |
| **Tech Lead** | React 19 frontend, TypeScript implementation, TanStack Router/Query, shadcn/ui components, Tailwind CSS styling, UI/UX design, additional API tests (331 commits) |

### Collaboration
- GitHub Projects for task management
- Kanban board workflow
- Feature branch development
- Code review process via pull requests
- Multiple active feature branches (8+)

## Project Structure

```
samk-resupekka/
├── server/                # Django REST API
│   ├── core/              # Models, views, serializers
│   ├── audit_trail/       # Change tracking
│   ├── notifications/     # Email system (async via Django-Q)
│   └── integrations/      # LDAP sync (8-step V2 import)
│
├── client/                # React frontend
│   ├── src/
│   │   ├── components/    # UI components (69 files)
│   │   ├── routes/        # TanStack Router pages
│   │   └── hooks/         # Custom React hooks
│
├── .devcontainer/         # VS Code Dev Container (6 services)
├── bruno/                 # API testing (47+ endpoints)
├── legacy/                # V1 reference (226 files)
├── nginx/                 # Production config
├── docker-compose.prod.yml
├── Dockerfile.prod
└── Makefile              # 251 lines automation
```

## Documentation

### Architecture & Design
- **[docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)** - Comprehensive technical architecture
- **[docs/MODERN_PRACTICES.md](docs/MODERN_PRACTICES.md)** - DevOps and development practices
- **[diagrams/system-architecture.md](diagrams/system-architecture.md)** - System architecture diagrams
- **[diagrams/api-structure.md](diagrams/api-structure.md)** - API endpoint organization

### Development & Testing
- **[docs/TESTING_STRATEGY.md](docs/TESTING_STRATEGY.md)** - Testing approach and infrastructure
- **[docs/TEAM_WORKFLOW.md](docs/TEAM_WORKFLOW.md)** - Collaboration and workflow
- **[YOUR_CONTRIBUTIONS.md](YOUR_CONTRIBUTIONS.md)** - Detailed backend developer contributions

### Evolution
- **[docs/IMPROVEMENTS_FROM_V1.md](docs/IMPROVEMENTS_FROM_V1.md)** - Detailed comparison with V1

## Key Features

- **User Management:** Supervisor hierarchy and role-based access control
- **Research Units:** Organizational structure for projects
- **Work Allocation:** Normal and flat-rate work tracking
- **Batch Requests:** Approval workflow for allocations
- **Email Approvals:** Token-based approve/reject via email
- **Audit Trail:** Complete change history with django-simple-history
- **LDAP Integration:** Automated user synchronization with SAMK AD

## User Roles

| Role | Permissions |
|------|-------------|
| **Admin** | Full system access, user management |
| **Manager** | Manage research unit, approve allocations |
| **Project Manager** | View project allocations, submit requests |
| **Supervisor** | View supervised researchers' allocations |
| **Researcher** | View own allocations, submit requests |

## Development Highlights

### Production-Ready Features
✅ Multi-container Docker Compose deployment  
✅ Health checks and monitoring integration  
✅ Automated SSL certificates via NPM  
✅ Database backup automation  
✅ Maintenance mode support  
✅ Security hardening (read-only containers)  
✅ Structured logging with rotation  

### Developer Experience
✅ One-command dev environment setup  
✅ Hot-reload for backend and frontend  
✅ Integrated debugging tools  
✅ Comprehensive Makefile automation  
✅ API testing with Bruno collections  
✅ Environment templates for easy configuration  

### Code Quality
✅ 23+ automated tests  
✅ Type-safe TypeScript frontend  
✅ REST API serialization validation  
✅ LDAP integration testing  
✅ Workflow integration tests  

## Performance Metrics

- **Dashboard Load Time:** 7 seconds → ~1 second (85% improvement)
- **Database Optimization:** Team-level filtering reduces query set from 500+ to 50-100 users
- **Test Coverage:** 23+ test files covering API, auth, LDAP, and workflows
- **API Endpoints:** 47+ documented and tested endpoints

## License

Proprietary software developed for SAMK (Satakunta University of Applied Sciences).

## Acknowledgments

This V2 architecture represents the collaborative effort of the development team, with special credit to the tech lead for the modern React frontend implementation and the backend developer for API design, LDAP integration, and DevOps infrastructure.

---

**Note:** This repository contains architecture documentation only. The source code is maintained separately as proprietary software for SAMK.
