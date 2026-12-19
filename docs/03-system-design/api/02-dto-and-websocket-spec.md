# Phase 6 – DTO Specification, Error Contract & WebSocket (STOMP)

- **Mã tài liệu:** AH-API-002
- **Dự án:** ArenaHub – _Multi-game Community Tournament Management Platform_
- **Giai đoạn:** Phase 6 – System Architecture & Database Design (AH-006)
- **Phiên bản:** v1.0
- **Trạng thái:** CONFIRMED
- **Cập nhật lần cuối:** 18/12/2026
- **Tài liệu tham chiếu:** `01-rest-api-specification.md` (`AH-API-001`), `01-system-architecture-and-adr.md` (`ADR-001` → `ADR-008`), `01-erd-and-database-schema.md` (`AH-DB-001`), `SD-01` → `SD-06`

---

## 1. Cấu trúc Phản hồi & Xử lý Lỗi Chuẩn (Global Exception Handler)

### 1.1. Phân trang chuẩn (`PageResponse<T>`)

```json
{
  "content": [],
  "page": 0,
  "size": 20,
  "totalElements": 42,
  "totalPages": 3,
  "last": false
}
```

### 1.2. Cấu trúc lỗi chuẩn (`ErrorResponse`)

```json
{
  "timestamp": "2026-12-20T13:05:12.431Z",
  "status": 409,
  "errorCode": "TOURNAMENT_FULL",
  "message": "Giải đấu đã đạt số lượng người/đội tham gia tối đa.",
  "path": "/api/v1/tournaments/8e4b.../entries",
  "traceId": "c1f9a2d3-8b42-4e77-92f1-0e61d3a8d111",
  "fieldErrors": []
}
```

Khi lỗi validation (`400`), `fieldErrors` chứa danh sách chi tiết:

```json
[
  {
    "field": "autoAcceptMinutes",
    "rejectedValue": 5,
    "message": "phải nằm trong khoảng 15 đến 120 phút"
  }
]
```

### 1.3. Bảng mã lỗi nghiệp vụ chuẩn (`errorCode`)

| HTTP      | `errorCode`                                                              | Nguyên nhân / BR tương ứng                                                                                                                                          |
| :-------- | :----------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **`400`** | `VALIDATION_ERROR`                                                       | Sai Bean Validation / Zod schema, `metrics_json` sai mẫu ruleset (`BR-12`, `BR-13`, `BR-14`).                                                                       |
| **`400`** | `EVIDENCE_COUNT_INVALID`                                                 | Không đủ `1–3` ảnh bằng chứng khi nộp kết quả/khiếu nại (`BR-15`).                                                                                                  |
| **`400`** | `SWISS_CONFIG_INVALID`                                                   | Chọn `SWISS_STAGE` cho game khác `ARENA_OF_VALOR` hoặc khác `N=16 (3W/3L)` / `N=8 (2W/2L)` (`BR-09`, `ADR-007`).                                                    |
| **`400`** | `ROSTER_SIZE_INVALID`                                                    | Đội thiếu `minStarters` hoặc vượt `maxStarters`/`maxSubstitutes` (`BR-03`, `BR-14`).                                                                                |
| **`401`** | `UNAUTHENTICATED` / `TOKEN_EXPIRED` / `INVALID_CREDENTIALS`              | Thiếu JWT, JWT/Refresh hết hạn hoặc bị blacklist, sai email/mật khẩu.                                                                                               |
| **`403`** | `ACCESS_DENIED` / `USER_SUSPENDED` / `ORGANIZER_SELF_REGISTER_FORBIDDEN` | Không đủ vai trò/quyền sở hữu, tài khoản bị khóa (`ADR-005`), Organizer đăng ký giải của chính mình (`ADR-005`).                                                    |
| **`404`** | `RESOURCE_NOT_FOUND`                                                     | Không tìm thấy tài nguyên (hoặc giải `DRAFT` khi người xem không có quyền).                                                                                         |
| **`409`** | `OPTIMISTIC_LOCK_CONFLICT`                                               | Xung đột `@Version` khi ghi đồng thời (`ADR-002`). Client cần tải lại dữ liệu mới nhất.                                                                             |
| **`409`** | `DUPLICATE_REGISTRATION`                                                 | Đã tồn tại đơn `PENDING`/`APPROVED` trong giải (`BR-01`).                                                                                                           |
| **`409`** | `PLAYER_ALREADY_IN_OTHER_TEAM`                                           | Thành viên đã nằm trong roster đội khác cùng giải (`BR-02`).                                                                                                        |
| **`409`** | `TOURNAMENT_FULL`                                                        | Đã đạt `maxParticipants` (kiểm soát bằng `SELECT ... FOR UPDATE`).                                                                                                  |
| **`409`** | `INVALID_STATE_TRANSITION`                                               | Sai trạng thái `SM-02`..`SM-05` (ví dụ: sinh nhánh khi chưa `REGISTRATION_CLOSED`, nộp lại trận `COMPLETED`/`FORFEITED` – `BR-16`, rút đơn sau khi khóa – `BR-04`). |
| **`409`** | `MATCH_RESET_BLOCKED`                                                    | Trận tiếp theo ở nhánh đã bắt đầu có kết quả hoàn tất/tranh chấp nên không thể reset.                                                                               |
| **`413`** | `FILE_TOO_LARGE`                                                         | Ảnh vượt `5MB` (`5,242,880 bytes`) hoặc vượt tổng giới hạn multipart request (`16MB`).                                                                              |
| **`415`** | `UNSUPPORTED_MEDIA_TYPE`                                                 | Sai định dạng mở rộng hoặc chữ ký **magic bytes** không phải `JPG`/`PNG`/`WEBP` (`ADR-006`).                                                                        |
| **`429`** | `RATE_LIMIT_EXCEEDED`                                                    | Vượt hạn mức Redis Rate Limit (kèm header `Retry-After`).                                                                                                           |
| **`500`** | `INTERNAL_SERVER_ERROR`                                                  | Lỗi hệ thống ngoài dự kiến (không lộ stack trace ra client).                                                                                                        |

---

## 2. Đặc tả Request & Response DTO Trọng tâm

### 2.1. Authentication (`auth`)

**`RegisterRequestDTO`:**

```json
{
  "username": "minh_esports", // @NotBlank @Size(3..50) @Pattern("^[a-zA-Z0-9_.-]+$")
  "email": "minh@example.com", // @NotBlank @Email @Size(max=255)
  "password": "StrongPassword@123", // @NotBlank @Size(min=8, max=72)
  "displayName": "Minh Nguyen", // @NotBlank @Size(max=100)
  "registerAsOrganizer": false // optional, default false (KHÔNG có trường roles nhận ADMIN)
}
```

**`AuthResponseDTO` (`SD-01`):**

```json
{
  "accessToken": "eyJhbGciOi...",
  "tokenType": "Bearer",
  "expiresIn": 900,
  "user": {
    "id": "b1a7...",
    "username": "minh_esports",
    "email": "minh@example.com",
    "displayName": "Minh Nguyen",
    "avatarUrl": null,
    "roles": ["PLAYER", "ORGANIZER"],
    "status": "ACTIVE"
  }
}
```

### 2.2. Tournament & Multi-Stage (`tournament`)

**`CreateTournamentRequestDTO` (`UC-06`, `UC-07`, `UC-08`):**

```json
{
  "name": "ArenaHub AoV Community Cup #1", // @NotBlank @Size(3..150)
  "gameId": "1111...", // @NotNull UUID
  "rulesetId": "2222...", // @NotNull UUID
  "description": "Giải cộng đồng mùa đông", // optional
  "rulesSummary": "Áp dụng luật AOV-PRO-V1", // optional
  "participationType": "TEAM", // INDIVIDUAL | TEAM
  "maxParticipants": 16, // @Min(2)
  "approvalMode": "MANUAL", // AUTO | MANUAL
  "registrationOpenAt": "2026-12-20T01:00:00Z",
  "registrationCloseAt": "2026-12-25T15:00:00Z",
  "startAt": "2026-12-26T07:00:00Z",
  "endAt": "2026-12-27T13:00:00Z",
  "timezone": "Asia/Ho_Chi_Minh", // optional, default Asia/Ho_Chi_Minh
  "autoAcceptMinutes": 30, // @Min(15) @Max(120), default 30 (BR-15)
  "publishImmediately": false, // true -> DRAFT rồi PUBLISH trong 1 giao dịch
  "stages": [
    {
      "stageOrder": 1,
      "name": "Vòng Swiss",
      "format": "SWISS_STAGE", // SINGLE_ELIMINATION | DOUBLE_ELIMINATION | GROUP_STAGE | SWISS_STAGE
      "setupMode": "MANUAL", // AUTO (chỉ SINGLE_ELIMINATION) | MANUAL
      "seedingMode": null, // RANDOM | SEEDED (khi AUTO)
      "bestOf": 3, // 1 | 3 | 5 | 7
      "pointsPerWin": 3,
      "useGameDiff": true,
      "groupCount": null,
      "teamsPerGroup": null,
      "roundRobinLegs": null,
      "advancingCount": 8,
      "swissTeamCount": 16, // 16 (3W/3L) | 8 (2W/2L) – ADR-007
      "winsToQualify": 3,
      "lossesToEliminate": 3
    },
    {
      "stageOrder": 2,
      "name": "Playoffs",
      "format": "SINGLE_ELIMINATION",
      "setupMode": "AUTO",
      "seedingMode": "SEEDED",
      "bestOf": 5,
      "pointsPerWin": 3,
      "useGameDiff": true
    }
  ]
}
```

**`TournamentDetailResponseDTO` (dùng cả khi REST Resync sau STOMP reconnect):**

```json
{
  "id": "8e4b...",
  "organizer": { "id": "b1a7...", "displayName": "Minh Nguyen" },
  "game": {
    "id": "1111...",
    "code": "ARENA_OF_VALOR",
    "name": "Liên Quân Mobile",
    "slug": "arena-of-valor"
  },
  "ruleset": {
    "id": "2222...",
    "code": "AOV-PRO-V1",
    "strategyKey": "ARENA_OF_VALOR",
    "version": 1,
    "minStarters": 5,
    "maxStarters": 5,
    "maxSubstitutes": 2,
    "allowedBestOf": [3, 5, 7]
  },
  "name": "ArenaHub AoV Community Cup #1",
  "description": "...",
  "rulesSummary": "...",
  "participationType": "TEAM",
  "maxParticipants": 16,
  "approvedEntriesCount": 12,
  "pendingEntriesCount": 2, // chỉ trả giá trị thật cho Owner/ADMIN
  "approvalMode": "MANUAL",
  "registrationOpenAt": "2026-12-20T01:00:00Z",
  "registrationCloseAt": "2026-12-25T15:00:00Z",
  "startAt": "2026-12-26T07:00:00Z",
  "endAt": "2026-12-27T13:00:00Z",
  "timezone": "Asia/Ho_Chi_Minh",
  "autoAcceptMinutes": 30,
  "status": "IN_PROGRESS",
  "stateVersion": 14,
  "version": 6,
  "stages": []
}
```

### 2.3. Registration & Quick Add (`registration`)

- **`CreateEntryRequestDTO` (`UC-10`):** `{ "teamId": "UUID | null" }` _(giải `TEAM` bắt buộc `teamId` mà caller là Captain; giải `INDIVIDUAL` để `null` — Backend lấy `currentUserId`.)_
- **`QuickAddEntriesRequestDTO` (`UC-12`):** `{ "displayNames": ["Team Alpha", "Team Beta"] }` _(`@NotEmpty @Size(max=64)`, mỗi tên `@NotBlank @Size(max=120)`)._
- **`ReviewEntryRequestDTO` (`UC-11`):** `{ "reviewNote": "Đủ điều kiện", "version": 0 }`.
- **`UpdateSeedRequestDTO`:** `{ "seedNumber": 1, "version": 0 }` _(`@Min(1)`)._

### 2.4. Bracket & Stage Setup (`bracket`)

- **`InitializeAutoBracketRequestDTO` (`UC-14`):** `{ "seedingMode": "SEEDED" }` (`RANDOM` | `SEEDED`).
- **`InitializeManualStageRequestDTO` (`UC-15`):**
  - `GROUP_STAGE`: `{ "format": "GROUP_STAGE", "groups": [{ "groupCode": "A", "entryIds": ["u1","u2","u3","u4"] }] }`
  - `SWISS_STAGE`: `{ "format": "SWISS_STAGE", "pairings": [{ "swissBracketKey": "0-0", "entryAId": "u1", "entryBId": "u2" }] }`
  - `SINGLE_ELIMINATION` / `DOUBLE_ELIMINATION`: `{ "format": "DOUBLE_ELIMINATION", "round1Pairings": [{ "matchNumber": 1, "entryAId": "u1", "entryBId": "u2" }] }` _(cho phép `entryBId = null` ở `SINGLE_ELIMINATION` để gán `BYE`)._
- **`CreateSwissPairingsRequestDTO`:** `{ "roundNumber": 2, "pairings": [{ "swissBracketKey": "1-0", "entryAId": "u1", "entryBId": "u3" }] }`.
- **`AdvanceStageRequestDTO` (`UC-22`):** `{ "qualifiedEntryIds": ["u1","u2","u3","u4"] }`.

**`StandingsRowDTO` (trả về mảng trong `/standings`):**

```json
{
  "rank": 1,
  "entryId": "u1",
  "displayName": "Team Flash Demo",
  "groupCode": "A",
  "played": 3,
  "wins": 3,
  "losses": 0,
  "points": 9,
  "gameDiff": 5,
  "tieBreakerMetrics": {
    // theo từng strategy_key
    "towersDestroyed": 42,
    "kills": 71 // AoV (BR-07) | CoC: totalStars, avgDestructionPct, avgAttackSeconds (BR-08)
  },
  "swissRecord": "3-0", // chỉ SWISS_STAGE
  "swissStatus": "QUALIFIED" // ACTIVE | QUALIFIED | ELIMINATED
}
```

### 2.5. Match Result Submission, Multipart & 3 `GameRuleStrategy` Payloads (`match`, `gamerules`)

**Cấu trúc `multipart/form-data`:**

- Part 1 (`payload`, `application/json`): DTO tương ứng (`SubmitResultRequestDTO`, `DisputeResultRequestDTO`, `ResolveMatchRequestDTO`).
- Part 2 (`evidences`, lặp `1..3` tệp cho `PLAYER_REPORT` & `DISPUTE_COUNTER`, `0..3` tệp cho `ORGANIZER_FINAL`): `image/jpeg`, `image/png`, `image/webp`; ≤ `5MB`/tệp; kiểm tra phần mở rộng + **magic bytes thuần** (`ADR-006`).

**`SubmitResultRequestDTO` (`UC-17`):**

```json
{
  "version": 2,
  "entryAScore": 3,
  "entryBScore": 1,
  "note": "Thắng ván 1, 3, 4",
  "metrics": {} // Cấu trúc bắt buộc theo GameRuleStrategy của giải (xem 3 mẫu bên dưới)
}
```

#### Mẫu `metrics` #1: `GENERIC` (`GENERIC-V1` – `BR-12`)

```json
{
  "rulesetCode": "GENERIC-V1",
  "bestOf": 3,
  "games": [
    { "gameNo": 1, "winner": "A" },
    { "gameNo": 2, "winner": "B" },
    { "gameNo": 3, "winner": "A" }
  ]
}
```

#### Mẫu `metrics` #2: `CLASH_OF_CLANS` (`COC-5V5-V1` – `BR-08`, `BR-13`)

```json
{
  "rulesetCode": "COC-5V5-V1",
  "teamSize": 5,
  "attacksPerPlayer": 1,
  "entryA": { "stars": 14, "destructionPct": 96.5, "avgAttackSeconds": 118.4 },
  "entryB": { "stars": 14, "destructionPct": 96.5, "avgAttackSeconds": 121.0 },
  "tieBreaker1v1": null
}
```

_(`destructionPct` là **trung bình % phá hủy** trong thang `0–100%`. `avgAttackSeconds` chỉ tính trên các lượt tấn công có sao; nếu đội `0` sao thì truyền `null` (không truyền `0.0`). Nếu `stars` và `destructionPct` bằng nhau và cả hai đội cùng `0` sao — hoặc cả 3 chỉ số bằng nhau — bắt buộc truyền `tieBreaker1v1: { "winner": "A" | "B", "entryA": {...}, "entryB": {...} }`. Khi gửi trận CoC, `entryAScore`/`entryBScore` có thể là `1`/`0` hoặc `stars` do `ClashOfClansRuleStrategy` chuẩn hóa kết quả thắng/thua.)_

#### Mẫu `metrics` #3: `ARENA_OF_VALOR` (`AOV-PRO-V1` – `BR-07`, `BR-14`)

```json
{
  "rulesetCode": "AOV-PRO-V1",
  "bestOf": 5,
  "games": [
    { "gameNo": 1, "blueSide": "A", "redSide": "B", "winner": "A" },
    { "gameNo": 2, "blueSide": "B", "redSide": "A", "winner": "A" },
    { "gameNo": 3, "blueSide": "A", "redSide": "B", "winner": "A" }
  ],
  "towersDestroyed": { "entryA": 24, "entryB": 7 },
  "kills": { "entryA": 41, "entryB": 19 }
}
```

_(Các trường `towersDestroyed` và `kills` bắt buộc khi `stage.format == 'GROUP_STAGE'`.)_

**Các DTO hành động khác trên trận:**

- **`ConfirmResultRequestDTO` (`UC-18`):** `{ "version": 3 }` _(phiên bản của `match`)._
- **`DisputeResultRequestDTO` (`UC-18`):** `{ "version": 3, "proposedEntryAScore": 1, "proposedEntryBScore": 2, "reason": "Ảnh đối thủ chụp sai ván 2", "metrics": { ... } }` _(các trường `proposed_`và`metrics`tùy chọn;`reason` `@NotBlank`).\*
- **`ResolveMatchRequestDTO` (`UC-20`):** `{ "version": 4, "entryAScore": 2, "entryBScore": 1, "metrics": { ... }, "reason": "Đối chiếu ảnh 2 bên, xác nhận Team A thắng", "isPublic": true }`.
- **`ForfeitMatchRequestDTO` (`UC-21`):** `{ "version": 1, "forfeitedEntryId": "u2", "reason": "Đội B vắng mặt quá hạn", "isPublic": true }`.
- **`ResetMatchRequestDTO` (`FR-MATC-05`):** `{ "version": 5, "reason": "Nhập nhầm cặp đấu", "isPublic": true }`.
- **`ScheduleMatchRequestDTO` (`UC-16`):** `{ "version": 0, "scheduledAt": "2026-12-26T08:30:00Z" }`.

**`MatchDetailResponseDTO` (lưu ý lọc quyền hiển thị theo `ADR-006`):**

```json
{
  "id": "m1",
  "tournamentId": "8e4b...",
  "stageId": "s1",
  "bracketType": "SWISS",
  "groupCode": null,
  "swissBracketKey": "1-0",
  "roundNumber": 2,
  "matchNumber": 1,
  "entryA": { "id": "u1", "displayName": "Team A", "seedNumber": 1 },
  "entryB": { "id": "u2", "displayName": "Team B", "seedNumber": 4 },
  "entryAScore": 2,
  "entryBScore": 1,
  "winnerEntryId": "u1",
  "forfeitedEntryId": null,
  "bestOf": 3,
  "scheduledAt": "2026-12-26T08:30:00Z",
  "autoAcceptAt": null,
  "status": "COMPLETED",
  "version": 5,
  "confirmedResult": {
    "id": "r1",
    "submissionType": "PLAYER_REPORT",
    "status": "CONFIRMED",
    "metrics": {},
    "evidences": [
      {
        "id": "e1",
        "displayOrder": 1,
        "url": "/api/v1/evidences/e1",
        "mimeType": "image/png",
        "fileSizeBytes": 241892
      }
    ]
  },
  "pendingSubmissions": [], // Rỗng với SPECTATOR; hiển thị đầy đủ bản SUBMITTED/DISPUTED/DISPUTE_COUNTER cho Participant/Owner/ADMIN
  "auditLogs": [] // PUBLIC chỉ nhận bản ghi is_public = true
}
```

### 2.6. Organizer Dashboard & Audit Log (`UC-24`, `FR-MATC-06`)

- **`OrganizerDashboardResponseDTO`:** `{ "tournamentId", "status", "stateVersion", "pendingRegistrations", "approvedEntries", "maxParticipants", "totalMatches", "completedMatches", "liveMatches", "pendingConfirmationMatches", "disputedMatches", "disputeQueue": [MatchSummaryDTO], "stageSummaries": [] }`.
- **`AuditLogResponseDTO`:** `{ "id", "tournamentId", "matchId", "actorType": "USER|SYSTEM", "actorDisplayName": "Minh Nguyen | System Auto-Accept", "action", "oldValue", "newValue", "reason", "isPublic", "createdAt" }`.

---

## 3. Hợp đồng Giao tiếp Thời gian thực WebSocket (STOMP – `ADR-004`, `SD-06`)

### 3.1. Kết nối & Xác thực

- **Endpoint Handshake:** `wss://<host>/ws` _(Profile `dev`: `ws://localhost:8080/ws`)_ — native WebSocket qua Nginx với `Upgrade` / `Connection` headers; **chỉ gửi chiều Server → Client** (mọi thao tác ghi đi qua REST API).
- **Frame `CONNECT`:**
  - Người dùng đăng nhập: gửi header `Authorization: Bearer <accessToken>`.
  - `SPECTATOR` ẩn danh: được phép `CONNECT` không kèm token để xem giải đã `PUBLISHED`.
- **Bảo mật `ChannelInterceptor`:**
  - `SUBSCRIBE /topic/tournaments/{tournamentId}`: kiểm tra giải tồn tại; nếu `status == 'DRAFT'`, chỉ cho phép `ORGANIZER` chủ giải hoặc `ADMIN` — ngược lại ngắt frame bằng `ERROR`.
  - `SUBSCRIBE /user/queue/match-events`: bắt buộc đã xác thực JWT (`ACTIVE`).

### 3.2. Danh sách Kênh (Destinations) & Event Types (System Events thuần)

| Kênh STOMP                          | Đối tượng nhận                    | `eventType`                    | Kích hoạt bởi                                                        |
| :---------------------------------- | :-------------------------------- | :----------------------------- | :------------------------------------------------------------------- |
| `/topic/tournaments/{tournamentId}` | `SPECTATOR`+, người theo dõi giải | `TOURNAMENT_STATUS_CHANGED`    | `UC-08`, `UC-13`, `IN_PROGRESS`, `COMPLETED`, `CANCELLED`            |
| `/topic/tournaments/{tournamentId}` | Như trên                          | `REGISTRATION_UPDATED`         | Đơn mới `AUTO`, `APPROVE`, `QUICK_ADD`, `WITHDRAWN` (cập nhật sĩ số) |
| `/topic/tournaments/{tournamentId}` | Như trên                          | `BRACKET_INITIALIZED`          | `UC-14`, `UC-15`, `swiss-pairings`, `UC-22`                          |
| `/topic/tournaments/{tournamentId}` | Như trên                          | `MATCH_SCHEDULE_UPDATED`       | `UC-16`                                                              |
| `/topic/tournaments/{tournamentId}` | Như trên                          | `MATCH_STATUS_CHANGED`         | `LIVE`, `PENDING_CONFIRMATION`, `DISPUTED`, `MATCH_RESET`            |
| `/topic/tournaments/{tournamentId}` | Như trên                          | `MATCH_RESULT_FINALIZED`       | `CONFIRM`, `AUTO_ACCEPT`, `DISPUTE_RESOLVED`, `FORFEIT_APPLIED`      |
| `/topic/tournaments/{tournamentId}` | Như trên                          | `STANDINGS_UPDATED`            | Sau mỗi trận `GROUP_STAGE` / `SWISS_STAGE` được chốt                 |
| `/user/queue/match-events`          | Đích danh User liên quan          | `ENTRY_DECISION`               | Đơn của bạn được `APPROVED` / `REJECTED`                             |
| `/user/queue/match-events`          | Đích danh Opponent / Organizer    | `RESULT_AWAITING_CONFIRMATION` | Đối thủ vừa nộp kết quả (kèm `autoAcceptAt`)                         |
| `/user/queue/match-events`          | Đích danh Submitter / Organizer   | `MATCH_DISPUTED`               | Đối thủ vừa nhấn `DISPUTE`                                           |
| `/user/queue/match-events`          | Đích danh Participants            | `MATCH_AUTO_ACCEPTED`          | Job `UC-19` tự động duyệt hết giờ                                    |

_(Mọi event đều phát bằng `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` qua `TournamentEventListener`; **không** phát nếu giao dịch DB rollback — `NFR-REL-02`.)_

### 3.3. Envelope Payload chuẩn (`RealtimeEventEnvelope<T>`)

```json
{
  "eventId": "f4c1a8b2-...",
  "eventType": "MATCH_RESULT_FINALIZED",
  "tournamentId": "8e4b...",
  "stateVersion": 15,
  "occurredAt": "2026-12-26T09:12:44Z",
  "payload": {
    "stageId": "s1",
    "matchId": "m1",
    "status": "COMPLETED",
    "entryAScore": 2,
    "entryBScore": 1,
    "winnerEntryId": "u1",
    "nextWinMatchId": "m5",
    "nextWinSlot": "A"
  }
}
```

> **Nguyên tắc bảo mật payload công khai:** Kênh `/topic/tournaments/{tournamentId}` tuyệt đối không gửi URL ảnh bằng chứng đang tranh chấp chưa công bố, lý do khiếu nại riêng tư hay email/thông tin liên hệ cá nhân.

### 3.4. Quy trình Đồng bộ Bù khi Reconnect (`FR-RTIM-02`, `SD-06`)

```mermaid
sequenceDiagram
    participant FE as React Client (TanStack Query)
    participant WS as STOMP /ws
    participant API as REST /api/v1

    FE->>FE: Theo dõi lastStateVersion = 14
    WS--xFE: Mất kết nối tạm thời
    FE->>WS: Auto-reconnect (exponential backoff: 1s → 2s → 5s → 10s)
    WS-->>FE: CONNECTED + SUBSCRIBE lại kênh
    FE->>API: GET /api/v1/tournaments/{id} (đối chiếu stateVersion)
    API-->>FE: TournamentDetailResponseDTO (stateVersion = 17)
    alt stateVersion > lastStateVersion
        FE->>FE: Invalidate queries: bracket, standings, matches, dashboard
        FE->>FE: Cập nhật lastStateVersion = 17
    end
```

_(Ngay cả khi đang online, nếu nhận event có `event.stateVersion > lastStateVersion + 1`, client cũng tự kích hoạt luồng gọi bù REST API trên.)_

### 3.5. Khả năng Mở rộng Event ở Post-MVP

Khi bổ sung tính năng đăng thông báo thủ công (`tournament_announcements`) ở Post-MVP (`ADR-004`), chỉ cần thêm 3 `eventType` (`ANNOUNCEMENT_CREATED`, `ANNOUNCEMENT_UPDATED`, `ANNOUNCEMENT_DELETED`) vào cùng kênh `/topic/tournaments/{tournamentId}` mà không thay đổi handshake hay envelope chuẩn.
