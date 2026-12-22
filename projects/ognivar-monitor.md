# OGNIVAR Monitor — engineering case study

> **Repository visibility:** private. This is a public technical overview of the work, not a link to publicly accessible source code.  
> **Product status:** incident-management milestone implemented; no public production deployment is claimed.

## Overview

OGNIVAR Monitor is an application-reliability service for engineering teams. It registers HTTP/HTTPS services, schedules health checks, stores availability history and turns repeated failures into incidents that can be acknowledged, tracked and resolved.

The project is being built as a multi-tenant backend rather than a single-user monitoring script. Its current scope includes organisation identity, access control, background work, outbound-target validation and incident lifecycle management.

## Engineering work

- **Monitoring workflow:** register endpoints, configure intervals, pause or resume checks, request immediate checks and retain historical results.
- **Background processing:** process scheduled and manual work in a separate worker, using a PostgreSQL-backed queue with row locking and worker leases.
- **Incident lifecycle:** detect failures, avoid duplicate active incidents for the same service, track acknowledgement and recovery, and retain an event timeline.
- **Multi-tenant access:** organisation-scoped users, memberships and roles; resolve current membership permissions for authenticated requests.
- **Credential handling:** Argon2id password hashing, opaque expiring sessions, hashed session storage, one-time invitation tokens and hashed API keys with explicit scopes.
- **Auditability:** record identity, membership, invitation and API-key events in organisation-scoped audit history.
- **Outbound request controls:** validate monitor targets and pin DNS resolution to the validated public address to reduce DNS-rebinding and private-network access risks.

## Architecture and tools

| Area | Implementation |
|---|---|
| API | Python 3.12, FastAPI, Pydantic |
| Persistence | PostgreSQL 17, SQLAlchemy 2, Alembic |
| Background work | PostgreSQL-backed queue, `SKIP LOCKED` claiming and worker leases |
| Outbound checks | DNS-pinned sockets and hostname-aware HTTPS verification |
| Runtime | Docker Compose |
| Quality | pytest, pytest-cov, Ruff, GitHub Actions |

### Design decision: database-backed queue

The early milestones keep job state and service state in the same transactional database. This avoids introducing a separate broker before workload or scheduling needs justify it. The architecture leaves room to adopt a dedicated queue later.

## Verification evidence

The latest checked GitHub Actions run on the `main` branch completed successfully on **22 December 2026**. The run covered:

- Ruff lint and formatting checks.
- pytest with coverage reporting against a PostgreSQL 17 service.
- Docker image build.
- Runtime import smoke test.

The checked workflow runs lint, formatting, PostgreSQL-backed tests, a Docker image build and a runtime import smoke test.

This is a recorded CI result for the checked commit, not a claim of continuous uptime or production readiness.

## Engineering judgement and remaining scope

The project README explicitly records limitations that matter before internet exposure: email delivery, password reset, email verification, MFA, browser cookie/CSRF handling and distributed rate limiting are not yet included. Production deployment also requires gateway-level throttling and independent network egress controls.

These boundaries are intentional to document. A working backend milestone should not be presented as a finished, production-ready monitoring service.

## Access

The source repository is private. This overview is provided so that the architecture and engineering decisions can still be understood without implying public repository access or a public demo.
