# financial-data-aggregation-platform - Financial Data Aggregation & Regulatory Reporting Platform

A cloud-native, event-driven financial data aggregation and regulatory reporting platform built using **Java 21, Spring Boot, Apache Kafka, PostgreSQL, and Docker**.

The project demonstrates how distributed microservices can ingest financial data, validate and consolidate records, process reporting requests asynchronously, and notify users when reports are successfully generated.

Designed around enterprise banking and financial services use cases, the platform focuses on scalability, reliability, maintainability, and data consistency.

## Business Problem

Financial institutions process large volumes of financial data originating from multiple upstream systems. Consolidating this information into accurate and consistent reports is challenging due to:

- Multiple data sources and inconsistent data formats.
- Large-volume data ingestion and processing requirements.
- Dependencies between distributed services.
- Failures during asynchronous processing.
- Duplicate event consumption and data consistency challenges.
- The need for reliable reporting and timely user notifications.

This project addresses these challenges through a microservices-based, event-driven architecture.

## Key Features

- **Microservices Architecture:** Independently deployable services with clearly defined responsibilities.
- **Financial Data Ingestion:** REST APIs to receive financial data from upstream systems.
- **Data Validation:** Validation of incoming financial records before processing.
- **Data Aggregation:** Consolidation of financial records into reporting datasets.
- **Asynchronous Communication:** Kafka-based communication between microservices.
- **Report Management:** Create, track and retrieve report generation requests.
- **Notification Service:** Event-driven notifications when report processing completes.
- **Database Persistence:** PostgreSQL integration using Spring Data JPA.
- **Containerization:** Docker-based application packaging.
- **Automated Testing:** JUnit 5 and Mockito-based unit testing.
- **CI Pipeline:** Automated build and test execution using GitHub Actions.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Java 21 |
| Backend Framework | Spring Boot |
| Microservices | Spring Cloud |
| Messaging | Apache Kafka |
| Database | PostgreSQL |
| ORM | Spring Data JPA / Hibernate |
| API | REST |
| Build Tool | Maven |
| Testing | JUnit 5, Mockito |
| Containerization | Docker, Docker Compose |
| CI/CD | GitHub Actions |
| Version Control | Git, GitHub |

## High-Level Architecture

```mermaid
flowchart TD
    A[Client / Upstream Systems] --> B[Report Management Service]
    A --> C[Data Ingestion Service]
    B --> D[(PostgreSQL)]
    C --> E[Data Validation]
    E --> F[Kafka]
    F --> G[Aggregation Service]
    G --> D
    G --> H[Report Completion Event]
    H --> I[Kafka]
    I --> J[Notification Service]
    J --> K[Email Notification]
```

### Microservices Responsibilities

**1. Report Management Service**
- Exposes REST APIs for creating report requests.
- Maintains report lifecycle and processing status.
- Provides APIs to retrieve report details.

**2. Data Ingestion Service**
- Accepts financial data through REST endpoints.
- Validates incoming records.
- Publishes data ingestion events to Kafka.

**3. Aggregation Service**
- Consumes financial data events.
- Processes and consolidates financial records.
- Persists aggregated reporting data.
- Publishes report completion events.

**4. Notification Service**
- Consumes report completion events.
- Triggers notifications to relevant users.
- Handles asynchronous notification processing.

## Event-Driven Communication

Apache Kafka is used to decouple microservices and support asynchronous communication.

Example workflow:

1. A client submits financial data.
2. The ingestion service validates the request.
3. A financial data event is published to Kafka.
4. The aggregation service consumes the event.
5. Financial records are consolidated and persisted.
6. A report completion event is published.
7. The notification service consumes the completion event.
8. The user receives a notification.

This architecture reduces direct service-to-service dependencies and allows individual services to scale independently.

## API Design

Example REST endpoints:

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/reports` | Create a report request |
| GET | `/api/reports/{id}` | Retrieve report details |
| GET | `/api/reports` | Retrieve report requests |
| POST | `/api/financial-data` | Submit financial data |
| GET | `/api/reports/{id}/status` | Retrieve processing status |

## Database Design

The platform uses PostgreSQL for persistent storage.

Core entities:

- **Report:** Stores report request information and processing status.
- **FinancialRecord:** Stores incoming financial data.
- **AggregatedReport:** Stores consolidated reporting results.
- **ProcessingStatus:** Tracks processing lifecycle and outcomes.

## Running the Application

### Prerequisites

- Java 21
- Maven 3.9+
- Docker Desktop
- Git

### Clone the Repository

```bash
git clone https://github.com/<your-username>/financial-data-aggregation-platform.git

cd financial-data-aggregation-platform
```

### Build the Application

```bash
mvn clean install
```

### Run Using Docker Compose

```bash
docker compose up --build
```

### Run Tests

```bash
mvn test
```

## Engineering Considerations

The architecture is designed with the following production concerns in mind:

- **Scalability:** Independent scaling of services based on processing demand.
- **Reliability:** Retry strategies and failure handling for asynchronous processing.
- **Data Consistency:** Transaction management and reliable event publishing.
- **Idempotency:** Protection against duplicate event processing.
- **Observability:** Centralized logging, health checks and monitoring.
- **Security:** Authentication and authorization for financial APIs.

These are architectural considerations and potential extensions where not yet implemented.

## Future Enhancements

- Implement Transactional Outbox Pattern for reliable event publishing.
- Introduce Kafka retry topics and Dead Letter Queues.
- Implement idempotent Kafka consumers.
- Integrate Spring Security with JWT authentication.
- Add distributed tracing using OpenTelemetry.
- Deploy microservices on Google Kubernetes Engine (GKE).
- Introduce Helm charts for Kubernetes deployments.
- Implement integration testing using Testcontainers.
- Develop an Angular dashboard for report tracking and visualization.
- Add performance testing using JMeter or Gatling.

## Learning Outcomes

This project demonstrates practical understanding of:

- Enterprise Java application development.
- Distributed systems and microservices architecture.
- Event-driven architecture using Apache Kafka.
- Financial data processing and aggregation.
- REST API design and database integration.
- Containerization and cloud-native deployment.
- Testing strategies and CI automation.
- Production-readiness considerations for distributed applications.

---

**Author:** Surabhi Dhage

**Role:** Senior Java Backend Developer | Technical Lead

**Domain:** Banking & Financial Services

**Technologies:** Java 21 | Spring Boot | Kafka | PostgreSQL | Docker | GCP
