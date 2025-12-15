# Technical Architecture

This document provides a comprehensive overview of Resupekka V2's technical architecture, including the modern stack, API design, frontend integration, background task processing, and database structure.

## Modern Stack Overview

### Architecture Philosophy

Resupekka V2 adopts a **modern microservices-inspired architecture** with clear separation between:
- **Backend API** (Django + DRF) - Data management and business logic
- **Frontend SPA** (React + TypeScript) - User interface and client-side state
- **Background Workers** (Django-Q) - Async processing for emails and LDAP sync
- **Database** (PostgreSQL 16) - Persistent data storage
- **Reverse Proxy** (Nginx) - Static file serving and request routing

This separation enables:
- Independent scaling of components
- Technology-specific optimizations
- Clear API contracts
- Easier testing and maintenance

### Technology Choices & Rationale

#### Backend: Django 5.2 + Django REST Framework
**Why Django?**
- Proven enterprise framework with 15+ years of stability
- Built-in admin interface for quick data management
- Rich ecosystem (django-simple-history, django-q2)
- Strong ORM for complex queries
- LDAP authentication support via python-ldap

**Why DRF?**
- Industry-standard REST API framework
- Powerful serialization system with validation
- Browsable API for development
- Class-based views for code reusability
- Built-in authentication and permissions

#### Frontend: React 19 + TypeScript
**Why React 19?**
- Latest version with compiler optimizations
- Component reusability and composability
- Massive ecosystem and community
- React 19 compiler reduces boilerplate

**Why TypeScript?**
- Type safety catches bugs at compile time
- Better IDE autocomplete and refactoring
- Self-documenting code with interfaces
- Easier collaboration in teams

**Modern React Patterns:**
- **TanStack Router** - File-based routing, type-safe navigation
- **TanStack Query** - Server state management, automatic caching
- **Radix UI** - Accessible component primitives
- **shadcn/ui** - Copy-paste component library
- **Tailwind CSS v4** - Utility-first styling

#### Build Tools: Vite + Bun
**Why Vite?**
- Lightning-fast HMR (Hot Module Replacement)
- Native ES modules in development
- Optimized production builds
- Better than webpack for modern React

**Why Bun?**
- 20-40x faster than npm/yarn
- Drop-in Node.js replacement
- Built-in TypeScript support
- Smaller Docker images

#### Database: PostgreSQL 16
- ACID compliance for data integrity
- Advanced query capabilities (JSON, window functions)
- Proven scalability
- Django's recommended database
- Excellent Django ORM support

## API Architecture

### REST API Design

The API follows RESTful principles with Django REST Framework:

#### Resource Endpoints

```
/api/
├── users/
│   ├── GET/POST - List/Create users
│   ├── me/ - Current authenticated user
│   ├── options/ - User dropdown options
│   ├── {id}/ - User detail/update/delete
│   ├── {id}/reports/ - User's reports
│   └── {id}/projects/ - User's projects
│
├── research-units/
│   ├── GET/POST - List/Create units
│   └── {id}/ - Unit detail/update/delete
│
├── projects/
│   ├── GET/POST - List/Create projects
│   ├── {id}/ - Project detail/update/delete
│   ├── {id}/members/{user_id}/ - Remove member
│   ├── {id}/allocations/{user_id}/ - Person allocations
│   ├── filters/ - Filter options
│   ├── table/ - Table view data
│   └── table/person-view/ - Person-specific view
│
├── project-statuses/
│   ├── GET/POST - List/Create statuses
│   └── {id}/ - Status detail/update/delete
│
├── work-allocations/
│   ├── GET/POST - List/Create allocations
│   └── {id}/ - Allocation detail/update/delete
│
└── work-allocation-requests/
    ├── GET/POST - List/Create requests
    ├── {id}/ - Request detail/update/delete
    └── token/{token}/
        ├── approve/ - Token-based approval
        └── reject/ - Token-based rejection
```

### API Patterns

#### Serializers
DRF serializers handle:
- Data validation before database write
- Type conversion (strings to dates, etc.)
- Nested relationships
- Custom validation methods

Example pattern:
```python
class ProjectSerializer(serializers.ModelSerializer):
    members = UserSerializer(many=True, read_only=True)
    research_unit = ResearchUnitSerializer(read_only=True)
    
    class Meta:
        model = Project
        fields = '__all__'
    
    def validate_name(self, value):
        # Custom validation logic
        return value
```

#### ViewSets & Generic Views
- **ListCreateAPIView** - GET list + POST create
- **RetrieveUpdateDestroyAPIView** - GET/PUT/PATCH/DELETE detail
- **Custom actions** - Token approval/rejection endpoints

#### Request/Response Flow
```
Client Request
    ↓
Django URL routing
    ↓
Authentication middleware
    ↓
View (permission check)
    ↓
Serializer validation
    ↓
Database transaction
    ↓
Serializer output
    ↓
JSON Response
```

### Authentication

#### Custom LDAP Backend
Located in `server/core/auth_backends.py`:

```python
class SAMKLDAPBackend:
    """Custom LDAP authentication matching production"""
    - Authenticates against SAMK Active Directory
    - Creates/updates Django user on login
    - Maps LDAP groups to Django permissions
    - Supports email-based username lookup
```

**Authentication Flow:**
1. User submits credentials
2. Backend queries LDAP server
3. LDAP validates credentials
4. Django creates/updates user record
5. Session established with cookie

**Session Management:**
- Cookie-based sessions (not tokens)
- Django's built-in session middleware
- Secure, HttpOnly cookies
- Configurable session timeout

## Frontend Integration

### React Application Structure

```
client/src/
├── routes/           # TanStack Router pages
│   ├── __root.tsx    # Root layout
│   ├── index.tsx     # Dashboard
│   ├── projects/     # Project management
│   └── users/        # User management
│
├── components/       # Reusable UI components
│   ├── ui/          # shadcn/ui primitives
│   └── custom/      # App-specific components
│
├── api/             # API client
│   ├── client.ts    # Fetch wrapper
│   └── endpoints/   # Type-safe endpoint functions
│
├── lib/             # Utilities
│   └── utils.ts     # Helper functions
│
└── App.tsx          # Application entry
```

### State Management Strategy

#### Server State (TanStack Query)
For data fetched from API:
```typescript
const { data, isLoading } = useQuery({
  queryKey: ['projects'],
  queryFn: () => api.projects.list()
})
```

Benefits:
- Automatic caching
- Background refetching
- Optimistic updates
- Deduplication

#### Client State (React Hooks)
For UI-only state:
- `useState` for local component state
- `useContext` for theme, auth status
- No Redux/Zustand needed (TanStack Query handles server state)

### API Client Pattern

Type-safe API calls:
```typescript
// api/endpoints/projects.ts
export const projectsApi = {
  list: () => fetch<Project[]>('/api/projects/'),
  get: (id: number) => fetch<Project>(`/api/projects/${id}/`),
  create: (data: CreateProject) => fetch<Project>('/api/projects/', {
    method: 'POST',
    body: JSON.stringify(data)
  })
}
```

### Routing

**File-based routing with TanStack Router:**
- `/routes/index.tsx` → `/dashboard`
- `/routes/projects/index.tsx` → `/dashboard/projects`
- `/routes/projects/$id.tsx` → `/dashboard/projects/123`

Type-safe navigation:
```typescript
const navigate = useNavigate()
navigate({ to: '/projects/$id', params: { id: '123' } })
```

## Background Tasks

### Django-Q Architecture

**Django-Q** handles asynchronous operations:

#### Configuration
```python
Q_CLUSTER = {
    'name': 'resupekka',
    'workers': 4,                    # Parallel workers
    'timeout': 300,                  # 5 min task timeout
    'retry': 360,                    # Retry failed tasks
    'queue_limit': 50,               # Max queued tasks
    'bulk': 10,                      # Bulk operations
    'orm': 'default',               # Use Django ORM
    'catch_up': False,              # Don't run missed schedules
}
```

#### Task Types

**1. Email Notifications**
```python
# Async email sending
async_task(
    'notifications.tasks.send_approval_email',
    request_id=123,
    manager_email='manager@samk.fi'
)
```

**2. LDAP Synchronization**
```python
# Scheduled LDAP sync
schedule(
    'integrations.tasks.sync_ldap_users',
    schedule_type='cron',
    cron='0 2 * * *'  # Daily at 2 AM
)
```

#### Separate QCluster Service

In production (`docker-compose.prod.yml`):
```yaml
qcluster:
  command: python manage.py qcluster
  # Independent service from main app
  # Shares database with main app
  # Processes queued tasks asynchronously
```

Benefits:
- Non-blocking API responses
- Fault isolation (worker crashes don't affect app)
- Independent scaling
- Resource management

### Email System

**Location:** `server/notifications/`

**Features:**
- Template-based emails with Django templates
- Token-based approve/reject links
- Batch notification support
- Integration with Django-Q for async sending

**Email Workflow:**
1. User creates work allocation request
2. System generates secure token
3. Django-Q queues email task
4. QCluster worker sends email via SMTP
5. Manager clicks approve/reject link
6. Token validates and processes action

## Database Design

### Key Models

#### User Model (Extended)
```python
- Standard Django User fields
- LDAP synchronization fields
- Supervisor relationship (self-referential FK)
- Research unit membership
- Contract end date
- Work percentage
```

#### Research Unit
```python
- Name, code
- Manager (FK to User)
- Description
- Active status
```

#### Project
```python
- Name, short name
- Research unit (FK)
- Project managers (M2M to User)
- Members (M2M to User)
- Status, priority
- Dates (start, end, target)
```

#### Work Allocation
```python
- User (FK)
- Project (FK)
- Year, month
- Allocation percentage
- Flat rate hours
- History tracking (django-simple-history)
```

#### Work Allocation Request
```python
- Requester (FK to User)
- Status (FK to RequestStatus)
- Batch allocations (reverse FK)
- Access token (for email approvals)
- Approval/rejection metadata
```

### Optimizations

**Performance Enhancements:**
1. **Database-level filtering** - Team-based queries reduce dataset from 500+ to 50-100 users
2. **select_related** - Prevent N+1 queries for foreign keys
3. **prefetch_related** - Efficient many-to-many loading
4. **Indexing** - Database indexes on frequently queried fields
5. **Hybrid Q() queries** - Catch cross-team collaborations

**From performance report:**
- Dashboard load: 7s → 1s (85% improvement)
- Single-query optimization
- Enhanced select_related chains
- Database distinct for deduplication

## Audit Trail

**django-simple-history** provides:
- Automatic change tracking
- Historical records table for each tracked model
- Who changed what and when
- Revert capability
- Complete audit log

**Implementation:**
```python
class WorkAllocation(models.Model):
    # ... fields ...
    history = HistoricalRecords(
        excluded_fields=['updated_at']  # Don't track auto-timestamps
    )
```

**Audit Features:**
- Password excluded from history
- User association for changes
- Timestamp for every modification
- Historical queries: `allocation.history.all()`

## Security Considerations

### Container Security

**Read-only filesystems:**
```yaml
read_only: true
tmpfs:
  - /tmp:mode=1777,size=100M  # Temporary writable space
```

**Capability dropping:**
```yaml
cap_drop:
  - ALL  # Remove all Linux capabilities
security_opt:
  - no-new-privileges:true
```

### Application Security

- **CSRF protection** - Django middleware
- **SQL injection prevention** - ORM parameterized queries
- **XSS protection** - React auto-escaping
- **Secure cookies** - HttpOnly, Secure flags
- **Token-based actions** - Secure random tokens for email approvals
- **HTTPS enforcement** - NPM with Let's Encrypt

## Deployment Architecture

### Production Stack

```
Internet
    ↓
NPM (Nginx Proxy Manager)
    ↓ (SSL termination, Let's Encrypt)
Nginx (Internal)
    ├→ /api/ → Django (Gunicorn)
    ├→ /dashboard → React (static files)
    └→ /static → Django static files
```

### Services

1. **app** - Django + Gunicorn (4 workers)
2. **qcluster** - Django-Q background tasks
3. **db** - PostgreSQL 16
4. **nginx** - Internal reverse proxy
5. **client-builder** - One-shot React build
6. **npm** - External SSL proxy
7. **uptime-kuma** - Monitoring

### Health Checks

All services have health checks:
- **app** - HTTP check on `/api/`
- **qcluster** - Python import check
- **db** - pg_isready utility
- **nginx** - HTTP check on `/health`

Ensures:
- Automatic restart on failure
- Service dependency management
- Deployment reliability

---

This architecture balances **modern best practices** with **practical implementation**, focusing on maintainability, scalability, and developer experience.
