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

Tệp thiết kế được tổ chức thành **6 trang** theo đúng trình tự quy trình thiết kế trong `ArenaHub_Project_Development_Plan.docx`:

|  STT   | Tên Page trên Figma         | Mục đích & Nội dung chính                                                                                                                                                                | Trạng thái                       |
| :----: | :-------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------- |
| **00** | `00. Cover & Overview`      | Khung bìa dự án (`1920 × 1080px`, đặt làm Thumbnail), tóm tắt phạm vi 12 màn hình MVP, 4 vai trò RBAC (`SPECTATOR`, `PLAYER`, `ORGANIZER`, `ADMIN`) và tham chiếu `03-srs.md`.           | `Completed`                      |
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

Bảng quy đổi dưới đây đảm bảo tính đồng nhất tuyệt đối giữa bản thiết kế trên Figma và mã nguồn Frontend (`React + TypeScript + Tailwind CSS`):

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

- **Font giao diện:** `Inter` (hỗ trợ đầy đủ dấu tiếng Việt; các cấp `32px`, `24px`, `18px`, `16px`, `14px`, `12px`).
- **Font số liệu & đồng hồ:** `JetBrains Mono` (dùng cho tỉ số trận đấu, số sao/phần trăm phá hủy CoC, đồng hồ đếm ngược `autoAcceptAt`, mã giải/trận).
- **Lưới Desktop (`1440px`):** `12 cột`, `Margin = 80px`, `Gutter = 24px`.
- **Lưới Mobile (`390px`):** `4 cột`, `Margin = 16px`, `Gutter = 16px`, vùng chạm tối thiểu `44 × 44px` (`h-11`).

---

## 5. Tiêu chí nghiệm thu Phase 5 (`AH-005`)

- [ ] Gắn đầy đủ 3 đường dẫn Figma hợp lệ ở Mục 1 (kiểm tra mở được ở chế độ ẩn danh với quyền _View_).
- [ ] Hoàn thiện đủ **12 màn hình cốt lõi** ở cả bản **Desktop (`1440px`)** và **Mobile (`390px`)** trên trang `04. UI Screens (MVP)`.
- [ ] Thể hiện đủ **4 trạng thái giao diện** (`Loading`, `Empty`, `Error`, `Success`) theo yêu cầu `NFR-USA-01`.
- [ ] Nối dây luồng tương tác chính trên trang `05. Interactive Prototype` (`Khám phá giải` --> `Chi tiết giải` --> `Nhánh đấu` --> `Chi tiết trận & Nộp/Xác nhận kết quả`).
- [ ] Đối chiếu lần cuối với `03-srs.md` để xác nhận không chứa tính năng thuộc danh mục `DEFERRED`.
  > > > > > > > e8899c7 (docs(ui-ux): checkpoint phase 5 progress (2/12 screens) before phase 6)
