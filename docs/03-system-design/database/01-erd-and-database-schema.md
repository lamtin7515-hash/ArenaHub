# Phase 6 – ERD PostgreSQL, Database Schema & Migration Plan

- **Mã tài liệu:** AH-DB-001
- **Dự án:** ArenaHub – _Multi-game Community Tournament Management Platform_
- **Giai đoạn:** Phase 6 – System Architecture & Database Design (AH-006)
- **Hệ quản trị CSDL:** PostgreSQL 16+ (Single Source of Truth)
- **Công cụ Migration:** Flyway (SQL thuần PostgreSQL – `ADR-007`)
- **Phiên bản:** v1.0
- **Trạng thái:** CONFIRMED (17 bảng chuẩn hóa cho MVP)
- **Cập nhật lần cuối:** 18/12/2026
- **Tài liệu tham chiếu:** `03-srs.md` (`UC-01` → `UC-24`, `BR-01` → `BR-16`, `SM-01` → `SM-05`), `01-system-architecture-and-adr.md` (`ADR-001` → `ADR-008`)

---

## 1. Quy ước Chung & Ánh xạ 10 Modules

- **Khóa chính (PK):** Toàn bộ bảng dùng `UUID DEFAULT gen_random_uuid()` (ngoại trừ bảng nối `user_roles` dùng khóa chính kép `(user_id, role)`) nhằm tránh lộ ID tuần tự trên URL/STOMP.
- **Thời gian:** Mọi cột thời điểm dùng `TIMESTAMPTZ` lưu chuẩn **UTC**. Múi giờ hiển thị lưu ở `tournaments.timezone` (mặc định `'Asia/Ho_Chi_Minh'`).
- **Kiểm soát đồng thời & Đồng bộ Real-time:**
  - Cột `version BIGINT NOT NULL DEFAULT 0` phục vụ JPA `@Version` (`ADR-002`).
  - Cột `tournaments.state_version BIGINT NOT NULL DEFAULT 0` tăng đơn điệu sau mỗi thay đổi giải/stage/trận để Frontend phát hiện nhảy phiên bản khi reconnect STOMP (`ADR-004`).
- **Không tạo bảng `notifications` / `tournament_announcements` ở MVP (`ADR-004`).**

| Module (`05-component-diagram.md`) | Các bảng sở hữu (Tổng: 17 bảng)                                                                       |
| :--------------------------------- | :---------------------------------------------------------------------------------------------------- |
| **`auth`**                         | `refresh_tokens`                                                                                      |
| **`user`**                         | `users`, `user_roles`, `player_gaming_profiles`                                                       |
| **`team`**                         | `teams`, `team_members`                                                                               |
| **`game`**                         | `games`, `game_rulesets`                                                                              |
| **`gamerules`**                    | _(Không có bảng riêng — đọc `game_rulesets.default_config` và validate `match_results.metrics_json`)_ |
| **`tournament`**                   | `tournaments`, `tournament_stages`                                                                    |
| **`registration`**                 | `tournament_entries`, `registration_roster_members`                                                   |
| **`bracket`**                      | `stage_participants` _(và cập nhật cây/cặp đấu trên `matches`)_                                       |
| **`match`**                        | `matches`, `match_results`, `match_evidences`, `audit_logs`                                           |
| **`notification`**                 | _(Không có bảng riêng ở MVP — chỉ phát System Events qua STOMP sau `AFTER_COMMIT`)_                   |

---

## 2. Sơ đồ ERD PostgreSQL (17 bảng)

```mermaid
erDiagram
    users ||--o{ user_roles : "has"
    users ||--o{ refresh_tokens : "owns"
    users ||--o{ player_gaming_profiles : "maintains"
    games ||--o{ player_gaming_profiles : "for"
    games ||--o{ game_rulesets : "versions"
    games ||--o{ teams : "primary_game"
    users ||--o{ teams : "captains"
    teams ||--o{ team_members : "has"
    users ||--o{ team_members : "joins"

    users ||--o{ tournaments : "organizes"
    games ||--o{ tournaments : "hosts"
    game_rulesets ||--o{ tournaments : "applies"
    tournaments ||--o{ tournament_stages : "contains"

    tournaments ||--o{ tournament_entries : "receives"
    teams ||--o{ tournament_entries : "registers"
    users ||--o{ tournament_entries : "registers_or_submits"
    tournament_entries ||--o{ registration_roster_members : "snapshots"
    tournaments ||--o{ registration_roster_members : "scopes"
    users ||--o{ registration_roster_members : "participates"

    tournament_stages ||--o{ stage_participants : "includes"
    tournament_entries ||--o{ stage_participants : "competes_in"

    tournaments ||--o{ matches : "owns"
    tournament_stages ||--o{ matches : "groups"
    tournament_entries ||--o{ matches : "plays_a_or_b"
    matches ||--o{ matches : "next_win_or_lose"

    matches ||--o{ match_results : "records"
    match_results ||--o{ match_results : "counter_to"
    match_results ||--o{ match_evidences : "attaches"

    tournaments ||--o{ audit_logs : "logs"
    matches ||--o{ audit_logs : "traces"
    users ||--o{ audit_logs : "acts_on"

    users {
        uuid id PK
        varchar username UK
        varchar email UK
        varchar status
        int token_version
    }
    user_roles {
        uuid user_id PK,FK
        varchar role PK
    }
    refresh_tokens {
        uuid id PK
        uuid user_id FK
        varchar token_hash UK
        timestamptz expires_at
        timestamptz revoked_at
    }
    player_gaming_profiles {
        uuid id PK
        uuid user_id FK
        uuid game_id FK
        varchar in_game_name
        varchar in_game_id
        boolean is_primary
    }
    games {
        uuid id PK
        varchar code UK
        varchar slug UK
        boolean is_active
    }
    game_rulesets {
        uuid id PK
        uuid game_id FK
        varchar code UK
        varchar strategy_key
        int version
        jsonb default_config
        boolean is_active
    }
    teams {
        uuid id PK
        uuid game_id FK
        uuid captain_id FK
        varchar name
        varchar tag
        varchar status
        bigint version
    }
    team_members {
        uuid id PK
        uuid team_id FK
        uuid user_id FK
        varchar member_role
        varchar status
    }
    tournaments {
        uuid id PK
        uuid organizer_id FK
        uuid game_id FK
        uuid ruleset_id FK
        varchar participation_type
        int max_participants
        varchar timezone
        int auto_accept_minutes
        varchar status
        bigint state_version
        bigint version
    }
    tournament_stages {
        uuid id PK
        uuid tournament_id FK
        int stage_order
        varchar format
        varchar setup_mode
        int best_of
        boolean use_game_diff
        int swiss_team_count
        int wins_to_qualify
        int losses_to_eliminate
        varchar status
    }
    tournament_entries {
        uuid id PK
        uuid tournament_id FK
        uuid team_id FK
        uuid user_id FK
        uuid submitted_by_id FK
        boolean is_quick_add
        varchar guest_display_name
        int seed_number
        varchar status
        bigint version
    }
    registration_roster_members {
        uuid id PK
        uuid tournament_id FK
        uuid entry_id FK
        uuid user_id FK
        varchar member_role
        varchar in_game_id_snapshot
        boolean is_active
    }
    stage_participants {
        uuid id PK
        uuid stage_id FK
        uuid entry_id FK
        varchar group_code
        int seed_number
        int swiss_wins
        int swiss_losses
        varchar swiss_status
    }
    matches {
        uuid id PK
        uuid tournament_id FK
        uuid stage_id FK
        varchar bracket_type
        varchar group_code
        varchar swiss_bracket_key
        int round_number
        int match_number
        uuid entry_a_id FK
        uuid entry_b_id FK
        uuid winner_entry_id FK
        uuid next_win_match_id FK
        uuid next_lose_match_id FK
        uuid current_result_id FK
        timestamptz auto_accept_at
        varchar status
        bigint version
    }
    match_results {
        uuid id PK
        uuid match_id FK
        uuid parent_result_id FK
        uuid submitted_by_id FK
        varchar submission_type
        int entry_a_score
        int entry_b_score
        jsonb metrics_json
        varchar status
        bigint version
    }
    match_evidences {
        uuid id PK
        uuid match_result_id FK
        smallint display_order
        varchar storage_key UK
        varchar mime_type
        int file_size_bytes
    }
    audit_logs {
        uuid id PK
        uuid tournament_id FK
        uuid match_id FK
        uuid actor_id FK
        varchar actor_type
        varchar action
        jsonb old_value
        jsonb new_value
        text reason
        boolean is_public
    }
```

---

## 3. Đặc tả chi tiết Bảng, Constraints & Indexes

### Nhóm A: Xác thực, Người dùng & Đội tuyển (`auth`, `user`, `team`)

#### 1. `users`

- **Cột:**
  - `id UUID PK DEFAULT gen_random_uuid()`
  - `username VARCHAR(50) NOT NULL`
  - `email VARCHAR(255) NOT NULL`
  - `password_hash VARCHAR(100) NOT NULL` _(BCrypt – `NFR-SEC-01`)_
  - `display_name VARCHAR(100) NOT NULL`
  - `avatar_url TEXT NULL`
  - `contact_discord VARCHAR(100) NULL`
  - `contact_zalo VARCHAR(100) NULL`
  - `status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE'` _(`SM-01`)_
  - `token_version INT NOT NULL DEFAULT 0`
  - `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
  - `updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
- **Constraints & Indexes:**
  - `CHECK (status IN ('ACTIVE', 'SUSPENDED'))`
  - `CHECK (token_version >= 0)`
  - `UNIQUE INDEX uq_users_username_lower ON users (LOWER(username))`
  - `UNIQUE INDEX uq_users_email_lower ON users (LOWER(email))`

#### 2. `user_roles`

- **Cột:**
  - `user_id UUID NOT NULL` (`FK -> users(id) ON DELETE CASCADE`)
  - `role VARCHAR(20) NOT NULL`
  - `granted_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
- **Constraints:**
  - `PRIMARY KEY (user_id, role)`
  - `CHECK (role IN ('PLAYER', 'ORGANIZER', 'ADMIN'))`
  - _(Service mặc định gán `PLAYER`; cho phép tự cấp `ORGANIZER`; chặn tự chọn `ADMIN` – `ADR-005`.)_

#### 3. `refresh_tokens`

- **Cột:**
  - `id UUID PK DEFAULT gen_random_uuid()`
  - `user_id UUID NOT NULL` (`FK -> users(id) ON DELETE CASCADE`)
  - `token_hash VARCHAR(128) NOT NULL`
  - `expires_at TIMESTAMPTZ NOT NULL`
  - `revoked_at TIMESTAMPTZ NULL`
  - `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
- **Constraints & Indexes:**
  - `UNIQUE (token_hash)`
  - `INDEX idx_refresh_tokens_active_user ON refresh_tokens (user_id) WHERE revoked_at IS NULL`

#### 4. `player_gaming_profiles`

- **Cột:**
  - `id UUID PK DEFAULT gen_random_uuid()`
  - `user_id UUID NOT NULL` (`FK -> users(id) ON DELETE CASCADE`)
  - `game_id UUID NOT NULL` (`FK -> games(id) ON DELETE RESTRICT`)
  - `in_game_name VARCHAR(100) NOT NULL`
  - `in_game_id VARCHAR(100) NOT NULL`
  - `server_region VARCHAR(50) NULL`
  - `is_primary BOOLEAN NOT NULL DEFAULT FALSE`
  - `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
  - `updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
- **Constraints & Indexes:**
  - `UNIQUE (user_id, game_id, in_game_id)`
  - `UNIQUE INDEX uq_gaming_profile_primary ON player_gaming_profiles (user_id, game_id) WHERE is_primary = TRUE`

#### 5. `teams`

- **Cột:**
  - `id UUID PK DEFAULT gen_random_uuid()`
  - `game_id UUID NOT NULL` (`FK -> games(id) ON DELETE RESTRICT`)
  - `captain_id UUID NOT NULL` (`FK -> users(id) ON DELETE RESTRICT`)
  - `name VARCHAR(100) NOT NULL`
  - `tag VARCHAR(16) NOT NULL`
  - `logo_url TEXT NULL`
  - `status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE'` _(hỗ trợ `ADMIN` khóa đội theo RBAC Matrix)_
  - `version BIGINT NOT NULL DEFAULT 0`
  - `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
  - `updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
- **Constraints & Indexes:**
  - `CHECK (status IN ('ACTIVE', 'LOCKED'))`
  - `INDEX idx_teams_game_status ON teams (game_id, status)`
  - `INDEX idx_teams_captain ON teams (captain_id)`

#### 6. `team_members`

- **Cột:**
  - `id UUID PK DEFAULT gen_random_uuid()`
  - `team_id UUID NOT NULL` (`FK -> teams(id) ON DELETE CASCADE`)
  - `user_id UUID NOT NULL` (`FK -> users(id) ON DELETE RESTRICT`)
  - `member_role VARCHAR(20) NOT NULL`
  - `status VARCHAR(20) NOT NULL DEFAULT 'ACTIVE'`
  - `joined_at TIMESTAMPTZ NULL`
  - `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
  - `updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
- **Constraints & Indexes:**
  - `CHECK (member_role IN ('STARTER', 'SUBSTITUTE'))`
  - `CHECK (status IN ('INVITED', 'ACTIVE', 'LEFT', 'REMOVED'))`
  - `UNIQUE INDEX uq_team_members_current ON team_members (team_id, user_id) WHERE status IN ('INVITED', 'ACTIVE')`

---

### Nhóm B: Trò chơi & Bộ quy tắc (`game`)

#### 7. `games`

- **Cột:**
  - `id UUID PK DEFAULT gen_random_uuid()`
  - `code VARCHAR(32) NOT NULL`
  - `slug VARCHAR(64) NOT NULL`
  - `name VARCHAR(100) NOT NULL`
  - `description TEXT NULL`
  - `icon_url TEXT NULL`
  - `is_active BOOLEAN NOT NULL DEFAULT TRUE`
  - `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
  - `updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
- **Constraints:** `UNIQUE (code)`, `UNIQUE (slug)`.

#### 8. `game_rulesets`

- **Cột:**
  - `id UUID PK DEFAULT gen_random_uuid()`
  - `game_id UUID NOT NULL` (`FK -> games(id) ON DELETE RESTRICT`)
  - `code VARCHAR(40) NOT NULL` _(ví dụ: `GENERIC-V1`, `COC-5V5-V1`, `AOV-PRO-V1`)_
  - `strategy_key VARCHAR(40) NOT NULL`
  - `version INT NOT NULL`
  - `name VARCHAR(120) NOT NULL`
  - `description TEXT NULL`
  - `participation_type VARCHAR(20) NOT NULL`
  - `min_starters SMALLINT NOT NULL`
  - `max_starters SMALLINT NOT NULL`
  - `max_substitutes SMALLINT NOT NULL DEFAULT 0`
  - `allowed_best_of JSONB NOT NULL` _(ví dụ: `[1, 3, 5]` hoặc `[3, 5, 7]`)_
  - `default_config JSONB NOT NULL DEFAULT '{}'::jsonb`
  - `is_active BOOLEAN NOT NULL DEFAULT TRUE`
  - `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
- **Constraints:**
  - `UNIQUE (code)`
  - `UNIQUE (game_id, strategy_key, version)`
  - `CHECK (strategy_key IN ('GENERIC', 'CLASH_OF_CLANS', 'ARENA_OF_VALOR'))`
  - `CHECK (participation_type IN ('INDIVIDUAL', 'TEAM', 'BOTH'))`
  - `CHECK (min_starters >= 1 AND max_starters >= min_starters AND max_substitutes >= 0)`
  - _(Quy tắc bất biến nghiệp vụ: không sửa bản ghi đang được giải đấu tham chiếu; khi đổi luật thì tạo `version` mới.)_

---

### Nhóm C: Giải đấu, Giai đoạn, Đăng ký & Snapshot (`tournament`, `registration`, `bracket`)

#### 9. `tournaments`

- **Cột:**
  - `id UUID PK DEFAULT gen_random_uuid()`
  - `organizer_id UUID NOT NULL` (`FK -> users(id) ON DELETE RESTRICT`)
  - `game_id UUID NOT NULL` (`FK -> games(id) ON DELETE RESTRICT`)
  - `ruleset_id UUID NOT NULL` (`FK -> game_rulesets(id) ON DELETE RESTRICT`)
  - `ruleset_config_override JSONB NULL`
  - `name VARCHAR(150) NOT NULL`
  - `slug VARCHAR(180) NULL`
  - `description TEXT NULL`
  - `rules_summary TEXT NULL`
  - `participation_type VARCHAR(20) NOT NULL`
  - `max_participants INT NOT NULL`
  - `approval_mode VARCHAR(20) NOT NULL DEFAULT 'MANUAL'`
  - `registration_open_at TIMESTAMPTZ NULL`
  - `registration_close_at TIMESTAMPTZ NULL`
  - `start_at TIMESTAMPTZ NULL`
  - `end_at TIMESTAMPTZ NULL`
  - `timezone VARCHAR(64) NOT NULL DEFAULT 'Asia/Ho_Chi_Minh'`
  - `auto_accept_minutes INT NOT NULL DEFAULT 30`
  - `status VARCHAR(30) NOT NULL DEFAULT 'DRAFT'` _(`SM-02`)_
  - `cancelled_by_id UUID NULL` (`FK -> users(id) ON DELETE SET NULL`)
  - `cancelled_reason TEXT NULL`
  - `state_version BIGINT NOT NULL DEFAULT 0`
  - `version BIGINT NOT NULL DEFAULT 0`
  - `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
  - `updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
- **Constraints & Indexes:**
  - `CHECK (participation_type IN ('INDIVIDUAL', 'TEAM'))`
  - `CHECK (approval_mode IN ('AUTO', 'MANUAL'))`
  - `CHECK (max_participants >= 2)`
  - `CHECK (auto_accept_minutes BETWEEN 15 AND 120)` _(`BR-15`)_
  - `CHECK (status IN ('DRAFT', 'REGISTRATION_OPEN', 'REGISTRATION_CLOSED', 'IN_PROGRESS', 'COMPLETED', 'CANCELLED'))`
  - `CHECK (registration_close_at IS NULL OR registration_open_at IS NULL OR registration_close_at > registration_open_at)`
  - `CHECK (end_at IS NULL OR start_at IS NULL OR end_at >= start_at)`
  - `INDEX idx_tournaments_discovery ON tournaments (game_id, status, start_at DESC) WHERE status <> 'DRAFT'`
  - `INDEX idx_tournaments_organizer ON tournaments (organizer_id, created_at DESC)`

#### 10. `tournament_stages`

- **Cột:**
  - `id UUID PK DEFAULT gen_random_uuid()`
  - `tournament_id UUID NOT NULL` (`FK -> tournaments(id) ON DELETE CASCADE`)
  - `stage_order SMALLINT NOT NULL`
  - `name VARCHAR(100) NOT NULL`
  - `format VARCHAR(30) NOT NULL`
  - `setup_mode VARCHAR(16) NOT NULL`
  - `seeding_mode VARCHAR(16) NULL`
  - `best_of SMALLINT NOT NULL DEFAULT 1`
  - `points_per_win SMALLINT NOT NULL DEFAULT 3`
  - `use_game_diff BOOLEAN NOT NULL DEFAULT TRUE`
  - `group_count SMALLINT NULL`
  - `teams_per_group SMALLINT NULL`
  - `round_robin_legs SMALLINT NULL`
  - `advancing_count SMALLINT NULL`
  - `swiss_team_count SMALLINT NULL`
  - `wins_to_qualify SMALLINT NULL`
  - `losses_to_eliminate SMALLINT NULL`
  - `status VARCHAR(20) NOT NULL DEFAULT 'PENDING'`
  - `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
  - `updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
- **Constraints:**
  - `UNIQUE (tournament_id, stage_order)`
  - `CHECK (stage_order >= 1)`
  - `CHECK (format IN ('SINGLE_ELIMINATION', 'DOUBLE_ELIMINATION', 'GROUP_STAGE', 'SWISS_STAGE'))`
  - `CHECK (setup_mode IN ('AUTO', 'MANUAL'))`
  - `CHECK (format = 'SINGLE_ELIMINATION' OR setup_mode = 'MANUAL')`
  - `CHECK (seeding_mode IS NULL OR seeding_mode IN ('RANDOM', 'SEEDED'))`
  - `CHECK (best_of IN (1, 3, 5, 7))`
  - `CHECK (round_robin_legs IS NULL OR round_robin_legs IN (1, 2))`
  - `CHECK (status IN ('PENDING', 'IN_PROGRESS', 'COMPLETED'))`
  - `CHECK (format <> 'SWISS_STAGE' OR (setup_mode = 'MANUAL' AND ((swiss_team_count = 16 AND wins_to_qualify = 3 AND losses_to_eliminate = 3) OR (swiss_team_count = 8 AND wins_to_qualify = 2 AND losses_to_eliminate = 2))))` _(`ADR-007`)_

#### 11. `tournament_entries` _(Gộp Registration `SM-03` + TournamentEntry + Quick Add `UC-12`)_

- **Cột:**
  - `id UUID PK DEFAULT gen_random_uuid()`
  - `tournament_id UUID NOT NULL` (`FK -> tournaments(id) ON DELETE CASCADE`)
  - `team_id UUID NULL` (`FK -> teams(id) ON DELETE RESTRICT`)
  - `user_id UUID NULL` (`FK -> users(id) ON DELETE RESTRICT`)
  - `submitted_by_id UUID NOT NULL` (`FK -> users(id) ON DELETE RESTRICT`)
  - `is_quick_add BOOLEAN NOT NULL DEFAULT FALSE`
  - `guest_display_name VARCHAR(120) NULL`
  - `seed_number INT NULL`
  - `status VARCHAR(20) NOT NULL`
  - `reviewed_by_id UUID NULL` (`FK -> users(id) ON DELETE SET NULL`)
  - `reviewed_at TIMESTAMPTZ NULL`
  - `review_note TEXT NULL`
  - `version BIGINT NOT NULL DEFAULT 0`
  - `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
  - `updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
- **Constraints & Indexes:**
  - `CHECK (status IN ('PENDING', 'APPROVED', 'REJECTED', 'WITHDRAWN'))`
  - `CHECK (seed_number IS NULL OR seed_number >= 1)`
  - `CHECK ((is_quick_add = TRUE AND guest_display_name IS NOT NULL AND team_id IS NULL AND user_id IS NULL AND status = 'APPROVED') OR (is_quick_add = FALSE AND guest_display_name IS NULL AND num_nonnulls(team_id, user_id) = 1))`
  - **`BR-01`:** `UNIQUE INDEX uq_entry_active_team ON tournament_entries (tournament_id, team_id) WHERE team_id IS NOT NULL AND status IN ('PENDING', 'APPROVED')`
  - **`BR-01`:** `UNIQUE INDEX uq_entry_active_user ON tournament_entries (tournament_id, user_id) WHERE user_id IS NOT NULL AND status IN ('PENDING', 'APPROVED')`
  - `INDEX idx_entries_seed ON tournament_entries (tournament_id, seed_number) WHERE seed_number IS NOT NULL AND status = 'APPROVED'`

#### 12. `registration_roster_members` _(Snapshot đội hình khóa theo từng giải – `BR-02`, `BR-04`)_

- **Cột:**
  - `id UUID PK DEFAULT gen_random_uuid()`
  - `tournament_id UUID NOT NULL` (`FK -> tournaments(id) ON DELETE CASCADE`)
  - `entry_id UUID NOT NULL` (`FK -> tournament_entries(id) ON DELETE CASCADE`)
  - `user_id UUID NOT NULL` (`FK -> users(id) ON DELETE RESTRICT`)
  - `member_role VARCHAR(20) NOT NULL`
  - `in_game_name_snapshot VARCHAR(100) NULL`
  - `in_game_id_snapshot VARCHAR(100) NULL`
  - `is_active BOOLEAN NOT NULL DEFAULT TRUE`
  - `locked_at TIMESTAMPTZ NULL`
  - `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
- **Constraints & Indexes:**
  - `UNIQUE (entry_id, user_id)`
  - `CHECK (member_role IN ('STARTER', 'SUBSTITUTE'))`
  - **`BR-02`:** `UNIQUE INDEX uq_roster_one_team_per_tournament ON registration_roster_members (tournament_id, user_id) WHERE is_active = TRUE`

#### 13. `stage_participants` _(Tham gia bảng đấu, Swiss Stage & chuyển tiếp `UC-22`)_

- **Cột:**
  - `id UUID PK DEFAULT gen_random_uuid()`
  - `stage_id UUID NOT NULL` (`FK -> tournament_stages(id) ON DELETE CASCADE`)
  - `entry_id UUID NOT NULL` (`FK -> tournament_entries(id) ON DELETE RESTRICT`)
  - `group_code VARCHAR(8) NULL` _(ví dụ: `'A'`, `'B'`)_
  - `seed_number INT NULL`
  - `swiss_wins SMALLINT NOT NULL DEFAULT 0`
  - `swiss_losses SMALLINT NOT NULL DEFAULT 0`
  - `swiss_status VARCHAR(16) NULL`
  - `is_advanced BOOLEAN NOT NULL DEFAULT FALSE`
  - `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
  - `updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
- **Constraints & Indexes:**
  - `UNIQUE (stage_id, entry_id)`
  - `CHECK (swiss_wins >= 0 AND swiss_losses >= 0)`
  - `CHECK (swiss_status IS NULL OR swiss_status IN ('ACTIVE', 'QUALIFIED', 'ELIMINATED'))`
  - `INDEX idx_stage_participants_group ON stage_participants (stage_id, group_code)`
  - `INDEX idx_stage_participants_swiss ON stage_participants (stage_id, swiss_status)`

---

### Nhóm D: Trận đấu, Kết quả, Bằng chứng & Nhật ký bất biến (`match`)

#### 14. `matches`

- **Cột:**
  - `id UUID PK DEFAULT gen_random_uuid()`
  - `tournament_id UUID NOT NULL` (`FK -> tournaments(id) ON DELETE RESTRICT`)
  - `stage_id UUID NOT NULL` (`FK -> tournament_stages(id) ON DELETE RESTRICT`)
  - `bracket_type VARCHAR(20) NOT NULL`
  - `group_code VARCHAR(8) NULL`
  - `swiss_bracket_key VARCHAR(10) NULL` _(ví dụ: `'0-0'`, `'1-0'`, `'2-2'`)_
  - `round_number SMALLINT NOT NULL`
  - `match_number INT NOT NULL`
  - `entry_a_id UUID NULL` (`FK -> tournament_entries(id) ON DELETE RESTRICT`)
  - `entry_b_id UUID NULL` (`FK -> tournament_entries(id) ON DELETE RESTRICT`)
  - `entry_a_score INT NULL`
  - `entry_b_score INT NULL`
  - `winner_entry_id UUID NULL` (`FK -> tournament_entries(id) ON DELETE RESTRICT`)
  - `loser_entry_id UUID NULL` (`FK -> tournament_entries(id) ON DELETE RESTRICT`)
  - `forfeited_entry_id UUID NULL` (`FK -> tournament_entries(id) ON DELETE RESTRICT`)
  - `next_win_match_id UUID NULL` (`FK -> matches(id) ON DELETE SET NULL`)
  - `next_win_slot CHAR(1) NULL`
  - `next_lose_match_id UUID NULL` (`FK -> matches(id) ON DELETE SET NULL`)
  - `next_lose_slot CHAR(1) NULL`
  - `best_of SMALLINT NOT NULL`
  - `scheduled_at TIMESTAMPTZ NULL`
  - `current_result_id UUID NULL` _(thêm FK ở cuối `V1__init_schema.sql` -> `match_results(id)`)_
  - `auto_accept_at TIMESTAMPTZ NULL`
  - `status VARCHAR(30) NOT NULL DEFAULT 'SCHEDULED'` _(`SM-04`)_
  - `completed_at TIMESTAMPTZ NULL`
  - `version BIGINT NOT NULL DEFAULT 0`
  - `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
  - `updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
- **Constraints & Indexes:**
  - `UNIQUE (stage_id, bracket_type, round_number, match_number)`
  - `CHECK (bracket_type IN ('MAIN', 'UPPER', 'LOWER', 'GRAND_FINAL', 'GROUP', 'SWISS'))`
  - `CHECK (status IN ('BYE', 'SCHEDULED', 'LIVE', 'PENDING_CONFIRMATION', 'DISPUTED', 'COMPLETED', 'FORFEITED'))`
  - `CHECK (best_of IN (1, 3, 5, 7))`
  - `CHECK (entry_a_id IS NULL OR entry_b_id IS NULL OR entry_a_id <> entry_b_id)`
  - `CHECK (winner_entry_id IS NULL OR winner_entry_id = entry_a_id OR winner_entry_id = entry_b_id)`
  - `CHECK (loser_entry_id IS NULL OR loser_entry_id = entry_a_id OR loser_entry_id = entry_b_id)`
  - `CHECK (forfeited_entry_id IS NULL OR forfeited_entry_id = entry_a_id OR forfeited_entry_id = entry_b_id)`
  - `CHECK (next_win_slot IS NULL OR next_win_slot IN ('A', 'B'))`
  - `CHECK (next_lose_slot IS NULL OR next_lose_slot IN ('A', 'B'))`
  - **Auto-Accept Scheduler (`ADR-002`):** `INDEX idx_matches_auto_accept ON matches (auto_accept_at) WHERE status = 'PENDING_CONFIRMATION' AND auto_accept_at IS NOT NULL`
  - **Dashboard / Dispute Queue:** `INDEX idx_matches_tournament_status ON matches (tournament_id, status)`

#### 15. `match_results`

- **Cột:**
  - `id UUID PK DEFAULT gen_random_uuid()`
  - `match_id UUID NOT NULL` (`FK -> matches(id) ON DELETE RESTRICT`)
  - `parent_result_id UUID NULL` (`FK -> match_results(id) ON DELETE RESTRICT`)
  - `submitted_by_id UUID NOT NULL` (`FK -> users(id) ON DELETE RESTRICT`)
  - `submitted_by_entry_id UUID NULL` (`FK -> tournament_entries(id) ON DELETE RESTRICT`)
  - `submission_type VARCHAR(24) NOT NULL`
  - `entry_a_score INT NULL`
  - `entry_b_score INT NULL`
  - `winner_entry_id UUID NULL` (`FK -> tournament_entries(id) ON DELETE RESTRICT`)
  - `metrics_json JSONB NOT NULL DEFAULT '{}'::jsonb`
  - `note TEXT NULL`
  - `status VARCHAR(20) NOT NULL` _(`SM-05`)_
  - `confirmed_by_id UUID NULL` (`FK -> users(id) ON DELETE RESTRICT`)
  - `confirmed_at TIMESTAMPTZ NULL`
  - `auto_accept_at TIMESTAMPTZ NULL`
  - `version BIGINT NOT NULL DEFAULT 0`
  - `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
  - `updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
- **Constraints & Indexes:**
  - `CHECK (submission_type IN ('PLAYER_REPORT', 'DISPUTE_COUNTER', 'ORGANIZER_FINAL', 'FORFEIT'))`
  - `CHECK (status IN ('SUBMITTED', 'CONFIRMED', 'DISPUTED', 'SUPERSEDED'))`
  - `CHECK (submission_type = 'DISPUTE_COUNTER' OR (entry_a_score IS NOT NULL AND entry_b_score IS NOT NULL))`
  - `INDEX idx_match_results_match_created ON match_results (match_id, created_at DESC)`
  - `INDEX idx_match_results_metrics_gin ON match_results USING GIN (metrics_json)`

#### 16. `match_evidences` _(Tách bảng để kiểm soát quyền & dọn file rollback – `ADR-006`)_

- **Cột:**
  - `id UUID PK DEFAULT gen_random_uuid()`
  - `match_result_id UUID NOT NULL` (`FK -> match_results(id) ON DELETE RESTRICT`)
  - `display_order SMALLINT NOT NULL`
  - `storage_key VARCHAR(120) NOT NULL`
  - `original_filename VARCHAR(255) NOT NULL`
  - `mime_type VARCHAR(32) NOT NULL`
  - `file_size_bytes INT NOT NULL`
  - `uploaded_by_id UUID NOT NULL` (`FK -> users(id) ON DELETE RESTRICT`)
  - `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
- **Constraints:**
  - `UNIQUE (match_result_id, display_order)`
  - `UNIQUE (storage_key)`
  - `CHECK (display_order BETWEEN 1 AND 3)` _(`BR-15`)_
  - `CHECK (mime_type IN ('image/jpeg', 'image/png', 'image/webp'))`
  - `CHECK (file_size_bytes > 0 AND file_size_bytes <= 5242880)` _(≤ 5MB)_

#### 17. `audit_logs` _(Append-only bất biến – `BR-16`)_

- **Cột:**
  - `id UUID PK DEFAULT gen_random_uuid()`
  - `tournament_id UUID NOT NULL` (`FK -> tournaments(id) ON DELETE RESTRICT`)
  - `match_id UUID NULL` (`FK -> matches(id) ON DELETE RESTRICT`)
  - `actor_id UUID NULL` (`FK -> users(id) ON DELETE RESTRICT`)
  - `actor_type VARCHAR(10) NOT NULL`
  - `entity_type VARCHAR(30) NOT NULL`
  - `entity_id UUID NOT NULL`
  - `action VARCHAR(40) NOT NULL`
  - `old_value JSONB NULL`
  - `new_value JSONB NULL`
  - `reason TEXT NOT NULL`
  - `is_public BOOLEAN NOT NULL DEFAULT TRUE`
  - `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`
- **Constraints & Indexes:**
  - `CHECK (actor_type IN ('USER', 'SYSTEM'))`
  - `CHECK ((actor_type = 'SYSTEM' AND actor_id IS NULL) OR (actor_type = 'USER' AND actor_id IS NOT NULL))`
  - `CHECK (action IN ('DISPUTE_RESOLVED', 'FORFEIT_APPLIED', 'MATCH_RESET', 'SCORE_OVERRIDDEN', 'RESULT_AUTO_ACCEPTED', 'TOURNAMENT_CANCELLED'))`
  - `INDEX idx_audit_logs_match_created ON audit_logs (match_id, created_at DESC)`
  - `INDEX idx_audit_logs_tournament_created ON audit_logs (tournament_id, created_at DESC)`

---

### Ràng buộc liên bảng kiểm tra tại Application Service

- **`ADR-005`:** Khi đăng ký (`UC-10`), `tournaments.organizer_id` không được trùng `submitted_by_id` hoặc bất kỳ thành viên nào trong `registration_roster_members`.
- **`team`:** `teams.captain_id` phải luôn là thành viên có `status = 'ACTIVE'` trong `team_members`.
- **`BR-09`:** Chỉ cho phép tạo `tournament_stages.format = 'SWISS_STAGE'` khi `game_rulesets.strategy_key = 'ARENA_OF_VALOR'`.
- **`BR-02` & `SM-03`:** Khi đơn đăng ký chuyển sang `REJECTED` hoặc `WITHDRAWN`, cập nhật đồng bộ `registration_roster_members.is_active = FALSE` trong cùng transaction.
- **Khóa đồng nhất phạm vi:** Bảo đảm `registration_roster_members.tournament_id = tournament_entries.tournament_id` và `matches.tournament_id = tournament_stages.tournament_id` (tùy chọn cứng hóa bằng composite FK ở `V1__init_schema.sql`).

---

## 4. Cấu trúc chuẩn `metrics_json` (`JSONB`) theo 3 `GameRuleStrategy`

### 4.1. `GENERIC` (`GENERIC-V1` – `BR-12`)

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

### 4.2. `CLASH_OF_CLANS` (`COC-5V5-V1` – `BR-08`, `BR-13`)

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

_(Trần sao kiểm tra theo `teamSize * attacksPerPlayer * 3`; `destructionPct` là trung bình % phá hủy `0–100%`; `avgAttackSeconds` chỉ tính trên các lượt có sao và để `null` khi đội `0` sao. Nếu `stars` và `destructionPct` bằng nhau và cả hai đội `0` sao — hoặc cả 3 chỉ số bằng nhau — bắt buộc điền `tieBreaker1v1` chứa `winner: "A" | "B"` và chỉ số trận phân định 1v1.)_

### 4.3. `ARENA_OF_VALOR` (`AOV-PRO-V1` – `BR-07`, `BR-14`)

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

_(`towersDestroyed` và `kills` bắt buộc nhập cho trận `GROUP_STAGE`; bắt buộc luân phiên quyền chọn bên `blueSide`/`redSide` qua từng ván theo `BR-14`.)_

---

## 5. Trigger bất biến cho `audit_logs` (`BR-16`)

```sql
CREATE OR REPLACE FUNCTION prevent_audit_log_mutation()
RETURNS TRIGGER AS $$
BEGIN
    RAISE EXCEPTION 'audit_logs is append-only and cannot be %', TG_OP;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_audit_logs_immutable
BEFORE UPDATE OR DELETE ON audit_logs
FOR EACH ROW EXECUTE FUNCTION prevent_audit_log_mutation();
```

_(Khuyến nghị triển khai production: cấp cho DB user của ứng dụng quyền `SELECT, INSERT` trên `audit_logs`, không cấp `UPDATE, DELETE, TRUNCATE`.)_

---

## 6. Kế hoạch Migration Flyway (`ADR-007`)

Cấu hình Spring Boot: `spring.jpa.hibernate.ddl-auto=validate`, `spring.flyway.enabled=true`.

| Thứ tự | Đường dẫn Script                                                  | Nội dung                                                                                                                                                                                                                                                                 |
| :----- | :---------------------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1**  | `src/main/resources/db/migration/V1__init_schema.sql`             | Bật extension `pgcrypto` (nếu cần `gen_random_uuid()`), tạo 17 bảng, PK/FK, `ALTER TABLE matches ADD CONSTRAINT fk_matches_current_result ...`, `UNIQUE`, `CHECK`, Partial Indexes, `GIN` index trên `match_results.metrics_json` và trigger `trg_audit_logs_immutable`. |
| **2**  | `src/main/resources/db/migration/V2__seed_games_and_rulesets.sql` | Seed 3 bản ghi `games` (`GENERIC`, `CLASH_OF_CLANS`, `ARENA_OF_VALOR`) và 3 phiên bản `game_rulesets` (`GENERIC-V1`, `COC-5V5-V1`, `AOV-PRO-V1` với `min_starters=5`, `max_starters=5`, `max_substitutes=2`).                                                            |
| **3**  | `src/main/resources/db/migration-dev/V3__seed_dev_demo_data.sql`  | _(Chỉ nạp ở profile `dev`/`demo`, tách riêng khỏi `db/migration`)_ Seed tài khoản mẫu (`ADMIN`, `ORGANIZER`, `PLAYER`s), đội tuyển và giải đấu demo phục vụ Phase 7–9. Không chạy trên production và không commit secret/mật khẩu thật.                                  |

---

## 7. Khả năng Mở rộng Schema ở Post-MVP

Nhờ tách biệt theo module và quản lý phiên bản bằng Flyway, các tính năng tạm hoãn (`ADR-004`) không làm thay đổi 17 bảng lõi MVP:

- **Đăng thông báo thủ công giải đấu (`tournament_announcements`):** Thêm 1 migration `V4__add_tournament_announcements.sql` (`id`, `tournament_id`, `author_id`, `title`, `content`, `is_pinned`, `created_at`, `updated_at`), tái sử dụng kênh STOMP `/topic/tournaments/{tournamentId}`.
- **Hộp thư lịch sử thông báo cá nhân (`notifications`):** Thêm 1 migration riêng lưu lịch sử thông báo người dùng (`id`, `user_id`, `type`, `payload`, `is_read`, `created_at`).
