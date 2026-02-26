# Cyber Scout Labs --- OSINT Search Tool Architecture Blueprint

## System Overview

Separate: - Identity - Search execution - Persistence - Auditing - Rate
limiting - Queue processing

Do not mix responsibilities.

------------------------------------------------------------------------

## High-Level Architecture

\[Frontend UI\] \| \| POST /cases/{case_id}/jobs v \[API Layer\] -
Authentication - Role validation - Rate limiting - Idempotency check -
Create Job record (queued) - Write Audit log - Enqueue job \| v \[Task
Queue\] \| v \[Worker Pool\] - Mark job running - Execute
SearchService - Store structured results - Write Audit logs - Mark
succeeded/failed \| v \[PostgreSQL\]

Frontend polling: - GET /jobs/{job_id} - GET /jobs/{job_id}/results

------------------------------------------------------------------------

## Core Domain Models (Python)

### User

``` python
@dataclass
class User:
    user_id: UUID
    username: str
    role: str
```

### Case

``` python
@dataclass
class Case:
    case_id: UUID
    owner_user_id: UUID
    title: str
    description: str
    status: str = "open"
```

### Target

``` python
@dataclass
class Target:
    target_id: UUID
    case_id: UUID
    name: Optional[str]
    email: Optional[str]
    location: Optional[str]
```

### Job

``` python
@dataclass
class Job:
    job_id: UUID
    case_id: UUID
    requested_by: UUID
    status: str
    priority: str
    request_params: Dict[str, Any]
```

### Result

``` python
@dataclass
class Result:
    job_id: UUID
    target_id: Optional[UUID]
    source: str
    status_code: Optional[int]
    data: Dict[str, Any]
```

------------------------------------------------------------------------

## Search Module Architecture

``` python
class SearchModule(ABC):
    name: str

    @abstractmethod
    async def run(self, target: Target, options: dict) -> dict:
        pass
```

``` python
class SearchService:
    def __init__(self, modules, persistence, audit):
        self.modules = modules
        self.persistence = persistence
        self.audit = audit

    async def execute_job(self, job: Job):
        pass
```

------------------------------------------------------------------------

## PostgreSQL Schema

### Users

``` sql
CREATE TABLE users (
  user_id UUID PRIMARY KEY,
  username TEXT UNIQUE NOT NULL,
  role TEXT NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Cases

``` sql
CREATE TABLE cases (
  case_id UUID PRIMARY KEY,
  owner_user_id UUID REFERENCES users(user_id),
  title TEXT NOT NULL,
  description TEXT,
  status TEXT DEFAULT 'open',
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Targets

``` sql
CREATE TABLE targets (
  target_id UUID PRIMARY KEY,
  case_id UUID REFERENCES cases(case_id) ON DELETE CASCADE,
  name TEXT,
  email TEXT,
  location TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### Jobs

``` sql
CREATE TABLE jobs (
  job_id UUID PRIMARY KEY,
  case_id UUID REFERENCES cases(case_id),
  requested_by UUID REFERENCES users(user_id),
  status TEXT NOT NULL,
  priority TEXT DEFAULT 'normal',
  idempotency_key TEXT,
  request_params JSONB NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  started_at TIMESTAMPTZ,
  finished_at TIMESTAMPTZ,
  error_message TEXT
);
```

### Job Results

``` sql
CREATE TABLE job_results (
  result_id UUID PRIMARY KEY,
  job_id UUID REFERENCES jobs(job_id) ON DELETE CASCADE,
  target_id UUID REFERENCES targets(target_id),
  source TEXT NOT NULL,
  status_code INTEGER,
  retrieved_at TIMESTAMPTZ DEFAULT NOW(),
  data JSONB NOT NULL
);
```

### Audit Events

``` sql
CREATE TABLE audit_events (
  audit_id UUID PRIMARY KEY,
  user_id UUID REFERENCES users(user_id),
  case_id UUID REFERENCES cases(case_id),
  job_id UUID REFERENCES jobs(job_id),
  action TEXT NOT NULL,
  details JSONB,
  occurred_at TIMESTAMPTZ DEFAULT NOW()
);
```

------------------------------------------------------------------------

## Controls

### Rate Limiting

-   Per-user request limits
-   Role-based thresholds

### Idempotency

-   Hash user_id + case_id + normalized request
-   Reject duplicates within short window

### Job Isolation

-   One active job per user
-   Separate priority queues

### Timeouts

-   Mandatory HTTP timeouts
-   Exponential backoff
-   Respect 429 Retry-After

### Audit Trail

-   Record every job lifecycle event
-   Store parameters hash
-   No silent operations

------------------------------------------------------------------------

## Execution Flow

API: - Validate - Insert job - Insert audit - Enqueue - Return job_id

Worker: - Mark running - Execute modules - Persist results - Audit -
Mark finished

------------------------------------------------------------------------

## Recommended Build Order

1.  DB schema
2.  API enqueue endpoint
3.  Worker skeleton
4.  One working module
5.  Job lifecycle tracking
6.  Rate limiting
7.  Idempotency
8.  Priority queues
9.  Multi-module orchestration
