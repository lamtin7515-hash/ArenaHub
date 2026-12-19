# 4.3. Sequence Diagrams – ArenaHub (AH-004)

- **Tài liệu tham chiếu:** `docs/02-requirements/03-srs.md` (`AH-REQ-001`), `docs/07-project-management/ArenaHub_Project_Development_Plan.docx`
- **Thư mục lưu trữ:** `docs/03-system-design/diagrams/03-sequence/`
- **Phạm vi:** 6 biểu đồ tuần tự (`SD-01` → `SD-06`) mô tả chi tiết tương tác giữa Client, Backend (Modular Monolith – Spring Boot 3.x), PostgreSQL và WebSocket Broker.

---

## Tổng quan 6 Sequence Diagrams

| Mã        | Tên biểu đồ                                    | Use Cases & Business Rules                  | Tệp Draw.io tương ứng                    |
| :-------- | :--------------------------------------------- | :------------------------------------------ | :--------------------------------------- |
| **SD-01** | Đăng nhập & Xác thực phiên làm việc            | `UC-01` (RBAC 4 vai trò)                    | `sd-01-user-login.drawio`                |
| **SD-02** | Tạo giải đấu đa giai đoạn & Công bố            | `UC-06`, `UC-07`, `UC-08`, `BR-04`, `BR-09` | `sd-02-create-publish-tournament.drawio` |
| **SD-03** | Đăng ký tham gia giải & Kiểm soát đồng thời    | `UC-10`, `BR-01` → `BR-03`                  | `sd-03-tournament-registration.drawio`   |
| **SD-04** | Tự động tạo Bracket Single Elimination & BYE   | `UC-14`, `BR-04`, `BR-05`                   | `sd-04-auto-generate-bracket.drawio`     |
| **SD-05** | Nộp kết quả, Bằng chứng & Xác nhận chéo        | `UC-17`, `UC-18`, `BR-12` → `BR-16`         | `sd-05-match-result-verification.drawio` |
| **SD-06** | Cập nhật Real-time qua WebSocket & Đồng bộ lại | `UC-23`, `UC-24`                            | `sd-06-websocket-realtime-sync.drawio`   |

> **Ghi chú kiến trúc (`CONFIRMED` – `AH-ARCH-001`):** Cơ chế xác thực dùng JWT Access Token `15 phút` + HttpOnly Refresh Cookie `7 ngày` (`ADR-005`) và dịch vụ lưu trữ ảnh bằng chứng dùng `LocalVolumeStorageService` trên Docker volume `evidence_data` kèm kiểm tra magic bytes thuần (`ADR-006`). Các sơ đồ dưới đây đã đồng bộ tên endpoint và bảng dữ liệu với `AH-API-001`, `AH-API-002` và `AH-DB-001`.

---

## 1. SD-01: Đăng nhập & Xác thực (`UC-01`)

- **Thành phần tham gia:** `User`, `Frontend (React)`, `AuthController`, `AuthService`, `UserRepository`, `PostgreSQL`
- **Trọng tâm kỹ thuật:** Kiểm tra trạng thái tài khoản (`ACTIVE` vs. `SUSPENDED`/`BANNED`), đối chiếu mật khẩu băm (`BCrypt`) và trả về thông tin phân quyền RBAC (`ADMIN`, `ORGANIZER`, `PLAYER`) để điều hướng giao diện.

```mermaid
sequenceDiagram
    autonumber
    actor User as Người dùng
    participant UI as Frontend (React)
    participant AuthCtrl as AuthController
    participant AuthSvc as AuthService
    participant UserRepo as UserRepository
    participant DB as PostgreSQL

    User->>UI: Nhập email, mật khẩu và nhấn Đăng nhập
    activate UI
    UI->>AuthCtrl: POST /api/v1/auth/login (LoginRequestDTO)
    activate AuthCtrl
    AuthCtrl->>AuthSvc: authenticate(loginRequest)
    activate AuthSvc
    AuthSvc->>UserRepo: findByEmailIgnoreCase(email)
    activate UserRepo
    UserRepo->>DB: SELECT * FROM users WHERE email = ?
    activate DB
    DB-->>UserRepo: UserEntity (hoặc rỗng)
    deactivate DB
    UserRepo-->>AuthSvc: Optional<User>
    deactivate UserRepo

    AuthSvc->>AuthSvc: Kiểm tra tồn tại, trạng thái ACTIVE và BCrypt.matches()

    alt Thông tin sai hoặc tài khoản bị khóa
        AuthSvc-->>AuthCtrl: Throw AuthenticationException / AccountLockedException
        AuthCtrl-->>UI: 401 Unauthorized / 403 Forbidden (ErrorResponse)
        UI-->>User: Hiển thị thông báo lỗi đăng nhập
    else Xác thực thành công
        AuthSvc->>AuthSvc: Khởi tạo phiên xác thực và thông tin RBAC Role
        AuthSvc-->>AuthCtrl: AuthResponseDTO (credentials, userProfile, role)
        AuthCtrl-->>UI: 200 OK (AuthResponseDTO)
        UI->>UI: Lưu thông tin phiên và điều hướng theo Role
        UI-->>User: Hiển thị trang chủ / Dashboard đã đăng nhập
    end

    deactivate AuthSvc
    deactivate AuthCtrl
    deactivate UI
```

---

## 2. SD-02: Tạo giải đấu đa giai đoạn & Công bố (`UC-06`, `UC-07`, `UC-08`)

- **Thành phần tham gia:** `ORGANIZER`, `Frontend (React)`, `TournamentController`, `TournamentService`, `GameRulesetRepository`, `TournamentRepository`, `StageRepository`, `PostgreSQL`
- **Trọng tâm kỹ thuật:** Xác thực ràng buộc thể thức theo game (ví dụ `BR-09`: Swiss Stage chỉ áp dụng cho Liên Quân Mobile với $N \le 16$), lưu toàn bộ thông tin giải và danh sách `Stages` trong một Transaction duy nhất (`DRAFT`), sau đó kiểm tra điều kiện tiên quyết trước khi chuyển sang `REGISTRATION_OPEN` (`UC-08`).

```mermaid
sequenceDiagram
    autonumber
    actor Org as ORGANIZER
    participant UI as Frontend (React)
    participant TournCtrl as TournamentController
    participant TournSvc as TournamentService
    participant RulesetRepo as GameRulesetRepository
    participant TournRepo as TournamentRepository
    participant StageRepo as StageRepository
    participant DB as PostgreSQL

    Org->>UI: Nhập thông tin giải, cấu hình Stages và nhấn Lưu / Công bố
    activate UI
    UI->>TournCtrl: POST /api/v1/tournaments (CreateTournamentRequestDTO)
    activate TournCtrl
    TournSvc->>TournSvc: Validate cấu hình Stages (BR-04, BR-09 Swiss Liên Quân N=8/16 - ADR-007)
    activate TournSvc

    TournSvc->>RulesetRepo: findByIdAndActiveTrue(rulesetId)
    activate RulesetRepo
    RulesetRepo->>DB: SELECT * FROM game_rulesets WHERE id = ?
    activate DB
    DB-->>RulesetRepo: GameRuleset
    deactivate DB
    RulesetRepo-->>TournSvc: GameRuleset
    deactivate RulesetRepo

    TournSvc->>TournSvc: Validate cấu hình Stages (BR-04, BR-09 Swiss <= 16 Liên Quân)

    alt Dữ liệu cấu hình không hợp lệ
        TournSvc-->>TournCtrl: Throw BusinessValidationException
        TournCtrl-->>UI: 400 Bad Request (ErrorResponse)
        UI-->>Org: Hiển thị lỗi chi tiết theo từng trường nhập
    else Dữ liệu hợp lệ
        TournSvc->>DB: BEGIN TRANSACTION
        activate DB
        TournSvc->>TournRepo: save(Tournament status = DRAFT)
        activate TournRepo
        TournRepo->>DB: INSERT INTO tournaments ...
        DB-->>TournRepo: TournamentEntity
        deactivate TournRepo

        TournSvc->>StageRepo: saveAll(TournamentStages)
        activate StageRepo
        StageRepo->>DB: INSERT INTO tournament_stages ...
        DB-->>StageRepo: List<StageEntity>
        deactivate StageRepo

        opt Organizer chọn Công bố ngay (Publish - UC-08)
            TournSvc->>TournSvc: Kiểm tra đủ thông tin, Ruleset và >= 1 Stage
            TournSvc->>TournRepo: updateStatus(tournamentId, REGISTRATION_OPEN)
            activate TournRepo
            TournRepo->>DB: UPDATE tournaments SET status = 'REGISTRATION_OPEN'
            DB-->>TournRepo: Updated
            deactivate TournRepo
        end

        TournSvc->>DB: COMMIT TRANSACTION
        deactivate DB
        TournSvc-->>TournCtrl: TournamentDetailDTO
        TournCtrl-->>UI: 201 Created (TournamentDetailDTO)
        UI-->>Org: Hiển thị trang quản lý giải đấu (DRAFT hoặc REGISTRATION_OPEN)
    end

    deactivate TournSvc
    deactivate TournCtrl
    deactivate UI
```

---

## 3. SD-03: Đăng ký tham gia giải đấu & Kiểm soát đồng thời (`UC-10`)

- **Thành phần tham gia:** `PLAYER`, `Frontend (React)`, `RegistrationController`, `RegistrationService`, `TournamentRepository`, `RegistrationRepository`, `PostgreSQL`
- **Trọng tâm kỹ thuật:** Khóa bản ghi giải đấu (`SELECT ... FOR UPDATE`) trong giao dịch cơ sở dữ liệu để ngăn tình trạng tranh chấp suất cuối cùng (_Race Condition_), đồng thời kiểm tra đồng bộ `BR-01` (không trùng đơn), `BR-02` (không trùng thành viên giữa các đội) và `BR-03` (quân số `Min/Max Roster`).

```mermaid
sequenceDiagram
    autonumber
    actor Player as PLAYER / Captain
    participant UI as Frontend (React)
    participant RegCtrl as RegistrationController
    participant RegSvc as RegistrationService
    participant TournRepo as TournamentRepository
    participant RegRepo as RegistrationRepository
    participant DB as PostgreSQL

    Player->>UI: Chọn giải đấu, chọn đội (nếu giải đội) và nhấn Đăng ký
    activate UI
    UI->>RegCtrl: POST /api/v1/tournaments/{tournamentId}/entries (CreateEntryRequestDTO)
    activate RegCtrl
    RegCtrl->>RegSvc: registerParticipant(tournamentId, userId, dto)
    activate RegSvc

    RegSvc->>DB: BEGIN TRANSACTION
    activate DB
    RegSvc->>TournRepo: findByIdForUpdate(tournamentId)
    activate TournRepo
    TournRepo->>DB: SELECT * FROM tournaments WHERE id = ? FOR UPDATE
    DB-->>TournRepo: TournamentEntity (Locked)
    deactivate TournRepo

    RegSvc->>RegRepo: Kiểm tra REGISTRATION_OPEN, chặn Organizer tự đăng ký (ADR-005), trùng đơn (BR-01), trùng đội viên (BR-02), Roster (BR-03) và suất trống
    activate RegRepo
    RegRepo->>DB: SELECT count và kiểm tra ràng buộc đăng ký
    DB-->>RegRepo: Kết quả kiểm tra
    deactivate RegRepo

    alt Vi phạm quy tắc (Hết suất, đã đóng đăng ký, trùng đơn hoặc sai quân số)
        RegSvc->>DB: ROLLBACK TRANSACTION
        RegSvc-->>RegCtrl: Throw RegistrationRuleException
        RegCtrl-->>UI: 409 Conflict / 400 Bad Request (ErrorResponse)
        UI-->>Player: Hiển thị thông báo lý do từ chối đăng ký
    else Đạt toàn bộ điều kiện đăng ký
        RegSvc->>RegSvc: Xác định status = APPROVED (nếu AUTO) hoặc PENDING (nếu MANUAL)
        RegSvc->>RegRepo: save(TournamentEntry) và snapshot registration_roster_members
        activate RegRepo
        RegRepo->>DB: INSERT INTO tournament_entries, registration_roster_members
        DB-->>RegRepo: Saved Entities
        deactivate RegRepo

        RegSvc->>DB: COMMIT TRANSACTION
        RegSvc-->>RegCtrl: RegistrationResponseDTO
        RegCtrl-->>UI: 201 Created (RegistrationResponseDTO)
        UI-->>Player: Thông báo đăng ký thành công (APPROVED hoặc PENDING)
    end

    deactivate DB
    deactivate RegSvc
    deactivate RegCtrl
    deactivate UI
```

---

## 4. SD-04: Tự động tạo Bracket Single Elimination (`UC-14`)

- **Thành phần tham gia:** `ORGANIZER`, `Frontend (React)`, `BracketController`, `BracketService`, `TournamentRepository`, `SingleEliminationEngine`, `MatchRepository`, `PostgreSQL`, `DomainEventPublisher`
- **Trọng tâm kỹ thuật:** Kiểm tra cổng `Pre-Bracket State Gate` (`REGISTRATION_CLOSED` và $N \ge 2$ theo `BR-04`), gọi `SingleEliminationEngine` tách biệt để tính số suất miễn đấu $B = 2^{\lceil \log_2 N \rceil} - N$ (`BR-05`), phân bổ hạt giống / ngẫu nhiên, đẩy đội nhận `BYE` thẳng lên Vòng 2, lưu giao dịch và phát sự kiện cập nhật nhánh đấu sau khi Commit.

```mermaid
sequenceDiagram
    autonumber
    actor Org as ORGANIZER
    participant UI as Frontend (React)
    participant BracCtrl as BracketController
    participant BracSvc as BracketService
    participant TournRepo as TournamentRepository
    participant Engine as SingleEliminationEngine
    participant MatchRepo as MatchRepository
    participant DB as PostgreSQL
    participant EventPub as DomainEventPublisher

    Org->>UI: Chọn Stage 1, chọn chế độ AUTO (RANDOM/SEEDED) và nhấn Tạo nhánh
    activate UI
    UI->>BracCtrl: POST /api/v1/tournaments/{tournamentId}/stages/{stageId}/initialize-auto (InitializeAutoBracketRequestDTO)
    activate BracCtrl
    BracCtrl->>BracSvc: generateSingleElimination(stageId, organizerId, mode)
    activate BracSvc

    BracSvc->>DB: BEGIN TRANSACTION
    activate DB
    BracSvc->>TournRepo: findTournamentAndApprovedEntries(stageId)
    activate TournRepo
    TournRepo->>DB: SELECT tournament và danh sách TournamentEntry hợp lệ
    DB-->>TournRepo: Tournament và List<TournamentEntry> (N đội)
    deactivate TournRepo

    alt Chưa ở trạng thái REGISTRATION_CLOSED hoặc N < 2 (Vi phạm BR-04)
        BracSvc->>DB: ROLLBACK TRANSACTION
        BracSvc-->>BracCtrl: Throw InvalidTournamentStateException
        BracCtrl-->>UI: 409 Conflict (ErrorResponse)
        UI-->>Org: Cảnh báo cần đóng đăng ký và đảm bảo tối thiểu 2 đội
    else Đạt cổng Pre-Bracket State Gate
        BracSvc->>Engine: buildBracketTree(entries, mode)
        activate Engine
        Engine->>Engine: Tính M = 2^ceil(log2(N)) và số suất BYE B = M - N (BR-05)
        Engine->>Engine: Xếp cặp (Seed 1..B nhận BYE hoặc Random) và đẩy đội BYE lên Vòng 2
        Engine-->>BracSvc: BracketStructure (Rounds và Matches)
        deactivate Engine

        BracSvc->>MatchRepo: saveAll(StageParticipants, Matches)
        activate MatchRepo
        MatchRepo->>DB: INSERT INTO stage_participants, matches
        DB-->>MatchRepo: Saved Matches
        deactivate MatchRepo

        BracSvc->>TournRepo: updateStatus(tournamentId, IN_PROGRESS)
        activate TournRepo
        TournRepo->>DB: UPDATE tournaments SET status = 'IN_PROGRESS'
        DB-->>TournRepo: Updated
        deactivate TournRepo

        BracSvc->>DB: COMMIT TRANSACTION
        BracSvc->>EventPub: publishBracketGeneratedEvent(tournamentId)
        BracSvc-->>BracCtrl: BracketDetailDTO
        BracCtrl-->>UI: 200 OK (BracketDetailDTO)
        UI-->>Org: Hiển thị sơ đồ nhánh đấu hoàn chỉnh
    end

    deactivate DB
    deactivate BracSvc
    deactivate BracCtrl
    deactivate UI
```

---

## 5. SD-05: Nộp kết quả kèm bằng chứng & Xác nhận chéo (`UC-17`, `UC-18`)

- **Thành phần tham gia:** `PLAYER (Bên nộp)`, `PLAYER (Đối thủ)`, `Frontend (React)`, `MatchController`, `MatchService`, `GameRuleStrategy`, `EvidenceStorageService`, `MatchRepository`, `ProgressionEngine`, `PostgreSQL`, `DomainEventPublisher`
- **Trọng tâm kỹ thuật:**
  - **Giai đoạn 1 (`UC-17`):** Kiểm tra tính hợp lệ của tỉ số theo `GameRuleStrategy` (`BR-12` → `BR-14`), kiểm tra phần mở rộng + magic bytes thuần và dung lượng 1–3 ảnh bằng chứng (`BR-15`, `ADR-006`), chuyển trận sang `PENDING_CONFIRMATION` kèm mốc `autoAcceptAt`.
  - **Giai đoạn 2 (`UC-18`):** Đối thủ phản hồi `Confirm` (chốt `COMPLETED`, tự động đẩy nhánh / cập nhật BXH trong cùng Transaction) hoặc `Dispute` (bắt buộc 1–3 ảnh bằng chứng phản bác, tạo `DISPUTE_COUNTER`, khóa tiến trình nhánh sang `DISPUTED` chờ Organizer).

```mermaid
sequenceDiagram
    autonumber
    actor P1 as PLAYER (Bên nộp)
    actor P2 as PLAYER (Đối thủ)
    participant UI as Frontend (React)
    participant MatchCtrl as MatchController
    participant MatchSvc as MatchService
    participant RuleStrat as GameRuleStrategy
    participant Storage as EvidenceStorageService
    participant MatchRepo as MatchRepository
    participant Engine as ProgressionEngine
    participant DB as PostgreSQL
    participant EventPub as DomainEventPublisher

    Note over P1,EventPub: Giai đoạn 1 - Bên nộp gửi tỉ số và 1-3 ảnh bằng chứng (UC-17)
    P1->>UI: Nhập tỉ số, chọn 1-3 ảnh bằng chứng và nhấn Nộp kết quả
    activate UI
    UI->>MatchCtrl: POST /api/v1/matches/{matchId}/results (Multipart Form)
    activate MatchCtrl
    MatchCtrl->>MatchSvc: submitResult(matchId, player1Id, scorePayload, files)
    activate MatchSvc

    MatchSvc->>RuleStrat: validateScore(ruleset, scorePayload)
    activate RuleStrat
    RuleStrat-->>MatchSvc: Tỉ số hợp lệ theo Ruleset (BR-12..14)
    deactivate RuleStrat

    MatchSvc->>Storage: validateAndStore(files)
    activate Storage
    Storage-->>MatchSvc: 1-3 ảnh bằng chứng (magic bytes JPG/PNG/WEBP <= 5MB - BR-15)
    deactivate Storage

    MatchSvc->>DB: BEGIN TRANSACTION
    activate DB
    MatchSvc->>MatchRepo: saveResultAndSetPending(matchId, autoAcceptAt)
    activate MatchRepo
    MatchRepo->>DB: INSERT INTO match_results, match_evidences & UPDATE matches
    DB-->>MatchRepo: Match (PENDING_CONFIRMATION)
    deactivate MatchRepo
    MatchSvc->>DB: COMMIT TRANSACTION
    deactivate DB

    MatchSvc->>EventPub: publishMatchPendingConfirmEvent(tournamentId, matchId)
    MatchSvc-->>MatchCtrl: MatchDetailDTO (PENDING_CONFIRMATION)
    MatchCtrl-->>UI: 201 Created
    UI-->>P1: Hiển thị trạng thái chờ đối thủ xác nhận
    deactivate MatchSvc
    deactivate MatchCtrl
    deactivate UI

    Note over P1,EventPub: Giai đoạn 2 - Đối thủ kiểm tra bằng chứng và phản hồi (UC-18)
    P2->>UI: Xem tỉ số, ảnh bằng chứng và chọn Confirm hoặc Dispute
    activate UI
    alt Đối thủ nhấn Xác nhận (CONFIRM)
        UI->>MatchCtrl: POST /api/v1/matches/{matchId}/results/{resultId}/confirm (ConfirmResultRequestDTO)
        activate MatchCtrl
        MatchCtrl->>MatchSvc: confirmResult(matchId, resultId, player2Id, version)
        activate MatchSvc
        MatchSvc->>DB: BEGIN TRANSACTION
        activate DB
        MatchSvc->>MatchRepo: confirmResultAndCompleteMatch(matchId, resultId)
        activate MatchRepo
        MatchRepo->>DB: UPDATE match_results (CONFIRMED) & matches (COMPLETED)
        DB-->>MatchRepo: Updated
        deactivate MatchRepo

        MatchSvc->>Engine: advanceWinnerOrUpdateStandings(match)
        activate Engine
        Engine->>DB: UPDATE cặp đấu vòng sau hoặc Group Standings / Swiss Record
        DB-->>Engine: Progression Saved
        deactivate Engine

        MatchSvc->>DB: COMMIT TRANSACTION
        deactivate DB
        MatchSvc->>EventPub: publishMatchCompletedEvent(tournamentId, matchId)
        MatchSvc-->>MatchCtrl: MatchDetailDTO (COMPLETED)
        MatchCtrl-->>UI: 200 OK
        UI-->>P2: Hiển thị trận đấu đã hoàn tất và nhánh đấu cập nhật
        deactivate MatchSvc
        deactivate MatchCtrl
    else Đối thủ nhấn Khiếu nại (DISPUTE - bắt buộc 1-3 ảnh)
        UI->>MatchCtrl: POST /api/v1/matches/{matchId}/results/{resultId}/dispute (Multipart Form)
        activate MatchCtrl
        MatchCtrl->>MatchSvc: disputeResult(matchId, resultId, player2Id, dto, files)
        activate MatchSvc
        MatchSvc->>Storage: validateAndStore(files)
        activate Storage
        Storage-->>MatchSvc: 1-3 ảnh bằng chứng phản bác (magic bytes <= 5MB)
        deactivate Storage
        MatchSvc->>DB: BEGIN TRANSACTION
        activate DB
        MatchSvc->>MatchRepo: createDisputeCounterAndLockMatch(matchId, resultId, dto)
        activate MatchRepo
        MatchRepo->>DB: INSERT INTO match_results (DISPUTE_COUNTER), match_evidences & UPDATE match_results/matches (DISPUTED)
        DB-->>MatchRepo: Saved Dispute
        deactivate MatchRepo

        MatchSvc->>DB: COMMIT TRANSACTION
        deactivate DB
        MatchSvc->>EventPub: publishMatchDisputedEvent(tournamentId, matchId)
        MatchSvc-->>MatchCtrl: MatchDetailDTO (DISPUTED)
        MatchCtrl-->>UI: 201 Created
        UI-->>P2: Thông báo đã gửi khiếu nại tới Organizer
        deactivate MatchSvc
        deactivate MatchCtrl
    end
    deactivate UI
```

---

## 6. SD-06: Cập nhật Real-time qua WebSocket & Đồng bộ lại khi mất kết nối (`UC-23`, `UC-24`)

- **Thành phần tham gia:** `Client (Spectator / Player / Organizer)`, `Frontend (React)`, `WebSocket Broker (STOMP)`, `TournamentEventListener`, `PostgreSQL`, `TournamentController`
- **Trọng tâm kỹ thuật:**
  - Chỉ phát thông điệp WebSocket **sau khi Database Transaction đã Commit** (`@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)`), tuyệt đối không coi WebSocket message là nguồn dữ liệu gốc.
  - Khi mạng bị gián đoạn và tự kết nối lại (`Reconnect`), Frontend chủ động gọi **REST API** để đồng bộ lại trạng thái mới nhất từ PostgreSQL nhằm bù đắp các sự kiện bị lỡ trong thời gian mất kết nối.

```mermaid
sequenceDiagram
    autonumber
    actor Viewer as Spectator / Player / Organizer
    participant UI as Frontend (React)
    participant WS as WebSocket Broker (STOMP)
    participant Listener as TournamentEventListener
    participant DB as PostgreSQL
    participant TournCtrl as TournamentController

    Note over Viewer,TournCtrl: 1. Thiết lập kênh theo dõi thời gian thực (UC-23)
    Viewer->>UI: Mở trang chi tiết giải đấu / Bracket / Organizer Dashboard
    activate UI
    UI->>WS: CONNECT và SUBSCRIBE /topic/tournaments/{tournamentId}
    activate WS
    WS-->>UI: SUBSCRIBED (Xác nhận kết nối kênh)
    deactivate WS
    deactivate UI

    Note over Viewer,TournCtrl: 2. Phát sự kiện sau khi dữ liệu chính thức đã Commit xuống PostgreSQL
    DB-->>Listener: Transaction Committed (Sự kiện Match / Bracket / Standings)
    activate Listener
    Listener->>WS: SEND Payload tới /topic/tournaments/{tournamentId}
    activate WS
    WS-->>UI: MESSAGE (EventType, MatchId, UpdatedScores, BracketDelta)
    activate UI
    UI->>UI: Cập nhật tức thì tỉ số, nhánh đấu và BXH trên giao diện
    UI-->>Viewer: Hiển thị tiến trình giải đấu mới nhất
    deactivate UI
    deactivate WS
    deactivate Listener

    Note over Viewer,TournCtrl: 3. Cơ chế phục hồi khi mất kết nối mạng (Fallback Sync qua REST API)
    UI-xWS: Mất kết nối WebSocket (Network Drop)
    UI->>UI: Hiển thị trạng thái đang kết nối lại và kích hoạt Auto-Reconnect
    UI->>WS: RECONNECT và SUBSCRIBE lại /topic/tournaments/{tournamentId}
    activate WS
    WS-->>UI: RECONNECTED
    deactivate WS

    activate UI
    UI->>TournCtrl: GET /api/v1/tournaments/{tournamentId} (đối chiếu stateVersion để đồng bộ lại)
    activate TournCtrl
    TournCtrl->>DB: SELECT trạng thái giải, nhánh đấu, trận đấu và BXH hiện hành
    activate DB
    DB-->>TournCtrl: Full Tournament State
    deactivate DB
    TournCtrl-->>UI: 200 OK (TournamentFullStateDTO)
    deactivate TournCtrl
    UI->>UI: Ghi đè trạng thái cục bộ bằng dữ liệu chuẩn từ PostgreSQL
    UI-->>Viewer: Đồng bộ hoàn tất, không bỏ sót cập nhật
    deactivate UI
```

---
