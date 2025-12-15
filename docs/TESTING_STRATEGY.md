# Testing Strategy

This document outlines Resupekka V2's comprehensive testing approach, covering REST API testing, LDAP integration testing, test infrastructure, and manual API testing with Bruno.

## Testing Philosophy

Resupekka V2 employs a **multi-layered testing strategy**:

1. **Unit Tests** - Individual component testing
2. **Integration Tests** - Multi-component workflow testing
3. **API Tests** - Endpoint validation and authentication
4. **LDAP Tests** - Authentication and synchronization
5. **Manual Testing** - Bruno API collections for exploratory testing

This approach ensures:
- **Reliability** - Catch bugs before production
- **Confidence** - Refactor safely
- **Documentation** - Tests serve as usage examples
- **Regression prevention** - Existing features don't break

## Test Suite Overview

### Test Statistics

**Total Test Files:** 23+

**Test Coverage by Category:**
- API endpoint tests: 15 files
- Authentication tests: 4 files
- LDAP integration tests: 2 files
- Validation tests: 2 files
- Email workflow tests: 1 file (integration)

**Location:** `server/core/tests/` and `server/integrations/`

### Test Files Breakdown

#### API Endpoint Tests (`core/tests/`)

| Test File | Coverage |
|-----------|----------|
| `test_user_api.py` | User CRUD operations |
| `test_current_user_api.py` | Current user endpoint |
| `test_research_unit_api.py` | Research unit management |
| `test_project_api_crud.py` | Project CRUD operations |
| `test_project_api_members.py` | Project member management |
| `test_project_api_validation.py` | Project validation rules |
| `test_project_filters_api.py` | Filter endpoints |
| `test_project_status_api.py` | Status management |
| `test_projects_table_api.py` | Table view endpoints |
| `test_work_allocation_api.py` | Work allocation CRUD |
| `test_work_allocation_request_api_automated.py` | Request automation |
| `test_work_allocation_request_api_validation.py` | Request validation |
| `test_work_allocation_request_api_workflow.py` | Approval workflows |
| `test_work_allocation_request_status_api.py` | Request status management |
| `test_work_allocation_request_status_update_api.py` | Status transitions |

#### Authentication Tests

| Test File | Coverage |
|-----------|----------|
| `test_auth_redirects.py` | Login/logout redirects |
| `test_logout_flow.py` | Session termination |
| `test_root_redirect.py` | Root URL handling |
| `test_validation_error_format.py` | Error response format |

#### LDAP Integration Tests

| Test File | Coverage |
|-----------|----------|
| `integrations/tests_ldap_integration.py` | LDAP sync workflows |
| Scripts for LDAP user lookups and validation |

#### Special Tests

| Test File | Coverage |
|-----------|----------|
| `audit_trail/tests/test_password_exclusion.py` | History tracking security |
| `test_integration_work_allocation_emails.py` | Email notification workflows |

## REST API Testing

### Test Infrastructure

**Framework:** Django's built-in `TestCase`

**Base pattern:**
```python
from django.test import TestCase
from rest_framework.test import APIClient
from core.models import User, Project

class ProjectAPITest(TestCase):
    def setUp(self):
        # Create test database
        self.client = APIClient()
        self.user = User.objects.create_user(
            username='testuser',
            email='test@samk.fi',
            password='testpass123'
        )
        # Login
        self.client.force_authenticate(user=self.user)
    
    def test_list_projects(self):
        response = self.client.get('/api/projects/')
        self.assertEqual(response.status_code, 200)
        self.assertIsInstance(response.json(), list)
```

### Authentication Testing Patterns

#### Cookie-Based Session Testing

Since Resupekka uses **cookie-based authentication** (not tokens), tests must:

1. **Create test user**
2. **Authenticate client**
3. **Make API calls with authenticated client**

**Example:**
```python
def setUp(self):
    # Create user
    self.user = User.objects.create_user(
        username='manager@samk.fi',
        email='manager@samk.fi',
        password='testpass',
        is_staff=True
    )
    
    # Authenticate client (simulates logged-in session)
    self.client.force_authenticate(user=self.user)

def test_requires_authentication(self):
    # Create unauthenticated client
    unauth_client = APIClient()
    
    # Should return 403 or 401
    response = unauth_client.get('/api/projects/')
    self.assertEqual(response.status_code, 403)
```

#### Permission Testing

**Role-based access:**
```python
def test_manager_can_approve_requests(self):
    # Manager user
    manager = User.objects.create_user(
        username='manager@samk.fi',
        is_project_manager=True
    )
    client = APIClient()
    client.force_authenticate(user=manager)
    
    response = client.post(f'/api/work-allocation-requests/{req_id}/approve/')
    self.assertEqual(response.status_code, 200)

def test_researcher_cannot_approve_requests(self):
    # Regular researcher
    researcher = User.objects.create_user(
        username='researcher@samk.fi',
        is_project_manager=False
    )
    client = APIClient()
    client.force_authenticate(user=researcher)
    
    response = client.post(f'/api/work-allocation-requests/{req_id}/approve/')
    self.assertEqual(response.status_code, 403)  # Forbidden
```

### Test Database Configuration

**Isolated test database:**
- Django automatically creates `test_<db_name>`
- Migrations run before tests
- Database destroyed after tests
- No impact on development/production databases

**Configuration (automatic):**
```python
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.postgresql',
        'NAME': 'resupekka_db',  # In tests: 'test_resupekka_db'
        'USER': 'resupekka_user',
        'PASSWORD': 'password',
        'HOST': 'db',
        'PORT': '5432',
    }
}
```

### Endpoint Coverage Examples

#### CRUD Operations Test
```python
def test_create_project(self):
    data = {
        'name': 'Test Project',
        'short_name': 'TEST',
        'research_unit': self.unit.id,
        'status': self.status.id
    }
    response = self.client.post('/api/projects/', data)
    self.assertEqual(response.status_code, 201)
    self.assertEqual(response.json()['name'], 'Test Project')

def test_update_project(self):
    project = Project.objects.create(name='Old Name', ...)
    data = {'name': 'New Name'}
    response = self.client.patch(f'/api/projects/{project.id}/', data)
    self.assertEqual(response.status_code, 200)
    self.assertEqual(response.json()['name'], 'New Name')

def test_delete_project(self):
    project = Project.objects.create(...)
    response = self.client.delete(f'/api/projects/{project.id}/')
    self.assertEqual(response.status_code, 204)
    self.assertFalse(Project.objects.filter(id=project.id).exists())
```

#### Validation Testing
```python
def test_project_name_required(self):
    data = {
        'short_name': 'TEST',  # Missing 'name'
        'research_unit': self.unit.id
    }
    response = self.client.post('/api/projects/', data)
    self.assertEqual(response.status_code, 400)
    self.assertIn('name', response.json())

def test_duplicate_short_name_rejected(self):
    Project.objects.create(name='P1', short_name='TEST', ...)
    
    data = {
        'name': 'P2',
        'short_name': 'TEST',  # Duplicate
        'research_unit': self.unit.id
    }
    response = self.client.post('/api/projects/', data)
    self.assertEqual(response.status_code, 400)
```

## LDAP Integration Testing

### Test Scope

LDAP tests validate:
1. **User synchronization** from SAMK Active Directory
2. **Data validation** (email format, username patterns)
3. **Duplicate detection**
4. **Error handling** for LDAP connection failures
5. **Dry-run mode** for safe testing

### Test File: `integrations/tests_ldap_integration.py`

**Key test cases:**

#### Synchronization Workflow
```python
def test_ldap_sync_creates_users(self):
    """Test that LDAP sync creates Django users"""
    # Mock LDAP response
    with mock_ldap_connection():
        sync_ldap_users(dry_run=False)
    
    # Verify users created
    user = User.objects.get(username='firstname.lastname@samk.fi')
    self.assertEqual(user.email, 'firstname.lastname@samk.fi')
    self.assertIsNotNone(user.ldap_dn)

def test_ldap_sync_dry_run_no_changes(self):
    """Dry run should not modify database"""
    initial_count = User.objects.count()
    
    sync_ldap_users(dry_run=True)
    
    final_count = User.objects.count()
    self.assertEqual(initial_count, final_count)
```

#### Validation Tests
```python
def test_email_validation(self):
    """Only SAMK emails should be processed"""
    result = validate_ldap_user({
        'mail': 'invalid-email@gmail.com'
    })
    self.assertFalse(result['valid'])
    self.assertIn('not a SAMK email', result['errors'])

def test_username_pattern_matching(self):
    """Validate username format"""
    result = validate_ldap_user({
        'sAMAccountName': 'FirstName.LastName',
        'mail': 'firstname.lastname@samk.fi'
    })
    self.assertTrue(result['valid'])
```

### LDAP Test Logs

**Test execution logs available:**
- `ldap_tests_results.log` - Full test output (89,437 bytes)
- `ldap_integration_test_results.log` - Integration test results
- `ldap_sync_dryrun.log` - Dry-run execution logs

**These logs contain:**
- Test case results (pass/fail)
- LDAP connection status
- User synchronization statistics
- Validation error details

### Manual LDAP Scripts

**Location:** `server/integrations/`

| Script | Purpose |
|--------|---------|
| `find_users_ldap.py` | Look up specific users in LDAP |
| `check_ldap_companies.py` | Validate company affiliations |
| LDAP sync management commands | Scheduled synchronization |

## Integration Testing

### Email Workflow Tests

**File:** `server/test_integration_work_allocation_emails.py`

**Test scenarios:**
1. **Request creation triggers email**
   - Manager receives notification
   - Email contains approve/reject links
   - Token is valid and secure

2. **Token-based approval via email**
   - Click approve link → request approved
   - Status updated in database
   - Confirmation email sent

3. **Token-based rejection via email**
   - Click reject link → request rejected
   - Status updated
   - Requester notified

4. **Email template rendering**
   - Correct recipient
   - Proper formatting
   - All required information included

**Pattern:**
```python
def test_approval_email_workflow(self):
    # Create allocation request
    request = WorkAllocationRequest.objects.create(
        requester=self.user,
        status=self.pending_status
    )
    
    # Trigger email send
    send_approval_email(request.id)
    
    # Verify email sent
    self.assertEqual(len(mail.outbox), 1)
    email = mail.outbox[0]
    self.assertIn('Approve', email.body)
    self.assertIn(request.access_token, email.body)
    
    # Simulate clicking approve link
    response = self.client.get(
        f'/api/work-allocation-requests/token/{request.access_token}/approve/'
    )
    
    # Verify approval processed
    request.refresh_from_database()
    self.assertEqual(request.status.name, 'Approved')
```

### Multi-Component Tests

**Work allocation request workflow:**
1. User submits batch allocation request
2. System validates all allocations
3. Request enters pending state
4. Email sent to manager with token
5. Manager approves via email link
6. Allocations created in database
7. Confirmation email sent to requester
8. Audit trail updated

**Each step tested:**
- Individual unit tests
- Full integration test covering entire flow

## Test Infrastructure

### Running Tests

**Inside dev container:**
```bash
cd /workspace/server
python manage.py test
```

**Docker command (from host):**
```bash
docker exec samk-resupekka_devcontainer-app-1 bash -c \
  "cd /workspace/server && python manage.py test"
```

**Run specific test file:**
```bash
python manage.py test core.tests.test_project_api_crud
```

**Run with verbosity:**
```bash
python manage.py test --verbosity=2
```

### Test Database Speed

**Performance optimization:**
```python
# settings.py (test configuration)
DATABASES['default']['TEST'] = {
    'NAME': 'test_resupekka_db',
    # Use faster settings for tests
    'SERIALIZE': False,  # Don't serialize between tests
}
```

### Fixtures and Factories

**Basic data creation:**
```python
def setUp(self):
    # Create common test data
    self.unit = ResearchUnit.objects.create(name='Test Unit')
    self.status = ProjectStatus.objects.create(name='Active')
    self.user = User.objects.create_user(
        username='test@samk.fi',
        email='test@samk.fi',
        password='testpass'
    )
```

**Management commands for test data:**
```bash
python manage.py create_basic_data   # Reference data
python manage.py create_dev_data     # Sample dev data
python manage.py create_perf_data    # Large dataset for performance testing
```

## Bruno API Collections

### Overview

**Bruno** is a modern API testing tool (alternative to Postman) that stores collections as **files in the repository**.

**Location:** `bruno/Resupekka REST API/` (47+ endpoints)

### Collection Structure

```
bruno/Resupekka REST API/
├── Auth/
│   ├── Login.bru
│   ├── Logout.bru
│   └── Current User.bru
│
├── Users/
│   ├── List Users.bru
│   ├── Get User.bru
│   ├── Create User.bru
│   ├── Update User.bru
│   └── Delete User.bru
│
├── Projects/
│   ├── List Projects.bru
│   ├── Get Project.bru
│   ├── Create Project.bru
│   ├── Add Member.bru
│   └── Remove Member.bru
│
├── Work Allocations/
│   ├── List Allocations.bru
│   ├── Create Allocation.bru
│   └── Update Allocation.bru
│
└── Work Allocation Requests/
    ├── Create Request.bru
    ├── Approve (Token).bru
    ├── Reject (Token).bru
    └── List Requests.bru
```

### Benefits of Bruno

✅ **Version controlled** - Collections stored in git  
✅ **Team collaboration** - Share collections via repository  
✅ **No cloud sync** - Works offline  
✅ **Environment variables** - Dev/prod switching  
✅ **Scriptable** - Pre/post-request scripts  

### Manual Testing Workflow

1. **Open Bruno** (desktop app or CLI)
2. **Open collection** from `bruno/Resupekka REST API/`
3. **Set environment** (Dev/Prod)
4. **Run authentication request** (get session cookie)
5. **Test endpoints** with realistic data
6. **Validate responses** match expected format
7. **Test error cases** (invalid data, missing auth)

### Example Bruno Request

**File:** `Create Project.bru`

```
meta {
  name: Create Project
  type: http
  seq: 3
}

post {
  url: {{base_url}}/api/projects/
  body: json
}

headers {
  Content-Type: application/json
}

body:json {
  {
    "name": "New Research Project",
    "short_name": "NRP",
    "research_unit": 1,
    "status": 1,
    "priority": 2
  }
}

assert {
  res.status: eq 201
  res.body.name: eq "New Research Project"
}
```

## Test Logs & Results

**Available logs:**
- `api_test_results.log` - API test execution
- `ldap_tests_results.log` - LDAP integration tests  
- `work_allocation_tests_full.log` - Workflow tests
- `unit_test_results.log` - Unit test results
- `integration_test_results.log` - Integration tests

**These logs are generated during:**
- Automated test runs
- CI/CD pipeline execution (if configured)
- Manual test verification

## Coverage Gaps & Future Improvements

### Current Coverage

✅ Core API endpoints  
✅ Authentication flows  
✅ LDAP integration  
✅ Validation rules  
✅ Email workflows  
✅ Permission checks  

### Future Enhancements

⚠️ **Frontend testing** - React component tests (not yet implemented)  
⚠️ **E2E testing** - Full browser automation  
⚠️ **Performance tests** - Load testing for scalability  
⚠️ **Coverage metrics** - Automated coverage reporting  
⚠️ **CI/CD integration** - Automated test execution on push  

---

This comprehensive testing strategy ensures **reliability, maintainability, and confidence** in Resupekka V2's codebase.
