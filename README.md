<p align="center">
  <img src="assets/profile-banner.svg" alt="Bhaskar Kumar Das — Senior Backend Engineer — Java, Spring Boot, Kafka, AWS and Azure" width="100%" />
</p>

<p align="center">
  <a href="mailto:backend.connect47@gmail.com">Email</a> &nbsp; · &nbsp;
  <a href="https://www.linkedin.com/in/bhaskar-kumar-das-64019a168">LinkedIn</a> &nbsp; · &nbsp;
  <a href="https://github.com/BKD471/EventDrivenEcommerceMicroServices">Featured repository</a>
</p>

I'm **Bhaskar**, a backend engineer at **Accenture**, previously at **TCS**, based in Kolkata, India. I build Java and Spring Boot services and work on payment integrations, event-driven systems, batch processing and cloud modernization.

## Featured project

### [Event-Driven E-Commerce Microservices](https://github.com/BKD471/EventDrivenEcommerceMicroServices)

**Personal project · Active development**

An e-commerce backend with customer, product, order, payment and notification services, built using Java, Spring Boot, Spring Cloud and Kafka. **HTTP coordinates the order Saga; Kafka carries asynchronous notifications.**

- Coordinate orders, inventory reservations and payments through a **Saga with compensating actions**.
- Publish payment events through a **transactional outbox**, with idempotent payment operations and Kafka notifications.
- Run **restartable Spring Batch jobs** for saga recovery, reconciliation, reporting and catalog import/export.
- Handle Kafka retries and dead letters, with **S3-backed failure storage** and **Redis caching**.
- Add service metrics and logs with **Prometheus, Grafana and Loki**, and unit and integration tests with **JUnit and Mockito**.
- Package **seven services for Kubernetes with independent Helm releases**, including configuration for each service, SQL migration hooks and report CronJobs.
- Use **GitHub Actions** to check executable service packaging and validate Helm charts across **dev, test and production**.

**Explore the code:** [Saga recovery jobs](https://github.com/BKD471/EventDrivenEcommerceMicroServices/blob/master/order/src/main/java/com/forsaken/ecommerce/order/batch/SagaRecoveryBatchConfig.java) · [Payment outbox publisher](https://github.com/BKD471/EventDrivenEcommerceMicroServices/blob/master/payment/src/main/java/com/forsaken/ecommerce/payment/service/PaymentOutboxPublisher.java) · [Catalog batch jobs](https://github.com/BKD471/EventDrivenEcommerceMicroServices/blob/master/product/src/main/java/com/forsaken/ecommerce/product/batch/CatalogBatchConfig.java)

**Deployment evidence:** [Helm deployment guide](https://github.com/BKD471/EventDrivenEcommerceMicroServices/blob/master/docs/kubernetes.md) · [Validation results](https://github.com/BKD471/EventDrivenEcommerceMicroServices/blob/master/docs/helm-validation.md) · [Argo CD examples](https://github.com/BKD471/EventDrivenEcommerceMicroServices/blob/master/docs/helm-gitops.md)

### Engineering decisions you can inspect

| Problem | Approach in the implementation | Evidence |
| --- | --- | --- |
| Payment commits while event publication fails | Save payment state and its outbox event in one transaction; retry publication and quarantine invalid payloads | [Outbox code](https://github.com/BKD471/EventDrivenEcommerceMicroServices/blob/master/payment/src/main/java/com/forsaken/ecommerce/payment/service/PaymentOutboxPublisher.java) · [Failure tests](https://github.com/BKD471/EventDrivenEcommerceMicroServices/blob/master/payment/src/test/java/com/forsaken/ecommerce/payment/service/PaymentOutboxPublisherTest.java) |
| Confirmation times out or a recovery worker loses its claim | Use a forward recovery phase and guard Saga state transitions with persisted claims | [Saga code](https://github.com/BKD471/EventDrivenEcommerceMicroServices/blob/master/order/src/main/java/com/forsaken/ecommerce/order/order/service/OrderServiceImpl.java) · [Recovery tests](https://github.com/BKD471/EventDrivenEcommerceMicroServices/blob/master/order/src/test/java/com/forsaken/ecommerce/order/order/service/OrderServiceImplTest.java) |
| Reconciliation cannot reach another service | Retry or skip the lookup; do not report an unavailable dependency as a missing business record | [Reconciliation code](https://github.com/BKD471/EventDrivenEcommerceMicroServices/blob/master/order/src/main/java/com/forsaken/ecommerce/order/order/service/OrderReconciliationService.java) · [Rule tests](https://github.com/BKD471/EventDrivenEcommerceMicroServices/blob/master/order/src/test/java/com/forsaken/ecommerce/order/order/service/OrderReconciliationServiceTest.java) |
| Upgrading one service affects unrelated deployments | Give each service its own Helm release; a local kind test verified that upgrading and rolling back Order left the other six releases unchanged | [Order chart](https://github.com/BKD471/EventDrivenEcommerceMicroServices/tree/master/order/helm/order-service) · [Release validation](https://github.com/BKD471/EventDrivenEcommerceMicroServices/blob/master/docs/helm-validation.md#current-service-release-split) |

**[Read the engineering case study →](https://github.com/BKD471/EventDrivenEcommerceMicroServices/blob/master/docs/engineering-case-study.md)** — architecture, consistency boundaries, trade-offs and existing test scenarios.

**Next milestones:** Published CI test reports, cloud deployment, broader failure exercises and measured latency/recovery behavior.

## Professional Work

### OP Online Payments — Vendor API Solution (VAPI)

**Accenture · Corporate banking · Backend modernization**  
**Employment: June 2024 – Present**

I contribute to payment-system integrations for **OP Banking, Finland**, and the migration of backend workloads from AWS to Azure. My work spans application compatibility, storage integration, scheduled processing, testing and deployment preparation:

- **Java 21 and Spring Boot 4 modernization**, dependency updates and compatibility changes.
- **S3-to-Azure Blob Storage migration** as part of the wider cloud migration.
- API client generation with **OpenAPI Generator and Mustache templates**, plus mocks and integration/migration testing.
- Separate **Spring Batch billing and database-cleanup jobs for Kubernetes CronJobs**, with behavior-preserving tests, explicit failure reporting and documented rerun limits.
- Banking-calendar integration with **bounded HTTP timeouts, failure-path tests and API-key log protection**.
- **AKS deployment preparation** using Kubernetes, Helm and Azure Key Vault, alongside API authentication, callback signing and certificate configuration.

#### Architecture overview

![OP Online Payments target Azure architecture: separate web and merchant access paths, SMN frontend and business services, Kubernetes CronJobs, PostgreSQL, Redis, Blob Storage, and banking integrations](assets/op-online-payments-architecture.svg)

<sub>Conceptual target architecture for the AWS-to-Azure migration. Related components are grouped; the overview distinguishes application services, scheduled jobs and external dependencies.</sub>

**[Explore the OP Online Payments work overview →](docs/op-online-payments-professional-work.md)** — architecture, modernization work, batch behavior, testing and execution semantics.

### Sainsbury's — Purchase Order Management & Direct-to-Store Integration

**Tata Consultancy Services (TCS) · Systems Engineer · Retail and supply chain**  
**Employment: April 2021 – June 2024**

I worked on Java backend services for Sainsbury's retail systems. The project architecture connected order-plan ingestion with purchase-order validation, enrichment, execution, receipt tracking and end-of-day closure. My contribution areas included:

- Developing **Java and Spring Boot services** for retail workflows spanning orders, inventory, payments and notifications.
- Implementing **Kafka messaging across six services** with **Amazon MSK, Avro and Schema Registry**.
- Containerizing and deploying backend services using **Docker and Amazon ECS Fargate**.
- Building **AWS Lambda workflows** integrated with **Amazon Aurora, DynamoDB and S3**.
- Adding **CloudWatch monitoring and AWS X-Ray tracing**, and contributing to deployment and API performance improvements.

#### Architecture overview

![Sainsbury's purchase-order management: Kafka and S3 inputs, capture and preparation, purchase-order lifecycle, outbound integration and receipt feedback](assets/sainsburys-pom-architecture.svg)

<sub>Simplified view of the wider project architecture, with related components grouped for readability.</sub>

**[Explore the Sainsbury's work overview →](docs/sainsburys-professional-work.md)** — project context, contributions, processing flow and technology roles.

<sub>This section is a high-level overview of my professional contributions.</sub>

## Core tools

| Area | Technologies |
| --- | --- |
| Backend | Java · Spring Boot · Spring Cloud · Spring Data JPA · REST APIs |
| Messaging and reliability | Apache Kafka · Avro · Schema Registry · Saga · Transactional Outbox · Resilience4j |
| Batch and data | Spring Batch · PostgreSQL · Redis · DynamoDB |
| Cloud and delivery | AWS · Azure · Amazon S3 · Azure Blob Storage · Docker · Kubernetes · AKS · Helm |
| Testing and observability | JUnit · Mockito · Prometheus · Grafana · Loki · CloudWatch |

## Credentials

- **Confluent Certified Developer for Apache Kafka (CCDAK)** — December 2024
- **AWS Knowledge: Serverless** badge — March 2025
- **Reinvention with Agentic AI** badge, Accenture — December 2025


