# Financial Data Aggregation & Regulatory Reporting Platform

A portfolio project demonstrating a cloud-native, event-driven backend for financial reporting workflows. It is inspired by common banking/reporting use cases and contains no employer code, data, credentials, or proprietary implementation details.

## What it demonstrates

- Java 21 and Spring Boot REST API design
- Layered architecture (API, service, domain, repository, messaging)
- PostgreSQL persistence with Spring Data JPA
- Kafka event publication and asynchronous event consumption
- Request validation and centralized API exception handling
- Health/metrics endpoints through Spring Boot Actuator
- Docker packaging and local dependency orchestration
- Maven build and GitHub Actions CI

## Architecture (current MVP)

```mermaid
flowchart LR
  Client[API Client] --> API[Report Management API]
  API --> DB[(PostgreSQL)]
  API -->|report.requested event| K[(Apache Kafka)]
  K --> Consumer[Report Event Consumer]
  Consumer -. future extension .-> Aggregation[Aggregation Worker]
  Aggregation -. future extension .-> DB
```

The current consumer logs the event as a clear extension point. The next implementation milestone is a separate aggregation worker that validates input data, computes report totals, persists report results, and emits `report.completed`.

## Run locally

Requirements: JDK 21, Maven 3.9+, Docker and Docker Compose.

```bash
docker compose up -d
mvn spring-boot:run
```

The API starts at `http://localhost:8080`. Health check: `GET /actuator/health`.

## API financials

Create a report request:

```bash
curl -X POST http://localhost:8080/api/v1/reports \
  -H 'Content-Type: application/json' \
  -d '{"reportType":"RISK_EXPOSURE"}'
```

Fetch a request using the returned UUID:

```bash
curl http://localhost:8080/api/v1/reports/{reportId}
```

A successful create returns HTTP `202 Accepted`; the service persists the request and publishes a keyed `report.requested` event to Kafka.

## Configuration

Environment variables can override local defaults:

| Variable | Default |
|---|---|
| `DB_URL` | `jdbc:postgresql://localhost:5432/reporting` |
| `DB_USERNAME` | `reporting` |
| `DB_PASSWORD` | `reporting` |
| `KAFKA_BOOTSTRAP_SERVERS` | `localhost:9092` |

Local credentials are for development only. Use a secret manager and managed identities in a deployed environment. Do not commit real secrets.

## Engineering decisions and production hardening

1. **Reliable database-to-Kafka publishing:** the sample publishes after saving in the service method for readability. For production, implement the transactional outbox pattern so a database commit cannot succeed while event publication is lost (or vice versa).
2. **Idempotency:** use the event ID/report ID as an idempotency key and enforce unique processing constraints.
3. **Retries and dead-letter topic:** configure bounded retries, exponential backoff and a dead-letter topic for poison messages.
4. **Schema evolution:** use versioned event contracts and a schema registry (Avro/Protobuf/JSON Schema).
5. **Security:** add OAuth2 resource-server JWT validation, role-based authorization, TLS and audit logging.
6. **Data correctness:** add domain validation, reconciliation rules, decimal-safe monetary calculations (`BigDecimal`) and immutable report snapshots.
7. **Observability:** add structured logs, correlation IDs, distributed tracing, Micrometer metrics and dashboards.
8. **Deployment:** add Helm charts, Kubernetes probes, resource requests/limits, autoscaling and GCP Secret Manager/Workload Identity integration.

## Suggested roadmap

- [ ] Add financial record ingestion API and validation rules
- [ ] Build aggregation worker and persist report line items
- [ ] Add report lifecycle transitions and `report.completed` event
- [ ] Implement transactional outbox and idempotent consumers
- [ ] Add integration tests using Testcontainers for PostgreSQL and Kafka
- [ ] Add JWT security and audit trail
- [ ] Add Angular dashboard for report status and results
- [ ] Add Helm deployment for GKE and GCP observability

## Disclaimer

This is an educational portfolio implementation using synthetic concepts and data. It is not affiliated with or representative of any former or current employer's internal systems.
