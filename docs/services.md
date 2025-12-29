# Dify Services: What's Running Under the Hood

> *11 containers orchestrating your LLM platform.*

When you run `docker-compose up`, Dify spins up a coordinated fleet of services. This isn't a monolith—it's a distributed system where each container has a specific responsibility. Understanding these services helps you debug issues, tune performance, and appreciate the architecture.


## Memory Footprint at a Glance

| Service | Memory Usage | Role |
|---------|-------------|------|
| **web** | ~340 MB | Next.js frontend |
| **api** | ~300 MB | Flask API server |
| **worker** | ~290 MB | Celery task processor |
| **worker_beat** | ~290 MB | Celery scheduler |
| **sandbox** | ~100 MB | Code execution sandbox |
| **weaviate** | ~90 MB | Vector database |
| **db_postgres** | ~80 MB | Primary database |
| **ssrf_proxy** | ~45 MB | Security proxy |
| **plugin_daemon** | ~20 MB | Plugin manager |
| **nginx** | ~20 MB | Reverse proxy |
| **redis** | ~15 MB | Cache & message broker |

**Total idle footprint: ~1.6 GB**

This grows significantly under load—expect 4-8 GB for production workloads with active document indexing and concurrent users.


## The Services Explained

### Core Application Layer

```text
┌─────────────────────────────────────────────────────────────────┐
│                        nginx (port 80)                          │
│                    Reverse Proxy / Load Balancer                │
└──────────────────────────┬──────────────────────────────────────┘
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
    ┌──────────┐    ┌──────────┐    ┌──────────────┐
    │   web    │    │   api    │    │ plugin_daemon │
    │ (Next.js)│    │ (Flask)  │    │   (Go)        │
    └──────────┘    └────┬─────┘    └──────────────┘
                         │
              ┌──────────┴──────────┐
              ▼                     ▼
        ┌──────────┐          ┌──────────┐
        │  worker  │          │worker_beat│
        │ (Celery) │          │ (Celery)  │
        └──────────┘          └──────────┘
```

**nginx** — The entry point. Routes `/api/*` to the Flask backend, everything else to the Next.js frontend. Handles SSL termination if configured.

**web** — The React/Next.js frontend. Renders the Studio UI, workflow canvas, and admin console. Runs as a PM2 cluster with 2 instances by default.

**api** — The Flask backend running via Gunicorn with gevent workers. Handles REST API requests, authentication, and real-time workflow execution. Listens on port 5001 internally.

**worker** — The Celery worker processing async tasks. This is where the heavy lifting happens:

```text
Queues handled:
├── dataset          → Document ingestion
├── pipeline         → RAG pipeline processing  
├── workflow         → Workflow execution
├── mail             → Email notifications
├── ops_trace        → Observability logging
├── plugin           → Plugin operations
├── app_deletion     → Cleanup tasks
└── schedule_*       → Scheduled workflow triggers
```

**worker_beat** — The Celery beat scheduler. Fires periodic tasks like:
- Workflow schedule polling (every minute)
- Plugin upgrade checks
- Provider credential refresh

**plugin_daemon** — A Go service managing Dify plugins. Handles plugin installation, execution sandboxing, and marketplace integration. Exposes port 5003 for remote plugin debugging.


### Data Layer

```text
┌────────────────────────────────────────────────────────────┐
│                     Data Services                           │
├──────────────┬─────────────────┬───────────────────────────┤
│  db_postgres │      redis      │        weaviate           │
│   (pg 15)    │  (redis 6)      │    (vector DB)            │
│              │                 │                           │
│  • Users     │  • Session      │  • Document embeddings    │
│  • Apps      │  • Cache        │  • Semantic search        │
│  • Workflows │  • Celery queue │  • RAG retrieval          │
│  • Messages  │  • Rate limits  │                           │
└──────────────┴─────────────────┴───────────────────────────┘
```

**db_postgres** — PostgreSQL 15 storing all relational data: users, workspaces, apps, workflows, conversation history. Configured with:
- 100 max connections
- 128 MB shared buffers
- 4 GB effective cache size

**redis** — Dual purpose: caching layer and Celery message broker. Uses database 0 for cache, database 1 for Celery. Persists to disk every 300 seconds or 100 changes.

**weaviate** — Vector database for RAG. Stores document embeddings and handles similarity search. Alternative vector stores (Qdrant, pgvector, Milvus) can be enabled via profiles.


### Security & Execution Layer

```text
┌─────────────────────────────────────────────────────────────┐
│                   Security Network                           │
│                   (ssrf_proxy_network)                       │
│                        internal only                         │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│   ┌──────────────┐         ┌──────────────────────┐         │
│   │  ssrf_proxy  │◄────────│       sandbox        │         │
│   │   (Squid)    │         │   (code execution)   │         │
│   └──────────────┘         └──────────────────────┘         │
│          │                                                   │
│          │  All outbound HTTP from sandbox                   │
│          ▼  routes through proxy                             │
│      [internet]                                              │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

**ssrf_proxy** — A Squid proxy that gates all outbound HTTP requests from the sandbox. Prevents Server-Side Request Forgery (SSRF) attacks where malicious code could probe internal services.

**sandbox** — Executes custom Python/JavaScript code written in workflow "Code" nodes. When a user adds a code block to transform data or run custom logic, this container runs it safely. Isolation ensures one team's buggy or malicious code can't crash Dify or access other teams' data:
- 15-second timeout → kills runaway scripts
- Network via ssrf_proxy only → blocks internal network scanning
- Separate dependency environment → teams can install packages without conflicts


## Startup Sequence

When `docker-compose up` runs, services start in dependency order:

```text
1. init_permissions    → Sets file ownership (runs once, exits)
2. db_postgres, redis  → Data stores must be ready first
3. weaviate            → Vector DB initializes
4. ssrf_proxy          → Security proxy available
5. sandbox             → Code execution ready
6. api                 → Runs Alembic migrations, starts Gunicorn
7. worker              → Connects to Redis, registers Celery tasks
8. worker_beat         → Starts scheduler
9. plugin_daemon       → Connects to API for plugin management
10. web                → Frontend available
11. nginx              → Routes traffic to api + web
```

The terminal output shows database migrations running:
```
worker-1  | INFO [alembic.runtime.migration] Running upgrade ... 
worker-1  | Database migration successful!
worker-1  | Starting Celery worker with queues: dataset, workflow, ...
```


## What's Actually Happening (Live)

With the stack running idle, here's what the logs reveal:

**Health checks every 30 seconds:**
```
sandbox-1  | [GIN] 200 | GET "/health"
```

**Celery beat firing scheduled tasks:**
```
worker_beat-1 | Scheduler: Sending due task workflow_schedule_task
worker-1      | Task schedule.workflow_schedule_task succeeded in 0.02s
```

**Redis persisting data:**
```
redis-1 | 100 changes in 300 seconds. Saving...
redis-1 | Background saving terminated with success
```

**PostgreSQL checkpoints:**
```
db_postgres-1 | checkpoint complete: wrote 1357 buffers (8.3%)
```

**Weaviate disk monitoring:**
```
weaviate-1 | disk usage currently at 87.85%, threshold set to 80.00%
```


## Network Architecture

Dify uses isolated Docker networks for security:

| Network | Purpose | Access |
|---------|---------|--------|
| `default` | Service communication | Internal |
| `ssrf_proxy_network` | Sandbox → proxy → internet | Internal, controlled egress |

The sandbox can't directly reach the internet or other containers—it must go through ssrf_proxy. This prevents code injection attacks from exfiltrating data or scanning internal services.


## Resource Scaling

For production deployments, tune these environment variables:

```bash
# API workers (default: 1)
SERVER_WORKER_AMOUNT=4
SERVER_WORKER_CONNECTIONS=100

# Celery workers
CELERY_WORKER_AMOUNT=4
CELERY_AUTO_SCALE=true
CELERY_MAX_WORKERS=8
CELERY_MIN_WORKERS=2

# Database connections
SQLALCHEMY_POOL_SIZE=30
POSTGRES_MAX_CONNECTIONS=200

# Web frontend instances
PM2_INSTANCES=4
```

**Memory recommendations:**
- Development: 4 GB minimum
- Production: 8-16 GB depending on concurrent users and document indexing load


## Alternative Vector Stores

The default stack uses Weaviate. Enable alternatives via Docker Compose profiles:

```bash
# Use Qdrant instead
docker-compose --profile qdrant up -d

# Use pgvector (PostgreSQL extension)
docker-compose --profile pgvector up -d

# Use Milvus (requires etcd + minio)
docker-compose --profile milvus up -d
```

Update `VECTOR_STORE` in your `.env` to match:
```bash
VECTOR_STORE=qdrant  # or pgvector, milvus, weaviate
```


## Quick Diagnostics

Check service health:
```bash
docker-compose ps
docker stats --no-stream
```

View specific service logs:
```bash
docker-compose logs -f api
docker-compose logs -f worker
```

Restart a single service:
```bash
docker-compose restart worker
```

Access PostgreSQL:
```bash
docker-compose exec db_postgres psql -U postgres -d dify
```

Access Redis:
```bash
docker-compose exec redis redis-cli -a difyai123456
```


---

The elegance of this architecture is modularity. Need more document processing throughput? Scale workers. Hit API latency issues? Add Gunicorn workers. Vector search slow? Swap in a beefier vector store. Each service is independently tunable without touching the others.

