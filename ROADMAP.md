# Engineering Foundations & Portfolio — 2027

**Primary language: Java 21.** The goal is transferable software engineering ability, not framework memorization. SQL, Linux, networks, Git, Docker, CI/CD, testing and secure delivery support both backend and DevOps. Bash is for shell automation; other general-purpose languages are optional later.

This is a learning plan; the projects below are planned. Do not treat a checked milestone or expected outcome as a measured result.

## Foundations — December 2026 to February 2027
- [ ] Java: syntax, types, functions, OOP/interfaces, errors, Collections, algorithms/complexity, JVM, I/O, threads and concurrency
- [ ] Git/branches/PR, Maven, debugging and JUnit
- [ ] PostgreSQL: translate familiar MySQL/SQL Server SQL, constraints, joins, transactions, indexing, EXPLAIN and migrations
- [ ] TCP/IP, DNS, HTTP/TLS concepts, Linux, shell commands, service logs and API troubleshooting
- [ ] Spring Boot REST, validation, authentication/authorization, integration tests and Docker Compose

## 1. StockGuard Inventory — consistency under contention (target: March 2027)
- [ ] Synthetic warehouse/SKUs, reservation/confirm/cancel/expiry API and idempotency
- [ ] Database constraints, ownership checks, transactional stock transitions
- [ ] Compare atomic conditional updates vs row-level locking with uniform/hot-SKU workloads
- [ ] Check inventory invariants, race between confirm and expiry, duplicate retries, rollback; record actual p95/throughput/conflicts
- [ ] Automated tests, reproducible local benchmark, CI, Docker and demo

References: [PostgreSQL SSI](https://arxiv.org/abs/1208.4179), [transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html), [idempotent APIs](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/).

## 2. RelayOps Resilience — reliable background jobs (target: May 2027)
- [ ] Synthetic asynchronous CSV report API, job states, RabbitMQ consumer/producer and durable database records
- [ ] Outbox, publisher confirms, ack-after-commit and duplicate-effect prevention
- [ ] Bounded retries/backoff/jitter, dead-letter state, queue admission and deadlines
- [ ] Compare retry amplification and recovery after a controlled fake dependency outage; reconcile all accepted jobs
- [ ] Observe queue depth/age, accepted and completed latency separately, goodput and failures; Docker/CI/dashboard/runbook

References: [Metastable Failures in the Wild](https://www.usenix.org/conference/osdi22/presentation/huang-lexiang), [AWS transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html), [AWS limit retries](https://docs.aws.amazon.com/wellarchitected/latest/framework/rel05-bp03.html).

## 3. VibeGuard Quality Gate — evidence before releasing AI-assisted web apps (target: June 2027)
- [ ] Java quality evidence service/CLI for owned local sample projects only
- [ ] Parse trusted CI test reports, static analysis, dependency/SBOM, secret-check and a subset of ASVS controls
- [ ] Explicit PASS/FAIL/REVIEW/UNKNOWN policies, evidence by commit, missing report fail-closed and manual business-logic review
- [ ] Compare build/test-only vs combined gate on 20–30 synthetic labeled fixtures; evaluate precision, recall, misses and runtime
- [ ] HTML/JSON report, tests, CI, reproducible demo, limitations. No arbitrary public URL scanning, untrusted code execution, real credentials, automatic exploits or blanket claim that a passing build is secure.

References: [Vibe-coded application security study (2026 preprint)](https://arxiv.org/abs/2606.23130), [WebTestBench (2026 preprint)](https://arxiv.org/abs/2603.25226), [OWASP ASVS](https://asvs.owasp.org/), [NIST SSDF](https://csrc.nist.gov/pubs/sp/800/218/final).

## Quality and professional preparation — June–July
- [ ] Reproduce each project from a fresh clone: README, architecture, setup, tests, data sources and limitations.
- [ ] Linux/Docker, CI/CD, health/readiness, monitoring and an IaC/cloud fundamentals lab when resources allow.
- [ ] Practice one small algorithm/API equivalent in a second language only after understanding the original principles.
- [ ] Record only measured outcomes. Keep existing academic/team contributions explicitly labeled.
- [ ] Build an English one-page CV and prepare for interviews when the foundation and projects are demonstrable.
