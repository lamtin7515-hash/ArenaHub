# ArenaHub

**Multi-game Community Tournament Management Platform**

ArenaHub is an independent Software Engineering project designed to help individuals, teams, and gaming communities organize and manage esports tournaments through a centralized platform.

The platform aims to simplify tournament workflows, including participant registration, team management, bracket generation, match management, result verification, and real-time tournament updates.

ArenaHub follows a game-agnostic architecture, allowing different games to be supported through configurable Generic Rulesets and extensible game-specific rule implementations.

---

## 1. Project Objectives

The main objectives of ArenaHub are:

- Provide a centralized platform for organizing community gaming tournaments.
- Simplify player and team registration.
- Automate tournament bracket generation and progression.
- Manage matches, schedules, and tournament results.
- Support different tournament formats and game-specific rules.
- Provide real-time tournament updates.
- Build an extensible and maintainable software architecture.
- Apply professional Software Engineering practices throughout the development lifecycle.

## 2. Target Users

ArenaHub is designed for four primary user groups.

### Tournament Organizer

- Create and manage tournaments.
- Configure tournament rules and formats.
- Manage participant registrations.
- Generate and manage tournament brackets.
- Review and verify match results.
- Handle disputes and tournament administration.

### Players and Teams

- Register and manage player profiles.
- Create teams and manage team members.
- Discover and register for tournaments.
- View match schedules and tournament brackets.
- Submit match results and supporting evidence.
- Track tournament participation and performance.

### Spectators

- Discover ongoing and upcoming tournaments.
- View tournament information.
- Follow match results and bracket progression.
- Receive real-time tournament updates.

### System Administrators

- Manage platform users.
- Manage supported games.
- Manage game rulesets.
- Monitor platform activities.

## 3. Multi-game Support

ArenaHub is not intended to support only one or two games.

The platform follows a game-agnostic design with two levels of game rule support.

### Generic Ruleset

Provides configurable tournament rules for games with standard match outcomes.

Examples:

- Individual or team-based participation.
- Match winner and loser determination.
- Best-of-series formats (`BO1`, `BO3`, `BO5`).
- Standard group stage standings calculation (`BR-06`).
- Result submission with evidence upload and cross-verification (`Auto-accept`).

### Custom Ruleset

Provides specialized business logic for games with unique scoring systems or tournament requirements.

Confirmed MVP game rulesets:

**Clash of Clans**

- Individual or team-based tournament configurations (including 5v5 Clan War formats).
- Multi-metric scoring: total stars, total destruction percentage, and average attack duration.
- Tiered game-specific tie-breaking rules (including 1v1 sudden-death tie-breaker matches) and group stage standings.
- Custom match result validation tied to specific tournament rulebook versions.

**Arena of Valor (Lien Quan Mobile)**

- Team-based tournament participation with active roster (5 starters) and substitute limits (up to 2 substitutes).
- Best-of-series formats (`BO3`, `BO5`, `BO7`) with Global Ban-Pick ruleset constraints.
- Individual game result tracking, alternating Blue/Red side selection rotation, and series score tracking.
- Tower destruction and kill count tracking for Group Stage and Swiss Stage tie-breakers.

## 4. MVP Core Features (CONFIRMED)

The following 18 core feature groups are confirmed for the MVP scope (`03-srs.md`):

### User and Team Management

- User registration, authentication, and Role-Based Access Control (`ADMIN`, `ORGANIZER`, `PLAYER`, `SPECTATOR`).
- User profiles and multi-game Player Gaming Profiles (`In-Game Name / Tag / ID`).
- Team creation, captain assignment, and roster management (`Min/Max` starters and substitutes).

### Tournament Management

- Single-stage and Multi-stage tournament creation with `Draft` and `Publish` workflow.
- Public tournament discovery, search, filtering, and detail view (no login required for spectators).
- Individual and team registration with roster validation, manual/auto-approval, and organizer `Quick Add`.
- Pre-bracket registration and roster locking (`REGISTRATION_CLOSED`).

### Bracket and Stage Management

- Automated `Single Elimination` bracket generation (`Random` or `Seeded` with automatic `BYE` allocation).
- Manual setup (`MANUAL`) for `Single Elimination`, `Group Stage`, `Swiss Stage` (up to 16 teams for Arena of Valor), and `Double Elimination`.
- Automatic bracket progression, group stage standings calculation, and Swiss bracket status tracking (`Qualified` / `Eliminated`).
- Round-level and match-level scheduling.

### Match Management and Result Verification

- Match score submission validated against the active game ruleset.
- Direct screenshot evidence upload (`JPG`, `PNG`, `WEBP`, up to 3 files, max 5MB each).
- Opponent cross-verification (`Confirm` or `Dispute`) with configurable `Auto-Accept` timeout (default 30 minutes).
- Organizer dispute resolution, per-match `Forfeit` handling, match reset, and immutable `Audit Log`.

### Game Rules Management

- Admin management of supported games and versioned rulesets.
- Configurable `Generic Ruleset` (`BO1`, `BO3`, `BO5`).
- Game-specific `Clash of Clans` and `Arena of Valor` rulesets decoupled via Strategy Pattern.

### Real-time Features

- Real-time match score updates, bracket progression, standings, and tournament announcements via WebSocket.
- Automatic state resynchronization via REST API upon WebSocket reconnection.

### Organizer Dashboard

- Centralized management dashboard for registration approvals, stage/bracket coordination, live match monitoring, and dispute queues.

## 5. Proposed Technology Stack

| Component               | Technology                       |
| ----------------------- | -------------------------------- |
| Programming Language    | Java 21                          |
| Backend Framework       | Spring Boot                      |
| Security                | Spring Security                  |
| ORM                     | Spring Data JPA                  |
| Frontend                | React                            |
| Frontend Language       | TypeScript                       |
| Styling                 | Tailwind CSS                     |
| Database                | PostgreSQL                       |
| Caching                 | Redis                            |
| Real-time Communication | WebSocket                        |
| Containerization        | Docker                           |
| Orchestration           | Docker Compose                   |
| Unit Testing            | JUnit 5, Mockito                 |
| Integration Testing     | Spring Boot Test, Testcontainers |
| Load Testing            | k6                               |
| Version Control         | Git, GitHub                      |

Technology choices may be refined during system design when justified by technical requirements.

## 6. System Architecture Direction

The initial architectural direction is a Modular Monolith.

The application is expected to be organized into independent business modules:

- Authentication Module
- User Management Module
- Team Management Module
- Game Management Module
- Tournament Management Module
- Registration Module
- Bracket Management Module
- Match Management Module
- Game Rules Module
- Notification Module

The architecture aims to maintain clear module boundaries while avoiding unnecessary distributed-system complexity.

PostgreSQL will serve as the primary persistent data store.

Redis will be introduced for caching and other use cases where it provides measurable benefits.

WebSocket will be used for real-time communication between the backend and connected clients.

## 7. Software Development Lifecycle

ArenaHub follows a structured Software Development Life Cycle (SDLC).

The planned development phases are:

1. Problem Discovery
2. Product Research
3. Requirement Analysis
4. System Modeling
5. UI/UX Design
6. System Architecture and Database Design
7. Implementation
8. Testing and Quality Assurance
9. Deployment and Evaluation

Each phase will produce relevant documentation and deliverables.

## 8. Project Structure

```text
ArenaHub/
│
├── .vscode/
│   ├── settings.json
│   └── extensions.json
│
├── backend/
│   └── Spring Boot application
│
├── frontend/
│   └── React application
│
├── docs/
│   ├── 00-project-overview/
│   ├── 01-discovery/
│   │   ├── 01-research-plan.md
│   │   ├── 02-secondary-research.md
│   │   ├── 03-problem-analysis.md
│   │   └── 04-problem-statement-and-personas.md
│   ├── 02-requirements/
│   │   ├── 01-product-benchmarking-report.md
│   │   ├── 02-competitive-gap-and-features.md
│   │   └── 03-srs.md
│   ├── 03-system-design/
│   │   ├── diagrams/
│   │   ├── architecture/
│   │   ├── database/
│   │   └── api/
│   ├── 04-ui-ux/
│   ├── 05-testing/
│   ├── 06-deployment/
│   ├── 07-project-management/
│   └── 08-references/
│
├── infra/
│   └── nginx/
│
├── scripts/
│
├── .env.example
├── .gitignore
├── docker-compose.yml
└── README.md
```

## 9. Development Roadmap

The initial MVP development target is approximately eight weeks.

| Week | Development Phase                                            |
| ---- | ------------------------------------------------------------ |
| 1    | Problem Discovery, Product Research and Requirement Analysis |
| 2    | System Modeling and UI/UX Design                             |
| 3    | System Architecture, Database Design and Backend Foundation  |
| 4    | Core Business Features                                       |
| 5    | Bracket Engine and Game Rules                                |
| 6    | Frontend Development and Real-time Integration               |
| 7    | Testing and Optimization                                     |
| 8    | Deployment and Project Finalization                          |

The roadmap is a planning target and may be adjusted according to project complexity and validation results.

## 10. Testing Strategy

Quality assurance will be incorporated throughout development.

Planned testing activities include:

- Unit Testing.
- Integration Testing.
- REST API Testing.
- Authentication and Authorization Testing.
- Bracket Algorithm Testing.
- Game Rules Validation Testing.
- Concurrency Testing.
- Load Testing.

Important test scenarios include:

- Tournament registration limits.
- Odd and non-power-of-two participant counts.
- BYE allocation.
- Bracket progression.
- Match result verification.
- Conflicting result submissions.
- Concurrent requests.
- Unauthorized operations.
- Real-time connection and reconnection.

## 11. Deployment Strategy

The application is planned to be containerized using Docker.

The proposed deployment environment includes:

- Frontend container.
- Backend container.
- PostgreSQL container.
- Redis container.
- Nginx where required.

Docker Compose will be used to manage the application services.

GitHub Actions may be introduced for automated testing and build workflows.

## 12. Documentation

Project documentation is maintained in the `docs/` directory:

- **Completed (Week 1 – Discovery, Product Research & SRS):**
  - `ArenaHub_Project_Development_Plan.docx` – Project development plan, task tracking, and progress log.
  - `docs/01-discovery/01-research-plan.md` (`AH-DISC-001`) – Desk research scope and 13 research questions.
  - `docs/01-discovery/02-secondary-research.md` (`AH-DISC-002`) – Secondary research evidence log (`[EVID-01]` → `[EVID-25]`).
  - `docs/01-discovery/03-problem-analysis.md` (`AH-DISC-003`) – As-Is workflow and bottleneck analysis across 9 domains.
  - `docs/01-discovery/04-problem-statement-and-personas.md` (`AH-DISC-004`) – Problem statement, proto-personas, and solution hypothesis.
  - `docs/02-requirements/01-product-benchmarking-report.md` (`AH-PROD-001`) – 10-criteria benchmarking of Toornament, Challonge, and Battlefy.
  - `docs/02-requirements/02-competitive-gap-and-features.md` (`AH-PROD-002`) – 5 competitive gaps, differentiation, and proposed feature list.
  - `docs/02-requirements/03-srs.md` (`AH-REQ-001`) – Software Requirements Specification (`CONFIRMED` MVP scope, RBAC, 24 Use Cases, FR/NFR, 16 Business Rules, and State Transitions).
- **Pending (Week 2 – Week 8):**
  - UML Diagrams (`docs/03-system-design/diagrams/`).
  - System Architecture & ADRs (`docs/03-system-design/architecture/`).
  - Database Schema & ERD (`docs/03-system-design/database/`).
  - API Specification (`docs/03-system-design/api/`).
  - UI/UX Design & Figma Prototype (`docs/04-ui-ux/`).
  - Test Plan & Test Reports (`docs/05-testing/`).
  - Deployment & Installation Guides (`docs/06-deployment/`).

## 13. Current Project Status

**Current Phase: Week 1 Completed (Phase 1–3: Problem Discovery, Product Research & SRS Completed) / Preparing for Phase 4 – System Modeling (Week 2)**

Completed:

- Initial repository structure, Git initialization (`main` branch), Docker Engine/Compose verification, JDK 21 & Node.js 24 setup, and VS Code workspace configuration.
- **Phase 1 – Problem Discovery (`AH-001`):** Completed all 4 deliverables in `docs/01-discovery/` (`AH-DISC-001` → `AH-DISC-004`).
- **Phase 2 – Product Research (`AH-002`):** Completed benchmarking report and competitive gap analysis in `docs/02-requirements/` (`AH-PROD-001` → `AH-PROD-002`).
- **Phase 3 – Requirement Analysis (`AH-003`):** Completed `docs/02-requirements/03-srs.md` (`AH-REQ-001`) with `CONFIRMED` MVP scope (18 feature groups, Multi-stage support, Single Elimination Auto/Manual, Manual Group Stage / Swiss Stage / Double Elimination, Generic + Clash of Clans + Arena of Valor rulesets).

Pending:

- **Phase 4:** System Modeling / UML Diagrams (`AH-004`).
- **Phase 5:** UI/UX Design / Figma (`AH-005`).
- **Phase 6:** System Architecture, Database Design & ERD (`AH-006`).
- **Phase 7:** Backend & Frontend Implementation (`AH-007` → `AH-010`).
- **Phase 8 & 9:** Testing & Deployment (`AH-011`, `AH-012`).

No application source code or runtime features have been implemented at this stage.

## 14. Development Principles

The following principles guide the development of ArenaHub:

1. Understand the problem before implementing a solution.
2. Validate business requirements before designing technical solutions.
3. Prioritize MVP features.
4. Avoid unnecessary complexity and over-engineering.
5. Maintain clear separation of responsibilities between modules.
6. Keep game-specific rules separate from the core tournament engine.
7. Treat PostgreSQL as the primary source of persistent data.
8. Test important business logic and edge cases.
9. Keep documentation consistent with the actual implementation.
10. Do not claim functionality, performance metrics, or real-world adoption without evidence.

## 15. Project Information

**Project Name:** ArenaHub

**Project Category:** Software Engineering / Full-stack Web Application

**Project Type:** Independent Personal Project

**Primary Goal:** Build a maintainable and extensible multi-game tournament management platform while applying professional Software Engineering practices.

**Development Repository:** ArenaHub

---

_ArenaHub is an independent personal Software Engineering project. Its requirements, architecture, and features will be refined through research, analysis, implementation, and evaluation._

```

```
