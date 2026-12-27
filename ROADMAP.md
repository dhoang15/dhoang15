# Backend & DevOps Engineering Roadmap

**Primary language: Java.** The aim is to understand programming, databases, networks, testing, secure delivery and operations well enough to transfer those principles to another language or stack. This is a learning roadmap, not a list of completed credentials or production systems.

## Foundations and milestones

| Stage | What to learn | Evidence of readiness |
| --- | --- | --- |
| 1. Programming fundamentals | Java syntax, algorithms, OOP, collections, exceptions, generics, I/O, JVM, concurrency, Git and debugging | Write and test small programs without relying on tutorials; explain complexity, race conditions, and design choices. |
| 2. Data & networking | SQL, PostgreSQL, constraints, indexes, transactions, HTTP/TCP/DNS/TLS, Linux shell | Model data, query it, inspect query plans, diagnose request/port/log issues. |
| 3. Backend | Spring Boot REST, JPA, DTO/validation, authn/authz, API semantics, Maven and JUnit | Build a tested API, document endpoints, verify authorization and failure cases. |
| 4. Delivery | Docker/Compose, CI/CD, config/secrets, health checks, logs, metrics and rollback | Fresh clone runs reproducibly, build/test pipeline passes, failure runbook exists. |
| 5. Reliability and security | Transaction consistency, retries, queues, observability, dependency and test evidence | Compare designs on controlled synthetic workloads, record measured results and limitations. |
| 6. Professional preparation | Portfolio docs, technical English, mock interviews, real job requirement review | Explain and debug projects unaided, demonstrate skills honestly, tailor a one-page CV. |

## Planned portfolio projects

These projects are **planned**, not completed. Implementation status and measured outcomes will be published only when available.

### StockGuard — transactional inventory

**Problem:** preventing overselling and duplicate effects under concurrent reservations, checkout, expiry and retries.

- Java/Spring Boot and PostgreSQL; reserve, confirm, cancel, expire with explicit state transitions and ownership.
- Test invariants and idempotency, transaction rollback, concurrent confirm/expiry.
- Compare atomic conditional updates and row-level locking on identical synthetic workloads; report real throughput, p95 and invariant violations.

References: [PostgreSQL transactions](https://www.postgresql.org/docs/current/transaction-iso.html), [SSI research](https://arxiv.org/abs/1208.4179), [idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/).

### RelayOps — resilient asynchronous jobs

**Problem:** accepted jobs can be lost or processed repeatedly when dependencies or workers fail; uncontrolled retries amplify load.

- Java, PostgreSQL, RabbitMQ; job status API, transactional outbox, publisher confirms, acknowledgement after commit, duplicate-safe effects.
- Bounded retries, jitter, deadlines, admission control and DLQ.
- Fault experiments in a local environment with job reconciliation, queue age, retry amplification, latency and recovery metrics; document guarantees and limits.

References: [Metastable Failures in the Wild](https://www.usenix.org/conference/osdi22/presentation/huang-lexiang), [transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html), [RabbitMQ confirms](https://www.rabbitmq.com/docs/confirms).

### VibeGuard — evidence-based release quality gate

**Problem:** AI-assisted code generation can speed up delivery, but passing builds alone do not establish functional correctness or adequate security.

- Java evidence parser and policy engine for owned, allowlisted local fixtures.
- Combine test results, static analysis, dependency/SBOM reports, redacted evidence and a subset of defensive verification controls.
- Explicit PASS/FAIL/REVIEW/UNKNOWN states; missing required evidence cannot silently pass.
- Compare build/test-only vs combined checks using independently labeled synthetic cases; measure accuracy, runtime, misses and limitations. No arbitrary public website scanning, third-party secrets or untrusted code execution. A passing gate does not guarantee security.

References: [OWASP ASVS](https://asvs.owasp.org/), [NIST SSDF](https://csrc.nist.gov/pubs/sp/800/218/final).

## Definition of done for portfolio projects

- Reproducible quick start, architecture and API docs.
- Unit and integration tests with realistic boundary/failure cases.
- CI, Docker where useful, configuration examples without credentials.
- Measured evaluation methodology and raw evidence; honest limitations.
- Project contribution and role clearly identified; no fabricated achievements.

## Learning references

[Dev.java](https://dev.java/learn/) · [Pro Git](https://git-scm.com/book/en/v2) · [Maven](https://maven.apache.org/guides/getting-started/) · [JUnit](https://junit.org/junit5/docs/current/user-guide/) · [PostgreSQL](https://www.postgresql.org/docs/current/tutorial.html) · [Spring Guides](https://spring.io/guides) · [Docker](https://docs.docker.com/get-started/) · [Testcontainers](https://java.testcontainers.org/) · [GitHub Actions](https://docs.github.com/en/actions) · [Prometheus](https://prometheus.io/docs/introduction/overview/).

My detailed daily study log is kept separately from my public portfolio. This page describes learning goals, not professional experience.
