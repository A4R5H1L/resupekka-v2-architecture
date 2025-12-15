# System Architecture Diagrams

This document provides visual representations of Resupekka V2's architecture, including overall system design, production deployment topology, development environment, and data flow.

## Overall System Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        Browser[Web Browser]
    end
    
    subgraph "Presentation Layer"
        React[React 19 SPA<br/>TypeScript + Vite<br/>TanStack Router/Query]
    end
    
    subgraph "API Layer"
        Django[Django 5.2<br/>REST Framework<br/>Gunicorn Workers]
    end
    
    subgraph "Background Processing"
        QCluster[Django-Q<br/>Background Tasks<br/>Email & LDAP Sync]
    end
    
    subgraph "Data Layer"
        PostgreSQL[(PostgreSQL 16<br/>Database)]
        Cache[File-Based Cache]
    end
    
    subgraph "External Systems"
        LDAP[SAMK Active Directory<br/>LDAP Authentication]
        SMTP[SMTP Server<br/>Email Delivery]
    end
    
    Browser -->|HTTPS| React
    React -->|REST API Calls| Django
    Django -->|ORM Queries| PostgreSQL
    Django -->|Queue Tasks| QCluster
    QCluster -->|Read/Write| PostgreSQL
    QCluster -->|User Sync| LDAP
    QCluster -->|Send Emails| SMTP
    Django -->|Authenticate| LDAP
    Django -->|Cache Read/Write| Cache
    QCluster -->|Cache Read/Write| Cache
```

## Production Deployment Architecture

```mermaid
graph TB
    subgraph "External Access"
        Internet((Internet))
    end
    
    subgraph "SSL Termination"
        NPM[Nginx Proxy Manager<br/>Port 443<br/>Let's Encrypt SSL]
        UptimeKuma[Uptime Kuma<br/>Monitoring & Alerts]
    end
    
    subgraph "Internal Network: resupekka-network"
        subgraph "Reverse Proxy"
            Nginx[Nginx 1.29<br/>Port 80<br/>Internal Only]
        end
        
        subgraph "Application Services"
            App[Django App<br/>Gunicorn<br/>4 Workers]
            QCluster[Django-Q Worker<br/>Background Tasks]
        end
        
        subgraph "Data Services"
            DB[(PostgreSQL 16<br/>Port 5432)]
        end
        
        subgraph "Build Services"
            ClientBuilder[React Builder<br/>One-shot<br/>Bun + Vite]
        end
        
        subgraph "Shared Volumes"
            StaticVol[static_volume]
            ClientDist[client_dist]
            CacheVol[cache_volume]
            PostgresData[postgres_data]
        end
    end
    
    Internet -->|HTTPS| NPM
    NPM -->|HTTP| Nginx
    Nginx -->|/api/*| App
    Nginx -->|/dashboard| ClientDist
    Nginx -->|/static| StaticVol
    
    App -->|SQL| DB
    QCluster -->|SQL| DB
    
    App -->|Write| StaticVol
    App ---|Share| CacheVol
    QCluster ---|Share| CacheVol
    
    ClientBuilder -->|Build Output| ClientDist
    
    DB -->|Persist| PostgresData
    
    UptimeKuma -.->|Monitor| App
    UptimeKuma -.->|Monitor| DB
    UptimeKuma -.->|Monitor| Nginx
```

## Development Environment

```mermaid
graph TB
    subgraph "Developer Machine"
        VSCode[VS Code IDE]
    end
    
    subgraph "Dev Container"
        subgraph "Application Containers"
            AppDev[Django Dev Server<br/>Port 8000<br/>Hot Reload]
            ClientDev[Vite Dev Server<br/>Port 5173<br/>Hot Reload]
        end
        
        subgraph "Database Containers"
            DBDev[(PostgreSQL 16<br/>Port 5432)]
            PgAdmin[pgAdmin<br/>Port 5050<br/>DB Management UI]
        end
        
        subgraph "Testing Containers"
            Mailpit[Mailpit<br/>Port 8025<br/>Email Testing]
        end
        
        subgraph "Dev Tools"
            Python[Python 3.13<br/>Django Extensions<br/>Black Formatter]
            Bun[Bun Runtime<br/>Package Manager]
            Git[Git + GitHub CLI]
        end
    end
    
    subgraph "Workspace"
        Code["/workspace<br/>Code Volume Mount"]
    end
    
    VSCode -->|Remote Connection| AppDev
    VSCode -->|Port Forward| ClientDev
    VSCode -->|Port Forward| PgAdmin
    VSCode -->|Port Forward| Mailpit
    
    AppDev -->|Read/Write| Code
    ClientDev -->|Read/Write| Code
    
    AppDev -->|ORM| DBDev
    ClientDev -->|API Calls| AppDev
    
    AppDev -->|Send Test Emails| Mailpit
    Python ---|Configured In| AppDev
    Bun ---|Configured In| ClientDev
    Git ---|Available In| AppDev
```

## Data Flow: Work Allocation Request

```mermaid
sequenceDiagram
    participant User as User<br/>(Researcher)
    participant UI as React UI
    participant API as Django API
    participant DB as PostgreSQL
    participant Q as Django-Q
    participant Email as Email System
    participant Manager as Manager
    
    User->>UI: Create Allocation Request
    UI->>API: POST /api/work-allocation-requests/
    API->>DB: Save Request (Pending)
    API->>DB: Generate Access Token
    API->>Q: Queue Email Task
    API-->>UI: 201 Created
    UI-->>User: Request Submitted
    
    Q->>DB: Fetch Request Data
    Q->>Email: Send Approval Email
    Email-->>Manager: Email with Links
    
    Manager->>API: Click Approve Link<br/>GET /token/{token}/approve
    API->>DB: Verify Token
    API->>DB: Update Status (Approved)
    API->>DB: Create Work Allocations
    API->>Q: Queue Confirmation Email
    API-->>Manager: Success Page
    
    Q->>Email: Send Confirmation
    Email-->>User: Allocation Approved
```

## Service Dependencies

```mermaid
graph LR
    subgraph "Startup Order"
        DB[(Database)]
        App[Django App]
        QCluster[Django-Q]
        ClientBuilder[React Builder]
        Nginx[Nginx]
    end
    
    DB -->|Required By| App
    DB -->|Required By| QCluster
    App -->|Required By| Nginx
    ClientBuilder -->|Dist Required By| Nginx
    
    style DB fill:#4CAF50
    style App fill:#2196F3
    style QCluster fill:#FF9800
    style ClientBuilder fill:#9C27B0
    style Nginx fill:#F44336
```

**Startup sequence:**
1. **PostgreSQL** starts first (health check: pg_isready)
2. **Django App** starts after DB is healthy
3. **Django-Q** starts after DB is healthy
4. **React Builder** runs (one-shot, builds frontend)
5. **Nginx** starts after App is running and Builder completes

## Container Security Model

```mermaid
graph TB
    subgraph "Security Layers"
        subgraph "Container Level"
            ReadOnly[Read-Only Filesystem<br/>Prevents File Writes]
            CapDrop[Capability Drop: ALL<br/>No Privileged Operations]
            NoPriv[no-new-privileges<br/>Prevents Escalation]
        end
        
        subgraph "Writable Exceptions"
            Tmpfs[tmpfs: /tmp<br/>Temporary Files Only<br/>Size Limited: 100MB]
            Volumes[Named Volumes<br/>Static, Cache, Logs]
        end
        
        subgraph "Network Level"
            ExtNet[External Network<br/>resupekka-network<br/>Isolated from Host]
        end
        
        subgraph "Application Level"
            EnvVars[Environment Variables<br/>No Hardcoded Secrets]
            HTTPS[HTTPS Enforcement<br/>via NPM]
        end
    end
    
    ReadOnly -.->|Exception| Tmpfs
    ReadOnly -.->|Exception| Volumes
```

## Request Flow: Production

```mermaid
graph LR
    User[User Browser] -->|HTTPS Request| NPM
    NPM[NPM<br/>SSL Termination] -->|HTTP Request| Nginx
    
    Nginx -->|Route: /api/*| Gunicorn
    Nginx -->|Route: /dashboard| Static
    Nginx -->|Route: /static| DjangoStatic
    
    Gunicorn[Gunicorn<br/>Load Balancer] -->|Worker 1| Django1[Django]
    Gunicorn -->|Worker 2| Django2[Django]
    Gunicorn -->|Worker 3| Django3[Django]
    Gunicorn -->|Worker 4| Django4[Django]
    
    Django1 & Django2 & Django3 & Django4 -->|Query| DB[(PostgreSQL)]
    
    Static[client_dist<br/>React Bundle]
    DjangoStatic[static_volume<br/>Django Static]
    
    style NPM fill:#4CAF50
    style Nginx fill:#2196F3
    style Gunicorn fill:#FF9800
    style DB fill:#9C27B0
```

## Health Check Flow

```mermaid
graph TB
    Docker[Docker Engine] -->|Every 30s| HC1
    Docker -->|Every 30s| HC2
    Docker -->|Every 30s| HC3
    Docker -->|Every 30s| HC4
    
    HC1[App Health Check<br/>HTTP GET /api/]
    HC2[DB Health Check<br/>pg_isready]
    HC3[QCluster Health Check<br/>Python Import Test]
    HC4[Nginx Health Check<br/>HTTP GET /health]
    
    HC1 -->|Success| Healthy1[Service: Healthy]
    HC1 -->|Fail 3x| Restart1[Restart Container]
    
    HC2 -->|Success| Healthy2[Service: Healthy]
    HC2 -->|Fail 5x| Restart2[Restart Container]
    
    HC3 -->|Success| Healthy3[Service: Healthy]
    HC3 -->|Fail 3x| Restart3[Restart Container]
    
    HC4 -->|Success| Healthy4[Service: Healthy]
    HC4 -->|Fail 3x| Restart4[Restart Container]
    
    style Healthy1 fill:#4CAF50
    style Healthy2 fill:#4CAF50
    style Healthy3 fill:#4CAF50
    style Healthy4 fill:#4CAF50
    style Restart1 fill:#F44336
    style Restart2 fill:#F44336
    style Restart3 fill:#F44336
    style Restart4 fill:#F44336
```

## Technology Stack Layers

```mermaid
graph TB
    subgraph "Frontend Stack"
        React[React 19.2]
        TS[TypeScript 5.9]
        Vite[Vite 7.2]
        TanStack[TanStack Router/Query]
        Tailwind[Tailwind CSS 4.1]
        RadixUI[Radix UI + shadcn/ui]
        Bun[Bun Runtime]
    end
    
    subgraph "Backend Stack"
        Django[Django 5.2]
        DRF[Django REST Framework]
        DjangoQ[Django-Q2]
        SimpleHistory[django-simple-history]
        PythonLDAP[python-ldap]
        Gunicorn[Gunicorn WSGI]
    end
    
    subgraph "Infrastructure Stack"
        Postgres[PostgreSQL 16]
        Nginx[Nginx 1.29]
        NPM[Nginx Proxy Manager]
        Docker[Docker Compose]
        UptimeKuma[Uptime Kuma]
    end
    
    React --> TS
    TS --> Vite
    React --> TanStack
    React --> RadixUI
    RadixUI --> Tailwind
    Vite --> Bun
    
    Django --> DRF
    Django --> DjangoQ
    Django --> SimpleHistory
    Django --> PythonLDAP
    Django --> Gunicorn
    
    Gunicorn --> Nginx
    Nginx --> NPM
    Django --> Postgres
    DjangoQ --> Postgres
    Docker -.->|Orchestrates| Postgres
    Docker -.->|Orchestrates| Nginx
    Docker -.->|Orchestrates| Gunicorn
    UptimeKuma -.->|Monitors| Nginx
```

---

These diagrams provide a comprehensive visual understanding of Resupekka V2's architecture, from high-level system design to detailed deployment topology and data flows.
