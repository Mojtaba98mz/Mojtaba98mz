### Hi, I'm Mojtaba

Senior Java Backend Engineer with 9+ years building distributed, event-driven systems in **fintech** and
**high-traffic consumer platforms**. Based in the Netherlands.

I care most about the part of backend work where systems must never lose money, double-count it,
or go down during a traffic spike: idempotency, concurrency control, resilience and observability.

**Projects** — each one a production problem I have worked on, rebuilt as a small, tested repo

| Project | The problem it solves |
|---|---|
| [idempotent-payouts](https://github.com/Mojtaba98mz/idempotent-payouts) | Settling every payout exactly once under retries, Kafka redelivery, concurrent workers and crashes |
| [gold-trading-ledger](https://github.com/Mojtaba98mz/gold-trading-ledger) | Double-entry ledger for gold trading that never overdraws, with a transactional outbox to Kafka |
| [resilient-price-feed](https://github.com/Mojtaba98mz/resilient-price-feed) | Staying available when upstream price providers fail: timeouts, retries with jitter, circuit breakers, fallback |
| [exactly-once-scheduler](https://github.com/Mojtaba98mz/exactly-once-scheduler) | Scheduled jobs on many instances that never run twice and never get silently skipped |
| [kafka-tracing-demo](https://github.com/Mojtaba98mz/kafka-tracing-demo) | One trace across HTTP, async thread pools and Kafka between two services |

All of them run their integration tests against real PostgreSQL, Redis and Kafka with Testcontainers.

**Stack**

Java 17/21 · Spring Boot 3 · Spring Cloud · Apache Kafka · RabbitMQ · Redis · PostgreSQL · MySQL ·
Kubernetes · Docker · Resilience4j · Micrometer Tracing · Prometheus · Grafana

**Elsewhere**

[LinkedIn](https://www.linkedin.com/in/mojtaba-zamandi) — where I write about distributed systems and payment correctness.
