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
  - **Stage (Giai đoạn thi đấu):** Một chặng thi đấu trong giải (một giải có thể có 1 giai đoạn hoặc nhiều giai đoạn nối tiếp, ví dụ: _Giai đoạn 1: Vòng bảng/Swiss_ --> _Giai đoạn 2: Playoffs_).
  - **Participant / Entry (Suất tham dự):** Cá nhân hoặc Đội tuyển đã được duyệt tham gia giải đấu.
  - **Ruleset (Bộ quy tắc):** Tập hợp luật kiểm tra hợp lệ kết quả, tính điểm và phân định thắng thua (`Generic`, `Clash of Clans`, `Liên Quân Mobile`).

---

## 2. Chốt phạm vi phiên bản MVP (`CONFIRMED`)

### 2.1. Danh sách tính năng MVP chính thức (`CONFIRMED`)

Toàn bộ 18 tính năng ứng viên từ Phase 2 được phê duyệt chính thức vào phạm vi MVP, trong đó bổ sung hỗ trợ **giải đấu đa giai đoạn (`Multi-stage`)** và **chế độ nhập thủ công (`MANUAL`)** cho các thể thức **Chia bảng (`Group Stage`)**, **Swiss Stage** và **Nhánh thắng-thua (`Double Elimination`)**:

| Mã tính năng      | Module                 | Tên tính năng (`CONFIRMED`)               | Phạm vi triển khai chi tiết trong MVP                                                                                                                                                                                              |
| ----------------- | ---------------------- | ----------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`FEAT-MVP-01`** | Authentication & RBAC  | Đăng ký, Đăng nhập & Phân quyền           | Xác thực người dùng và phân quyền 4 vai trò: `ADMIN`, `ORGANIZER`, `PLAYER`, `SPECTATOR`.                                                                                                                                          |
| **`FEAT-MVP-02`** | User & Profile         | Hồ sơ người dùng & Hồ sơ game thủ         | Quản lý thông tin cá nhân và định danh trong game (`In-Game Name / Tag / ID`) theo từng tựa game.                                                                                                                                  |
| **`FEAT-MVP-03`** | Team Management        | Quản lý đội tuyển & Thành viên            | Tạo đội, gán Đội trưởng (`Captain`), mời/thêm thành viên, kiểm soát `Min/Max Roster` (chính thức & dự bị).                                                                                                                         |
| **`FEAT-MVP-04`** | Game & Ruleset         | Quản lý danh mục game & Phiên bản luật    | `ADMIN` quản lý danh mục trò chơi và kích hoạt các bộ quy tắc gắn với phiên bản điều lệ.                                                                                                                                           |
| **`FEAT-MVP-05`** | Game & Ruleset         | Bộ quy tắc phổ quát (`Generic Ruleset`)   | Hỗ trợ cá nhân/đội tuyển, thể thức `BO1`, `BO3`, `BO5` và xếp hạng vòng bảng tiêu chuẩn.                                                                                                                                           |
| **`FEAT-MVP-06`** | Game & Ruleset         | Bộ quy tắc **Clash of Clans**             | Hỗ trợ 5v5 Clan War (và tùy biến quy mô), 3 chỉ số (`Tổng Sao`, `Trung bình % phá hủy (0–100%)`, `Thời gian tấn công TB` tính trên các lượt có sao, `null` nếu `0` sao), tie-breaker 1v1 và xếp hạng vòng bảng.                    |
| **`FEAT-MVP-07`** | Game & Ruleset         | Bộ quy tắc **Liên Quân Mobile**           | Hỗ trợ đội hình chính/dự bị, loạt `BO3/BO5/BO7`, tỉ số từng ván, luân phiên chọn bên Xanh/Đỏ, ghi nhận trụ/mạng hạ gục cho vòng bảng (`GROUP_STAGE`).                                                                              |
| **`FEAT-MVP-08`** | Tournament             | Khởi tạo giải đa giai đoạn & Lưu nháp     | Thiết lập giải 1 hoặc nhiều giai đoạn nối tiếp; hỗ trợ trạng thái `DRAFT` để kiểm tra trước khi `PUBLISH`.                                                                                                                         |
| **`FEAT-MVP-09`** | Tournament             | Khám phá giải đấu & Chi tiết công khai    | Tìm kiếm, lọc giải theo game/trạng thái; xem thể lệ, lịch đấu, sơ đồ nhánh/bảng xếp hạng công khai không cần đăng nhập.                                                                                                            |
| **`FEAT-MVP-10`** | Registration           | Đăng ký tham gia & Xét duyệt đơn          | Đăng ký cá nhân/đội, kiểm tra quân số tối thiểu, chặn đăng ký trùng, hỗ trợ duyệt tay hoặc tự động duyệt.                                                                                                                          |
| **`FEAT-MVP-11`** | Registration           | Nhập danh sách nhanh (`Quick Add`)        | Organizer thêm trực tiếp tên đội/người chơi (không bắt buộc liên kết tài khoản có sẵn) trước khi khóa danh sách.                                                                                                                   |
| **`FEAT-MVP-12`** | Bracket & Stage Engine | Khóa danh sách & Tạo nhánh/bảng đấu       | Khóa đăng ký trước khi chia cặp; hỗ trợ **Tự động (`AUTO`: Random / Seeding + BYE)** cho `Single Elimination` và **Thủ công (`MANUAL`)** cho `Single Elimination`, `Group Stage`, `Swiss Stage`, `Double Elimination`.             |
| **`FEAT-MVP-13`** | Bracket & Stage Engine | Cập nhật tiến trình nhánh & Bảng xếp hạng | Tự động đẩy đội thắng/thua (nhánh trên/dưới) ở thể thức loại trực tiếp; tự động tính bảng xếp hạng ở vòng bảng; tự động cập nhật nhóm hiệu số và trạng thái `Qualified/Eliminated` ở Swiss Stage.                                  |
| **`FEAT-MVP-14`** | Match & Verification   | Lập lịch trận & Nộp tỉ số kèm bằng chứng  | Gán lịch đấu; nộp tỉ số hợp lệ theo Ruleset kèm tải ảnh bằng chứng trực tiếp (`JPG/PNG/WEBP`, tối đa 5MB/ảnh, 1–3 ảnh).                                                                                                            |
| **`FEAT-MVP-15`** | Match & Verification   | Xác nhận chéo & Tự động duyệt quá hạn     | Đối thủ nhấn `Confirm` hoặc `Dispute` trong thời gian cấu hình (mặc định 30 phút); tự động xác nhận nếu hết hạn.                                                                                                                   |
| **`FEAT-MVP-16`** | Match & Verification   | Xử lý tranh chấp, Xử thua & `Audit Log`   | Organizer đối chiếu bằng chứng, chốt kết quả cuối cùng, xử thua từng trận (`Forfeit`) và lưu nhật ký lịch sử mọi chỉnh sửa tỉ số.                                                                                                  |
| **`FEAT-MVP-17`** | Real-time              | Cập nhật thời gian thực qua `WebSocket`   | Đồng bộ tức thì tỉ số trận đấu, sơ đồ nhánh đấu, bảng xếp hạng và sự kiện trạng thái giải (`System Events` thuần qua STOMP, không tạo bảng `notifications` hoặc `tournament_announcements` trong MVP) tới người chơi và Spectator. |
| **`FEAT-MVP-18`** | Organizer Dashboard    | Bảng điều khiển quản lý giải đấu          | Màn hình tập trung duyệt đơn, điều phối các giai đoạn/nhánh đấu, giám sát trận đấu và hàng đợi xử lý tranh chấp.                                                                                                                   |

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
     - **Swiss Stage (chỉ khả dụng với Liên Quân Mobile, khóa 2 cấu hình chuẩn `N = 16` (`3W/3L`) và `N = 8` (`2W/2L`)):** Nhập số đội ban đầu $N$, hệ thống tự sinh các nhóm hiệu số tương ứng (`0-0` đến `3-2` với `N = 16`, hoặc `0-0` đến `2-1` với `N = 8`) với số cặp đấu mỗi nhóm bằng $\frac{\text{Số đội trong nhóm}}{2}$; Organizer nhập thủ công từng cặp đối đầu trong nhóm khởi đầu `0-0` (và các nhóm tiếp theo sau mỗi lượt trận).
     - **Nhánh thắng-thua (`Double Elimination`):** Chọn số đội tham gia và thể thức trận; nhập thủ công từng đội vào các cặp trận vòng mở màn nhánh trên (`Upper Bracket`).
     - **Loại trực tiếp (`Single Elimination`):** Chọn số suất tham gia; nhập thủ công từng đội vào các cặp trận vòng 1 (các vị trí trống được hệ thống gán `BYE`).
  3. Hệ thống kiểm tra tính hợp lệ (không trùng đội trong cùng một bảng/cặp trận, đủ số lượng đội theo cấu hình) và lưu cấu trúc `Stage` cùng danh sách `Match` vào PostgreSQL.
  4. Hệ thống phát sự kiện cập nhật sơ đồ giai đoạn qua WebSocket.
- **Luồng ngoại lệ (Exception Flow):**
  - _E1:_ Organizer chọn `Swiss Stage` khi trò chơi không phải Liên Quân Mobile hoặc cấu hình khác `N = 16 (3W/3L)` / `N = 8 (2W/2L)` --> Hệ thống từ chối và thông báo chuyển sang thể thức `Group Stage` hoặc `Single Elimination`.
  - _E2:_ Organizer gán trùng một đội vào hai vị trí trong cùng một lượt/bảng --> Hệ thống báo lỗi validation và yêu cầu chỉnh sửa.

---

#### `UC-14`: Khởi tạo nhánh đấu `Single Elimination` tự động (`Auto Generation`)

- **Tác nhân chính:** `Tournament Organizer` (`ORGANIZER`).
- **Tiền điều kiện:** Giải đấu ở trạng thái `REGISTRATION_CLOSED`, có ít nhất $N \ge 2$ suất tham dự hợp lệ (`APPROVED`).
- **Luồng sự kiện chính (Main Flow):**
  1. Organizer chọn thể thức `Single Elimination` và chế độ khởi tạo **Tự động (`AUTO`)**.
  2. Organizer chọn phương thức phân bổ: **Ngẫu nhiên (`RANDOM`)** hoặc **Theo quy tắc hạt giống (`SEEDED`)** (cho phép điều chỉnh thứ tự hạt giống $1 \dots N$ trước khi tạo).
  3. Hệ thống tính kích thước nhánh chuẩn $M = 2^{\lceil \log_2 N \rceil}$ và số suất miễn đấu $B = M - N$.
  4. Nếu chọn `SEEDED`, hệ thống sắp xếp cặp đấu theo chuẩn hạt giống và cấp $B$ suất `BYE` cho các hạt giống cao nhất (`Seed 1` --> `Seed B`). Nếu chọn `RANDOM`, hệ thống xáo trộn ngẫu nhiên danh sách trước khi ghép cặp và phân bổ `BYE`.
  5. Với các cặp đấu có một bên là `BYE`, hệ thống tự động đánh dấu trận đấu hoàn thành (`BYE`) và đẩy đội còn lại vào vị trí tương ứng ở Vòng 2.
  6. Hệ thống lưu toàn bộ nhánh đấu vào PostgreSQL trong một Transaction và phát sự kiện WebSocket.
- **Luồng ngoại lệ (Exception Flow):**
  - _E1:_ Số đội hợp lệ $N < 2$ --> Hệ thống khóa nút sinh nhánh và hiển thị thông báo không đủ số lượng tối thiểu.

---

#### `UC-17`: Nộp kết quả trận đấu & Tải ảnh bằng chứng (`Submit Match Result`)

- **Tác nhân chính:** `Player / Team Captain` (`PLAYER` thuộc một trong hai bên thi đấu).
- **Tiền điều kiện:** Trận đấu đang ở trạng thái `SCHEDULED` hoặc `LIVE`, chưa có kết quả được xác nhận chính thức (`COMPLETED`).
- **Luồng sự kiện chính (Main Flow):**
  1. Người chơi mở trang chi tiết trận đấu và chọn **Nộp kết quả (`Submit Result`)**.
  2. Biểu mẫu hiển thị đúng các trường dữ liệu theo `Ruleset` của giải:
     - _Generic Ruleset:_ Nhập tỉ số ván thắng của hai bên theo thể thức `BO1 / BO3 / BO5`.
     - _Clash of Clans Ruleset:_ Nhập **Tổng số Sao**, **Trung bình % phá hủy (`0–100%`)**, **Thời gian tấn công trung bình** (tính trên các lượt có sao; để `null` nếu đội `0` sao) của hai đội (và kết quả trận tie-breaker 1v1 nếu hòa các chỉ số xét).
     - _Liên Quân Mobile Ruleset:_ Nhập tỉ số tổng loạt trận `BO3 / BO5 / BO7`, kết quả từng ván (kèm bên Xanh/Đỏ), và nhập **Tổng số trụ phá hủy**, **Tổng số mạng hạ gục** của hai đội (bắt buộc nếu trận thuộc giai đoạn `Group Stage`).
  3. Người chơi tải lên tối thiểu 1 và tối đa 3 ảnh chụp màn hình bằng chứng (`JPG`, `PNG`, `WEBP`, dung lượng $\le 5\text{ MB}$/tệp).
  4. Hệ thống kiểm tra tính hợp lệ của tỉ số theo `Ruleset` và định dạng tệp ảnh.
  5. Hệ thống lưu bản ghi kết quả ở trạng thái `SUBMITTED`, chuyển trạng thái trận đấu sang `PENDING_CONFIRMATION`, khởi tạo mốc đếm ngược `autoAcceptAt = now() + autoAcceptMinutes` (mặc định 30 phút) và gửi thông báo thời gian thực cho đối thủ.
- **Luồng ngoại lệ (Exception Flow):**
  - _E1:_ Tỉ số nhập vào vi phạm thể thức (ví dụ: trận `BO3` nhập `3-0` hoặc `1-1`; số Sao CoC vượt quá giới hạn tối đa của thể thức) --> Hệ thống từ chối lưu và hiển thị thông báo lỗi cụ thể.
  - _E2:_ Hai bên nộp kết quả đồng thời --> Hệ thống áp dụng khóa giao dịch (Optimistic/Pessimistic Locking), chỉ chấp nhận bản nộp hợp lệ đầu tiên và thông báo cho bên nộp sau chuyển sang luồng `Confirm / Dispute`.

---

#### `UC-18`, `UC-19` & `UC-20`: Xác nhận chéo, Tự động duyệt & Phân xử tranh chấp

- **Tác nhân chính:** `Player / Team Captain` (đối thủ), `System Scheduler`, `Tournament Organizer`.
- **Luồng sự kiện chính (Main Flow):**
  1. **Trường hợp 1 – Đối thủ xác nhận (`UC-18`):** Trong thời hạn chờ, đội trưởng/người chơi bên đối thủ kiểm tra tỉ số và ảnh bằng chứng, nhấn **Xác nhận (`Confirm`)**. Hệ thống chuyển kết quả sang `CONFIRMED`, trận đấu sang `COMPLETED`, tự động đẩy đội thắng/thua trên nhánh đấu hoặc cập nhật bảng xếp hạng/nhóm Swiss và phát sự kiện WebSocket.
  2. **Trường hợp 2 – Hết thời hạn chờ (`UC-19`):** Khi quá mốc `autoAcceptAt` mà đối thủ không phản hồi, tác vụ nền (`Scheduler`) tự động xác nhận kết quả (`CONFIRMED`) và kích hoạt cập nhật tiến trình giải đấu tương tự Trường hợp 1.
  3. **Trường hợp 3 – Đối thủ khiếu nại (`UC-18` --> `UC-20`):** Đối thủ nhấn **Khiếu nại (`Dispute`)**, nhập lý do và tải lên bắt buộc 1–3 ảnh bằng chứng phản bác (`JPG`, `PNG`, `WEBP`, $\le 5\text{ MB}$/tệp). Trận đấu chuyển sang trạng thái `DISPUTED`, tạm dừng đẩy nhánh cho cặp đấu này và hiển thị cảnh báo trên `Organizer Dashboard`.
  4. Organizer mở hàng đợi tranh chấp, đối chiếu tỉ số và bằng chứng của cả hai bên, nhập/chọn kết quả quyết định cuối cùng và lý do phân xử.
  5. Hệ thống ghi nhận kết quả chính thức (`CONFIRMED`), lưu bản ghi bất biến vào bảng `Audit Log` (người sửa, thời gian, tỉ số trước, tỉ số sau, lý do), cập nhật nhánh đấu/bảng xếp hạng và thông báo tới toàn bộ người theo dõi.

---

## 5. Yêu cầu chức năng (`Functional Requirements – FR`)

### 5.1. Module Xác thực, Hồ sơ & Đội tuyển (`FR-AUTH`, `FR-PROF`, `FR-TEAM`)

- **`FR-AUTH-01`:** Hệ thống phải cho phép người dùng đăng ký tài khoản bằng email, tên đăng nhập (`username`) và mật khẩu (tối thiểu 8 ký tự). Tài khoản mới mặc định có vai trò `PLAYER` trong `user_roles`, được phép chọn/tự bật ngay vai trò `ORGANIZER` (không qua bước duyệt `ADMIN`), tuyệt đối chặn tự gán `ADMIN`; `SPECTATOR` là vai trò xem công khai không cần đăng nhập và không lưu trong `user_roles`.
- **`FR-AUTH-02`:** Hệ thống phải xác thực người dùng khi đăng nhập và kiểm soát quyền truy cập mọi API/chức năng dựa trên ma trận `RBAC` (Mục 3.2).
- **`FR-AUTH-03`:** `ADMIN` phải có khả năng khóa (`SUSPENDED`) hoặc mở khóa (`ACTIVE`) tài khoản người dùng vi phạm quy định.
- **`FR-PROF-01`:** Người dùng phải có khả năng cập nhật thông tin cá nhân (tên hiển thị, ảnh đại diện, thông tin liên hệ Discord/Zalo) và quản lý nhiều `Player Gaming Profile` (mỗi hồ sơ gắn với một trò chơi và lưu `In-Game Name`, `In-Game ID/Tag`).
- **`FR-TEAM-01`:** Người dùng có vai trò `PLAYER` phải có khả năng tạo đội tuyển (tên đội, viết tắt/tag, logo, trò chơi chính) và tự động trở thành Đội trưởng (`Captain`).
- **`FR-TEAM-02`:** Đội trưởng phải có khả năng mời hoặc thêm thành viên vào đội, phân loại thành viên chính thức (`STARTER`) và dự bị (`SUBSTITUTE`), hoặc chuyển quyền Đội trưởng cho thành viên khác trong đội.

### 5.2. Module Trò chơi & Bộ quy tắc (`FR-GAME`)

- **`FR-GAME-01`:** `ADMIN` phải có khả năng tạo, cập nhật và bật/tắt trạng thái hoạt động của danh mục trò chơi trong hệ thống.
- **`FR-GAME-02`:** Hệ thống phải quản lý các bộ quy tắc (`Ruleset`) tách biệt khỏi lõi điều phối giải đấu (`Tournament/Bracket Engine`), mỗi bộ quy tắc gắn với mã phiên bản điều lệ cụ thể (ví dụ: `COC-5V5-V1`, `AOV-PRO-V1`, `GENERIC-V1`).
- **`FR-GAME-03`:** Bộ quy tắc `Generic Ruleset` phải hỗ trợ cấu hình hình thức thi đấu cá nhân hoặc đồng đội, thể thức loạt trận `BO1`, `BO3`, `BO5` và kiểm tra tính hợp lệ của tỉ số theo từng thể thức.
- **`FR-GAME-04`:** Bộ quy tắc `Clash of Clans Ruleset` phải hỗ trợ nhập 3 chỉ số thi đấu (`Tổng số Sao`, `Trung bình % phá hủy (0–100%)`, `Thời gian tấn công trung bình` tính trên các lượt có sao; `null` nếu đội `0` sao), tự động xác định đội thắng theo thứ tự ưu tiên 3 chỉ số này (bỏ qua tầng thời gian nếu cả hai đội đều `0` sao) và hỗ trợ nhập kết quả trận phân định hòa 1v1 (`Sudden-Death Tie-breaker`).
- **`FR-GAME-05`:** Bộ quy tắc `Liên Quân Mobile Ruleset` phải hỗ trợ kiểm tra giới hạn đội hình (tối thiểu 5 chính thức, tối đa 2 dự bị), cấu hình thể thức `BO3`, `BO5`, `BO7`, lưu kết quả từng ván (đội thắng ván, bên Xanh/Đỏ) và hỗ trợ nhập chỉ số phụ (`Tổng số trụ phá hủy`, `Tổng số mạng hạ gục`) cho các trận vòng bảng (`GROUP_STAGE`).

### 5.3. Module Quản lý giải đấu & Đăng ký (`FR-TOUR`, `FR-REG`)

- **`FR-TOUR-01`:** `ORGANIZER` phải có khả năng tạo giải đấu với các thông tin: tên giải, trò chơi, bộ quy tắc áp dụng, hình thức tham gia (Cá nhân/Đội), giới hạn số lượng tham dự tối đa, thời gian mở/đóng đăng ký, thời gian thi đấu dự kiến, thời gian chờ tự động xác nhận kết quả (`autoAcceptMinutes`) và mô tả thể lệ.
- **`FR-TOUR-02`:** Giải đấu mới tạo phải được lưu ở trạng thái `DRAFT` (chỉ Organizer nhìn thấy) để chỉnh sửa và xem trước cho đến khi Organizer nhấn `PUBLISH` chuyển sang `REGISTRATION_OPEN`.
- **`FR-TOUR-03`:** Hệ thống phải hỗ trợ cấu hình giải đấu gồm **1 giai đoạn** hoặc **nhiều giai đoạn nối tiếp (`Multi-stage`)**, trong đó mỗi giai đoạn (`Stage`) được cấu hình thể thức và chế độ khởi tạo độc lập.
- **`FR-TOUR-04`:** Trang khám phá giải đấu công khai phải cho phép `SPECTATOR` và người dùng đăng nhập tìm kiếm theo tên giải và lọc theo trò chơi, thể thức và trạng thái giải đấu.
- **`FR-REG-01`:** `PLAYER` (hoặc `Captain` đại diện đội) phải có khả năng gửi đơn đăng ký vào giải đang ở trạng thái `REGISTRATION_OPEN`. Hệ thống tự động kiểm tra: chưa đăng ký trùng trong giải, đội đạt đủ số thành viên tối thiểu (`Min Roster`) theo quy tắc giải, và giải chưa vượt quá số suất tối đa.
- **`FR-REG-02`:** `ORGANIZER` phải có khả năng cấu hình chế độ duyệt tự động (`Auto-Approve`) hoặc duyệt thủ công (`PENDING` --> `APPROVED` / `REJECTED`) từng đơn đăng ký.
- **`FR-REG-03`:** `ORGANIZER` phải có khả năng sử dụng chức năng `Quick Add` để nhập nhanh danh sách tên đội/người chơi trực tiếp vào giải đấu trước khi đóng đăng ký.
- **`FR-REG-04`:** Khi Organizer thực hiện đóng đăng ký (`REGISTRATION_CLOSED`), hệ thống phải khóa danh sách tham dự và khóa việc thay đổi thành viên (`Roster`) của các đội trong phạm vi giải đấu đó.

### 5.4. Module Nhánh đấu, Vòng bảng & Swiss Stage (`FR-BRAC`)

- **`FR-BRAC-01`:** Hệ thống chỉ cho phép khởi tạo nhánh/bảng đấu của Giai đoạn 1 sau khi giải đấu đã chuyển sang trạng thái `REGISTRATION_CLOSED` (`Pre-Bracket State Gate`).
- **`FR-BRAC-02`:** Với thể thức `Single Elimination`, hệ thống phải hỗ trợ cả chế độ **Tự động (`AUTO`: `RANDOM` hoặc `SEEDED`)** và **Thủ công (`MANUAL`)**; tự động tính toán và cấp suất miễn đấu (`BYE`) cho hạt giống cao nhất khi tổng số đội $N \neq 2^k$.
- **`FR-BRAC-03`:** Với thể thức `Chia bảng (Group Stage)` ở chế độ `MANUAL`, hệ thống phải cho phép Organizer cấu hình: số lượng bảng, số đội mỗi bảng, điểm khi thắng, bật/tắt tính hiệu số, thể thức trận (`BO-N` / `1 lượt Clan War`), số lượt gặp nhau (`1` hoặc `2` lượt) và số đội đi tiếp mỗi bảng; cho phép gán thủ công đội vào từng bảng, tự động sinh lịch đấu vòng tròn và tự động cập nhật **Bảng xếp hạng (`Group Standings`)**.
- **`FR-BRAC-04`:** Với thể thức `Swiss Stage` ở chế độ `MANUAL` (áp dụng cho Liên Quân Mobile, khóa 2 cấu hình chuẩn `N = 16` (`3W/3L`) và `N = 8` (`2W/2L`)), hệ thống phải dựng sơ đồ các nhánh hiệu số (`0-0` đến `3-2` với `N = 16`, hoặc `0-0` đến `2-1` với `N = 8`) với số cặp đấu mỗi nhánh bằng $\frac{\text{Số đội trong nhánh}}{2}$, cho phép Organizer nhập thủ công các cặp trận ở từng nhánh và tự động đánh dấu `Qualified` / `Eliminated` theo đúng ngưỡng của cấu hình.
- **`FR-BRAC-05`:** Với thể thức `Nhánh thắng-thua (Double Elimination)` ở chế độ `MANUAL`, hệ thống phải cho phép Organizer nhập thủ công các cặp đấu vòng đầu nhánh trên (`Upper Bracket`), tự động đẩy đội thắng đi tiếp ở nhánh trên, đẩy đội thua ở nhánh trên xuống đúng cặp đấu chờ ở nhánh dưới (`Lower Bracket`) và loại đội thua thêm 1 trận ở nhánh dưới.
- **`FR-BRAC-06`:** Khi giải đấu có nhiều giai đoạn, sau khi giai đoạn trước hoàn tất, `ORGANIZER` phải có khả năng chọn tập hợp các đội vượt qua giai đoạn trước (`Qualified` / Top bảng) để khởi tạo giai đoạn kế tiếp.

### 5.5. Module Trận đấu, Xác nhận kết quả & Thời gian thực (`FR-MATC`, `FR-RTIM`, `FR-DASH`)

- **`FR-MATC-01`:** `ORGANIZER` phải có khả năng gán hoặc điều chỉnh thời gian thi đấu dự kiến cho từng vòng đấu hoặc từng trận đấu cụ thể.
- **`FR-MATC-02`:** Người chơi tham gia trận đấu phải có khả năng nộp tỉ số theo đúng mẫu của `Ruleset` kèm tải lên 1–3 ảnh bằng chứng (`JPG`, `PNG`, `WEBP`, $\le 5\text{ MB}$/tệp).
- **`FR-MATC-03`:** Sau khi một bên nộp kết quả, hệ thống phải cho phép bên đối thủ nhấn `Confirm` (xác nhận) hoặc `Dispute` (khiếu nại kèm lý do và ảnh bằng chứng) trong khoảng thời gian `autoAcceptMinutes`; nếu quá hạn không phản hồi, hệ thống tự động xác nhận kết quả.
- **`FR-MATC-04`:** Khi trận đấu ở trạng thái `DISPUTED`, `ORGANIZER` phải có khả năng xem chi tiết báo cáo và bằng chứng của hai bên để nhập quyết định kết quả cuối cùng.
- **`FR-MATC-05`:** `ORGANIZER` phải có khả năng xử thua từng trận đấu đơn lẻ (`Forfeit / Walkover`) hoặc đặt lại trạng thái trận đấu (`Reset`) khi cần thiết.
- **`FR-MATC-06`:** Mọi thao tác can thiệp kết quả của `ORGANIZER` (phân xử `Dispute`, xử thua `Forfeit`, `Reset` hoặc sửa tỉ số) phải tự động ghi nhận vào bảng `Audit Log` (mã trận, người thực hiện, thời điểm UTC, giá trị cũ, giá trị mới, lý do) và không cho phép xóa sửa bản ghi log này.
- **`FR-RTIM-01`:** Hệ thống phải sử dụng `WebSocket` (STOMP) để đẩy cập nhật tức thì các `System Events` thuần (trạng thái trận đấu, tỉ số, sơ đồ nhánh đấu, bảng xếp hạng, trạng thái giải/stage) tới các client đang theo dõi giải đấu; không lưu bảng `notifications` hoặc `tournament_announcements` trong MVP (`ADR-004`).
- **`FR-RTIM-02`:** Khi kết nối `WebSocket` bị gián đoạn và kết nối lại, client phải tự động đồng bộ lại trạng thái mới nhất từ REST API để đảm bảo tính nhất quán dữ liệu.
- **`FR-DASH-01`:** Hệ thống phải cung cấp màn hình `Organizer Dashboard` tổng hợp số lượng đơn đăng ký chờ duyệt, tiến độ các giai đoạn/trận đấu và danh sách các trận đang `DISPUTED` cần xử lý ưu tiên.

---

## 6. Quy tắc nghiệp vụ & Mô hình trạng thái (`Business Rules & State Machines`)

### 6.1. Quy tắc nghiệp vụ chi tiết (`Business Rules – BR`)

| Mã BR       | Nhóm nghiệp vụ                        | Nội dung quy tắc bắt buộc                                                                                                                                                                                                                                                                                                                                                                                         |
| ----------- | ------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`BR-01`** | Đăng ký giải đấu                      | Một tài khoản người chơi (`Player`) hoặc một đội tuyển (`Team`) chỉ được phép có tối đa **01** đơn đăng ký hợp lệ (`PENDING` hoặc `APPROVED`) trong cùng một giải đấu.                                                                                                                                                                                                                                            |
| **`BR-02`** | Đăng ký giải đấu                      | Một người chơi không được phép thi đấu cho **02** đội tuyển khác nhau trong cùng một giải đấu.                                                                                                                                                                                                                                                                                                                    |
| **`BR-03`** | Đội hình (`Roster`)                   | Đội tuyển chỉ được duyệt tham gia giải khi số lượng thành viên đạt tối thiểu `Min Roster` và không vượt quá `Max Roster` theo quy định của bộ quy tắc giải đấu.                                                                                                                                                                                                                                                   |
| **`BR-04`** | Khóa dữ liệu trước giải               | Sau khi giải chuyển sang `REGISTRATION_CLOSED`, không thể thêm mới đơn đăng ký và đội trưởng không thể thêm/xóa thành viên đội trong giải đó.                                                                                                                                                                                                                                                                     |
| **`BR-05`** | Sinh nhánh `Single Elimination`       | Khi số lượng tham dự $N \neq 2^k$ ($N \ge 2$), số suất miễn đấu là $B = 2^{\lceil \log_2 N \rceil} - N$. Ở chế độ `SEEDED`, suất `BYE` bắt buộc cấp cho các hạt giống từ `Seed 1` đến `Seed B`.                                                                                                                                                                                                                   |
| **`BR-06`** | Xếp hạng vòng bảng – `Generic`        | Thứ tự xếp hạng trong mỗi bảng: **(1) Tổng điểm** $\rightarrow$ **(2) Hiệu số ván thắng-thua** _(nếu Organizer bật tùy chọn tính hiệu số)_ $\rightarrow$ **(3) Kết quả đối đầu trực tiếp (`Head-to-Head`)**.                                                                                                                                                                                                      |
| **`BR-07`** | Xếp hạng vòng bảng – `Liên Quân`      | Thứ tự xếp hạng trong mỗi bảng: **(1) Tổng điểm** $\rightarrow$ **(2) Hiệu số ván thắng-thua** _(nếu bật)_ $\rightarrow$ **(3) Đối đầu trực tiếp** $\rightarrow$ **(4) Tổng số trụ phá hủy** $\rightarrow$ **(5) Tổng số mạng hạ gục**.                                                                                                                                                                           |
| **`BR-08`** | Xếp hạng vòng bảng – `Clash of Clans` | Thứ tự xếp hạng trong mỗi bảng: **(1) Tổng điểm trận thắng** $\rightarrow$ **(2) Tổng số Sao tích lũy** $\rightarrow$ **(3) Trung bình % phá hủy (`0–100%`)** $\rightarrow$ **(4) Thời gian tấn công trung bình** _(thấp hơn xếp trên; tính trên các lượt có sao, `null` nếu `0` sao)_.                                                                                                                           |
| **`BR-09`** | Giới hạn `Swiss Stage`                | Thể thức `Swiss Stage` chỉ áp dụng cho trò chơi **Liên Quân Mobile** ở chế độ `MANUAL` với 2 cấu hình chuẩn: **`N = 16` (`3W/3L`)** và **`N = 8` (`2W/2L`)** (`ADR-007`). Ngoài 2 cấu hình này, hệ thống từ chối và yêu cầu dùng `Group Stage` hoặc `Single Elimination`.                                                                                                                                         |
| **`BR-10`** | Tiến trình `Swiss Stage`              | Với `N = 16`, đội đạt **3 thắng** (`3-0`, `3-1`, `3-2`) tự động `Qualified`, **3 thua** (`0-3`, `1-3`, `2-3`) tự động `Eliminated`. Với `N = 8`, đội đạt **2 thắng** (`2-0`, `2-1`) tự động `Qualified`, **2 thua** (`0-2`, `1-2`) tự động `Eliminated`. Số cặp đấu ở mỗi nhánh hiệu số luôn bằng $\frac{\text{Số đội hiện có trong nhánh}}{2}$.                                                                  |
| **`BR-11`** | Tiến trình `Double Elimination`       | Trong nhánh thắng-thua nhập thủ công, đội thua tại `Upper Bracket` rớt xuống vị trí tương ứng tại `Lower Bracket`; đội thua lần thứ hai tại `Lower Bracket` bị loại khỏi giai đoạn. Thể thức nhánh đấu không sử dụng bảng tính hiệu số.                                                                                                                                                                           |
| **`BR-12`** | Hợp lệ tỉ số `Best-of-N`              | Tỉ số loạt trận phải đạt đúng số ván thắng quy định để kết thúc loạt: `BO1` (`1-0`), `BO3` (`2-0`, `2-1`), `BO5` (`3-0`, `3-1`, `3-2`), `BO7` (`4-0`, `4-1`, `4-2`, `4-3`).                                                                                                                                                                                                                                       |
| **`BR-13`** | Phân định thắng thua `Clash of Clans` | Trong một trận Clan War, đội thắng được xác định tuần tự theo: **(1) Tổng số Sao cao hơn** $\rightarrow$ **(2) Trung bình % phá hủy (`0–100%`) cao hơn** $\rightarrow$ **(3) Thời gian tấn công trung bình thấp hơn** _(chỉ tính trên lượt có sao; nếu cả 2 đội `0` sao thì `avgAttackSeconds = null` và bỏ qua tầng 3)_ $\rightarrow$ **(4) Đội thắng trận tie-breaker 1v1** (nếu các chỉ số xét đều bằng nhau). |
| **`BR-14`** | Ràng buộc `Liên Quân Mobile`          | Đội hình đăng ký gồm 5 thành viên chính thức và tối đa 2 dự bị. Trong loạt trận `BO3/BO5/BO7`, hai đội luân phiên quyền chọn bên (Xanh/Đỏ) qua từng ván đấu.                                                                                                                                                                                                                                                      |
| **`BR-15`** | Bằng chứng & Tự động duyệt            | Mọi lần nộp kết quả từ người chơi (`UC-17`) và phản bác khiếu nại `Dispute` (`UC-18`) bắt buộc đính kèm **1–3 tệp ảnh** (`JPG/PNG/WEBP`, $\le 5\text{ MB}$/tệp, kiểm tra phần mở rộng và magic bytes thuần). Thời gian chờ xác nhận mặc định là **30 phút** (Organizer có thể cấu hình từ 15 đến 120 phút).                                                                                                       |
| **`BR-16`** | Toàn vẹn kết quả & `Audit Log`        | Trận đấu đã ở trạng thái `COMPLETED` hoặc `FORFEITED` không cho phép người chơi nộp lại kết quả. Chỉ `ORGANIZER` của giải mới được phép điều chỉnh/đặt lại kết quả và mọi thay đổi đều phải ghi vào `Audit Log`.                                                                                                                                                                                                  |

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

- `PENDING` --> `APPROVED` (Organizer duyệt hoặc hệ thống tự động duyệt) | `REJECTED` (Organizer từ chối).
- `PENDING` / `APPROVED` --> `WITHDRAWN` (Người chơi/Đội rút lui trước khi giải chuyển sang `REGISTRATION_CLOSED`).

#### 3. Vòng đời Trận đấu (`Match State`)

- **`SCHEDULED`:** Trận đấu đã được tạo cặp và gán lịch, chờ thi đấu.
- **`LIVE`:** Trận đấu đang trong khung giờ diễn ra.
- **`PENDING_CONFIRMATION`:** Một bên đã nộp tỉ số và ảnh bằng chứng, đang chạy đồng hồ đếm ngược chờ đối thủ xác nhận.
- **`DISPUTED`:** Đối thủ đã nhấn khiếu nại (`Dispute`), trận đấu tạm khóa tiến trình đẩy nhánh để chờ Organizer phân xử.
- **`COMPLETED`:** Kết quả trận đấu đã được xác nhận chính thức (bởi đối thủ, `Auto-Accept`, hoặc quyết định của Organizer).
- **`FORFEITED`:** Trận đấu kết thúc do Organizer xử thua một bên.
- **`BYE`:** Trận đấu miễn đấu tự động ở vòng 1 nhánh `Single Elimination` khi số đội không phải lũy thừa của 2.

#### 4. Vòng đời Bản nộp kết quả (`Result Submission State`)

- `SUBMITTED` --> `CONFIRMED` (Đối thủ nhấn `Confirm` hoặc hết hạn `Auto-Accept`).
- `SUBMITTED` --> `DISPUTED` (Đối thủ nhấn `Dispute`).
- `SUBMITTED` / `DISPUTED` / `CONFIRMED` --> `SUPERSEDED` (Khi Organizer nhập kết quả phân xử cuối cùng hoặc thực hiện `Reset` trận đấu).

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

### 8.1. Ma trận truy xuất (`Traceability Matrix`: Gap --> Feature --> Use Case --> FR)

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
