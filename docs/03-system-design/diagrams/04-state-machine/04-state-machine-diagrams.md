# 4.4. State Machine Diagrams – ArenaHub (AH-004)

- **Tài liệu tham chiếu:** `docs/02-requirements/03-srs.md` (`AH-REQ-001` – Mục 6.2), `docs/07-project-management/ArenaHub_Project_Development_Plan.docx`
- **Thư mục lưu trữ:** `docs/03-system-design/diagrams/04-state-machine/`
- **Tệp Draw.io tương ứng:** `04-state-machine-diagrams.drawio` (5 tabs: `sm-01` → `sm-05`)
- **Phạm vi:** 5 biểu đồ máy trạng thái mô tả vòng đời thực thể cốt lõi, điều kiện chuyển trạng thái (_Guard Conditions_) và tác nhân kích hoạt (_Triggers_).

---

## Tổng quan 5 State Machine Diagrams

| Mã        | Tên biểu đồ                   | Thực thể & Trạng thái chính                                                                  | Use Cases, FR & Business Rules                              | Tab Draw.io |
| :-------- | :---------------------------- | :------------------------------------------------------------------------------------------- | :---------------------------------------------------------- | :---------- |
| **SM-01** | Vòng đời Tài khoản người dùng | `ACTIVE`, `SUSPENDED`                                                                        | `UC-01`, `UC-02`, `FR-AUTH-03`                              | `sm-01`     |
| **SM-02** | Vòng đời Giải đấu             | `DRAFT`, `REGISTRATION_OPEN`, `REGISTRATION_CLOSED`, `IN_PROGRESS`, `COMPLETED`, `CANCELLED` | `UC-06` → `UC-08`, `UC-13` → `UC-15`, `BR-04`               | `sm-02`     |
| **SM-03** | Vòng đời Đơn đăng ký          | `PENDING`, `APPROVED`, `REJECTED`, `WITHDRAWN`                                               | `UC-10` → `UC-13`, `BR-01` → `BR-04`                        | `sm-03`     |
| **SM-04** | Vòng đời Trận đấu             | `BYE`, `SCHEDULED`, `LIVE`, `PENDING_CONFIRMATION`, `DISPUTED`, `COMPLETED`, `FORFEITED`     | `UC-14` → `UC-21`, `FR-MATC-05`, `BR-05`, `BR-12` → `BR-16` | `sm-04`     |
| **SM-05** | Vòng đời Bản nộp kết quả      | `SUBMITTED`, `CONFIRMED`, `DISPUTED`, `SUPERSEDED`                                           | `UC-17` → `UC-20`, `FR-MATC-05`, `BR-15`, `BR-16`           | `sm-05`     |

---

## 1. SM-01: Vòng đời Tài khoản người dùng (`User State`)

- **Trọng tâm nghiệp vụ:** Tài khoản mới đăng ký (`PLAYER` hoặc `ORGANIZER`) mặc định ở trạng thái `ACTIVE`. `ADMIN` có quyền khóa tạm thời/vĩnh viễn (`SUSPENDED`) hoặc khôi phục quyền truy cập (`ACTIVE`).

```mermaid
stateDiagram-v2
    [*] --> ACTIVE : Đăng ký tài khoản thành công (UC-01)
    ACTIVE --> SUSPENDED : Admin khóa tài khoản vi phạm (UC-02, FR-AUTH-03)
    SUSPENDED --> ACTIVE : Admin mở khóa tài khoản (UC-02, FR-AUTH-03)
    ACTIVE --> [*]
    SUSPENDED --> [*]
```

---

## 2. SM-02: Vòng đời Giải đấu (`Tournament State`)

- **Trọng tâm nghiệp vụ:** Cổng kiểm soát `Pre-Bracket State Gate` (`BR-04`) bắt buộc giải đấu phải chuyển qua `REGISTRATION_CLOSED` để khóa danh sách tham dự và đội hình trước khi khởi tạo giai đoạn thi đấu đầu tiên (`IN_PROGRESS`). Giải có thể bị hủy (`CANCELLED`) trước khi hoàn tất (`COMPLETED`).

```mermaid
stateDiagram-v2
    [*] --> DRAFT : Organizer tạo giải đấu (UC-06, UC-07)
    DRAFT --> REGISTRATION_OPEN : Công bố giải đấu - Publish (UC-08)
    REGISTRATION_OPEN --> REGISTRATION_CLOSED : Đóng đăng ký & khóa đội hình (UC-13, BR-04)
    REGISTRATION_CLOSED --> IN_PROGRESS : Khởi tạo & bắt đầu Stage 1 (UC-14, UC-15)
    IN_PROGRESS --> COMPLETED : Hoàn tất Stage cuối & chốt thứ hạng

    DRAFT --> CANCELLED : Organizer / Admin hủy giải
    REGISTRATION_OPEN --> CANCELLED : Organizer / Admin hủy giải
    REGISTRATION_CLOSED --> CANCELLED : Organizer / Admin hủy giải
    IN_PROGRESS --> CANCELLED : Organizer / Admin hủy giải

    COMPLETED --> [*]
    CANCELLED --> [*]
```

---

## 3. SM-03: Vòng đời Đơn đăng ký (`Registration State`)

- **Trọng tâm nghiệp vụ:** Đơn đăng ký đi thẳng vào `APPROVED` nếu giải bật duyệt tự động (`AUTO`) hoặc được Organizer thêm nhanh (`Quick Add` – `UC-12`), ngược lại nằm ở `PENDING` chờ duyệt (`UC-11`). Người chơi/Đội chỉ được rút lui (`WITHDRAWN`) trước khi giải đóng đăng ký (`REGISTRATION_CLOSED` – `BR-04`).

```mermaid
stateDiagram-v2
    [*] --> PENDING : Gửi đơn đăng ký - Chế độ duyệt MANUAL (UC-10)
    [*] --> APPROVED : Gửi đơn đăng ký - Chế độ AUTO / Quick Add (UC-10, UC-12)

    PENDING --> APPROVED : Organizer duyệt đơn (UC-11)
    PENDING --> REJECTED : Organizer từ chối đơn (UC-11)

    PENDING --> WITHDRAWN : Người chơi / Đội rút lui trước khi đóng đăng ký (BR-04)
    APPROVED --> WITHDRAWN : Người chơi / Đội rút lui trước khi đóng đăng ký (BR-04)

    APPROVED --> [*]
    REJECTED --> [*]
    WITHDRAWN --> [*]
```

---

## 4. SM-04: Vòng đời Trận đấu (`Match State`)

- **Trọng tâm nghiệp vụ:**
  - Trận miễn đấu vòng 1 Single Elimination ($N \neq 2^k$, `BR-05`) khởi tạo ở trạng thái `BYE` và tự động đẩy đội đi tiếp.
  - Khi có khiếu nại (`DISPUTED`), tiến trình đẩy nhánh của cặp đấu bị khóa cho đến khi Organizer phân xử (`UC-20`) hoặc xử thua (`FORFEITED` – `UC-21`).
  - Organizer có thể mở lại trận đã kết thúc bằng chức năng Reset (`FR-MATC-05`, `BR-16`), đưa trận về `SCHEDULED` (kèm xóa kết quả phụ thuộc nếu nhánh sau chưa diễn ra).

```mermaid
stateDiagram-v2
    [*] --> BYE : Tạo nhánh Single Elimination với N không là lũy thừa của 2 (BR-05)
    [*] --> SCHEDULED : Tạo cặp đấu & gán lịch thi đấu (UC-14, UC-15, UC-16)

    SCHEDULED --> LIVE : Đến khung giờ thi đấu
    SCHEDULED --> PENDING_CONFIRMATION : Một bên nộp tỉ số & 1-3 ảnh bằng chứng (UC-17)
    LIVE --> PENDING_CONFIRMATION : Một bên nộp tỉ số & 1-3 ảnh bằng chứng (UC-17)

    PENDING_CONFIRMATION --> COMPLETED : Đối thủ Confirm (UC-18) hoặc hết hạn Auto-Accept (UC-19)
    PENDING_CONFIRMATION --> DISPUTED : Đối thủ gửi khiếu nại Dispute (UC-18)
    DISPUTED --> COMPLETED : Organizer phân xử & chốt kết quả (UC-20)

    SCHEDULED --> FORFEITED : Organizer xử thua một bên (UC-21)
    LIVE --> FORFEITED : Organizer xử thua một bên (UC-21)
    PENDING_CONFIRMATION --> FORFEITED : Organizer xử thua một bên (UC-21)
    DISPUTED --> FORFEITED : Organizer xử thua một bên (UC-21)

    COMPLETED --> SCHEDULED : Organizer Reset trận đấu (FR-MATC-05, BR-16)
    FORFEITED --> SCHEDULED : Organizer Reset trận đấu (FR-MATC-05, BR-16)

    BYE --> [*]
    COMPLETED --> [*]
    FORFEITED --> [*]
```

---

## 5. SM-05: Vòng đời Bản nộp kết quả (`Result Submission State`)

- **Trọng tâm nghiệp vụ:** Lưu vết các lần báo cáo tỉ số của một trận đấu. Khi Organizer ghi đè bằng kết quả phân xử (`UC-20`) hoặc Reset trận (`FR-MATC-05`), bản nộp cũ không bị xóa vật lý mà chuyển sang `SUPERSEDED` để phục vụ đối chiếu cùng `Audit Log` (`BR-16`).

```mermaid
stateDiagram-v2
    [*] --> SUBMITTED : Bên nộp gửi tỉ số & 1-3 ảnh bằng chứng (UC-17, BR-15)

    SUBMITTED --> CONFIRMED : Đối thủ Confirm (UC-18) hoặc hết hạn Auto-Accept 30p (UC-19)
    SUBMITTED --> DISPUTED : Đối thủ nhấn Dispute & gửi bằng chứng phản bác (UC-18)

    SUBMITTED --> SUPERSEDED : Organizer nhập kết quả phân xử / Reset trận (UC-20, FR-MATC-05, BR-16)
    DISPUTED --> SUPERSEDED : Organizer nhập kết quả phân xử cuối cùng (UC-20, BR-16)
    CONFIRMED --> SUPERSEDED : Organizer thực hiện Reset trận đấu (FR-MATC-05, BR-16)

    CONFIRMED --> [*]
    SUPERSEDED --> [*]
```
