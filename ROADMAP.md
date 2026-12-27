# Backend Engineering Portfolio — 2027

This is a learning plan, not a record of completed work. Each repository will have a small working version before advanced experiments.

## Foundations — January
- [ ] Java 21: syntax, OOP, collections, exceptions, Maven and JUnit
- [ ] Git: meaningful commits, branches, code review and clean READMEs
- [ ] SQL: PostgreSQL, keys, constraints, joins, transactions and indexes
- [ ] HTTP, JSON, REST API and Spring Boot
- [ ] Explain complexity and practice arrays, strings, hash maps, stacks and queues

## 1. SlotGuard — booking API (target: March)
- [ ] API + database migrations for rooms, slots, reservations and cancellations
- [ ] Authentication, authorization, validation and ownership tests
- [ ] Compare atomic conditional updates and row-level locking in a local lab
- [ ] Handle idempotent reservation retries and cancellation
- [ ] Benchmark synthetic concurrent requests; report oversell, latency and conflicts honestly
- [ ] Docker Compose, CI, tests, architecture, reproducible demo

References: [Serializable Snapshot Isolation in PostgreSQL](https://arxiv.org/abs/1208.4179), [PostgreSQL transaction isolation](https://www.postgresql.org/docs/current/transaction-iso.html), [OWASP API authorization](https://api-security.owasp.org/editions/2023/en/0xa1-broken-object-level-authorization/).

## 2. RelayOps — durable job processing (target: May)
- [ ] Compare synchronous CSV report generation with asynchronous job acceptance
- [ ] Local RabbitMQ producer/consumer, status endpoint, bounded retries and DLQ
- [ ] PostgreSQL transactional outbox and consumer deduplication
- [ ] Simulate broker/worker failures locally; verify recovery and data integrity
- [ ] Measure acceptance and completion latency separately; metrics and dashboards
- [ ] Document delivery guarantees, limits and reproduction steps

References: [Transactional outbox](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html), [RabbitMQ confirms](https://www.rabbitmq.com/docs/confirms), [End-to-End Arguments in System Design](https://www.cs.cmu.edu/~dga/15-849/papers/saltzer-e2e.pdf).

## 3. PolicyLens VN — document retrieval (target: July)
- [ ] Python/FastAPI with synthetic Vietnamese policy documents and metadata
- [ ] Compare lexical/BM25, multilingual dense retrieval and hybrid ranking
- [ ] Return verifiable citations; clarify or abstain when evidence is insufficient
- [ ] Freeze evaluation settings using a development set; test on a held-out set
- [ ] Measure Recall@5, citation support, abstention and latency
- [ ] Docker, pytest, evaluation report and reproducible demo

References: [Vietnamese information retrieval study](https://aclanthology.org/2026.findings-eacl.110/), [RAG](https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html), [RAGAS](https://aclanthology.org/2024.eacl-demo.16/).

## Engineering quality
Each project should contain a README with quick start, architecture and limitations; automated tests; test commands and observed results; synthetic data only; no secrets. Use commits to show real progress, not empty contributions. Benchmark only my local test systems. Start applying when the first project is demonstrable; improve the portfolio based on interview feedback.
