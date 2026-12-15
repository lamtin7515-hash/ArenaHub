# ARENAHUB – TỔNG HỢP TOÀN BỘ TÀI LIỆU DỰ ÁN & NGUYÊN TẮC LÀM VIỆC

================================================================================

## FILE: README.md

================================================================================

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
├── .vscode/
│   ├── settings.json
│   └── extensions.json
├── backend/                                        # Spring Boot 3.x / Java 21 (Pending Phase 7)
├── frontend/                                       # React + TypeScript + Tailwind CSS (Pending Phase 7)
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
│   │   └── diagrams/
│   │       ├── 01-use-case/                        # 01-use-case-diagram.md & .drawio
│   │       ├── 02-activity/                        # 02-activity-diagrams.md & .drawio (AD-01..05)
│   │       ├── 03-sequence/                        # 03-sequence-diagrams.md & .drawio (SD-01..06)
│   │       ├── 04-state-machine/                   # 04-state-machine-diagrams.md & .drawio (SM-01..05)
│   │       ├── 05-component/                       # 05-component-diagram.md & .drawio
│   │       ├── 06-class/                           # 06-class-diagram.md & .drawio
│   │       └── 07-deployment/                      # 07-deployment-diagram.md & .drawio
│   ├── 04-ui-ux/
│   │   ├── 01-user-flow-and-ia.md
│   │   └── figma-links.md
│   ├── 05-testing/
│   │   └── test-plan.md
│   ├── 06-deployment/
│   ├── 07-project-management/
│   │   └── ArenaHub_Project_Development_Plan.docx
│   └── 08-references/
├── infra/
│   └── nginx/
├── scripts/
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
- **In Progress (Week 2 – UI/UX Design):**
  - `docs/04-ui-ux/01-user-flow-and-ia.md` (`AH-UI-001`) – Information Architecture, Sitemap, and role-based User Flows.
  - `docs/04-ui-ux/figma-links.md` (`AH-UI-002`) – Figma workspace links, Design System tokens, and 12-screen MVP progress tracker.
- **Pending (Week 2 – Week 8):**
  - Remaining 10/12 High-fidelity UI screens & Interactive Prototype on Figma (`docs/04-ui-ux/`).
  - System Architecture & ADRs (`docs/03-system-design/architecture/`).
  - Database Schema & ERD (`docs/03-system-design/database/`).
  - API Specification (`docs/03-system-design/api/`).
  - Test Plan & Test Reports (`docs/05-testing/`).
  - Deployment & Installation Guides (`docs/06-deployment/`).

## 13. Current Project Status

**Current Phase: Week 2 In Progress – Phase 4: System Modeling (`AH-004`) Completed / Phase 5: UI/UX Design (`AH-005`) In Progress**

Completed:

- Initial repository structure, Git initialization (`main` branch), Docker Engine/Compose verification, JDK 21 & Node.js 24 setup, and VS Code workspace configuration.
- **Phase 1 – Problem Discovery (`AH-001`):** Completed all 4 deliverables in `docs/01-discovery/` (`AH-DISC-001` → `AH-DISC-004`).
- **Phase 2 – Product Research (`AH-002`):** Completed benchmarking report and competitive gap analysis in `docs/02-requirements/` (`AH-PROD-001` → `AH-PROD-002`).
- **Phase 3 – Requirement Analysis (`AH-003`):** Completed `docs/02-requirements/03-srs.md` (`AH-REQ-001`) with `CONFIRMED` MVP scope (18 feature groups, Multi-stage support, Single Elimination Auto/Manual, Manual Group Stage / Swiss Stage / Double Elimination, Generic + Clash of Clans + Arena of Valor rulesets).
- **Phase 4 – System Modeling (`AH-004`):** Completed all 7 UML diagram sets (`.md` specifications and `.drawio` diagrams) in `docs/03-system-design/diagrams/`, verified 100% consistent with `03-srs.md`.

In Progress:

- **Phase 5 – UI/UX Design (`AH-005`):** Completed User Flow & Information Architecture (`01-user-flow-and-ia.md`), Figma tracking sheet (`figma-links.md`), Cover/Overview, Low-fidelity Wireframes, Design System, and 2/12 responsive screens (`Landing Page` and `Tournament Discovery` for Desktop `1440px` and Mobile `390px`); 10 remaining screens and Interactive Prototype are in progress.

Pending:

- **Phase 5 (Remaining):** Complete remaining 10/12 High-fidelity UI screens and Interactive Prototype on Figma (`AH-005`).
- **Phase 6:** System Architecture, ADRs, Database Design, ERD & API Specification (`AH-006`).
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

================================================================================

## FILE: docs\01-discovery\01-research-plan.md

================================================================================

# Phase 1 – Problem Discovery: Research Plan

- **Mã tài liệu:** `AH-DISC-001`
- **Dự án:** ArenaHub – Multi-game Community Tournament Management Platform
- **Giai đoạn:** Phase 1 – Problem Discovery (`AH-001`)
- **Phương pháp áp dụng:** Desk Research (Secondary Research) & Business Analysis
- **Trạng thái:** Ready for Execution
- **Cập nhật lần cuối:** 06/12/2026

---

## 1. Mục tiêu & Nguyên tắc phương pháp luận

### 1.1. Mục tiêu nghiên cứu

Do điều kiện triển khai dự án cá nhân không thực hiện khảo sát định lượng hoặc phỏng vấn người dùng trực tiếp, Phase 1 được thực hiện thông qua **Desk Research (Secondary Research)** kết hợp **Business Analysis** nhằm:

1. Tìm hiểu cách thức vận hành và các quy tắc nghiệp vụ cốt lõi xuyên suốt vòng đời một giải đấu game cộng đồng dựa trên tài liệu chính thức và nguồn mở đáng tin cậy.
2. Phân tích cách các nền tảng quản lý giải đấu hiện hành (Toornament, Challonge, Battlefy) và các công cụ phổ thông hỗ trợ từng khâu nghiệp vụ.
3. Nghiên cứu cấu trúc điều lệ, thể thức và quy tắc ghi nhận kết quả của các tựa game ứng viên (Clash of Clans, Liên Quân Mobile) gắn với từng phiên bản điều lệ chính thức.
4. Xây dựng nền tảng phân tích minh bạch, phân tách rõ ràng giữa **bằng chứng có nguồn**, **giả định hợp lý** và **giả thuyết chưa kiểm chứng** trước khi bước sang Phase 2 (Product Research / Benchmarking).

### 1.2. Các nguyên tắc kiểm soát thiên kiến (Methodological Guardrails)

Toàn bộ quá trình thu thập dữ liệu và phân tích trong Phase 1 tuân thủ 8 nguyên tắc sau:

1. **Không thu thập dữ liệu sơ cấp giả tạo:** Không thực hiện Google Forms, khảo sát định lượng hay phỏng vấn thực tế; tuyệt đối không tự tạo số liệu thống kê hoặc trích dẫn phản hồi người dùng giả.
2. **Không đồng nhất tính năng sản phẩm với nhu cầu thực tế:** Việc một nền tảng tham khảo (Toornament, Challonge, Battlefy) có một tính năng cụ thể không đồng nghĩa người dùng giải đấu cộng đồng đều gặp khó khăn ở khâu đó hoặc bắt buộc cần tính năng tương tự.
3. **Không mặc định mô hình sử dụng công cụ đồng nhất:** Không giả định mọi cộng đồng game đều sử dụng Google Forms, Excel/Sheets, Discord hoặc Zalo theo cùng một quy trình.
4. **Gắn chặt luật game với ngữ cảnh điều lệ cụ thể:** Không áp dụng chung luật của Clash of Clans hoặc Liên Quân Mobile cho mọi giải đấu; mọi quy tắc được ghi nhận phải đi kèm nguồn chính thức, thể thức thi đấu và phiên bản điều lệ tương ứng.
5. **Không ép buộc chỉ tiêu số lượng Pain Points:** Không đặt tiêu chí bắt buộc phải tìm ra một số lượng điểm nghẽn nhất định; kết quả nghiên cứu có thể chỉ ra rằng một số giả định ban đầu không có đủ cơ sở thực tế.
6. **Đánh giá khách quan giới hạn của ý tưởng:** Không mặc định ArenaHub là giải pháp tối ưu nhất; cần xem xét cả những rào cản/hạn chế của một nền tảng mới lẫn khả năng các công cụ hiện có đã đáp ứng đủ nhu cầu của cộng đồng.
7. **Minh bạch nguồn gốc quy trình As-Is:** Phân biệt rõ quy trình được mô tả trực tiếp trong tài liệu, quy trình suy luận từ sự kết hợp nhiều công cụ và quy trình giả định dùng để minh họa tình huống.
8. **Đánh giá tính hiện hành thay vì tuổi tài liệu:** Không loại bỏ một tài liệu chỉ vì đã xuất bản quá 5 năm nếu đó là tài liệu chính thức có giá trị lịch sử hoặc quy định vẫn còn hiệu lực.

---

## 2. Phạm vi nghiên cứu (Scope & Boundaries)

### 2.1. Trong phạm vi nghiên cứu (In-Scope)

- **9 miền nghiệp vụ vòng đời giải đấu (Business Analysis Domains):**
  1. `Tournament Creation` (Khởi tạo & cấu hình giải đấu)
  2. `Participant Registration` (Đăng ký & xét duyệt tham gia)
  3. `Team Management` (Quản lý đội tuyển & đội hình)
  4. `Bracket Generation` (Tạo nhánh đấu, seeding & xử lý BYE)
  5. `Match Scheduling` (Lập lịch & quản lý thời hạn trận đấu)
  6. `Result Submission` (Nộp kết quả & cung cấp bằng chứng)
  7. `Result Verification` (Kiểm tra & xác nhận kết quả)
  8. `Dispute Resolution` (Xử lý tranh chấp, khiếu nại & vi phạm)
  9. `Tournament Updates` (Cập nhật tiến độ & thông báo thông tin giải)
- **Đối tượng nguồn nghiên cứu:**
  - Tài liệu hướng dẫn chính thức của **Toornament**, **Challonge**, **Battlefy**.
  - Điều lệ/sổ tay luật giải đấu chính thức của **Clash of Clans** và **Liên Quân Mobile (Arena of Valor)**.
  - Tài liệu hướng dẫn tổ chức giải đấu cộng đồng (Tournament Organizer Guides) và thảo luận công khai từ cộng đồng game.

### 2.2. Ngoài phạm vi nghiên cứu (Out-of-Scope)

- Thực hiện khảo sát người dùng hoặc phỏng vấn thực tế (Primary Research).
- Đưa ra kết luận khẳng định về vấn đề thực tế của người dùng hoặc chốt danh sách tính năng MVP (chỉ thực hiện sau khi hoàn tất phân tích ở Phase 1–3).
- Thiết kế kiến trúc hệ thống, mô hình hóa UML, thiết kế cơ sở dữ liệu (ERD/Schema), thiết kế UI/UX (Figma) hoặc viết mã nguồn ứng dụng.
- Thực hiện so sánh chi tiết tính năng, ưu nhược điểm, giao diện và trải nghiệm người dùng giữa Toornament, Challonge và Battlefy. Nội dung này thuộc Phase 2 – Product Research.
- Đánh giá Competitive Gap và xác định lợi thế cạnh tranh của ArenaHub so với các sản phẩm hiện có. Chỉ thực hiện sau khi hoàn thành Product Benchmarking ở Phase 2.

---

## 3. Hệ thống câu hỏi nghiên cứu (Research Questions)

### Nhóm A: Quy trình nghiệp vụ qua 9 miền vòng đời giải đấu

- **RQ-01 (Tournament Creation & Participant Registration):** Các nền tảng giải đấu và tài liệu hướng dẫn cung cấp những mô hình nào để khởi tạo giải, tiếp nhận người tham gia (tự đăng ký, mời trực tiếp hoặc ban tổ chức nhập danh sách) và kiểm soát điều kiện/xác nhận tham gia tùy theo tính chất giải đấu?
- **RQ-02 (Team Management):** Việc quản lý đơn vị tham gia dạng đội tuyển được tổ chức ở những mức độ nào (từ chỉ quản lý tên đội đại diện đến quản lý danh sách thành viên, vai trò đội trưởng, dự bị hoặc thay đổi nhân sự)?
- **RQ-03 (Bracket Generation & Match Scheduling):** Các quy tắc chia nhánh, xếp hạt giống (nếu áp dụng), xử lý số lượng người/đội lẻ, cập nhật tiến trình vòng đấu và sắp xếp thời gian/hạn chót thi đấu được vận hành theo những cách thức nào?
- **RQ-04 (Result Submission & Result Verification):** Có những cơ chế nào để ghi nhận kết quả trận đấu, đính kèm bằng chứng (nếu yêu cầu) và xác nhận tính hợp lệ của tỉ số (ban tổ chức tự nhập, người chơi báo cáo, xác nhận chéo hoặc tự động)?
- **RQ-05 (Dispute Resolution):** Những tình huống bất thường nào thường phát sinh trong lúc thi đấu (như mâu thuẫn kết quả, bỏ cuộc, vắng mặt) và ban tổ chức có những phương thức xử lý hoặc phân xử nào?
- **RQ-06 (Tournament Updates):** Diễn biến giải đấu, trạng thái nhánh đấu, kết quả và thông báo thay đổi được cập nhật tới người tham gia và người theo dõi bằng những hình thức nào?

### Nhóm B: Đặc thù luật thi đấu & Tính đa trò chơi

- **RQ-07 (Generic vs. Game-specific Rules):** Trong vận hành giải đấu đa trò chơi, những quy tắc nào có thể áp dụng chung (như cấu trúc nhánh đấu, thể thức loạt trận BO1/BO3/BO5) và những yếu tố nào thay đổi tùy thuộc vào đặc thù từng trò chơi hoặc quy định riêng của từng giải?
- **RQ-08 (Clash of Clans – Ngữ cảnh điều lệ cụ thể):** Theo các điều lệ hoặc hướng dẫn tổ chức giải đấu Clash of Clans được tham chiếu (gắn với thể thức và phiên bản cụ thể), trận đấu được cấu hình và ghi nhận kết quả dựa trên những chỉ số và quy tắc phân định thắng thua nào?
- **RQ-09 (Liên Quân Mobile / Arena of Valor – Ngữ cảnh điều lệ cụ thể):** Theo các điều lệ hoặc hướng dẫn tổ chức giải đấu Liên Quân Mobile được tham chiếu (gắn với thể thức và phiên bản cụ thể), các quy định về đội hình, thể thức loạt trận và ghi nhận kết quả ván đấu được tổ chức ra sao?

### Nhóm C: Hiện trạng quy trình và bằng chứng về khó khăn

- **RQ-10 (Tool Ecosystem & Workflow Variations):** Các nguồn tài liệu công khai ghi nhận những công cụ và cách phối hợp quy trình nào trong việc tổ chức giải đấu cộng đồng, và sự khác biệt này phụ thuộc ra sao vào quy mô giải đấu, tựa game hoặc nguồn lực của ban tổ chức?
- **RQ-11 (Documented Tournament Workflows):** Các tài liệu hướng dẫn hiện có mô tả những luồng nghiệp vụ tiêu biểu nào từ khâu chuẩn bị đến khi kết thúc giải đấu, và những thông tin đầu vào/đầu ra cốt lõi nào thường xuất hiện?
- **RQ-12 (Documented Operational Frictions):** Những khó khăn, sai sót hoặc thao tác thủ công nào được ghi nhận trực tiếp trong tài liệu hướng dẫn và thảo luận cộng đồng công khai, gắn với bối cảnh nào và có xác định được mức độ phổ biến hay không?
- **RQ-13 (Potential Adoption Constraints):** Những rào cản hoặc đánh đổi nào có thể phát sinh khi áp dụng một nền tảng quản lý giải đấu tập trung so với cách tổ chức linh hoạt hiện có (như yêu cầu tạo tài khoản, thói quen dùng công cụ sẵn có, độ phức tạp khi cấu hình hoặc giới hạn gói dịch vụ)?

**Lưu ý về phạm vi:**
RQ-10 đến RQ-12 phục vụ việc tìm hiểu hiện trạng và quy trình nghiệp vụ trong Phase 1.

RQ-13 chỉ được sử dụng để ghi nhận các rào cản đã có nguồn tài liệu hỗ trợ hoặc các giả thuyết cần nghiên cứu thêm. Không được coi đây là kết luận về hành vi người dùng.

Việc so sánh chi tiết tính năng, giao diện, ưu nhược điểm và Competitive Gap giữa các nền tảng được chuyển sang Phase 2 – Product Research.

---

## 4. Tiêu chí lựa chọn, đánh giá & trích dẫn nguồn tài liệu

### 4.1. Phân loại nguồn tài liệu hợp lệ

1. **Nguồn cấp 1 – Tài liệu chính thức của nền tảng giải đấu:** Help Center, Knowledge Base, User Guide, Feature Documentation của Toornament, Challonge và Battlefy.
2. **Nguồn cấp 2 – Điều lệ & Luật thi đấu chính thức:** Rulebook, Tournament Regulations do nhà phát hành game (Supercell, Garena / Level Infinite) hoặc ban tổ chức giải đấu chính thống phát hành.
3. **Nguồn cấp 3 – Cẩm nang hướng dẫn tổ chức giải đấu:** Các bài viết hướng dẫn quy trình vận hành giải đấu cộng đồng (Tournament Organizer Handbooks / Guides) từ các tổ chức esports hoặc nền tảng cộng đồng uy tín.
4. **Nguồn cấp 4 – Thảo luận cộng đồng công khai:** Các chủ đề thảo luận, hỏi đáp công khai trên diễn đàn (Reddit, diễn đàn game chính thức) phản ánh kinh nghiệm vận hành giải đấu thực tế của người tổ chức và người chơi.

### 4.2. Tiêu chí đánh giá chất lượng & tính hiện hành

- **Đánh giá tính hiện hành (Currency & Validity):** Không loại bỏ một nguồn chỉ vì thời điểm xuất bản đã quá 5 năm. Tính hợp lệ của nguồn được đánh giá dựa trên:
  1. _Thẩm quyền phát hành:_ Nguồn có thuộc đơn vị sở hữu nền tảng/trò chơi hoặc tổ chức có chuyên môn hay không.
  2. _Hiệu lực hiện hành:_ Tính năng hoặc điều lệ được mô tả có còn đang áp dụng hoặc có giá trị tham chiếu nghiệp vụ chuẩn mực hay không.
  3. _Tính minh bạch ngữ cảnh:_ Có xác định rõ thể thức thi đấu, quy mô hoặc phiên bản điều lệ áp dụng hay không.
- **Tiêu chí loại trừ:**
  - Bài viết quảng cáo tiếp thị thuần túy không mô tả cơ chế nghiệp vụ.
  - Nguồn ẩn danh, không có đường dẫn gốc hoặc không thể kiểm chứng đơn vị phát hành.
  - Tài liệu điều lệ cũ đã có phiên bản mới thay thế trực tiếp cho cùng một giải đấu/thể thức (trừ trường hợp dùng để đối chiếu lịch sử thay đổi luật).

### Nguyên tắc đánh giá thảo luận cộng đồng

Đối với các bài đăng và thảo luận công khai, cần áp dụng thêm các nguyên tắc:

- Chỉ xác định vai trò của người đăng khi họ trực tiếp công khai thông tin đó. Không tự suy luận người đăng là Organizer hoặc Player nếu chưa có căn cứ.
- Phân biệt trải nghiệm trực tiếp (First-hand Experience) với thông tin được kể lại hoặc suy đoán.
- Ghi nhận bối cảnh cụ thể nếu nguồn có đề cập: trò chơi, thể thức, quy mô giải đấu và thời điểm xảy ra.
- Một bài đăng phản ánh một trường hợp cá nhân, không chứng minh vấn đề đó phổ biến trong toàn bộ cộng đồng.
- Lượt tương tác, bình luận hoặc chia sẻ không được xem là bằng chứng đại diện thống kê cho người dùng.
- Phân biệt nội dung được nguồn mô tả trực tiếp với nhận định và suy luận của người phân tích.

Mọi kết luận tổng quát phải được diễn đạt phù hợp với phạm vi và độ tin cậy của nguồn tham khảo.

### 4.3. Quy chuẩn ghi nhận trích dẫn bắt buộc

Mọi nguồn tài liệu được sử dụng làm bằng chứng trong tệp `02-secondary-research.md` bắt buộc phải ghi nhận đầy đủ **6 trường thông tin** theo mẫu sau:

```markdown
- **[EVID-XX]**
- **Tên nguồn:** <Tiêu đề chính xác của tài liệu / bài viết>
- **URL:** <Đường dẫn đầy đủ tới nguồn>
- **Đơn vị phát hành:** <Tên tổ chức / công ty / nền tảng / tác giả công bố>
- **Ngày xuất bản / cập nhật:** <Ngày công bố hoặc cập nhật hiển thị trên tài liệu, hoặc ghi "Không rõ" nếu không có>
- **Ngày truy cập:** <DD/MM/YYYY>
- **Nội dung được sử dụng làm bằng chứng:** <Tóm tắt khách quan quy định / cơ chế / thông tin được trích xuất và bối cảnh áp dụng>
```

---

## 5. Khung phân loại dữ liệu & Quy trình trong Business Analysis

### 5.1. Phân loại mức độ xác thực thông tin (3 cấp độ)

Mọi nhận định trong tệp `03-problem-analysis.md` và `04-problem-statement-and-personas.md` phải được gắn một trong ba nhãn sau:

- **`[Documented Evidence]`**: Thông tin được trích xuất trực tiếp từ nguồn tài liệu đáp ứng tiêu chí ở Mục 4 và có mã tham chiếu `[EVID-XX]`.
- **`[Reasonable Assumption]`**: Suy luận logic có cơ sở từ cấu trúc nghiệp vụ hoặc sự kết nối các bằng chứng đã thu thập, nhưng chưa có dữ liệu đo lường trực tiếp từ người dùng.
- **`[Unverified Hypothesis]`**: Giả thuyết chưa có đủ bằng chứng tài liệu, cần được kiểm chứng thêm qua thực nghiệm hoặc thử nghiệm sản phẩm ở các giai đoạn tiếp theo.

### 5.2. Phân loại quy trình As-Is (3 cấp độ)

Khi mô tả hiện trạng quy trình tổ chức giải đấu (As-Is Process) qua 9 miền nghiệp vụ, tài liệu phân tích phải phân biệt rõ:

- **`[Documented Workflow]`**: Luồng nghiệp vụ được mô tả trực tiếp từng bước trong một nguồn tài liệu chính thức (ví dụ: quy trình tạo nhánh và báo cáo tỉ số được hướng dẫn trong tài liệu của Challonge hoặc Toornament).
- **`[Inferred Multi-tool Workflow]`**: Luồng nghiệp vụ được suy luận từ việc kết hợp nhiều công cụ độc lập (ví dụ: thu nhận đăng ký qua công cụ biểu mẫu, chia nhánh trên nền tảng bracket, trao đổi qua kênh chat), trong đó phải tách bạch phần nào đến từ tài liệu và phần nào là suy luận kết nối của người phân tích.
- **`[Illustrative Hypothetical Workflow]`**: Kịch bản quy trình giả định được xây dựng nhằm minh họa một tình huống sử dụng hoặc trường hợp biên (edge case) cụ thể để kiểm tra logic nghiệp vụ.

### 5.3. Quy chuẩn xây dựng Proto-personas

- Các chân dung người dùng trong tệp `04-problem-statement-and-personas.md` phải được đặt tên là **Proto-personas** và kèm ghi chú cảnh báo rõ ràng ở đầu mục rằng đây là **chân dung người dùng giả định** được tổng hợp từ tài liệu thứ cấp và phân tích nghiệp vụ, không phải kết quả phỏng vấn hay khảo sát người dùng thực tế.

---

## 6. Kế hoạch thực hiện & Deliverables Phase 1

Toàn bộ kết quả Phase 1 được lưu tại `docs/01-discovery/` theo 4 bước tuần tự:

| Tài liệu                               | Nội dung                                                  | Tiêu chí hoàn thành                             |
| -------------------------------------- | --------------------------------------------------------- | ----------------------------------------------- |
| `01-research-plan.md`                  | Mục tiêu, phạm vi, RQ và phương pháp nghiên cứu.          | Xác định đủ 9 miền nghiệp vụ và tiêu chí nguồn. |
| `02-secondary-research.md`             | Tổng hợp tài liệu và bằng chứng.                          | Có mã EVID, đủ thông tin nguồn và bối cảnh.     |
| `03-problem-analysis.md`               | Phân tích 9 miền nghiệp vụ và As-Is.                      | Phân loại đúng workflow và mức độ bằng chứng.   |
| `04-problem-statement-and-personas.md` | Problem Statement, Proto-personas và Solution Hypothesis. | Có căn cứ, phân biệt rõ bằng chứng và giả định. |

### Nguyên tắc nghiệm thu Phase 1

Phase 1 được xem là hoàn thành khi:

1. Hoàn thiện đầy đủ 4 tài liệu theo danh sách trên.
2. Các nhận định quan trọng có nguồn tham khảo hoặc được phân loại rõ mức độ tin cậy.
3. Phân tích được các quy trình nghiệp vụ chính của một giải đấu cộng đồng.
4. Xác định được những vấn đề có bằng chứng hỗ trợ và những giả định chưa được kiểm chứng.
5. Xây dựng được Problem Statement và Proto-personas phù hợp với kết quả nghiên cứu.
6. Ghi nhận các giới hạn nghiên cứu và những vấn đề cần tiếp tục xác minh.

### Ranh giới với Phase 2 – Product Research

Phase 1 tập trung vào Problem Discovery, nghiên cứu nghiệp vụ và xác định vấn đề.

Các nội dung sau được chuyển sang Phase 2:

- So sánh chi tiết tính năng giữa Toornament, Challonge và Battlefy.
- Đánh giá ưu điểm và hạn chế của từng nền tảng.
- Phân tích giao diện và trải nghiệm người dùng.
- Đánh giá Competitive Gap.
- Xác định điểm khác biệt và cơ hội phát triển của ArenaHub.

Sau khi hoàn thành 4 deliverables, tiến hành rà soát kết quả, cập nhật trạng thái các giả định và chuẩn bị đầu vào cho Phase 2 – Product Research.

**Lưu ý:** Không tự tạo dữ liệu khảo sát, phản hồi phỏng vấn hoặc số liệu thống kê. Những vấn đề chưa đủ bằng chứng phải được giữ nguyên trạng thái chưa kiểm chứng.

================================================================================

## FILE: docs\01-discovery\02-secondary-research.md

================================================================================

# Phase 1 – Problem Discovery: Secondary Research Evidence Log

- **Mã tài liệu:** `AH-DISC-002`
- **Tài liệu tham chiếu:** `01-research-plan.md` (`AH-DISC-001`)
- **Trạng thái:** Completed (25 EVIDs – Phủ đủ RQ-01 → RQ-13)
- **Cập nhật lần cuối:** 07/12/2026

---

## Bảng theo dõi độ phủ bằng chứng (RQ Coverage Tracker)

| Mã RQ     | Chủ đề nghiên cứu                              | Mã EVID đã gắn                                        | Trạng thái |
| :-------- | :--------------------------------------------- | :---------------------------------------------------- | :--------- |
| **RQ-01** | Tournament Creation & Participant Registration | `[EVID-01]`, `[EVID-02]`, `[EVID-03]`                 | Completed  |
| **RQ-02** | Team Management                                | `[EVID-04]`, `[EVID-05]`, `[EVID-06]`                 | Completed  |
| **RQ-03** | Bracket Generation & Match Scheduling          | `[EVID-07]`, `[EVID-08]`, `[EVID-09]`                 | Completed  |
| **RQ-04** | Result Submission & Result Verification        | `[EVID-10]`, `[EVID-11]`, `[EVID-12]`                 | Completed  |
| **RQ-05** | Dispute Resolution                             | `[EVID-13]`, `[EVID-14]`                              | Completed  |
| **RQ-06** | Tournament Updates                             | `[EVID-15]`                                           | Completed  |
| **RQ-07** | Generic vs. Game-specific Rules                | `[EVID-16]`                                           | Completed  |
| **RQ-08** | Clash of Clans – Điều lệ cụ thể                | `[EVID-17]`                                           | Completed  |
| **RQ-09** | Liên Quân Mobile – Điều lệ cụ thể              | `[EVID-18]`, `[EVID-19]`                              | Completed  |
| **RQ-10** | Tool Ecosystem & Workflow Variations           | `[EVID-20]`, `[EVID-21]`                              | Completed  |
| **RQ-11** | Documented Tournament Workflows                | `[EVID-22]` (kèm tổng hợp chéo `EVID-01` → `EVID-14`) | Completed  |
| **RQ-12** | Documented Operational Frictions               | `[EVID-23]`, `[EVID-24]` (kèm tổng hợp `EVID-06..22`) | Completed  |
| **RQ-13** | Potential Adoption Constraints                 | `[EVID-25]` (kèm tổng hợp `EVID-03, 05, 21, 24`)      | Completed  |

---

### 1. Phân bổ bằng chứng theo 4 cấp nguồn hợp lệ

- **Nguồn cấp 1 – Tài liệu chính thức của nền tảng giải đấu (`[EVID-01]` → `[EVID-16]` | 16 nguồn):**
  - **Toornament (7):** `[EVID-01]`, `[EVID-02]`, `[EVID-04]`, `[EVID-05]`, `[EVID-09]`, `[EVID-13]`, `[EVID-16]`
  - **Challonge (5):** `[EVID-03]`, `[EVID-07]`, `[EVID-11]`, `[EVID-14]`, `[EVID-15]`
  - **Battlefy (4):** `[EVID-06]`, `[EVID-08]`, `[EVID-10]`, `[EVID-12]`
- **Nguồn cấp 2 – Điều lệ & Luật thi đấu chính thức (`[EVID-17]` → `[EVID-19]` | 3 nguồn):**
  - **Supercell – Clash of Clans (1):** `[EVID-17]`
  - **Garena – Liên Quân Mobile (2):** `[EVID-18]`, `[EVID-19]`
- **Nguồn cấp 3 – Cẩm nang hướng dẫn tổ chức giải đấu (`[EVID-20]` → `[EVID-22]` | 3 nguồn):**
  - **YouthGeekers (1):** `[EVID-20]`
  - **GamerPlug (1):** `[EVID-21]`
  - **Brackify Docs (1):** `[EVID-22]`
- **Nguồn cấp 4 – Thảo luận cộng đồng công khai & Tài liệu bổ trợ (`[EVID-23]` → `[EVID-25]` | 3 nguồn):**
  - **Cộng đồng `r/esports` trên Reddit (2):** `[EVID-23]`, `[EVID-24]`
  - **Lifecycle Architect – Phân tích sản phẩm bổ trợ (1):** `[EVID-25]`

### 2. Đánh giá tính hiện hành & ngữ cảnh áp dụng (Theo Mục 4.2)

- **Các nguồn cấp 1 có mốc cập nhật trên 5 năm (`[EVID-04]`, `[EVID-07]`, `[EVID-13]`):** Được giữ lại theo Nguyên tắc #8 của `01-research-plan.md` vì đều thuộc Knowledge Base chính thức đang hoạt động của Toornament và Challonge, mô tả các quy tắc nghiệp vụ cốt lõi vẫn còn hiệu lực (cấu hình `Min/Max` đội hình, nguyên tắc toán học dồn suất `BYE` về lũy thừa của 2, và luồng trạng thái khiếu nại `unvalidated` → `definitive report`).
- **Các nguồn cấp 2 gắn với ngữ cảnh điều lệ cụ thể (`[EVID-17]`, `[EVID-18]`, `[EVID-19]`):**
  - `[EVID-17]`: Áp dụng cho thể thức **5v5 Clan War (Friendly War)**, cấp độ **Town Hall 16**, điều lệ **Clash of Clans World Championship 2024** (Supercell).
  - `[EVID-18]`: Áp dụng cho giải bán chuyên **Đấu Trường Danh Vọng Series B** (Garena Việt Nam, ban hành **04/07/2023**), thể thức `BO3 / BO5 / BO7` áp dụng luật Cấm-Chọn Quốc tế (Global Ban-Pick).
  - `[EVID-19]`: Áp dụng cho giải cộng đồng **Tứ Phương Đại Chiến – Thập Kỷ Hội Ngộ** (Garena Việt Nam, công bố **15/09/2026**), thể thức `BO3 / BO5` Cấm-Chọn Quốc tế kết hợp giám sát video call từ xa.
- **Rà soát xác minh vai trò người đăng ở Nguồn cấp 4 (`[EVID-23]`, `[EVID-24]`):**
  - Trong `[EVID-23]`, tác giả bài đăng (`followteaser`) đặt câu hỏi dưới góc độ người chuẩn bị tổ chức giải đầu tiên; các tài khoản bình luận (`Least-Movie-4045`, `matchupselect-gaming`) chia sẻ kinh nghiệm vận hành giải nhỏ trên Discord nhưng **không công khai chức danh chính thức**, do đó chỉ ghi nhận nội dung tình huống được mô tả trực tiếp mà không gán nhãn vai trò mặc định.
  - Trong `[EVID-24]`, tài khoản `_Richter_Belmont_` **trực tiếp công khai** vai trò người tổ chức giải định kỳ hàng tuần (`run weeklies/locals`); tài khoản `ClassyChris23` chia sẻ góc nhìn sử dụng công cụ nhưng không công khai vai trò quản trị giải đấu.

## Nhóm A: Quy trình nghiệp vụ qua 9 miền vòng đời giải đấu

### RQ-01: Tournament Creation & Participant Registration

_(Mục tiêu: Khởi tạo/cấu hình giải, các hình thức đưa người tham gia vào giải, điều kiện/duyệt đăng ký & xác nhận hiện diện)_

- **[EVID-01]**
  - **Tên nguồn:** Organize your First Tournament | Toornament
  - **URL:** https://help.toornament.com/starter/your-first-tournament
  - **Đơn vị phát hành:** Toornament (Toornament Knowledge Base)
  - **Ngày xuất bản / cập nhật:** Xuất bản 09/08/2017; cập nhật gần nhất 03/09/2024 (theo metadata của trang; trang chỉ hiển thị mốc tương đối "Updated 2 years ago").
  - **Ngày truy cập:** 06/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu hướng dẫn quy trình cơ bản để Organizer khởi tạo, công bố và đưa người tham gia vào một giải đấu trên Toornament:
    - **Khởi tạo dự án và giải đấu:** Organizer đăng nhập vào Organizer Dashboard, tạo một Project mới bằng cách nhập tên dự án, sau đó tạo Tournament mới trong Project. Hệ thống hỗ trợ phân quyền nhiều Administrator cùng quản lý.
    - **Lựa chọn cấu trúc thi đấu:** Organizer chọn cấu trúc giải đấu (ví dụ: League, Swiss System hoặc chia nhiều Groups rồi đưa đội đủ điều kiện vào Bracket) tùy theo số lượng Participant và cách thức thi đấu.
    - **Công bố và chia sẻ giải đấu:** Organizer có thể chọn chế độ **Publish** (công khai để người chơi tìm thấy và gửi đăng ký) hoặc giữ giải ở chế độ **Private**. Việc chia sẻ thực hiện qua 3 cách: nhúng widget vào website, gửi liên kết trang công khai của giải, hoặc gửi liên kết trang đăng ký (nằm ở menu Registrations). Tài liệu lưu ý nếu dùng quy trình tự đăng ký thì phải chia sẻ liên kết sớm trước khi giải bắt đầu.
    - **Hai phương thức đưa người tham gia vào giải:** (1) Mở cổng đăng ký để người chơi tự gửi đơn; hoặc (2) Organizer tự tạo Participant trực tiếp trong giải (cần nhập email tài khoản Toornament nếu muốn người chơi sử dụng đầy đủ tính năng nền tảng).
    - **Giới hạn thông tin của nguồn:** Không mô tả chi tiết cấu hình giới hạn số lượng đăng ký, thời điểm mở/đóng đăng ký, quy trình duyệt/từ chối đơn và cơ chế Waitlist.
  - **RQ liên quan:** RQ-01, RQ-11 (một phần)
  - **Miền nghiệp vụ:** Tournament Creation, Participant Registration
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Làm rõ luồng khởi tạo giải đấu theo phân cấp (Project → Tournament), chế độ hiển thị (Public/Private) và hai con đường tiếp nhận người tham gia (tự đăng ký qua liên kết vs. Organizer nhập trực tiếp).

- **[EVID-02]**
  - **Tên nguồn:** Manage your Registrations | Toornament
  - **URL:** https://help.toornament.com/organizer/manage-your-registrations
  - **Đơn vị phát hành:** Toornament (Toornament Knowledge Base)
  - **Ngày xuất bản / cập nhật:** Xuất bản 09/08/2017; cập nhật gần nhất 25/09/2025 (theo metadata của trang; trang chỉ hiển thị mốc tương đối "Updated 1 year ago").
  - **Ngày truy cập:** 06/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả cách Organizer cấu hình, kiểm soát điều kiện và xét duyệt đơn đăng ký tham gia giải đấu:
    - **Cấu hình cổng đăng ký:** Tại **Settings → Registration**, Organizer bật chức năng đăng ký, thiết lập thời điểm mở và kết thúc đăng ký (Opening and Ending Dates), đặt giới hạn số lượng đăng ký (Limit the Number of Registrations) và có thể bật chế độ tự động chấp nhận đơn đăng ký.
    - **Thiết lập điều kiện tham gia (Restrictions):** Với giải đồng đội, Organizer có thể bắt buộc chỉ sử dụng **Permanent Teams** (đội đã tồn tại sẵn trên nền tảng cùng đầy đủ thành viên, không cho tạo đội tạm chỉ cho giải đó). Với cá nhân, có thể đặt điều kiện dựa trên thông tin **Country** và **Birthdate** từ tài khoản người chơi (các trường dùng làm điều kiện bắt buộc phải cấu hình là Required).
    - **Thu thập thông tin & Tùy biến thông báo:** Organizer có thể thêm Custom Fields ở cấp Team và/hoặc Player (ví dụ: In-Game Name), đặt thông điệp đầu trang đăng ký, tùy chỉnh nội dung email chấp nhận (Acceptance) hoặc từ chối (Refusal), và bật email thông báo khi có đơn đăng ký mới.
    - **Tiếp nhận và duyệt đơn:** Organizer truy cập **Registrations → List**, lọc các đơn ở trạng thái **Pending** và thực hiện duyệt/từ chối từng đơn hoặc xử lý hàng loạt. Participant nhận email tự động khi gửi đơn và khi trạng thái đơn thay đổi.
    - **Giới hạn thông tin của nguồn:** Không mô tả chi tiết cơ chế Waitlist độc lập hoặc quy tắc ưu tiên giữa các đơn đang ở trạng thái Pending khi vượt quá giới hạn số lượng.
  - **RQ liên quan:** RQ-01, RQ-02 (một phần), RQ-11 (một phần)
  - **Miền nghiệp vụ:** Tournament Creation, Participant Registration
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Cung cấp bằng chứng đầy đủ về vòng đời xét duyệt đơn đăng ký (`Pending` → `Accepted/Refused`), cơ chế ràng buộc điều kiện đầu vào theo dữ liệu hồ sơ người chơi/đội tuyển và thông báo trạng thái tự động.

- **[EVID-03]**
  - **Tên nguồn:** Participant Management | Challonge
  - **URL:** https://kb.challonge.com/en/article/participant-management-1m6ooqe/
  - **Đơn vị phát hành:** Challonge (Challonge Knowledge Base / Help Center)
  - **Ngày xuất bản / cập nhật:** 14/10/2024 (cập nhật; hiển thị cuối bài)
  - **Ngày truy cập:** 06/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả mô hình quản lý và đưa người tham gia vào giải đấu của Challonge, đặc biệt trong trường hợp Organizer chủ động kiểm soát danh sách:
    - **Mô hình không yêu cầu tài khoản (Display Name):** Bên cạnh trang đăng ký công khai (sign-up page), Organizer có thể nhập trực tiếp **Display Name** (tên hiển thị tùy chỉnh cho cá nhân hoặc đội) để tự quản lý nhánh đấu mà không yêu cầu người chơi tạo tài khoản Challonge (tuy nhiên một số tính năng như community rating sẽ không khả dụng).
    - **Mời theo tài khoản & Nhập hàng loạt (Bulk Add):** Organizer có thể mời trực tiếp qua **Email** hoặc **Username** (người được mời nhận thông báo qua trang Notifications và email), hoặc dùng **Bulk Add** để nhập danh sách nhiều người/đội cùng lúc (mỗi dòng một mục theo 3 định dạng: `Display Name`, `Display Name + Username`, hoặc `Display Name + Email`).
    - **Điều chỉnh danh sách tham gia:** Trước và trong giải, Organizer có thể **Edit** (đổi tên hiển thị), **Substitute** (thay thế một đơn vị tham gia bằng Display Name khác hoặc tài khoản khác), hoặc **Remove** (xóa khỏi giải / ghi nhận bỏ cuộc).
    - **Giới hạn thông tin của nguồn:** Không mô tả quy trình cấu hình trang sign-up, cơ chế duyệt đơn tự đăng ký của người chơi hay danh sách chờ (waiting list).
  - **RQ liên quan:** RQ-01, RQ-02 (một phần), RQ-03 (một phần)
  - **Miền nghiệp vụ:** Participant Registration, Team Management
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Bổ sung góc nhìn nghiệp vụ quan trọng cho các giải đấu cộng đồng quy mô nhỏ: cơ chế nhập danh sách linh hoạt (`Display Name` / `Bulk Add`) giúp Organizer vận hành giải nhanh mà không bắt buộc toàn bộ người chơi phải đăng ký tài khoản trên nền tảng.

### RQ-02: Team Management

_(Mục tiêu: Quản lý đơn vị đội tuyển, quy mô đội hình chính/dự bị, vai trò đội trưởng & thay đổi nhân sự)_

- **[EVID-04]**
  - **Tên nguồn:** How can i change the size of teams? | Toornament
  - **URL:** https://help.toornament.com/faq/how-can-i-change-the-size-of-teams
  - **Đơn vị phát hành:** Toornament (Toornament Knowledge Base)
  - **Ngày xuất bản / cập nhật:** Không rõ (trang chỉ hiển thị mốc tương đối "Updated 6 years ago", không có ngày cụ thể).
  - **Ngày truy cập:** 06/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả cách Organizer cấu hình quy mô đội hình (Team Roster Size) cho một giải đấu đồng đội:
    - **Thiết lập giới hạn thành viên:** Organizer truy cập **Settings → Participant** để cấu hình số lượng thành viên tối thiểu (**Minimum**) và tối đa (**Maximum**) cho mỗi đội.
    - **Vị trí thành viên tùy chọn (Optional Players):** Khoảng chênh lệch giữa giá trị tối đa và tối thiểu tạo thành các vị trí tùy chọn trong đội hình. Các vị trí này có thể được sử dụng cho người chơi thay thế/dự bị (**Stand-Ins**) hoặc Huấn luyện viên (**Coach**).
    - **Giới hạn thông tin của nguồn:** Tài liệu không mô tả quy trình thêm, xóa hoặc thay thế thành viên sau khi đăng ký; không trình bày quyền hạn của Đội trưởng (Captain), quy trình chốt đội hình thi đấu chính thức từng trận hoặc giới hạn thay người trong lúc giải đang diễn ra.
  - **RQ liên quan:** RQ-02
  - **Miền nghiệp vụ:** Team Management
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Xác nhận mô hình cấu hình quy mô đội tuyển linh hoạt bằng ngưỡng `Min/Max` thay vì một con số cố định, giúp tách bạch nhóm thành viên thi đấu chính thức với nhóm dự bị/ban huấn luyện.

- **[EVID-05]**
  - **Tên nguồn:** Participants' Custom Fields | Toornament
  - **URL:** https://help.toornament.com/organizer/participants-custom-fields
  - **Đơn vị phát hành:** Toornament (Toornament Knowledge Base)
  - **Ngày xuất bản / cập nhật:** Xuất bản 09/08/2017; cập nhật gần nhất 02/11/2022 (theo metadata của trang; trang chỉ hiển thị mốc tương đối "Updated 3 years ago").
  - **Ngày truy cập:** 06/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả cơ chế quản lý thuộc tính thông tin định danh ở cả cấp đội tuyển và từng thành viên:
    - **Phân cấp dữ liệu Team và Player:** Tại **Organizer Dashboard → Settings → Participants → Team/Player Custom Fields**, Organizer có thể tạo các trường thông tin áp dụng chung cho cả đội (Team) hoặc áp dụng riêng cho từng thành viên trong đội (Player), với trạng thái bắt buộc (**Required**) hoặc tùy chọn (**Optional**).
    - **Định danh trò chơi & liên lạc:** Nhóm trường tiêu chuẩn (**Standard**) hỗ trợ thu thập `Discord ID`, `In-game IDs` (như Steam, Xbox Live, Nintendo ID, PlayStation Network), `Full Name`, `Country`, `Birth Date`, `Address`, `Opt-in`. Nhóm trường tiếp thị (**Marketing**, từ gói Pro) hỗ trợ `Custom`, `Checkbox`, `Website`, `Social Networks`.
    - **Kiểm soát hiển thị & ràng buộc đăng ký:** Các trường có thể đặt chế độ **Private** (mặc định) hoặc **Public** (hiển thị trên trang công khai của Participant và Participant Dashboard). Nếu thiếu trường `Required`, hệ thống ngăn hoàn tất đăng ký.
    - **Giới hạn thông tin của nguồn:** Không mô tả cơ chế xác thực tính chính xác của `Discord ID`/`In-game IDs`, không mô tả phân quyền chỉnh sửa giữa đội trưởng và thành viên, và không mô tả việc đồng bộ dữ liệu với nền tảng game bên ngoài.
  - **RQ liên quan:** RQ-02, RQ-01 (một phần), RQ-13 (một phần)
  - **Miền nghiệp vụ:** Team Management, Participant Registration
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Làm rõ cấu trúc dữ liệu hai tầng (`Team` và `Team Member / Player`) cần thiết trong giải đấu đa trò chơi, đặc biệt là nhu cầu lưu trữ `In-game ID` và kênh liên lạc (`Discord ID`) gắn với từng thành viên.

- **[EVID-06]**
  - **Tên nguồn:** Team-Based Tournament Join Flow | Battlefy Help Center
  - **URL:** https://help.battlefy.com/en/articles/5749112-team-based-tournament-join-flow
  - **Đơn vị phát hành:** Battlefy (Battlefy Help Center)
  - **Ngày xuất bản / cập nhật:** 20/11/2024
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả quy trình đăng ký và quản lý đội hình từ phía người chơi/đội tuyển trong một giải đấu đồng đội trên Battlefy:
    - **Tạo đội hoặc chọn đội sẵn có:** Người chơi chọn **Join as a Team** trong mục Player Guide (hoặc **Join** trên di động), xác nhận nắm rõ quy định giải đấu, sau đó chọn một đội đã tạo sẵn cho đúng tựa game của giải hoặc nhấn **Create a New Team** (nhập thông tin hiển thị của đội và nhấn **Confirm Team**).
    - **Mời đồng đội & Cơ chế Auto-Join:** Khi đội mới tạo hoặc chưa đủ quân số tối thiểu, hệ thống cung cấp liên kết mời (**invite link**) trong luồng đăng ký; đồng đội truy cập liên kết và điền thông tin cá nhân để gia nhập đội. Trên trang giải đấu hiển thị số lượng thành viên còn thiếu và tùy chọn **Auto-Join** để tự động hoàn tất đăng ký ngay khi đội đạt đủ số lượng yêu cầu.
    - **Quản lý đội hình & Khóa thay đổi khi giải bắt đầu:** Trong suốt giải đấu, đội được phép tự do luân chuyển sử dụng các thành viên thuộc danh sách đăng ký đang hoạt động (**active registered roster members**), bao gồm cả thành viên chính thức (**starters**) và dự bị (**substitutes**) giữa các trận đấu, nhưng **không được phép thay đổi danh sách roster hoặc sử dụng thành viên không hoạt động (inactive members)** trong trận. Khi giải đấu đã bắt đầu, người chơi cũng không thể tự sửa thông tin đăng ký (như `In-Game Name`); nếu muốn cập nhật phải rời giải (**Unjoin**) và đăng ký lại hoặc nhờ Organizer chỉnh sửa trực tiếp.
    - **Giới hạn thông tin của nguồn:** Tài liệu không mô tả chi tiết thao tác chuyển đổi trạng thái thành viên giữa `Active` và `Inactive` trên giao diện quản lý đội, cũng không mô tả quy trình chuyển quyền Đội trưởng (Captain).
  - **RQ liên quan:** RQ-02, RQ-01 (một phần)
  - **Miền nghiệp vụ:** Team Management, Participant Registration
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Hoàn thiện bức tranh nghiệp vụ quản lý đội tuyển từ góc nhìn người chơi: luồng tạo đội, mời thành viên qua liên kết, điều kiện đủ quân số tối thiểu để kích hoạt tham gia (`Auto-Join`), cơ chế luân chuyển `Starters/Substitutes` trong tập `Active Roster` và quy tắc khóa danh sách thành viên khi giải bắt đầu.

### RQ-03: Bracket Generation & Match Scheduling

_(Mục tiêu: Quy tắc chia nhánh tổng quát, xử lý số lượng lẻ/BYE, seeding & lập lịch trận đấu)_

- **[EVID-07]**
  - **Tên nguồn:** Why Some Participants Go Straight to Round 2 | Challonge
  - **URL:** https://kb.challonge.com/en/article/why-some-participants-go-straight-to-round-2-1r639q3/
  - **Đơn vị phát hành:** Challonge (Challonge Knowledge Base / Help Center)
  - **Ngày xuất bản / cập nhật:** 08/03/2019 (cập nhật; hiển thị cuối bài — giữ giá trị tham chiếu theo Nguyên tắc #8 vì mô tả quy tắc toán học chuẩn của nhánh loại trực tiếp).
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu giải thích nguyên tắc tổng quát khi sinh nhánh đấu loại trực tiếp (Single Elimination và Double Elimination) với số lượng người tham gia bất kỳ:
    - **Điều kiện phát sinh suất miễn đấu (BYE):** Trong nhánh loại trực tiếp, nếu tổng số người/đội tham gia không phải là lũy thừa của 2 ($2, 4, 8, 16, 32, \dots$), một số người tham gia sẽ bỏ qua vòng 1 và đi thẳng vào vòng 2 (nhận suất **BYE**).
    - **Cơ chế cân bằng nhánh từ vòng 2:** Thay vì tạo cặp đấu thiếu đối thủ ở vòng 1, hệ thống tổ chức một vòng sơ loại ban đầu cho nhóm hạt giống thấp hơn để đưa số lượng người tham gia về lũy thừa của 2 ở vòng kế tiếp (ví dụ với 5 người: vòng 1 chỉ diễn ra trận `4 vs 5`, người thắng tiến vào vòng 2 cùng với 1, 2 và 3 để tạo thành nhánh cân bằng 4 người).
    - **Giới hạn thông tin của nguồn:** Không trình bày công thức tổng quát cho mọi kích thước nhánh đấu và không mô tả quy tắc xử lý số lượng lẻ ở các thể thức vòng tròn (Round Robin) hay Swiss.
  - **RQ liên quan:** RQ-03, RQ-11 (một phần)
  - **Miền nghiệp vụ:** Bracket Generation
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Xác nhận quy tắc nghiệp vụ cốt lõi khi tự động sinh nhánh Single Elimination cho số lượng đội lẻ ($N \neq 2^k$): dồn các suất BYE ở vòng đầu để đưa nhánh đấu về cấu trúc chuẩn $2^n$ từ vòng thứ hai.

- **[EVID-08]**
  - **Tên nguồn:** What is a BYE? | Battlefy Help Center
  - **URL:** https://help.battlefy.com/en/articles/8987347-what-is-a-bye
  - **Đơn vị phát hành:** Battlefy (Battlefy Help Center)
  - **Ngày xuất bản / cập nhật:** 27/03/2024
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu bổ sung quy tắc kiểm soát suất miễn đấu (BYE) của Organizer trong quá trình chia nhánh:
    - **Định nghĩa & tính bắt buộc:** BYE là cơ chế một đội tự động tiến vào vòng tiếp theo mà không cần thi đấu ở vòng trước đó; cơ chế này là bắt buộc khi nhánh đấu không phải nhánh hoàn chỉnh ($4, 8, 16, 32, 64\dots$ đội).
    - **Mối liên hệ giữa Seeding và BYE:** Organizer không thể xóa bỏ các suất BYE khi số đội lẻ, nhưng có thể kiểm soát đội nào nhận BYE thông qua việc xếp hạt giống (seeding); theo quy tắc của hệ thống, các suất BYE luôn được ưu tiên cấp cho các hạt giống cao nhất (**higher seeds first**).
    - **Giới hạn thông tin của nguồn:** Không mô tả chi tiết sơ đồ ghép cặp các vòng tiếp theo sau vòng 1.
  - **RQ liên quan:** RQ-03
  - **Miền nghiệp vụ:** Bracket Generation
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Làm rõ mối ràng buộc nghiệp vụ giữa hai thao tác: Organizer xếp thứ tự hạt giống (`Seeding` — xem thêm `[EVID-03]`) và hệ thống tự động phân bổ suất `BYE` cho nhóm hạt giống đứng đầu.

- **[EVID-09]**
  - **Tên nguồn:** How do i schedule my Tournament? | Toornament Knowledge Base
  - **URL:** https://help.toornament.com/faq/how-do-i-schedule-my-tournament
  - **Đơn vị phát hành:** Toornament (Toornament Knowledge Base)
  - **Ngày xuất bản / cập nhật:** 01/09/2023 (theo metadata của trang; trang hiển thị mốc tương đối "Updated 3 years ago").
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả cách thức lập lịch thi đấu tổng quát trên nền tảng giải đấu:
    - **Tự động tổng hợp lịch từ cấp độ trận đấu:** Lịch thi đấu của toàn giải được tự động hình thành khi Organizer gán ngày và giờ cho các trận đấu.
    - **Lập lịch đơn lẻ hoặc hàng loạt:** Organizer có thể mở từng trận tại menu **Matches → Info** để nhập thời gian thi đấu (**Scheduled Date**), hoặc dùng bộ lọc tại menu **Match Overview** để chọn nhiều trận cùng lúc (ví dụ theo vòng đấu) và thiết lập lịch hàng loạt.
    - **Ràng buộc múi giờ:** Thời gian thi đấu của các trận phải tuân theo múi giờ đã cấu hình chung cho giải đấu (**Tournament's Timezone**).
    - **Giới hạn thông tin của nguồn:** Không mô tả cơ chế tự động tính giãn cách giờ giữa các vòng đấu, không đề cập thời hạn chót (deadline) tự động xử thua khi quá giờ hoặc cơ chế hai đội tự hẹn giờ thi đấu.
  - **RQ liên quan:** RQ-03, RQ-11 (một phần)
  - **Miền nghiệp vụ:** Match Scheduling
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Cho thấy mô hình lập lịch linh hoạt ở cấp độ trận đấu (hỗ trợ cả gán giờ từng trận lẫn gán hàng loạt theo bộ lọc vòng đấu) gắn với múi giờ chuẩn của giải.

### RQ-04: Result Submission & Result Verification

_(Mục tiêu: Cơ chế nộp tỉ số, đính kèm bằng chứng & xác nhận kết quả)_

- **[EVID-10]**
  - **Tên nguồn:** Game Day Guide - Match Page | Battlefy Help Center
  - **URL:** https://help.battlefy.com/en/articles/4662216-game-day-guide-match-page
  - **Đơn vị phát hành:** Battlefy (Battlefy Help Center)
  - **Ngày xuất bản / cập nhật:** 20/11/2024
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả quy trình người chơi xác nhận sẵn sàng trận đấu, báo cáo kết quả và cơ chế xác nhận chéo từ đối thủ trên Match Page:
    - **Check-in cấp độ trận đấu (Match Check-in):** Nếu Organizer bật tính năng này, người chơi truy cập Match Page qua thông báo trận đấu (`Go to Match`) và nhấn nút **I'm Ready** trước khi đồng hồ đếm ngược kết thúc; nếu đối thủ không sẵn sàng đúng hạn, hệ thống tự động xử thua đối thủ và đẩy người chơi đi tiếp.
    - **Báo cáo kết quả từng ván đấu:** Sau khi thi đấu, người chơi nhấn **Report Score** → **Report Score Game 1**, chọn đội thắng và lặp lại thao tác cho từng ván của loạt trận.
    - **Xác nhận chéo & Tự động xác nhận (Auto-accept):** Nếu Organizer cấu hình yêu cầu đối thủ xác nhận tỉ số, hệ thống hiển thị một đồng hồ đếm ngược ngay sau khi điểm được nhập. Người báo cáo chờ đối thủ xác nhận (**confirm**) hoặc phản đối (**dispute**); nếu hết thời gian đếm ngược mà đối thủ không phản hồi, tỉ số được **tự động chấp nhận (accepted automatically)**.
    - **Giới hạn thông tin của nguồn:** Tài liệu khuyến nghị người chơi lưu ảnh/video chiến thắng để cung cấp trong Match Chat khi phát sinh tranh chấp, nhưng không mô tả giao diện tải tệp bằng chứng trực tiếp trong biểu mẫu nhập tỉ số.
  - **RQ liên quan:** RQ-04, RQ-05 (một phần), RQ-11 (một phần)
  - **Miền nghiệp vụ:** Result Submission, Result Verification
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Cung cấp bằng chứng đầy đủ về luồng tự báo cáo kết quả của người chơi kết hợp cơ chế xác nhận chéo có giới hạn thời gian (`Confirm / Dispute / Auto-accept on timeout`), giúp giảm tải thao tác duyệt tay cho Organizer.

- **[EVID-11]**
  - **Tên nguồn:** How To Upload Match Attachments & Report Scores | Challonge
  - **URL:** https://kb.challonge.com/en/article/how-to-upload-match-attachments-report-scores-47g9zp/
  - **Đơn vị phát hành:** Challonge (Challonge Knowledge Base / Help Center)
  - **Ngày xuất bản / cập nhật:** 19/12/2025 (cập nhật; hiển thị cuối bài)
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả quy trình người tham gia tải bằng chứng hình ảnh và nộp điểm số trận đấu:
    - **Đính kèm tệp bằng chứng:** Khi Organizer bật tùy chọn `Match Attachments`, người tham gia tải hình ảnh chứng minh kết quả vào mục **Attachments**, có thể nhập thêm mô tả giải thích và nhấn **Submit**.
    - **Nhập tỉ số & xác nhận đội thắng:** Sau khi tải tệp đính kèm, người tham gia chuyển sang mục **Report Scores** để nhập điểm số cho từng đội, sử dụng các tùy chọn như **Add A Set** (thêm ván/set đấu) và **Verify The Winner** trước khi nhấn **Submit**.
    - **Giới hạn thông tin của nguồn:** Không nêu rõ ai là người kiểm duyệt tệp đính kèm, không mô tả cơ chế đối thủ xác nhận chéo hay quy trình xử lý khi tệp đính kèm không khớp với điểm số đã nhập.
  - **RQ liên quan:** RQ-04, RQ-11 (một phần)
  - **Miền nghiệp vụ:** Result Submission
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Làm rõ cấu trúc dữ liệu nộp kết quả gồm hai thành phần gắn liền nhau: tệp bằng chứng đính kèm kèm ghi chú (`Evidence Attachment + Description`) và dữ liệu tỉ số theo từng đội/từng set đấu.

- **[EVID-12]**
  - **Tên nguồn:** How do I Manually report a score as an Organizer? | Battlefy Help Center
  - **URL:** https://help.battlefy.com/en/articles/2616733-how-do-i-manually-report-a-score-as-an-organizer
  - **Đơn vị phát hành:** Battlefy (Battlefy Help Center)
  - **Ngày xuất bản / cập nhật:** 19/05/2024
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả quy trình Organizer kiểm tra bằng chứng, tự nhập hoặc đặt lại kết quả trận đấu:
    - **Kiểm tra thông tin & bằng chứng trên Match Page:** Organizer mở Match Page (từ Bracket hoặc từ mục Match Dispute) để xem số vòng, số trận, tên đội, `In-game Name` của người chơi và ảnh chụp bằng chứng do người chơi cung cấp, sau đó nhấn **Change Score**.
    - **Nhập điểm cấp ván hoặc cấp trận & Ràng buộc thể thức:** Organizer nhập điểm cho từng ván (**Report Game 1 Score**, lặp lại theo số ván) hoặc nhập tổng tỉ số ở cấp trận đấu (**Match level**) nếu không ghi nhận chỉ số từng ván. Hệ thống kiểm tra tính hợp lệ của tỉ số theo thể thức `Best of N` (ví dụ: với trận Best of 3, hệ thống chỉ chấp nhận `2-0` hoặc `2-1` và báo lỗi nếu nhập `3-0`).
    - **Đặt lại kết quả (Reset):** Nếu người chơi đã báo cáo kết quả nhưng Organizer cần nhập lại, Organizer nhấn **Report Score** và chọn **Reset** ở góc dưới bên trái để đưa trận đấu về trạng thái ban đầu (nếu bật Match Check-in, hai bên phải check-in lại để tự báo cáo hoặc Organizer tự nhập thay).
    - **Giới hạn thông tin của nguồn:** Không mô tả cơ chế lưu lịch sử chỉnh sửa (audit log) sau khi Organizer đặt lại hoặc thay đổi kết quả.
  - **RQ liên quan:** RQ-04, RQ-07 (một phần)
  - **Miền nghiệp vụ:** Result Verification
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Xác nhận vai trò can thiệp của Organizer trong việc đối chiếu ảnh bằng chứng, ghi nhận tỉ số ở hai cấp độ (`Game-level` và `Match-level`), kiểm tra ràng buộc logic tỉ số theo `Best-of-N` và thao tác `Reset` trận đấu.

### RQ-05: Dispute Resolution

_(Mục tiêu: Xử lý mâu thuẫn kết quả, bỏ cuộc/vắng mặt & quy trình phân xử)_

- **[EVID-13]**
  - **Tên nguồn:** Participant Match Reporting | Toornament Knowledge Base
  - **URL:** https://help.toornament.com/match/participant-match-reporting
  - **Đơn vị phát hành:** Toornament (Toornament Knowledge Base)
  - **Ngày xuất bản / cập nhật:** 05/02/2020 (theo metadata của trang; trang hiển thị mốc tương đối "Updated 6 years ago").
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả quy trình phát sinh tranh chấp tỉ số giữa hai bên thi đấu và cơ chế trọng tài/Organizer phân xử trên Toornament:
    - **Khởi tạo tranh chấp (Match Dispute):** Sau khi một người tham gia gửi báo cáo kết quả, đối thủ có thể kiểm tra báo cáo ban đầu trên bảng điều khiển của mình; nếu phát hiện sai sót hoặc không đồng ý với kết quả, đối thủ nhấn **Dispute** và nhập báo cáo tỉ số của riêng mình.
    - **Trạng thái tạm treo (`unvalidated`):** Ngay khi có khiếu nại, trận đấu tự động chuyển sang trạng thái **unvalidated** cho đến khi quản trị viên (Admin) đưa ra quyết định.
    - **Phân xử & Kết quả quyết định (`Definitive Report`):** Organizer nhận thông báo tranh chấp (**Dispute Notification**) trên Match Dashboard, xem xét đồng thời cả hai báo cáo và có thể **đóng tranh chấp** hoặc nhập báo cáo của chính mình làm **kết quả quyết định (definitive report)**. Người tham gia không thể tiếp tục gửi khiếu nại đối với quyết định của Admin, tuy nhiên Admin vẫn có thể chỉnh sửa lại kết quả này sau đó nếu cần.
    - **Giới hạn thông tin của nguồn:** Tài liệu không quy định tiêu chí đánh giá bằng chứng, định dạng tệp chứng minh bắt buộc, thời hạn phản hồi tranh chấp hay nhật ký lưu vết các quyết định phân xử.
  - **RQ liên quan:** RQ-05, RQ-04 (một phần), RQ-11 (một phần)
  - **Miền nghiệp vụ:** Dispute Resolution, Result Verification
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Xác định rõ mô hình trạng thái trận đấu khi có mâu thuẫn (`Reported` → `Disputed / Unvalidated` → `Admin Definitive Decision`), tách bạch quyền khiếu nại hai chiều của người chơi với quyền chốt kết quả cuối cùng của Organizer.

- **[EVID-14]**
  - **Tên nguồn:** How to Report & Indicate Forfeits by Removing Participants | Challonge
  - **URL:** https://kb.challonge.com/en/article/how-to-report-indicate-forfeits-by-removing-participants-vsb6tt/
  - **Đơn vị phát hành:** Challonge (Challonge Knowledge Base / Help Center)
  - **Ngày xuất bản / cập nhật:** 18/12/2025 (cập nhật; hiển thị cuối bài)
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả cách thức Organizer ghi nhận và xử lý trường hợp người chơi hoặc đội tuyển bỏ cuộc (Forfeit) trong quá trình diễn ra giải đấu:
    - **Thao tác ghi nhận bỏ cuộc:** Tại tab **Participants**, Organizer tìm cá nhân hoặc đội tuyển bỏ cuộc và thực hiện xóa (**Remove**) khỏi giải đấu, sau đó xác nhận hộp thoại cảnh báo rằng tất cả các trận đấu đang mở của đối tượng này sẽ được tính là **Forfeit**.
    - **Cập nhật nhánh đấu tự động:** Sau khi xác nhận, tên của người/đội bỏ cuộc bị gạch ngang (**stricken**) trực tiếp trên nhánh đấu (bracket) và đối thủ được tự động đẩy đi tiếp vào vòng sau mà không cần nhập điểm số trận đấu.
    - **Giới hạn thông tin của nguồn:** Cơ chế xóa khỏi tab Participants áp dụng bỏ cuộc cho toàn bộ các trận đang mở của đối tượng trong giải (chưa mô tả cách xử thua từng trận đơn lẻ mà vẫn giữ đội ở vòng bảng/nhánh thua), đồng thời không đề cập quy trình khôi phục người tham gia hoặc xử lý tranh chấp về lý do bỏ cuộc.
  - **RQ liên quan:** RQ-05, RQ-03 (một phần)
  - **Miền nghiệp vụ:** Dispute Resolution, Bracket Generation
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Bổ sung cơ chế xử lý ngoại lệ vắng mặt/bỏ cuộc (`Forfeit / Walkover`) gắn liền với việc tự động cập nhật tiến trình nhánh đấu, giúp nhận diện sự khác biệt nghiệp vụ giữa xử thua một trận đơn lẻ (như cơ chế hết giờ Match Check-in ở `[EVID-10]`) và loại khỏi toàn bộ giải đấu.

### RQ-06: Tournament Updates

_(Mục tiêu: Cập nhật trạng thái giải đấu, nhánh đấu, tỉ số & thông báo tới người chơi và khán giả)_

- **[EVID-15]**
  - **Tên nguồn:** How to create a Tournament Announcement | Challonge
  - **URL:** https://kb.challonge.com/en/article/how-to-create-a-tournament-announcement-k40pk/
  - **Đơn vị phát hành:** Challonge (Challonge Knowledge Base / Help Center)
  - **Ngày xuất bản / cập nhật:** 17/12/2025 (cập nhật; hiển thị cuối bài)
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả cơ chế Organizer chủ động phát hành và quản lý thông báo cập nhật thông tin giải đấu tới người tham gia:
    - **Nội dung thông báo:** Organizer có thể tạo thông báo (**Tournament Announcements**) để phổ biến luật thi đấu, cập nhật lịch thi đấu, gửi lời nhắc và các thông tin quan trọng trong suốt quá trình tổ chức giải.
    - **Kênh phân phối tới người chơi:** Những người tham gia đăng ký bằng tài khoản Challonge nhận được thông báo trực tiếp trong hệ thống và qua email.
    - **Quản trị & chia sẻ thông báo:** Organizer có thể ghim (**pin**) thông báo quan trọng, chỉnh sửa (**edit**), xóa (**delete**) hoặc lấy liên kết chia sẻ (**share link**) để gửi trực tiếp qua các kênh bên ngoài.
    - **Giới hạn thông tin của nguồn:** Tài liệu không mô tả cơ chế tự động gửi thông báo khi dữ liệu nhánh đấu hoặc tỉ số trận đấu thay đổi, không hỗ trợ hẹn giờ đăng thông báo, và không mô tả cơ chế cập nhật diễn biến nhánh đấu/tỉ số tới người theo dõi bên ngoài (**Spectator**).
  - **RQ liên quan:** RQ-06, RQ-10 (một phần)
  - **Miền nghiệp vụ:** Tournament Updates
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Xác nhận cơ chế truyền thông chủ động từ Organizer tới người tham gia (`Announcement` qua thông báo nội bộ, email và liên kết chia sẻ), đồng thời làm rõ khoảng trống giữa thông báo thủ công của ban tổ chức với việc cập nhật trạng thái trận đấu/nhánh đấu tới khán giả.

---

## Nhóm B: Đặc thù luật thi đấu & Tính đa trò chơi

### RQ-07: Generic vs. Game-specific Rules

_(Mục tiêu: Phân tách quy tắc phổ quát cho nhiều game với quy tắc đặc thù từng trò chơi)_

- **[EVID-16]**
  - **Tên nguồn:** Define your Match Format | Toornament Knowledge Base
  - **URL:** https://help.toornament.com/match/define-your-match-format
  - **Đơn vị phát hành:** Toornament (Toornament Knowledge Base)
  - **Ngày xuất bản / cập nhật:** 15/06/2021 (theo metadata của trang; trang hiển thị mốc tương đối).
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả cách nền tảng cấu hình các quy tắc tổ chức trận đấu mang tính phổ quát (Match Format) áp dụng chung cho nhiều trò chơi và các tùy chọn điều chỉnh theo đặc thù thể loại:
    - **Cấu hình phân cấp và kế thừa (`Inherited Format`):** Thể thức trận đấu quản lý cách vận hành các ván đấu (`games`) bên trong một trận (`match`), có thể thiết lập ở 5 cấp độ từ tổng quát đến chi tiết gồm **Tournament**, **Stage**, **Group**, **Round** và **Match** (mặc định kế thừa từ cấp trên).
    - **Các thể thức trận đấu phổ quát:**
      - _No games:_ Trận đấu không chia thành các ván con; chỉ ghi nhận bên thắng và có thể nhập kèm tỉ số tùy chọn.
      - _Single game:_ Trận đấu gồm một ván duy nhất quyết định trực tiếp kết quả.
      - _Home and away:_ Thi đấu 2 ván (lượt đi/lượt về), xác định người thắng theo tổng điểm tích lũy của cả hai ván.
      - _Best-of (BO-N):_ Bên thắng là bên giành chiến thắng hơn một nửa tổng số $N$ ván; hỗ trợ tùy chọn kết thúc sớm trận đấu khi một bên không còn khả năng thắng chung cuộc.
      - _Fixed games:_ Thi đấu đủ số ván cố định bất kể kết quả trung gian, xác định người thắng sau khi hoàn tất toàn bộ số ván.
      - _Fixed games (advanced):_ Phiên bản mở rộng của _Fixed games_, thiết kế phù hợp cho các thể loại đặc thù như **Battle Royale** và **Free-for-all**.
    - **Cơ chế tính toán kết quả (`Calculations`):** Hỗ trợ 3 chế độ gồm **Score-based** (nhập điểm từng ván để hệ thống tự xác định kết quả ván và tính tỉ số trận), **Result-based** (nhập kết quả thắng/thua từng ván để cộng điểm trận, điểm số ván chỉ mang tính tham khảo) và **None** (nhập thủ công toàn bộ).
    - **Giới hạn thông tin của nguồn:** Tài liệu chỉ mô tả khung cấu hình thể thức trận đấu và quy tắc tổng hợp điểm/kết quả chung của nền tảng; không trình bày luật thi đấu chi tiết, chỉ số chuyên môn hay quy tắc phân định hòa (tie-breaker) đặc thù của từng tựa game cụ thể.
  - **RQ liên quan:** RQ-07, RQ-11 (một phần)
  - **Miền nghiệp vụ:** Tournament Creation, Match Management, Game Rules
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Cung cấp bằng chứng trực tiếp cho việc phân tách tầng quy tắc phổ quát (`Generic Ruleset`: cấu hình `BO-N`, `Single game`, `Fixed games`, chế độ tính điểm `Score-based` vs. `Result-based` theo từng cấp vòng đấu) khỏi tầng chỉ số chuyên biệt của từng tựa game sẽ được làm rõ ở `RQ-08` và `RQ-09`.

### RQ-08: Clash of Clans – Ngữ cảnh điều lệ cụ thể

_(Mục tiêu: Chỉ số trận đấu & quy tắc phân định hòa gắn với thể thức và phiên bản điều lệ cụ thể)_

- **[EVID-17]**
  - **Tên nguồn:** Clash of Clans World Championship 2024 Official Rulebook | Supercell
  - **URL:** https://esports.clashofclans.com/news/2024-world-championship-rules
  - **Đơn vị phát hành:** Supercell (Clash of Clans Esports)
  - **Ngày xuất bản / cập nhật:** 01/04/2024 (Áp dụng cho mùa giải Clash of Clans World Championship 2024)
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu quy định luật thi đấu chính thức cho thể thức **5v5 Clan War (Friendly War)** trong hệ thống giải Clash of Clans World Championship 2024, làm rõ các chỉ số ghi nhận kết quả và cơ chế phân định hòa (Tie-breaker):
    - **Cấu trúc trận đấu & chỉ số ghi nhận:** Mỗi trận đấu diễn ra giữa 2 đội (mỗi đội gồm 5 thành viên thi đấu ở cấp độ Town Hall 16). Mỗi tuyển thủ chỉ được thực hiện **1 lượt tấn công** (tổng cộng 5 lượt tấn công mỗi đội; thời gian chuẩn bị 15 phút và thời gian chiến đấu 60 phút). Kết quả trận đấu được ghi nhận dựa trên 3 chỉ số chính theo thứ tự ưu tiên:
      1. **Tổng số Sao (Total Stars):** Tối đa 15 sao (3 sao/trận đánh). Đội có tổng số sao cao hơn giành chiến thắng.
      2. **Tổng phần trăm phá hủy (Total Destruction Percentage):** Nếu hai đội bằng số sao, đội có tổng tỷ lệ phần trăm phá hủy trung bình cao hơn sẽ thắng.
      3. **Thời gian tấn công trung bình (Average Attack Duration):** Nếu cả tổng số sao và tổng phần trăm phá hủy đều bằng nhau, đội có thời gian tấn công trung bình ngắn hơn (tính trên các lượt tấn công có sao / hoàn thành nhanh hơn) sẽ giành chiến thắng.
    - **Xử lý trường hợp hòa tuyệt đối (Sudden Death / Rematch):** Trong trường hợp hiếm hoi cả 3 chỉ số trên đều cân bằng tuyệt đối, hai đội sẽ thi đấu một trận **1v1 Tie-breaker** (mỗi đội cử 1 đại diện tấn công lẫn nhau; áp dụng lại thứ tự ưu tiên: Số sao → Phần trăm phá hủy → Thời gian tấn công) cho đến khi phân định được đội thắng.
    - **Giới hạn thông tin của nguồn:** Tài liệu áp dụng cho thể thức thi đấu chuyên nghiệp 5v5 chuẩn của Supercell (Town Hall 16, năm 2024); chưa bao quát các biến thể quy mô khác ở giải cộng đồng như 1v1, 3v3 hay Clan War 10v10/15v15 (nơi mỗi người chơi có thể có 2 lượt tấn công thay vì 1 lượt).
  - **RQ liên quan:** RQ-08, RQ-07 (một phần)
  - **Miền nghiệp vụ:** Game Rules, Result Submission, Result Verification
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Cung cấp bộ thông số kết quả đặc thù của Clash of Clans (`Stars` + `Destruction %` + `Average Attack Duration`) và chuỗi quy tắc phân định hòa đa tầng (`Tie-breaker`), chứng minh rằng cấu trúc lưu trữ kết quả trận đấu của Clash of Clans không thể chỉ dùng cặp tỉ số nguyên đơn giản (`Score A - Score B`) như các game đối kháng thông thường.

### RQ-09: Liên Quân Mobile (Arena of Valor) – Ngữ cảnh điều lệ cụ thể

_(Mục tiêu: Quy định đội hình, thể thức loạt trận & ghi nhận kết quả ván đấu gắn với phiên bản điều lệ cụ thể)_

- **[EVID-18]**
  - **Tên nguồn:** Luật thi đấu Thể thao điện tử Liên Quân Mobile (Đấu Trường Danh Vọng Series B) | Garena Liên Quân Mobile
  - **URL:** https://lienquan.garena.vn/luat-thi-dau-the-thao-dien-tu-lien-quan-mobile-dau-truong-danh-vong-series-b/
  - **Đơn vị phát hành:** Garena (Trang chủ Liên Quân Mobile Việt Nam)
  - **Ngày xuất bản / cập nhật:** 04/07/2023
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu quy định luật thi đấu chính thức cho hệ thống giải Đấu Trường Danh Vọng Series B với các quy tắc cụ thể về đội hình, loạt trận Best-of-Series và ghi nhận kết quả:
    - **Quy định đội hình & thay người trong loạt trận:** Trong thời gian diễn ra trận đấu, khu vực thi đấu chỉ giới hạn cho các thành viên thuộc đội hình chính thức (kèm tối đa 3 thành viên Ban huấn luyện gồm HLV trưởng, trợ lý HLV và phân tích viên hỗ trợ khâu cấm-chọn). Mỗi đội được phép thay đổi tối đa **3 thành viên dự bị** trong một cặp đấu `BO3`, `BO5` hoặc `BO7`; thành viên đã thay ra không thể quay lại thi đấu trong cùng trận đó. Thời điểm thay người chỉ có hiệu lực sau ván 1 hoặc ván 2 (đối với `BO3`), sau ván 2 hoặc ván 4 (đối với `BO5`), và sau ván 3 hoặc ván 5 (đối với `BO7`).
    - **Thể thức Best-of-Series & Luật Cấm-Chọn (Global Ban-Pick):** Ở thể thức `BO3` và `BO5`, mỗi đội không được phép chọn lại các vị tướng mà chính đội đó đã sử dụng ở những ván trước trong cùng trận (việc chọn tướng đối thủ đã dùng không bị hạn chế). Ở thể thức `BO7`, từ ván 1 đến ván 6 mỗi đội chỉ được chọn mỗi vị tướng tối đa một lần, riêng ván 7 áp dụng chế độ **Chọn Ẩn** (hai đội chọn 5 tướng khác nhau và không thấy lượt cấm/chọn của đối thủ). Đội chọn cấm-chọn trước ở bên đội xanh, chọn sau ở bên đội đỏ và đổi bên luân phiên từ ván thứ 2.
    - **Ghi nhận kết quả ván đấu & quy tắc xử thua/xử thắng:** Trọng tài chịu trách nhiệm xác nhận và ghi lại kết quả trận đấu (Mục 6.1). Nếu một đội bị xử thua cuộc (Mục 6.4), kết quả được ghi nhận theo điểm số tối thiểu để thắng loạt trận (ví dụ `3-0` cho `BO5` và `4-0` cho `BO7`) và không ghi nhận các chỉ số thống kê khác. Trường hợp phát sinh sự cố kỹ thuật sau phút thứ 3, BTC có thể quyết định xử thắng nếu một đội đạt điều kiện chênh lệch rõ rệt (tỷ lệ vàng $> 4/3$, chênh lệch trụ còn lại $> 3$, hoặc chênh lệch trụ nhà lính $> 1$).
    - **Giới hạn thông tin của nguồn:** Tài liệu không nêu chi tiết quy trình đăng ký danh sách thành viên tối thiểu/tối đa trước mùa giải hay công cụ phần mềm lưu trữ bảng điểm của trọng tài.
  - **RQ liên quan:** RQ-09, RQ-07 (một phần), RQ-02 (một phần)
  - **Miền nghiệp vụ:** Game Rules, Team Management, Result Verification
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Cung cấp bằng chứng đặc thù của Liên Quân Mobile ở cấp độ giải đấu quy chuẩn: cơ chế thay người theo từng mốc ván của `BO3/BO5/BO7`, ràng buộc lịch sử chọn tướng giữa các ván trong cùng một trận (Global Ban-Pick), quy tắc đổi bên xanh/đỏ và cách ghi nhận tỉ số tối thiểu khi xử thua (`3-0`, `4-0`).

- **[EVID-19]**
  - **Tên nguồn:** Tứ Phương Đại Chiến - Thập Kỷ Hội Ngộ | Liên Quân Mobile
  - **URL:** https://lienquan.garena.vn/khoi-tranh-giai-dau-danh-cho-game-thu-26-tu-phuong-dai-chien/
  - **Đơn vị phát hành:** Garena (Trang chủ Liên Quân Mobile Việt Nam)
  - **Ngày xuất bản / cập nhật:** 15/09/2026
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu công bố thể lệ giải đấu cộng đồng toàn quốc _Tứ Phương Đại Chiến – Thập Kỷ Hội Ngộ (2026)_ cho thấy cách áp dụng luật Liên Quân Mobile trong bối cảnh giải phong trào nhiều giai đoạn:
    - **Quy định đội hình & giám sát thi đấu:** Đội tuyển đăng ký tham gia cần tập trung tối thiểu **5 thành viên** thi đấu tại cùng một địa điểm và thực hiện gọi video (video call) với trọng tài giám sát trong suốt quá trình thi đấu trực tuyến.
    - **Áp dụng thể thức Best-of-Series theo từng vòng:** Giai đoạn 1 (vòng loại nội bộ từng tỉnh) áp dụng **BO3 cấm chọn quốc tế** theo thể thức loại trực tiếp; Giai đoạn 2 (34 tỉnh thành chia 8 nhánh) áp dụng **BO3 cấm chọn quốc tế** theo thể thức nhánh thắng – nhánh thua; Giai đoạn 3 (vòng 16 đội) và Vòng PlayOffs áp dụng **BO5 cấm chọn quốc tế**.
    - **Giới hạn thông tin của nguồn:** Bản tin thể lệ không nêu chi tiết số lượng thành viên dự bị tối đa được đăng ký hay quy tắc xử lý tranh chấp tỉ số từng ván.
  - **RQ liên quan:** RQ-09, RQ-07 (một phần), RQ-10 (một phần)
  - **Miền nghiệp vụ:** Game Rules, Team Management, Tournament Creation
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Làm rõ sự biến thiên khi tổ chức giải Liên Quân Mobile ở quy mô cộng đồng: vẫn duy trì thể thức `BO3/BO5 cấm chọn quốc tế` từ vòng loại nhưng kết hợp giám sát từ xa qua video call và yêu cầu tối thiểu 5 thành viên thi đấu tập trung.

---

## Nhóm C: Hiện trạng quy trình và bằng chứng về khó khăn

### RQ-10: Tool Ecosystem & Workflow Variations

_(Mục tiêu: Các công cụ và cách phối hợp quy trình trong thực tế theo quy mô/tựa game)_

- **[EVID-20]**
  - **Tên nguồn:** Esports Event Checklist: 50-Point Guide for Tournament Organizers | YouthGeekers
  - **URL:** https://youthgeekers.com/blogs/esports-event-checklist
  - **Đơn vị phát hành:** YouthGeekers (Esports Operations & Tournament Guide)
  - **Ngày xuất bản / cập nhật:** 02/07/2026
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu cẩm nang quy trình tổ chức giải đấu esports trình bày danh mục các công cụ phổ biến và cách phân công vận hành theo quy mô sự kiện:
    - **Hệ sinh thái công cụ phối hợp đa nền tảng:** Trong vận hành thực tế, ban tổ chức thường kết hợp nhiều công cụ chuyên biệt thay vì một hệ thống duy nhất, bao gồm: **Battlefy hoặc Challonge** (quản lý nhánh đấu và cấu hình đăng ký), **Discord** (làm trung tâm điều phối giải đấu với các kênh riêng cho thông báo, check-in, hỗ trợ và liên lạc trận đấu), **Notion hoặc Google Sheets** (quản lý kịch bản điều hành theo phút / run-of-show), **OBS hoặc Streamlabs** (phát sóng trực tiếp) và **Figma** (thiết kế đồ họa phủ sóng).
    - **Sự biến thiên quy trình theo quy mô & hình thức tổ chức:** Các giải đấu quy mô lớn thường chuyển sang sử dụng **Toornament**; các sự kiện thi đấu trực tiếp (LAN) đòi hỏi thời gian chuẩn bị gấp 3–4 lần so với giải đấu trực tuyến có cùng quy mô.
    - **Cơ chế phân vai nhân sự điều hành:** Tài liệu mô tả mô hình tách bạch trách nhiệm theo từng đầu việc cụ thể gồm Trưởng trọng tài (Head Referee), Quản lý nhánh đấu (Bracket Manager), Điều phối phát sóng (Stream Producer), Bình luận viên (Caster) và Quản lý cộng đồng (Community Manager), kèm các mốc thời gian kiểm soát tiến độ (theo dõi tỷ lệ check-in mỗi 5 phút, phản hồi tranh chấp trong vòng 5 phút và cảnh báo chậm tiến độ vòng đấu sau 10 phút).
    - **Giới hạn thông tin của nguồn:** Tài liệu mang tính chất cẩm nang tổng hợp quy trình vận hành chuẩn, không cung cấp số liệu thống kê tỷ lệ sử dụng từng công cụ trong cộng đồng và không đi sâu vào đặc thù của từng tựa game mobile cụ thể.
  - **RQ liên quan:** RQ-10, RQ-11 (một phần)
  - **Miền nghiệp vụ:** Tool Ecosystem, Tournament Operations, Tournament Updates
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Cung cấp bằng chứng trực tiếp cho mô hình quy trình kết hợp nhiều công cụ rời rạc (`Bracket Tool + Discord Hub + Sheets/Notion`) trong tổ chức giải đấu thực tế, đồng thời làm rõ sự phân hóa lựa chọn công cụ giữa giải cộng đồng quy mô nhỏ/nhanh và giải quy mô lớn.

- **[EVID-21]**
  - **Tên nguồn:** 10 Online Tournament Organizer Tools for Esports | GamerPlug
  - **URL:** https://gamerplug.app/en/blog/online-tournament-organizer
  - **Đơn vị phát hành:** GamerPlug (Esports Community Platform Blog)
  - **Ngày xuất bản / cập nhật:** 16/09/2026
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu tổng hợp các nhóm công cụ được các cộng đồng và ban tổ chức giải đấu trực tuyến sử dụng dựa trên đặc thù cộng đồng, tựa game và mục tiêu vận hành:
    - **Phân hóa lựa chọn công cụ theo đặc thù vận hành:**
      - _Nhóm giải nhanh, gọn nhẹ:_ Sử dụng **Challonge** khi cần tạo nhánh đấu nhanh, cấu trúc đơn giản và hạn chế thời gian làm quen hệ thống quản trị phức tạp.
      - _Nhóm giải tích hợp toàn diện & tìm kiếm người chơi:_ Sử dụng **Battlefy** hoặc **Toornament** khi cần quản lý trọn vòng đời (đăng ký, check-in, nhánh đấu, tranh chấp, chat trận đấu) hoặc vận hành các chuỗi giải đấu dài hạn có thương hiệu riêng.
      - _Nhóm cộng đồng sinh hoạt tập trung trên Discord & game mobile:_ Sử dụng các công cụ gắn liền với Discord (như bot **Game.tv**) cho phép người chơi đăng ký, check-in và cập nhật nhánh đấu ngay trong máy chủ Discord mà không cần chuyển sang giao diện quản trị bên ngoài, giúp giảm tỷ lệ bỏ cuộc ở các giải cộng đồng định kỳ hàng tuần và các tựa game di động.
    - **Các công cụ bổ trợ chuyên biệt:** Với các giải có huy động quỹ giải thưởng hoặc bán vé, ban tổ chức thường kết hợp thêm nền tảng chuyên về tài chính/trả thưởng (như **Matcherino**) thay vì xử lý trực tiếp trên công cụ chia nhánh.
    - **Giới hạn thông tin của nguồn:** Tài liệu tập trung phân loại nhóm công cụ và ngữ cảnh áp dụng theo quy mô/cộng đồng, không ghi nhận chi tiết các lỗi kỹ thuật cụ thể phát sinh khi đồng bộ dữ liệu giữa các công cụ.
  - **RQ liên quan:** RQ-10, RQ-13 (một phần)
  - **Miền nghiệp vụ:** Tool Ecosystem, Participant Registration, Adoption Constraints
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Làm rõ lý do tồn tại của các mô hình tổ chức giải khác nhau (từ `Discord-first` cho giải tuần/game mobile đến nền tảng web chuyên biệt cho giải quy mô lớn) và gợi mở yếu tố đánh đổi về mức độ tiện lợi khi người chơi tham gia giải ngay trên kênh giao tiếp quen thuộc.

### RQ-11: Documented Tournament Workflows

_(Mục tiêu: Tổng hợp quy trình nghiệp vụ xuyên suốt từ đăng ký, quản lý người tham gia, chia nhánh, lập lịch đến xác nhận kết quả — kèm đầu vào, đầu ra và quy tắc xử lý)_

- **[EVID-22]**
  - **Tên nguồn:** Tournament Organizer Checklist | Brackify Docs
  - **URL:** https://brackify.gg/docs/tournament-organizer-checklist
  - **Đơn vị phát hành:** Brackify (Brackify Documentation)
  - **Ngày xuất bản / cập nhật:** Không rõ (tài liệu hướng dẫn trực tuyến trên Brackify Docs, không hiển thị ngày xuất bản/cập nhật cụ thể).
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả trình tự vận hành quy chuẩn xuyên suốt vòng đời một giải đấu từ khâu chuẩn bị, chốt danh sách, sinh nhánh đấu đến ghi nhận kết quả và kết thúc giải:
    - **Giai đoạn 1 – Thiết lập thông tin & điều lệ (Pre-Event Setup):** Công bố thông tin cốt lõi (ngày giờ, địa điểm/nền tảng, tựa game, điều kiện tham gia, thể thức giải, độ dài loạt trận, quy định thiết bị/cài đặt hợp lệ, luật chung kết), thiết lập hạn chót đăng ký, hạn chót check-in, quy định xử thua vắng mặt (no-show/lateness) và quy trình giải quyết tranh chấp/khiếu nại.
    - **Giai đoạn 2 – Đóng đăng ký, Check-in & Ổn định danh sách trước khi chia nhánh (Pre-Bracket Freeze):** Thực hiện tuần tự 7 bước khóa dữ liệu trước khi công bố nhánh đấu: (1) Đóng/đóng băng cổng đăng ký (`Close or freeze registration`) → (2) Chạy quy trình điểm danh (`Run check-in`) → (3) Loại bỏ các trường hợp xác nhận vắng mặt (`Remove confirmed no-shows`) → (4) Xử lý các trường hợp đăng ký muộn được duyệt trước khi xếp hạt giống → (5) Xếp hạt giống trên tập danh sách thực tế đã xác nhận (`Seed the actual confirmed field`) → (6) Tính toán suất miễn đấu (`BYE`) chính xác → (7) Chỉ công bố nhánh đấu sau khi danh sách tham gia đã ổn định (`Publish the bracket only after the field is stable`).
    - **Giai đoạn 3 – Điều phối trận đấu, ghi nhận kết quả & phân xử (Live Event Execution):** Gọi trận liên tục để tránh lãng phí thời gian chờ; ghi nhận kết quả ngay lập tức lên một nhánh đấu thống nhất duy nhất (`one authoritative bracket`); áp dụng nhất quán quy định xử phạt đi muộn; xử lý tranh chấp thông qua nhân sự được chỉ định (lưu giữ bằng chứng như ảnh chụp màn hình, bản phát lại/replay, video stream và kiểm tra riêng thông tin từ hai bên khi có mâu thuẫn).
    - **Giai đoạn 4 – Chốt giải & lưu trữ hậu kiểm (Post-Event Closure):** Xác nhận trạng thái cuối cùng của nhánh đấu, công bố thứ hạng chung cuộc (`Publish placements`), xử lý trao thưởng và ghi chép lại các sự cố vận hành để cải thiện cho giải sau.
    - **Giới hạn thông tin của nguồn:** Tài liệu cung cấp khung quy trình vận hành tuần tự (checklist) cho cả giải đấu cộng đồng tại chỗ (local) và trực tuyến, nhưng không quy định chi tiết cấu trúc dữ liệu kỹ thuật hay cơ chế tự động hóa bằng phần mềm cho từng bước.
  - **RQ liên quan:** RQ-11, RQ-01 (một phần), RQ-03 (một phần), RQ-05 (một phần)
  - **Miền nghiệp vụ:** Tournament Creation, Participant Registration, Bracket Generation, Match Scheduling, Result Verification, Dispute Resolution
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Cung cấp trình tự ràng buộc chuyển trạng thái (state transition constraints) cốt lõi giữa đăng ký và chia nhánh: nhánh đấu chỉ được sinh và công bố sau khi đã đóng đăng ký, hoàn tất check-in, loại bỏ no-show và khóa tập danh sách hợp lệ để xếp hạt giống và phân bổ `BYE`.

#### Tổng hợp luồng quy trình nghiệp vụ tiêu biểu (Tham chiếu chéo `EVID-01` → `EVID-22`)

1. **Đăng ký tham gia** (`[EVID-01]`, `[EVID-02]`, `[EVID-03]`)
   - **Đầu vào:** Cấu hình giải (giới hạn suất, thời gian mở/đóng, điều kiện quốc gia/độ tuổi, Custom Fields) và hồ sơ đăng ký cá nhân/đội.
   - **Xử lý:** Chặn gửi đơn nếu thiếu trường `Required` hoặc sai điều kiện; đưa đơn vào trạng thái `Pending` (hoặc tự duyệt nếu bật Auto-accept); hỗ trợ nhập trực tiếp `Display Name` / `Bulk Add`.
   - **Đầu ra:** Danh sách đơn đăng ký (`Pending` / `Accepted` / `Refused`) và thông báo trạng thái.

2. **Quản lý người tham gia & đội** (`[EVID-04]`, `[EVID-05]`, `[EVID-06]`, `[EVID-22]`)
   - **Đầu vào:** Ngưỡng thành viên `Min/Max`, danh sách thành viên chính/dự bị, liên kết mời đội và trạng thái Check-in.
   - **Xử lý:** Đội chỉ hợp lệ khi đủ quân số tối thiểu (`Auto-Join`); khóa thay đổi `Active Roster` khi giải bắt đầu; đóng đăng ký và loại các trường hợp `No-show` sau Check-in trước khi chia nhánh.
   - **Đầu ra:** Tập danh sách người chơi/đội hình hợp lệ đã khóa (`Confirmed Field`).

3. **Chia nhánh đấu** (`[EVID-07]`, `[EVID-08]`, `[EVID-22]`)
   - **Đầu vào:** Danh sách đội đã xác nhận, thứ tự hạt giống (`Seeding`) và cấu trúc nhánh (`Single Elimination`).
   - **Xử lý:** Nếu số lượng $N \neq 2^k$, tự động tính suất `BYE` và ưu tiên cấp cho nhóm hạt giống cao nhất để đưa nhánh về lũy thừa của 2 từ vòng 2; chỉ công bố sau khi danh sách ổn định.
   - **Đầu ra:** Cây nhánh đấu (`Bracket`) với các cặp đấu vòng 1 và các suất đi thẳng vòng 2.

4. **Lập lịch trận đấu** (`[EVID-09]`, `[EVID-10]`)
   - **Đầu vào:** Danh sách trận đấu đã sinh, múi giờ chuẩn của giải (`Timezone`) và khung giờ từng trận/vòng đấu.
   - **Xử lý:** Gán thời gian thi đấu đơn lẻ hoặc hàng loạt theo vòng dựa trên múi giờ giải; kết hợp `Match Check-in` (`I'm Ready`) trước giờ đấu để tự động xử thua nếu quá hạn.
   - **Đầu ra:** Lịch thi đấu công khai theo trận/vòng và trạng thái sẵn sàng của từng trận.

5. **Xác nhận kết quả & phân xử** (`[EVID-10]`, `[EVID-11]`, `[EVID-12]`, `[EVID-13]`, `[EVID-14]`)
   - **Đầu vào:** Tỉ số từng ván/trận, tệp ảnh bằng chứng đính kèm, xác nhận của đối thủ hoặc khiếu nại (`Dispute`).
   - **Xử lý:** Kiểm tra ràng buộc tỉ số theo `Best-of-N`; tự động chấp nhận nếu đối thủ không phản hồi hết giờ đếm ngược; nếu có `Dispute` thì chuyển trận sang `Unvalidated` để Organizer đối chiếu bằng chứng và nhập `Definitive Report` (hoặc ghi nhận `Forfeit` / `Reset`).
   - **Đầu ra:** Kết quả trận đấu chính thức, tự động đẩy đội thắng vào vòng tiếp theo và cập nhật nhánh đấu.

### RQ-12: Documented Operational Frictions

_(Mục tiêu: Khó khăn, sai sót, thao tác thủ công trong tài liệu hướng dẫn & thảo luận cộng đồng kèm bối cảnh và mức độ phổ biến)_

- **[EVID-23]**
  - **Tên nguồn:** What are the biggest mistakes new esports tournament organizers make? | r/esports (Reddit)
  - **URL:** https://www.reddit.com/r/esports/comments/1u84uxe/what_are_the_biggest_mistakes_new_esports/
  - **Đơn vị phát hành:** Cộng đồng r/esports trên Reddit (Thảo luận công khai)
  - **Ngày xuất bản / cập nhật:** 17/06/2026
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    - **Ngữ cảnh nguồn:** Thảo luận công khai trên diễn đàn `r/esports` (tháng 06/2026) chia sẻ kinh nghiệm thực tế về các sự cố vận hành thường gặp ở các giải đấu esports trực tuyến quy mô nhỏ đến vừa (8–64 đội/người chơi) điều phối qua Discord và công cụ tạo nhánh.
    - **Trải nghiệm trực tiếp & sự cố vận hành được ghi nhận:**
      - _Trôi thông tin lịch thi đấu trên kênh chat:_ Người tham gia bình luận (`Least-Movie-4045`) ghi nhận việc đăng lịch thi đấu trong kênh chat Discord khiến thông tin nhanh chóng bị chìm dưới hàng trăm tin nhắn, dẫn đến tình trạng người chơi không nắm được giờ đấu và liên tục nhắn hỏi ban tổ chức.
      - _Vắng mặt giờ thi đấu (No-show) do thiếu nhắc lịch & quy định chờ quá dài:_ Các giải quy mô nhỏ thường gặp tình trạng người chơi quên giờ thi đấu khi thiếu nhắc nhở trước giờ và không công bố rõ khung thời gian chờ ngắn hạn (ví dụ 5 phút thay vì 15 phút).
      - _Phát sinh tranh chấp kết quả & thắc mắc luật ngay trong ngày thi đấu:_ Chủ bài viết và người bình luận (`followteaser`, `matchupselect-gaming`) phản ánh việc người chơi không xác nhận điều lệ từ lúc đăng ký khiến ban tổ chức phải giải đáp dồn dập câu hỏi luật ngay trong giờ đấu, đồng thời các trận có khiếu nại kết quả (`contested results`) bắt buộc phải có quản trị viên trực tiếp kiểm tra phân xử.
      - _Hiệu ứng dây chuyền khi mở rộng quy mô quá sớm:_ Tổ chức giải 64 đội ngay từ đầu khi quy trình chưa chuẩn khiến các lỗi nhỏ tích tụ và làm chậm tiến độ các vòng đấu tiếp theo.
    - **Phân tách nhận định chủ quan & giới hạn nguồn:** Các gợi ý như giới hạn giải đầu tiên ở mức 8–16 đội hoặc dùng lịch đăng ký tự động (`subscription calendar`) là kinh nghiệm cá nhân của người bình luận. Thảo luận này phản ánh góc nhìn định tính của một nhóm thành viên cộng đồng, **không có dữ liệu thống kê định lượng để suy diễn tỷ lệ phổ biến trên toàn thị trường**.
  - **RQ liên quan:** RQ-12, RQ-05 (một phần), RQ-06 (một phần)
  - **Miền nghiệp vụ:** Operational Frictions, Match Scheduling, Dispute Resolution, Tournament Updates
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Cung cấp bằng chứng từ cộng đồng về các điểm nghẽn giao tiếp và điều phối thời gian thực (trôi lịch thi đấu trên chat, quên giờ check-in, xử lý tranh chấp kết quả thủ công và áp lực trả lời luật lặp lại trong ngày thi đấu).

- **[EVID-24]**
  - **Tên nguồn:** Question for people who run E-Sports tournaments | r/esports (Reddit)
  - **URL:** https://www.reddit.com/r/esports/comments/1ry237a/question_for_people_who_run_esports_tournaments/
  - **Đơn vị phát hành:** Cộng đồng r/esports trên Reddit (Thảo luận công khai)
  - **Ngày xuất bản / cập nhật:** 19/03/2026
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    - **Ngữ cảnh nguồn:** Thảo luận công khai trên diễn đàn `r/esports` (tháng 03/2026) giữa những người trực tiếp tổ chức giải đấu cộng đồng định kỳ (`weeklies / locals`) và người chơi tham gia các nền tảng như Challonge, Battlefy, start.gg.
    - **Trải nghiệm trực tiếp & vướng mắc vận hành được ghi nhận:**
      - _Biến động danh sách tham gia sát giờ buộc phải dựng nhánh thủ công:_ Người tổ chức giải định kỳ (`_Richter_Belmont_`) chia sẻ thực tế tại các giải cộng đồng quy mô nhỏ: người chơi thường xác nhận tham gia ngay sát giờ đấu, buộc ban tổ chức phải nhập tay danh sách và dựng nhánh trên Challonge ngay tại thời điểm tập hợp thay vì dùng quy trình đăng ký đóng trước.
      - _Đánh đổi giữa tính đơn giản và độ đầy đủ tính năng:_ Người tham gia bình luận (`ClassyChris23`) ghi nhận sự phân mảnh thói quen giữa các cộng đồng game (Challonge, Battlefy, start.gg); trong đó nền tảng nhiều tính năng như start.gg bị đánh giá là cồng kềnh, khó cấu hình nâng cao và khó tìm kiếm, còn Challonge dễ thiết lập nhanh nhưng thiếu các chức năng quản lý giải thưởng/thanh toán tích hợp.
    - **Phân tách nhận định chủ quan & giới hạn nguồn:** Các ý kiến đánh giá triển vọng của nền tảng giải đấu mới trong chuỗi bình luận là quan điểm cá nhân; bài thảo luận phản ánh trải nghiệm thực tế của một nhóm người tổ chức giải nhỏ/định kỳ, **không đại diện thống kê cho toàn bộ cộng đồng esports**.
  - **RQ liên quan:** RQ-12, RQ-10 (một phần), RQ-13 (một phần)
  - **Miền nghiệp vụ:** Operational Frictions, Tool Ecosystem, Adoption Constraints
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Làm rõ mâu thuẫn vận hành giữa tốc độ thiết lập tại chỗ của các giải cộng đồng nhỏ (cần nhập nhanh người chơi sát giờ) với độ phức tạp cấu hình của các nền tảng giải đấu lớn.

#### Tổng hợp điểm nghẽn vận hành đã ghi nhận (`[EVID-01]` → `[EVID-24]`)

- **Rủi ro lệch nhánh đấu khi danh sách chưa ổn định:** Công bố nhánh trước khi đóng đăng ký, hoàn tất check-in và loại `no-show` dễ làm sai lệch hạt giống và suất `BYE`, buộc chỉnh sửa lại nhánh (`[EVID-22]`).
- **Thao tác thủ công & độ trễ cập nhật thông tin:** Ban tổ chức phải theo dõi liên tục theo chu kỳ 5–10 phút (`[EVID-20]`), xử lý các yêu cầu sửa tên/đội hình sau giờ bắt đầu giải (`[EVID-06]`), và giải đáp các câu hỏi trùng lặp về lịch đấu/luật lệ khi thông tin bị trôi trên kênh chat (`[EVID-23]`).
- **Giới hạn xử lý ngoại lệ & lưu vết hậu kiểm:** Cơ chế xử thua bỏ cuộc ở một số công cụ áp dụng cho toàn bộ giải thay vì từng trận đơn lẻ (`[EVID-14]`), thiếu nhật ký lịch sử chỉnh sửa/đặt lại tỉ số (`[EVID-12]`, `[EVID-13]`) và thiếu công cụ quản lý giải thưởng tích hợp ở các công cụ chia nhánh gọn nhẹ (`[EVID-21]`, `[EVID-24]`).
- **Mức độ phổ biến:** Các tình huống trên được ghi nhận trực tiếp trong tài liệu hướng dẫn vận hành và thảo luận cộng đồng định tính, chưa có khảo sát định lượng để kết luận tỷ lệ xảy ra chung trên thị trường.

### RQ-13: Potential Adoption Constraints

_(Mục tiêu: Ghi nhận các rào cản ảnh hưởng đến việc áp dụng nền tảng quản lý giải đấu tập trung dựa trên tài liệu tham chiếu & phân tách giả thuyết cần kiểm chứng thêm)_

- **[EVID-25]**
  - **Tên nguồn:** Onboarding Optimization for Tournament Platforms | Lifecycle Architect
  - **URL:** https://lifecyclearchitect.com/guides/onboarding-optimization-for-tournament-platforms/
  - **Đơn vị phát hành:** Lifecycle Architect (Product & Growth Guide)
  - **Ngày xuất bản / cập nhật:** 27/04/2026
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu phân tích các rào cản đặc thù trong quá trình tiếp cận và sử dụng nền tảng quản lý giải đấu từ góc độ trải nghiệm đa vai trò và chu kỳ sự kiện:
    - **Tính chất sử dụng theo chu kỳ sự kiện (`Episodic / Burst Usage`):** Khác với các công cụ làm việc hàng ngày, người dùng nền tảng giải đấu chỉ truy cập theo từng đợt ngắn hạn khi mở đăng ký, công bố nhánh đấu hoặc đến lịch thi đấu, sau đó rời đi cho đến sự kiện kế tiếp. Việc tham gia đột xuất dưới áp lực hạn chót (ví dụ đội trưởng đăng ký sát giờ đóng cổng hoặc quản trị viên chuyển dữ liệu từ bảng tính ngay trước ngày thi đấu) khiến người dùng dễ gặp lúng túng nếu phải học lại cách thao tác trên hệ thống mỗi lần quay lại.
    - **Độ phức tạp từ môi trường đa vai trò (`Multi-role Complexity`):** Một nền tảng giải đấu phục vụ đồng thời nhiều nhóm đối tượng có mục tiêu và mức độ khẩn cấp khác nhau (Organizer, Team Captain, Player, Referee). Việc áp đặt một luồng khởi đầu tuyến tính giống nhau cho mọi vai trò làm tăng rào cản tiếp cận ngay từ phiên truy cập đầu tiên.
    - **Tâm lý e ngại sai sót khi thiết lập giải của Organizer (`Organizer Launch Anxiety`):** Người tổ chức mới thường lo ngại việc vô tình công bố công khai một giải đấu chưa hoàn chỉnh hoặc gửi sai thông tin lịch trình tới hàng trăm người chơi. Thiếu các cơ chế hỗ trợ như lưu bản nháp (`Draft`), xem trước giao diện người chơi (`Preview Mode`) hoặc chạy thử đăng ký (`Test Registration`) làm giảm sự tự tin khi chuyển đổi sang nền tảng mới.
    - **Giới hạn thông tin của nguồn:** Tài liệu tập trung phân tích rào cản thiết kế luồng tiếp cận sản phẩm; các con số ước tính về tỷ lệ rời bỏ người dùng nêu trong bài viết mang tính nhận định tham khảo của tác giả và không kèm dữ liệu khảo sát thực nghiệm độc lập.
  - **RQ liên quan:** RQ-13, RQ-10 (một phần)
  - **Miền nghiệp vụ:** Adoption Constraints, User Onboarding, Tournament Creation
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Bổ sung góc nhìn về rào cản tiếp nhận mang tính cấu trúc của nền tảng giải đấu (sử dụng gián đoạn theo sự kiện, phân tách luồng thao tác theo vai trò và nhu cầu có chế độ nháp/xem trước để giảm áp lực cho Organizer).

#### Tổng hợp các rào cản áp dụng & giả thuyết cần kiểm chứng thêm

_(Lưu ý phạm vi theo `01-research-plan.md`: Các nội dung dưới đây chỉ ghi nhận rào cản đã có bằng chứng tài liệu hoặc giả thuyết định hướng cho các bước phân tích tiếp theo, không coi là kết luận định lượng về hành vi người dùng cuối.)_

1. **Các rào cản đã có nguồn tài liệu hỗ trợ (`[EVID-03]`, `[EVID-05]`, `[EVID-21]`, `[EVID-24]`, `[EVID-25]`):**
   - **Rào cản yêu cầu tạo tài khoản & nhập liệu ban đầu:** Việc bắt buộc người tham gia đăng ký tài khoản nền tảng hoặc điền nhiều trường thông tin tùy chỉnh (`Custom Fields`) làm tăng độ trễ ở các giải phong trào nhanh, dẫn đến việc các nền tảng như Challonge phải duy trì cơ chế nhập tên thủ công không cần tài khoản (`[EVID-03]`, `[EVID-05]`).
   - **Thói quen sinh hoạt cố định trên kênh giao tiếp hiện có:** Cộng đồng game thủ và các giải mobile thường vận hành tập trung trên Discord; việc yêu cầu người chơi chuyển sang một nền tảng web độc lập dễ phát sinh rào cản chuyển đổi và làm tăng tỷ lệ bỏ cuộc ở các giải định kỳ quy mô nhỏ (`[EVID-21]`, `[EVID-24]`).
   - **Độ phức tạp cấu hình & tâm lý e ngại sai sót của Organizer:** Các hệ thống nhiều tính năng dễ bị đánh giá là cồng kềnh, khó thiết lập khi cần dựng giải nhanh (`[EVID-24]`), đồng thời Organizer mới có tâm lý e ngại công bố nhầm giải đấu chưa hoàn tất thông tin nếu thiếu cơ chế lưu nháp hoặc xem trước (`[EVID-25]`).
   - **Tần suất sử dụng gián đoạn theo sự kiện (`Episodic Usage`):** Người dùng chỉ tương tác với hệ thống trong thời gian ngắn diễn ra giải đấu dưới áp lực hạn chót, đòi hỏi giao diện và luồng thao tác theo từng vai trò phải trực quan ngay lập tức mà không cần thời gian đào tạo (`[EVID-25]`).

2. **Các giả thuyết cần nghiên cứu thêm (Chưa có bằng chứng kiểm chứng trực tiếp):**
   - Mức độ sẵn sàng tạo tài khoản mới trên một nền tảng độc lập như ArenaHub của người chơi cộng đồng tại Việt Nam (đặc biệt với nhóm người chơi mobile như Clash of Clans và Liên Quân Mobile) khi chưa tích hợp đăng nhập xã hội hoặc liên kết Discord.
   - Ngưỡng tối đa về số bước cấu hình giải đấu mà một Organizer phong trào chấp nhận trước khi quay lại sử dụng tổ hợp công cụ quen thuộc (Google Forms + Google Sheets + ứng dụng nhắn tin).
   - Mức độ tác động của việc thiếu tính năng quản lý quỹ giải thưởng/lệ phí tích hợp đến quyết định lựa chọn nền tảng của các giải đấu cộng đồng có thu phí hoặc trao thưởng hiện kim.

---

## Tổng kết nghiên cứu thứ cấp & Bàn giao sang `03-problem-analysis.md`

1. **Mức độ bao phủ phạm vi nghiên cứu:**
   - Hoàn thành trích xuất **25 bản ghi bằng chứng (`[EVID-01]` → `[EVID-25]`)** phủ đủ **13 câu hỏi nghiên cứu (`RQ-01` → `RQ-13`)** và **9 miền nghiệp vụ vòng đời giải đấu** theo đúng quy chuẩn 6 trường trích dẫn của `01-research-plan.md`.
2. **Các giới hạn dữ liệu của nghiên cứu thứ cấp (Secondary Research Limitations):**
   - **Thiếu dữ liệu định lượng:** Toàn bộ 25 nguồn cung cấp bằng chứng định tính về quy trình, cấu hình hệ thống, điều lệ thi đấu và các tình huống sự cố; không có số liệu thống kê để kết luận tỷ lệ phổ biến của từng điểm nghẽn trên thị trường.
   - **Độ phủ biến thể luật game:** Dữ liệu điều lệ Clash of Clans (`[EVID-17]`) tập trung vào thể thức 5v5 chuẩn giải đấu; các thể thức cộng đồng quy mô khác (1v1, 3v3, 10v10) chưa có tài liệu điều lệ riêng trong tập nguồn này.
   - **Thiên lệch nguồn tiếng Anh ở nhóm công cụ:** Các tài liệu nền tảng (`Toornament`, `Challonge`, `Battlefy`) và thảo luận cộng đồng (`r/esports`) chủ yếu phản ánh thói quen sử dụng công cụ quốc tế (Discord, Challonge, start.gg); thói quen sử dụng công cụ đặc thù của cộng đồng game thủ Việt Nam (như Zalo, Facebook Group) vẫn thuộc nhóm giả định cần lưu ý khi phân tích.
3. **Đầu vào bàn giao cho bước tiếp theo (`03-problem-analysis.md`):**
   - Sử dụng cụm `[EVID-01]` → `[EVID-16]` và `[EVID-22]` làm cơ sở mô tả **`[Documented Workflow]`** qua 9 miền nghiệp vụ.
   - Sử dụng cụm `[EVID-20]`, `[EVID-21]`, `[EVID-23]`, `[EVID-24]` làm cơ sở phân tích **`[Inferred Multi-tool Workflow]`** và các điểm nghẽn vận hành có bằng chứng (`[Documented Evidence]`).
   - Sử dụng cụm `[EVID-17]` → `[EVID-19]` làm cơ sở đối chiếu cấu trúc dữ liệu giữa `Generic Ruleset` và `Custom Ruleset` (Clash of Clans, Liên Quân Mobile).

================================================================================

## FILE: docs\01-discovery\03-problem-analysis.md

================================================================================

# Phase 1 – Problem Discovery: Problem & As-Is Workflow Analysis

- **Mã tài liệu:** `AH-DISC-003`
- **Tài liệu tham chiếu:** `01-research-plan.md` (`AH-DISC-001`), `02-secondary-research.md` (`AH-DISC-002`)
- **Trạng thái:** Completed
- **Cập nhật lần cuối:** 07/12/2026

---

## Quy ước phân loại dữ liệu & ranh giới phân tích

Tài liệu này tổng hợp và phân tích nghiệp vụ từ 25 bản ghi bằng chứng (`[EVID-01]` → `[EVID-25]`) theo đúng khung kiểm soát thiên kiến của `01-research-plan.md`:

1. **Ba cấp độ xác thực thông tin (Mục 5.1):**
   - **`[Documented Evidence]`**: Dữ liệu được trích xuất trực tiếp từ tài liệu chính thức hoặc thảo luận công khai đã kiểm chứng (`[EVID-01]` → `[EVID-25]`).
   - **`[Reasonable Assumption]`**: Suy luận logic có cơ sở từ cấu trúc nghiệp vụ hoặc sự kết nối các bằng chứng đã thu thập, chưa có số liệu đo lường trực tiếp.
   - **`[Unverified Hypothesis]`**: Giả thuyết chưa có đủ bằng chứng tài liệu, cần tiếp tục kiểm chứng ở các giai đoạn sau.
2. **Ba cấp độ quy trình As-Is (Mục 5.2):**
   - **`[Documented Workflow]`**: Luồng nghiệp vụ được mô tả trực tiếp từng bước trong tài liệu chính thức.
   - **`[Inferred Multi-tool Workflow]`**: Luồng nghiệp vụ được suy luận từ việc phối hợp nhiều công cụ độc lập, tách bạch rõ phần có nguồn trích dẫn và phần suy luận kết nối.
   - **`[Illustrative Hypothetical Workflow]`**: Kịch bản quy trình giả định nhằm minh họa tình huống sử dụng hoặc trường hợp biên (edge case).
3. **Ranh giới phạm vi (Mục 2.2):** Không thực hiện so sánh chi tiết tính năng/UI giữa Toornament, Challonge, Battlefy (thuộc Phase 2) và không kết luận định lượng về tỷ lệ phổ biến của các điểm nghẽn.

---

## Phần 1: Phân tích hiện trạng quy trình tổ chức giải đấu (As-Is Process Analysis)

### 1.1. Luồng quy trình chuẩn hóa trên nền tảng giải đấu chuyên biệt — `[Documented Workflow]`

Dựa trên tài liệu vận hành của Toornament, Battlefy, Challonge và Brackify Docs (`[EVID-01]`–`[EVID-16]`, `[EVID-22]`), một giải đấu được vận hành khép kín trên nền tảng chuyên biệt trải qua 4 giai đoạn tuần tự với các điểm chốt trạng thái (state gates) rõ ràng:

1. **Giai đoạn 1 – Khởi tạo & Cấu hình giải đấu (`Pre-Event Setup`):**
   - Organizer tạo giải đấu, thiết lập cấu trúc vòng đấu (`Single Elimination`, `Groups`, `Swiss`, `League`), thể thức loạt trận (`Single game`, `Best-of-N`, `Fixed games`), múi giờ chuẩn (`Timezone`) và các trường thông tin định danh (`In-Game ID`, `Discord ID`) (`[EVID-01]`, `[EVID-05]`, `[EVID-09]`, `[EVID-16]`).
   - Giải đấu được giữ ở chế độ riêng tư (`Private`) trong lúc cấu hình và chỉ chuyển sang công khai (`Publish`) kèm liên kết đăng ký khi đã sẵn sàng (`[EVID-01]`, `[EVID-22]`).
2. **Giai đoạn 2 – Tiếp nhận đăng ký & Ổn định danh sách (`Pre-Bracket Freeze`):**
   - Người chơi/đội tuyển gửi đơn đăng ký qua trang công khai hoặc được Organizer nhập trực tiếp (`Display Name` / `Bulk Add`) (`[EVID-01]`, `[EVID-02]`, `[EVID-03]`). Với giải đồng đội, đội trưởng tạo đội, gửi liên kết mời thành viên và chỉ kích hoạt đăng ký hợp lệ khi đạt đủ ngưỡng quân số tối thiểu (`Min Roster Size` / `Auto-Join`) (`[EVID-04]`, `[EVID-06]`).
   - Trước khi sinh nhánh đấu, ban tổ chức thực hiện chuỗi khóa dữ liệu tuần tự: đóng đăng ký → mở điểm danh (`Check-in`) → loại bỏ các trường hợp vắng mặt (`No-show`) → xếp hạt giống (`Seeding`) trên tập danh sách thực tế → tính toán suất miễn đấu (`BYE`) → công bố nhánh đấu (`[EVID-07]`, `[EVID-08]`, `[EVID-22]`).
3. **Giai đoạn 3 – Điều phối trận đấu, Nộp kết quả & Phân xử (`Live Event Execution`):**
   - Hệ thống/Organizer gán lịch thi đấu theo múi giờ giải (`[EVID-09]`). Đến giờ thi đấu, hai bên xác nhận sẵn sàng (`Match Check-in`: nút `I'm Ready` kèm đồng hồ đếm ngược tự động xử thua nếu quá hạn) (`[EVID-10]`).
   - Sau trận đấu, người chơi nộp tỉ số từng ván kèm ảnh chụp bằng chứng (`[EVID-10]`, `[EVID-11]`). Đối thủ xác nhận (`Confirm`) hoặc hệ thống tự động chấp nhận khi hết giờ đếm ngược (`Auto-accept`); nếu đối thủ khiếu nại (`Dispute`), trận đấu chuyển sang trạng thái tạm treo (`Unvalidated`) để Organizer đối chiếu bằng chứng và nhập quyết định cuối cùng (`Definitive Report`) (`[EVID-10]`, `[EVID-13]`).
4. **Giai đoạn 4 – Chốt giải & Lưu trữ (`Post-Event Closure`):**
   - Nhánh đấu tự động cập nhật tiến trình đội thắng qua từng vòng cho đến trận chung kết, công bố thứ hạng chung cuộc (`Placements`) và kết thúc giải (`[EVID-14]`, `[EVID-22]`).

---

### 1.2. Luồng quy trình phối hợp đa công cụ rời rạc trong giải cộng đồng — `[Inferred Multi-tool Workflow]`

Trong thực tế tổ chức giải cộng đồng quy mô nhỏ và vừa, nhiều ban tổ chức không vận hành toàn bộ trên một nền tảng duy nhất mà phối hợp nhiều công cụ độc lập (`[EVID-20]`, `[EVID-21]`, `[EVID-23]`, `[EVID-24]`):

- **Phần được ghi nhận trực tiếp từ nguồn (`[Documented Evidence]`):**
  - Ban tổ chức sử dụng **Discord** làm trung tâm giao tiếp chính (tạo các kênh riêng cho thông báo, check-in, hỗ trợ và liên lạc trận đấu), kết hợp **Challonge hoặc Battlefy** để vẽ nhánh đấu, và **Notion hoặc Google Sheets** để theo dõi kịch bản điều hành (`run-of-show`) (`[EVID-20]`).
  - Ở các giải cộng đồng định kỳ hàng tuần (`weeklies / locals`), người chơi thường xác nhận tham gia sát giờ đấu, khiến ban tổ chức phải nhập tay danh sách và dựng nhánh trực tiếp trên Challonge ngay tại thời điểm tập hợp (`[EVID-24]`).
  - Các giải mobile hoặc giải cộng đồng thường ưu tiên thao tác ngay trong kênh chat quen thuộc (như Discord) để giảm tỷ lệ người chơi bỏ cuộc khi phải chuyển sang giao diện web bên ngoài (`[EVID-21]`).
- **Phần suy luận kết nối quy trình của người phân tích (`[Reasonable Assumption]`):**
  - Khi kết hợp **công cụ thu thập đăng ký** (như Google Forms hoặc tin nhắn đăng ký trên Discord/Zalo) với **công cụ quản lý danh sách** (Google Sheets) và **công cụ tạo nhánh** (Challonge), dữ liệu không tự động đồng bộ giữa các khâu.
  - Organizer phải thực hiện các bước chuyển tiếp thủ công: sao chép danh sách đội/tên in-game từ biểu mẫu sang bảng tính để kiểm tra trùng lặp và quân số → nhập thủ công (`Bulk Add`) sang công cụ chia nhánh → chụp ảnh nhánh đấu hoặc gửi link sang kênh chat → nhận ảnh chụp kết quả trận đấu qua tin nhắn riêng hoặc kênh chat → tự đối chiếu luật game rồi nhập tay tỉ số lên nhánh đấu.

---

### 1.3. Kịch bản biên minh họa quy trình — `[Illustrative Hypothetical Workflow]`

Hai kịch bản giả định dưới đây được xây dựng để kiểm tra logic xử lý ngoại lệ của hệ thống quản lý giải đấu:

- **Kịch bản A – Biến động danh sách sát giờ & Số lượng đội lẻ (5 đội đăng ký):**
  1. Giải đấu mở đăng ký cho 8 đội nhưng đến sát giờ đóng cổng chỉ có 6 đội đăng ký, trong đó 1 đội không thực hiện Check-in đúng hạn.
  2. Organizer loại đội `No-show` trước khi sinh nhánh, danh sách thực tế còn lại **5 đội** (`[EVID-22]`).
  3. Hệ thống tự động áp dụng quy tắc nhánh loại trực tiếp cho $N = 5 \neq 2^k$: cấp **3 suất `BYE`** đi thẳng vào Vòng 2 cho 3 đội hạt giống cao nhất (Seed #1, #2, #3) và chỉ tạo **1 cặp đấu Vòng 1** giữa Seed #4 và Seed #5 để đảm bảo Vòng 2 có đúng $4 = 2^2$ đội (`[EVID-07]`, `[EVID-08]`).
- **Kịch bản B – Tranh chấp kết quả trận đấu có luật đặc thù (Clash of Clans 5v5):**
  1. Hai đội hoàn tất trận đấu Clash of Clans 5v5 với cùng tổng số **14 sao**; Đội A đạt **94.6% phá hủy** (thời gian tấn công trung bình `1m 52s`), Đội B đạt **93.8% phá hủy** (thời gian `1m 45s`).
  2. Đội B nhập nhầm kết quả thắng do nhìn thời gian tấn công nhanh hơn và tải ảnh chụp màn hình lên hệ thống (`[EVID-11]`).
  3. Đội A nhấn `Dispute`, trận đấu chuyển sang trạng thái `Unvalidated` (`[EVID-13]`). Organizer mở đối chiếu ảnh chụp màn hình theo thứ tự ưu tiên của điều lệ Clash of Clans (`[EVID-17]`): xét tổng số sao bằng nhau (14–14) → xét tiếp tổng phần trăm phá hủy (`94.6% > 93.8%`) → nhập `Definitive Report` xác nhận Đội A thắng mà không cần xét đến chỉ số thời gian tấn công.

---

## Phần 2: Phân tích chi tiết 9 miền nghiệp vụ vòng đời giải đấu

### 2.1. `Tournament Creation` (Khởi tạo & cấu hình giải đấu)

- **Cơ chế nghiệp vụ hiện hành (`[Documented Evidence]`):**
  - Giải đấu được khởi tạo với các tham số lõi: tên giải, trò chơi áp dụng, cấu trúc thi đấu (`Single Elimination`, `Groups`, `Swiss`, `League`), thể thức loạt trận (`Single game`, `BO-N`, `Fixed games`), giới hạn số lượng tham gia, thời gian mở/đóng đăng ký, múi giờ chuẩn (`Timezone`) và chế độ hiển thị (`Private` / `Publish`) (`[EVID-01]`, `[EVID-02]`, `[EVID-09]`, `[EVID-16]`).
  - Hỗ trợ phân quyền nhiều quản trị viên (`Administrator`) cùng điều phối một giải đấu (`[EVID-01]`).
- **Điểm nghẽn & Nhu cầu phát sinh:**
  - `[Documented Evidence]`: Organizer mới thường có tâm lý e ngại việc công bố nhầm giải đấu chưa hoàn tất cấu hình hoặc sai lịch trình tới người chơi (`Organizer Launch Anxiety`), đòi hỏi cơ chế lưu nháp (`Draft`) và xem trước (`Preview Mode`) (`[EVID-25]`).
  - `[Reasonable Assumption]`: Nếu hệ thống bắt buộc cấu hình quá nhiều tham số nâng cao ngay từ đầu, các giải cộng đồng quy mô nhỏ sẽ gặp rào cản thời gian thiết lập tương tự phản ánh đối với các nền tảng phức tạp (`[EVID-24]`).

### 2.2. `Participant Registration` (Đăng ký & xét duyệt tham gia)

- **Cơ chế nghiệp vụ hiện hành (`[Documented Evidence]`):**
  - Tồn tại hai mô hình đưa người tham gia vào giải: (1) Người chơi tự đăng ký qua liên kết công khai kèm kiểm tra trường bắt buộc (`Required`) và điều kiện hồ sơ (`Country`, `Birthdate`), sau đó đơn vào trạng thái `Pending` chờ duyệt hoặc tự duyệt (`Auto-accept`); và (2) Organizer nhập trực tiếp danh sách (`Display Name` / `Bulk Add`) hoặc gửi lời mời qua Email/Username (`[EVID-01]`, `[EVID-02]`, `[EVID-03]`, `[EVID-05]`).
  - Hệ thống gửi thông báo tự động khi trạng thái đơn chuyển đổi (`Pending` → `Accepted` / `Refused`) (`[EVID-02]`).
- **Điểm nghẽn & Nhu cầu phát sinh:**
  - `[Documented Evidence]`: Người chơi thường bỏ qua việc đọc/xác nhận điều lệ lúc đăng ký dẫn đến thắc mắc dồn dập trong ngày thi đấu (`[EVID-23]`); đồng thời việc bắt buộc tạo tài khoản nền tảng gây chậm trễ cho các giải cộng đồng quy mô nhỏ (`[EVID-03]`, `[EVID-24]`).
  - `[Reasonable Assumption]`: Cần kiểm soát ràng buộc chống đăng ký trùng lặp trong cùng một giải đấu và xử lý trường hợp nhiều người đăng ký đồng thời vào suất cuối cùng khi giải đặt giới hạn số lượng (`Limit Registrations`).

### 2.3. `Team Management` (Quản lý đội tuyển & đội hình)

- **Cơ chế nghiệp vụ hiện hành (`[Documented Evidence]`):**
  - Quy mô đội tuyển được cấu hình bằng ngưỡng tối thiểu và tối đa (`Min/Max Roster Size`), phần chênh lệch dành cho thành viên dự bị (`Stand-Ins / Substitutes`) hoặc huấn luyện viên (`Coach`) (`[EVID-04]`).
  - Dữ liệu định danh tách thành hai cấp: thông tin cấp đội (`Team`) và thông tin từng thành viên (`Player`, như `In-Game ID`, `Discord ID`) (`[EVID-05]`).
  - Quy trình lập đội từ phía người chơi gồm: tạo đội → chia sẻ liên kết mời (`Invite Link`) → kích hoạt tham gia giải khi đủ quân số tối thiểu (`Auto-Join`) → luân chuyển `Starters/Substitutes` trong tập `Active Roster` giữa các trận và khóa thay đổi danh sách khi giải bắt đầu (`[EVID-06]`).
- **Điểm nghẽn & Nhu cầu phát sinh:**
  - `[Documented Evidence]`: Khi giải đã bắt đầu, việc khóa cứng thông tin đăng ký khiến người chơi muốn sửa `In-Game Name` hoặc nhân sự phải rời giải (`Unjoin`) đăng ký lại hoặc nhờ Organizer sửa tay từng trường hợp (`[EVID-06]`).
  - `[Reasonable Assumption]`: Nếu một giải đấu cho phép cả cá nhân lẫn đội tuyển hoặc đổi quy mô đội hình giữa chừng, cấu trúc dữ liệu tham gia giải (`Tournament Entry`) cần thống nhất một thực thể đại diện tham gia nhánh đấu để tránh làm gãy thuật toán chia nhánh.

### 2.4. `Bracket Generation` (Tạo nhánh đấu, seeding & xử lý BYE)

- **Cơ chế nghiệp vụ hiện hành (`[Documented Evidence]`):**
  - Với nhánh loại trực tiếp (`Single Elimination`), khi tổng số đội $N$ không phải lũy thừa của 2 ($N \neq 2^k$), hệ thống bắt buộc tạo các suất miễn đấu (`BYE`) ở Vòng 1 và ưu tiên cấp cho nhóm hạt giống cao nhất (`higher seeds first`), để nhóm hạt giống thấp đấu vòng sơ loại và đưa nhánh về cấu trúc chuẩn $2^n$ từ Vòng 2 (`[EVID-07]`, `[EVID-08]`).
  - Nhánh đấu chỉ được sinh và công bố sau khi đã đóng đăng ký, hoàn tất điểm danh (`Check-in`) và loại bỏ toàn bộ trường hợp vắng mặt (`No-show`) (`[EVID-22]`).
- **Điểm nghẽn & Nhu cầu phát sinh:**
  - `[Documented Evidence]`: Công bố nhánh đấu khi danh sách người chơi chưa ổn định gây sai lệch hạt giống và suất `BYE`, buộc ban tổ chức phải chỉnh sửa thủ công hoặc tạo lại nhánh (`[EVID-22]`, `[EVID-24]`).
  - `[Reasonable Assumption]`: Khi một đội thắng ở Vòng 1, hệ thống phải tự động ánh xạ đội đó vào đúng nhánh trên/dưới (`Slot A` hoặc `Slot B`) của trận tương ứng ở Vòng 2 và ngăn chặn việc sinh lại nhánh nếu giải đã có trận đấu hoàn tất.

### 2.5. `Match Scheduling` (Lập lịch & quản lý thời hạn trận đấu)

- **Cơ chế nghiệp vụ hiện hành (`[Documented Evidence]`):**
  - Lịch thi đấu của giải được tổng hợp từ thời gian gán cho từng trận (`Scheduled Date`), hỗ trợ thiết lập đơn lẻ hoặc gán hàng loạt theo vòng đấu (`Round`) dựa trên múi giờ chuẩn của giải (`Tournament Timezone`) (`[EVID-09]`).
  - Kết hợp cơ chế điểm danh từng trận (`Match Check-in`: nút `I'm Ready` kèm đồng hồ đếm ngược trước giờ đấu) để tự động xử thua bên vắng mặt (`[EVID-10]`).
- **Điểm nghẽn & Nhu cầu phát sinh:**
  - `[Documented Evidence]`: Việc đăng lịch thi đấu dưới dạng tin nhắn chat trên Discord khiến thông tin dễ bị trôi, làm tăng tỷ lệ quên giờ đấu (`No-show`) nếu thiếu nhắc lịch và khung thời gian chờ ngắn hạn rõ ràng (`[EVID-23]`).
  - `[Reasonable Assumption]`: Lịch thi đấu cần hiển thị tập trung theo từng trận/vòng trên trang giải đấu công khai và đồng bộ múi giờ rõ ràng để người chơi không phải dò lại lịch sử tin nhắn.

### 2.6. `Result Submission` (Nộp kết quả & cung cấp bằng chứng)

- **Cơ chế nghiệp vụ hiện hành (`[Documented Evidence]`):**
  - Dữ liệu nộp kết quả gồm hai thành phần gắn liền nhau: dữ liệu tỉ số (nhập theo từng ván `Game-level` hoặc tổng trận `Match-level`) và tệp ảnh chụp bằng chứng đính kèm kèm mô tả giải thích (`Evidence Attachment + Description`) (`[EVID-10]`, `[EVID-11]`, `[EVID-12]`).
  - Hệ thống kiểm tra tính hợp lệ của tỉ số theo thể thức loạt trận đã cấu hình (ví dụ: trận `BO3` chỉ chấp nhận `2-0` hoặc `2-1`, từ chối `3-0`) (`[EVID-12]`).
- **Điểm nghẽn & Nhu cầu phát sinh:**
  - `[Documented Evidence]`: Ở một số nền tảng, biểu mẫu nhập điểm và nơi gửi ảnh bằng chứng tách rời nhau (người chơi phải gửi ảnh qua Match Chat khi có tranh chấp), gây bất tiện khi trọng tài cần đối chiếu nhanh (`[EVID-10]`).
  - `[Reasonable Assumption]`: Việc cho phép đính kèm ảnh bằng chứng trực tiếp trong luồng nộp kết quả và chặn gửi trùng lặp khi một kết quả đang chờ duyệt sẽ giảm đáng kể sai sót dữ liệu.

### 2.7. `Result Verification` (Kiểm tra & xác nhận kết quả)

- **Cơ chế nghiệp vụ hiện hành (`[Documented Evidence]`):**
  - Tồn tại 3 cơ chế xác nhận hợp lệ: (1) **Xác nhận chéo từ đối thủ** (`Confirm` trên Match Page); (2) **Tự động xác nhận khi hết thời gian chờ** (`Auto-accept on timeout`) nếu đối thủ không phản hồi; và (3) **Organizer/Trọng tài trực tiếp kiểm tra bằng chứng và xác nhận** (`[EVID-10]`, `[EVID-12]`, `[EVID-18]`).
  - Ngay khi kết quả được xác nhận chính thức, hệ thống tự động đẩy đội thắng vào vòng tiếp theo trên nhánh đấu (`[EVID-10]`, `[EVID-14]`).
- **Điểm nghẽn & Nhu cầu phát sinh:**
  - `[Documented Evidence]`: Thiếu cơ chế lưu nhật ký lịch sử chỉnh sửa (`Audit Log`) khi Organizer đặt lại (`Reset`) hoặc thay đổi tỉ số trận đấu (`[EVID-12]`, `[EVID-13]`).
  - `[Reasonable Assumption]`: Cần phân quyền chặt chẽ để chỉ thành viên hợp lệ của hai đội tham gia trận đấu mới được nộp/xác nhận kết quả, và khóa không cho sửa đổi tỉ số một trận đã chốt trừ khi thực hiện quy trình can thiệp có lưu vết của Organizer.

### 2.8. `Dispute Resolution` (Xử lý tranh chấp, khiếu nại & vi phạm)

- **Cơ chế nghiệp vụ hiện hành (`[Documented Evidence]`):**
  - **Tranh chấp tỉ số:** Khi một bên nộp kết quả sai hoặc gian lận, đối thủ nhấn `Dispute` và gửi tỉ số của mình; trận đấu lập tức chuyển sang trạng thái tạm treo (`Unvalidated`), gửi thông báo tới Organizer để đối chiếu cả hai báo cáo/bằng chứng và nhập kết quả quyết định cuối cùng (`Definitive Report`) (`[EVID-13]`).
  - **Xử lý bỏ cuộc / vắng mặt (`Forfeit / Walkover`):** Phân tách thành 2 mức độ: xử thua một trận đơn lẻ (khi quá hạn `Match Check-in` ở `[EVID-10]` hoặc bị xử thua ván/loạt trận theo điều lệ ở `[EVID-18]`), và xử thua toàn giải bằng cách loại khỏi danh sách tham gia (`Remove` → gạch tên trên nhánh đấu và đẩy đối thủ đi tiếp ở `[EVID-14]`).
- **Điểm nghẽn & Nhu cầu phát sinh:**
  - `[Documented Evidence]`: Trong ngày thi đấu, ban tổ chức chịu áp lực phải phản hồi tranh chấp trong khung thời gian ngắn (ví dụ 5 phút) để tránh làm chậm tiến độ toàn bộ các vòng sau (`[EVID-20]`, `[EVID-23]`).
  - `[Reasonable Assumption]`: Khi giải quyết tranh chấp trên một nhánh đấu đã sinh, hệ thống phải ngăn chặn hoặc cảnh báo nếu trận ở vòng kế tiếp của nhánh đó đã bắt đầu thi đấu, tránh làm hỏng tính toàn vẹn dữ liệu nhánh.

### 2.9. `Tournament Updates` (Cập nhật tiến độ & thông báo thông tin giải)

- **Cơ chế nghiệp vụ hiện hành (`[Documented Evidence]`):**
  - Cập nhật trạng thái diễn ra theo 2 kênh: (1) **Trang công khai & Widget nhúng** hiển thị nhánh đấu và kết quả cho người chơi lẫn khán giả (`Spectator`) (`[EVID-01]`); và (2) **Thông báo chủ động của Organizer** (`Tournament Announcements`) gửi qua thông báo nội bộ, email hoặc liên kết chia sẻ để phổ biến luật, đổi lịch, nhắc giờ đấu (`[EVID-15]`).
- **Điểm nghẽn & Nhu cầu phát sinh:**
  - `[Documented Evidence]`: Một số nền tảng thiếu cơ chế tự động phát thông báo thời gian thực khi tỉ số trận đấu hoặc nhánh đấu thay đổi, khiến người chơi và khán giả phải tải lại trang hoặc hỏi lại ban tổ chức trên kênh chat (`[EVID-15]`, `[EVID-23]`).
  - `[Reasonable Assumption]`: Việc đồng bộ cập nhật nhánh đấu và kết quả trận đấu theo thời gian thực (ví dụ qua WebSocket) giúp Spectator và các đội chờ ở vòng sau nắm bắt tiến độ tức thì mà không cần Organizer nhắn thông báo thủ công sau mỗi trận.

---

## Phần 3: Phân tích đặc thù đa trò chơi (Generic vs. Game-specific Rulesets)

Dữ liệu từ Nhóm B (`[EVID-16]`–`[EVID-19]`) chứng minh rằng một nền tảng quản lý giải đấu đa trò chơi không thể dùng chung một công thức tính điểm cứng nhắc cho mọi tựa game, mà cần tách biệt hai tầng quy tắc:

### 3.1. Tầng quy tắc phổ quát (`Generic Ruleset`) — `[Documented Evidence]`

Áp dụng cho các trò chơi có cơ chế phân định thắng/thua/hòa chuẩn mực (`[EVID-16]`):

- **Cấu hình phân cấp kế thừa:** Cho phép thiết lập thể thức ở cấp giải đấu (`Tournament`) và kế thừa xuống từng giai đoạn (`Stage`), vòng đấu (`Round`) hoặc trận lẻ (`Match`).
- **Các thể thức trận phổ quát:** `Single game` (1 ván quyết định), `Best-of (BO-N)` (thắng quá nửa số $N$ ván, hỗ trợ kết thúc sớm khi đã phân định thắng thua), `Home and away` (2 lượt tính tổng điểm) và `Fixed games` (đấu đủ số ván cố định).
- **Chế độ tính kết quả:** `Score-based` (hệ thống tự so sánh điểm từng ván để xác định thắng/thua) hoặc `Result-based` (người dùng/trọng tài nhập trực tiếp bên thắng từng ván).

### 3.2. Tầng quy tắc đặc thù trò chơi (`Game-specific / Custom Rulesets`) — `[Documented Evidence]`

| Tiêu chí nghiệp vụ                  | Clash of Clans (`[EVID-17]`)                                                                                                                          | Liên Quân Mobile / Arena of Valor (`[EVID-18]`, `[EVID-19]`)                                                                                                                                               |
| :---------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Ngữ cảnh điều lệ tham chiếu**     | Clash of Clans World Championship 2024 Official Rulebook (Supercell, 01/04/2024) – Thể thức 5v5 Clan War (Town Hall 16).                              | Đấu Trường Danh Vọng Series B (04/07/2023) & Tứ Phương Đại Chiến (15/09/2026) – Garena Việt Nam.                                                                                                           |
| **Đơn vị & Quy mô đội hình**        | Đội 5 thành viên; mỗi người chơi chỉ thực hiện **1 lượt tấn công** (tổng 5 lượt/đội; 15 phút chuẩn bị + 60 phút chiến đấu).                           | Đội tối thiểu 5 thành viên chính thức; được thay tối đa **3 dự bị** trong loạt `BO3/BO5/BO7` tại các mốc ván quy định; người đã thay ra không được quay lại trận đó.                                       |
| **Thể thức loạt trận & Cấm-chọn**   | Thi đấu đối kháng Clan War (Friendly War) theo từng cặp trận.                                                                                         | `BO3`, `BO5`, `BO7` áp dụng **Global Ban-Pick** (mỗi đội không được chọn lại tướng chính đội đó đã dùng ở các ván trước; riêng ván 7 của `BO7` dùng **Chọn Ẩn**); luân phiên đổi bên Xanh/Đỏ qua từng ván. |
| **Cấu trúc chỉ số kết quả**         | Bộ 3 chỉ số bắt buộc: **Tổng số Sao** (tối đa 15), **Tổng % phá hủy**, và **Thời gian tấn công trung bình**.                                          | Tỉ số loạt trận (`Series Score`, vd `2-1`, `3-2`) tổng hợp từ kết quả thắng/thua từng ván lẻ (`Game 1..N`).                                                                                                |
| **Quy tắc phân định hòa & Xử thua** | So sánh tuần tự 3 cấp: **Sao → % phá hủy → Thời gian tấn công trung bình**. Nếu hòa tuyệt đối cả 3 chỉ số, đấu trận **1v1 Sudden Death Tie-breaker**. | Khi xử thua loạt trận, ghi nhận tỉ số tối thiểu để thắng loạt (`2-0` cho BO3, `3-0` cho BO5, `4-0` cho BO7). Có quy định xử thắng kỹ thuật sau phút thứ 3 dựa trên chênh lệch vàng/trụ.                    |
| **Khoảng trống chưa phủ của nguồn** | Chưa bao quát các biến thể giải cộng đồng quy mô khác (1v1, 3v3, 10v10/15v15 với 2 lượt tấn công/người).                                              | Giải cộng đồng trực tuyến yêu cầu thêm giám sát qua video call (`[EVID-19]`); chưa có API tự động lấy lịch sử cấm-chọn từ client game.                                                                     |

- **Hệ quả thiết kế nghiệp vụ (`[Reasonable Assumption]`):**
  - Core Tournament Engine không được gán cứng kiểu dữ liệu tỉ số đơn (`int scoreA, int scoreB`) để tự quyết định người thắng. Thay vào đó, mỗi trận đấu cần lưu kết quả thô đặc thù của trò chơi (`Game-specific Result Payload`) và ủy quyền việc xác định người thắng (`Winner Resolution`) cho bộ quy tắc gắn với phiên bản điều lệ của giải đấu đó.

---

## Phần 4: Tổng hợp vấn đề cốt lõi & Ma trận phân loại bằng chứng

### 4.1. Tổng hợp các điểm nghẽn vận hành có bằng chứng (`[Documented Evidence]`)

1. **Phân mảnh công cụ & Thao tác đồng bộ thủ công (`[EVID-20]`, `[EVID-21]`, `[EVID-24]`):** Ban tổ chức giải cộng đồng thường phải vận hành song song công cụ tạo nhánh (Challonge/Battlefy), kênh giao tiếp (Discord) và bảng tính (Google Sheets/Notion), dẫn đến việc phải nhập tay danh sách sát giờ và tự cập nhật dữ liệu chéo giữa các công cụ.
2. **Rủi ro sai lệch nhánh đấu do biến động danh sách trước giờ thi đấu (`[EVID-22]`, `[EVID-24]`):** Việc chốt danh sách đăng ký, kiểm tra `No-show` qua Check-in, xếp hạt giống và tính suất `BYE` có mối ràng buộc chặt chẽ; nếu công bố nhánh khi danh sách chưa ổn định sẽ gây sai lệch toàn bộ nhánh đấu.
3. **Độ trễ truyền thông & Vắng mặt giờ thi đấu (`[EVID-15]`, `[EVID-23]`):** Lịch thi đấu đăng trên kênh chat dễ bị trôi tin nhắn; thiếu nhắc lịch và cơ chế xác nhận sẵn sàng (`Match Check-in`) làm tăng tỷ lệ quên giờ đấu và khiến Organizer phải trả lời lặp lại các câu hỏi về lịch/luật trong ngày thi đấu.
4. **Áp lực xác nhận kết quả, phân xử tranh chấp & thiếu lưu vết (`[EVID-10]`, `[EVID-12]`, `[EVID-13]`, `[EVID-14]`, `[EVID-20]`):** Khi xảy ra mâu thuẫn tỉ số hoặc bỏ cuộc giữa giải, Organizer phải kiểm tra bằng chứng và phân xử trong thời gian gấp (chu kỳ 5–10 phút), trong khi một số công cụ hiện tại thiếu nhật ký lịch sử chỉnh sửa kết quả (`Audit Log`) hoặc chỉ hỗ trợ xử thua toàn giải thay vì từng trận lẻ.
5. **Thiếu cấu trúc hỗ trợ luật thi đấu đặc thù của từng tựa game (`[EVID-16]`, `[EVID-17]`, `[EVID-18]`):** Các công cụ chia nhánh phổ thông chỉ quản lý tỉ số nguyên cơ bản, không kiểm tra hợp lệ và tự động phân định thắng thua theo bộ chỉ số đa tầng của Clash of Clans (`Sao + % phá hủy + Thời gian`) hay ràng buộc đội hình/tỉ số loạt trận của Liên Quân Mobile.

### 4.2. Tổng hợp các rào cản áp dụng & giả thuyết chưa kiểm chứng

- **Rào cản áp dụng từ tài liệu (`[Documented Evidence]`):**
  - _Rào cản tạo tài khoản & nhập liệu ban đầu:_ Bắt buộc người chơi tạo tài khoản và điền nhiều trường thông tin gây độ trễ ở các giải phong trào nhanh (`[EVID-03]`, `[EVID-05]`).
  - _Thói quen sinh hoạt cố định trên kênh giao tiếp sẵn có:_ Người chơi giải định kỳ/mobile quen thao tác trực tiếp trên kênh chat cộng đồng, ngại chuyển sang nền tảng web độc lập (`[EVID-21]`, `[EVID-24]`).
  - _Sử dụng gián đoạn theo sự kiện (`Episodic Usage`) & Tâm lý lo sai sót (`Launch Anxiety`):_ Người dùng chỉ truy cập theo từng đợt giải đấu dưới áp lực hạn chót, nên sẽ rời bỏ nếu giao diện phức tạp theo đa vai trò hoặc thiếu chế độ nháp/xem trước cho Organizer (`[EVID-25]`).
- **Các giả thuyết cần tiếp tục kiểm chứng (`[Unverified Hypothesis]`):**
  - Mức độ sẵn sàng đăng ký tài khoản trên nền tảng độc lập của người chơi Clash of Clans và Liên Quân Mobile tại Việt Nam (nhóm cộng đồng thường sinh hoạt qua Zalo/Facebook Group thay vì Discord).
  - Ngưỡng phức tạp cấu hình tối đa mà một Organizer phong trào chấp nhận khi thiết lập giải đấu lần đầu.
  - Nhu cầu thực tế đối với tính năng quản lý lệ phí/quỹ giải thưởng tích hợp trong các giải cộng đồng quy mô nhỏ.

---

## Bàn giao sang `04-problem-statement-and-personas.md`

Toàn bộ kết quả phân tích ở tài liệu này làm cơ sở trực tiếp để xây dựng deliverable cuối cùng của Phase 1 (`04-problem-statement-and-personas.md`):

- **Problem Statement:** Tập trung vào 5 nhóm vấn đề đã có nhãn `[Documented Evidence]` ở Mục 4.1 (không đưa các giả thuyết chưa kiểm chứng thành khẳng định thực tế).
- **Proto-personas:** Xây dựng chân dung giả định có gắn nhãn cảnh báo minh bạch cho 4 nhóm vai trò (`Tournament Organizer`, `Team Captain / Player`, `Spectator`, `System Administrator`) phản ánh đúng các điểm nghẽn và rào cản áp dụng đã ghi nhận.
- **Solution Hypothesis:** Đề xuất hướng giải quyết của ArenaHub gắn liền với các rủi ro và rào cản tiếp nhận ở Mục 4.2.

================================================================================

## FILE: docs\01-discovery\04-problem-statement-and-personas.md

================================================================================

# Phase 1 – Problem Discovery: Problem Statement, Proto-personas & Solution Hypothesis

- **Mã tài liệu:** `AH-DISC-004`
- **Tài liệu tham chiếu:** `01-research-plan.md` (`AH-DISC-001`), `02-secondary-research.md` (`AH-DISC-002`), `03-problem-analysis.md` (`AH-DISC-003`)
- **Trạng thái:** Completed
- **Cập nhật lần cuối:** 07/12/2026

---

## 1. Tuyên bố vấn đề (Problem Statement)

### 1.1. Tuyên bố vấn đề cốt lõi

Trong quá trình tổ chức các giải đấu game cộng đồng quy mô nhỏ và vừa, **Người tổ chức giải đấu (Tournament Organizer)** và **Người tham gia (Player / Team)** thường phải vận hành quy trình trên nhiều công cụ rời rạc (kênh nhắn tin cộng đồng, biểu mẫu/bảng tính và công cụ vẽ nhánh độc lập) hoặc sử dụng các nền tảng quản lý giải đấu chưa hỗ trợ cấu trúc luật thi đấu đặc thù của từng trò chơi (`[Documented Evidence]`: `[EVID-20]`, `[EVID-21]`, `[EVID-24]`).

Sự phân mảnh này tạo ra **5 điểm nghẽn vận hành trực tiếp**:

1. Tốn công nhập liệu và đồng bộ dữ liệu thủ công giữa các công cụ rời rạc (`[Documented Evidence]`: `[EVID-20]`, `[EVID-24]`).
2. Rủi ro sai lệch nhánh đấu và phân bổ suất miễn đấu (`BYE`) khi danh sách tham gia biến động sát giờ mà thiếu cơ chế khóa trạng thái trước khi chia nhánh (`[Documented Evidence]`: `[EVID-07]`, `[EVID-08]`, `[EVID-22]`).
3. Thất lạc thông tin lịch thi đấu và quy định giải đấu trên kênh chat, làm tăng tình trạng vắng mặt (`No-show`) và áp lực giải đáp lặp lại trong ngày thi đấu (`[Documented Evidence]`: `[EVID-15]`, `[EVID-23]`).
4. Áp lực kiểm tra bằng chứng, xác nhận tỉ số và phân xử tranh chấp trong thời gian ngắn nhưng thiếu cơ chế lưu vết chỉnh sửa kết quả (`Audit Log`) hoặc xử thua linh hoạt từng trận (`[Documented Evidence]`: `[EVID-12]`, `[EVID-13]`, `[EVID-14]`, `[EVID-20]`).
5. Thiếu công cụ hỗ trợ kiểm tra hợp lệ và phân định thắng thua tự động theo các chỉ số đặc thù của từng tựa game như **Clash of Clans** (sao, phần trăm phá hủy, thời gian tấn công trung bình) hay **Liên Quân Mobile** (loạt trận `BO3/BO5/BO7`, giới hạn dự bị, cấm-chọn quốc tế) (`[Documented Evidence]`: `[EVID-16]`, `[EVID-17]`, `[EVID-18]`, `[EVID-19]`).

### 1.2. Ranh giới khẳng định & Giới hạn bằng chứng

- **Phạm vi khẳng định:** Các vấn đề nêu trên được tổng hợp từ tài liệu hướng dẫn chính thức của các nền tảng giải đấu, điều lệ thi đấu của nhà phát hành game, cẩm nang tổ chức giải đấu và thảo luận công khai từ cộng đồng (`[EVID-01]` → `[EVID-25]`).
- **Nội dung không khẳng định (`[Unverified Hypothesis]`):** Tài liệu này **không** đưa ra kết luận định lượng về tỷ lệ phần trăm các giải đấu gặp sự cố trên thị trường, và **không** mặc định mức độ nghiêm trọng của từng vấn đề đối với cộng đồng game thủ tại Việt Nam khi chưa có dữ liệu đo lường thực tế.

---

## 2. Chân dung người dùng giả định (Proto-personas)

> **LƯU Ý QUAN TRỌNG VỀ PHƯƠNG PHÁP LUẬN (Theo Mục 5.3 – `01-research-plan.md`):**
> Toàn bộ 4 chân dung dưới đây là **Proto-personas (chân dung người dùng giả định)** được tổng hợp từ dữ liệu nghiên cứu thứ cấp (`[EVID-01]` → `[EVID-25]`) và phân tích nghiệp vụ trong `03-problem-analysis.md`. Các chân dung này **không** phải là kết quả của hoạt động phỏng vấn người dùng hay khảo sát định lượng thực tế, và được dùng làm cơ sở định hướng trải nghiệm cho các giai đoạn thiết kế tiếp theo.

### 2.1. Proto-persona 1: Tournament Organizer (Người tổ chức giải đấu cộng đồng)

- **Hồ sơ giả định:** Minh (22 tuổi) – Quản trị viên cộng đồng game / Trưởng câu lạc bộ esports sinh viên, thường tổ chức các giải đấu online quy mô 8–32 đội cho Clash of Clans hoặc Liên Quân Mobile.
- **Mục tiêu nghiệp vụ:**
  - Thiết lập nhanh một giải đấu với đầy đủ thông tin thể thức, thời gian và điều lệ rõ ràng (`[Documented Evidence]`: `[EVID-01]`, `[EVID-22]`).
  - Chốt danh sách đội hợp lệ, loại bỏ các đội vắng mặt (`No-show`) trước giờ đấu và tạo nhánh đấu chính xác (`[Documented Evidence]`: `[EVID-07]`, `[EVID-08]`, `[EVID-22]`).
  - Theo dõi tiến độ toàn bộ các trận đấu đang diễn ra, duyệt kết quả có bằng chứng và xử lý tranh chấp nhanh để không làm trễ các vòng sau (`[Documented Evidence]`: `[EVID-12]`, `[EVID-13]`, `[EVID-20]`).
- **Điểm nghẽn & Khó khăn hiện tại:**
  - Phải mở song song nhiều công cụ (kênh chat, biểu mẫu, bảng tính, trang vẽ nhánh) và nhập tay lại danh sách đội khi có biến động sát giờ (`[Documented Evidence]`: `[EVID-20]`, `[EVID-24]`).
  - Liên tục nhận tin nhắn hỏi lại giờ đấu và luật thi đấu do thông báo trên kênh chat bị trôi (`[Documented Evidence]`: `[EVID-23]`).
  - Lo ngại công bố nhầm giải đấu chưa hoàn chỉnh thông tin hoặc cấu hình sai nhánh đấu (`[Documented Evidence]`: `[EVID-25]`).
  - Phải tự tính toán thủ công các chỉ số phụ của Clash of Clans (tổng sao, % phá hủy, thời gian tấn công trung bình) khi hai đội hòa sao (`[Documented Evidence]`: `[EVID-17]`; `[Reasonable Assumption]`).
- **Rào cản tiếp nhận công cụ mới:**
  - Ngại sử dụng các hệ thống có quá nhiều bước cấu hình phức tạp khi cần dựng giải cộng đồng nhanh (`[Documented Evidence]`: `[EVID-24]`, `[EVID-25]`).

### 2.2. Proto-persona 2: Team Captain & Player (Đội trưởng & Tuyển thủ tham gia)

- **Hồ sơ giả định:** Hoàng (20 tuổi) – Đội trưởng một đội tuyển bán chuyên/phong trào Liên Quân Mobile (5 thành viên chính thức + 1–2 dự bị) hoặc thành viên Clan tham gia giải 5v5 Clash of Clans.
- **Mục tiêu nghiệp vụ:**
  - Tìm kiếm giải đấu phù hợp, tạo đội, mời đồng đội tham gia nhanh và theo dõi trạng thái duyệt đơn (`[Documented Evidence]`: `[EVID-02]`, `[EVID-06]`).
  - Nắm rõ lịch thi đấu theo múi giờ chính xác, đối thủ sắp gặp và quy định đội hình/thay người của từng vòng (`[Documented Evidence]`: `[EVID-09]`, `[EVID-18]`).
  - Nộp kết quả trận đấu kèm ảnh chụp màn hình bằng chứng và được cập nhật tiến trình đi tiếp ngay sau khi thắng (`[Documented Evidence]`: `[EVID-10]`, `[EVID-11]`).
- **Điểm nghẽn & Khó khăn hiện tại:**
  - Phải lục tìm lịch thi đấu và cặp đấu trong hàng trăm tin nhắn trên nhóm chat (`[Documented Evidence]`: `[EVID-23]`).
  - Gặp bất tiện khi cần cập nhật `In-Game Name` hoặc nhân sự đội hình nếu hệ thống khóa cứng thông tin ngay khi giải bắt đầu (`[Documented Evidence]`: `[EVID-06]`).
  - Khi đối thủ báo cáo sai tỉ số hoặc không xác nhận kết quả, phải gửi ảnh bằng chứng qua chat riêng và chờ trọng tài phản hồi thủ công (`[Documented Evidence]`: `[EVID-10]`, `[EVID-13]`).
- **Rào cản tiếp nhận công cụ mới:**
  - Ngại tạo tài khoản mới hoặc điền biểu mẫu đăng ký quá dài cho một giải đấu phong trào ngắn ngày nếu cộng đồng đã quen sinh hoạt trên ứng dụng nhắn tin sẵn có (`[Documented Evidence]`: `[EVID-03]`, `[EVID-21]`, `[EVID-25]`).

### 2.3. Proto-persona 3: Spectator (Khán giả & Người theo dõi giải đấu)

- **Hồ sơ giả định:** Lan (21 tuổi) – Thành viên trong cộng đồng game / bạn bè cổ vũ các đội tuyển tham gia giải đấu.
- **Mục tiêu nghiệp vụ:**
  - Xem thông tin tổng quan giải đấu, theo dõi sơ đồ nhánh đấu (`Bracket`), lịch thi đấu và kết quả các trận đang diễn ra một cách trực quan (`[Reasonable Assumption]`).
- **Điểm nghẽn & Khó khăn hiện tại:**
  - Phải hỏi người chơi hoặc chờ ban tổ chức chụp ảnh nhánh đấu gửi lên nhóm chat mới biết đội mình cổ vũ đã thắng hay thua (`[Documented Evidence]`: `[EVID-15]`, `[EVID-23]`; `[Reasonable Assumption]`).
  - Trang xem nhánh đấu tĩnh thiếu cập nhật tức thì khi có trận đấu vừa kết thúc (`[Documented Evidence]`: `[EVID-15]`; `[Reasonable Assumption]`).

### 2.4. Proto-persona 4: System Administrator (Quản trị viên nền tảng)

- **Hồ sơ giả định:** Quản trị viên hệ thống ArenaHub (Vai trò vận hành nội bộ nền tảng).
- **Mục tiêu nghiệp vụ:**
  - Quản lý danh mục trò chơi được hỗ trợ trên nền tảng, cấu hình và kích hoạt các phiên bản bộ quy tắc (`Generic Ruleset` và `Custom Ruleset` cho Clash of Clans, Liên Quân Mobile) (`[Reasonable Assumption]`).
  - Giám sát hoạt động chung của nền tảng, quản lý tài khoản người dùng và xử lý các vi phạm cấp hệ thống (`[Reasonable Assumption]`).

---

## 3. Giả thuyết giải pháp & Đánh giá rào cản tiếp nhận

### 3.1. Giả thuyết giải pháp đề xuất (Solution Hypothesis)

Nếu **ArenaHub** cung cấp một nền tảng quản lý giải đấu cộng đồng tập trung kết hợp kiến trúc tách biệt luật trò chơi (`Generic Ruleset` và `Game-specific Ruleset`), hệ thống có thể giải quyết trực tiếp 5 nhóm vấn đề đã xác định ở Mục 1:

1. **Hợp nhất vòng đời giải đấu trên một nguồn dữ liệu duy nhất (`Single Source of Truth`):** Tích hợp xuyên suốt từ khâu khởi tạo giải (có chế độ lưu nháp `Draft`), đăng ký cá nhân/đội tuyển, check-in, chia nhánh đến quản lý trận đấu để loại bỏ thao tác sao chép dữ liệu thủ công giữa biểu mẫu, bảng tính và công cụ vẽ nhánh (`[Reasonable Assumption]`).
2. **Kiểm soát chặt chẽ trạng thái trước khi chia nhánh (`Pre-Bracket State Gate`):** Ràng buộc quy trình đóng đăng ký → hoàn tất check-in → loại bỏ `No-show` → khóa tập danh sách hợp lệ trước khi thuật toán tự động xếp hạt giống (`Seeding`), phân bổ suất `BYE` cho nhánh $N \neq 2^k$ và công bố nhánh đấu (`[Documented Evidence]`: `[EVID-07]`, `[EVID-08]`, `[EVID-22]`).
3. **Minh bạch hóa quy trình nộp kết quả, xác nhận chéo & phân xử có lưu vết:** Kết hợp biểu mẫu nộp tỉ số gắn liền tệp ảnh bằng chứng (`Evidence Attachment`), cơ chế xác nhận chéo có giới hạn thời gian (`Confirm / Dispute / Auto-accept`), trạng thái tạm treo `Unvalidated` khi có khiếu nại và lưu nhật ký mọi thao tác can thiệp (`Definitive Report`, `Forfeit`, `Reset`) của Organizer (`[Documented Evidence]`: `[EVID-10]`, `[EVID-11]`, `[EVID-12]`, `[EVID-13]`).
4. **Kiến trúc luật thi đấu mở rộng (`Configurable Ruleset Engine`):** Tách rời Core Tournament Engine khỏi luật từng trò chơi; hỗ trợ `Generic Ruleset` (`Single game`, `BO-N`) cho các game phổ thông và `Custom Ruleset` gắn với phiên bản điều lệ cụ thể cho **Clash of Clans** (tự động kiểm tra và phân định hòa theo Sao → % phá hủy → Thời gian tấn công trung bình) và **Liên Quân Mobile** (quản lý đội hình chính/dự bị và tỉ số loạt trận `BO3/BO5/BO7`) (`[Documented Evidence]`: `[EVID-16]`, `[EVID-17]`, `[EVID-18]`).
5. **Cập nhật nhánh đấu & trạng thái trận đấu theo thời gian thực:** Đồng bộ tức thì kết quả trận đấu, tiến trình đi tiếp trên nhánh đấu và thông báo giải đấu tới người tham gia và khán giả (`Spectator`), giảm phụ thuộc vào việc nhắn tin thủ công trên kênh chat (`[Reasonable Assumption]`).

_(Lưu ý phạm vi: Danh sách tính năng chính thức cho phiên bản MVP sẽ được cân đối và chốt tại Phase 3 – Requirement Analysis sau khi hoàn thành đối chiếu sản phẩm tham khảo ở Phase 2)._

### 3.2. Đánh giá khách quan các rào cản tiếp nhận & Đánh đổi (Theo Nguyên tắc #6)

Theo nguyên tắc đánh giá khách quan giới hạn của ý tưởng trong `01-research-plan.md`, ArenaHub phải đối mặt với 4 rào cản áp dụng thực tế sau:

- **Rào cản thói quen sử dụng kênh giao tiếp sẵn có (`[Documented Evidence]`: `[EVID-21]`, `[EVID-24]`):** Các cộng đồng game thường đã có sẵn máy chủ Discord hoặc nhóm Zalo/Facebook hoạt động ổn định. Nếu buộc người dùng rời bỏ hoàn toàn kênh giao tiếp quen thuộc mà không có liên kết chia sẻ nhanh hoặc trải nghiệm đơn giản, tỷ lệ tham gia có thể bị ảnh hưởng.
- **Ma sát tạo tài khoản & nhập liệu ban đầu (`[Documented Evidence]`: `[EVID-03]`, `[EVID-05]`, `[EVID-25]`):** Yêu cầu mọi thành viên trong đội phải đăng ký tài khoản và khai báo nhiều thông tin ngay từ đầu có thể gây chậm trễ cho các giải cộng đồng quy mô nhỏ hoặc giải tổ chức nhanh trong ngày.
- **Tính chất sử dụng gián đoạn theo sự kiện (`Episodic Usage`) (`[Documented Evidence]`: `[EVID-25]`):** Người dùng chỉ truy cập nền tảng theo từng đợt giải đấu dưới áp lực hạn chót; nếu giao diện không phân tách rõ luồng thao tác theo từng vai trò (Organizer vs. Player vs. Spectator), người dùng dễ gặp lúng túng khi quay lại sử dụng.
- **Đánh đổi giữa tính linh hoạt và tính chuẩn hóa (`[Reasonable Assumption]`):** Các giải cộng đồng thường thay đổi luật linh hoạt theo từng mùa hoặc từng quy mô (ví dụ Clash of Clans 1v1, 3v3 thay vì 5v5 chuẩn). Nếu `Custom Ruleset` thiết kế quá cứng nhắc theo một phiên bản điều lệ duy nhất, hệ thống sẽ mất tính ứng dụng cho các giải biến thể.

---

## 4. Rà soát nghiệm thu Phase 1 & Đầu vào cho Phase 2

### 4.1. Đối chiếu điều kiện nghiệm thu Phase 1 (Theo Mục 6 – `01-research-plan.md`)

1. **Hoàn thiện đầy đủ 4 deliverables trong `docs/01-discovery/`:** Đạt (`01-research-plan.md`, `02-secondary-research.md`, `03-problem-analysis.md`, `04-problem-statement-and-personas.md`).
2. **Minh bạch nguồn tham khảo & mức độ tin cậy:** Đạt (25 bản ghi `EVID-01` → `EVID-25` đủ 6 trường trích dẫn; mọi phân tích đều gắn nhãn `[Documented Evidence]`, `[Reasonable Assumption]` hoặc `[Unverified Hypothesis]`).
3. **Phân tích xuyên suốt 9 miền nghiệp vụ & quy trình As-Is:** Đạt (đã phân tích đủ 9 miền và tách bạch 3 cấp độ workflow trong `03-problem-analysis.md`).
4. **Phân tách vấn đề có bằng chứng với giả thuyết chưa kiểm chứng:** Đạt (đã tách bạch rõ ở Mục 1.1 và Mục 1.2).
5. **Xây dựng Problem Statement, Proto-personas và Solution Hypothesis phù hợp:** Đạt (kèm cảnh báo giả định cho Proto-personas và đánh giá rủi ro/rào cản tiếp nhận).
6. **Ghi nhận giới hạn nghiên cứu & đầu vào giai đoạn tiếp theo:** Đạt (trình bày tại Mục 4.2 bên dưới).

### 4.2. Các vấn đề chuyển tiếp sang Phase 2 (`Product Research / Benchmarking`)

- **Trọng tâm nghiên cứu ở Phase 2 (`AH-002`):**
  - Trải nghiệm và đối chiếu chi tiết cơ chế vận hành, giao diện và trải nghiệm người dùng (UX) của **Toornament**, **Challonge** và **Battlefy** qua các tiêu chí: khởi tạo giải, đăng ký/check-in, quản lý đội, chia nhánh & xử lý `BYE`, nộp/xác nhận kết quả, phân xử tranh chấp và cập nhật thời gian thực.
  - Đánh giá **Competitive Gap** để xác định cách ArenaHub thiết kế luồng thao tác gọn nhẹ (giảm `Launch Anxiety` và ma sát nhập liệu) đồng thời giải quyết khoảng trống hỗ trợ luật thi đấu đặc thù của **Clash of Clans** và **Liên Quân Mobile**.
- **Danh sách giả thuyết chưa kiểm chứng (`[Unverified Hypothesis]`) cần tiếp tục theo dõi ở Phase 3–9:**
  - Mức độ chấp nhận tạo tài khoản mới của người chơi mobile tại Việt Nam khi tham gia giải cộng đồng.
  - Ngưỡng số bước cấu hình tối đa mà Organizer phong trào chấp nhận khi khởi tạo giải đấu mới.
  - Mức độ cần thiết của tính năng lưu vết chỉnh sửa tỉ số (`Audit Log`) và cấu hình luật biến thể trong giai đoạn thử nghiệm người dùng thực tế (Phase 9).

================================================================================

## FILE: docs\02-requirements\01-product-benchmarking-report.md

================================================================================

# Phase 2 – Product Research: Product Benchmarking Report

- **Mã tài liệu:** `AH-PROD-001`
- **Dự án:** ArenaHub – Multi-game Community Tournament Management Platform
- **Giai đoạn:** Phase 2 – Product Research (`AH-002`)
- **Tài liệu tham chiếu:** `01-research-plan.md` (`AH-DISC-001`), `02-secondary-research.md` (`AH-DISC-002`), `03-problem-analysis.md` (`AH-DISC-003`), `04-problem-statement-and-personas.md` (`AH-DISC-004`)
- **Trạng thái:** Completed
- **Cập nhật lần cuối:** 07/12/2026

---

## 1. Mục tiêu, Phạm vi & Quy chuẩn đánh giá

### 1.1. Mục tiêu nghiên cứu sản phẩm tham khảo

Báo cáo này thực hiện đối chiếu chuyên sâu ba nền tảng quản lý giải đấu hiện hành gồm **Toornament**, **Challonge** và **Battlefy** nhằm:

1. Phân tích cách từng nền tảng thiết kế luồng nghiệp vụ xuyên suốt vòng đời giải đấu dưới góc nhìn của ba nhóm vai trò chính: **Organizer**, **Player / Team**, và **Spectator**.
2. Đánh giá điểm mạnh nghiệp vụ cần học hỏi cùng các hạn chế về trải nghiệm người dùng (UI/UX) hoặc rào cản tiếp nhận đã được nhận diện ở Phase 1 (`[EVID-01]` → `[EVID-25]`).
3. Tạo cơ sở dữ liệu khách quan cho tài liệu `02-competitive-gap-and-features.md` (`AH-PROD-002`) để xác định khoảng trống cạnh tranh (Competitive Gap) và đề xuất danh sách tính năng định hướng cho ArenaHub.

### 1.2. Ranh giới phạm vi Phase 2

- **Không sao chép máy móc:** Việc một nền tảng tham khảo sở hữu một tính năng cụ thể không đồng nghĩa ArenaHub phải triển khai tính năng tương tự; mọi tính năng học hỏi đều phải gắn với bài toán và điểm nghẽn đã chứng minh ở Phase 1.
- **Chưa chốt phạm vi MVP:** Các nhận định trong báo cáo này phục vụ việc định vị sản phẩm; việc chốt chính thức danh sách tính năng MVP (`CONFIRMED`), viết Functional/Non-functional Requirements và Business Rules thuộc **Phase 3 – Requirement Analysis (`AH-003`)**.

### 1.3. Quy chuẩn nhãn đánh giá & Phân loại nguồn nhận định

**Nhãn mức độ hỗ trợ tính năng trên phiên bản miễn phí / tiêu chuẩn:**

- **`Full Support`**: Nền tảng hỗ trợ đầy đủ quy trình nghiệp vụ ngay ở gói miễn phí, không cần công cụ ngoài hỗ trợ.
- **`Partial / Workaround`**: Nền tảng chỉ hỗ trợ một phần quy trình hoặc buộc người dùng xử lý gián tiếp thông qua thao tác thủ công/công cụ bên ngoài.
- **`Paid Tier Only`**: Tính năng chỉ mở khóa khi nâng cấp lên gói trả phí (như gói Pro/Enterprise).
- **`Not Supported`**: Nền tảng không hỗ trợ cơ chế nghiệp vụ này.

**Nhãn phân loại nguồn nhận định:**

- **`[Verified Mechanism]`**: Cơ chế nghiệp vụ đã được xác minh trực tiếp qua tài liệu chính thức của nền tảng (`[EVID-01]` → `[EVID-16]`) hoặc giao diện vận hành thực tế.
- **`[UI/UX Observation]`**: Đánh giá về độ trực quan, số bước thao tác, luồng điều hướng và khả năng hiển thị trên thiết bị của người phân tích.
- **`[Reasonable Assumption]`**: Suy luận logic từ cấu trúc sản phẩm kết hợp với bối cảnh giải đấu cộng đồng đã phân tích ở Phase 1.

---

## 2. Phân tích chuyên sâu từng nền tảng tham khảo

### 2.1. Toornament

#### Định vị & Đối tượng mục tiêu

- Toornament được thiết kế theo hướng nền tảng quản trị giải đấu chuyên sâu, phục vụ các đơn vị tổ chức sự kiện esports bán chuyên đến chuyên nghiệp, giải đấu nhiều giai đoạn hoặc chuỗi giải có hệ thống phân quyền quản trị nhiều nhân sự (`[Verified Mechanism]`: `[EVID-01]`, `[EVID-20]`).

#### Cơ chế vận hành nổi bật (`[Verified Mechanism]`)

- **Kiến trúc khởi tạo phân cấp (`Project → Tournament`):** Organizer tạo một `Project` tổng trước khi khởi tạo từng `Tournament` bên trong, hỗ trợ mời nhiều `Administrator` cùng phân quyền quản lý và kiểm soát trạng thái hiển thị `Private` (ẩn khi đang cấu hình) hoặc `Publish` (công khai kèm widget nhúng và liên kết đăng ký) (`[EVID-01]`).
- **Kiểm soát đăng ký & hồ sơ hai tầng (`Team` vs. `Player`):** Cho phép giới hạn số lượng đăng ký, đặt khung thời gian mở/đóng, bắt buộc sử dụng đội cố định (`Permanent Teams`), kiểm tra điều kiện hồ sơ (`Country`, `Birthdate`) và tạo các trường thông tin tùy chỉnh (`Custom Fields`) tách biệt cho cấp đội và cấp từng thành viên (`In-Game ID`, `Discord ID`) (`[EVID-02]`, `[EVID-05]`). Đơn đăng ký đi qua vòng đời `Pending` → `Accepted / Refused` (hoặc tự động duyệt) kèm email thông báo tùy biến (`[EVID-02]`).
- **Cấu hình quy mô đội hình & thể thức trận kế thừa:** Thiết lập ngưỡng thành viên `Min/Max` (khoảng chênh lệch dành cho dự bị `Stand-Ins` và huấn luyện viên `Coach`) (`[EVID-04]`). Hỗ trợ cấu hình thể thức trận (`Single game`, `BO-N`, `Home and away`, `Fixed games`) và cơ chế tính điểm (`Score-based`, `Result-based`) theo 5 cấp kế thừa từ `Tournament` xuống `Stage`, `Group`, `Round` và `Match` (`[EVID-16]`).
- **Quy trình phân xử tranh chấp chuẩn hóa:** Khi một bên báo cáo tỉ số và đối thủ nhấn `Dispute` kèm tỉ số đối lập, trận đấu tự động chuyển sang trạng thái tạm treo `unvalidated` cho đến khi Admin xem xét cả hai báo cáo và nhập kết quả quyết định cuối cùng (`definitive report`) (`[EVID-13]`).

#### Điểm mạnh nên học hỏi

- Tách bạch rõ trạng thái chuẩn bị (`Private`) với công bố (`Publish`), giúp giảm tâm lý lo công bố nhầm giải chưa hoàn thiện (`[EVID-01]`, `[EVID-25]`).
- Cấu trúc dữ liệu `Team` và `Player` hai tầng kèm `In-Game ID` rõ ràng (`[EVID-05]`).
- Luồng trạng thái tranh chấp `Reported → Unvalidated → Admin Definitive Report` mạch lạc, bảo toàn tính toàn vẹn nhánh đấu (`[EVID-13]`).

#### Hạn chế & Rào cản UX cần tránh

- **Độ phức tạp cấu hình cao (`[UI/UX Observation]`):** Bảng điều khiển chia nhiều tầng menu (`Settings`, `Participants`, `Structure`, `Matches`, `Placements`) khiến người tổ chức giải cộng đồng nhỏ mất nhiều thời gian làm quen và dễ gặp `Organizer Launch Anxiety` (`[EVID-25]`).
- **Giới hạn gói miễn phí (`[Verified Mechanism]`):** Một số trường tùy biến mở rộng (như nhóm trường tiếp thị/mạng xã hội) chỉ khả dụng từ gói trả phí `Pro` (`[EVID-05]`).
- **Thiếu luật đặc thù game (`[Verified Mechanism]`):** Không tích hợp sẵn logic kiểm tra và phân định hòa đa tầng cho Clash of Clans (`[EVID-17]`) hay ràng buộc đội hình/tỉ số loạt trận cho Liên Quân Mobile (`[EVID-18]`).

---

### 2.2. Challonge

#### Định vị & Đối tượng mục tiêu

- Challonge tập trung vào sự gọn nhẹ, tốc độ khởi tạo nhánh đấu nhanh và khả năng tiếp cận tức thì, là lựa chọn phổ biến cho các giải cộng đồng quy mô nhỏ và giải định kỳ hàng tuần (`weeklies / locals`) (`[Verified Mechanism]`: `[EVID-21]`, `[EVID-24]`).

#### Cơ chế vận hành nổi bật (`[Verified Mechanism]`)

- **Tiếp nhận người tham gia không ma sát tài khoản (`Display Name` & `Bulk Add`):** Ngoài trang đăng ký công khai, Organizer có thể nhập trực tiếp tên hiển thị (`Display Name`) hoặc dán danh sách nhiều người/đội cùng lúc (`Bulk Add` theo định dạng `Display Name`, `Username` hoặc `Email`) mà **không bắt buộc người chơi phải tạo tài khoản Challonge** (`[EVID-03]`). Hỗ trợ chỉnh sửa tên (`Edit`), thay thế người chơi (`Substitute`) hoặc xóa (`Remove`) trực tiếp trên danh sách (`[EVID-03]`).
- **Thuật toán sinh nhánh loại trực tiếp & Xử lý `BYE`:** Tự động tính toán suất miễn đấu (`BYE`) khi tổng số đội N ≠ 2^k bằng cách tổ chức vòng sơ loại cho nhóm hạt giống thấp và dồn các suất `BYE` để đưa nhánh về lũy thừa của 2 từ Vòng 2 (`[EVID-07]`).
- **Đính kèm bằng chứng & Nhập tỉ số theo set:** Khi bật `Match Attachments`, người chơi có thể tải ảnh chụp màn hình kèm mô tả giải thích trước khi nhập tỉ số từng set (`Add A Set`) và xác nhận đội thắng (`Verify The Winner`) (`[EVID-11]`).
- **Xử lý bỏ cuộc & Thông báo giải:** Thao tác `Remove` một người/đội đang thi đấu sẽ gạch tên trên nhánh đấu và tự động tính xử thua (`Forfeit`) cho toàn bộ các trận đang mở của đối tượng đó để đẩy đối thủ đi tiếp (`[EVID-14]`). Hỗ trợ tạo và ghim thông báo (`Tournament Announcements`) gửi qua thông báo nội bộ, email và liên kết chia sẻ (`[EVID-15]`).

#### Điểm mạnh nên học hỏi

- Luồng tạo giải đấu gói gọn trong một biểu mẫu trực quan, cho phép dựng nhánh và vận hành chỉ trong vài phút (`[UI/UX Observation]`).
- Cơ chế `Display Name` và `Bulk Add` giải quyết hiệu quả tình trạng người chơi xác nhận sát giờ hoặc ngại tạo tài khoản mới ở giải phong trào (`[EVID-03]`, `[EVID-24]`).
- Gộp chung bước tải ảnh bằng chứng (`Attachments`) và nhập điểm (`Report Scores`) trong cùng một luồng thao tác của người chơi (`[EVID-11]`).

#### Hạn chế & Khoảng trống nghiệp vụ

- **Quản lý đội tuyển sơ sài (`[Verified Mechanism]`):** Không hỗ trợ cấu trúc quản lý thành viên chính thức/dự bị (`Min/Max Roster`), liên kết mời đồng đội hay phân quyền đội trưởng chuyên sâu ở gói cơ bản.
- **Thiếu quy trình xác nhận chéo & tự động duyệt (`[Verified Mechanism]`):** Không có đồng hồ đếm ngược để đối thủ `Confirm / Dispute` và tự động chấp nhận tỉ số khi hết giờ (`Auto-accept`).
- **Xử thua thiếu linh hoạt (`[Verified Mechanism]`):** Cơ chế `Remove` áp dụng `Forfeit` cho toàn bộ các trận đang mở trong giải thay vì xử thua từng trận đơn lẻ (`[EVID-14]`).
- **Cập nhật nhánh đấu tĩnh (`[UI/UX Observation]`):** Khán giả theo dõi nhánh đấu thường phải tải lại trang thủ công để thấy tỉ số mới nhất nếu không bật tính năng truyền hình/tích hợp mở rộng.

---

### 2.3. Battlefy

#### Định vị & Đối tượng mục tiêu

- Battlefy định vị theo hướng vận hành giải đấu trực tuyến khép kín trong ngày thi đấu (`Game Day Experience`), mạnh về tự động hóa quy trình lập đội, điểm danh trận đấu và xác nhận kết quả giữa hai bên thi đấu (`[Verified Mechanism]`: `[EVID-06]`, `[EVID-10]`, `[EVID-21]`).

#### Cơ chế vận hành nổi bật (`[Verified Mechanism]`)

- **Luồng lập đội & Kích hoạt tham gia tự động (`Auto-Join`):** Đội trưởng chọn đội sẵn có theo game hoặc tạo đội mới ngay trong luồng đăng ký, chia sẻ `Invite Link` để đồng đội tự điền thông tin gia nhập; hệ thống hiển thị số thành viên còn thiếu và kích hoạt `Auto-Join` ngay khi đội đạt đủ quân số tối thiểu (`[EVID-06]`).
- **Quản lý đội hình `Active Roster` & Khóa nhân sự:** Cho phép đội tự do luân chuyển sử dụng các thành viên chính thức (`Starters`) và dự bị (`Substitutes`) thuộc danh sách `Active Roster` giữa các trận, đồng thời khóa chỉnh sửa danh sách và thông tin đăng ký (`In-Game Name`) khi giải bắt đầu (`[EVID-06]`).
- **Kiểm soát `Seeding` gắn với phân bổ `BYE`:** Bắt buộc tạo suất `BYE` khi số đội không phải lũy thừa của 2 và luôn ưu tiên cấp suất `BYE` cho nhóm hạt giống cao nhất (`higher seeds first`), cho phép Organizer điều phối đội nhận `BYE` thông qua thứ tự hạt giống (`[EVID-08]`).
- **Tự động hóa điều phối & Xác nhận chéo trên `Match Page`:** Hỗ trợ điểm danh từng trận (`Match Check-in`: nút `I'm Ready` kèm đồng hồ đếm ngược tự động xử thua bên vắng mặt) (`[EVID-10]`). Sau trận đấu, người chơi báo cáo tỉ số từng ván; nếu bật xác nhận đối thủ, hệ thống chạy đồng hồ đếm ngược để đối thủ `Confirm` hoặc `Dispute`, và tự động chấp nhận kết quả (`accepted automatically`) nếu hết giờ mà đối thủ không phản hồi (`[EVID-10]`).
- **Kiểm tra hợp lệ tỉ số theo `Best-of-N` & Đặt lại trận (`Reset`):** Hệ thống tự động chặn các tỉ số vô lý so với thể thức đã chọn (ví dụ trận `BO3` chỉ nhận `2-0` hoặc `2-1`, báo lỗi nếu nhập `3-0`), đồng thời cho phép Organizer nhấn `Reset` để đưa trận đấu về trạng thái ban đầu khi cần (`[EVID-12]`).

#### Điểm mạnh nên học hỏi

- Cơ chế `Auto-Join` dựa trên quân số tối thiểu giúp tự động hóa việc kiểm tra điều kiện đủ người của đội tuyển (`[EVID-06]`).
- `Match Check-in` (`I'm Ready` + đếm ngược) giảm mạnh khối lượng gọi trận và xử thua vắng mặt thủ công của Organizer (`[EVID-10]`).
- Quy trình xác nhận chéo có thời hạn (`Confirm / Dispute / Auto-accept on timeout`) giúp trận đấu tự động trôi chảy mà không phụ thuộc 100% vào trọng tài (`[EVID-10]`).
- Kiểm tra ràng buộc logic tỉ số theo `Best-of-N` ngăn ngừa lỗi nhập liệu cơ bản (`[EVID-12]`).

#### Hạn chế & Rào cản UX cần tránh

- **Rào cản tài khoản bắt buộc cho toàn đội (`[Verified Mechanism]`):** Mọi thành viên trong đội đều phải có tài khoản Battlefy và truy cập link mời để điền thông tin trước khi đội hoàn tất đăng ký, gây ma sát lớn cho các giải phong trào nhanh (`[EVID-06]`, `[EVID-25]`).
- **Bất tiện khi sửa thông tin sau giờ bắt đầu (`[Verified Mechanism]`):** Người chơi muốn sửa `In-Game Name` sau khi giải chạy phải rời giải (`Unjoin`) đăng ký lại hoặc nhờ Organizer sửa tay từng người (`[EVID-06]`).
- **Tách rời biểu mẫu nhập điểm với ảnh bằng chứng & Thiếu Audit Log (`[Verified Mechanism]`):** Ảnh bằng chứng thường phải gửi qua `Match Chat` thay vì gắn trực tiếp vào form báo cáo tỉ số (`[EVID-10]`), và thao tác `Reset` của Organizer chưa lưu vết lịch sử chỉnh sửa (`[EVID-12]`).

---

## 3. Feature Comparison Matrix (Ma trận so sánh 10 tiêu chí)

Phần này đối chiếu trực tiếp ba nền tảng tham khảo theo 10 tiêu chí chuẩn của dự án. Mục 3.1 là bảng tóm tắt nhãn mức độ hỗ trợ; Mục 3.2 là chi tiết cơ chế cốt lõi của từng tiêu chí.

### 3.1. Bảng tóm tắt mức độ hỗ trợ

| STT | Tiêu chí                 | Toornament                                        | Challonge                                         | Battlefy                                             |
| --- | ------------------------ | ------------------------------------------------- | ------------------------------------------------- | ---------------------------------------------------- |
| 1   | Tournament Creation      | `Full Support`                                    | `Full Support`                                    | `Full Support`                                       |
| 2   | Participant Registration | `Full Support`                                    | `Full Support`                                    | `Full Support`                                       |
| 3   | Team Management          | `Full Support`                                    | `Partial / Workaround`                            | `Full Support`                                       |
| 4   | Tournament Formats       | `Full (Generic)` / `Not Supported (Custom Rules)` | `Full (Generic)` / `Not Supported (Custom Rules)` | `Full (Generic)` / `Not Supported (Custom Rules)`    |
| 5   | Bracket Management       | `Full Support`                                    | `Full Support`                                    | `Full Support`                                       |
| 6   | Match Management         | `Full Support`                                    | `Partial / Workaround`                            | `Full Support`                                       |
| 7   | Result Verification      | `Full (Dispute)` / `Partial (Evidence & Audit)`   | `Partial / Workaround`                            | `Full (Verification)` / `Partial (Evidence & Audit)` |
| 8   | Real-time Updates        | `Partial / Workaround`                            | `Partial / Workaround`                            | `Full Support`                                       |
| 9   | Leaderboard              | `Full Support`                                    | `Full Support`                                    | `Full Support`                                       |
| 10  | User Experience (UI/UX)  | `Partial / Workaround`                            | `Full (Simplicity)`                               | `Partial / Workaround`                               |

### 3.2. Chi tiết theo từng tiêu chí

#### Tiêu chí 1 – Tournament Creation

_Thiết lập giải, Draft/Preview, độ phức tạp._

- **Toornament – `Full Support`:** Phân cấp `Project → Tournament`, tách trạng thái `Private` và `Publish`, phân quyền nhiều Admin (`[EVID-01]`). Nhiều tầng cấu hình nên độ phức tạp cao (`[UI/UX Observation]`).
- **Challonge – `Full Support`:** Khởi tạo trên một màn hình gọn nhẹ, tốc độ dựng giải nhanh nhất; hỗ trợ lưu nháp/ẩn giải trước khi công bố (`[UI/UX Observation]`).
- **Battlefy – `Full Support`:** Khởi tạo theo từng bước hướng dẫn (`Wizard`: Basic Info, Format, Registration, Rules), hỗ trợ lưu nháp `Draft` trước khi `Publish` (`[UI/UX Observation]`).

#### Tiêu chí 2 – Participant Registration

_Cá nhân/Đội, duyệt đơn, nhập nhanh, check-in._

- **Toornament – `Full Support`:** Tự đăng ký qua link, duyệt đơn `Pending → Accepted/Refused`, điều kiện hồ sơ (`Country`, `Birthdate`), `Custom Fields` (`[EVID-02]`, `[EVID-05]`). Cần tài khoản để dùng đủ tính năng (`[EVID-01]`).
- **Challonge – `Full Support`:** Đăng ký công khai hoặc nhập tay `Display Name` / `Bulk Add` **không cần tài khoản** (`[EVID-03]`), hỗ trợ check-in trước giải. Thiếu kiểm tra điều kiện hồ sơ chuyên sâu.
- **Battlefy – `Full Support`:** Tự đăng ký cá nhân/đội, hỗ trợ Check-in trước giải và danh sách chờ. Bắt buộc người tham gia phải đăng ký tài khoản nền tảng (`[EVID-06]`).

#### Tiêu chí 3 – Team Management

_Giới hạn Min/Max, mời thành viên, đội trưởng, khóa đội hình._

- **Toornament – `Full Support`:** Cấu hình `Min/Max Roster` (tách chính thức và `Stand-Ins/Coach`), ràng buộc `Permanent Teams`, `Custom Fields` hai cấp `Team/Player` (`[EVID-02]`, `[EVID-04]`, `[EVID-05]`).
- **Challonge – `Partial / Workaround`:** Hỗ trợ đăng ký theo tên đội hoặc mời qua tài khoản (`[EVID-03]`), nhưng gói cơ bản thiếu quản lý chi tiết thành viên chính/dự bị và phân quyền đội trưởng.
- **Battlefy – `Full Support`:** Tạo đội, mời đồng đội qua `Invite Link`, tự động kích hoạt khi đủ quân số (`Auto-Join`), luân chuyển `Starters/Substitutes` trong `Active Roster` và khóa khi giải chạy (`[EVID-06]`).

#### Tiêu chí 4 – Tournament Formats

_Cấu trúc nhánh, BO-N, hỗ trợ luật riêng từng game._

- **Toornament – `Full Support (Generic)` / `Not Supported (Custom Rules)`:** Hỗ trợ đa giai đoạn (`Groups`, `Swiss`, `Elimination`), thể thức trận kế thừa 5 cấp (`BO-N`, `Fixed games`), tính điểm `Score/Result-based` (`[EVID-16]`). Không có engine tính luật riêng cho CoC/Liên Quân.
- **Challonge – `Full Support (Generic)` / `Not Supported (Custom Rules)`:** Hỗ trợ `Single/Double Elimination`, `Round Robin`, `Swiss`, `Two-Stage` và ghi nhận điểm theo set. Không có bộ kiểm tra luật đặc thù cho CoC hay Liên Quân Mobile.
- **Battlefy – `Full Support (Generic)` / `Not Supported (Custom Rules)`:** Hỗ trợ `Single/Double Elimination`, `Round Robin`, `Swiss`, `Battle Royale` và ràng buộc tỉ số `Best-of-N` (`[EVID-12]`). Không hỗ trợ tính chỉ số đặc thù CoC hay Global Ban-Pick Liên Quân.

#### Tiêu chí 5 – Bracket Management

_Sinh nhánh tự động, Seeding, BYE, đẩy đội thắng._

- **Toornament – `Full Support`:** Tự động sinh nhánh theo cấu trúc giai đoạn, hỗ trợ xếp hạt giống, phân bổ `BYE` cho số đội lẻ và tự động đẩy đội thắng vào vòng sau.
- **Challonge – `Full Support`:** Tự động sinh nhánh, kéo-thả xếp hạt giống, tự động dồn suất `BYE` về lũy thừa của 2 từ vòng 2 (`[EVID-07]`) và tự động cập nhật tiến trình.
- **Battlefy – `Full Support`:** Tự động sinh nhánh, xếp hạt giống gắn chặt với quy tắc cấp `BYE` cho hạt giống cao nhất trước (`higher seeds first`) (`[EVID-08]`) và tự động đẩy đội thắng.

#### Tiêu chí 6 – Match Management

_Lập lịch vòng/trận, Match Check-in, phòng đấu._

- **Toornament – `Full Support`:** Gán giờ thi đấu từng trận hoặc hàng loạt theo vòng (`Match Overview`) gắn với `Tournament Timezone` (`[EVID-09]`), hỗ trợ thông tin phòng đấu.
- **Challonge – `Partial / Workaround`:** Hỗ trợ gán giờ dự kiến cho trận đấu và mở phòng thảo luận trận, nhưng thiếu cơ chế điểm danh tự động xử thua ở cấp từng trận (`Match Check-in`).
- **Battlefy – `Full Support`:** Lập lịch theo vòng/trận, tích hợp `Match Check-in` (`I'm Ready` kèm đếm ngược tự động xử thua vắng mặt) và `Match Chat` riêng từng trận (`[EVID-10]`).

#### Tiêu chí 7 – Result Verification

_Nộp tỉ số, Evidence Upload, xác nhận chéo, Dispute, lưu vết._

- **Toornament – `Full Support (Dispute)` / `Partial (Evidence & Audit)`:** Người chơi báo cáo tỉ số, đối thủ `Dispute` → chuyển trạng thái `unvalidated` → Admin chốt `definitive report` (`[EVID-13]`). Thiếu nhật ký lưu vết (`Audit Log`) chi tiết.
- **Challonge – `Partial / Workaround`:** Hỗ trợ đính kèm ảnh bằng chứng (`Match Attachments`) ngay lúc nhập điểm (`[EVID-11]`) và xử thua toàn giải (`Forfeit`) (`[EVID-14]`). Thiếu xác nhận chéo `Auto-accept` và xử thua từng trận lẻ.
- **Battlefy – `Full Support (Verification)` / `Partial (Evidence & Audit)`:** Báo cáo tỉ số từng ván, đối thủ xác nhận chéo (`Confirm / Dispute / Auto-accept on timeout`), kiểm tra logic `BO-N`, hỗ trợ `Reset` (`[EVID-10]`, `[EVID-12]`). Ảnh gửi qua chat; thiếu `Audit Log`.

#### Tiêu chí 8 – Real-time Updates

_Cập nhật tức thì nhánh đấu & tỉ số cho người chơi/khán giả._

- **Toornament – `Partial / Workaround`:** Cập nhật dữ liệu trên trang công khai và widget nhúng (`[EVID-01]`), nhưng người xem thường phải làm mới trang để cập nhật diễn biến nhánh đấu mới nhất (`[UI/UX Observation]`).
- **Challonge – `Partial / Workaround`:** Nhánh đấu cập nhật ngay sau khi lưu tỉ số; có tính năng đồng bộ trực tiếp hạn chế, khán giả phổ thông thường phải tải lại trang thủ công (`[UI/UX Observation]`).
- **Battlefy – `Full Support`:** Trang trận đấu (`Match Page`) và nhánh đấu cập nhật trạng thái check-in, đồng hồ đếm ngược và tỉ số gần như tức thì cho hai đội tham gia (`[EVID-10]`, `[UI/UX Observation]`).

#### Tiêu chí 9 – Leaderboard

_Bảng xếp hạng / Thứ hạng chung cuộc sau giải._

- **Toornament – `Full Support`:** Tự động tính bảng xếp hạng vòng bảng (`Standings`) và tổng hợp thứ hạng chung cuộc (`Placements`) toàn giải.
- **Challonge – `Full Support`:** Tự động hiển thị bảng xếp hạng (`Standings`) cho vòng tròn/Swiss và thứ hạng cuối cùng (`Final Standings`) cho nhánh loại trực tiếp.
- **Battlefy – `Full Support`:** Tự động cập nhật bảng xếp hạng vòng bảng và danh sách thứ hạng chung cuộc (`Standings`) sau khi kết thúc nhánh đấu.

#### Tiêu chí 10 – User Experience (UI/UX)

_Trực quan theo vai trò, Responsive mobile, rào cản người mới._

- **Toornament – `Partial / Workaround`:** Phân tách rõ `Organizer Dashboard` và `Participant Dashboard`, nhưng mật độ tính năng lớn gây độ dốc làm quen cao cho giải cộng đồng nhỏ (`[UI/UX Observation]`).
- **Challonge – `Full Support (Simplicity)`:** Giao diện đơn giản, dễ thao tác nhanh cho người mới và xem nhánh đấu tốt trên di động; đánh đổi bằng việc thiếu các luồng quản trị chuyên sâu (`[UI/UX Observation]`).
- **Battlefy – `Partial / Workaround`:** Trải nghiệm ngày thi đấu (`Match Page`) trực quan trên cả web và di động (`[EVID-06]`, `[EVID-10]`), nhưng quy trình tạo tài khoản và mời đội nhiều bước gây ma sát ban đầu (`[UI/UX Observation]`).

---

## 4. Đánh giá trải nghiệm đa vai trò & Soi chiếu rào cản tiếp nhận

Đối chiếu ba nền tảng tham khảo với 4 **Proto-personas** và các rào cản tiếp nhận đã nhận diện ở Phase 1 (`AH-DISC-004`) cho thấy các đánh đổi quan trọng sau:

### 4.1. Góc nhìn Tournament Organizer (`Proto-persona: Minh`)

- **Sự đánh đổi giữa tốc độ và khả năng kiểm soát:** Challonge giúp Organizer dựng giải nhanh trong vài phút (`[EVID-24]`), nhưng thiếu kiểm soát chặt chẽ đội hình và xác nhận kết quả tự động. Ngược lại, Toornament và Battlefy cung cấp bộ công cụ kiểm soát đầy đủ (`Custom Fields`, `Match Check-in`, `Dispute`), nhưng yêu cầu cấu hình nhiều bước dễ gây tâm lý lo ngại công bố nhầm (`Organizer Launch Anxiety`) (`[EVID-25]`).
- **Gánh nặng vận hành luật game đặc thù:** Cả ba nền tảng đều dừng ở tầng `Generic Ruleset` (đếm số ván thắng hoặc tổng điểm nguyên). Khi tổ chức giải **Clash of Clans 5v5** (`[EVID-17]`) hoặc **Liên Quân Mobile** (`[EVID-18]`, `[EVID-19]`), Organizer vẫn phải tự kiểm tra ảnh chụp màn hình bên ngoài để tính tổng sao, phần trăm phá hủy, thời gian tấn công trung bình hay kiểm soát lượt thay người dự bị.

### 4.2. Góc nhìn Team Captain & Player (`Proto-persona: Hoàng`)

- **Ma sát tài khoản & Nhập liệu ban đầu:** Mô hình bắt buộc toàn bộ thành viên phải tạo tài khoản và tự điền thông tin qua link mời như Battlefy (`[EVID-06]`) đảm bảo tính chính xác dữ liệu nhưng làm chậm quá trình đăng ký ở các giải cộng đồng quy mô nhỏ (`[EVID-03]`, `[EVID-25]`).
- **Trải nghiệm nộp kết quả & Bằng chứng:** Challonge cho phép đính kèm ảnh bằng chứng trực tiếp trong biểu mẫu nhập điểm (`[EVID-11]`), trong khi Battlefy tối ưu quy trình xác nhận chéo có thời hạn (`Confirm / Dispute / Auto-accept`) (`[EVID-10]`). Việc kết hợp cả hai cơ chế này trong cùng một luồng sẽ giúp người chơi thao tác liền mạch trên cả máy tính lẫn điện thoại.

### 4.3. Góc nhìn Spectator (`Proto-persona: Lan`)

- **Truy cập công khai & Cập nhật tức thì:** Cả ba nền tảng đều cho phép Spectator xem thông tin giải và nhánh đấu mà không cần đăng nhập (`[EVID-01]`). Tuy nhiên, nếu thiếu cập nhật nhánh đấu theo thời gian thực (WebSocket), người theo dõi giải cộng đồng vẫn phải tải lại trang liên tục hoặc chờ thông báo thủ công trên kênh chat (`[EVID-15]`, `[EVID-23]`).

---

## 5. Kết luận Benchmarking & Bàn giao sang `02-competitive-gap-and-features.md`

### 5.1. Bài học thiết kế chắt lọc từ 3 nền tảng tham khảo

- **Từ Challonge:** Học hỏi luồng khởi tạo giải gọn nhẹ và trải nghiệm hiển thị nhánh đấu trực quan, dễ tiếp cận cho người dùng mới.
- **Từ Battlefy:** Học hỏi cơ chế kích hoạt đội theo quân số tối thiểu, xác nhận kết quả chéo có giới hạn thời gian (`Confirm / Dispute / Auto-accept`) và kiểm tra tính hợp lệ của tỉ số theo thể thức `Best-of-N`.
- **Từ Toornament:** Học hỏi việc tách trạng thái lưu nháp (`Private/Draft`) trước khi công bố (`Publish`), cấu trúc dữ liệu hai tầng `Team/Player` (`In-Game ID`) và luồng trạng thái phân xử tranh chấp (`Unvalidated → Definitive Report`).

### 5.2. Đầu vào bàn giao sang Tài liệu 2 (`02-competitive-gap-and-features.md` – `AH-PROD-002`)

- Sử dụng bảng tóm tắt 10 tiêu chí ở Mục 3.1 (và chi tiết ở Mục 3.2) làm căn cứ chỉ ra **5 khoảng trống cạnh tranh (Competitive Gaps)** của thị trường hiện tại đối với giải đấu cộng đồng.
- Xây dựng định vị khác biệt (**ArenaHub's Differentiation**) và phân loại danh sách tính năng đề xuất (**Proposed Feature List**) chuẩn bị cho Phase 3 (`Requirement Analysis`).

================================================================================

## FILE: docs\02-requirements\02-competitive-gap-and-features.md

================================================================================

# Phase 2 – Product Research: Competitive Gap & Proposed Features

- **Mã tài liệu:** `AH-PROD-002`
- **Dự án:** ArenaHub – Multi-game Community Tournament Management Platform
- **Giai đoạn:** Phase 2 – Product Research (`AH-002`)
- **Tài liệu tham chiếu:** `01-research-plan.md` (`AH-DISC-001`), `02-secondary-research.md` (`AH-DISC-002`), `03-problem-analysis.md` (`AH-DISC-003`), `04-problem-statement-and-personas.md` (`AH-DISC-004`), `01-product-benchmarking-report.md` (`AH-PROD-001`)
- **Trạng thái:** Completed
- **Cập nhật lần cuối:** 07/12/2026

---

## 1. Mục tiêu & Nguyên tắc định vị sản phẩm

### 1.1. Mục tiêu tài liệu

Tài liệu này tổng hợp kết quả đối chiếu 10 tiêu chí giữa **Toornament**, **Challonge** và **Battlefy** từ báo cáo `01-product-benchmarking-report.md` (`AH-PROD-001`) kết hợp với 5 điểm nghẽn vận hành và 4 rào cản tiếp nhận đã chứng minh ở Phase 1 (`AH-DISC-003`, `AH-DISC-004`) nhằm:

1. Xác định các khoảng trống cạnh tranh (**Competitive Gaps**) mà ba nền tảng hiện hành chưa đáp ứng trọn vẹn cho giải đấu game cộng đồng quy mô nhỏ và vừa.
2. Định vị rõ giá trị cốt lõi và điểm khác biệt của **ArenaHub** (**Differentiation**).
3. Đề xuất danh sách tính năng định hướng (**Proposed Feature List**) phân tách rõ nhóm ứng viên cho phiên bản MVP và nhóm trì hoãn sang Post-MVP để làm đầu vào cho **Phase 3 – Requirement Analysis (`AH-003`)**.

### 1.2. Nguyên tắc quản trị phạm vi

- **Trạng thái đề xuất (`PROPOSED`):** Toàn bộ tính năng nêu trong Mục 4.1 của tài liệu này mang trạng thái **`PROPOSED`** (ứng viên định hướng), chưa phải phạm vi MVP đã phê duyệt chính thức (`CONFIRMED`).
- **Chốt phạm vi ở Phase 3:** Việc lựa chọn chính thức danh sách tính năng MVP, đặc tả Functional/Non-functional Requirements và Business Rules sẽ được thực hiện trong tài liệu SRS ở Phase 3 (`AH-003`).

---

## 2. Competitive Gap Analysis (Phân tích khoảng trống cạnh tranh)

Soi chiếu bảng ma trận so sánh 10 tiêu chí của **Toornament**, **Challonge** và **Battlefy** (`AH-PROD-001`) với bối cảnh vận hành giải đấu cộng đồng cho thấy 5 khoảng trống cạnh tranh chính:

### Gap 1: Sự đánh đổi giữa tốc độ thiết lập và khả năng kiểm soát quy trình

- **Hiện trạng trên 3 nền tảng tham khảo:** Challonge đạt mức `Full Support (Simplicity)` ở trải nghiệm khởi tạo gọn nhẹ và cơ chế nhập nhanh `Display Name` / `Bulk Add` không cần tài khoản, nhưng đánh đổi bằng việc thiếu quản lý đội hình chi tiết (`Partial / Workaround` ở Team Management) và thiếu xác nhận kết quả tự động (`Partial / Workaround` ở Result Verification). Ngược lại, Toornament và Battlefy cung cấp bộ kiểm soát đầy đủ nhưng yêu cầu cấu hình nhiều tầng menu hoặc bắt buộc 100% thành viên tạo tài khoản ngay từ đầu (`Partial / Workaround` ở UX), làm tăng tâm lý lo ngại công bố nhầm giải chưa hoàn chỉnh (`Organizer Launch Anxiety`).
- **Tác động tới người dùng mục tiêu:** Organizer cộng đồng (`Minh`) mất nhiều thời gian làm quen khi cần dựng giải nhanh, trong khi Team Captain/Player (`Hoàng`) gặp ma sát đăng ký ở các giải phong trào ngắn ngày.
- **Cơ hội cho ArenaHub:** Kết hợp luồng khởi tạo giải tinh gọn theo từng bước rõ ràng với chế độ lưu nháp (`Draft`) trước khi công bố (`Publish`), đồng thời tối giản thông tin khai báo ban đầu của đội tuyển.

### Gap 2: Thiếu cơ chế khóa trạng thái tuần tự trước khi chia nhánh (`Pre-Bracket State Gate`)

- **Hiện trạng trên 3 nền tảng tham khảo:** Cả ba nền tảng đều đạt `Full Support` ở thuật toán sinh nhánh `Single Elimination`, xếp hạt giống (`Seeding`) và phân bổ suất miễn đấu (`BYE`) cho số lượng đội lẻ (N ≠ 2^k). Tuy nhiên, trong vận hành thực tế, biến động danh sách sát giờ đấu hoặc công bố nhánh khi chưa loại bỏ hết đội vắng mặt (`No-show`) vẫn gây sai lệch hạt giống và suất `BYE`, buộc Organizer phải chỉnh sửa thủ công.
- **Tác động tới người dùng mục tiêu:** Organizer phải tự kiểm tra chéo danh sách đăng ký hợp lệ và quân số tối thiểu của từng đội trước khi bấm sinh nhánh.
- **Cơ hội cho ArenaHub:** Áp dụng chuỗi ràng buộc chuyển trạng thái (`Registration Open` → `Registration Closed / Roster Locked` → `Bracket Generated` → `Published`), chỉ cho phép sinh nhánh từ tập đơn đăng ký đã được duyệt và tự động ưu tiên cấp suất `BYE` cho các hạt giống đứng đầu.

### Gap 3: Thiếu hỗ trợ luật thi đấu đặc thù của từng tựa game (`Custom Rulesets`)

- **Hiện trạng trên 3 nền tảng tham khảo:** Ở Tiêu chí 4 (`Tournament Formats`), cả Toornament, Challonge và Battlefy đều ở trạng thái **`Not Supported (Custom Rules)`** — chỉ hỗ trợ tầng quy tắc phổ quát (`Generic Ruleset`: đếm số ván thắng `BO-N` hoặc tổng điểm nguyên).
- **Tác động tới người dùng mục tiêu:**
  - Với **Clash of Clans** (thể thức 5v5 Clan War), hệ thống hiện hành không thể kiểm tra hợp lệ và tự động phân định thắng thua theo bộ 3 chỉ số ưu tiên (**Tổng số Sao → Tổng % phá hủy → Thời gian tấn công trung bình**) hay kích hoạt trận phân định hòa 1v1.
  - Với **Liên Quân Mobile (Arena of Valor)**, các nền tảng phổ thông không quản lý đặc thù thay người dự bị tối đa theo từng mốc ván của loạt `BO3/BO5/BO7`, luân phiên chọn bên Xanh/Đỏ hay ghi nhận tỉ số xử thua tối thiểu theo điều lệ.
- **Cơ hội cho ArenaHub:** Thiết kế kiến trúc tách rời Core Tournament Engine khỏi Game Rules Engine (định hướng Strategy Pattern), hỗ trợ song song `Generic Ruleset` cho game phổ thông và `Custom Ruleset` gắn với phiên bản điều lệ cụ thể cho **Clash of Clans** và **Liên Quân Mobile**.

### Gap 4: Phân mảnh quy trình bằng chứng, xác nhận chéo & thiếu lưu vết phân xử

- **Hiện trạng trên 3 nền tảng tham khảo:** Ở Tiêu chí 7 (`Result Verification`), Challonge cho phép tải ảnh bằng chứng trực tiếp trong biểu mẫu nhập điểm nhưng thiếu cơ chế xác nhận chéo có thời hạn (`Auto-accept`) và thao tác xử thua `Remove` áp dụng cho toàn giải thay vì từng trận lẻ. Battlefy hỗ trợ `Confirm / Dispute / Auto-accept on timeout` và kiểm tra logic tỉ số `BO-N`, nhưng tách rời ảnh bằng chứng sang `Match Chat` và thiếu `Audit Log` khi Organizer nhấn `Reset`. Toornament có luồng `Unvalidated → Definitive Report` chuẩn mực nhưng cũng thiếu nhật ký lưu vết chi tiết các lần chỉnh sửa kết quả.
- **Tác động tới người dùng mục tiêu:** Người chơi phải gửi ảnh qua nhiều kênh khi có tranh chấp, còn Organizer thiếu công cụ truy vết lịch sử can thiệp tỉ số để đảm bảo tính minh bạch của giải đấu.
- **Cơ hội cho ArenaHub:** Hợp nhất luồng nộp tỉ số (kiểm tra hợp lệ theo thể thức/luật game) gắn liền tải ảnh bằng chứng trực tiếp (`Evidence Upload`), xác nhận chéo từ đối thủ kèm cơ chế tự động chấp nhận khi quá hạn, trạng thái tranh chấp (`Disputed`) để Organizer chốt quyết định cuối cùng, xử thua linh hoạt từng trận (`Forfeit`) và lưu nhật ký chỉnh sửa (`Audit Log`).

### Gap 5: Độ trễ cập nhật tiến độ giải đấu thời gian thực cho người chơi và khán giả

- **Hiện trạng trên 3 nền tảng tham khảo:** Ở Tiêu chí 8 (`Real-time Updates`), Toornament và Challonge ở mức `Partial / Workaround` — khán giả theo dõi nhánh đấu thường phải tải lại trang thủ công hoặc chờ Organizer nhắn cập nhật trên kênh chat ngoài nền tảng. Battlefy cập nhật tốt trên trang trận đấu của hai đội tham gia (`Full Support`), nhưng trải nghiệm theo dõi toàn cảnh nhánh đấu trực tiếp cho người xem công khai vẫn còn độ trễ.
- **Tác động tới người dùng mục tiêu:** Spectator (`Lan`) và các đội chờ thi đấu ở vòng kế tiếp không nắm bắt được kết quả vừa kết thúc ngay lập tức, làm tăng lượng câu hỏi lặp lại gửi tới ban tổ chức.
- **Cơ hội cho ArenaHub:** Tích hợp giao tiếp thời gian thực qua WebSocket để tự động đẩy cập nhật tỉ số trận đấu, tiến trình đi tiếp trên sơ đồ nhánh đấu và thông báo trạng thái giải tới cả người tham gia lẫn Spectator mà không cần tải lại trang.

---

## 3. ArenaHub's Differentiation (Định vị điểm khác biệt của ArenaHub)

Thay vì cạnh tranh trực diện ở phân khúc giải đấu esports thương mại quy mô hàng nghìn đội như Toornament hay Battlefy, **ArenaHub** định vị trở thành **nền tảng quản lý giải đấu cộng đồng đa trò chơi gọn nhẹ, minh bạch và am hiểu luật game**, tạo ra 5 điểm khác biệt cốt lõi:

1. **Kiến trúc luật thi đấu hai tầng (`Generic + Game-Specific Custom Rulesets`):** Cho phép vận hành mọi tựa game cơ bản thông qua `Generic Ruleset` (`BO1`, `BO3`, `BO5`), đồng thời cung cấp bộ quy tắc chuyên biệt gắn với phiên bản điều lệ cho **Clash of Clans** (tự động tính và phân định thắng thua theo Sao, % phá hủy, Thời gian tấn công trung bình) và **Liên Quân Mobile** (quản lý đội hình chính/dự bị và loạt trận `BO3/BO5/BO7`).
2. **Cân bằng giữa tốc độ khởi tạo và kỷ luật vận hành (`Draft Mode + Pre-Bracket State Gate`):** Học hỏi luồng thiết lập tinh gọn của Challonge kết hợp chế độ lưu nháp `Draft` của Toornament/Battlefy để xóa bỏ `Organizer Launch Anxiety`, đồng thời khóa chặt dữ liệu đăng ký trước khi sinh nhánh nhằm ngăn ngừa sai lệch hạt giống và suất `BYE`.
3. **Vòng khép kín xác nhận kết quả & lưu vết minh bạch:** Gắn trực tiếp `Evidence Upload` vào biểu mẫu nộp kết quả, kết hợp xác nhận chéo có thời hạn (`Confirm / Dispute / Auto-accept`), kiểm tra tính hợp lệ của tỉ số theo luật giải và lưu trữ `Audit Log` cho mọi thao tác phân xử/đặt lại tỉ số của Organizer.
4. **Cập nhật nhánh đấu & trận đấu thời gian thực cho toàn bộ cộng đồng:** Sử dụng WebSocket để đồng bộ tức thì trạng thái trận đấu và sơ đồ nhánh đấu cho cả người tham gia lẫn Spectator truy cập công khai không cần đăng nhập.
5. **Trải nghiệm tập trung, không phình tính năng (`Focused Community UX`):** Loại bỏ các cấu hình quảng cáo, bán vé hay phân cấp tổ chức phức tạp của nền tảng doanh nghiệp, giúp Organizer, Đội trưởng và Khán giả thao tác trực quan ngay từ lần truy cập đầu tiên trên cả máy tính và điện thoại.

---

## 4. Proposed Feature List (`PROPOSED` – Đầu vào cho Phase 3)

### 4.1. Nhóm A: Ứng viên cho phiên bản MVP (`Proposed MVP Candidates` – Trạng thái: `PROPOSED`)

Danh sách dưới đây tổng hợp các tính năng ứng viên được đề xuất để giải quyết trực tiếp 5 Competitive Gaps đã xác định. Mục 4.1.1 là bảng tóm tắt; Mục 4.1.2 là chi tiết từng tính năng.

#### 4.1.1. Bảng tóm tắt

| Mã đề xuất    | Module nghiệp vụ         | Tên tính năng (`PROPOSED`)                                         |
| ------------- | ------------------------ | ------------------------------------------------------------------ |
| `FEAT-MVP-01` | User & Profile           | Đăng ký, Đăng nhập & Phân quyền theo vai trò (`RBAC`)              |
| `FEAT-MVP-02` | User & Profile           | Hồ sơ người dùng & Hồ sơ game thủ (`Player Gaming Profile`)        |
| `FEAT-MVP-03` | Team Management          | Quản lý đội tuyển & Thành viên (`Team & Roster Management`)        |
| `FEAT-MVP-04` | Game & Ruleset           | Quản lý danh mục trò chơi & Phiên bản bộ quy tắc                   |
| `FEAT-MVP-05` | Game & Ruleset           | Bộ quy tắc phổ quát (`Generic Ruleset`)                            |
| `FEAT-MVP-06` | Game & Ruleset           | Bộ quy tắc đặc thù Clash of Clans (`CoC Ruleset`)                  |
| `FEAT-MVP-07` | Game & Ruleset           | Bộ quy tắc đặc thù Liên Quân Mobile (`AoV Ruleset`)                |
| `FEAT-MVP-08` | Tournament               | Khởi tạo giải đấu & Chế độ lưu nháp (`Draft / Publish`)            |
| `FEAT-MVP-09` | Tournament               | Khám phá giải đấu & Trang chi tiết giải công khai                  |
| `FEAT-MVP-10` | Registration             | Đăng ký tham gia (Cá nhân / Đội) & Xét duyệt đơn                   |
| `FEAT-MVP-11` | Registration             | Nhập danh sách nhanh cho giải cộng đồng (`Quick Add`)              |
| `FEAT-MVP-12` | Bracket Engine           | Khóa danh sách & Tự động sinh nhánh `Single Elimination`           |
| `FEAT-MVP-13` | Bracket Engine           | Tự động cập nhật tiến trình nhánh đấu (`Auto-Progression`)         |
| `FEAT-MVP-14` | Match & Verification     | Lập lịch trận đấu & Nộp kết quả kèm bằng chứng (`Evidence Upload`) |
| `FEAT-MVP-15` | Match & Verification     | Xác nhận chéo từ đối thủ & Tự động duyệt khi quá hạn               |
| `FEAT-MVP-16` | Match & Verification     | Xử lý tranh chấp (`Dispute`), xử thua (`Forfeit`) & `Audit Log`    |
| `FEAT-MVP-17` | Real-time & Notification | Cập nhật trạng thái trận đấu & nhánh đấu qua `WebSocket`           |
| `FEAT-MVP-18` | Organizer Dashboard      | Bảng điều khiển quản lý giải đấu (`Organizer Dashboard`)           |

#### 4.1.2. Chi tiết từng tính năng

**Module User & Profile**

- **`FEAT-MVP-01` – Đăng ký, Đăng nhập & Phân quyền theo vai trò (`RBAC`)**
  - _Gap / Căn cứ:_ Nền tảng cốt lõi (`AH-DISC-004`).
  - _Mô tả:_ Hỗ trợ phân tách quyền rõ ràng giữa `Admin`, `Organizer`, `Player` và quyền xem công khai của `Spectator`.
- **`FEAT-MVP-02` – Hồ sơ người dùng & Hồ sơ game thủ (`Player Gaming Profile`)**
  - _Gap / Căn cứ:_ Gap 1, `[EVID-05]`.
  - _Mô tả:_ Lưu trữ thông tin tài khoản và định danh trong game (`In-Game Name / ID`) theo từng tựa game để tái sử dụng khi đăng ký giải.

**Module Team Management**

- **`FEAT-MVP-03` – Quản lý đội tuyển & Thành viên (`Team & Roster Management`)**
  - _Gap / Căn cứ:_ Gap 1, Gap 3 (`[EVID-04]`, `[EVID-06]`).
  - _Mô tả:_ Tạo đội, gán vai trò Đội trưởng (`Captain`), mời/thêm thành viên với ngưỡng `Min/Max Roster` (phân tách thành viên chính thức và dự bị).

**Module Game & Ruleset**

- **`FEAT-MVP-04` – Quản lý danh mục trò chơi & Phiên bản bộ quy tắc**
  - _Gap / Căn cứ:_ Gap 3 (`[EVID-16]`).
  - _Mô tả:_ Cho phép `Admin` quản lý danh mục game và kích hoạt các bộ quy tắc gắn với phiên bản điều lệ cụ thể.
- **`FEAT-MVP-05` – Bộ quy tắc phổ quát (`Generic Ruleset`)**
  - _Gap / Căn cứ:_ Gap 3 (`[EVID-16]`).
  - _Mô tả:_ Hỗ trợ giải cá nhân hoặc đội tuyển, thể thức `BO1`, `BO3`, `BO5` và nhập/xác nhận tỉ số tiêu chuẩn.
- **`FEAT-MVP-06` – Bộ quy tắc đặc thù Clash of Clans (`CoC Ruleset`)**
  - _Gap / Căn cứ:_ Gap 3 (`[EVID-17]`).
  - _Mô tả:_ Hỗ trợ nhập và tự động kiểm tra/phân định thắng thua theo bộ 3 chỉ số: **Tổng số Sao → Tổng % phá hủy → Thời gian tấn công trung bình** (kèm xử lý trận tie-breaker).
- **`FEAT-MVP-07` – Bộ quy tắc đặc thù Liên Quân Mobile (`AoV Ruleset`)**
  - _Gap / Căn cứ:_ Gap 3 (`[EVID-18]`, `[EVID-19]`).
  - _Mô tả:_ Hỗ trợ giải đồng đội với giới hạn đội hình chính/dự bị, loạt trận `BO3`, `BO5`, `BO7`, theo dõi tỉ số từng ván và luật Cấm-Chọn Quốc tế.

**Module Tournament**

- **`FEAT-MVP-08` – Khởi tạo giải đấu & Chế độ lưu nháp (`Draft / Publish`)**
  - _Gap / Căn cứ:_ Gap 1 (`[EVID-01]`, `[EVID-25]`).
  - _Mô tả:_ Biểu mẫu tạo giải tinh gọn, cho phép lưu trạng thái `Draft` để kiểm tra cấu hình trước khi `Publish` công khai.
- **`FEAT-MVP-09` – Khám phá giải đấu & Trang chi tiết giải công khai**
  - _Gap / Căn cứ:_ Gap 5 (`[EVID-01]`).
  - _Mô tả:_ Cho phép người chơi và Spectator tìm kiếm, lọc giải theo trò chơi/trạng thái và xem toàn bộ thể lệ, lịch trình, danh sách tham gia.

**Module Registration**

- **`FEAT-MVP-10` – Đăng ký tham gia (Cá nhân / Đội) & Xét duyệt đơn**
  - _Gap / Căn cứ:_ Gap 1, Gap 2 (`[EVID-02]`, `[EVID-06]`).
  - _Mô tả:_ Kiểm tra điều kiện quân số đội tối thiểu, chặn đăng ký trùng lặp, hỗ trợ luồng duyệt đơn (`Pending → Accepted / Refused`) hoặc tự động duyệt.
- **`FEAT-MVP-11` – Nhập danh sách nhanh cho giải cộng đồng (`Quick Add`)**
  - _Gap / Căn cứ:_ Gap 1 (`[EVID-03]`, `[EVID-24]`).
  - _Mô tả:_ Cho phép Organizer thêm trực tiếp người chơi/đội tham gia vào giải cộng đồng nhỏ để giảm ma sát thao tác sát giờ đấu.

**Module Bracket Engine**

- **`FEAT-MVP-12` – Khóa danh sách & Tự động sinh nhánh `Single Elimination`**
  - _Gap / Căn cứ:_ Gap 2 (`[EVID-07]`, `[EVID-08]`, `[EVID-22]`).
  - _Mô tả:_ Ràng buộc đóng đăng ký trước khi chia nhánh; hỗ trợ xếp hạt giống (`Seeding`), tự động tính và cấp suất `BYE` cho hạt giống cao nhất khi N ≠ 2^k.
- **`FEAT-MVP-13` – Tự động cập nhật tiến trình nhánh đấu (`Auto-Progression`)**
  - _Gap / Căn cứ:_ Gap 2 (`[EVID-10]`, `[EVID-14]`).
  - _Mô tả:_ Tự động đẩy đội thắng vào đúng cặp đấu của vòng kế tiếp ngay khi kết quả trận đấu được xác nhận chính thức.

**Module Match & Verification**

- **`FEAT-MVP-14` – Lập lịch trận đấu & Nộp kết quả kèm bằng chứng (`Evidence Upload`)**
  - _Gap / Căn cứ:_ Gap 4 (`[EVID-09]`, `[EVID-11]`, `[EVID-12]`).
  - _Mô tả:_ Gán thời gian thi đấu theo vòng/trận; cho phép người chơi nộp tỉ số (tự động kiểm tra hợp lệ theo Ruleset) kèm tải ảnh chụp màn hình trực tiếp.
- **`FEAT-MVP-15` – Xác nhận chéo từ đối thủ & Tự động duyệt khi quá hạn**
  - _Gap / Căn cứ:_ Gap 4 (`[EVID-10]`).
  - _Mô tả:_ Cho phép đối thủ nhấn `Confirm` hoặc `Dispute` kết quả đã nộp; tự động xác nhận kết quả nếu hết thời gian chờ mà không có phản hồi.
- **`FEAT-MVP-16` – Xử lý tranh chấp (`Dispute`), xử thua (`Forfeit`) & `Audit Log`**
  - _Gap / Căn cứ:_ Gap 4 (`[EVID-12]`, `[EVID-13]`, `[EVID-14]`).
  - _Mô tả:_ Chuyển trận có khiếu nại sang trạng thái chờ phân xử để Organizer đối chiếu bằng chứng, chốt quyết định cuối cùng, xử thua từng trận và lưu vết mọi thay đổi tỉ số.

**Module Real-time & Notification**

- **`FEAT-MVP-17` – Cập nhật trạng thái trận đấu & nhánh đấu qua `WebSocket`**
  - _Gap / Căn cứ:_ Gap 5 (`[EVID-15]`, `[EVID-23]`).
  - _Mô tả:_ Đồng bộ tức thì tỉ số trận đấu, thay đổi trên sơ đồ nhánh đấu và thông báo giải đấu tới người chơi và Spectator.

**Module Organizer Dashboard**

- **`FEAT-MVP-18` – Bảng điều khiển quản lý giải đấu (`Organizer Dashboard`)**
  - _Gap / Căn cứ:_ Gap 1, Gap 4 (`[EVID-20]`).
  - _Mô tả:_ Tập trung toàn bộ tác vụ duyệt đăng ký, điều phối nhánh đấu, giám sát các trận đang diễn ra và hàng đợi xử lý tranh chấp tại một màn hình.

---

### 4.2. Nhóm B: Loại trừ khỏi MVP / Đẩy sang Post-MVP (`Excluded / Deferred Features` – Trạng thái: `DEFERRED`)

Nhằm tuân thủ nguyên tắc chống phình phạm vi (**Scope Creep** – Phần VII, Mục 7.1 của Kế hoạch phát triển dự án) và đảm bảo hoàn thành MVP trong 8 tuần, các tính năng sau được loại trừ khỏi phạm vi MVP ban đầu:

| Mã đề xuất    | Tên tính năng (`DEFERRED`)                                        | Nền tảng tham chiếu             |
| ------------- | ----------------------------------------------------------------- | ------------------------------- |
| `FEAT-FUT-01` | Thể thức nhánh thắng – nhánh thua (`Double Elimination`)          | Challonge, Battlefy, Toornament |
| `FEAT-FUT-02` | Thể thức vòng tròn (`Round Robin`) & Hệ Thụy Sĩ (`Swiss`)         | Challonge, Battlefy, Toornament |
| `FEAT-FUT-03` | Mô phỏng Cấm-Chọn (`Ban/Pick`) trực tiếp theo từng lượt tướng     | Liên Quân Mobile (`[EVID-18]`)  |
| `FEAT-FUT-04` | Chia sẻ chiến thuật (`Strategy Sharing`) & Bình luận cộng đồng    | Mở rộng cộng đồng               |
| `FEAT-FUT-05` | Bảng xếp hạng toàn hệ thống bằng `Redis Sorted Set`               | Mở rộng hiệu năng               |
| `FEAT-FUT-06` | Tích hợp API chính thức từ nhà phát hành game                     | Supercell / Garena APIs         |
| `FEAT-FUT-07` | Quản lý lệ phí tham gia & Phân phối quỹ giải thưởng               | Matcherino (`[EVID-21]`)        |
| `FEAT-FUT-08` | Hệ thống nhắn tin trực tiếp trong từng trận (`In-app Match Chat`) | Battlefy (`[EVID-10]`)          |
| `FEAT-FUT-09` | Thống kê chuyên sâu & Xuất báo cáo phân tích giải đấu             | Toornament (Gói Pro)            |

**Lý do trì hoãn sang Post-MVP:**

- **`FEAT-FUT-01`:** Tăng đáng kể độ phức tạp của thuật toán ghép nhánh rớt và kiểm thử trường hợp biên; `Single Elimination` đủ đáp ứng luồng cốt lõi của MVP.
- **`FEAT-FUT-02`:** Yêu cầu thêm bộ tính điểm xếp hạng vòng bảng và thuật toán ghép cặp động qua từng vòng.
- **`FEAT-FUT-03`:** Cần đồng bộ trạng thái thời gian thực theo từng giây cho 10 người chơi; ở MVP chỉ cần ghi nhận kết quả ván đấu và ràng buộc tỉ số loạt trận.
- **`FEAT-FUT-04`:** Thuộc nhóm tính năng mạng xã hội, không giải quyết trực tiếp 5 điểm nghẽn vận hành cốt lõi của vòng đời giải đấu.
- **`FEAT-FUT-05`:** Ở quy mô MVP, thứ hạng trong từng giải đấu được suy xuất trực tiếp từ nhánh đấu PostgreSQL; chỉ bổ sung Leaderboard tích lũy khi có nhiều chuỗi giải.
- **`FEAT-FUT-06`:** Phụ thuộc vào quyền truy cập API bên thứ ba và cơ chế xác thực tài khoản game phức tạp; quy trình nộp ảnh bằng chứng + xác nhận chéo đã đảm bảo tính khả thi cho MVP.
- **`FEAT-FUT-07`:** Liên quan đến thanh toán tài chính và quy định pháp lý, vượt ngoài phạm vi kỹ thuật của dự án cá nhân 8 tuần.
- **`FEAT-FUT-08`:** Các cộng đồng hiện tại đã sử dụng quen thuộc Discord/Zalo để trao đổi; việc xây dựng thêm hệ thống chat riêng làm phân tán nguồn lực phát triển MVP.
- **`FEAT-FUT-09`:** Chỉ mang lại giá trị rõ rệt sau khi hệ thống đã tích lũy lịch sử nhiều giải đấu thực tế.

---

## 5. Rà soát nghiệm thu Phase 2 & Đầu vào chuyển giao sang Phase 3

### 5.1. Đối chiếu tiêu chí hoàn thành Phase 2 (`AH-002`)

1. **Khảo sát & phân tích 3 sản phẩm tham khảo (Toornament, Challonge, Battlefy):** Đạt (`01-product-benchmarking-report.md` – `AH-PROD-001`).
2. **Hoàn thiện Feature Comparison Matrix theo đủ 10 tiêu chí chuẩn:** Đạt (Mục 3 của `AH-PROD-001`).
3. **Đánh giá Competitive Gap gắn với bằng chứng Phase 1:** Đạt (5 Competitive Gaps tại Mục 2 của tài liệu này).
4. **Xác định điểm khác biệt của ArenaHub (`Differentiation`):** Đạt (5 trụ cột định vị tại Mục 3).
5. **Xây dựng Proposed Feature List tách bạch MVP vs. Post-MVP:** Đạt (`18` ứng viên MVP và `9` tính năng trì hoãn tại Mục 4, giữ nguyên trạng thái `PROPOSED`).

### 5.2. Các quyết định cần chốt tại Phase 3 – Requirement Analysis (`AH-003`)

Khi chuyển sang xây dựng tài liệu **Software Requirements Specification (SRS)** ở Phase 3, Product Owner / Tech Lead cần xem xét và chốt chính thức các nội dung đang ở trạng thái **`OPEN`** sau:

1. **Chốt phạm vi MVP chính thức (`CONFIRMED`):** Xác nhận danh sách chính thức từ 18 ứng viên `FEAT-MVP-01` → `FEAT-MVP-18`, đặc biệt là quyết định triển khai đồng thời cả hai `Custom Ruleset` (`Clash of Clans` và `Liên Quân Mobile`) hay ưu tiên một bộ quy tắc trước.
2. **Quy tắc nghiệp vụ chi tiết (`Business Rules`):**
   - Quy tắc xác định thứ tự hạt giống (`Seeding`) và sơ đồ phân bổ suất `BYE` chuẩn hóa cho nhánh `Single Elimination`.
   - Thời gian chờ mặc định cho cơ chế tự động chấp nhận tỉ số (`Auto-accept timeout`) và quy định xử thua (`Forfeit / Walkover`) từng trận.
   - Giới hạn định dạng, dung lượng tệp ảnh bằng chứng (`Evidence Upload`) và các trường thông tin bắt buộc lưu trong `Audit Log` khi Organizer can thiệp kết quả.
3. **Mô hình trạng thái (`State Machine`):** Chuẩn hóa đầy đủ các trạng thái và điều kiện chuyển trạng thái của `Tournament`, `Registration`, `Match` và `Match Result / Dispute`.

================================================================================

## FILE: docs\02-requirements\03-srs.md

================================================================================

# Phase 3 – Requirement Analysis: Software Requirements Specification (SRS)

- **Mã tài liệu:** `AH-REQ-001`
- **Dự án:** ArenaHub – Multi-game Community Tournament Management Platform
- **Giai đoạn:** Phase 3 – Requirement Analysis (`AH-003`)
- **Tài liệu tham chiếu:** `01-research-plan.md` (`AH-DISC-001`), `02-secondary-research.md` (`AH-DISC-002`), `03-problem-analysis.md` (`AH-DISC-003`), `04-problem-statement-and-personas.md` (`AH-DISC-004`), `01-product-benchmarking-report.md` (`AH-PROD-001`), `02-competitive-gap-and-features.md` (`AH-PROD-002`)
- **Trạng thái:** Completed (`CONFIRMED` MVP Scope)
- **Cập nhật lần cuối:** 09/12/2026

---

## 1. Giới thiệu & Phạm vi tài liệu

### 1.1. Mục đích tài liệu

Tài liệu **Software Requirements Specification (SRS)** này chuyển hóa các kết quả nghiên cứu vấn đề (Phase 1) và đối chiếu sản phẩm tham khảo (Phase 2) thành đặc tả yêu cầu phần mềm chính thức cho phiên bản **MVP** của nền tảng **ArenaHub**. Đây là tài liệu chuẩn làm cơ sở cho:

1. Mô hình hóa hệ thống bằng biểu đồ UML ở **Phase 4 (`AH-004`)**.
2. Thiết kế giao diện người dùng (UI/UX) trên Figma ở **Phase 5 (`AH-005`)**.
3. Thiết kế kiến trúc hệ thống, cơ sở dữ liệu (ERD) và đặc tả API ở **Phase 6 (`AH-006`)**.
4. Lập trình kiểm thử (Unit, Integration, API, Concurrency, Load Testing) ở **Phase 7 – 8 (`AH-007` → `AH-011`)**.

### 1.2. Phạm vi sản phẩm

**ArenaHub** là nền tảng web quản lý giải đấu cộng đồng đa trò chơi, tập trung hóa toàn bộ vòng đời tổ chức giải từ khâu khởi tạo, đăng ký đội tuyển/cá nhân, tổ chức thi đấu một hoặc nhiều giai đoạn (Loại trực tiếp, Chia bảng, Swiss Stage, Nhánh thắng-thua), nộp & xác nhận kết quả kèm bằng chứng, phân xử tranh chấp có lưu vết (`Audit Log`), đến cập nhật nhánh đấu theo thời gian thực qua WebSocket.

### 1.3. Quy ước thuật ngữ & Trạng thái quản trị

- **`CONFIRMED`:** Yêu cầu hoặc tính năng đã được Product Owner / Tech Lead phê duyệt chính thức cho phạm vi MVP.
- **`DEFERRED`:** Tính năng được loại trừ khỏi MVP và chuyển sang giai đoạn phát triển tiếp theo (Post-MVP) để bảo vệ tiến độ 8 tuần.
- **Thuật ngữ nghiệp vụ cốt lõi:**
  - **Tournament (Giải đấu):** Đơn vị sự kiện thi đấu do Organizer tạo, gắn với một trò chơi và một phiên bản bộ quy tắc (`Ruleset`).
  - **Stage (Giai đoạn thi đấu):** Một chặng thi đấu trong giải (một giải có thể có 1 giai đoạn hoặc nhiều giai đoạn nối tiếp, ví dụ: _Giai đoạn 1: Vòng bảng/Swiss_ $\rightarrow$ _Giai đoạn 2: Playoffs_).
  - **Participant / Entry (Suất tham dự):** Cá nhân hoặc Đội tuyển đã được duyệt tham gia giải đấu.
  - **Ruleset (Bộ quy tắc):** Tập hợp luật kiểm tra hợp lệ kết quả, tính điểm và phân định thắng thua (`Generic`, `Clash of Clans`, `Liên Quân Mobile`).

---

## 2. Chốt phạm vi phiên bản MVP (`CONFIRMED`)

### 2.1. Danh sách tính năng MVP chính thức (`CONFIRMED`)

Toàn bộ 18 tính năng ứng viên từ Phase 2 được phê duyệt chính thức vào phạm vi MVP, trong đó bổ sung hỗ trợ **giải đấu đa giai đoạn (`Multi-stage`)** và **chế độ nhập thủ công (`MANUAL`)** cho các thể thức **Chia bảng (`Group Stage`)**, **Swiss Stage** và **Nhánh thắng-thua (`Double Elimination`)**:

| Mã tính năng      | Module                 | Tên tính năng (`CONFIRMED`)               | Phạm vi triển khai chi tiết trong MVP                                                                                                                                                                                  |
| ----------------- | ---------------------- | ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`FEAT-MVP-01`** | Authentication & RBAC  | Đăng ký, Đăng nhập & Phân quyền           | Xác thực người dùng và phân quyền 4 vai trò: `ADMIN`, `ORGANIZER`, `PLAYER`, `SPECTATOR`.                                                                                                                              |
| **`FEAT-MVP-02`** | User & Profile         | Hồ sơ người dùng & Hồ sơ game thủ         | Quản lý thông tin cá nhân và định danh trong game (`In-Game Name / Tag / ID`) theo từng tựa game.                                                                                                                      |
| **`FEAT-MVP-03`** | Team Management        | Quản lý đội tuyển & Thành viên            | Tạo đội, gán Đội trưởng (`Captain`), mời/thêm thành viên, kiểm soát `Min/Max Roster` (chính thức & dự bị).                                                                                                             |
| **`FEAT-MVP-04`** | Game & Ruleset         | Quản lý danh mục game & Phiên bản luật    | `ADMIN` quản lý danh mục trò chơi và kích hoạt các bộ quy tắc gắn với phiên bản điều lệ.                                                                                                                               |
| **`FEAT-MVP-05`** | Game & Ruleset         | Bộ quy tắc phổ quát (`Generic Ruleset`)   | Hỗ trợ cá nhân/đội tuyển, thể thức `BO1`, `BO3`, `BO5` và xếp hạng vòng bảng tiêu chuẩn.                                                                                                                               |
| **`FEAT-MVP-06`** | Game & Ruleset         | Bộ quy tắc **Clash of Clans**             | Hỗ trợ 5v5 Clan War (và tùy biến quy mô), 3 chỉ số (`Tổng Sao`, `Tổng % phá hủy`, `Thời gian tấn công TB`), tie-breaker 1v1 và xếp hạng vòng bảng.                                                                     |
| **`FEAT-MVP-07`** | Game & Ruleset         | Bộ quy tắc **Liên Quân Mobile**           | Hỗ trợ đội hình chính/dự bị, loạt `BO3/BO5/BO7`, tỉ số từng ván, luân phiên chọn bên Xanh/Đỏ, ghi nhận trụ/mạng hạ gục cho vòng bảng và Swiss Stage.                                                                   |
| **`FEAT-MVP-08`** | Tournament             | Khởi tạo giải đa giai đoạn & Lưu nháp     | Thiết lập giải 1 hoặc nhiều giai đoạn nối tiếp; hỗ trợ trạng thái `DRAFT` để kiểm tra trước khi `PUBLISH`.                                                                                                             |
| **`FEAT-MVP-09`** | Tournament             | Khám phá giải đấu & Chi tiết công khai    | Tìm kiếm, lọc giải theo game/trạng thái; xem thể lệ, lịch đấu, sơ đồ nhánh/bảng xếp hạng công khai không cần đăng nhập.                                                                                                |
| **`FEAT-MVP-10`** | Registration           | Đăng ký tham gia & Xét duyệt đơn          | Đăng ký cá nhân/đội, kiểm tra quân số tối thiểu, chặn đăng ký trùng, hỗ trợ duyệt tay hoặc tự động duyệt.                                                                                                              |
| **`FEAT-MVP-11`** | Registration           | Nhập danh sách nhanh (`Quick Add`)        | Organizer thêm trực tiếp tên đội/người chơi (không bắt buộc liên kết tài khoản có sẵn) trước khi khóa danh sách.                                                                                                       |
| **`FEAT-MVP-12`** | Bracket & Stage Engine | Khóa danh sách & Tạo nhánh/bảng đấu       | Khóa đăng ký trước khi chia cặp; hỗ trợ **Tự động (`AUTO`: Random / Seeding + BYE)** cho `Single Elimination` và **Thủ công (`MANUAL`)** cho `Single Elimination`, `Group Stage`, `Swiss Stage`, `Double Elimination`. |
| **`FEAT-MVP-13`** | Bracket & Stage Engine | Cập nhật tiến trình nhánh & Bảng xếp hạng | Tự động đẩy đội thắng/thua (nhánh trên/dưới) ở thể thức loại trực tiếp; tự động tính bảng xếp hạng ở vòng bảng; tự động cập nhật nhóm hiệu số và trạng thái `Qualified/Eliminated` ở Swiss Stage.                      |
| **`FEAT-MVP-14`** | Match & Verification   | Lập lịch trận & Nộp tỉ số kèm bằng chứng  | Gán lịch đấu; nộp tỉ số hợp lệ theo Ruleset kèm tải ảnh bằng chứng trực tiếp (`JPG/PNG/WEBP`, tối đa 5MB/ảnh, tối đa 3 ảnh).                                                                                           |
| **`FEAT-MVP-15`** | Match & Verification   | Xác nhận chéo & Tự động duyệt quá hạn     | Đối thủ nhấn `Confirm` hoặc `Dispute` trong thời gian cấu hình (mặc định 30 phút); tự động xác nhận nếu hết hạn.                                                                                                       |
| **`FEAT-MVP-16`** | Match & Verification   | Xử lý tranh chấp, Xử thua & `Audit Log`   | Organizer đối chiếu bằng chứng, chốt kết quả cuối cùng, xử thua từng trận (`Forfeit`) và lưu nhật ký lịch sử mọi chỉnh sửa tỉ số.                                                                                      |
| **`FEAT-MVP-17`** | Real-time              | Cập nhật thời gian thực qua `WebSocket`   | Đồng bộ tức thì tỉ số trận đấu, sơ đồ nhánh đấu, bảng xếp hạng và thông báo giải tới người chơi và Spectator.                                                                                                          |
| **`FEAT-MVP-18`** | Organizer Dashboard    | Bảng điều khiển quản lý giải đấu          | Màn hình tập trung duyệt đơn, điều phối các giai đoạn/nhánh đấu, giám sát trận đấu và hàng đợi xử lý tranh chấp.                                                                                                       |

### 2.2. Danh sách tính năng loại trừ khỏi MVP (`DEFERRED`)

| Mã tính năng      | Tên tính năng (`DEFERRED`)                                                   | Lý do trì hoãn sang Post-MVP                                                                                           |
| ----------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **`FEAT-FUT-03`** | Mô phỏng Cấm-Chọn (`Ban/Pick`) trực tiếp theo từng lượt tướng                | Đòi hỏi đồng bộ thời gian thực theo từng giây cho 10 người chơi; MVP quản lý ở cấp loạt trận và kết quả từng ván.      |
| **`FEAT-FUT-04`** | Chia sẻ chiến thuật (`Strategy Sharing`) & Bình luận cộng đồng               | Thuộc nhóm mạng xã hội, không giải quyết trực tiếp điểm nghẽn vận hành cốt lõi của giải đấu.                           |
| **`FEAT-FUT-05`** | Bảng xếp hạng tích lũy toàn hệ thống (`Redis Sorted Set`)                    | Trong MVP, thứ hạng giải được tính trực tiếp từ nhánh đấu/bảng đấu trong PostgreSQL.                                   |
| **`FEAT-FUT-06`** | Tích hợp API chính thức từ nhà phát hành game                                | Phụ thuộc quyền cấp API bên thứ ba; quy trình nộp ảnh bằng chứng + xác nhận chéo đảm bảo tính khả thi cho MVP.         |
| **`FEAT-FUT-07`** | Quản lý lệ phí tham gia & Phân phối quỹ giải thưởng                          | Liên quan thanh toán tài chính và quy định pháp lý, ngoài phạm vi dự án 8 tuần.                                        |
| **`FEAT-FUT-08`** | Hệ thống nhắn tin trực tiếp trong từng trận (`In-app Match Chat`)            | Cộng đồng đã sử dụng quen thuộc Discord/Zalo để liên lạc phòng đấu.                                                    |
| **`FEAT-FUT-09`** | Thống kê chuyên sâu & Xuất báo cáo phân tích giải đấu                        | Chỉ phát huy giá trị khi hệ thống đã tích lũy lịch sử nhiều giải đấu thực tế.                                          |
| **`FEAT-FUT-10`** | Tự động hóa ghép cặp cho `Double Elimination`, `Group Stage` & `Swiss Stage` | Trong MVP, 3 thể thức này vận hành ở chế độ khởi tạo/ghép cặp thủ công (`MANUAL`) để kiểm soát độ phức tạp thuật toán. |

### 2.3. Chiến lược triển khai phân lớp trong 8 tuần

Nhằm đảm bảo hoàn thành toàn bộ phạm vi `CONFIRMED` đúng tiến độ 8 tuần, quá trình hiện thực hóa ở Tuần 4–5 được chia thành 2 lớp ưu tiên:

- **Lớp 1 (Core Vertical Slice):** Hoàn thiện luồng xuyên suốt từ tạo giải 1 giai đoạn (`Single Elimination` – Tự động & Thủ công) kết hợp đầy đủ 3 bộ Rulesets (`Generic`, `Clash of Clans`, `Liên Quân Mobile`), xác nhận kết quả và cập nhật WebSocket.
- **Lớp 2 (Multi-stage & Manual Formats):** Mở rộng kiến trúc `Stage` để hỗ trợ kết hợp nhiều giai đoạn liên tiếp và bổ sung 3 thể thức nhập thủ công (`Group Stage`, `Swiss Stage`, `Double Elimination`).

---

## 3. Tác nhân hệ thống & Ma trận phân quyền (`Actors & RBAC`)

### 3.1. Mô tả 4 nhóm tác nhân (Actors)

1. **`System Administrator` (`ADMIN`):** Quản trị viên vận hành nền tảng, chịu trách nhiệm quản lý tài khoản người dùng, danh mục trò chơi và kích hoạt các phiên bản bộ quy tắc thi đấu.
2. **`Tournament Organizer` (`ORGANIZER`):** Người tạo và điều hành giải đấu; sở hữu toàn quyền quản trị đối với các giải đấu do chính mình tạo ra (duyệt đăng ký, cấu hình giai đoạn, tạo/nhập nhánh đấu, lập lịch, phân xử tranh chấp, xử thua trận).
3. **`Player / Team Captain` (`PLAYER`):** Người chơi tham gia thi đấu; có thể quản lý hồ sơ game thủ, tạo và điều hành đội tuyển (với vai trò Đội trưởng), đăng ký tham gia giải đấu, nộp kết quả kèm bằng chứng và xác nhận/khiếu nại kết quả từ đối thủ.
4. **`Spectator` (`SPECTATOR`):** Người dùng truy cập công khai (không cần đăng nhập); có quyền tìm kiếm giải đấu, xem thông tin thể lệ, theo dõi sơ đồ nhánh đấu, bảng xếp hạng và nhận cập nhật tỉ số theo thời gian thực.

### 3.2. Ma trận phân quyền nghiệp vụ (`RBAC Matrix`)

| Chức năng / Tài nguyên                                         | `SPECTATOR` | `PLAYER`             | `ORGANIZER` _(Giải của mình)_ | `ADMIN`                |
| -------------------------------------------------------------- | ----------- | -------------------- | ----------------------------- | ---------------------- |
| Xem danh sách & chi tiết giải đấu công khai (`PUBLISHED`)      | Có          | Có                   | Có                            | Có                     |
| Xem nhánh đấu, bảng xếp hạng, lịch đấu & kết quả               | Có          | Có                   | Có                            | Có                     |
| Quản lý tài khoản & Hồ sơ game thủ (`Gaming Profile`)          | Không       | Của mình             | Của mình                      | Toàn hệ thống          |
| Tạo đội tuyển & Quản lý thành viên (`Roster`)                  | Không       | Có (`Captain`)       | Có (`Captain`)                | Xem / Khóa             |
| Quản lý danh mục Game & Phiên bản Ruleset                      | Không       | Không                | Chỉ xem                       | Toàn quyền             |
| Tạo, cấu hình giải đấu (`Draft`) & Công bố (`Publish`)         | Không       | Không                | Có                            | Xem / Hủy giải vi phạm |
| Đăng ký tham gia giải đấu (Cá nhân / Đội tuyển)                | Không       | Có                   | Có _(trừ giải tự tổ chức)_    | Không                  |
| Duyệt / Từ chối đơn đăng ký & Nhập nhanh (`Quick Add`)         | Không       | Không                | Có                            | Không                  |
| Khóa danh sách, khởi tạo giai đoạn & chia nhánh/bảng đấu       | Không       | Không                | Có                            | Không                  |
| Cập nhật lịch thi đấu & Xử thua từng trận (`Forfeit`)          | Không       | Không                | Có                            | Không                  |
| Nộp kết quả trận đấu & Tải ảnh bằng chứng                      | Không       | Đội/Người trong trận | Có _(nhập thay/chốt)_         | Không                  |
| Xác nhận (`Confirm`) hoặc Khiếu nại (`Dispute`) kết quả        | Không       | Đội/Người đối thủ    | Không                         | Không                  |
| Phân xử tranh chấp (`Dispute`), Đặt lại trận & Xem `Audit Log` | Không       | Xem log công khai    | Có                            | Toàn hệ thống          |

---

## 4. Danh sách & Đặc tả Use Case (`Use Case List & Specifications`)

### 4.1. Danh sách Use Case tổng thể (`UC-01` → `UC-24`)

| Mã UC       | Tên Use Case                                                          | Tác nhân chính                     | Module liên quan       | Mã tính năng                 |
| ----------- | --------------------------------------------------------------------- | ---------------------------------- | ---------------------- | ---------------------------- |
| **`UC-01`** | Đăng ký tài khoản & Đăng nhập hệ thống                                | `PLAYER`, `ORGANIZER`, `ADMIN`     | Authentication         | `FEAT-MVP-01`                |
| **`UC-02`** | Quản lý trạng thái tài khoản người dùng                               | `ADMIN`                            | User Management        | `FEAT-MVP-01`                |
| **`UC-03`** | Cập nhật hồ sơ cá nhân & Hồ sơ game thủ (`In-Game ID`)                | `PLAYER`, `ORGANIZER`              | User & Profile         | `FEAT-MVP-02`                |
| **`UC-04`** | Tạo đội tuyển & Quản lý thành viên (`Roster`)                         | `PLAYER` (`Captain`)               | Team Management        | `FEAT-MVP-03`                |
| **`UC-05`** | Quản lý danh mục trò chơi & Phiên bản bộ quy tắc                      | `ADMIN`                            | Game & Ruleset         | `FEAT-MVP-04`                |
| **`UC-06`** | Tạo giải đấu mới & Lưu bản nháp (`Draft`)                             | `ORGANIZER`                        | Tournament             | `FEAT-MVP-08`                |
| **`UC-07`** | Cấu hình các giai đoạn thi đấu (`Stages`) của giải                    | `ORGANIZER`                        | Tournament             | `FEAT-MVP-08`, `FEAT-MVP-12` |
| **`UC-08`** | Công bố giải đấu (`Publish`)                                          | `ORGANIZER`                        | Tournament             | `FEAT-MVP-08`                |
| **`UC-09`** | Tìm kiếm & Xem chi tiết giải đấu công khai                            | `SPECTATOR`, `PLAYER`, `ORGANIZER` | Tournament             | `FEAT-MVP-09`                |
| **`UC-10`** | Đăng ký tham gia giải đấu (Cá nhân hoặc Đội tuyển)                    | `PLAYER` (`Captain`)               | Registration           | `FEAT-MVP-10`                |
| **`UC-11`** | Xét duyệt hoặc Từ chối đơn đăng ký tham gia                           | `ORGANIZER`                        | Registration           | `FEAT-MVP-10`                |
| **`UC-12`** | Nhập nhanh người chơi / đội tham gia (`Quick Add`)                    | `ORGANIZER`                        | Registration           | `FEAT-MVP-11`                |
| **`UC-13`** | Đóng đăng ký & Khóa đội hình tham dự (`Lock Roster`)                  | `ORGANIZER`                        | Registration / Bracket | `FEAT-MVP-12`                |
| **`UC-14`** | Khởi tạo nhánh đấu `Single Elimination` tự động (`Random` / `Seeded`) | `ORGANIZER`                        | Bracket Engine         | `FEAT-MVP-12`                |
| **`UC-15`** | Khởi tạo & Nhập thủ công nhánh đấu / bảng đấu (`Manual Setup`)        | `ORGANIZER`                        | Bracket & Stage Engine | `FEAT-MVP-12`                |
| **`UC-16`** | Thiết lập & Cập nhật lịch thi đấu theo vòng/trận                      | `ORGANIZER`                        | Match Management       | `FEAT-MVP-14`                |
| **`UC-17`** | Nộp kết quả trận đấu & Tải ảnh bằng chứng (`Evidence Upload`)         | `PLAYER`                           | Match & Verification   | `FEAT-MVP-14`                |
| **`UC-18`** | Xác nhận (`Confirm`) hoặc Khiếu nại (`Dispute`) kết quả               | `PLAYER`                           | Match & Verification   | `FEAT-MVP-15`                |
| **`UC-19`** | Tự động chấp nhận kết quả khi hết thời hạn (`Auto-Accept`)            | `System (Scheduler)`               | Match & Verification   | `FEAT-MVP-15`                |
| **`UC-20`** | Phân xử tranh chấp (`Dispute`) & Chốt kết quả cuối cùng               | `ORGANIZER`                        | Match & Verification   | `FEAT-MVP-16`                |
| **`UC-21`** | Xử thua từng trận đấu (`Forfeit / Walkover`)                          | `ORGANIZER`                        | Match & Verification   | `FEAT-MVP-16`                |
| **`UC-22`** | Chuyển tiếp đội đi tiếp sang giai đoạn kế tiếp (`Stage Transition`)   | `ORGANIZER`                        | Bracket & Stage Engine | `FEAT-MVP-13`                |
| **`UC-23`** | Theo dõi tiến trình giải đấu thời gian thực (`Real-time View`)        | `SPECTATOR`, `PLAYER`, `ORGANIZER` | Real-time              | `FEAT-MVP-17`                |
| **`UC-24`** | Giám sát vận hành giải đấu trên `Organizer Dashboard`                 | `ORGANIZER`                        | Organizer Dashboard    | `FEAT-MVP-18`                |

---

### 4.2. Đặc tả chi tiết các Use Case trọng tâm

#### `UC-07` & `UC-15`: Cấu hình giai đoạn & Khởi tạo nhánh/bảng đấu thủ công (`Manual Setup`)

- **Tác nhân chính:** `Tournament Organizer` (`ORGANIZER`).
- **Tiền điều kiện:** Giải đấu đã ở trạng thái `REGISTRATION_CLOSED` (hoặc đang ở giai đoạn tiếp theo sau khi giai đoạn trước kết thúc) và có danh sách suất tham dự hợp lệ (`APPROVED`).
- **Luồng sự kiện chính (Main Flow):**
  1. Organizer chọn tạo/khởi tạo giai đoạn thi đấu (`Stage`) và chọn chế độ xếp cặp **Nhập thủ công (`MANUAL`)**.
  2. Organizer chọn một trong 4 thể thức thi đấu:
     - **Chia bảng (`Group Stage`):** Nhập số lượng bảng, số đội mỗi bảng, điểm khi thắng, tùy chọn bật/tắt tính hiệu số, thể thức trận (`BO-N` hoặc `1 lượt Clan War`), số lượt gặp nhau (`1` hoặc `2` lượt), số đội đi tiếp mỗi bảng; sau đó gán thủ công từng đội vào từng bảng.
     - **Swiss Stage (chỉ khả dụng với Liên Quân Mobile và tổng số đội $N \le 16$):** Nhập số đội ban đầu $N$, hệ thống tự sinh các nhóm hiệu số (`0-0` đến `3-2`) với số cặp đấu mỗi nhóm bằng $\frac{\text{Số đội trong nhóm}}{2}$; Organizer nhập thủ công từng cặp đối đầu trong nhóm khởi đầu `0-0` (và các nhóm tiếp theo sau mỗi lượt trận).
     - **Nhánh thắng-thua (`Double Elimination`):** Chọn số đội tham gia và thể thức trận; nhập thủ công từng đội vào các cặp trận vòng mở màn nhánh trên (`Upper Bracket`).
     - **Loại trực tiếp (`Single Elimination`):** Chọn số suất tham gia; nhập thủ công từng đội vào các cặp trận vòng 1 (các vị trí trống được hệ thống gán `BYE`).
  3. Hệ thống kiểm tra tính hợp lệ (không trùng đội trong cùng một bảng/cặp trận, đủ số lượng đội theo cấu hình) và lưu cấu trúc `Stage` cùng danh sách `Match` vào PostgreSQL.
  4. Hệ thống phát sự kiện cập nhật sơ đồ giai đoạn qua WebSocket.
- **Luồng ngoại lệ (Exception Flow):**
  - _E1:_ Organizer chọn `Swiss Stage` khi trò chơi không phải Liên Quân Mobile hoặc số đội $N > 16$ $\rightarrow$ Hệ thống từ chối và thông báo chuyển sang thể thức `Group Stage` hoặc `Single Elimination`.
  - _E2:_ Organizer gán trùng một đội vào hai vị trí trong cùng một lượt/bảng $\rightarrow$ Hệ thống báo lỗi validation và yêu cầu chỉnh sửa.

---

#### `UC-14`: Khởi tạo nhánh đấu `Single Elimination` tự động (`Auto Generation`)

- **Tác nhân chính:** `Tournament Organizer` (`ORGANIZER`).
- **Tiền điều kiện:** Giải đấu ở trạng thái `REGISTRATION_CLOSED`, có ít nhất $N \ge 2$ suất tham dự hợp lệ (`APPROVED`).
- **Luồng sự kiện chính (Main Flow):**
  1. Organizer chọn thể thức `Single Elimination` và chế độ khởi tạo **Tự động (`AUTO`)**.
  2. Organizer chọn phương thức phân bổ: **Ngẫu nhiên (`RANDOM`)** hoặc **Theo quy tắc hạt giống (`SEEDED`)** (cho phép điều chỉnh thứ tự hạt giống $1 \dots N$ trước khi tạo).
  3. Hệ thống tính kích thước nhánh chuẩn $M = 2^{\lceil \log_2 N \rceil}$ và số suất miễn đấu $B = M - N$.
  4. Nếu chọn `SEEDED`, hệ thống sắp xếp cặp đấu theo chuẩn hạt giống và cấp $B$ suất `BYE` cho các hạt giống cao nhất (`Seed 1` $\rightarrow$ `Seed B`). Nếu chọn `RANDOM`, hệ thống xáo trộn ngẫu nhiên danh sách trước khi ghép cặp và phân bổ `BYE`.
  5. Với các cặp đấu có một bên là `BYE`, hệ thống tự động đánh dấu trận đấu hoàn thành (`BYE`) và đẩy đội còn lại vào vị trí tương ứng ở Vòng 2.
  6. Hệ thống lưu toàn bộ nhánh đấu vào PostgreSQL trong một Transaction và phát sự kiện WebSocket.
- **Luồng ngoại lệ (Exception Flow):**
  - _E1:_ Số đội hợp lệ $N < 2$ $\rightarrow$ Hệ thống khóa nút sinh nhánh và hiển thị thông báo không đủ số lượng tối thiểu.

---

#### `UC-17`: Nộp kết quả trận đấu & Tải ảnh bằng chứng (`Submit Match Result`)

- **Tác nhân chính:** `Player / Team Captain` (`PLAYER` thuộc một trong hai bên thi đấu).
- **Tiền điều kiện:** Trận đấu đang ở trạng thái `SCHEDULED` hoặc `LIVE`, chưa có kết quả được xác nhận chính thức (`COMPLETED`).
- **Luồng sự kiện chính (Main Flow):**
  1. Người chơi mở trang chi tiết trận đấu và chọn **Nộp kết quả (`Submit Result`)**.
  2. Biểu mẫu hiển thị đúng các trường dữ liệu theo `Ruleset` của giải:
     - _Generic Ruleset:_ Nhập tỉ số ván thắng của hai bên theo thể thức `BO1 / BO3 / BO5`.
     - _Clash of Clans Ruleset:_ Nhập **Tổng số Sao**, **Tổng % phá hủy**, **Thời gian tấn công trung bình** của hai đội (và kết quả trận tie-breaker 1v1 nếu hòa cả 3 chỉ số).
     - _Liên Quân Mobile Ruleset:_ Nhập tỉ số tổng loạt trận `BO3 / BO5 / BO7`, kết quả từng ván (kèm bên Xanh/Đỏ), và nhập **Tổng số trụ phá hủy**, **Tổng số mạng hạ gục** của hai đội (bắt buộc nếu trận thuộc giai đoạn `Group Stage`).
  3. Người chơi tải lên tối thiểu 1 và tối đa 3 ảnh chụp màn hình bằng chứng (`JPG`, `PNG`, `WEBP`, dung lượng $\le 5\text{ MB}$/tệp).
  4. Hệ thống kiểm tra tính hợp lệ của tỉ số theo `Ruleset` và định dạng tệp ảnh.
  5. Hệ thống lưu bản ghi kết quả ở trạng thái `SUBMITTED`, chuyển trạng thái trận đấu sang `PENDING_CONFIRMATION`, khởi tạo mốc đếm ngược `autoAcceptAt = now() + autoAcceptMinutes` (mặc định 30 phút) và gửi thông báo thời gian thực cho đối thủ.
- **Luồng ngoại lệ (Exception Flow):**
  - _E1:_ Tỉ số nhập vào vi phạm thể thức (ví dụ: trận `BO3` nhập `3-0` hoặc `1-1`; số Sao CoC vượt quá giới hạn tối đa của thể thức) $\rightarrow$ Hệ thống từ chối lưu và hiển thị thông báo lỗi cụ thể.
  - _E2:_ Hai bên nộp kết quả đồng thời $\rightarrow$ Hệ thống áp dụng khóa giao dịch (Optimistic/Pessimistic Locking), chỉ chấp nhận bản nộp hợp lệ đầu tiên và thông báo cho bên nộp sau chuyển sang luồng `Confirm / Dispute`.

---

#### `UC-18`, `UC-19` & `UC-20`: Xác nhận chéo, Tự động duyệt & Phân xử tranh chấp

- **Tác nhân chính:** `Player / Team Captain` (đối thủ), `System Scheduler`, `Tournament Organizer`.
- **Luồng sự kiện chính (Main Flow):**
  1. **Trường hợp 1 – Đối thủ xác nhận (`UC-18`):** Trong thời hạn chờ, đội trưởng/người chơi bên đối thủ kiểm tra tỉ số và ảnh bằng chứng, nhấn **Xác nhận (`Confirm`)**. Hệ thống chuyển kết quả sang `CONFIRMED`, trận đấu sang `COMPLETED`, tự động đẩy đội thắng/thua trên nhánh đấu hoặc cập nhật bảng xếp hạng/nhóm Swiss và phát sự kiện WebSocket.
  2. **Trường hợp 2 – Hết thời hạn chờ (`UC-19`):** Khi quá mốc `autoAcceptAt` mà đối thủ không phản hồi, tác vụ nền (`Scheduler`) tự động xác nhận kết quả (`CONFIRMED`) và kích hoạt cập nhật tiến trình giải đấu tương tự Trường hợp 1.
  3. **Trường hợp 3 – Đối thủ khiếu nại (`UC-18` $\rightarrow$ `UC-20`):** Đối thủ nhấn **Khiếu nại (`Dispute`)**, nhập lý do và tải lên ảnh bằng chứng phản bác (tối đa 3 ảnh). Trận đấu chuyển sang trạng thái `DISPUTED`, tạm dừng đẩy nhánh cho cặp đấu này và hiển thị cảnh báo trên `Organizer Dashboard`.
  4. Organizer mở hàng đợi tranh chấp, đối chiếu tỉ số và bằng chứng của cả hai bên, nhập/chọn kết quả quyết định cuối cùng và lý do phân xử.
  5. Hệ thống ghi nhận kết quả chính thức (`CONFIRMED`), lưu bản ghi bất biến vào bảng `Audit Log` (người sửa, thời gian, tỉ số trước, tỉ số sau, lý do), cập nhật nhánh đấu/bảng xếp hạng và thông báo tới toàn bộ người theo dõi.

---

## 5. Yêu cầu chức năng (`Functional Requirements – FR`)

### 5.1. Module Xác thực, Hồ sơ & Đội tuyển (`FR-AUTH`, `FR-PROF`, `FR-TEAM`)

- **`FR-AUTH-01`:** Hệ thống phải cho phép người dùng đăng ký tài khoản bằng email, tên đăng nhập (`username`) và mật khẩu (tối thiểu 8 ký tự), gán vai trò mặc định hoặc cho phép chọn vai trò `PLAYER` / `ORGANIZER`.
- **`FR-AUTH-02`:** Hệ thống phải xác thực người dùng khi đăng nhập và kiểm soát quyền truy cập mọi API/chức năng dựa trên ma trận `RBAC` (Mục 3.2).
- **`FR-AUTH-03`:** `ADMIN` phải có khả năng khóa (`SUSPENDED`) hoặc mở khóa (`ACTIVE`) tài khoản người dùng vi phạm quy định.
- **`FR-PROF-01`:** Người dùng phải có khả năng cập nhật thông tin cá nhân (tên hiển thị, ảnh đại diện, thông tin liên hệ Discord/Zalo) và quản lý nhiều `Player Gaming Profile` (mỗi hồ sơ gắn với một trò chơi và lưu `In-Game Name`, `In-Game ID/Tag`).
- **`FR-TEAM-01`:** Người dùng có vai trò `PLAYER` phải có khả năng tạo đội tuyển (tên đội, viết tắt/tag, logo, trò chơi chính) và tự động trở thành Đội trưởng (`Captain`).
- **`FR-TEAM-02`:** Đội trưởng phải có khả năng mời hoặc thêm thành viên vào đội, phân loại thành viên chính thức (`STARTER`) và dự bị (`SUBSTITUTE`), hoặc chuyển quyền Đội trưởng cho thành viên khác trong đội.

### 5.2. Module Trò chơi & Bộ quy tắc (`FR-GAME`)

- **`FR-GAME-01`:** `ADMIN` phải có khả năng tạo, cập nhật và bật/tắt trạng thái hoạt động của danh mục trò chơi trong hệ thống.
- **`FR-GAME-02`:** Hệ thống phải quản lý các bộ quy tắc (`Ruleset`) tách biệt khỏi lõi điều phối giải đấu (`Tournament/Bracket Engine`), mỗi bộ quy tắc gắn với mã phiên bản điều lệ cụ thể (ví dụ: `COC-5V5-V1`, `AOV-PRO-V1`, `GENERIC-V1`).
- **`FR-GAME-03`:** Bộ quy tắc `Generic Ruleset` phải hỗ trợ cấu hình hình thức thi đấu cá nhân hoặc đồng đội, thể thức loạt trận `BO1`, `BO3`, `BO5` và kiểm tra tính hợp lệ của tỉ số theo từng thể thức.
- **`FR-GAME-04`:** Bộ quy tắc `Clash of Clans Ruleset` phải hỗ trợ nhập 3 chỉ số thi đấu (`Tổng số Sao`, `Tổng % phá hủy`, `Thời gian tấn công trung bình`), tự động xác định đội thắng theo thứ tự ưu tiên 3 chỉ số này và hỗ trợ nhập kết quả trận phân định hòa 1v1 (`Sudden-Death Tie-breaker`) khi cả 3 chỉ số bằng nhau.
- **`FR-GAME-05`:** Bộ quy tắc `Liên Quân Mobile Ruleset` phải hỗ trợ kiểm tra giới hạn đội hình (tối thiểu 5 chính thức, tối đa 2 dự bị), cấu hình thể thức `BO3`, `BO5`, `BO7`, lưu kết quả từng ván (đội thắng ván, bên Xanh/Đỏ) và hỗ trợ nhập chỉ số phụ (`Tổng số trụ phá hủy`, `Tổng số mạng hạ gục`) cho các trận vòng bảng.

### 5.3. Module Quản lý giải đấu & Đăng ký (`FR-TOUR`, `FR-REG`)

- **`FR-TOUR-01`:** `ORGANIZER` phải có khả năng tạo giải đấu với các thông tin: tên giải, trò chơi, bộ quy tắc áp dụng, hình thức tham gia (Cá nhân/Đội), giới hạn số lượng tham dự tối đa, thời gian mở/đóng đăng ký, thời gian thi đấu dự kiến, thời gian chờ tự động xác nhận kết quả (`autoAcceptMinutes`) và mô tả thể lệ.
- **`FR-TOUR-02`:** Giải đấu mới tạo phải được lưu ở trạng thái `DRAFT` (chỉ Organizer nhìn thấy) để chỉnh sửa và xem trước cho đến khi Organizer nhấn `PUBLISH` chuyển sang `REGISTRATION_OPEN`.
- **`FR-TOUR-03`:** Hệ thống phải hỗ trợ cấu hình giải đấu gồm **1 giai đoạn** hoặc **nhiều giai đoạn nối tiếp (`Multi-stage`)**, trong đó mỗi giai đoạn (`Stage`) được cấu hình thể thức và chế độ khởi tạo độc lập.
- **`FR-TOUR-04`:** Trang khám phá giải đấu công khai phải cho phép `SPECTATOR` và người dùng đăng nhập tìm kiếm theo tên giải và lọc theo trò chơi, thể thức và trạng thái giải đấu.
- **`FR-REG-01`:** `PLAYER` (hoặc `Captain` đại diện đội) phải có khả năng gửi đơn đăng ký vào giải đang ở trạng thái `REGISTRATION_OPEN`. Hệ thống tự động kiểm tra: chưa đăng ký trùng trong giải, đội đạt đủ số thành viên tối thiểu (`Min Roster`) theo quy tắc giải, và giải chưa vượt quá số suất tối đa.
- **`FR-REG-02`:** `ORGANIZER` phải có khả năng cấu hình chế độ duyệt tự động (`Auto-Approve`) hoặc duyệt thủ công (`PENDING` $\rightarrow$ `APPROVED` / `REJECTED`) từng đơn đăng ký.
- **`FR-REG-03`:** `ORGANIZER` phải có khả năng sử dụng chức năng `Quick Add` để nhập nhanh danh sách tên đội/người chơi trực tiếp vào giải đấu trước khi đóng đăng ký.
- **`FR-REG-04`:** Khi Organizer thực hiện đóng đăng ký (`REGISTRATION_CLOSED`), hệ thống phải khóa danh sách tham dự và khóa việc thay đổi thành viên (`Roster`) của các đội trong phạm vi giải đấu đó.

### 5.4. Module Nhánh đấu, Vòng bảng & Swiss Stage (`FR-BRAC`)

- **`FR-BRAC-01`:** Hệ thống chỉ cho phép khởi tạo nhánh/bảng đấu của Giai đoạn 1 sau khi giải đấu đã chuyển sang trạng thái `REGISTRATION_CLOSED` (`Pre-Bracket State Gate`).
- **`FR-BRAC-02`:** Với thể thức `Single Elimination`, hệ thống phải hỗ trợ cả chế độ **Tự động (`AUTO`: `RANDOM` hoặc `SEEDED`)** và **Thủ công (`MANUAL`)**; tự động tính toán và cấp suất miễn đấu (`BYE`) cho hạt giống cao nhất khi tổng số đội $N \neq 2^k$.
- **`FR-BRAC-03`:** Với thể thức `Chia bảng (Group Stage)` ở chế độ `MANUAL`, hệ thống phải cho phép Organizer cấu hình: số lượng bảng, số đội mỗi bảng, điểm khi thắng, bật/tắt tính hiệu số, thể thức trận (`BO-N` / `1 lượt Clan War`), số lượt gặp nhau (`1` hoặc `2` lượt) và số đội đi tiếp mỗi bảng; cho phép gán thủ công đội vào từng bảng, tự động sinh lịch đấu vòng tròn và tự động cập nhật **Bảng xếp hạng (`Group Standings`)**.
- **`FR-BRAC-04`:** Với thể thức `Swiss Stage` ở chế độ `MANUAL` (áp dụng cho Liên Quân Mobile, giới hạn tối đa $N \le 16$ đội), hệ thống phải dựng sơ đồ các nhánh hiệu số (`0-0`, `1-0`, `0-1`, `2-0`, `1-1`, `0-2`, `3-0`, `2-1`, `1-2`, `0-3`, `3-1`, `2-2`, `3-2`) với số cặp đấu mỗi nhánh bằng $\frac{\text{Số đội trong nhánh}}{2}$, cho phép Organizer nhập thủ công các cặp trận ở từng nhánh và tự động đánh dấu `Qualified` (đủ 3 thắng) hoặc `Eliminated` (đủ 3 thua).
- **`FR-BRAC-05`:** Với thể thức `Nhánh thắng-thua (Double Elimination)` ở chế độ `MANUAL`, hệ thống phải cho phép Organizer nhập thủ công các cặp đấu vòng đầu nhánh trên (`Upper Bracket`), tự động đẩy đội thắng đi tiếp ở nhánh trên, đẩy đội thua ở nhánh trên xuống đúng cặp đấu chờ ở nhánh dưới (`Lower Bracket`) và loại đội thua thêm 1 trận ở nhánh dưới.
- **`FR-BRAC-06`:** Khi giải đấu có nhiều giai đoạn, sau khi giai đoạn trước hoàn tất, `ORGANIZER` phải có khả năng chọn tập hợp các đội vượt qua giai đoạn trước (`Qualified` / Top bảng) để khởi tạo giai đoạn kế tiếp.

### 5.5. Module Trận đấu, Xác nhận kết quả & Thời gian thực (`FR-MATC`, `FR-RTIM`, `FR-DASH`)

- **`FR-MATC-01`:** `ORGANIZER` phải có khả năng gán hoặc điều chỉnh thời gian thi đấu dự kiến cho từng vòng đấu hoặc từng trận đấu cụ thể.
- **`FR-MATC-02`:** Người chơi tham gia trận đấu phải có khả năng nộp tỉ số theo đúng mẫu của `Ruleset` kèm tải lên 1–3 ảnh bằng chứng (`JPG`, `PNG`, `WEBP`, $\le 5\text{ MB}$/tệp).
- **`FR-MATC-03`:** Sau khi một bên nộp kết quả, hệ thống phải cho phép bên đối thủ nhấn `Confirm` (xác nhận) hoặc `Dispute` (khiếu nại kèm lý do và ảnh bằng chứng) trong khoảng thời gian `autoAcceptMinutes`; nếu quá hạn không phản hồi, hệ thống tự động xác nhận kết quả.
- **`FR-MATC-04`:** Khi trận đấu ở trạng thái `DISPUTED`, `ORGANIZER` phải có khả năng xem chi tiết báo cáo và bằng chứng của hai bên để nhập quyết định kết quả cuối cùng.
- **`FR-MATC-05`:** `ORGANIZER` phải có khả năng xử thua từng trận đấu đơn lẻ (`Forfeit / Walkover`) hoặc đặt lại trạng thái trận đấu (`Reset`) khi cần thiết.
- **`FR-MATC-06`:** Mọi thao tác can thiệp kết quả của `ORGANIZER` (phân xử `Dispute`, xử thua `Forfeit`, `Reset` hoặc sửa tỉ số) phải tự động ghi nhận vào bảng `Audit Log` (mã trận, người thực hiện, thời điểm UTC, giá trị cũ, giá trị mới, lý do) và không cho phép xóa sửa bản ghi log này.
- **`FR-RTIM-01`:** Hệ thống phải sử dụng `WebSocket` để đẩy cập nhật tức thì tới các client đang theo dõi giải đấu mỗi khi có thay đổi về trạng thái trận đấu, tỉ số, sơ đồ nhánh đấu, bảng xếp hạng hoặc thông báo giải đấu.
- **`FR-RTIM-02`:** Khi kết nối `WebSocket` bị gián đoạn và kết nối lại, client phải tự động đồng bộ lại trạng thái mới nhất từ REST API để đảm bảo tính nhất quán dữ liệu.
- **`FR-DASH-01`:** Hệ thống phải cung cấp màn hình `Organizer Dashboard` tổng hợp số lượng đơn đăng ký chờ duyệt, tiến độ các giai đoạn/trận đấu và danh sách các trận đang `DISPUTED` cần xử lý ưu tiên.

---

## 6. Quy tắc nghiệp vụ & Mô hình trạng thái (`Business Rules & State Machines`)

### 6.1. Quy tắc nghiệp vụ chi tiết (`Business Rules – BR`)

| Mã BR       | Nhóm nghiệp vụ                        | Nội dung quy tắc bắt buộc                                                                                                                                                                                                                                                                                                     |
| ----------- | ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`BR-01`** | Đăng ký giải đấu                      | Một tài khoản người chơi (`Player`) hoặc một đội tuyển (`Team`) chỉ được phép có tối đa **01** đơn đăng ký hợp lệ (`PENDING` hoặc `APPROVED`) trong cùng một giải đấu.                                                                                                                                                        |
| **`BR-02`** | Đăng ký giải đấu                      | Một người chơi không được phép thi đấu cho **02** đội tuyển khác nhau trong cùng một giải đấu.                                                                                                                                                                                                                                |
| **`BR-03`** | Đội hình (`Roster`)                   | Đội tuyển chỉ được duyệt tham gia giải khi số lượng thành viên đạt tối thiểu `Min Roster` và không vượt quá `Max Roster` theo quy định của bộ quy tắc giải đấu.                                                                                                                                                               |
| **`BR-04`** | Khóa dữ liệu trước giải               | Sau khi giải chuyển sang `REGISTRATION_CLOSED`, không thể thêm mới đơn đăng ký và đội trưởng không thể thêm/xóa thành viên đội trong giải đó.                                                                                                                                                                                 |
| **`BR-05`** | Sinh nhánh `Single Elimination`       | Khi số lượng tham dự $N \neq 2^k$ ($N \ge 2$), số suất miễn đấu là $B = 2^{\lceil \log_2 N \rceil} - N$. Ở chế độ `SEEDED`, suất `BYE` bắt buộc cấp cho các hạt giống từ `Seed 1` đến `Seed B`.                                                                                                                               |
| **`BR-06`** | Xếp hạng vòng bảng – `Generic`        | Thứ tự xếp hạng trong mỗi bảng: **(1) Tổng điểm** $\rightarrow$ **(2) Hiệu số ván thắng-thua** _(nếu Organizer bật tùy chọn tính hiệu số)_ $\rightarrow$ **(3) Kết quả đối đầu trực tiếp (`Head-to-Head`)**.                                                                                                                  |
| **`BR-07`** | Xếp hạng vòng bảng – `Liên Quân`      | Thứ tự xếp hạng trong mỗi bảng: **(1) Tổng điểm** $\rightarrow$ **(2) Hiệu số ván thắng-thua** _(nếu bật)_ $\rightarrow$ **(3) Đối đầu trực tiếp** $\rightarrow$ **(4) Tổng số trụ phá hủy** $\rightarrow$ **(5) Tổng số mạng hạ gục**.                                                                                       |
| **`BR-08`** | Xếp hạng vòng bảng – `Clash of Clans` | Thứ tự xếp hạng trong mỗi bảng: **(1) Tổng điểm trận thắng** $\rightarrow$ **(2) Tổng số Sao tích lũy** $\rightarrow$ **(3) Tổng % phá hủy tích lũy** $\rightarrow$ **(4) Thời gian tấn công trung bình** _(thấp hơn xếp trên)_.                                                                                              |
| **`BR-09`** | Giới hạn `Swiss Stage`                | Thể thức `Swiss Stage` chỉ áp dụng cho trò chơi **Liên Quân Mobile** với số đội tối đa **$N \le 16$**. Nếu $N > 16$, hệ thống khóa lựa chọn Swiss và yêu cầu dùng `Group Stage` hoặc `Single Elimination`.                                                                                                                    |
| **`BR-10`** | Tiến trình `Swiss Stage`              | Ở thể thức Swiss 16 đội chuẩn, đội đạt **3 trận thắng** (`3-0`, `3-1`, `3-2`) tự động chuyển trạng thái `Qualified` (vào giai đoạn tiếp theo); đội nhận **3 trận thua** (`0-3`, `1-3`, `2-3`) tự động chuyển trạng thái `Eliminated`. Số cặp đấu ở mỗi nhánh hiệu số luôn bằng $\frac{\text{Số đội hiện có trong nhánh}}{2}$. |
| **`BR-11`** | Tiến trình `Double Elimination`       | Trong nhánh thắng-thua nhập thủ công, đội thua tại `Upper Bracket` rớt xuống vị trí tương ứng tại `Lower Bracket`; đội thua lần thứ hai tại `Lower Bracket` bị loại khỏi giai đoạn. Thể thức nhánh đấu không sử dụng bảng tính hiệu số.                                                                                       |
| **`BR-12`** | Hợp lệ tỉ số `Best-of-N`              | Tỉ số loạt trận phải đạt đúng số ván thắng quy định để kết thúc loạt: `BO1` (`1-0`), `BO3` (`2-0`, `2-1`), `BO5` (`3-0`, `3-1`, `3-2`), `BO7` (`4-0`, `4-1`, `4-2`, `4-3`).                                                                                                                                                   |
| **`BR-13`** | Phân định thắng thua `Clash of Clans` | Trong một trận Clan War, đội thắng được xác định tuần tự theo: **(1) Tổng số Sao cao hơn** $\rightarrow$ **(2) Tổng % phá hủy cao hơn** $\rightarrow$ **(3) Thời gian tấn công trung bình thấp hơn** $\rightarrow$ **(4) Đội thắng trận tie-breaker 1v1** (nếu cả 3 chỉ số trên bằng nhau).                                   |
| **`BR-14`** | Ràng buộc `Liên Quân Mobile`          | Đội hình đăng ký gồm 5 thành viên chính thức và tối đa 2 dự bị. Trong loạt trận `BO3/BO5/BO7`, hai đội luân phiên quyền chọn bên (Xanh/Đỏ) qua từng ván đấu.                                                                                                                                                                  |
| **`BR-15`** | Bằng chứng & Tự động duyệt            | Mọi lần nộp kết quả từ người chơi bắt buộc đính kèm 1–3 tệp ảnh (`JPG/PNG/WEBP`, $\le 5\text{ MB}$/tệp). Thời gian chờ xác nhận mặc định là **30 phút** (Organizer có thể cấu hình từ 15 đến 120 phút).                                                                                                                       |
| **`BR-16`** | Toàn vẹn kết quả & `Audit Log`        | Trận đấu đã ở trạng thái `COMPLETED` hoặc `FORFEITED` không cho phép người chơi nộp lại kết quả. Chỉ `ORGANIZER` của giải mới được phép điều chỉnh/đặt lại kết quả và mọi thay đổi đều phải ghi vào `Audit Log`.                                                                                                              |

---

### 6.2. Mô hình vòng đời trạng thái (`State Transitions`)

#### 1. Vòng đời Giải đấu (`Tournament State`)

```text
DRAFT ──(Publish)──> REGISTRATION_OPEN ──(Close Reg)──> REGISTRATION_CLOSED ──(Start Stage 1)──> IN_PROGRESS ──(Final Stage Done)──> COMPLETED
  │                          │                                  │                                     │
  └──────────────────────────┴──────────────────────────────────┴───────────(Cancel)──────────────────┴──> CANCELLED
```

- **`DRAFT`:** Giải đấu đang được Organizer cấu hình, chỉ hiển thị với Organizer.
- **`REGISTRATION_OPEN`:** Giải đấu công khai, mở nhận đơn đăng ký và `Quick Add`.
- **`REGISTRATION_CLOSED`:** Đã khóa danh sách đăng ký và đội hình; sẵn sàng khởi tạo giai đoạn thi đấu đầu tiên.
- **`IN_PROGRESS`:** Giải đấu đang diễn ra các giai đoạn thi đấu.
- **`COMPLETED`:** Toàn bộ các giai đoạn của giải đã hoàn tất và xác định thứ hạng chung cuộc.
- **`CANCELLED`:** Giải đấu bị hủy bởi Organizer (hoặc Admin do vi phạm).

#### 2. Vòng đời Đơn đăng ký (`Registration State`)

- `PENDING` $\rightarrow$ `APPROVED` (Organizer duyệt hoặc hệ thống tự động duyệt) | `REJECTED` (Organizer từ chối).
- `PENDING` / `APPROVED` $\rightarrow$ `WITHDRAWN` (Người chơi/Đội rút lui trước khi giải chuyển sang `REGISTRATION_CLOSED`).

#### 3. Vòng đời Trận đấu (`Match State`)

- **`SCHEDULED`:** Trận đấu đã được tạo cặp và gán lịch, chờ thi đấu.
- **`LIVE`:** Trận đấu đang trong khung giờ diễn ra.
- **`PENDING_CONFIRMATION`:** Một bên đã nộp tỉ số và ảnh bằng chứng, đang chạy đồng hồ đếm ngược chờ đối thủ xác nhận.
- **`DISPUTED`:** Đối thủ đã nhấn khiếu nại (`Dispute`), trận đấu tạm khóa tiến trình đẩy nhánh để chờ Organizer phân xử.
- **`COMPLETED`:** Kết quả trận đấu đã được xác nhận chính thức (bởi đối thủ, `Auto-Accept`, hoặc quyết định của Organizer).
- **`FORFEITED`:** Trận đấu kết thúc do Organizer xử thua một bên.
- **`BYE`:** Trận đấu miễn đấu tự động ở vòng 1 nhánh `Single Elimination` khi số đội không phải lũy thừa của 2.

#### 4. Vòng đời Bản nộp kết quả (`Result Submission State`)

- `SUBMITTED` $\rightarrow$ `CONFIRMED` (Đối thủ nhấn `Confirm` hoặc hết hạn `Auto-Accept`).
- `SUBMITTED` $\rightarrow$ `DISPUTED` (Đối thủ nhấn `Dispute`).
- `SUBMITTED` / `DISPUTED` / `CONFIRMED` $\rightarrow$ `SUPERSEDED` (Khi Organizer nhập kết quả phân xử cuối cùng hoặc thực hiện `Reset` trận đấu).

---

## 7. Yêu cầu phi chức năng (`Non-functional Requirements – NFR`)

| Mã NFR           | Nhóm tiêu chí       | Đặc tả yêu cầu & Ngưỡng kiểm chứng                                                                                                                                                                                                                                                                |
| ---------------- | ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`NFR-SEC-01`** | **Security**        | Mật khẩu người dùng phải được băm bằng thuật toán `BCrypt` trước khi lưu vào PostgreSQL; tuyệt đối không lưu mật khẩu dạng văn bản thuần (`plaintext`).                                                                                                                                           |
| **`NFR-SEC-02`** | **Security**        | Mọi API thay đổi dữ liệu phải kiểm tra xác thực (Authentication) và phân quyền vai trò/quyền sở hữu tài nguyên (Authorization – ví dụ: Organizer A không thể sửa giải đấu của Organizer B), trả về HTTP `401`/`403` khi vi phạm.                                                                  |
| **`NFR-SEC-03`** | **Security**        | Tệp ảnh bằng chứng tải lên phải được kiểm tra cả phần mở rộng lẫn `MIME-type` thực tế để ngăn chặn tải lên mã độc.                                                                                                                                                                                |
| **`NFR-PER-01`** | **Performance**     | Thời gian phản hồi trung bình của các API truy vấn danh sách giải đấu, chi tiết giải và sơ đồ nhánh đấu đạt **$< 300\text{ ms}$** trong điều kiện tải tiêu chuẩn (sẽ kiểm chứng bằng `k6` ở Phase 8).                                                                                             |
| **`NFR-PER-02`** | **Performance**     | Độ trễ truyền sự kiện cập nhật tỉ số và trạng thái nhánh đấu từ lúc Backend lưu xong giao dịch đến khi hiển thị trên màn hình client qua WebSocket đạt **$< 1\text{ giây}$**.                                                                                                                     |
| **`NFR-REL-01`** | **Reliability**     | Toàn bộ các thao tác cập nhật dữ liệu quan trọng (duyệt suất đăng ký cuối cùng, sinh nhánh đấu, xác nhận kết quả và đẩy đội thắng sang vòng tiếp theo) phải được bọc trong **Database Transaction (`ACID`)** và kiểm soát xung đột đồng thời (`Concurrency Control`) để tránh sai lệch nhánh đấu. |
| **`NFR-REL-02`** | **Reliability**     | PostgreSQL là nguồn dữ liệu chính thức duy nhất (`Single Source of Truth`); sự kiện WebSocket chỉ phát đi sau khi giao dịch database đã `commit` thành công.                                                                                                                                      |
| **`NFR-SCA-01`** | **Scalability**     | Bộ quy tắc trò chơi phải được thiết kế theo **Strategy Pattern**, cho phép bổ sung bộ quy tắc mới mà không phải sửa đổi mã nguồn lõi của `Bracket Engine` hay `Match Service`.                                                                                                                    |
| **`NFR-MNT-01`** | **Maintainability** | Backend tổ chức theo kiến trúc **Modular Monolith** tách biệt rõ tầng `Controller`, `Service`, `Repository` và `Domain Logic`; thay đổi cấu trúc cơ sở dữ liệu được quản lý bằng công cụ migration (`Flyway` hoặc `Liquibase`).                                                                   |
| **`NFR-USA-01`** | **Usability**       | Giao diện hỗ trợ thiết kế đáp ứng (`Responsive UI`) hoạt động tốt trên cả màn hình máy tính (Desktop $\ge 1280\text{px}$) và điện thoại di động (Mobile $\ge 375\text{px}$), hiển thị đầy đủ 4 trạng thái giao diện (`Loading`, `Empty`, `Error`, `Success`).                                     |
| **`NFR-AVA-01`** | **Availability**    | Toàn bộ hệ thống (Frontend, Backend, PostgreSQL, Redis) có thể khởi chạy đồng bộ trên môi trường mới thông qua một lệnh `docker-compose up` kèm cấu hình `Health Check` tự phục hồi dịch vụ.                                                                                                      |

---

## 8. Ma trận truy xuất nguồn gốc & Bàn giao sang Phase 4

### 8.1. Ma trận truy xuất (`Traceability Matrix`: Gap $\rightarrow$ Feature $\rightarrow$ Use Case $\rightarrow$ FR)

| Competitive Gap (Phase 2)                                        | Tính năng MVP (`CONFIRMED`)                                | Use Cases liên quan                                           | Functional Requirements                                       |
| ---------------------------------------------------------------- | ---------------------------------------------------------- | ------------------------------------------------------------- | ------------------------------------------------------------- |
| **Gap 1:** Tốc độ thiết lập vs. Kiểm soát quy trình              | `FEAT-MVP-02`, `FEAT-MVP-03`, `FEAT-MVP-08`, `FEAT-MVP-11` | `UC-03`, `UC-04`, `UC-06`, `UC-08`, `UC-12`                   | `FR-PROF-01`, `FR-TEAM-01..02`, `FR-TOUR-01..02`, `FR-REG-03` |
| **Gap 2:** Thiếu khóa trạng thái trước chia nhánh & Đa giai đoạn | `FEAT-MVP-10`, `FEAT-MVP-12`, `FEAT-MVP-13`                | `UC-07`, `UC-10`, `UC-11`, `UC-13`, `UC-14`, `UC-15`, `UC-22` | `FR-TOUR-03`, `FR-REG-01..04`, `FR-BRAC-01..06`               |
| **Gap 3:** Thiếu luật thi đấu đặc thù từng game                  | `FEAT-MVP-04`, `FEAT-MVP-05`, `FEAT-MVP-06`, `FEAT-MVP-07` | `UC-05`, `UC-06`, `UC-17`                                     | `FR-GAME-01..05`                                              |
| **Gap 4:** Phân mảnh bằng chứng, xác nhận chéo & `Audit Log`     | `FEAT-MVP-14`, `FEAT-MVP-15`, `FEAT-MVP-16`, `FEAT-MVP-18` | `UC-16`, `UC-17`, `UC-18`, `UC-19`, `UC-20`, `UC-21`, `UC-24` | `FR-MATC-01..06`, `FR-DASH-01`                                |
| **Gap 5:** Độ trễ cập nhật tiến độ thời gian thực                | `FEAT-MVP-09`, `FEAT-MVP-17`                               | `UC-09`, `UC-23`                                              | `FR-TOUR-04`, `FR-RTIM-01..02`                                |

### 8.2. Đầu vào bàn giao sang Phase 4 – System Modeling (`AH-004`)

Tài liệu SRS này cung cấp toàn bộ dữ liệu chuẩn hóa để triển khai bộ biểu đồ UML ở **Phase 4 (`docs/03-system-design/diagrams/`)**:

1. **Use Case Diagram:** Trực quan hóa 4 Actors (Mục 3.1) và 24 Use Cases (Mục 4.1).
2. **Activity Diagrams:** Mô hình hóa các luồng nghiệp vụ trọng tâm: Tạo giải đấu đa giai đoạn (`UC-06`, `UC-07`), Đăng ký & Duyệt đơn (`UC-10`, `UC-11`), Khởi tạo nhánh/bảng đấu (`UC-14`, `UC-15`), Nộp & Xác nhận kết quả (`UC-17`, `UC-18`, `UC-19`), Xử lý tranh chấp (`UC-20`).
3. **Sequence Diagrams:** Tương tác chi tiết giữa Client – Controller – Service – Strategy/Engine – PostgreSQL – WebSocket cho các luồng đăng nhập, tạo giải, đăng ký, sinh nhánh tự động, xác nhận kết quả và phát sự kiện WebSocket.
4. **State Machine Diagrams:** Chuyển đổi trạng thái của `Tournament`, `Registration`, `Match` và `Result Submission` theo đúng đặc tả tại Mục 6.2.
5. **Component & Class Diagrams:** Cấu trúc các module trong `Modular Monolith` và thiết kế `Strategy Pattern` cho `GameRuleStrategy` (`GenericRuleStrategy`, `ClashOfClansRuleStrategy`, `ArenaOfValorRuleStrategy`) cùng `Stage/Bracket` engine.

================================================================================

## SUMMARY: PHASE 4 – SYSTEM MODELING (AH-004 – COMPLETED)

================================================================================

Toàn bộ 7 nhóm biểu đồ UML (tệp đặc tả `.md` + sơ đồ `.drawio`) đã hoàn thiện tại `docs/03-system-design/diagrams/`, đối chiếu khớp 100% với `03-srs.md`:

1. **01-use-case/ (`01-use-case-diagram.md`, `.drawio`):**
   - **Actors:** `SPECTATOR`, `PLAYER / Captain` (kế thừa `SPECTATOR`), `ORGANIZER` (kế thừa `SPECTATOR`), `ADMIN`, và `System Scheduler` (xử lý `UC-19` Auto-Accept).
   - **Use Cases & Quan hệ:** Đủ 24 Use Cases (`UC-01` → `UC-24`); các quan hệ `<<include>>` (`UC-06`/`UC-08` → `UC-07`, `UC-14`/`UC-15` → `UC-13` Pre-Bracket Gate, `UC-24` → `UC-23`) và `<<extend>>` (`UC-20` → `UC-18`, `UC-22` → `UC-07`).

2. **02-activity/ (`02-activity-diagrams.md`, `.drawio` – `AD-01` → `AD-05`):**
   - `AD-01`: Tạo giải đa giai đoạn (`DRAFT`) & Công bố (`REGISTRATION_OPEN`), kiểm tra ràng buộc Swiss $\le 16$ đội cho Liên Quân Mobile (`BR-09`).
   - `AD-02`: Đăng ký (`AUTO` / `MANUAL`), duyệt đơn, `Quick Add` (`UC-12`) và cổng khóa danh sách & Roster (`REGISTRATION_CLOSED` – `BR-04`).
   - `AD-03`: Khởi tạo Stage (`Single Elimination` `AUTO` tính $M = 2^{\lceil \log_2 N \rceil}$, $B = M - N$ suất `BYE` đẩy vào Vòng 2 theo `BR-05`; `MANUAL` cho Single/Group/Swiss/Double) và chuyển tiếp Stage (`UC-22`).
   - `AD-04`: Nộp kết quả + 1–3 ảnh bằng chứng ($\le 5\text{MB}$), đếm ngược `autoAcceptAt` (mặc định 30 phút), `Confirm` / `Auto-Accept` / `Dispute`.
   - `AD-05`: Phân xử tranh chấp (`UC-20`), xử thua `Forfeit` (`UC-21`), ghi `Audit Log` bất biến (`append-only` – `BR-16`) và cập nhật nhánh/BXH.

3. **03-sequence/ (`03-sequence-diagrams.md`, `.drawio` – `SD-01` → `SD-06`):**
   - `SD-01`: Đăng nhập (`UC-01`), kiểm tra trạng thái `ACTIVE`, đối chiếu `BCrypt`, trả `AuthResponseDTO` kèm RBAC Role.
   - `SD-02`: Tạo giải & Stages trong `@Transactional`, nhánh `opt` công bố ngay (`UC-08`).
   - `SD-03`: Đăng ký tham gia (`UC-10`) sử dụng khóa bi quan `SELECT ... FOR UPDATE` chống tranh chấp suất cuối.
   - `SD-04`: Sinh nhánh `Single Elimination` tự động (`SingleEliminationEngine`), cấp `BYE` và chuyển giải sang `IN_PROGRESS`.
   - `SD-05`: Nộp kết quả qua `GameRuleStrategy` + `EvidenceStorageService`, xác nhận chéo `CONFIRM` / `DISPUTE`.
   - `SD-06`: Phát thông điệp STOMP WebSocket sau pha `AFTER_COMMIT` (`TournamentEventListener`) tới `/topic/tournaments/{tournamentId}` và cơ chế gọi bù `GET /api/v1/tournaments/{tournamentId}` khi client `RECONNECT`.

4. **04-state-machine/ (`04-state-machine-diagrams.md`, `.drawio` – `SM-01` → `SM-05`):**
   - `SM-01` (User): `ACTIVE` $\leftrightarrow$ `SUSPENDED`.
   - `SM-02` (Tournament): `DRAFT` $\rightarrow$ `REGISTRATION_OPEN` $\rightarrow$ `REGISTRATION_CLOSED` $\rightarrow$ `IN_PROGRESS` $\rightarrow$ `COMPLETED` (kèm 4 nhánh `CANCELLED`).
   - `SM-03` (Registration): `PENDING` / `APPROVED` (`AUTO` hoặc `Quick Add` `UC-12`), `REJECTED`, `WITHDRAWN`.
   - `SM-04` (Match): `BYE`, `SCHEDULED`, `LIVE`, `PENDING_CONFIRMATION`, `DISPUTED`, `COMPLETED`, `FORFEITED` (kèm luồng Reset về `SCHEDULED` theo `FR-MATC-05`, `BR-16`).
   - `SM-05` (Result Submission): `SUBMITTED` $\rightarrow$ `CONFIRMED` / `DISPUTED` $\rightarrow$ `SUPERSEDED`.

5. **05-component/ (`05-component-diagram.md`, `.drawio`):**
   - Kiến trúc **Modular Monolith** (Spring Boot 3.x / Java 21) gồm **10 modules** không phụ thuộc vòng: `auth`, `user`, `team`, `game`, `tournament`, `registration`, `bracket`, `match`, `gamerules` (`GameRuleStrategy`), `notification` (`AFTER_COMMIT` + STOMP).

6. **06-class/ (`06-class-diagram.md`, `.drawio`):**
   - **Domain Entities:** `Game`, `GameRuleset`, `Tournament`, `TournamentStage`, `TournamentEntry`, `Match` (tự liên kết `nextMatchId`), `MatchResult` (`metricsJson`, `evidenceUrls`, `autoAcceptAt`).
   - **Strategy Pattern:** Interface `GameRuleStrategy` và 3 lớp cài đặt `GenericRuleStrategy`, `ClashOfClansRuleStrategy`, `LienQuanRuleStrategy`.
   - **Core Services:** `TournamentService`, `BracketService`, `MatchService`.

7. **07-deployment/ (`07-deployment-diagram.md`, `.drawio`):**
   - Mạng nội bộ `arenahub-net` (`docker-compose.yml`): `arenahub-nginx` (`80/443`, `PROPOSED`), `arenahub-frontend` (React SPA), `arenahub-backend` (`8080`, REST + STOMP), `arenahub-postgres` (`5432` – Single Source of Truth), `arenahub-redis` (`6379` – Optional/Proposed), và 3 volumes (`pg_data`, `redis_data`, `evidence_data`).

================================================================================

## FILE: docs\04-ui-ux\01-user-flow-and-ia.md

================================================================================

# Phase 5 – UI/UX Design: User Flow & Information Architecture (IA)

- **Mã tài liệu:** `AH-UI-001`
- **Giai đoạn:** Phase 5 – UI/UX Design (`AH-005`)
- **Tài liệu tham chiếu:** `03-srs.md` (`AH-REQ-001`), `ArenaHub_Project_Development_Plan.docx`, Bộ biểu đồ UML (`AH-004`)
- **Trạng thái:** Confirmed Scope Baseline (Phạm vi MVP)
- **Cập nhật lần cuối:** 15/12/2026

---

## 1. Mục tiêu & Nguyên tắc thiết kế trải nghiệm

Tài liệu này định nghĩa cấu trúc kiến trúc thông tin (**Information Architecture – IA**), hệ thống điều hướng đa thiết bị và sơ đồ luồng thao tác (**User Flows**) cho nền tảng **ArenaHub** trước khi hoàn thiện High-fidelity UI và Interactive Prototype trên Figma:

1. **Khớp 100% phạm vi MVP (`CONFIRMED` trong `03-srs.md`):** Bao phủ trọn vẹn **4 vai trò người dùng** (`SPECTATOR`, `PLAYER`, `ORGANIZER`, `ADMIN`), **24 Use Cases (`UC-01` → `UC-24`)** và **12 màn hình cốt lõi**; tuyệt đối không thiết kế các tính năng thuộc nhóm `DEFERRED` (thanh toán lệ phí/giải thưởng, mô phỏng Ban/Pick trực tiếp từng lượt, In-app Match Chat, chia cặp tự động cho Swiss/Group/Double Elimination).
2. **Tuân thủ cổng kiểm soát trạng thái (`Pre-Bracket State Gate` & `State Machines`):** Giao diện chỉ hiển thị nút hành động hợp lệ theo đúng trạng thái giải đấu (`DRAFT` → `REGISTRATION_OPEN` → `REGISTRATION_CLOSED` → `IN_PROGRESS` → `COMPLETED` / `CANCELLED`) và trạng thái trận đấu (`SCHEDULED` → `LIVE` → `PENDING_CONFIRMATION` → `DISPUTED` → `COMPLETED` / `FORFEITED` / `BYE`).
3. **Thiết kế đáp ứng hai ngữ cảnh sử dụng (`NFR-USA-01`):**
   - **Desktop (`>= 1280px` / chuẩn `1440px`):** Tối ưu cho `ORGANIZER` quản lý đa giai đoạn, duyệt đơn hàng loạt, đối chiếu bằng chứng tranh chấp và `SPECTATOR` theo dõi toàn cảnh cây nhánh đấu.
   - **Mobile (`>= 375px` / chuẩn `390px`):** Tối ưu cho `PLAYER / Captain` thao tác nhanh sau trận đấu (xem lịch, chụp/tải 1–3 ảnh bằng chứng `UC-17`, nhấn `Confirm` / `Dispute` `UC-18` trong khung 30 phút).
4. **Đầy đủ 4 trạng thái giao diện (`NFR-USA-01`):** Mọi màn hình tải dữ liệu đều thiết kế rõ 4 trạng thái **`Loading`** (Skeleton), **`Empty`** (Thông báo + CTA), **`Error`** (Cảnh báo + nút Thử lại) và **`Success`** (Toast / Banner xác nhận).

---

## 2. Kiến trúc thông tin (Information Architecture – Sitemap)

### 2.1. Sơ đồ cấu trúc trang & Phân quyền truy cập

```mermaid
flowchart TD
    Root["🌐 ArenaHub Web Application"]

    subgraph PublicZone ["1. Khu vực Công khai (Không cần đăng nhập – SPECTATOR+)"]
        P1["Landing Page (/)"]
        P2["Login / Register (/login, /register)"]
        P3["Tournament Discovery (/tournaments)<br/>Tìm kiếm & Lọc: Game, Thể thức, Trạng thái"]
        P4["Tournament Detail (/tournaments/:id)<br/>Tổng quan, Thể lệ, Danh sách đội, Lịch đấu"]
        P5["Bracket & Standings View<br/>Single Elim (+BYE), Group, Swiss (<=16), Double Elim"]
        P6["Match Detail (/matches/:id)<br/>Tỉ số, Ảnh bằng chứng, Audit Log công khai"]
    end

    subgraph PlayerZone ["2. Khu vực Người chơi & Đội trưởng (PLAYER+)"]
        U1["User Profile (/profile)<br/>Thông tin cá nhân & Gaming Profiles (IGN/ID)"]
        U2["Team Management (/teams, /teams/:id)<br/>Tạo đội, Roster Chính/Dự bị, Chuyển Captain"]
        U3["Tournament Registration (/tournaments/:id/register)<br/>Đăng ký Cá nhân / Đội & Kiểm tra Min Roster"]
        U4["Result Submission & Verification (Modal/Drawer)<br/>Nộp tỉ số theo Ruleset + 1-3 ảnh | Confirm / Dispute"]
    end

    subgraph OrganizerZone ["3. Khu vực Ban tổ chức (ORGANIZER)"]
        O1["My Tournaments (/organizer/tournaments)<br/>Danh sách giải Draft, Đang mở, Đang diễn ra"]
        O2["Create / Edit Tournament (/organizer/tournaments/new)<br/>Cấu hình giải, Ruleset & Multi-stage (1..N Stages)"]
        O3["Organizer Dashboard (/organizer/tournaments/:id/dashboard)<br/>4 Tab điều hành tập trung"]
        O3a["Tab 1: Registrations & Quick Add<br/>Duyệt/Từ chối đơn, Nhập nhanh, Đóng & Khóa Roster"]
        O3b["Tab 2: Stage & Bracket Setup<br/>Single Elim (Auto/Manual), Group/Swiss/Double (Manual), Chuyển Stage"]
        O3c["Tab 3: Schedule & Matches<br/>Gán lịch đấu, Nhập thay tỉ số, Xử thua (Forfeit), Reset"]
        O3d["Tab 4: Dispute Queue & Audit Log<br/>Đối chiếu bằng chứng 2 bên, Chốt kết quả & Log bất biến"]
    end

    subgraph AdminZone ["4. Khu vực Quản trị hệ thống (ADMIN)"]
        A1["Admin Console (/admin)"]
        A1a["User Management (/admin/users)<br/>Khóa (SUSPENDED) / Mở khóa (ACTIVE) tài khoản"]
        A1b["Game & Ruleset Catalog (/admin/games)<br/>Bật/tắt Game & Quản lý phiên bản Ruleset"]
    end

    Root --> PublicZone
    Root --> PlayerZone
    Root --> OrganizerZone
    Root --> AdminZone

    P1 --> P3
    P1 --> P2
    P3 --> P4
    P4 --> P5
    P4 --> P6
    P4 -. "Đăng nhập PLAYER" .-> U3
    P6 -. "Thành viên trận đấu" .-> U4
    O3 --> O3a & O3b & O3c & O3d
    A1 --> A1a & A1b
```

---

### 2.2. Bảng ánh xạ 12 Màn hình MVP với Use Cases & Tính năng

|  STT   | Tên màn hình (Figma Frame)           | Đường dẫn dự kiến                      | Vai trò truy cập                             | Use Cases bao phủ (`03-srs.md`)                                                          | Mã tính năng MVP                                |
| :----: | :----------------------------------- | :------------------------------------- | :------------------------------------------- | :--------------------------------------------------------------------------------------- | :---------------------------------------------- |
| **01** | **Landing Page**                     | `/`                                    | Tất cả (Mặc định `SPECTATOR`)                | `UC-09` (Điều hướng khám phá)                                                            | `FEAT-MVP-09`                                   |
| **02** | **Login / Register**                 | `/login`, `/register`                  | Khách chưa đăng nhập                         | `UC-01` (Đăng ký chọn vai trò `PLAYER`/`ORGANIZER`, Đăng nhập)                           | `FEAT-MVP-01`                                   |
| **03** | **Tournament Discovery**             | `/tournaments`                         | `SPECTATOR`, `PLAYER`, `ORGANIZER`, `ADMIN`  | `UC-09` (Tìm kiếm tên giải; lọc Game, Thể thức, Trạng thái)                              | `FEAT-MVP-09`                                   |
| **04** | **Tournament Detail**                | `/tournaments/:id`                     | Tất cả (Chỉ hiện giải đã `Publish`)          | `UC-09`, `UC-23` (Xem thể lệ, danh sách đội, chuyển đổi giữa các `Stages`)               | `FEAT-MVP-09`, `FEAT-MVP-17`                    |
| **05** | **Tournament Bracket & Standings**   | `/tournaments/:id` _(Tab Nhánh/BXH)_   | Tất cả                                       | `UC-09`, `UC-23` (Cây `Single/Double Elim`, `Group Standings`, `Swiss <= 16`)            | `FEAT-MVP-12`, `FEAT-MVP-13`, `FEAT-MVP-17`     |
| **06** | **Match Detail**                     | `/matches/:id`                         | Tất cả                                       | `UC-09`, `UC-23` (Chi tiết cặp đấu, lịch, bằng chứng đã duyệt, `Audit Log` công khai)    | `FEAT-MVP-14`, `FEAT-MVP-16`, `FEAT-MVP-17`     |
| **07** | **Result Submission & Verification** | `/matches/:id` _(Modal/Drawer)_        | `PLAYER` (Trong trận), `ORGANIZER`           | `UC-17` (Form động theo 3 `Ruleset` + 1–3 ảnh), `UC-18` (`Confirm`/`Dispute`)            | `FEAT-MVP-05..07`, `FEAT-MVP-14`, `FEAT-MVP-15` |
| **08** | **User Profile & Gaming Profiles**   | `/profile`                             | `PLAYER`, `ORGANIZER`, `ADMIN`               | `UC-03` (Hồ sơ cá nhân + nhiều `In-Game Name / ID / Tag` theo từng game)                 | `FEAT-MVP-02`                                   |
| **09** | **Team Management**                  | `/teams`, `/teams/:id`                 | `PLAYER` (Mọi thành viên xem; `Captain` sửa) | `UC-04` (Tạo đội, mời thành viên, phân vai `STARTER`/`SUBSTITUTE`, chuyển `Captain`)     | `FEAT-MVP-03`                                   |
| **10** | **Tournament Registration**          | `/tournaments/:id` _(Drawer/Modal)_    | `PLAYER` (`Captain` với giải đồng đội)       | `UC-10` (Chọn đội/cá nhân, kiểm tra quân số `Min/Max`, rút đơn `WITHDRAWN`)              | `FEAT-MVP-10`                                   |
| **11** | **Create / Edit Tournament**         | `/organizer/tournaments/new`           | `ORGANIZER`                                  | `UC-06` (Lưu `DRAFT`), `UC-07` (Cấu hình `1..N Stages`), `UC-08` (`PUBLISH`)             | `FEAT-MVP-08`, `FEAT-MVP-12`                    |
| **12** | **Organizer Dashboard**              | `/organizer/tournaments/:id/dashboard` | `ORGANIZER` (Chủ giải)                       | `UC-11`, `UC-12`, `UC-13`, `UC-14`, `UC-15`, `UC-16`, `UC-20`, `UC-21`, `UC-22`, `UC-24` | `FEAT-MVP-10..16`, `FEAT-MVP-18`                |
| _(13)_ | _(Bổ sung Admin Panel)_              | `/admin`                               | `ADMIN`                                      | `UC-02` (Khóa/mở tài khoản), `UC-05` (Quản lý Game & phiên bản `Ruleset`)                | `FEAT-MVP-01`, `FEAT-MVP-04`                    |

---

## 3. Hệ thống điều hướng Responsive (Desktop vs. Mobile)

| Thành phần điều hướng                | Desktop (`1440px`)                                                                                                                                                                              | Mobile (`390px`)                                                                                                                                   |
| :----------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Thanh điều hướng chính**           | **Top Navbar cố định (`64px`):** Logo `ArenaHub` bên trái; Menu giữa (`Khám phá giải đấu`, `Đội của tôi`, `Quản lý giải` — ẩn/hiện theo RBAC); Chuông thông báo & Pill vai trò/Avatar bên phải. | **Compact Top Bar (`56px`):** Logo `ArenaHub` bên trái; Nút Chuông thông báo & Nút Menu (`Hamburger`) bên phải.                                    |
| **Điều hướng tầng thấp (Mobile)**    | Không dùng Bottom Bar; điều hướng qua Top Navbar và Sub-tabs ngang.                                                                                                                             | **Fixed Bottom Navigation (`64px`, 4 tab):** `Khám phá` (`/tournaments`), `Trận đấu` (Trận của tôi), `Đội tuyển` (`/teams`), `Hồ sơ` (`/profile`). |
| **Chuyển đổi nội dung trong giải**   | Thanh Tab ngang đầy đủ: `Tổng quan & Thể lệ` \| `Nhánh đấu / BXH` \| `Danh sách đội` \| `Lịch thi đấu`.                                                                                         | Thanh Tab cuộn ngang (`overflow-x-auto`) có chỉ báo tab đang chọn.                                                                                 |
| **Hiển thị sơ đồ nhánh (`Bracket`)** | Hiển thị toàn cảnh cây nhánh nhiều vòng theo chiều ngang (`Horizontal Tree`) kèm thanh kéo ngang nếu nhánh lớn.                                                                                 | **Chuyển đổi theo từng vòng (`Round Tabs`):** `Vòng 1` → `Tứ kết` → `Bán kết` → `Chung kết` để từng thẻ trận đấu đủ lớn và dễ chạm (`>= 44px`).    |

---

## 4. Sơ đồ luồng người dùng chi tiết (User Flows theo từng vai trò)

### 4.1. Luồng 1: `SPECTATOR` – Khám phá & Theo dõi giải đấu thời gian thực (`UC-09`, `UC-23`)

```mermaid
flowchart LR
    S1(["Vào Landing Page (/)"]) --> S2["Mở Tournament Discovery (/tournaments)"]
    S2 --> S3["Nhập từ khóa / Lọc theo Game, Thể thức, Trạng thái"]
    S3 --> S4{"Có giải phù hợp?"}
    S4 -- "Không" --> S4a["Hiển thị Empty State + Nút 'Đặt lại bộ lọc'"]
    S4a --> S3
    S4 -- "Có" --> S5["Chọn thẻ giải đấu -> Mở Tournament Detail"]
    S5 --> S6["Xem Thể lệ, Danh sách đội & Chọn Stage"]
    S6 --> S7["Mở Tab Nhánh đấu / Bảng xếp hạng / Swiss"]
    S7 --> S8["Nhận cập nhật tỉ số & tiến trình Real-time qua WebSocket"]
    S8 --> S9["Nhấp vào thẻ trận -> Xem Match Detail & Ảnh bằng chứng"]
```

---

### 4.2. Luồng 2: `PLAYER / Captain` – Quản lý đội, Đăng ký giải & Nộp/Xác nhận kết quả (`UC-01`, `UC-03`, `UC-04`, `UC-10`, `UC-17`, `UC-18`)

```mermaid
flowchart TD
    P0(["Đăng nhập / Đăng ký vai trò PLAYER (UC-01)"]) --> P1{"Đã có Gaming Profile & Đội?"}
    P1 -- "Chưa" --> P2["Cập nhật User Profile & In-Game ID/Tag (UC-03)"]
    P2 --> P3["Tạo Đội tuyển & Thêm thành viên Starter/Substitute (UC-04)"]
    P1 -- "Đã có" --> P4["Mở giải đấu đang REGISTRATION_OPEN (UC-09)"]
    P3 --> P4

    P4 --> P5["Nhấn 'Đăng ký tham gia' (UC-10)"]
    P5 --> P6{"Đạt điều kiện? (Chưa trùng đơn, đủ Min Roster, còn suất)"}
    P6 -- "Lỗi" --> P6a["Hiển thị thông báo lỗi cụ thể (BR-01..03)"]
    P6a --> P3
    P6 -- "Hợp lệ" --> P7{"Chế độ duyệt của giải?"}
    P7 -- "AUTO" --> P8["Trạng thái APPROVED ngay"]
    P7 -- "MANUAL" --> P9["Trạng thái PENDING chờ Organizer duyệt"]

    P8 --> P10["Giải vào IN_PROGRESS -> Mở Match Detail trận của đội"]
    P9 -. "Được duyệt" .-> P10

    P10 --> P11{"Vai trò trong trận?"}
    P11 -- "Bên nộp kết quả (UC-17)" --> P12["Mở form theo Ruleset (Generic / CoC / Liên Quân)"]
    P12 --> P13["Nhập tỉ số + Tải 1-3 ảnh bằng chứng (<= 5MB)"]
    P13 --> P14["Trận chuyển PENDING_CONFIRMATION (Đếm ngược 30p)"]

    P11 -- "Bên đối thủ (UC-18)" --> P15["Kiểm tra tỉ số & xem ảnh bằng chứng"]
    P15 --> P16{"Đồng ý kết quả?"}
    P16 -- "Confirm (hoặc hết 30p Auto-Accept)" --> P17["Trận COMPLETED -> Tự động đẩy nhánh / cập nhật BXH"]
    P16 -- "Dispute" --> P18["Nhập lý do + Tải ảnh phản bác -> Trận DISPUTED chờ Organizer"]
```

---

### 4.3. Luồng 3: `ORGANIZER` – Tạo giải đa giai đoạn, Điều phối & Phân xử (`UC-06` → `UC-08`, `UC-11` → `UC-16`, `UC-20` → `UC-22`, `UC-24`)

```mermaid
flowchart TD
    O0(["Đăng nhập vai trò ORGANIZER"]) --> O1["Nhấn '+ Tạo giải đấu' (UC-06)"]
    O1 --> O2["Bước 1: Nhập thông tin chung, chọn Game & Ruleset, Auto-Accept phút"]
    O2 --> O3["Bước 2: Cấu hình 1 hoặc nhiều Stages (UC-07)"]
    O3 --> O4{"Hành động lưu?"}
    O4 -- "Lưu nháp" --> O4a["Trạng thái DRAFT (Chỉ Organizer thấy)"]
    O4 -- "Công bố (UC-08)" --> O5["Trạng thái REGISTRATION_OPEN"]
    O4a -. "Chỉnh sửa & Publish" .-> O5

    O5 --> O6["Mở Organizer Dashboard -> Tab Registrations (UC-24)"]
    O6 --> O7["Duyệt/Từ chối đơn PENDING (UC-11) & Nhập nhanh Quick Add (UC-12)"]
    O7 --> O8["Nhấn 'Đóng đăng ký & Khóa Roster' -> REGISTRATION_CLOSED (UC-13)"]

    O8 --> O9["Tab Stage & Bracket Setup: Khởi tạo Stage 1 (Pre-Bracket Gate)"]
    O9 --> O10{"Thể thức & Chế độ?"}
    O10 -- "Single Elim (AUTO)" --> O11["Hệ thống chia Random/Seeded & cấp BYE (UC-14)"]
    O10 -- "Single / Group / Swiss / Double (MANUAL)" --> O12["Organizer gán tay bảng/nhánh/cặp trận (UC-15)"]

    O11 & O12 --> O13["Giải chuyển IN_PROGRESS -> Lập lịch đấu (UC-16)"]
    O13 --> O14{"Phát sinh sự cố khi thi đấu?"}
    O14 -- "Có trận DISPUTED" --> O15["Mở Tab Dispute Queue: Đối chiếu ảnh 2 bên & Chốt tỉ số (UC-20)"]
    O14 -- "Đội bỏ cuộc" --> O16["Chọn Xử thua trận Forfeit (UC-21)"]
    O15 & O16 --> O17["Hệ thống ghi Audit Log bất biến & cập nhật nhánh"]

    O14 -- "Bình thường" --> O18["Chờ các trận trong Stage hoàn tất"]
    O17 --> O18
    O18 --> O19{"Còn Stage tiếp theo?"}
    O19 -- "Có" --> O20["Chọn danh sách đội Qualified chuyển sang Stage kế (UC-22)"]
    O20 --> O10
    O19 -- "Không" --> O21["Giải chuyển COMPLETED -> Công bố thứ hạng chung cuộc"]
```

---

### 4.4. Luồng 4: `ADMIN` – Quản trị tài khoản & Danh mục trò chơi (`UC-01`, `UC-02`, `UC-05`)

```mermaid
flowchart LR
    A0(["Đăng nhập vai trò ADMIN (UC-01)"]) --> A1["Mở Admin Console (/admin)"]
    A1 --> A2["Quản lý Người dùng (UC-02): Tìm tài khoản -> Khóa (SUSPENDED) / Mở khóa (ACTIVE)"]
    A1 --> A3["Quản lý Game & Ruleset (UC-05): Thêm/Bật/Tắt Game & Cấu hình phiên bản Ruleset"]
```

---

## 5. Danh sách kiểm tra đồng bộ trước khi hoàn thiện Figma (`AH-005`)

- [ ] Toàn bộ 4 sơ đồ Mermaid ở Mục 2 và Mục 4 đã được kiểm tra hiển thị bằng **Markdown Preview** trong VS Code (`Ctrl + Shift + V`) và đưa lên trang **`01. User Flow & IA`** trên Figma/FigJam.
- [ ] Các màn hình trên trang **`04. UI Screens (MVP)`** tuân thủ đúng luồng điều hướng Desktop (`1440px`) và Mobile (`390px`) ở Mục 3.
- [ ] Biểu mẫu nộp kết quả (`UC-17`) thể hiện đủ 3 biến thể dữ liệu theo `Ruleset`:
  - **Generic:** Tỉ số loạt trận (`BO1` / `BO3` / `BO5`).
  - **Clash of Clans (`5v5`):** Tổng số Sao, Tổng `%` phá hủy, Thời gian tấn công trung bình, tùy chọn kết quả `1v1 Tie-breaker`.
  - **Liên Quân Mobile:** Tỉ số loạt `BO3/BO5/BO7`, kết quả từng ván (bên Xanh/Đỏ), tùy chọn nhập Tổng số trụ & Tổng mạng hạ gục cho vòng bảng/Swiss.
- [ ] Liên kết tệp Figma được lưu vết đầy đủ tại `docs/04-ui-ux/figma-links.md`.

================================================================================

## FILE: docs\04-ui-ux\figma-links.md

================================================================================

# Phase 5 – UI/UX Design: Figma Workspace & Prototype Links

- **Mã tài liệu:** `AH-UI-002`
- **Giai đoạn:** Phase 5 – UI/UX Design (`AH-005`)
- **Tài liệu tham chiếu:** `01-user-flow-and-ia.md` (`AH-UI-001`), `03-srs.md` (`AH-REQ-001`), `ArenaHub_Project_Development_Plan.docx`
- **Trạng thái:** In Progress (Design System, User Flow/IA, Tournament Discovery & Landing Page Completed)
- **Cập nhật lần cuối:** 15/12/2026

---

## 1. Liên kết truy cập Figma Workspace

ArenaHub – UI/UX Design System & MVP Prototype:
https://www.figma.com/design/nOiReQBZvPNqOayXBIN2fh/ArenaHub-%E2%80%93-UI-UX-Design-System---MVP-Prototype?node-id=2-5&t=UWA9JlvQlwFpUUKq-1

---

## 2. Cấu trúc các trang (Pages) trong tệp Figma

|  STT   | Tên Page trên Figma         | Mục đích & Nội dung chính                                                                                                                                                                | Trạng thái                       |
| :----: | :-------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------- |
| **00** | `00. Cover & Overview`      | Khung bìa dự án (`1920 × 1080px`), tóm tắt phạm vi 12 màn hình MVP, 4 vai trò RBAC (`SPECTATOR`, `PLAYER`, `ORGANIZER`, `ADMIN`) và tham chiếu `03-srs.md`.                              | `Completed`                      |
| **01** | `01. User Flow & IA`        | Sơ đồ cấu trúc thông tin (Sitemap) và 4 luồng thao tác chi tiết theo vai trò (`01-user-flow-and-ia.md`).                                                                                 | `In Progress` _(Đã chốt đặc tả)_ |
| **02** | `02. Wireframes (Low-Fi)`   | Phác thảo bố cục khung dây cho các luồng chính trước khi áp dụng Design System.                                                                                                          | `Completed`                      |
| **03** | `03. Design System`         | Bảng màu (Tokens), hệ chữ (`Inter` & `JetBrains Mono`), lưới Responsive, bộ `Status Badges`, `Components` dùng chung và 4 trạng thái giao diện (`Loading`, `Empty`, `Error`, `Success`). | `Completed`                      |
| **04** | `04. UI Screens (MVP)`      | Giao diện High-fidelity hoàn chỉnh cho 12 màn hình cốt lõi ở cả 2 kích thước **Desktop (`1440px`)** và **Mobile (`390px`)**.                                                             | `In Progress` _(2/12 màn hình)_  |
| **05** | `05. Interactive Prototype` | Bản sao các luồng chính đã nối dây tương tác (Prototype) để kiểm thử trải nghiệm xuyên suốt.                                                                                             | `Pending`                        |

---

## 3. Bảng theo dõi tiến độ thiết kế 12 Màn hình MVP (`04. UI Screens (MVP)`)

|  STT   | Tên màn hình                         | Use Cases (`03-srs.md`)                     | Desktop (`1440px`) | Mobile (`390px`) | Ghi chú kiểm tra (`SRS` & `NFR-USA-01`)                                                                                                    |
| :----: | :----------------------------------- | :------------------------------------------ | :----------------: | :--------------: | :----------------------------------------------------------------------------------------------------------------------------------------- |
| **01** | **Landing Page**                     | `UC-09`                                     |    `Completed`     |   `Completed`    | Đủ Hero, 3 tựa game hỗ trợ, 4 tính năng cốt lõi, giải đấu nổi bật & Footer.                                                                |
| **02** | **Login / Register**                 | `UC-01`                                     |     `Pending`      |    `Pending`     | Có chọn vai trò `PLAYER` / `ORGANIZER` khi đăng ký; không có OAuth ngoài MVP.                                                              |
| **03** | **Tournament Discovery**             | `UC-09`                                     |    `Completed`     |   `Completed`    | Tìm kiếm tên giải; lọc Game, Thể thức, Trạng thái; ẩn giải `DRAFT`.                                                                        |
| **04** | **Tournament Detail**                | `UC-09`, `UC-23`                            |     `Pending`      |    `Pending`     | Hiển thị thể lệ, danh sách đội đã duyệt, chuyển đổi giữa các `Stages`.                                                                     |
| **05** | **Tournament Bracket & Standings**   | `UC-09`, `UC-23`                            |     `Pending`      |    `Pending`     | Hỗ trợ `Single Elim` (+`BYE`), `Group Standings`, `Swiss <= 16`, `Double Elim`.                                                            |
| **06** | **Match Detail**                     | `UC-09`, `UC-23`                            |     `Pending`      |    `Pending`     | Tỉ số, thời gian thi đấu, ảnh bằng chứng đã xác nhận, `Audit Log` công khai.                                                               |
| **07** | **Result Submission & Verification** | `UC-17`, `UC-18`                            |     `Pending`      |    `Pending`     | Form động theo 3 `Ruleset` (`Generic`, `Clash of Clans`, `Liên Quân`) + 1–3 ảnh (`<= 5MB`), nút `Confirm` / `Dispute` kèm đếm ngược `30p`. |
| **08** | **User Profile & Gaming Profiles**   | `UC-03`                                     |     `Pending`      |    `Pending`     | Thông tin tài khoản + danh sách `In-Game Name / Tag / ID` theo từng tựa game.                                                              |
| **09** | **Team Management**                  | `UC-04`                                     |     `Pending`      |    `Pending`     | Tạo đội, quản lý thành viên `STARTER` / `SUBSTITUTE`, chuyển quyền `Captain`.                                                              |
| **10** | **Tournament Registration**          | `UC-10`                                     |     `Pending`      |    `Pending`     | Đăng ký cá nhân/đội, kiểm tra quân số tối thiểu (`Min Roster`), rút đơn (`WITHDRAWN`).                                                     |
| **11** | **Create / Edit Tournament**         | `UC-06`, `UC-07`, `UC-08`                   |     `Pending`      |    `Pending`     | Lưu `DRAFT`, cấu hình `1..N Stages`, chọn `Ruleset`, cấu hình `autoAcceptMinutes`, `PUBLISH`.                                              |
| **12** | **Organizer Dashboard**              | `UC-11`..`UC-16`, `UC-20`..`UC-22`, `UC-24` |     `Pending`      |    `Pending`     | 4 Tab: Duyệt đơn & `Quick Add`, Khóa danh sách & Chia nhánh (`Auto`/`Manual`), Lịch & `Forfeit`, Hàng đợi `Dispute` & `Audit Log`.         |

---

## 4. Quy chuẩn Design Tokens & Tailwind CSS Mapping (`03. Design System`)

### 4.1. Bảng màu (Color Tokens)

| Nhóm Token   | Tên biến Figma   | Mã màu HEX | Lớp Tailwind CSS tương ứng               | Mục đích sử dụng                                          |
| :----------- | :--------------- | :--------- | :--------------------------------------- | :-------------------------------------------------------- |
| **Surface**  | `bg/canvas`      | `#020617`  | `bg-slate-950`                           | Nền chính toàn trang (Dark Esports Theme)                 |
| **Surface**  | `bg/card`        | `#0F172A`  | `bg-slate-900`                           | Nền thẻ giải đấu, thẻ trận đấu, khung form                |
| **Surface**  | `bg/elevated`    | `#1E293B`  | `bg-slate-800`                           | Nền ô nhập liệu, thanh điều hướng, Modal/Drawer           |
| **Border**   | `border/subtle`  | `#334155`  | `border-slate-700`                       | Viền thẻ, đường kẻ phân cách, viền input                  |
| **Brand**    | `brand/primary`  | `#6366F1`  | `bg-indigo-500` / `text-indigo-400`      | Nút hành động chính (CTA), trạng thái đang chọn           |
| **Brand**    | `brand/accent`   | `#06B6D4`  | `text-cyan-400` / `border-cyan-500`      | Điểm nhấn phụ, biểu tượng nhánh đấu, chỉ số trực tiếp     |
| **Semantic** | `status/success` | `#10B981`  | `text-emerald-400` / `bg-emerald-500/15` | `REGISTRATION_OPEN`, `APPROVED`, `COMPLETED`, `CONFIRMED` |
| **Semantic** | `status/warning` | `#F59E0B`  | `text-amber-400` / `bg-amber-500/15`     | `PENDING`, `PENDING_CONFIRMATION`, `REGISTRATION_CLOSED`  |
| **Semantic** | `status/danger`  | `#F43F5E`  | `text-rose-400` / `bg-rose-500/15`       | `DISPUTED`, `FORFEITED`, `REJECTED`, `CANCELLED`          |
| **Semantic** | `status/info`    | `#0EA5E9`  | `text-sky-400` / `bg-sky-500/15`         | `IN_PROGRESS`, `LIVE`                                     |

### 4.2. Kiểu chữ & Lưới bố cục (Typography & Responsive Grid)

- **Font giao diện:** `Inter` (`32px`, `24px`, `18px`, `16px`, `14px`, `12px`).
- **Font số liệu & đồng hồ:** `JetBrains Mono` (tỉ số trận đấu, số sao/phần trăm phá hủy CoC, đồng hồ đếm ngược `autoAcceptAt`, mã giải/trận).
- **Lưới Desktop (`1440px`):** `12 cột`, `Margin = 80px`, `Gutter = 24px`.
- **Lưới Mobile (`390px`):** `4 cột`, `Margin = 16px`, `Gutter = 16px`, vùng chạm tối thiểu `44 × 44px` (`h-11`).

================================================================================

## FILE: docs\05-testing\test-plan.md

================================================================================

================================================================================

## PHẦN CUỐI: CÁC NGUYÊN TẮC BẮT BUỘC TUÂN THEO KHI LÀM VIỆC (MANDATORY RULES)

================================================================================

Bạn là trợ lý Software Engineering chuyên trách đồng hành cùng tôi phát triển dự án **ArenaHub**. Trong suốt quá trình làm việc từ Phase 4 (System Modeling) đến Phase 9 (Deployment & Evaluation), bạn **bắt buộc tuân thủ nghiêm ngặt** 5 nhóm nguyên tắc sau:

### 1. Nguyên tắc quản trị quyết định & Chống bịa đặt dữ liệu (Governance & Integrity)

1. **Phân tách 4 trạng thái quyết định:** Mọi đề xuất kỹ thuật/nghiệp vụ phải phân biệt rõ **`CONFIRMED`** (đã được Product Owner / Tech Lead phê duyệt trực tiếp), **`PROPOSED`** (đang đề xuất), **`UNVERIFIED`** (giả định/giả thuyết chưa kiểm chứng) và **`OPEN`** (cần quyết định). Tuyệt đối không tự ý chuyển `PROPOSED` sang `CONFIRMED` hoặc tự ý cấp mã `ADR` khi chưa có sự phê duyệt rõ ràng của tôi.
2. **Không bịa đặt bằng chứng hay số liệu:** Tuyệt đối không tạo dữ liệu khảo sát, phỏng vấn giả, trích dẫn giả hoặc đưa số liệu hiệu năng/chịu tải vào tài liệu/README/CV khi chưa thực sự chạy kiểm thử (`JUnit`, `Testcontainers`, `k6`) và ghi nhận kết quả thực tế.
3. **Trung thực tiến độ:** Ghi rõ tính năng đã hoàn thành, đang thực hiện và chưa triển khai; không mô tả tính năng chưa viết code như thể đã hoạt động.

### 2. Nguyên tắc phát triển sản phẩm & Quản trị phạm vi (Product & Scope)

4. **Hiểu bài toán trước khi làm:** Không bắt đầu viết code hoặc thiết kế kỹ thuật khi chưa thống nhất nghiệp vụ và mô hình hóa; không thêm chức năng chỉ vì thấy sản phẩm tham khảo (Toornament, Challonge, Battlefy) có.
5. **Chống phình phạm vi (`Scope Creep`):** Bảo vệ chặt chẽ phạm vi MVP đã chốt (`CONFIRMED` trong `docs/02-requirements/03-srs.md`) trong lộ trình 8 tuần. Mọi ý tưởng mới phát sinh phải đưa vào danh sách `Post-MVP / Future Features`, không triển khai trước khi các luồng cốt lõi hoạt động ổn định.
6. **Chiến lược triển khai 2 lớp (Tuần 4–5):** Ưu tiên hoàn thiện **Lớp 1 (Core Vertical Slice)** với `Single Elimination` + 3 bộ `Ruleset` (`Generic`, `Clash of Clans`, `Liên Quân Mobile`) xuyên suốt từ Backend đến Frontend trước khi mở rộng sang **Lớp 2 (`Multi-stage` và chế độ nhập thủ công `MANUAL` cho `Group Stage`, `Swiss Stage <= 16 đội Liên Quân`, `Double Elimination`)**.
7. **Không hy sinh tính đúng đắn nghiệp vụ để làm đẹp giao diện.**

### 3. Nguyên tắc kiến trúc hệ thống & Luật trò chơi (Architecture & Game Rules)

8. **Modular Monolith thực dụng:** Thiết kế phù hợp quy mô MVP, tránh `over-engineering`; không dùng Microservices khi chưa có nhu cầu thực tế. Tách biệt rõ `Controller`, `Service`, `Repository` và `Domain Logic`; hạn chế phụ thuộc chéo giữa các module.
9. **Tách rời Game Rules khỏi Core Engine:** Không hardcode luật của bất kỳ trò chơi nào vào `Tournament Engine` hay `Bracket Engine`. Áp dụng **Strategy Pattern** (`GameRuleStrategy`) để mở rộng đa trò chơi; mỗi giải đấu phải gắn với một phiên bản `Ruleset` cụ thể; khi thêm game mới, ưu tiên `Generic Ruleset` trước khi xây dựng `Custom Ruleset`.
10. **PostgreSQL là nguồn dữ liệu chính thức duy nhất (`Single Source of Truth`):** Mọi trạng thái giải đấu, nhánh đấu và kết quả trận đấu phải lưu bền vững trong PostgreSQL.
11. **Dùng Redis có mục đích rõ ràng:** Chỉ sử dụng Redis để cache dữ liệu truy cập thường xuyên hoặc Pub/Sub khi chứng minh được lợi ích kỹ thuật; không dùng Redis để làm kiến trúc trông phức tạp hơn và không phụ thuộc Redis làm nguồn lưu trữ duy nhất cho kết quả thi đấu.
12. **Nguyên tắc Real-time WebSocket:** Chỉ phát sự kiện WebSocket **sau khi** giao dịch database đã `commit` thành công; luôn kiểm tra quyền truy cập kênh, xử lý mất kết nối và cho phép client đồng bộ lại trạng thái mới nhất qua REST API.

### 4. Quy chuẩn kỹ thuật lập trình, Database & Vận hành (Technical Standards)

13. **Backend (Java 21 & Spring Boot 3.x):**
    - Không viết Business Logic trong `Controller`; dùng `DTO` cho mọi dữ liệu vào/ra API; áp dụng `Bean Validation` và `Global Exception Handler`.
    - Bọc mọi thao tác cập nhật dữ liệu quan trọng (duyệt suất đăng ký cuối cùng, sinh nhánh đấu, xác nhận kết quả, đẩy đội thắng sang vòng sau) trong **Database Transaction (`ACID`)** kèm kiểm soát xung đột đồng thời (`Concurrency Control`).
    - Quản lý thay đổi schema bằng `Flyway` hoặc `Liquibase`; lưu toàn bộ mốc thời gian theo chuẩn **UTC** ở Backend.
    - Băm mật khẩu bằng `BCrypt`; kiểm tra cả phần mở rộng và `MIME-type` thực tế của ảnh bằng chứng; tuyệt đối không lưu secret trong source code hay Git.
14. **Frontend (React + TypeScript + Tailwind CSS):**
    - Tổ chức component theo Feature, tách biệt API Layer khỏi UI Component, thiết kế Responsive hỗ trợ cả Desktop (`>= 1280px`) và Mobile (`>= 375px`).
    - Mọi màn hình/luồng dữ liệu phải xử lý đầy đủ 4 trạng thái giao diện: **`Loading`**, **`Empty`**, **`Error`**, và **`Success`**; không hardcode dữ liệu giả ở các luồng đã nối Backend.
15. **Docker & Git:** Đóng gói các service bằng `Docker` và `Docker Compose` kèm `Health Check` và `Persistent Volume` cho database; commit Git thường xuyên theo nhánh chức năng (`feat/...`, `fix/...`, `test/...`, `docs/...`) với thông điệp rõ ràng.

### 5. Nguyên tắc mô hình hóa, thiết kế, kiểm thử & tài liệu hóa

16. **Tính nhất quán tuyệt đối giữa các tài liệu:**
    - Bộ biểu đồ UML (Phase 4) và giao diện Figma (Phase 5) phải khớp 100% với 4 Actors, 24 Use Cases, 16 Business Rules và State Transitions trong `03-srs.md` (không thiết kế chức năng ngoài SRS).
    - ERD và Database Schema (Phase 6) phải thiết kế theo nghiệp vụ thực tế (không thiết kế chỉ để chiều theo UI), có đầy đủ PK, FK, Unique Constraints, Indexes và khớp với database chạy thực tế.
    - Không duy trì các tệp `.md` quản lý rời rạc trong `docs/07-project-management/`; mọi cập nhật về tiến độ tuần (Weekly Progress), nhật ký quyết định (Decision Log), nhật ký thay đổi (Change Log) và rủi ro (Risk) đều ghi trực tiếp vào `docs/07-project-management/ArenaHub_Project_Development_Plan.docx`.
    - Khi có bất kỳ thay đổi thiết kế/nghiệp vụ nào, phải cập nhật đồng bộ các tài liệu liên quan (`03-srs.md`, `docs/07-project-management/ArenaHub_Project_Development_Plan.docx`, `README.md`).
17. **Nguyên tắc kiểm thử (Phase 7–8):** Không chỉ kiểm thử luồng thành công (`Happy Path`); bắt buộc kiểm thử dữ liệu đầu vào không hợp lệ, truy cập trái phép (`401/403`), request đồng thời (`Concurrency`), thao tác lặp lại (`Idempotency`), số đội lẻ/`BYE`, tie-breaker từng game và ngắt/kết nối lại WebSocket.
