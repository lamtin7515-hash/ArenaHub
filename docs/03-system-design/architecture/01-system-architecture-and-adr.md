# Phase 6 – System Architecture & Architecture Decision Records (ADR)

- **Mã tài liệu:** AH-ARCH-001
- **Dự án:** ArenaHub – _Multi-game Community Tournament Management Platform_
- **Giai đoạn:** Phase 6 – System Architecture & Database Design (AH-006)
- **Phiên bản:** v1.1
- **Trạng thái:** CONFIRMED (ADR-001 → ADR-008 đã phê duyệt)
- **Cập nhật lần cuối:** 18/12/2026
- **Tài liệu tham chiếu:** `03-srs.md` (`AH-REQ-001`), `01-user-flow-and-ia.md`, `05-component-diagram.md`, `06-class-diagram.md`, `07-deployment-diagram.md`, `ArenaHub_Project_Development_Plan.docx`, `README.md`

---

## 1. Tổng quan Kiến trúc Hệ thống

ArenaHub được xây dựng theo kiến trúc **Modular Monolith** (Spring Boot 3.x / Java 21) kết hợp SPA Frontend (React + TypeScript + Tailwind CSS), **PostgreSQL** làm nguồn dữ liệu chính thức duy nhất (_Single Source of Truth_), **Redis** cho cache ngắn hạn/blacklist/rate limiting, và **Local Docker Volume** lưu trữ ảnh bằng chứng trận đấu.

```mermaid
flowchart LR
    Client["Browser / Mobile (React SPA)"]

    subgraph Edge["Docker Network: arenahub-net"]
        Nginx["arenahub-nginx (80/443)<br/>Reverse Proxy + TLS + WS Upgrade"]
        FE["arenahub-frontend<br/>React + TS + Tailwind (Static)"]
        BE["arenahub-backend (8080)<br/>Spring Boot 3.x / Java 21<br/>REST API + STOMP WebSocket + Scheduler"]
        PG[("arenahub-postgres (5432)<br/>Single Source of Truth")]
        RD[("arenahub-redis (6379)<br/>Cache / Blacklist / Rate Limit")]
        VOL[("evidence_data (Volume)<br/>Ảnh bằng chứng trận đấu")]
    end

    Client -- "HTTPS / WSS" --> Nginx
    Nginx -- "/" --> FE
    Nginx -- "/api/v1/* & /ws/*" --> BE
    BE -- "JDBC / JPA + Flyway" --> PG
    BE -- "Cache / Blacklist / RL" --> RD
    BE -- "LocalVolumeStorageService" --> VOL
```

### Nguyên tắc kiến trúc cốt lõi

1. **Modular Monolith thực dụng:** Không tách Microservices trong phạm vi MVP; tách ranh giới module rõ ràng để dễ bảo trì và mở rộng về sau.
2. **PostgreSQL là Single Source of Truth:** Toàn bộ trạng thái giải đấu, nhánh đấu, bảng xếp hạng, kết quả trận đấu, bằng chứng metadata và `Audit Log` lưu bền vững trong PostgreSQL.
3. **Tách rời Game Rules khỏi Core Engine:** Không hardcode luật Clash of Clans hoặc Liên Quân Mobile vào Tournament/Bracket/Match Engine; dùng **Strategy Pattern** (`GameRuleStrategy`).
4. **Real-time nhất quán:** Sự kiện WebSocket (STOMP) chỉ phát **sau khi** giao dịch database commit thành công (`AFTER_COMMIT`); client tự động gọi bù REST API khi kết nối lại.
5. **Bảo mật & toàn vẹn dữ liệu:** Mọi thao tác ghi quan trọng bọc trong `@Transactional`, kiểm tra xác thực (Authentication), phân quyền vai trò (RBAC) và quyền sở hữu tài nguyên (Authorization).

---

## 2. Cấu trúc Modular Monolith (10 Modules & 4 Tầng nội bộ)

Giữ nguyên đúng **10 module** theo `05-component-diagram.md`, tuyệt đối **không phụ thuộc vòng (no circular dependencies)**:

| Module             | Package                     | Trách nhiệm chính                                                                                                                                                 | Bảng DB sở hữu                                              |
| :----------------- | :-------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------- |
| **`auth`**         | `com.arenahub.auth`         | Đăng ký, đăng nhập, cấp/xoay vòng/thu hồi JWT & Refresh Cookie, Redis blacklist, CSRF/Origin check cho `/auth/refresh`.                                           | `refresh_tokens`                                            |
| **`user`**         | `com.arenahub.user`         | Hồ sơ cá nhân, quản lý `user_roles`, khóa/mở khóa tài khoản (`ACTIVE`/`SUSPENDED`), đa hồ sơ `PlayerGamingProfile`.                                               | `users`, `user_roles`, `player_gaming_profiles`             |
| **`team`**         | `com.arenahub.team`         | Tạo đội, mời/thêm thành viên (`STARTER`/`SUBSTITUTE`), chuyển quyền `Captain`, khóa đội (`ADMIN`).                                                                | `teams`, `team_members`                                     |
| **`game`**         | `com.arenahub.game`         | Danh mục trò chơi và quản lý phiên bản `GameRuleset` (`GENERIC-V1`, `COC-5V5-V1`, `AOV-PRO-V1`).                                                                  | `games`, `game_rulesets`                                    |
| **`gamerules`**    | `com.arenahub.gamerules`    | Interface `GameRuleStrategy`, 3 cài đặt chiến lược, validator `metrics_json`, so sánh tie-breaker và kiểm tra roster theo ruleset.                                | _(Không có bảng riêng)_                                     |
| **`tournament`**   | `com.arenahub.tournament`   | Vòng đời giải đấu (`DRAFT` → `COMPLETED`/`CANCELLED`), cấu hình đa giai đoạn (`TournamentStage`), khám phá/lọc công khai.                                         | `tournaments`, `tournament_stages`                          |
| **`registration`** | `com.arenahub.registration` | Đăng ký cá nhân/đội, duyệt/từ chối (`AUTO`/`MANUAL`), `Quick Add`, rút đơn, snapshot & khóa roster (`REGISTRATION_CLOSED`).                                       | `tournament_entries`, `registration_roster_members`         |
| **`bracket`**      | `com.arenahub.bracket`      | Pre-Bracket State Gate, sinh nhánh Single Elim (`AUTO`: Random/Seeded + `BYE`), khởi tạo `MANUAL` (Single/Group/Swiss/Double), tính BXH & chuyển Stage.           | `stage_participants` _(cập nhật trên `matches`)_            |
| **`match`**        | `com.arenahub.match`        | Lập lịch trận, nộp/xác nhận/khiếu nại kết quả, scheduler `Auto-Accept`, phân xử `Dispute`, `Forfeit`, `Reset`, `LocalVolumeStorageService`, `Audit Log` bất biến. | `matches`, `match_results`, `match_evidences`, `audit_logs` |
| **`notification`** | `com.arenahub.notification` | Lắng nghe domain events ở pha `AFTER_COMMIT`, kiểm tra quyền kênh STOMP (`ChannelInterceptor`) và phát System Events thời gian thực.                              | _(Không có bảng riêng ở MVP)_                               |

### Phân tầng nội bộ trong mỗi module

```text
com.arenahub.<module>/
├── api/             # REST Controller, Request/Response DTO, Bean Validation, Mapper
├── application/     # Use-case Service, @Transactional boundary, Domain Event Publisher
├── domain/          # JPA Entity / Domain Model, Business Rules, Strategy, Repository Interface
└── infrastructure/  # Spring Data JPA Impl, Redis adapter, Storage adapter, STOMP / Scheduler
```

### Quy tắc phụ thuộc một chiều (tránh vòng lặp)

- `gamerules` không phụ thuộc `tournament`, `registration`, `bracket`, `match`.
- `notification` chỉ nhận event qua Spring `ApplicationEvent` (`@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`), các module nghiệp vụ không gọi trực tiếp `SimpMessagingTemplate`.
- `match` gọi interface/port ở `bracket` hoặc phát event nội bộ để đẩy đội thắng và cập nhật BXH trong cùng giao dịch ACID khi kết quả được chốt.
- Controller chỉ làm nhiệm vụ điều phối HTTP, kiểm tra Validation và gọi Service; không chứa business logic.

---

## 3. Cơ chế Kỹ thuật Trọng tâm

### 3.1. Strategy Pattern cho Luật trò chơi (`ADR-001`)

- Interface `GameRuleStrategy` cung cấp các hợp đồng:
  - `supports(String strategyKey)`
  - `validateRoster(TournamentRulesetConfig config, RosterSnapshot snapshot)`
  - `validateResultPayload(TournamentStage stage, JsonNode metricsJson, Integer scoreA, Integer scoreB)`
  - `determineWinner(TournamentStage stage, MatchResultPayload payload)`
  - `compareStandings(StandingsRow a, StandingsRow b, TournamentStage stage)`
- 3 class triển khai chuẩn (thống nhất tiếng Anh):
  - `GenericRuleStrategy` (`strategy_key = 'GENERIC'`)
  - `ClashOfClansRuleStrategy` (`strategy_key = 'CLASH_OF_CLANS'`)
  - `ArenaOfValorRuleStrategy` (`strategy_key = 'ARENA_OF_VALOR'`)

### 3.2. Giao dịch & Kiểm soát đồng thời (`ADR-002`)

- **Optimistic Locking (`@Version`):** Áp dụng cho `teams`, `tournaments`, `tournament_entries`, `matches`, `match_results`; trả HTTP `409 Conflict` khi hai request ghi đè cùng bản ghi.
- **Pessimistic Locking (`SELECT ... FOR UPDATE`):** Khóa hàng `tournaments` khi duyệt suất đăng ký cuối cùng (`UC-10`/`UC-11`), `Quick Add` (`UC-12`) hoặc khóa đăng ký (`UC-13`) để chặn vượt `max_participants` và lệch Pre-Bracket State Gate.
- **Job nền `Auto-Accept` (`UC-19`):** Quét bảng `matches` theo partial index `(auto_accept_at) WHERE status = 'PENDING_CONFIRMATION' AND auto_accept_at IS NOT NULL` bằng `SELECT ... FROM matches ... FOR UPDATE SKIP LOCKED` để an toàn khi chạy nhiều instance backend.

### 3.3. Phạm vi sử dụng Redis (`ADR-003`)

- **Cache ngắn hạn (`30–60s`):** Chỉ cache response đọc nhiều công khai (chi tiết giải `PUBLISHED`, nhánh đấu, BXH bảng đấu); xóa cache ngay ở pha `AFTER_COMMIT` sau khi dữ liệu cập nhật.
- **Blacklist Refresh Token / Thu hồi phiên:** Phối hợp cùng cột `users.token_version` và bảng `refresh_tokens`.
- **Rate Limiting:** Giới hạn tần suất đăng nhập, đăng ký, nộp kết quả và upload ảnh bằng chứng.
- **Ngoài phạm vi MVP:** Không dùng Redis Sorted Set cho bảng xếp hạng (`FEAT-FUT-05` deferred); không dùng Redis làm nơi lưu duy nhất cho kết quả thi đấu.

### 3.4. Giao tiếp thời gian thực WebSocket STOMP (`ADR-004`)

- **Kênh phát (System Events thuần):**
  - Công khai (theo giải): `/topic/tournaments/{tournamentId}` — phát cập nhật tỉ số, trạng thái trận, tiến trình nhánh, BXH, trạng thái giải/stage (`state_version` đi kèm payload).
  - Riêng tư (theo người dùng): `/user/queue/match-events` — phát sự kiện liên quan trực tiếp đến đơn đăng ký, trận chờ xác nhận/khiếu nại của chính người dùng.
- **Bảo mật kênh (`ChannelInterceptor`):** Xác thực JWT khi `CONNECT` (nếu có); với giải `DRAFT`, chặn tuyệt đối mọi kết nối `SUBSCRIBE` không phải `ORGANIZER` chủ giải hoặc `ADMIN`.
- **Đồng bộ sau mất mạng (`FR-RTIM-02`):** Payload luôn mang `stateVersion` của giải. Khi client `RECONNECT` hoặc phát hiện nhảy số `stateVersion`, client tự động gọi bù REST API (`GET /api/v1/tournaments/{tournamentId}`) và làm mới TanStack Query cache.
- **Không lưu bảng `notifications` trong MVP:** Chỉ phát sự kiện tức thì; khả năng mở rộng đăng thông báo thủ công (`tournament_announcements`) hoặc hộp thư chuông (`notifications`) ở Post-MVP hoàn toàn tách biệt qua migration Flyway mới mà không sửa bảng lõi.

### 3.5. Xác thực, Phân quyền & Bảo mật API (`ADR-005`)

- **Access Token (JWT):** Thời hạn `15 phút`, gửi qua header `Authorization: Bearer <token>`, chứa `sub` (`userId`), `roles`, `tokenVersion`.
- **Refresh Token:** Thời hạn `7 ngày`, lưu hash (`SHA-256`) trong bảng `refresh_tokens`, truyền qua `HttpOnly` Cookie (`SameSite=Lax`/`Strict`).
  - Cờ `Secure`: `false` ở profile `dev` (HTTP localhost), bắt buộc `true` ở profile `prod` (HTTPS).
  - Kiểm tra `Origin` (và token CSRF tùy cấu hình) bắt buộc trên endpoint `/auth/refresh`.
- **Mô hình vai trò `user_roles` (N–N):** Tài khoản mới mặc định có `PLAYER`; người dùng được phép chọn/tự cấp ngay `ORGANIZER` (không qua bước duyệt ADMIN ở MVP); tuyệt đối **chặn tự gán `ADMIN`** ở Service.
- **Chặn xung đột lợi ích:** `ORGANIZER` vẫn có thể tham gia giải khác với vai trò `PLAYER`, nhưng hệ thống chặn đăng ký hoặc nằm trong roster của giải do chính mình tổ chức.
- **Hiệu lực khóa tài khoản tức thì:** Mọi API thay đổi dữ liệu kiểm tra trạng thái `ACTIVE` và đối chiếu `token_version` trong DB; khi `ADMIN` chuyển tài khoản sang `SUSPENDED`, mọi thao tác ghi bị chặn ngay (`401`/`403`) không chờ JWT hết hạn.
- **Mật khẩu:** Băm bằng `BCrypt` (`NFR-SEC-01`); không lưu secret/key trong Git, nạp qua biến môi trường.

### 3.6. Lưu trữ Ảnh bằng chứng (`ADR-006`)

- **Dịch vụ:** `LocalVolumeStorageService` lưu trên Docker volume `evidence_data` (nằm ngoài public web root, không cho Nginx serve trực tiếp).
- **Kiểm soát upload:** `1–3` tệp/lần nộp, chỉ chấp nhận `JPG`/`PNG`/`WEBP`, dung lượng `≤ 5MB` (`5,242,880 bytes`)/tệp.
- **Xác thực định dạng:** Kiểm tra đồng thời phần mở rộng + **magic bytes thuần** (chữ ký nhị phân FF D8 FF cho JPEG, 89 50 4E 47 cho PNG, RIFF....WEBP cho WEBP) — **không** kéo dependency Apache Tika.
- **Đổi tên & dọn rác:** Đặt tên tệp mới bằng `UUID` (ngăn path traversal và trùng tên); đăng ký hook `TransactionSynchronization.afterCompletion(STATUS_ROLLED_BACK)` để xóa tệp vừa ghi nếu giao dịch DB bị rollback.
- **Kiểm soát truy cập xem ảnh:** Ảnh đi qua endpoint có kiểm tra quyền — chặn truy cập ảnh thuộc giải `DRAFT` hoặc ảnh của bản nộp đang trong tranh chấp chưa công bố (chỉ chủ giải, hai bên liên quan và `ADMIN` được xem).

---

## 4. Hồ sơ Quyết định Kiến trúc (ADR-001 → ADR-008)

| Mã            | Tiêu đề                                     | Vấn đề cần giải quyết                                                                    | Phương án đã cân nhắc                                                                                                        | Quyết định chọn & Lý do                                                                                                                                                                                                                                                                                      | Tác động                                                                                                                             | Trạng thái    |
| :------------ | :------------------------------------------ | :--------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------- | :------------ |
| **`ADR-001`** | **Strategy Pattern & Versioned Ruleset**    | Tách luật riêng của từng game khỏi Core Engine, tránh if/else cứng.                      | (a) Hardcode trong Service; (b) Strategy Pattern + JSONB versioned; (c) External Rule Engine (Drools).                       | Chọn **(b)** `GameRuleStrategy` + `JSONB` theo phiên bản ruleset; thống nhất tên tiếng Anh **`ArenaOfValorRuleStrategy`**, `ClashOfClansRuleStrategy`, `GenericRuleStrategy`. Gọn nhẹ, mở rộng dễ, đáp ứng `NFR-SCA-01`.                                                                                     | Module `gamerules`, `game`, `match`; cần đồng bộ lại tên `LienQuanRuleStrategy` trong `06-class-diagram.md`.                         | **CONFIRMED** |
| **`ADR-002`** | **Giao dịch & Đồng thời**                   | Chống duyệt vượt `max_participants`, ghi đè tỉ số đồng thời, chạy lặp job `Auto-Accept`. | (a) Không khóa; (b) Chỉ `@Version`; (c) Kết hợp `@Version` + `FOR UPDATE` + `FOR UPDATE SKIP LOCKED`.                        | Chọn **(c)**: `@Version` (`409 Conflict`), `SELECT ... FOR UPDATE` cho thao tác tranh chấp suất cuối/khóa danh sách, `FOR UPDATE SKIP LOCKED` cho Scheduler `Auto-Accept`.                                                                                                                                   | Toàn bộ thao tác ghi trong `registration`, `bracket`, `match`; yêu cầu index tương ứng.                                              | **CONFIRMED** |
| **`ADR-003`** | **Phạm vi Redis**                           | Dùng Redis hiệu quả, tránh over-engineering và lệch nguồn sự thật.                       | (a) Bỏ Redis; (b) Redis cho BXH Sorted Set + Session + Cache; (c) Redis giới hạn cho Cache ngắn + Blacklist + Rate Limit.    | Chọn **(c)**: PostgreSQL là Single Source of Truth; Redis chỉ cache `30–60s` (xóa `AFTER_COMMIT`), blacklist Refresh Token, Rate Limiting. Không dùng Sorted Set cho BXH.                                                                                                                                    | Docker Compose giữ `arenahub-redis`; Backend vẫn chạy an toàn nếu cần fallback cache.                                                | **CONFIRMED** |
| **`ADR-004`** | **WebSocket (STOMP) & System Events thuần** | Đồng bộ real-time < 1s, không đẩy trạng thái rollback, kiểm soát phạm vi MVP.            | (a) Polling REST; (b) STOMP + bảng `notifications` & `tournament_announcements`; (c) STOMP chỉ bắn System Events thuần.      | Chọn **(c)**: `/topic/tournaments/{tournamentId}` + `/user/queue/match-events`, phát `AFTER_COMMIT`, `ChannelInterceptor` xác thực JWT/chặn `DRAFT`, reconnect gọi bù REST. Không tạo bảng thông báo ở MVP.                                                                                                  | Giảm độ phức tạp schema MVP; Post-MVP thêm `tournament_announcements` hoặc `notifications` bằng migration riêng không chạm bảng lõi. | **CONFIRMED** |
| **`ADR-005`** | **Auth JWT + Cookie & `user_roles`**        | Bảo mật phiên, hỗ trợ 1 người vừa chơi vừa tạo giải, khóa tài khoản tức thì.             | (a) Chỉ 1 cột `users.role`; (b) Server-side Session; (c) JWT `15m` + HttpOnly Refresh Cookie `7d` + bảng `user_roles` (N–N). | Chọn **(c)**: Tự cấp `ORGANIZER` (chặn tự đăng ký giải của mình, chặn tự chọn `ADMIN`); kiểm tra `ACTIVE`/`token_version` ở API ghi; cờ `Secure` theo profile `dev`/`prod`; kiểm tra `Origin`/CSRF cho `/auth/refresh`.                                                                                      | Bảng `users`, `user_roles`, `refresh_tokens`; interceptor bảo mật ở API & STOMP.                                                     | **CONFIRMED** |
| **`ADR-006`** | **Lưu trữ ảnh bằng chứng**                  | Lưu 1–3 ảnh (`≤ 5MB`), an toàn bảo mật, chi phí thấp cho triển khai demo.                | (a) Cloud S3/Cloudinary; (b) MinIO container; (c) `LocalVolumeStorageService` + magic bytes thuần.                           | Chọn **(c)**: Volume `evidence_data`, đổi tên `UUID`, `JPG`/`PNG`/`WEBP` kiểm tra magic bytes thuần (bỏ Apache Tika), dọn rác khi rollback, API proxy chặn `DRAFT`/tranh chấp chưa công bố.                                                                                                                  | Không cần dịch vụ bên thứ ba; giao diện `EvidenceStorageService` dễ đổi sang S3/MinIO ở Post-MVP.                                    | **CONFIRMED** |
| **`ADR-007`** | **Database Migration & Swiss Stage**        | Quản lý tiến hóa schema PostgreSQL chặt chẽ; kiểm soát tổ hợp Swiss Stage.               | (a) Hibernate `ddl-auto`; (b) Liquibase XML/YAML; (c) Flyway SQL thuần.                                                      | Chọn **(c)** **Flyway** với SQL thuần PostgreSQL (`JSONB`, `CHECK`, `TIMESTAMPTZ` UTC). **Swiss Stage** Liên Quân Mobile khóa 2 cấu hình chuẩn: `N = 16` (`3W/3L`) và `N = 8` (`2W/2L`).                                                                                                                     | Tắt `ddl-auto=update` (dùng `validate`); cần ghi chú đồng bộ `BR-09`/`BR-10` trong `03-srs.md`.                                      | **CONFIRMED** |
| **`ADR-008`** | **Kiến trúc Frontend & Hạ tầng**            | Chuẩn hóa cấu trúc SPA, trạng thái server, validate biểu mẫu và đóng gói 1 lệnh.         | (a) Redux + Axios thủ công; (b) Feature-sliced + TanStack Query + Zod/RHF.                                                   | Chọn **(b)**: React + TS + Tailwind (`src/features/{auth,tournaments,teams,matches,organizer,profile,admin}`), TanStack Query (4 trạng thái Loading/Empty/Error/Success + invalidate qua WS), Zod + React Hook Form; `docker-compose.yml` giữ PostgreSQL, Redis, Nginx kèm Health Check & Persistent Volume. | Dễ tách code theo tính năng, giảm boilerplate state, khớp `NFR-USA-01` & `NFR-AVA-01`.                                               | **CONFIRMED** |

---

## 5. Kiến trúc Frontend & Hạ tầng Triển khai (`ADR-008`)

### 5.1. Tổ chức thư mục Frontend (Feature-Sliced)

```text
src/
├── app/            # Router, QueryClientProvider, WebSocketProvider, ErrorBoundary
├── features/
│   ├── auth/       # Login, Register, Token refresh interceptor
│   ├── tournaments/# Discovery, Detail, Bracket/Standings view
│   ├── teams/      # Team list, Detail, Roster management
│   ├── matches/    # Match Detail, Result Submission & Verification (dynamic by Ruleset)
│   ├── organizer/  # Create/Edit Tournament (Draft/Publish), 4-tab Dashboard
│   ├── profile/    # User Profile & Multi-game Gaming Profiles
│   └── admin/      # User Management (ACTIVE/SUSPENDED), Game & Ruleset Catalog
└── shared/
    ├── api/        # Axios instance, standard ErrorResponse parser
    ├── components/ # Button, Modal, Drawer, Table, Skeleton, EmptyState, ErrorState
    ├── hooks/      # useStompSubscription, useDebounce, useCountdown
    ├── types/      # Shared DTO TypeScript interfaces
    └── utils/      # Timezone formatter (UTC -> tournament.timezone), file validation
```

### 5.2. Hạ tầng Docker Compose (`docker-compose.yml`)

| Service                 | Vai trò                                                  | Port nội bộ / Host | Volume           | Health Check           |
| :---------------------- | :------------------------------------------------------- | :----------------- | :--------------- | :--------------------- |
| **`arenahub-nginx`**    | Reverse proxy, SSL termination, upgrade header WebSocket | `80/443`           | Config read-only | `nginx -t` / HTTP ping |
| **`arenahub-frontend`** | Static SPA build (React + Vite)                          | nội bộ `80`        | —                | HTTP `/` `200 OK`      |
| **`arenahub-backend`**  | Spring Boot 3.x (REST + STOMP + Scheduler)               | nội bộ `8080`      | `evidence_data`  | `/actuator/health`     |
| **`arenahub-postgres`** | PostgreSQL (Single Source of Truth)                      | nội bộ `5432`      | `pg_data`        | `pg_isready`           |
| **`arenahub-redis`**    | Cache ngắn, blacklist, rate limiting                     | nội bộ `6379`      | `redis_data`     | `redis-cli ping`       |

---

## 6. Danh mục Tài liệu Cần Đồng bộ (Nguyên tắc 16)

- **`06-class-diagram.md`:** Đổi tên `LienQuanRuleStrategy` → `ArenaOfValorRuleStrategy` theo `ADR-001`.
- **`03-srs.md`:** Bổ sung ghi chú phạm vi cấu hình Swiss Stage chuẩn (`N = 16: 3W/3L`, `N = 8: 2W/2L`) tại `BR-09`/`BR-10` theo `ADR-007`; đồng bộ ghi chú tự cấp `ORGANIZER` (không qua duyệt ADMIN) và không lưu bảng `notifications` ở MVP.
- **`07-deployment-diagram.md`:** Chuyển trạng thái `arenahub-nginx` và `arenahub-redis` từ `PROPOSED` → `CONFIRMED`.
- **`ArenaHub_Project_Development_Plan.docx` & `README.md`:** Cập nhật Decision Log (`ADR-001` → `ADR-008`), Change Log và trạng thái `AH-006`.
