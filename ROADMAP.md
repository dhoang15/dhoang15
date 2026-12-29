# Backend & DevOps Engineering Roadmap

Java 21 is my primary learning language. This roadmap describes planned study and portfolio work, not completed credentials or production experience.

## Learning milestones

| Stage | Focus | Evidence |
|---|---|---|
| Java foundations | syntax, OOP, collections, generics, streams, Maven, JUnit, Git | progressively refactored and tested CLI |
| Backend foundations | PostgreSQL, SQL, HTTP, Spring Boot REST, JPA, security, Docker, CI, integration tests | independently build, run and explain a tested API |
| Portfolio projects | concurrency, idempotency, observability and performance | reproducible local demos, tests, measured results and documented limitations |
| Interview preparation | Java/SQL, system design, debugging and technical English | explain trade-offs and demonstrate my own code |

## Planned portfolio

All three projects are planned learning MVPs. I will publish links and actual test/benchmark results only after implementation and verification.

### SeatFlow — event booking
Prevent double-booking under concurrent requests. Java/Spring Boot and PostgreSQL, guarded updates, expiry, role and ownership checks, real-database concurrency tests.

### PayGuard — simulated payment API
Prevent duplicate effects from retries and repeated fake webhooks. Idempotency keys, state transitions, safe retry logic and integration tests; no real funds, card data or payment provider credentials.

### ApiPulse — API performance lab
Measure and investigate slow local APIs using synthetic data. Query plans, indexes, N+1 detection, metrics, load testing, reproducible baseline and after-change reports.

## Sources and principles

- [Amigoscode Java roadmap](https://amigoscode.com/roadmaps/java)
- [Spring Boot guides](https://spring.io/guides)
- [PostgreSQL documentation](https://www.postgresql.org/docs/current/)
- [Testcontainers](https://java.testcontainers.org/)
- [Docker workshop](https://docs.docker.com/get-started/workshop/)

Prioritize fundamentals, reproducible evidence, secure development, and truthful descriptions of project work.
