# Modern Development Practices

This document outlines the modern DevOps and development practices implemented in Resupekka V2, including development containers, Docker Compose architecture, production deployment strategies, and GitHub workflow.

## Development Containers

### Overview

**VS Code Dev Containers** provide a fully containerized development environment that is:
- **Consistent** across all developers' machines
- **Reproducible** - same setup every time
- **Isolated** from host system
- **Pre-configured** with all tools and dependencies

### Configuration

**Location:** `.devcontainer/devcontainer.json`

#### Service Architecture
```json
{
  "name": "SAMK Resupekka Full Stack Development",
  "dockerComposeFile": "docker-compose.yml",
  "service": "app",
  "workspaceFolder": "/workspace"
}
```

#### Integrated Services

The dev container includes:

| Service | Port | Purpose |
|---------|------|---------|
| **app** | 8000 | Django development server |
| **client** | 5173 | Vite dev server (React) |
| **db** | 5432 | PostgreSQL database |
| **pgAdmin** | 5050 | Database management UI |
| **mailpit** | 8025 | Email testing (SMTP + web UI) |

#### Pre-configured Tools

**Python Development:**
- Python 3.13 interpreter
- Django extension
- Black formatter (auto-format on save)
- Flake8 linting
- SQLTools for database queries

**VS Code Extensions:**
```json
"extensions": [
  "ms-python.python",
  "ms-python.vscode-pylance",
  "ms-python.black-formatter",
  "batisteo.vscode-django",
  "mtxr.sqltools",
  "mtxr.sqltools-driver-pg"
]
```

#### Automatic Setup

**postCreateCommand** runs on container creation:
```bash
cd /workspace/server && \
pip install -r requirements.txt && \
pip install -r requirements-dev.txt && \
python manage.py makemigrations && \
python manage.py migrate && \
python manage.py create_basic_data && \
python manage.py create_perf_data
```

Result: **Fully functional environment in one command** (~5-10 min first build)

### Benefits

✅ **Zero dependency installation** on host machine  
✅ **Consistent Python/Node versions** across team  
✅ **Pre-configured debugging** tools  
✅ **Integrated database** and email testing  
✅ **Hot-reload** for both backend and frontend  
✅ **Port forwarding** automatic  

### Developer Workflow

```bash
# 1. Clone repository
git clone <repo-url>
cd samk-resupekka

# 2. Open in VS Code
code .

# 3. Reopen in Container (F1 → "Dev Containers: Reopen in Container")
# Wait for initial build

# 4. Start servers
# Terminal 1: Django
cd /workspace/server
python manage.py runserver 0.0.0.0:8000

# Terminal 2: React
cd /workspace/client
bun run dev

# Done! Both servers running with hot-reload
```

## Docker Compose

### Multi-Container Architecture

Resupekka V2 uses **three Docker Compose configurations**:

1. **`.devcontainer/docker-compose.yml`** - Development environment
2. **`docker-compose.prod.yml`** - Production application stack
3. **`docker-compose.npm.yml`** - Nginx Proxy Manager + monitoring

### Development Compose

**Services:**
```yaml
services:
  app:        # Django development server
  client:     # Vite dev server (Bun)
  db:         # PostgreSQL 16
  pgadmin:    # Database UI
  mailpit:    # Email testing
```

**Features:**
- Volume mounts for code (enables hot-reload)
- Development dependencies installed
- Debug ports exposed
- No security restrictions (for easier debugging)

### Production Compose

**File:** `docker-compose.prod.yml`

#### Service Breakdown

**1. app (Django + Gunicorn)**
```yaml
command: gunicorn resupekka.wsgi:application \
  --bind 0.0.0.0:8000 \
  --workers 4 \
  --timeout 120

security:
  read_only: true
  cap_drop: [ALL]
  no-new-privileges: true
  
volumes:
  - static_volume:/app/server/staticfiles
  - cache_volume:/app/server/cache
```

**Why Gunicorn?**
- Production-grade WSGI server
- Multi-worker for concurrency
- Timeout handling
- Better than Django's runserver

**2. qcluster (Django-Q Worker)**
```yaml
command: python manage.py qcluster

# Same base image as app
# Shares database
# Independent scaling
# Handles async tasks
```

**3. db (PostgreSQL 16)**
```yaml
image: postgres:16-alpine
volumes:
  - postgres_data:/var/lib/postgresql/data
healthcheck:
  test: ["CMD-SHELL", "pg_isready -U ${DB_USER}"]
```

**Why Alpine?**
- Smaller image size (~50MB vs ~300MB)
- Faster pulls and deployments
- Same PostgreSQL functionality

**4. nginx (Internal Reverse Proxy)**
```yaml
volumes:
  - ./nginx/nginx.conf:/etc/nginx/conf.d/default.conf:ro
  - client_dist:/var/www/resupekka/client/dist:ro
  - static_volume:/var/www/resupekka/server/staticfiles:ro

read_only: true  # Security hardening
```

**Nginx Configuration:**
```nginx
server {
    listen 80;
    
    # React frontend
    location /dashboard {
        root /var/www/resupekka/client/dist;
        try_files $uri $uri/ /index.html;
    }
    
    # Django API
    location /api/ {
        proxy_pass http://app:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    
    # Django static files
    location /static/ {
        alias /var/www/resupekka/server/staticfiles/;
    }
}
```

**5. client-builder (One-shot Build)**
```yaml
image: oven/bun:1-alpine
command: sh -c "bun install --frozen-lockfile && bun run build"
volumes:
  - ./client:/app
  - client_dist:/app/dist
```

**Why one-shot?**
- Exits after build completes
- Doesn't waste resources running
- Build output shared via volume
- Clean separation of concerns

### Volume Management

**Named volumes for persistence:**
```yaml
volumes:
  postgres_data:     # Database files
  static_volume:     # Django static files
  cache_volume:      # Django FileBasedCache
  logs_volume:       # Application logs
  client_dist:       # Built React app
```

**Benefits:**
- Data persists across container restarts
- Easy backup/restore
- Shared between services
- Managed by Docker

### Network Configuration

```yaml
networks:
  resupekka-network:
    external: true  # Shared with NPM
```

**External network allows:**
- NPM to proxy to nginx
- Service isolation
- Inter-container communication
- Clean network boundaries

## Production Deployment

### Deployment Strategy

**Two-stage deployment:**

#### Stage 1: NPM + Monitoring
```bash
make npm-up
# Starts:
# - Nginx Proxy Manager (SSL, reverse proxy)
# - Uptime Kuma (monitoring, alerts)
# - Creates shared network
```

#### Stage 2: Application Stack
```bash
make prod-build
# Builds and starts:
# - Django app (Gunicorn)
# - Django-Q cluster
# - PostgreSQL
# - Nginx (internal)
# - React build (one-shot)
```

### Makefile Automation

**File:** `Makefile` (251 lines)

#### Production Commands

```makefile
# Application lifecycle
make prod-up          # Start all services
make prod-down        # Stop all services
make prod-build       # Build and start
make prod-restart     # Restart services
make prod-logs        # Follow logs
make prod-ps          # Service status

# Database operations
make prod-migrate     # Run migrations
make prod-shell       # Django shell
make prod-backup      # Backup to backups/ directory

# NPM operations
make npm-up           # Start NPM + Kuma
make npm-down         # Stop NPM + Kuma
make npm-logs         # View NPM logs
make npm-ps           # NPM status

# Maintenance
make maintenance-on   # Enable maintenance mode
make maintenance-off  # Disable maintenance mode
```

#### Maintenance Mode

Uses NPM API to disable/enable proxy host:
```bash
# Get auth token
TOKEN=$(curl -X POST "http://localhost:8081/api/tokens" \
  -H "Content-Type: application/json" \
  -d '{"identity":"$NPM_EMAIL","secret":"$NPM_PASSWORD"}')

# Disable proxy host
curl -X POST "http://localhost:8081/api/nginx/proxy-hosts/$HOST_ID/disable" \
  -H "Authorization: Bearer $TOKEN"
```

Shows custom maintenance page during deployments.

### Environment Management

#### Development (.env)
```bash
DEBUG=True
SECRET_KEY=dev-key-only
DB_NAME=resupekka_db
DB_USER=resupekka_user
DB_PASSWORD=dev_password
ALLOWED_HOSTS=*
```

#### Production (.env.prod)
```bash
DEBUG=False
SECRET_KEY=<cryptographically-secure-key>
DB_NAME=resupekka_prod
DB_USER=prod_user
DB_PASSWORD=<strong-password>
ALLOWED_HOSTS=resupekka.samk.fi
BASE_URL=https://resupekka.samk.fi
EMAIL_HOST=asmtp.samk.fi
LDAP_SERVER_URI=ldap://samk-ad-server
# ... more prod settings
```

**Templates provided:**
- `.env.example` - Development template
- `.env.prod.example` - Production template

**Security:**
- `.env` and `.env.prod` in `.gitignore`
- Never committed to version control
- Different keys for dev/prod
- Secrets managed separately

### SSL & Reverse Proxy

**Nginx Proxy Manager (NPM):**

**Features:**
- Web UI for proxy configuration
- Automatic Let's Encrypt SSL
- Certificate renewal automation
- Access lists and security
- Custom error pages (maintenance mode)

**Configuration:**
```
Domain: resupekka.samk.fi
Forward To: nginx:80 (resupekka-network)
SSL: Let's Encrypt (Auto-renew)
```

**Architecture:**
```
Internet (HTTPS) 
    ↓
NPM (Port 443)
    ↓ (SSL termination)
Internal Nginx (Port 80)
    ↓
Django/React
```

### Monitoring & Alerts

**Uptime Kuma:**
- Docker container monitoring
- HTTP endpoint checks
- Response time tracking
- Downtime alerts
- Status page generation

**Monitored endpoints:**
- `https://resupekka.samk.fi/api/` (Django)
- `https://resupekka.samk.fi/dashboard` (React)
- Database health
- QCluster status

### Logging

**Structured logging:**
```yaml
logging:
  driver: "json-file"
  options:
    max-size: "10m"
    max-file: "5"
```

**Benefits:**
- Automatic log rotation
- Space management
- JSON format for parsing
- Per-service logs

**Access logs:**
```bash
# View all logs
docker compose -f docker-compose.prod.yml logs -f

# View specific service
docker compose -f docker-compose.prod.yml logs -f app

# Last 100 lines
docker compose -f docker-compose.prod.yml logs --tail=100 app
```

## GitHub Workflow

### Branch Strategy

**Main branches:**
- `main` - Production-ready code
- `dev` - Integration branch for features
- `feature/*` - Individual feature development

**Active feature branches (8+):**
- `feature/email-workflow`
- `feature/ldap-tests-and-manual-testing`
- `feature/local-development`
- `feature/scrollable-dashboard-timeline`
- `feature/ui-testing`
- And more...

### Workflow Pattern

```bash
# 1. Create feature branch from dev
git checkout dev
git pull
git checkout -b feature/new-feature

# 2. Develop and commit
git add -A
git commit -m "Add new feature"

# 3. Push to remote
git push -u origin feature/new-feature

# 4. Create Pull Request to dev
# 5. Code review by teammate
# 6. Merge to dev
# 7. Periodic merges: dev → main (releases)
```

### GitHub Projects

**Project management via Kanban boards:**

**Columns:**
- 📋 **Backlog** - Planned features
- 🔄 **In Progress** - Active development (feature branches)
- 👀 **Review** - Pull requests awaiting review
- ✅ **Done** - Completed and merged

**Issue tracking:**
- Bug reports
- Feature requests
- Technical debt
- Documentation tasks

### Code Review Process

**Pull Request workflow:**
1. Developer creates PR from feature branch
2. Automated checks (if configured)
3. Teammate reviews code
4. Discussion and requested changes
5. Approval
6. Merge to dev

**Benefits:**
- Knowledge sharing between teammates
- Catch bugs before merge
- Maintain code quality
- Document decisions in PR comments

### Collaboration Tools

**Issue templates:**
- Bug report template
- Feature request template
- Pull request template

**Documentation:**
- `README.md` - Quick start
- `docs/` folder - Detailed guides
- `TASKS.md` - Current sprint tasks
- Code comments for complex logic

## Security Hardening

### Container Security Best Practices

**1. Read-only filesystems**
```yaml
read_only: true
tmpfs:
  - /tmp:mode=1777,size=100M
```
Prevents malicious code from writing files.

**2. Capability dropping**
```yaml
cap_drop:
  - ALL
```
Removes all Linux capabilities (root-like permissions).

**3. No privilege escalation**
```yaml
security_opt:
  - no-new-privileges:true
```
Prevents processes from gaining privileges.

**4. Non-root user**
```dockerfile
USER vscode  # Dev container
# Production uses Docker's default non-root
```

### Application Security

- **Environment variables** for secrets (not hardcoded)
- **HTTPS enforcement** via NPM
- **CSRF tokens** on all forms
- **Secure cookies** (HttpOnly, Secure flags)
- **SQL injection prevention** via ORM
- **XSS protection** via React auto-escaping

### Dependency Management

**Regular updates:**
- Dependabot enabled (automated PRs for updates)
- Snyk vulnerability scanning
- Manual review of dependency changes

**Lock files:**
- `requirements.txt` with pinned versions
- `bun.lock` for frontend
- Ensures reproducible builds

---

These modern practices enable **reliable, secure, and maintainable** development and deployment of Resupekka V2.
