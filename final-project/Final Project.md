# Final Project - Application Development and Operationalization

## 1. Objective

Design and implement a small distributed application using Java and Spring Boot.

The project theme is open. The system may represent a store, booking platform, learning platform, equipment-loan service, event system, delivery application, health-related service, or another domain proposed by the students.

The chosen idea must be large enough to demonstrate the subjects covered in Modules 01 to 07, but small enough to remain understandable and executable as one coherent project.

---

## 2. Minimum project scope

The project must contain:

- At least **two independently runnable Spring Boot services**.
- Between **three and five main business use cases**.
- At least **two types of user or access level**.
- Persistent data managed through a relational database.
- A documented REST API.
- A repeatable local execution environment using containers.
- An automated CI pipeline.

A graphical frontend is optional. The complete system may be demonstrated using HTTP requests, Postman, Bruno, Insomnia, or `curl`.

---

## 3. Required application of the modules

Students must apply and identify at least one meaningful concept from every module. The concept must solve a real problem in the chosen system and must not be added only to satisfy the requirement.

| Module | Required evidence in the project |
|---|---|
| **01 - Java Programming Foundations** | Use a clear Java domain model. Apply object-oriented design, collections, exceptions, and at least one suitable language feature such as records, enums, interfaces, generics, lambdas, or streams. |
| **02 - Spring Boot Foundations and Core** | Build REST operations using Spring Boot. Use dependency injection, external configuration, request validation, and consistent error handling. Responsibilities must be separated between controllers, services, and repositories or adapters. |
| **03 - Database Modelling, JPA, and Hibernate** | Provide an ER diagram and relational model. Use migrations, JPA entities, repositories, transactions, and at least one meaningful relationship between entities. Database constraints must protect important rules where appropriate. |
| **04 - Testing Spring Boot Applications** | Include focused automated tests using JUnit and AssertJ. Use Mockito when a collaborator needs to be isolated. Include at least one Spring context test that verifies the application object graph. |
| **05 - Spring Security and Application Security** | Implement authentication and authorization. Protect operations according to at least two roles or access levels. Passwords must be encoded, secrets must not be committed to the repository, and protected operations must reject unauthorized access correctly. |
| **06 - Microservices Patterns** | Apply at least one pattern from the microservices.io pattern language. Examples include API Gateway, Database per Service, Saga, API Composition, Messaging, Circuit Breaker, Service Discovery, or Distributed Tracing. The selected pattern must be visible in the architecture and briefly justified. |
| **07 - Containerization, CI/CD, and Deployment** | Provide a Dockerfile for every deployable application, a Docker Compose file for local execution, and a CI workflow that builds and tests the project. The repository must explain how the system is packaged, configured, started, and stopped. |

---

## 4. Architectural boundaries

The following boundaries apply to every project:

- Each service must have a clear responsibility.
- A service must not access another service's database tables directly.
- Communication between services must occur through an explicit API or messaging mechanism.
- Business rules must not be implemented only in controllers.
- Persistence entities must not be exposed automatically as the complete public API contract.
- Configuration that changes between environments must remain outside the compiled application.
- Secrets, real passwords, and private tokens must not be stored in the repository.
- The project must run locally without requiring a paid cloud service.
- Kubernetes is not required.

Students should avoid adding unnecessary services, frameworks, or patterns. A small system with well-justified decisions is preferable to a large system that is incomplete or difficult to explain.

---

## 5. Suggested project themes

Possible themes include, but are not limited to:

- Online store or marketplace
- Workshop or event registration
- Equipment-loan management
- Restaurant ordering
- Appointment booking
- Course or training management
- Library or media lending
- Delivery tracking
- Subscription management
- Help-desk or support-ticket system

Students may propose another theme provided that it supports the required technical evidence.

---

## 6. Required deliverables

The final submission must contain:

1. **Source-code repository** for all services.
2. **README** containing:
   - Project purpose and domain.
   - Main use cases.
   - Requirements for running the system.
   - Build and execution instructions.
   - Example API requests.
3. **Architecture diagram** showing services, databases, clients, and communication paths.
4. **ER diagram** for the persistent model.
5. **API documentation**, using OpenAPI or a clear Markdown description.
6. **Database migrations**.
7. **Automated tests** and instructions for running them.
8. **Security description** identifying users, roles, and protected operations.
9. **Microservices pattern note** explaining:
   - The selected pattern.
   - The problem it solves in this project.
   - Where it appears in the implementation.
   - Its main consequence or trade-off.
10. **Dockerfiles and Docker Compose configuration**.
11. **CI workflow definition**.
12. A short **technical-decisions document** describing the most important design choices and known limitations.

---

## 7. Demonstration expectations

During the final demonstration, students must be able to:

- Start the complete system using the documented procedure.
- Execute the main business use cases.
- Demonstrate a successful authenticated operation.
- Demonstrate at least one rejected or invalid operation.
- Show persisted information and an entity relationship.
- Run the automated tests.
- Identify the selected microservices pattern in the running architecture.
- Show the containerized environment and CI workflow.
- Explain one important trade-off or limitation in the current solution.

---

## 8. Scope guidance

A suitable project normally contains:

- Two or three services.
- Three to five central use cases.
- A small number of well-defined entities.
- One clearly justified microservices pattern.
- Enough automated tests to protect important rules.
- A working end-to-end execution path.

Features such as a complex frontend, mobile application, cloud deployment, Kubernetes, advanced analytics, machine learning, or multiple message brokers are optional and should only be added after the required project is complete.

The priority is a coherent, secure, testable, persistent, and reproducibly deployable system whose technical decisions can be explained.
