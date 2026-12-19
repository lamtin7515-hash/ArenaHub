# 4.6. Class Diagram – ArenaHub (AH-004)

- **Tài liệu tham chiếu:** `docs/02-requirements/03-srs.md` (`AH-REQ-001`), `docs/07-project-management/ArenaHub_Project_Development_Plan.docx` (Mục 4.6)
- **Thư mục lưu trữ:** `docs/03-system-design/diagrams/06-class/`
- **Tệp Draw.io tương ứng:** `06-class-diagram.drawio`
- **Phạm vi:** Mô hình lớp có chọn lọc (Selective Class Diagram) cho miền quản lý giải đấu đa giai đoạn, vận hành trận đấu/kết quả, cơ chế mở rộng luật game (`Strategy Pattern`) và tầng dịch vụ ứng dụng cốt lõi.

---

## 1. Tổng quan các nhóm lớp trọng tâm

| Nhóm thành phần          | Các lớp đại diện                                                                                                    | Vai trò trong kiến trúc miền                                                                                                                                                                           |
| :----------------------- | :------------------------------------------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- |
| **Game & Ruleset**       | `Game`, `GameRuleset`                                                                                               | Quản lý danh mục trò chơi (`Generic`, `Clash of Clans`, `Liên Quân Mobile`) và cấu hình thông số luật thi đấu áp dụng cho giải.                                                                        |
| **Tournament & Stage**   | `Tournament`, `TournamentStage`, `TournamentEntry`                                                                  | Biểu diễn giải đấu đa giai đoạn (`Multi-stage`), cấu hình thể thức từng giai đoạn (`Single Elimination`, `Group`, `Swiss`, `Double Elimination`) và danh sách suất tham dự (`APPROVED`, `seedNumber`). |
| **Match & Verification** | `Match`, `MatchResult`                                                                                              | Quản lý cặp đấu theo vòng/nhánh, liên kết trận kế tiếp (`nextMatchId`), lưu tỉ số đặc thù từng game (`metricsJson`), 1–3 ảnh bằng chứng và thời điểm tự động duyệt (`autoAcceptAt`).                   |
| **Game Rule Strategy**   | `GameRuleStrategy` (`<<interface>>`), `GenericRuleStrategy`, `ClashOfClansRuleStrategy`, `ArenaOfValorRuleStrategy` | Áp dụng **Strategy Pattern** (`ADR-001`) để tách biệt quy tắc kiểm tra cấu hình giai đoạn, tính hợp lệ tỉ số và thứ tự xét chỉ số phụ khỏi lõi `BracketService` và `MatchService`.                     |     |
| **Application Services** | `TournamentService`, `BracketService`, `MatchService`                                                               | Điều phối giao dịch nghiệp vụ (`@Transactional`), kiểm tra cổng `Pre-Bracket State Gate`, đẩy tiến trình nhánh/BXH và phát sự kiện miền sau khi commit.                                                |

---

## 2. Sơ đồ Class Diagram có chọn lọc (Mermaid)

```mermaid
classDiagram
    direction TB

    %% ==================== DOMAIN ENTITIES ====================
    class Game {
        -UUID id
        -String code
        -String name
        -Boolean active
    }

    class GameRuleset {
        -UUID id
        -UUID gameId
        -String name
        -String configJson
        -Boolean active
    }

    class Tournament {
        -UUID id
        -UUID organizerId
        -UUID rulesetId
        -String title
        -ParticipantType participantType
        -Integer maxParticipants
        -ApprovalMode approvalMode
        -TournamentStatus status
        -Instant registrationDeadline
        +canPublish() boolean
        +canGenerateFirstStage() boolean
    }

    class TournamentStage {
        -UUID id
        -UUID tournamentId
        -Integer stageOrder
        -String name
        -StageFormat format
        -SeedingMode seedingMode
        -String matchFormat
        -StageStatus status
        +isManualSetup() boolean
    }

    class TournamentEntry {
        -UUID id
        -UUID tournamentId
        -UUID participantId
        -Integer seedNumber
        -EntryStatus status
        -Instant registeredAt
        +approve(Integer seed) void
    }

    class Match {
        -UUID id
        -UUID stageId
        -Integer roundNumber
        -Integer matchNumber
        -BracketSide bracketSide
        -UUID entryAId
        -UUID entryBId
        -UUID winnerEntryId
        -UUID nextMatchId
        -Instant scheduledAt
        -MatchStatus status
        +isByeMatch() boolean
        +markCompleted(UUID winnerId) void
        +resetToScheduled() void
    }

    class MatchResult {
        -UUID id
        -UUID matchId
        -UUID submittedByEntryId
        -Integer scoreA
        -Integer scoreB
        -String metricsJson
        -List~String~ evidenceUrls
        -ResultStatus status
        -Instant autoAcceptAt
        +confirm() void
        +supersede() void
    }

    %% ==================== STRATEGY PATTERN ====================
    class GameRuleStrategy {
        <<interface>>
        +supports(String gameCode) boolean
        +validateStageConfig(TournamentStage stage, int entryCount) void
        +validateScore(GameRuleset ruleset, MatchResult result) void
        +determineWinner(GameRuleset ruleset, MatchResult result) UUID
        +compareTieBreakers(StandingRow a, StandingRow b) int
    }

    class GenericRuleStrategy {
        +supports(String gameCode) boolean
        +validateStageConfig(TournamentStage stage, int entryCount) void
        +validateScore(GameRuleset ruleset, MatchResult result) void
        +determineWinner(GameRuleset ruleset, MatchResult result) UUID
        +compareTieBreakers(StandingRow a, StandingRow b) int
    }

    class ClashOfClansRuleStrategy {
        +supports(String gameCode) boolean
        +validateStageConfig(TournamentStage stage, int entryCount) void
        +validateScore(GameRuleset ruleset, MatchResult result) void
        +determineWinner(GameRuleset ruleset, MatchResult result) UUID
        +compareTieBreakers(StandingRow a, StandingRow b) int
    }

    class ArenaOfValorRuleStrategy {
        +supports(String gameCode) boolean
        +validateStageConfig(TournamentStage stage, int entryCount) void
        +validateScore(GameRuleset ruleset, MatchResult result) void
        +determineWinner(GameRuleset ruleset, MatchResult result) UUID
        +compareTieBreakers(StandingRow a, StandingRow b) int
    }

    %% ==================== CORE SERVICES ====================
    class TournamentService {
        +createTournament(UUID organizerId, CreateTournamentDTO dto) Tournament
        +publishTournament(UUID tournamentId, UUID organizerId) Tournament
        +closeRegistration(UUID tournamentId, UUID organizerId) Tournament
        +cancelTournament(UUID tournamentId, UUID actorId, String reason) void
    }

    class BracketService {
        +generateSingleElimination(UUID stageId, SeedingMode mode) List~Match~
        +setupManualStage(UUID stageId, ManualStageSetupDTO dto) List~Match~
        +advanceProgression(Match completedMatch) void
    }

    class MatchService {
        +submitResult(UUID matchId, UUID submitterId, SubmitResultDTO dto) MatchResult
        +verifyResult(UUID matchId, UUID verifierId, VerifyAction action) Match
        +autoConfirmExpiredResults() int
        +resolveDispute(UUID matchId, UUID organizerId, DisputeDecisionDTO dto) Match
        +forfeitMatch(UUID matchId, UUID organizerId, UUID forfeitEntryId) Match
        +resetMatch(UUID matchId, UUID organizerId) Match
    }

    %% ==================== RELATIONSHIPS ====================
    Game "1" <-- "0..*" GameRuleset : configures
    GameRuleset "1" <-- "0..*" Tournament : governs

    Tournament "1" *-- "1..*" TournamentStage : contains
    Tournament "1" *-- "0..*" TournamentEntry : registers
    TournamentStage "1" *-- "0..*" Match : schedules
    Match "1" *-- "0..*" MatchResult : tracks
    Match "0..1" <-- "0..2" Match : feeds nextMatchId

    GameRuleStrategy <|.. GenericRuleStrategy
    GameRuleStrategy <|.. ClashOfClansRuleStrategy
    GameRuleStrategy <|.. ArenaOfValorRuleStrategy

    TournamentService ..> Tournament : manages
    TournamentService ..> GameRuleset : validates
    BracketService ..> TournamentStage : builds
    BracketService ..> TournamentEntry : seeds
    BracketService ..> Match : generates
    BracketService ..> GameRuleStrategy : uses

    MatchService ..> Match : updates
    MatchService ..> MatchResult : verifies
    MatchService ..> GameRuleStrategy : validates score
    MatchService ..> BracketService : triggers progression
```

---

## 3. Điểm nhấn thiết kế hướng đối tượng

1. **Tách biệt cấu trúc giai đoạn và trận đấu (`Tournament` --> `TournamentStage` --> `Match`):** Hỗ trợ giải đấu có 1 hoặc nhiều giai đoạn nối tiếp (`Multi-stage`) mà không làm phình to thực thể `Tournament`. Mỗi `Match` lưu tham chiếu tự liên kết `nextMatchId` để tự động đẩy đội thắng ở nhánh `Single Elimination` / `Double Elimination`.
2. **Mở rộng luật game theo nguyên lý Open/Closed (`GameRuleStrategy`):** Khi bổ sung trò chơi mới ngoài `Generic`, `Clash of Clans` và `Liên Quân Mobile`, hệ thống chỉ cần thêm một lớp cài đặt `GameRuleStrategy` mới mà không phải sửa đổi mã nguồn của `BracketService` hay `MatchService`.
3. **Lưu vết lịch sử nộp kết quả (`Match` --> `MatchResult`):** Mỗi lần nộp lại kết quả hoặc Organizer ra phán quyết tranh chấp (`resolveDispute`) sẽ tạo bản ghi `MatchResult` mới và chuyển bản cũ sang `SUPERSEDED`, giữ nguyên dấu vết kiểm toán (`Audit Trail`).

---
