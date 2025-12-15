# Team Workflow & Collaboration

This document outlines how the Resupekka V2 team collaborates, including roles and responsibilities, GitHub Projects for task management, branch strategy, code review process, and development workflow.

## Team Structure

### Roles & Responsibilities

#### Backend Developer
**Primary Focus:**
- Django API design and implementation
- Database schema design and migrations
- LDAP integration and authentication
- Background task system (Django-Q)
- API testing and validation
- DevOps infrastructure (Docker, deployment)
- Production deployment and monitoring

**Key Contributions:**
- REST API architecture (15+ endpoint test files)
- Custom LDAP authentication backend
- Docker Compose production setup
- Development container configuration
- Makefile automation (251 lines)
- LDAP synchronization system
- Email notification system
- Database performance optimization (7s → 1s)

#### Tech Lead
**Primary Focus:**
- React frontend architecture
- Modern UI/UX implementation
- Component library integration
- Frontend build configuration
- Client-side routing and state management
- TypeScript type safety
- Responsive design

**Key Contributions:**
- React 19 implementation with modern patterns
- TanStack Router setup (file-based routing)
- TanStack Query integration (server state)
- shadcn/ui component library
- Tailwind CSS v4 configuration
- Vite build optimization
- TypeScript configuration
- Frontend project structure

### Collaboration Model

**Clear separation of concerns:**
- Backend developer owns `server/` directory
- Tech lead owns `client/` directory
- Shared ownership of `docs/` and configuration files
- Regular communication on API contracts

**API Contract Agreement:**
- Backend defines endpoint structure in `urls.py`
- Backend provides OpenAPI schema (`openapi-schema.json`)
- Frontend consumes well-defined API
- Changes discussed before implementation

## GitHub Projects

### Kanban Board Workflow

**Project board structure:**

```
┌─────────────┬──────────────┬──────────────┬─────────┐
│  📋 Backlog │ 🔄 In Progress│  👀 Review   │ ✅ Done │
├─────────────┼──────────────┼──────────────┼─────────┤
│ • Feature A │ • Feature B  │ • Feature C  │ • V1.0  │
│ • Bug #123  │ • Bug #456   │ • PR #789    │ • V1.1  │
│ • Docs      │              │              │ • Fixes │
└─────────────┴──────────────┴──────────────┴─────────┘
```

**Column definitions:**

#### 📋 Backlog
- Planned features not yet started
- Prioritized from top to bottom
- Groomed during planning sessions
- Refined before moving to In Progress

#### 🔄 In Progress
- Active development work
- Linked to feature branches
- One or two items per developer
- Updated daily with progress

#### 👀 Review
- Open pull requests
- Code review in progress
- Automated checks running
- Discussion and revision

#### ✅ Done
- Merged to `dev` or `main`
- Deployed (if applicable)
- Verified working
- Documented

### Issue Tracking

**Issue types:**

**🐛 Bug Report**
```markdown
**Description:** Dashboard not loading for managers
**Steps to Reproduce:**
1. Login as manager
2. Navigate to dashboard
3. See loading spinner indefinitely

**Expected:** Dashboard loads within 2 seconds
**Actual:** Infinite loading

**Environment:** Production, Chrome 120
**Priority:** High
```

**✨ Feature Request**
```markdown
**Feature:** Export allocations to Excel
**User Story:** As a manager, I want to export allocation data so that I can analyze it in Excel
**Acceptance Criteria:**
- [ ] Export button in UI
- [ ] Generates .xlsx file
- [ ] Includes all visible columns
- [ ] Maintains current filters

**Priority:** Medium
```

**📚 Documentation**
```markdown
**Task:** Document LDAP synchronization process
**Requirements:**
- Explain sync schedule
- Document manual sync command
- Add troubleshooting section
**Owner:** Backend developer
```

**🔧 Technical Debt**
```markdown
**Issue:** Reduce code duplication in serializers
**Description:** Multiple serializers share common patterns
**Proposed Solution:** Create base serializer mixins
**Impact:** Easier maintenance, fewer bugs
```

### Task Management

**TASKS.md:**
- Current sprint tasks
- Daily work tracking
- Checklist format for progress visibility

**Example:**
```markdown
## Sprint 12 - Email Workflow

### Backend
- [x] Design email template system
- [x] Implement token generation
- [/] Add email sending task to Django-Q
- [ ] Test email approval flow
- [ ] Deploy to staging

### Frontend
- [x] Create approval UI components
- [/] Integrate with API
- [ ] Add loading states
- [ ] Test error handling

### Deploy
- [ ] Update production environment
- [ ] Run database migrations
- [ ] Monitor for errors
```

## Branch Strategy

### Branch Hierarchy

```
main (production-ready)
  ↑
  dev (integration)
  ↑
  feature/* (individual features)
```

### Branch Types

#### main
- **Purpose:** Production-ready code
- **Protection:** Direct pushes blocked
- **Updates:** Only via pull request from `dev`
- **Deployment:** Triggers production deployment
- **Stability:** Must always be deployable

#### dev
- **Purpose:** Integration branch for features
- **Updates:** Via pull request from `feature/*` branches
- **Testing:** All features tested together
- **Deployment:** Can deploy to staging environment
- **Merges:** Regular merges from `main` to stay updated

#### feature/*
- **Purpose:** Individual feature development
- **Naming:** `feature/descriptive-name`
- **Lifetime:** Created → developed → reviewed → merged → deleted
- **Examples:**
  - `feature/email-workflow`
  - `feature/ldap-tests-and-manual-testing`
  - `feature/scrollable-dashboard-timeline`
  - `feature/ui-testing`

### Active Branches (Current)

Based on repository analysis:

```bash
* dev                                    # Main integration branch
  development                            # Legacy/alternate dev branch
  feature/email-colors-and-ldap         # Email + LDAP improvements
  feature/email-workflow                 # Email approval system
  feature/flowchart-mail-supe           # Email flowchart documentation
  feature/ldap-tests-and-manual-testing # LDAP test suite
  feature/local-development             # Dev environment improvements
  feature/scrollable-dashboard-timeline # UI improvement
  feature/scrollable-timeline           # Alternative timeline UI
  main                                   # Production branch
  master                                # Legacy main branch
```

**8+ active feature branches** show collaborative development in progress.

## Development Workflow

### Feature Development Lifecycle

#### 1. Planning
```bash
# Check GitHub Projects board
# Assign issue to yourself
# Move card to "In Progress"
```

#### 2. Branch Creation
```bash
# Pull latest dev
git checkout dev
git pull origin dev

# Create feature branch
git checkout -b feature/add-export-functionality

# Push to remote (set upstream)
git push -u origin feature/add-export-functionality
```

#### 3. Development
```bash
# Make changes
# ... coding ...

# Commit frequently with descriptive messages
git add -A
git commit -m "Add Excel export serializer"

git add -A
git commit -m "Add export button to UI"

git add -A
git commit -m "Add tests for export functionality"

# Push regularly
git push
```

#### 4. Keep Updated
```bash
# Periodically merge dev into feature branch
git fetch origin
git merge origin/dev

# Resolve any conflicts
# Test that everything still works
```

#### 5. Pull Request
```bash
# When feature is complete:
# 1. Push all changes
git push

# 2. Go to GitHub
# 3. Create Pull Request: feature/* → dev
# 4. Fill out PR template
# 5. Request review from teammate
# 6. Move GitHub Project card to "Review"
```

### Commit Conventions

**Format:**
```
<type>: <subject>

<optional body>

<optional footer>
```

**Types:**
- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `style:` Code formatting (no logic change)
- `refactor:` Code restructuring (no behavior change)
- `test:` Adding or updating tests
- `chore:` Build process, dependencies

**Examples:**
```bash
git commit -m "feat: Add Excel export endpoint"

git commit -m "fix: Correct allocation calculation for leap years"

git commit -m "docs: Update API documentation with new endpoints"

git commit -m "test: Add integration tests for email workflow"

git commit -m "refactor: Extract common serializer logic to mixin"

git commit -m "chore: Update Django to 5.2.9"
```

## Code Review Process

### Pull Request Template

```markdown
## Description
Brief summary of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Changes Made
- Added Excel export functionality
- Created ExportSerializer
- Added /api/export/ endpoint
- Added tests

## Testing
- [ ] Unit tests added/updated
- [ ] Manual testing completed
- [ ] No regressions found

## Screenshots (if UI changes)
[Attach screenshots]

## Checklist
- [ ] Code follows project conventions
- [ ] Tests pass locally
- [ ] Documentation updated
- [ ] No merge conflicts

## Related Issues
Closes #123
```

### Review Process

#### Reviewer Responsibilities

**Code Quality:**
- ✅ Follows coding conventions
- ✅ No unnecessary complexity
- ✅ Proper error handling
- ✅ Security considerations addressed

**Functionality:**
- ✅ Meets requirements
- ✅ Edge cases handled
- ✅ No regressions
- ✅ Performance acceptable

**Testing:**
- ✅ Tests included
- ✅ Tests pass
- ✅ Adequate coverage
- ✅ Integration tests where needed

**Documentation:**
- ✅ Code comments for complex logic
- ✅ API documentation updated
- ✅ README updated if needed

#### Review Workflow

```
Developer creates PR
    ↓
Automated checks (if configured)
    ↓
Reviewer assigned via GitHub
    ↓
Reviewer examines changes
    ↓
┌───────────┬────────────┬──────────────┐
│  Approve  │  Comment   │ Request Changes│
├───────────┼────────────┼──────────────┤
│ LGTM!     │ Question:  │ Issue:        │
│ Merge     │ Why X?     │ Fix Y before  │
│           │            │ merging       │
└───────────┴────────────┴──────────────┘
    │             │              │
    ↓             ↓              ↓
  Merge     Discussion    Fix & Update PR
                              ↓
                          Review Again
```

### Merge Strategy

**Squash and Merge:**
- Combines all feature commits into one
- Cleaner `dev` branch history
- Easier to revert if needed

**Merge Commit:**
- Preserves all individual commits
- Full development history
- Used for significant features

**Rebase and Merge:**
- Linear history
- No merge commits
- Cleanest history

**Current practice:** Varies by feature size and preference

## Communication

### Channels

**GitHub:**
- Pull request discussions
- Issue comments
- Code review feedback
- Project board updates

**Documentation:**
- TASKS.md for current work
- CLAUDE.md for AI assistance notes
- README.md for project overview
- Inline code comments

**Direct Communication:**
- Quick questions and clarifications
- Architecture decisions
- Blocker resolution
- Sprint planning

### Documentation Standards

**Code Comments:**
```python
# Good comment: Explains why, not what
# Use LDAP memberOf instead of manual group lookup because 
# memberOf is faster and updated in real-time by AD
groups = user_ldap.get('memberOf', [])

# Bad comment: Repeats code
# Get memberOf from user_ldap
groups = user_ldap.get('memberOf', [])
```

**Docstrings:**
```python
def send_approval_email(request_id: int, dry_run: bool = False):
    """
    Send allocation request approval email to manager.
    
    Args:
        request_id: ID of WorkAllocationRequest
        dry_run: If True, log email but don't send
    
    Returns:
        bool: True if email sent successfully
    
    Raises:
        WorkAllocationRequest.DoesNotExist: Invalid request_id
        SMTPException: Email sending failed
    """
```

**README Updates:**
- New features documented
- Breaking changes highlighted
- Migration instructions included
- Examples provided

## Continuous Improvement

### Retrospectives

**Regular team discussions:**
- What went well?
- What could improve?
- Action items for next sprint

**Topics:**
- Development workflow efficiency
- Communication effectiveness
- Code quality
- Testing coverage
- Documentation completeness

### Knowledge Sharing

**Pair Programming:**
- Complex features developed together
- Knowledge transfer
- Fewer bugs
- Better design decisions

**Code Review Learning:**
- Both reviewer and author learn
- Patterns shared
- Best practices propagated

**Documentation:**
- CLAUDE.md captures AI-assisted development notes
- Docs folder for comprehensive guides
- Inline comments for future reference

---

This collaborative workflow enables **efficient, high-quality development** with clear responsibilities and smooth team coordination.
