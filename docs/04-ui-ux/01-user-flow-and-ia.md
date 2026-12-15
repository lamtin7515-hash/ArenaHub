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
