# 4.5. Component Diagram – ArenaHub (AH-004)

- **Tài liệu tham chiếu:** `docs/02-requirements/03-srs.md` (`AH-REQ-001`), `docs/07-project-management/ArenaHub_Project_Development_Plan.docx` (Mục 4.5 & 6.1)
- **Thư mục lưu trữ:** `docs/03-system-design/diagrams/05-component/`
- **Tệp Draw.io tương ứng:** `05-component-diagram.drawio`
- **Phạm vi:** Kiến trúc thành phần hệ thống **Modular Monolith** (10 modules, 4 tầng nội bộ), **PostgreSQL Single Source of Truth**, **Strategy Pattern cho Game Rules** (`ADR-001`) và bộ quyết định đã phê duyệt `ADR-001` → `ADR-008` (`CONFIRMED`).

---

## 1. Kiến trúc tổng thể & Phân rã 10 Modules

Hệ thống được triển khai thành một khối Backend thống nhất (**Spring Boot 3.x / Java 21**) nhưng phân tách ranh giới gói (`package`) và phụ thuộc rõ ràng thành **10 module nghiệp vụ**:

| STT    | Module (Package)                                | Trách nhiệm cốt lõi                                                                                                                                                                                                | Use Cases, FR & Rules liên quan                                   |
| :----- | :---------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------- |
| **01** | **Authentication Module** (`auth`)              | Đăng ký, đăng nhập, xác thực phiên và kiểm soát phân quyền **RBAC 4 vai trò** (`ADMIN`, `ORGANIZER`, `PLAYER`, `SPECTATOR`).                                                                                       | `UC-01`, `FR-AUTH-01` → `02`                                      |
| **02** | **User Management Module** (`user`)             | Quản lý thông tin tài khoản, khóa/mở khóa tài khoản (`ADMIN`) và quản lý đa hồ sơ game thủ (`PlayerGamingProfile` theo từng game).                                                                                 | `UC-02`, `UC-03`, `FR-AUTH-03`, `FR-PROF-01`                      |
| **03** | **Team Management Module** (`team`)             | Tạo đội tuyển, quản lý danh sách thành viên (`STARTER` / `SUBSTITUTE`) và chuyển quyền Đội trưởng (`Captain`).                                                                                                     | `UC-04`, `FR-TEAM-01` → `02`                                      |
| **04** | **Game Management Module** (`game`)             | Quản lý danh mục trò chơi hỗ trợ (`Generic`, `Clash of Clans`, `Liên Quân Mobile`) và cấu hình phiên bản `GameRuleset`.                                                                                            | `UC-05`, `FR-GAME-01` → `02`                                      |
| **05** | **Tournament Management Module** (`tournament`) | Tạo/cấu hình giải đấu đa giai đoạn (`Multi-stage`), công bố giải, quản lý vòng đời trạng thái giải và Organizer Dashboard.                                                                                         | `UC-06` → `UC-09`, `UC-24`, `FR-TOUR-01` → `04`, `FR-DASH-01`     |
| **06** | **Registration Module** (`registration`)        | Xử lý đơn đăng ký, khóa đồng thời chống tranh chấp suất cuối (`FOR UPDATE`), kiểm tra trùng lặp/quân số, duyệt đơn (`AUTO`/`MANUAL`/`Quick Add`) và khóa đội hình (`Lock Roster`).                                 | `UC-10` → `UC-13`, `FR-REG-01` → `04`, `BR-01` → `BR-04`          |
| **07** | **Bracket & Stage Engine** (`bracket`)          | Kiểm tra cổng `Pre-Bracket State Gate`, khởi tạo nhánh `Single Elimination` (`AUTO`/`MANUAL` + `BYE`), thiết lập thủ công `Group`/`Swiss`/`Double Elimination`, đẩy tiến trình nhánh/BXH và chuyển tiếp giai đoạn. | `UC-14`, `UC-15`, `UC-22`, `FR-BRAC-01` → `06`, `BR-04` → `BR-11` |
| **08** | **Match & Result Module** (`match`)             | Lập lịch trận đấu, nhận tỉ số kèm 1–3 ảnh bằng chứng, xác nhận chéo (`Cross-Verification`), `Auto-Accept Scheduler` (30p), xử lý tranh chấp (`Dispute`), `Forfeit`, `Reset` và ghi `Audit Log`.                    | `UC-16` → `UC-21`, `FR-MATC-01` → `06`, `BR-12` → `BR-16`         |
| **09** | **Game Rules Module** (`gamerules`)             | Cài đặt `GameRuleStrategy` tách biệt logic kiểm tra tính hợp lệ tỉ số và xếp hạng chỉ số phụ cho `Generic`, `Clash of Clans` và `Liên Quân Mobile`.                                                                | `FR-GAME-02` → `05`, `BR-06` → `BR-08`, `BR-12` → `BR-14`         |
| **10** | **Notification & Real-time** (`notification`)   | Lắng nghe sự kiện miền sau khi giao dịch Database hoàn tất (`AFTER_COMMIT`) và phát thông điệp WebSocket/STOMP tới các kênh giải đấu.                                                                              | `UC-23`, `FR-RTIM-01` → `02`                                      |

> **Ghi chú kiến trúc (`CONFIRMED` – `AH-ARCH-001`):** Xác thực dùng JWT Access Token `15 phút` + HttpOnly Refresh Cookie `7 ngày` (`ADR-005`); Redis giới hạn ở cache đọc ngắn hạn `30–60s`, blacklist Refresh Token và rate limiting (`ADR-003`); lưu trữ ảnh bằng chứng dùng `LocalVolumeStorageService` trên volume `evidence_data` kèm kiểm tra magic bytes thuần (`ADR-006`).

---

## 2. Sơ đồ Component (Mermaid)

```mermaid
flowchart TB
    subgraph CLIENT["Client Layer (Browser / Mobile Web)"]
        SPA["<b>Frontend SPA</b><br/>React + TypeScript + Tailwind CSS"]
    end

    subgraph BACKEND["Backend Modular Monolith (Java 21 / Spring Boot 3.x)"]
        direction TB
        API["<b>API & Real-time Gateway</b><br/>REST Controllers (/api/v1/**) & STOMP WebSocket (/ws)"]

        subgraph CORE_ACCESS["Access & Identity Modules"]
            AUTH["<b>Authentication Module</b><br/>Login, Register, RBAC Filter"]
            USER["<b>User Management Module</b><br/>Accounts & Gaming Profiles"]
            TEAM["<b>Team Management Module</b><br/>Teams, Rosters & Captains"]
        end

        subgraph CORE_TOURN["Tournament & Competition Modules"]
            GAME["<b>Game Management Module</b><br/>Supported Games & Rulesets"]
            TOURN["<b>Tournament Module</b><br/>Multi-stage Config & Lifecycle"]
            REG["<b>Registration Module</b><br/>Entry Validation & Locking"]
            BRAC["<b>Bracket & Stage Engine</b><br/>SE Auto/Manual, Group, Swiss, DE"]
            MATCH["<b>Match & Result Module</b><br/>Scoring, Cross-Verify, Dispute & Audit"]
        end

        subgraph SHARED_ENGINE["Domain Strategy & Event Modules"]
            RULES["<b>Game Rules Module</b><br/>GameRuleStrategy<br/>(Generic | CoC | Liên Quân)"]
            NOTIF["<b>Notification & Real-time</b><br/>After-Commit Event Listener & STOMP"]
        end

        API --> AUTH
        API --> USER
        API --> TEAM
        API --> GAME
        API --> TOURN
        API --> REG
        API --> BRAC
        API --> MATCH

        AUTH --> USER
        TEAM --> USER
        TOURN --> GAME
        REG --> TOURN
        REG --> TEAM
        REG --> USER

        BRAC --> TOURN
        BRAC --> REG
        BRAC --> RULES

        MATCH --> BRAC
        MATCH --> RULES

        TOURN -. "Domain Events" .-> NOTIF
        BRAC -. "Domain Events" .-> NOTIF
        MATCH -. "Domain Events" .-> NOTIF
        NOTIF --> API
    end

    subgraph INFRA["Infrastructure & Persistence Layer"]
        DB[("<b>PostgreSQL</b><br/>Single Source of Truth")]
        REDIS[("<b>Redis</b><br/>Cache / Blacklist / Rate Limit (Confirmed)")]
        STORAGE[("<b>Evidence Storage</b><br/>Local Volume: evidence_data (Confirmed)")]
    end

    SPA -- "HTTPS / JSON (REST API)" --> API
    SPA <-- "WebSocket / STOMP" --> API

    CORE_ACCESS --> DB
    CORE_TOURN --> DB
    REDIS -. "Optional Cache" .- TOURN
    MATCH --> STORAGE
```

---

## 3. Nguyên tắc phụ thuộc giữa các Component

1. **Không phụ thuộc vòng (Acyclic Dependencies):** Luồng phụ thuộc đi một chiều từ tầng giao tiếp (`API Gateway`) --> các module nghiệp vụ (`Tournament`, `Registration`, `Bracket`, `Match`) --> tầng miền dùng chung (`Game Rules`, `Notification`) và tầng dữ liệu (`PostgreSQL`).
2. **Đảo ngược phụ thuộc cho luật game (`Strategy Pattern`):** `Bracket & Stage Engine` và `Match & Result Module` chỉ giao tiếp với interface `GameRuleStrategy`, không phụ thuộc trực tiếp vào lớp cài đặt cụ thể của từng trò chơi (`GenericRuleStrategy`, `ClashOfClansRuleStrategy`, `ArenaOfValorRuleStrategy`).
3. **Giao tiếp bất đồng bộ nội bộ bằng Domain Events:** Các module `Tournament`, `Bracket` và `Match` không gọi trực tiếp WebSocket Broker trong lúc đang chạy Transaction; thay vào đó phát sự kiện miền để `Notification & Real-time Module` xử lý ở pha `AFTER_COMMIT`, đảm bảo dữ liệu trên PostgreSQL luôn nhất quán trước khi cập nhật giao diện người dùng.
