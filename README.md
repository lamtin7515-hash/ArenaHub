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
- Multi-metric scoring: total stars, average destruction percentage (`0–100%`), and average attack duration (star-earning attacks only; `null` when `0` stars).
- Tiered game-specific tie-breaking rules (including 1v1 sudden-death tie-breaker matches) and group stage standings.
- Custom match result validation tied to specific tournament rulebook versions.

**Arena of Valor (Lien Quan Mobile)**

- Team-based tournament participation with active roster (5 starters) and substitute limits (up to 2 substitutes).
- Best-of-series formats (`BO3`, `BO5`, `BO7`) with Global Ban-Pick ruleset constraints.
- Individual game result tracking, alternating Blue/Red side selection rotation, and series score tracking.
- Tower destruction and kill count tracking for Group Stage tie-breakers.

## 4. MVP Core Features (CONFIRMED)

The following 18 core feature groups are confirmed for the MVP scope (`03-srs.md`):

### User and Team Management

- User registration, authentication, and multi-role RBAC via N-N `user_roles` (`ADMIN`, `ORGANIZER`, `PLAYER`; `SPECTATOR` is public unauthenticated access and is not stored in `user_roles`; immediate self-enable for `ORGANIZER`; self-assigning `ADMIN` blocked; organizers cannot register in their own tournaments).
- Team creation, captain assignment, and roster management (`Min/Max` starters and substitutes).

### Tournament Management

- Single-stage and Multi-stage tournament creation with `Draft` and `Publish` workflow.
- Public tournament discovery, search, filtering, and detail view (no login required for spectators).
- Individual and team registration with roster validation, manual/auto-approval, and organizer `Quick Add`.
- Pre-bracket registration and roster locking (`REGISTRATION_CLOSED`).

### Bracket and Stage Management

- `Single Elimination` supporting both automatic (`AUTO`: `RANDOM` or `SEEDED` with `BYE` allocation) and manual (`MANUAL`) setup, plus manual setup (`MANUAL`) for `Group Stage`, `Swiss Stage` (Arena of Valor standardized at `N = 16` with `3W/3L` or `N = 8` with `2W/2L`), and `Double Elimination`.
- Automatic bracket progression, group stage standings calculation, and Swiss bracket status tracking (`Qualified` / `Eliminated`).
- Round-level and match-level scheduling.

### Match Management and Result Verification

- Match score submission validated against the active game ruleset.
- Direct screenshot evidence upload (`JPG`, `PNG`, `WEBP`, 1–3 files required for match result submission `UC-17`, max 5MB each).
- Opponent cross-verification (`Confirm` or `Dispute`) with configurable `Auto-Accept` timeout (default 30 minutes).
- Organizer dispute resolution, per-match `Forfeit` handling, match reset, and immutable `Audit Log`.

### Game Rules Management

- Admin management of supported games and versioned rulesets.
- Configurable `Generic Ruleset` (`BO1`, `BO3`, `BO5`).
- Game-specific `Clash of Clans` and `Arena of Valor` rulesets decoupled via Strategy Pattern.

### Real-time Features

- Real-time match score updates, bracket progression, standings, and tournament/stage status system events via WebSocket (STOMP). No persistent `notifications` or `tournament_announcements` tables in MVP.
- Automatic state resynchronization via REST API using `stateVersion` upon WebSocket reconnection.

### Organizer Dashboard

- Centralized management dashboard for registration approvals, stage/bracket coordination, live match monitoring, and dispute queues.

## 5. Technology Stack

| Component               | Technology                                              |
| ----------------------- | ------------------------------------------------------- |
| Programming Language    | Java 21                                                 |
| Backend Framework       | Spring Boot 3.x                                         |
| Security                | Spring Security (JWT `15m` + HttpOnly Cookie `7d`)      |
| ORM                     | Spring Data JPA (Hibernate `ddl-auto=validate`)         |
| Database Migration      | Flyway (PostgreSQL SQL-first)                           |
| API Documentation       | Swagger / OpenAPI                                       |
| Frontend                | React (Feature-sliced Architecture)                     |
| Frontend Language       | TypeScript                                              |
| Frontend State & Forms  | TanStack Query, React Hook Form, Zod                    |
| Styling                 | Tailwind CSS                                            |
| Database                | PostgreSQL (Single Source of Truth)                     |
| Caching & Security Ops  | Redis (short-TTL cache, token blacklist, rate limit)    |
| Real-time Communication | WebSocket (STOMP)                                       |
| Evidence File Storage   | Local Docker Volume (`evidence_data`, magic-byte check) |
| Reverse Proxy           | Nginx (TLS termination & WebSocket upgrade)             |
| Containerization        | Docker                                                  |
| Orchestration           | Docker Compose                                          |
| Unit Testing            | JUnit 5, Mockito                                        |
| Integration Testing     | Spring Boot Test, Testcontainers                        |
| Load Testing            | k6                                                      |
| Version Control         | Git, GitHub                                             |

Technology choices may be refined during system design when justified by technical requirements.

## 6. System Architecture

ArenaHub uses a **Modular Monolith** architecture organized into 10 independent business modules under `com.arenahub.<module>` with strict one-way dependencies (no circular dependencies):

- `auth` – JWT / Refresh Cookie rotation, Redis blacklist, CSRF/Origin checks.
- `user` – User profiles, `user_roles`, account status (`ACTIVE`/`SUSPENDED`), multi-game `PlayerGamingProfile`.
- `team` – Team creation, captain assignment, roster management.
- `game` – Supported games and versioned `GameRuleset` catalog.
- `gamerules` – `GameRuleStrategy` implementations (`GenericRuleStrategy`, `ClashOfClansRuleStrategy`, `ArenaOfValorRuleStrategy`).
- `tournament` – Tournament lifecycle (`DRAFT` → `COMPLETED`/`CANCELLED`), multi-stage setup, public discovery.
- `registration` – Registration, approvals, `Quick Add`, roster snapshot locking.
- `bracket` – Pre-bracket state gate, Single Elimination (`AUTO`/`MANUAL`), Group/Swiss/Double (`MANUAL`), standings, stage transitions.
- `match` – Scheduling, score submission, cross-verification, `Auto-Accept` (`FOR UPDATE SKIP LOCKED`), disputes, forfeits, resets, `LocalVolumeStorageService`, immutable `Audit Log`.
- `notification` – `AFTER_COMMIT` domain event listeners, STOMP `ChannelInterceptor`, real-time System Events (no persistent notification table in MVP).

Each module follows 4 internal layers: `api` (Controller/DTO/Validation), `application` (Service/`@Transactional`/Events), `domain` (Entity/Rules/Strategy/Port), and `infrastructure` (JPA/Redis/Storage/STOMP/Scheduler).

- **PostgreSQL** (17 tables, UUID PKs, `TIMESTAMPTZ` UTC, Flyway SQL migrations) serves as the Single Source of Truth.
- **Redis** is scoped to short-TTL public read caches (`30–60s`, evicted `AFTER_COMMIT`), refresh token blacklisting, and rate limiting. No Redis Sorted Set leaderboards in MVP.
- **WebSocket (STOMP)** publishes System Events strictly `AFTER_COMMIT` to `/topic/tournaments/{tournamentId}` and `/user/queue/match-events`, enforcing access control for `DRAFT` tournaments and supporting REST resync via `stateVersion`.
- **Concurrency control** combines `@Version` optimistic locking (`409 Conflict`), `SELECT ... FOR UPDATE` on registration capacity/lock gates, and `FOR UPDATE SKIP LOCKED` for the `Auto-Accept` scheduler.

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
│   │   └── project-context-and-rules.md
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
│   │   │   ├── 01-use-case/
│   │   │   ├── 02-activity/
│   │   │   ├── 03-sequence/
│   │   │   ├── 04-state-machine/
│   │   │   ├── 05-component/
│   │   │   ├── 06-class/
│   │   │   └── 07-deployment/
│   │   ├── architecture/
│   │   │   └── 01-system-architecture-and-adr.md
│   │   ├── database/
│   │   │   └── 01-erd-and-database-schema.md
│   │   └── api/
│   │       ├── 01-rest-api-specification.md
│   │       └── 02-dto-and-websocket-spec.md
│   ├── 04-ui-ux/
│   │   ├── 01-user-flow-and-ia.md
│   │   └── figma-links.md
│   ├── 05-testing/
│   │   └── test-plan.md
│   ├── 06-deployment/
│   ├── 07-project-management/
│   │   └── ArenaHub_Project_Development_Plan.docx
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

The application is containerized using Docker and orchestrated with Docker Compose on an internal network (`arenahub-net`):

- `arenahub-nginx` – Reverse proxy, TLS termination, and WebSocket upgrade headers (ports `80/443`).
- `arenahub-frontend` – Static React SPA build.
- `arenahub-backend` – Spring Boot 3.x (REST API, STOMP WebSocket, Scheduler) with persistent volume `evidence_data`.
- `arenahub-postgres` – PostgreSQL database with persistent volume `pg_data`.
- `arenahub-redis` – Redis cache/blacklist/rate-limit store with persistent volume `redis_data`.

All services include container health checks. GitHub Actions may be introduced for automated testing and build workflows.

## 12. Documentation

Project documentation is maintained in the `docs/` directory:

- **Completed (Week 1 – Discovery, Product Research & SRS):**
  - `docs/07-project-management/ArenaHub_Project_Development_Plan.docx` – Project development plan, task tracking, decision log, change log, and risk register.
  - `docs/00-project-overview/project-context-and-rules.md` – Project context summary and 17 mandatory engineering governance rules.
  - `docs/01-discovery/01-research-plan.md` (`AH-DISC-001`) – Desk research scope and 13 research questions.
  - `docs/01-discovery/02-secondary-research.md` (`AH-DISC-002`) – Secondary research evidence log (`[EVID-01]` → `[EVID-25]`).
  - `docs/01-discovery/03-problem-analysis.md` (`AH-DISC-003`) – As-Is workflow and bottleneck analysis across 9 domains.
  - `docs/01-discovery/04-problem-statement-and-personas.md` (`AH-DISC-004`) – Problem statement, proto-personas, and solution hypothesis.
  - `docs/02-requirements/01-product-benchmarking-report.md` (`AH-PROD-001`) – 10-criteria benchmarking of Toornament, Challonge, and Battlefy.
  - `docs/02-requirements/02-competitive-gap-and-features.md` (`AH-PROD-002`) – 5 competitive gaps, differentiation, and proposed feature list.
  - `docs/02-requirements/03-srs.md` (`AH-REQ-001`) – Software Requirements Specification (`CONFIRMED` MVP scope, RBAC, 24 Use Cases, FR/NFR, 16 Business Rules, and State Transitions).
- **Completed (Week 2 – System Modeling):**
  - `docs/03-system-design/diagrams/01-use-case/` – Use Case Diagram (`4 Actors`, `1 System Scheduler`, `24 Use Cases`).
  - `docs/03-system-design/diagrams/02-activity/` – Activity Diagrams (`AD-01` → `AD-05`).
  - `docs/03-system-design/diagrams/03-sequence/` – Sequence Diagrams (`SD-01` → `SD-06`).
  - `docs/03-system-design/diagrams/04-state-machine/` – State Machine Diagrams (`SM-01` → `SM-05`).
  - `docs/03-system-design/diagrams/05-component/` – Component Diagram (`Modular Monolith` 10 business modules).
  - `docs/03-system-design/diagrams/06-class/` – Selective Class Diagram (`Domain Entities`, `GameRuleStrategy`, `Core Engines & Services`).
  - `docs/03-system-design/diagrams/07-deployment/` – Deployment Diagram (`Docker Compose` multi-container topology).
- **Completed (Week 3 – System Architecture, Database & API Design):**
  - `docs/03-system-design/architecture/01-system-architecture-and-adr.md` (`AH-ARCH-001`) – Modular Monolith architecture (10 modules, 4 layers), Frontend/Docker layout, and confirmed decisions `ADR-001` → `ADR-008`.
  - `docs/03-system-design/database/01-erd-and-database-schema.md` – PostgreSQL ERD, 17-table schema specification, constraints, indexes, and Flyway migration plan.
- `docs/03-system-design/api/01-rest-api-specification.md` – REST API contracts covering `UC-01` → `UC-24`, auth/RBAC rules, and error handling.
  - `docs/03-system-design/api/02-dto-and-websocket-spec.md` – Request/Response DTOs (including 3 ruleset `metrics_json` schemas) and STOMP WebSocket event contracts.
- **Pending (Week 2 – Week 8):**
  - Remaining 10/12 High-fidelity UI screens & Interactive Prototype on Figma (`docs/04-ui-ux/`).
  - Cross-document sync before coding (`06-class-diagram.md`, `03-srs.md`, `07-deployment-diagram.md`, and `ArenaHub_Project_Development_Plan.docx` Decision/Change Logs).
  - Test Plan & Test Reports (`docs/05-testing/`).
  - Deployment & Installation Guides (`docs/06-deployment/`).

## 13. Current Project Status

**Current Phase: Week 3 – Phase 6: System Architecture, Database & API Design (`AH-006`) Completed / Phase 5: UI/UX Design (`AH-005`) In Progress (2/12 screens)**

Completed:

- Initial repository structure, Git initialization (`main` branch), Docker Engine/Compose verification, JDK 21 & Node.js 24 setup, and VS Code workspace configuration.
- **Phase 1 – Problem Discovery (`AH-001`):** Completed all 4 deliverables in `docs/01-discovery/` (`AH-DISC-001` → `AH-DISC-004`).
- **Phase 2 – Product Research (`AH-002`):** Completed benchmarking report and competitive gap analysis in `docs/02-requirements/` (`AH-PROD-001` → `AH-PROD-002`).
- **Phase 3 – Requirement Analysis (`AH-003`):** Completed `docs/02-requirements/03-srs.md` (`AH-REQ-001`) with `CONFIRMED` MVP scope (18 feature groups, Multi-stage support, Single Elimination Auto/Manual, Manual Group Stage / Swiss Stage / Double Elimination, Generic + Clash of Clans + Arena of Valor rulesets).
- **Phase 4 – System Modeling (`AH-004`):** Completed all 7 UML diagram sets (`.md` specifications and `.drawio` diagrams) in `docs/03-system-design/diagrams/`.
- **Phase 6 – System Architecture, Database & API Design (`AH-006`):** Approved `ADR-001` → `ADR-008`, completed Modular Monolith technical design (`AH-ARCH-001`), 17-table PostgreSQL ERD & schema, REST API specification (`UC-01` → `UC-24`), DTOs, and STOMP WebSocket event contracts.

In Progress:

- **Phase 5 – UI/UX Design (`AH-005`):** Completed User Flow & Information Architecture (`01-user-flow-and-ia.md`), Figma tracking sheet (`figma-links.md`), Cover/Overview, Low-fidelity Wireframes, Design System, and 2/12 responsive screens (`Landing Page` and `Tournament Discovery` for Desktop `1440px` and Mobile `390px`); 10 remaining screens and Interactive Prototype are in progress.

Pending:

- **Pre-Phase 7 Sync:** Update `LienQuanRuleStrategy` → `ArenaOfValorRuleStrategy` (`06-class-diagram.md`), add Swiss `N=8/16`, self-enable `ORGANIZER` and no-`notifications`-table notes (`03-srs.md`), confirm `arenahub-nginx`/`arenahub-redis` (`07-deployment-diagram.md`), and log `ADR-001` → `ADR-008` in `ArenaHub_Project_Development_Plan.docx`.
- **Phase 5 (Remaining):** Complete remaining 10/12 High-fidelity UI screens and Interactive Prototype on Figma (`AH-005`).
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
