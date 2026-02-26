# Software Engineering Confidence Roadmap (Hands-on & Mindset Driven)

A mentor-led, confidence-building journey to become a strong, well-rounded software engineer. This roadmap emphasizes understanding the “why” before the “how,” incremental progress, real-world practices, documentation, and reflective mindset growth. The focus is on a simple API (CRUD) for Cars, but the learning is transferable to real-world software engineering.

---

## 🎯 Core Goal

- Build confidence through incremental, practical projects
- Ground learning in fundamentals (no shortcuts)
- Embrace real-world engineering practices (documentation, reviews, CI/CD, etc.)
- Document, reflect, and cultivate a growth mindset
- Grow confidence through repetition and deliberate practice, not speed

---

## 🧠 Guiding Philosophy

- Confidence comes from preparation and repetition
- Start with small projects that evolve over time
- Connect every concept to real practice
- Documentation is part of the learning process
- There is no single “right” way — explore trade-offs and contexts

---

## 📂 Organization Rules

- Use Notion as the main learning journal
- The Notion workspace tells the story of the evolving system and your growth

### 📁 Notion Structure

- Create a main Notion page with the name of your project (e.g., “Cars API Confidence Roadmap”)
  - This page represents the single evolving system
- Create one subpage for each milestone
  - Each milestone subpage documents the evolution of the project at that stage

### 📄 Milestone Subpage Requirements

Each milestone subpage must include:

- What was built
- How it was built
- Questions and unknowns
- Errors and how they were solved
- Personal reflections
- What was learned
- What should not be repeated

### 🧭 Documentation Guidelines

- Use Table of Contents inside each milestone page
- Encourage diagrams and mental models (Whimsical or similar)

---

## 🧠 Why This Principle Matters

This structure ensures that:

- The project tells a story over time
- You can clearly see how decisions evolved
- Early mistakes become learning artifacts
- The Notion workspace becomes a living portfolio, not random notes

> Software is not built in milestones — it grows through them.

---

## 🧩 Issue Categories

- **[TECH]** — Technical implementation  
- **[ME]** Mindset Evolution — Reflection and reasoning  
- **[HO]** Hands-On — Small practical challenges / POCs  

---

## Branch Naming Convention

- Use the format: `milestone-{milestone_number}-{short_description}-username-feature_short_description`  
  - Example: `milestone-1-start-up-johndoe-add-swagger`

---

## 🛣️ Roadmap Sequence (Must Follow This Order)

The project context is a simple Cars CRUD API. The learning journey runs through a series of milestones that emphasize fundamentals, architecture, testing, deployment, and infrastructure. Where applicable, you’ll implement practical demos (e.g., Docker) as hands-on challenges.

---

## Project context - API Domain

- Simple API for CRUD operations on Cars
- Emphasis on engineering practices, not project complexity
- Domain-driven learning: clarity of boundaries, responsibilities, and evolution

---

## Milestone 0 — Git and GitHub Fundamentals

### Goals
- Understand what Git is and why it exists
- Learn how developers collaborated before Git
- Use GitHub as a collaboration platform

### Tasks
- Create a GitHub repository
- Add the mentor as a collaborator
- Commit and push code regularly
- Block commits to main without PRs; PRs must be reviewed and approved before merging
- Use branches for features and fixes

### Concepts
- What is Git and why version control matters
- What problems version control solves
- What a commit is and why commits matter
- How software was managed before Git

### [ME] Issues
- Why version control is non-negotiable
- Why commit history is documentation

---

## Milestone 0.1 — Programming Languages & Execution Model Fundamentals

### Goal
- Understand how programming languages are executed, how code becomes runnable, and what role the runtime plays

### Topics to Explore
- Interpreted vs compiled languages
- Hybrid execution models
- How the .NET compilation pipeline works (if using .NET)
- Compile-time vs runtime
- Just-In-Time (JIT) compilation

### Concepts to Understand
- Source code vs machine code
- Intermediate Language (IL) (if using .NET)
- Assemblies (.dll, .exe)
- CLR and runtime concepts
- JIT trade-offs

### [ME] Issues
- How execution models influence debugging and performance reasoning
- Which parts of language execution feel “magical”

### [HO] Challenges
- Draw a diagram of the execution flow for your chosen stack
- Explain JIT to someone with a non-backend background

---

## Milestone 1 — Start Up (Cars API: Single Layer)

### Goal
- Create a simple Cars API with in-memory storage
- Single-layer focus for startup and configuration
- No tests yet; no database
- Introduce Swagger for API exploration

### Tasks
- Initialize a simple .NET API (or your chosen stack) with a Cars resource
- Use in-memory list to store cars
- Add Swagger UI
- Document unanswered questions at the end

### Questions to Explore
- What is a Web API project?
- What are the project types in .NET and why are they used? (Console app, class library, Web API)

### [HO] Hands-On
- Implement Create, Read, Update, Delete operations for Car
- Wire up basic routing and controllers
- Expose a basic Swagger page

### [ME] Issues
- Why “just working code” isn’t enough for long-term maintenance
- How simple startup choices affect future scalability

---

## Milestone 1.1 — REST API Best Practices

### Goal
- Align API with RESTful principles
- Consistent API responses
- Use ActionResult / ActionResult<T>
- Correct HTTP status codes
- Swagger configuration

### [HO] Hands-On
- Implement RESTful routes and response shapes
- Improve error handling and status codes

### [ME] Issues
- Why REST principles matter for maintainability and interoperability

---

## Milestone 1.2 — Architecture of the API

### Goal
- Understand why software architecture exists
- Introduce clear architectural boundaries
- Move business logic out of controllers
- Dependency injection

### Challenge
- Refactor Cars API to add Domain layer and service boundaries

### Concepts to Understand
- Layered architecture benefits and trade-offs
- Dependency injection and DI types

### [ME] Issues
- Why clean architecture speeds teams up
- When simplicity beats abstraction

---

## Milestone 1.3 — Validation

### Goal
- Understand why validation exists and where it should live
- Validation as protection of the system, not just data checks

### Challenge
- Reflect on current validation approach and explore alternatives (Data Annotations, Domain validation, etc.)

### Validation Strategies to Explore
- Data annotations
- Domain-level validation
- Database constraints
- Frontend validation
- External validation services
- Throwing exceptions

### Key Insight
- There is no single correct validation strategy; understand trade-offs

### [ME] Issues
- Pros and cons of each strategy
- Where validation should occur (application layer vs domain)

---

## Milestone 2 — Automated Tests

### Goal
- Learn testing lifecycle
- Introduce Application layer testing
- NUnit + FluentAssertions (or equivalents)
- Arrange / Act / Assert
- Tests describe business rules, not implementation

### [ME] Issues
- Why unit tests matter
- Test Pyramid vs Test Trophy vs Test Honeycomb
- TDD pros and cons
- Test coverage myths
- Alternative .NET testing frameworks

---

## Milestone 2.1 — HTTP and DNS

### Goal
- Deep understanding of HTTP
- DNS resolution flow
- Statelessness and performance implications
- What happens when an API is called

### [ME] Issues
- HTTP status codes, DNS reliability, and networking vs application bugs

---

## Milestone 3 — Continuous Integration

### Goal
- CI concepts and team culture
- GitHub Actions (or equivalent) pipeline
- Build → Tests
- Block merge on failure

### [ME] Issues
- CI as culture, not tooling
- Responsibility when pipelines fail
- CI vs CD

---

## Milestone 4 — Docker

### Goal
- Containers vs VMs
- Docker fundamentals
- Dockerfiles and Docker Compose

### [ME] Issues
- Docker’s role and limitations
- Alternatives to Docker

---

## [HO] Hands-On — Dockerflix (Optional Demo)

- Build a full-stack app (frontend + backend) to illustrate containerized services
- Dockerfiles for frontend and backend
- Docker Compose to run both
- Frontend consumes backend API
- Push images to Docker Hub
- Validate running system via Docker

---

## Milestone 5 — Local Database

### Goal
- Introduce a real database
- Run via Docker Compose
- Configure connection strings
- Persist and retrieve data
- Reproduce full system with a single command

---

## Milestone 6 — Migrations

### Goal
- Understand schema evolution
- Apply migrations locally
- Version database changes
- Understand rollback strategies and risks

---

## Milestone 7 — Publishing the API to a Public URL

### Goal
- Deploy API publicly
- Environment-specific settings
- Secrets management
- Validate external access
- Public vs private services

---

## Milestone 8 — Continuous Delivery (CD)

### Goal
- Extend CI into CD
- Automate deployments
- Deploy only after validation
- Release strategies and risk management
- Keep system deployable at all times

---

## Milestone 9 — Infrastructure as Code (IaC)

### Goal
- Manage infrastructure via code
- Drift detection
- Declarative tools (e.g., Terraform)
- Version and review infrastructure changes
- Integrate IaC with CI/CD

---

## ✅ Expected Output

Generate:

- Milestones with clear descriptions
- Issues per milestone
- [ME] reflection questions
- [HO] hands-on challenges
- Clear learning goals per step
- A motivating, mentor-style tone

---

## 🧭 Notion Page Templates and Examples

Each milestone page should include:

- Table of Contents
- What was built
- How it was built
- Questions and unknowns
- Errors and how they were solved
- Personal reflections
- What was learned
- What should not be repeated
- Diagrams or mental models (Whimsical or equivalent)

### TECH Issue Template (Example)

- Goal
- Challenge
- Requirements
- Expected Behavior
- Key Principles

### ME Issue Template (Example)

- Questions to Answer (1–5)
- Personal reflections
- Diagrams or links
- Pros/cons

### HO Issue Template (Example)

- What to build
- How to verify locally
- Edge cases to consider

---

## 📑 Repository Structure

1. Create a new GitHub repository named:
   - Hands-On-POCs

2. Inside the repository, create the following folder structure (as a baseline):

```
/cars-api
  /src
  /tests
  /docs
/docker
  /dockerflix
    /frontend
    /backend
```

### Frontend (Optional, for Dockerflix Hands-On)
- Location: /docker/dockerflix/frontend
- Technology: Angular (or your preferred static frontend)
- Pages:
  - Home ("/")
    - Render a simple welcome header
  - Series ("/series")
    - Consume backend API using fetch
    - Display a list of 5 favorite series

### Backend
- Location: /docker/dockerflix/backend
- Technology: Node.js (or your preferred stack)
- Endpoints:
  - GET /status -> "Everything is fine" (text/plain)
  - GET /series -> JSON array of 5 favorite series

### Docker Compose
- docker-compose.yml to run both services
- Frontend on port 3000
- Backend on port 4050
- Service name-based communication (frontend talks to backend via service name)

### Docker Hub
- Create a Docker Hub account
- Push frontend and backend images with clear, consistent tags

---

## Key Learning Goals

- Understand multi-container applications and service communication
- Practice Dockerfile creation for frontend and backend
- Master Docker Compose for local environments
- Build confidence through iterative, documented progress

---

## Final Note

This roadmap is a guided journey, not a checklist. The goal is confidence, clarity, and engineering judgment. Use the Notion journal as a living portfolio, reflect constantly, and embrace trade-offs along the way. The Cars API project is a simple canvas—the real growth comes from the decisions you make, the questions you ask, and the way you document and learn from them.