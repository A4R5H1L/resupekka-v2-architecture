# API Structure & Organization

This document provides a comprehensive overview of Resupekka V2's REST API structure, including endpoint organization, resource hierarchies, authentication flows, and API patterns.

## API Root Structure

```
/api/
├── users/                              # User management
├── research-units/                     # Research unit management
├── projects/                           # Project management
├── project-statuses/                   # Project status definitions
├── work-allocations/                   # Work allocation records
├── work-allocation-requests/           # Allocation request workflows
└── work-allocation-request-statuses/   # Request status definitions
```

## Endpoint Hierarchy

### User Endpoints

```mermaid
graph TB
    Users["/api/users/"]
    
    Users --> List["GET - List all users<br/>(filtered by permissions)"]
    Users --> Create["POST - Create user"]
    Users --> Me["/me/"]
    Users --> Options["/options/"]
    Users --> Detail["/{id}/"]
    Users --> Reports["/{id}/reports/"]
    Users --> Projects["/{id}/projects/"]
    
    Me --> CurrentUser["GET - Current authenticated user"]
    Options --> UserOpts["GET - User dropdown options"]
    Detail --> GetUser["GET - User details"]
    Detail --> UpdateUser["PUT/PATCH - Update user"]
    Detail --> DeleteUser["DELETE - Delete user"]
    Reports --> GetReports["GET - User's subordinate reports"]
    Projects --> GetProjects["GET - User's projects"]
    
    style Users fill:#2196F3
    style Me fill:#4CAF50
    style Options fill:#4CAF50
    style Detail fill:#FF9800
```

**User Endpoints:**
- `GET /api/users/` - List users (paginated, filterable)
- `POST /api/users/` - Create new user
- `GET /api/users/me/` - Current authenticated user info
- `GET /api/users/options/` - User options for dropdowns
- `GET /api/users/{id}/` - User detail view
- `PUT/PATCH /api/users/{id}/` - Update user
- `DELETE /api/users/{id}/` - Delete user
- `GET /api/users/{id}/reports/` - Users reporting to this user
- `GET /api/users/{id}/projects/` - Projects user is involved in

### Research Unit Endpoints

```mermaid
graph LR
    Units["/api/research-units/"]
    
    Units --> List["GET - List units"]
    Units --> Create["POST - Create unit"]
    Units --> Detail["/{id}/"]
    
    Detail --> Get["GET - Unit details"]
    Detail --> Update["PUT/PATCH - Update"]
    Detail --> Delete["DELETE - Delete"]
    
    style Units fill:#2196F3
    style Detail fill:#FF9800
```

**Research Unit Endpoints:**
- `GET /api/research-units/` - List all research units
- `POST /api/research-units/` - Create research unit
- `GET /api/research-units/{id}/` - Unit details
- `PUT/PATCH /api/research-units/{id}/` - Update unit
- `DELETE /api/research-units/{id}/` - Delete unit

### Project Endpoints

```mermaid
graph TB
    Projects["/api/projects/"]
    
    Projects --> List["GET - List projects"]
    Projects --> Create["POST - Create project"]
    Projects --> Detail["/{id}/"]
    Projects --> Members["/{project_id}/members/{user_id}/"]
    Projects --> Allocations["/{project_id}/allocations/{user_id}/"]
    Projects --> Filters["/filters/"]
    Projects --> Table["/table/"]
    Projects --> PersonView["/table/person-view/"]
    
    Detail --> Get["GET - Project details"]
    Detail --> Update["PUT/PATCH - Update"]
    Detail --> Delete["DELETE - Delete"]
    
    Members --> Remove["DELETE - Remove member"]
    Allocations --> GetAlloc["GET - Person's allocations"]
    
    Filters --> GetFilters["GET - Filter options"]
    Table --> GetTable["GET - Table view data"]
    PersonView --> GetPersonView["GET - Person-specific view"]
    
    style Projects fill:#2196F3
    style Detail fill:#FF9800
    style Members fill:#F44336
    style Allocations fill:#4CAF50
```

**Project Endpoints:**
- `GET /api/projects/` - List projects (with filters)
- `POST /api/projects/` - Create project
- `GET /api/projects/{id}/` - Project details
- `PUT/PATCH /api/projects/{id}/` - Update project
- `DELETE /api/projects/{id}/` - Delete project
- `DELETE /api/projects/{project_id}/members/{user_id}/` - Remove member
- `GET /api/projects/{project_id}/allocations/{user_id}/` - Get allocations
- `GET /api/projects/filters/` - Available filter options
- `GET /api/projects/table/` - Table view data
- `GET /api/projects/table/person-view/` - Person-specific table

### Work Allocation Endpoints

```mermaid
graph LR
    Allocations["/api/work-allocations/"]
    
    Allocations --> List["GET - List allocations"]
    Allocations --> Create["POST - Create allocation"]
    Allocations --> Detail["/{id}/"]
    
    Detail --> Get["GET - Allocation details"]
    Detail --> Update["PUT/PATCH - Update"]
    Detail --> Delete["DELETE - Delete"]
    
    style Allocations fill:#2196F3
    style Detail fill:#FF9800
```

**Work Allocation Endpoints:**
- `GET /api/work-allocations/` - List allocations
- `POST /api/work-allocations/` - Create allocation
- `GET /api/work-allocations/{id}/` - Allocation details
- `PUT/PATCH /api/work-allocations/{id}/` - Update allocation
- `DELETE /api/work-allocations/{id}/` - Delete allocation

### Work Allocation Request Endpoints

```mermaid
graph TB
    Requests["/api/work-allocation-requests/"]
    
    Requests --> List["GET - List requests"]
    Requests --> Create["POST - Create request"]
    Requests --> Detail["/{id}/"]
    Requests --> Token["/token/{access_token}/"]
    
    Detail --> Get["GET - Request details"]
    Detail --> Update["PUT/PATCH - Update"]
    Detail --> Delete["DELETE - Delete"]
    
    Token --> Approve["/approve/"]
    Token --> Reject["/reject/"]
    
    Approve --> ApprovePost["POST - Approve via token"]
    Reject --> RejectPost["POST - Reject via token"]
    
    style Requests fill:#2196F3
    style Detail fill:#FF9800
    style Token fill:#4CAF50
    style Approve fill:#4CAF50
    style Reject fill:#F44336
```

**Work Allocation Request Endpoints:**
- `GET /api/work-allocation-requests/` - List requests
- `POST /api/work-allocation-requests/` - Create request (batch)
- `GET /api/work-allocation-requests/{id}/` - Request details
- `PUT/PATCH /api/work-allocation-requests/{id}/` - Update request
- `DELETE /api/work-allocation-requests/{id}/` - Delete request
- `POST /api/work-allocation-requests/token/{access_token}/approve/` - Token-based approval
- `POST /api/work-allocation-requests/token/{access_token}/reject/` - Token-based rejection

### Status Endpoints

```mermaid
graph LR
    subgraph "Project Statuses"
        PS["/api/project-statuses/"]
        PS --> PSList["GET - List statuses"]
        PS --> PSCreate["POST - Create status"]
        PS --> PSDetail["/{id}/"]
    end
    
    subgraph "Request Statuses"
        RS["/api/work-allocation-request-statuses/"]
        RS --> RSList["GET - List statuses"]
        RS --> RSCreate["POST - Create status"]
        RS --> RSDetail["/{id}/"]
    end
    
    style PS fill:#9C27B0
    style RS fill:#9C27B0
```

**Status Endpoints:**
- `GET /api/project-statuses/` - List project statuses
- `POST /api/project-statuses/` - Create project status
- `GET/PUT/PATCH/DELETE /api/project-statuses/{id}/` - Manage status

- `GET /api/work-allocation-request-statuses/` - List request statuses
- `POST /api/work-allocation-request-statuses/` - Create request status
- `GET/PUT/PATCH/DELETE /api/work-allocation-request-statuses/{id}/` - Manage status

## Authentication Flow

```mermaid
sequenceDiagram
    participant Client as React Client
    participant API as Django API
    participant LDAP as SAMK LDAP
    participant DB as PostgreSQL
    
    Client->>API: POST /api/auth/login/<br/>{username, password}
    API->>LDAP: Verify Credentials
    LDAP-->>API: Success + User Data
    API->>DB: Create/Update User
    API->>API: Create Session
    API-->>Client: Set-Cookie: sessionid
    
    Note over Client,API: Subsequent Requests
    
    Client->>API: GET /api/users/me/<br/>Cookie: sessionid
    API->>API: Verify Session
    API->>DB: Fetch User
    API-->>Client: User Data
```

**Authentication Pattern:**
1. Client sends credentials to login endpoint
2. Django authenticates via LDAP (custom backend)
3. Session created, cookie sent to client
4. Client includes cookie in all subsequent requests
5. Django validates session for each request

## API Patterns & Conventions

### Request/Response Format

**List Response:**
```json
{
  "count": 42,
  "next": "http://api.example.com/api/users/?page=2",
  "previous": null,
  "results": [
    {
      "id": 1,
      "username": "user@samk.fi",
      "email": "user@samk.fi",
      "first_name": "First",
      "last_name": "Last"
    }
  ]
}
```

**Detail Response:**
```json
{
  "id": 1,
  "username": "user@samk.fi",
  "email": "user@samk.fi",
  "first_name": "First",
  "last_name": "Last",
  "research_unit": {
    "id": 1,
    "name": "Research Unit A"
  },
  "supervisor": {
    "id": 2,
    "username": "supervisor@samk.fi"
  }
}
```

**Error Response:**
```json
{
  "field_name": [
    "This field is required."
  ],
  "non_field_errors": [
    "Validation error message."
  ]
}
```

### Filtering & Pagination

**Query Parameters:**
```
GET /api/projects/?research_unit=1&status=2&page=1&page_size=20
```

**Supported Filters:**
- `research_unit` - Filter by research unit ID
- `status` - Filter by project status ID
- `search` - Text search across multiple fields
- `page` - Page number (pagination)
- `page_size` - Items per page

### HTTP Methods

| Method | Purpose | Example |
|--------|---------|---------|
| **GET** | Retrieve resource(s) | `GET /api/users/` |
| **POST** | Create new resource | `POST /api/projects/` |
| **PUT** | Full update | `PUT /api/users/1/` |
| **PATCH** | Partial update | `PATCH /api/users/1/` |
| **DELETE** | Delete resource | `DELETE /api/users/1/` |

### Status Codes

| Code | Meaning | Usage |
|------|---------|-------|
| **200** | OK | Successful GET, PUT, PATCH |
| **201** | Created | Successful POST |
| **204** | No Content | Successful DELETE |
| **400** | Bad Request | Validation errors |
| **401** | Unauthorized | Not authenticated |
| **403** | Forbidden | Authenticated but no permission |
| **404** | Not Found | Resource doesn't exist |
| **500** | Server Error | Internal server error |

## Permission Model

```mermaid
graph TB
    User[Authenticated User]
    
    User -->|Role| Admin[Admin]
    User -->|Role| Manager[Manager]
    User -->|Role| PM[Project Manager]
    User -->|Role| Supervisor[Supervisor]
    User -->|Role| Researcher[Researcher]
    
    Admin -->|Can| All[All Operations]
    Manager -->|Can| Manage["Manage Unit<br/>Approve Requests"]
    PM -->|Can| ViewProj["View Projects<br/>Submit Requests"]
    Supervisor -->|Can| ViewTeam["View Team<br/>Allocations"]
    Researcher -->|Can| ViewOwn["View Own Data<br/>Submit Requests"]
    
    style Admin fill:#F44336
    style Manager fill:#FF9800
    style PM fill:#FFC107
    style Supervisor fill:#4CAF50
    style Researcher fill:#2196F3
```

**Permission Enforcement:**
- Checked at view level via `permission_classes`
- Custom permissions in `core/permissions.py`
- Row-level permissions for sensitive operations

## API Client Example (TypeScript)

```typescript
// Type-safe API client
interface User {
  id: number
  username: string
  email: string
  first_name: string
  last_name: string
}

interface Project {
  id: number
  name: string
  short_name: string
  research_unit: number
  status: number
}

// API functions
export const api = {
  users: {
    list: () => fetch<User[]>('/api/users/'),
    get: (id: number) => fetch<User>(`/api/users/${id}/`),
    me: () => fetch<User>('/api/users/me/'),
    create: (data: Partial<User>) => 
      fetch<User>('/api/users/', { method: 'POST', body: JSON.stringify(data) })
  },
  
  projects: {
    list: (params?: FilterParams) => fetch<Project[]>('/api/projects/', { params }),
    get: (id: number) => fetch<Project>(`/api/projects/${id}/`),
    create: (data: Partial<Project>) => 
      fetch<Project>('/api/projects/', { method: 'POST', body: JSON.stringify(data) }),
    update: (id: number, data: Partial<Project>) =>
      fetch<Project>(`/api/projects/${id}/`, { method: 'PATCH', body: JSON.stringify(data) })
  }
}
```

## OpenAPI Schema

**Generated schema available:**
- **File:** `server/openapi-schema.json` (63KB)
- **Generation:** `make openapi` or `python manage.py generateschema`
- **Format:** OpenAPI 3.0
- **Usage:** Import into Bruno, Postman, or other API tools

**Schema includes:**
- All endpoint paths
- Request/response schemas
- Authentication requirements
- Parameter definitions
- Example values

## Bruno API Collections

**Structure:**
```
bruno/Resupekka REST API/
├── Auth/
│   └── 3 endpoints
├── Users/
│   └── 7 endpoints
├── Projects/
│   └── 12 endpoints
├── Research Units/
│   └── 5 endpoints
├── Work Allocations/
│   └── 7 endpoints
└── Work Allocation Requests/
    └── 13 endpoints

Total: 47+ documented endpoints
```

**Collection features:**
- Pre-request scripts for authentication
- Environment variables (dev/staging/prod)
- Saved example requests
- Response assertions
- Version controlled in git

---

This API structure provides a **comprehensive, RESTful interface** for all Resupekka V2 functionality, with clear organization, consistent patterns, and full documentation.
