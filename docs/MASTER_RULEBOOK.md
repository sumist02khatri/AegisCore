# AEGISCORE MASTER RULEBOOK

**Project:** AEGISCORE  
**Description:** API Security & Threat Intelligence Platform  
**Backend:** Java + Spring Boot  
**Database:** PostgreSQL  
**Build Tool:** Maven  
**Architecture:** Modular Monolith

---

## 1. Project Objective

AEGISCORE is a Java-based API security and threat monitoring platform.

Its responsibilities include:

- User authentication and authorization.
- API request monitoring.
- Suspicious activity detection.
- Rule-based risk scoring.
- Security incident recording.
- IP-based rate limiting.
- Security monitoring and statistics.

The project must remain understandable, maintainable, secure and suitable for explaining in technical interviews.

## 2. Core Technology Stack

- Java 25
- Spring Boot
- Maven
- Spring Web
- Spring Data JPA
- Hibernate
- PostgreSQL
- Spring Security
- JWT
- BCrypt
- Redis
- JUnit 5
- Mockito
- Docker and Docker Compose
- SLF4J / Logback
- Flyway

Additional dependencies must have a clear technical purpose.

## 3. Architecture Rules

1. Follow a modular monolithic architecture.
2. Follow layered architecture.
3. Controllers must not contain business logic.
4. Services must handle business logic.
5. Repositories must handle database operations.
6. DTOs must be used for API input and output.
7. Entities must not be exposed directly through public APIs.
8. Centralize exception handling.
9. Keep responsibilities separated.
10. Avoid unnecessary abstraction.

## 4. Security Rules

1. Never store plain-text passwords.
2. Use BCrypt for password hashing.
3. Never expose passwords or password hashes in API responses.
4. Never commit secrets, passwords, JWT keys or `.env` files.
5. Validate all incoming API requests.
6. Enforce role-based authorization.
7. Never log JWTs, passwords or sensitive authentication headers.
8. Avoid storing sensitive request bodies.
9. Apply rate limiting.
10. Validate JWT signatures and expiration.

## 5. Development Rules

1. Develop one phase at a time.
2. Understand a concept before implementing it.
3. Write code in small, manageable chunks.
4. Explain unfamiliar annotations and important methods.
5. Run the application after meaningful changes.
6. Test functionality before moving forward.
7. Fix errors before introducing additional features.
8. Do not mark a phase complete until it has been executed and verified.
9. Keep the project documentation updated.
10. Avoid unnecessary features outside the agreed scope.

## 6. Code Quality Rules

- Use meaningful class, method and variable names.
- Follow Java naming conventions.
- Avoid duplicate code.
- Prefer constructor injection.
- Use appropriate access modifiers.
- Use enums for fixed categories and statuses.
- Use transactions where required.
- Use pagination for large result sets.
- Write unit and integration tests.
- Do not suppress errors without understanding them.

## 7. Git Rules

- Use `main` as the primary branch.
- Commit meaningful, working changes.
- Use descriptive commit messages.
- Never commit `.env`, build output or credentials.
- Keep `.env.example` updated with placeholder values.
- Do not force-push or rewrite shared history without a clear reason.

## 8. AI Collaboration Rules

Any AI assisting with AEGISCORE must:

1. Read this rulebook before making significant changes.
2. Read `../PROJECT_STATUS.md` and `../NEXT_TASK.md` before continuing existing work.
3. Respect the established architecture and technology choices.
4. Never assume code exists without checking.
5. Never invent test results or claim code was executed when it was not.
6. Explain the reason behind significant technical decisions.
7. Avoid rewriting working code unnecessarily.
8. Ask for relevant source files or error messages when context is missing.
9. Update relevant documentation after completed milestones.
10. Never introduce unrelated project features.

## 9. Scope Control

AEGISCORE is a security-focused backend project.

The following are outside the initial MVP:

- Microservices
- Kubernetes
- Kafka
- Machine learning-based threat detection
- Complex distributed systems
- Event sourcing
- CQRS

Optional enhancements may be considered after the MVP is complete.

## 10. Completion Standard

A feature is complete only when:

- Implementation is finished.
- Application builds successfully.
- Relevant functionality has been tested.
- Existing functionality has not been unintentionally broken.
- Documentation has been updated.
- Changes have been committed to Git.

---

**Golden Rule:** Understand first. Implement second. Test third. Document fourth. Commit fifth.