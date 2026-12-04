# Monolithic vs Microservices Architecture

> Study notes for revision, GitHub documentation, and technical
> interview preparation.

## 1. What is software architecture?

Software architecture describes how an application is organised: its
major components, how those components communicate, how data is managed,
and how the application is deployed and operated.

Two common architectural styles are **monolithic architecture** and
**microservices architecture**.

## 2. Monolithic architecture

A monolithic application is built and delivered as **one deployable
application**. Its major capabilities---such as user management, product
catalogue, shopping cart, and payment---are packaged together.

These capabilities may be organised into separate code modules, but they
are normally built, tested, and deployed as one unit.

### Simple example

Imagine an online shopping application. The user, catalogue, cart, and
payment features all run inside one application package and commonly
share one database.

### Architecture diagram

``` mermaid
flowchart TB
    U[Client / Browser] --> APP
    subgraph APP[One application - one deployment unit]
      USER[User Management]
      CAT[Product Catalogue]
      CART[Shopping Cart]
      PAY[Payment Module]
    end
    APP --> DB[(Shared Database)]
```

### Typical characteristics

-   One application codebase/package and one main deployment unit.
-   Features are often tightly coupled; a change in one area can affect
    another.
-   A release usually requires building, testing, and deploying the
    whole application.
-   Scaling commonly means adding capacity to the whole application,
    even if only one feature is under heavy load.
-   Teams need coordination around shared code, release timing, and
    dependencies.

### Challenges

-   As the application grows, the codebase can become large and complex.
-   Coordination across teams becomes harder when many people change the
    same application.
-   Modules may become tightly coupled, making independent changes
    difficult.
-   You may need to scale the entire application instead of scaling only
    the busy feature, which can increase infrastructure cost.
-   A module may depend on a particular version or implementation of
    another module.
-   Build, test, and release cycles can take longer as the application
    grows.

**Important:** A well-structured monolith can still have clear internal
modules and be maintainable. Monolithic does not automatically mean
poorly designed. The key distinction is that the application is
delivered as one deployment unit.

## 3. Microservices architecture

Microservices architecture structures an application as a collection of
**small, independently deployable services**. Each service owns a
specific business capability, such as user management, catalogue, cart,
or payment.

### How services are split

Services should generally be separated around **business capabilities**,
not simply by technical layers such as "database service", "UI service",
or "logging service". Each service should have a clear responsibility
and a well-defined contract.

### E-commerce example

-   **User Service:** registration, login, and customer profile.
-   **Catalogue Service:** products, categories, and product details.
-   **Cart Service:** items a customer intends to purchase.
-   **Order Service:** order creation and order status.
-   **Payment Service:** payment processing and payment status.

### Architecture diagram

``` mermaid
flowchart TB
    C[Client / Browser] --> G[API Gateway]
    G --> U[User Service]
    G --> P[Product Catalogue Service]
    G --> CART[Cart Service]
    G --> O[Order Service]
    G --> PAY[Payment Service]
    U --> UDB[(User Data)]
    P --> PDB[(Catalogue Data)]
    CART --> CDB[(Cart Data)]
    O --> ODB[(Order Data)]
    PAY --> PAYDB[(Payment Data)]
```

### Typical characteristics

-   Each service can be developed, tested, deployed, and scaled
    independently.
-   Services communicate through explicit contracts, commonly APIs or
    messaging.
-   A service may use a technology or programming language suited to its
    needs, although using many technologies adds operational complexity.
-   Services aim for loose coupling and high cohesion.
-   Each service should own its data; other services should access it
    through the service's interface rather than directly changing its
    database.

## 4. How microservices communicate

### A. Synchronous communication

The calling service sends a request and waits for a response. HTTP/REST
APIs are a common example.

**Example:** The Order Service calls the Payment Service through an HTTP
API and waits for the payment result.

**Considerations:** This is straightforward for request-response
interactions, but the caller depends on the downstream service being
available and responding in time.

``` mermaid
sequenceDiagram
    participant O as Order Service
    participant P as Payment Service
    O->>P: HTTP request: process payment
    P-->>O: HTTP response: payment result
```

### B. Asynchronous communication

The sender publishes a message or event and does not need to wait for
the receiver to finish processing it. A message broker such as
**RabbitMQ** or **Apache Kafka** can help services communicate
asynchronously.

**Example:** The Order Service publishes an `OrderCreated` event. An
email service or inventory service consumes it later.

**Considerations:** This can reduce direct runtime dependency, but
introduces eventual consistency, retries, duplicate-message handling,
and monitoring considerations.

``` mermaid
flowchart LR
    O[Order Service] -->|Publish event| B[Message Broker]
    B -->|Consume event| E[Email Service]
    B -->|Consume event| I[Inventory Service]
```

### C. API Gateway

An API Gateway provides a common entry point for client requests. It can
route requests to the appropriate service and may handle concerns such
as authentication, rate limiting, and request aggregation.

It should not become a place where all business logic is concentrated.

### D. Service mesh

A service mesh provides infrastructure-level capabilities for
service-to-service communication, such as traffic management, service
identity, encryption, retries, and observability.

It is not mandatory for every microservices system and does not replace
good service/API design.

**Remember:** An API Gateway generally manages incoming client traffic.
A service mesh generally manages service-to-service communication. They
solve different problems.

## 5. Challenges of microservices

-   **Distributed-system complexity:** network calls can fail, time out,
    or be delayed.
-   **More operational overhead:** many services require deployment
    automation, monitoring, logging, tracing, and alerting.
-   **Data consistency:** a business transaction may span multiple
    services; distributed transactions are harder than a single-database
    transaction.
-   **Service configuration and secrets:** each service needs controlled
    configuration across environments.
-   **Versioning and compatibility:** APIs and events must evolve
    without breaking consumers.
-   **Testing:** teams need contract tests and integration tests in
    addition to unit tests.
-   **Infrastructure cost:** independent services and supporting
    platform components may require more resources.

Microservices are not automatically faster, cheaper, or more scalable.
Their benefits appear when teams and systems genuinely need independent
ownership, release, and scaling---and when the organisation can operate
a distributed system.

## 6. Monorepo vs Polyrepo

These are **source-code repository strategies**, not application
architecture styles. A monolith can use multiple repositories, and
microservices can live in a monorepo or in separate repositories.

### Monorepo

Multiple services or components are stored in one Git repository.

**Potential advantages:** - Shared changes and coordinated refactoring
can be easier. - A single repository can make it easier to discover
related components. - CI pipelines can identify which components changed
and build/test only affected components where practical.

**Consideration:** The repository and CI pipelines need good structure
and change detection as the codebase grows.

### Polyrepo

Different services are stored in separate repositories.

**Potential advantages:** - Supports independent ownership and pipeline
configuration. - Teams can manage service code and release processes
separately.

**Considerations:** - Shared changes and cross-repository version
coordination may require more effort. - Common tooling and standards
need to be maintained across repositories.

### Comparison diagram

``` mermaid
flowchart TB
    subgraph M[Monorepo - one Git repository]
      MR[Git Repository]
      MR --> M1[User Service]
      MR --> M2[Cart Service]
      MR --> M3[Payment Service]
    end
    subgraph P[Polyrepo - multiple Git repositories]
      R1[User Repo]
      R2[Cart Repo]
      R3[Payment Repo]
    end
```

The handwritten note appears to refer to checking only changed
components and building/testing those components. The likely intent is
**change-based CI in a monorepo**. In practice, use path/change
detection to decide which components need validation; do not assume
every change requires every service to be rebuilt.

## 7. Kubernetes and configuration

Kubernetes can run containerised monolithic applications as well as
microservices. It helps schedule containers, restart unhealthy
workloads, scale replicas, and manage service discovery.

**Kubernetes does not automatically turn an application into
microservices.**

Configuration should be externalised from the application image where
appropriate, separated by environment, and managed securely. Secrets
should not be committed to Git in plain text.

Microservices also need consistent health checks, resource
requests/limits, logs, metrics, and traces.

## 8. Side-by-side comparison

  -----------------------------------------------------------------------
  Area                    Monolithic              Microservices
  ----------------------- ----------------------- -----------------------
  Deployment              One main deployable     Services deployed
                          unit                    independently

  Scaling                 Often scale the whole   Scale selected services
                          application             

  Coupling                Can become tightly      Designed for loose
                          coupled                 coupling

  Communication           Mostly in-process calls Network APIs and/or
                                                  messages

  Data                    Often shared database   Service-owned data is
                                                  preferred

  Operations              Simpler to start and    More monitoring and
                          operate                 platform overhead

  Changes                 Release may involve     A service can be
                          whole app               released independently

  Best fit                Small/medium systems,   Complex domains,
                          simpler teams           independent teams and
                                                  scaling needs
  -----------------------------------------------------------------------

## 9. When should you choose each?

### Consider a monolith when

-   The product is new and requirements are still changing.
-   The team is small and needs a simple development and deployment
    model.
-   The domain is not yet complex enough to justify service boundaries.
-   Operational maturity for distributed systems is limited.

### Consider microservices when

-   Different business capabilities need independent release cycles.
-   Parts of the system have significantly different scaling
    requirements.
-   Teams can own services end-to-end, including production support.
-   The organisation has the automation, observability, security, and
    platform capability to operate them.

A practical path is often to begin with a **modular monolith**, keep
boundaries clean, and split services only when there is a clear business
or technical reason.

## 10. Quick revision / interview questions

### What is a monolith?

An application packaged and deployed as one unit, even if it contains
multiple internal modules.

### What is a microservice?

A small, independently deployable service focused on a specific business
capability.

### Can a monolith scale?

Yes. It can scale vertically or horizontally, but scaling one feature
independently is usually harder.

### Does microservices mean one database per service?

A common design principle is that each service owns its data. This may
be implemented with separate databases or logically isolated data
stores.

### REST vs messaging?

REST is commonly synchronous request-response; messaging supports
asynchronous communication through a broker.

### Is Kubernetes required for microservices?

No. Kubernetes is one platform for running workloads; microservices can
run on other platforms too.

### Monorepo vs microservices?

Different concepts: monorepo is repository organisation; microservices
is runtime/application architecture.

## 11. Suggested 3--5 minute explanation script

"Think of an online shopping application. In a monolithic architecture,
login, product catalogue, cart, orders, and payments are part of one
application. They may be separate modules in the code, but the
application is built and deployed as one unit.

This is simple to start with, but as the system grows, teams can become
dependent on each other. A small change may require the whole
application to be tested and deployed, and we may need to scale the
whole application even when only one feature is busy.

In microservices architecture, we split the system around business
capabilities. User, catalogue, cart, order, and payment become separate
services. Each service can be developed and deployed independently and
can scale based on its own load.

Services communicate through APIs or asynchronous messages. This gives
teams more independence, but it also introduces network failures, data
consistency challenges, monitoring needs, and deployment complexity.

We should also distinguish architecture from repository strategy. A
monorepo means multiple components are stored in one repository;
polyrepo means separate repositories. Neither one defines whether the
application is a monolith or microservices.

Kubernetes can run either architecture. The right choice depends on
business needs, team structure, scaling requirements, and operational
maturity. A modular monolith is often a sensible starting point."

## 12. Clarifications and additions to the original handwritten notes

The following points preserve the topics in the handwritten notes and
make the wording more precise:

1.  **"One codebase" vs "one deployment":** The key monolithic
    characteristic is one main deployable unit. A monolith can
    technically use more than one repository.
2.  **Internal modules:** Monolith modules can be logically separate
    even though they are deployed together.
3.  **Service boundaries:** Microservices should be split around
    business capabilities, not arbitrary technical layers.
4.  **API Gateway vs service mesh:** They have different
    responsibilities; a gateway is commonly an entry point for client
    traffic, while a mesh supports service-to-service communication.
5.  **Message brokers:** RabbitMQ and Kafka are examples of messaging
    platforms, but they have different characteristics and are not
    interchangeable in every design.
6.  **Distributed-system concerns:** Retries, timeouts, eventual
    consistency, observability, and API compatibility are important
    microservices considerations.
7.  **Kubernetes and repository strategy:** Kubernetes, monorepo, and
    polyrepo are not definitions of microservices.

------------------------------------------------------------------------

## Suggested GitHub repository structure

``` text
system-design-learning/
├── 01-monolithic-vs-microservices/
│   ├── README.md
│   └── presentation/
│       └── architecture.pptx
├── 02-api-gateway/
├── 03-load-balancing/
├── 04-docker/
└── 05-kubernetes/
```

GitHub automatically renders Mermaid diagrams in Markdown files in
supported views, so the diagrams above can be viewed directly in your
`README.md`.

## Source and scope

These notes are based on the two-page handwritten notes supplied for
this topic. Explanatory clarifications and additional revision points
are included to make the material easier to study and technically
precise.
