# Phase 2 – Product Research: Competitive Gap & Proposed Features

- **Mã tài liệu:** `AH-PROD-002`
- **Dự án:** ArenaHub – Multi-game Community Tournament Management Platform
- **Giai đoạn:** Phase 2 – Product Research (`AH-002`)
- **Tài liệu tham chiếu:** `01-research-plan.md` (`AH-DISC-001`), `02-secondary-research.md` (`AH-DISC-002`), `03-problem-analysis.md` (`AH-DISC-003`), `04-problem-statement-and-personas.md` (`AH-DISC-004`), `01-product-benchmarking-report.md` (`AH-PROD-001`)
- **Trạng thái:** Completed
- **Cập nhật lần cuối:** 07/12/2026

---

## 1. Mục tiêu & Nguyên tắc định vị sản phẩm

### 1.1. Mục tiêu tài liệu

Tài liệu này tổng hợp kết quả đối chiếu 10 tiêu chí giữa **Toornament**, **Challonge** và **Battlefy** từ báo cáo `01-product-benchmarking-report.md` (`AH-PROD-001`) kết hợp với 5 điểm nghẽn vận hành và 4 rào cản tiếp nhận đã chứng minh ở Phase 1 (`AH-DISC-003`, `AH-DISC-004`) nhằm:

1. Xác định các khoảng trống cạnh tranh (**Competitive Gaps**) mà ba nền tảng hiện hành chưa đáp ứng trọn vẹn cho giải đấu game cộng đồng quy mô nhỏ và vừa.
2. Định vị rõ giá trị cốt lõi và điểm khác biệt của **ArenaHub** (**Differentiation**).
3. Đề xuất danh sách tính năng định hướng (**Proposed Feature List**) phân tách rõ nhóm ứng viên cho phiên bản MVP và nhóm trì hoãn sang Post-MVP để làm đầu vào cho **Phase 3 – Requirement Analysis (`AH-003`)**.

### 1.2. Nguyên tắc quản trị phạm vi

- **Trạng thái đề xuất (`PROPOSED`):** Toàn bộ tính năng nêu trong Mục 4.1 của tài liệu này mang trạng thái **`PROPOSED`** (ứng viên định hướng), chưa phải phạm vi MVP đã phê duyệt chính thức (`CONFIRMED`).
- **Chốt phạm vi ở Phase 3:** Việc lựa chọn chính thức danh sách tính năng MVP, đặc tả Functional/Non-functional Requirements và Business Rules sẽ được thực hiện trong tài liệu SRS ở Phase 3 (`AH-003`).

---

## 2. Competitive Gap Analysis (Phân tích khoảng trống cạnh tranh)

Soi chiếu bảng ma trận so sánh 10 tiêu chí của **Toornament**, **Challonge** và **Battlefy** (`AH-PROD-001`) với bối cảnh vận hành giải đấu cộng đồng cho thấy 5 khoảng trống cạnh tranh chính:

### Gap 1: Sự đánh đổi giữa tốc độ thiết lập và khả năng kiểm soát quy trình

- **Hiện trạng trên 3 nền tảng tham khảo:** Challonge đạt mức `Full Support (Simplicity)` ở trải nghiệm khởi tạo gọn nhẹ và cơ chế nhập nhanh `Display Name` / `Bulk Add` không cần tài khoản, nhưng đánh đổi bằng việc thiếu quản lý đội hình chi tiết (`Partial / Workaround` ở Team Management) và thiếu xác nhận kết quả tự động (`Partial / Workaround` ở Result Verification). Ngược lại, Toornament và Battlefy cung cấp bộ kiểm soát đầy đủ nhưng yêu cầu cấu hình nhiều tầng menu hoặc bắt buộc 100% thành viên tạo tài khoản ngay từ đầu (`Partial / Workaround` ở UX), làm tăng tâm lý lo ngại công bố nhầm giải chưa hoàn chỉnh (`Organizer Launch Anxiety`).
- **Tác động tới người dùng mục tiêu:** Organizer cộng đồng (`Minh`) mất nhiều thời gian làm quen khi cần dựng giải nhanh, trong khi Team Captain/Player (`Hoàng`) gặp ma sát đăng ký ở các giải phong trào ngắn ngày.
- **Cơ hội cho ArenaHub:** Kết hợp luồng khởi tạo giải tinh gọn theo từng bước rõ ràng với chế độ lưu nháp (`Draft`) trước khi công bố (`Publish`), đồng thời tối giản thông tin khai báo ban đầu của đội tuyển.

### Gap 2: Thiếu cơ chế khóa trạng thái tuần tự trước khi chia nhánh (`Pre-Bracket State Gate`)

- **Hiện trạng trên 3 nền tảng tham khảo:** Cả ba nền tảng đều đạt `Full Support` ở thuật toán sinh nhánh `Single Elimination`, xếp hạt giống (`Seeding`) và phân bổ suất miễn đấu (`BYE`) cho số lượng đội lẻ (N ≠ 2^k). Tuy nhiên, trong vận hành thực tế, biến động danh sách sát giờ đấu hoặc công bố nhánh khi chưa loại bỏ hết đội vắng mặt (`No-show`) vẫn gây sai lệch hạt giống và suất `BYE`, buộc Organizer phải chỉnh sửa thủ công.
- **Tác động tới người dùng mục tiêu:** Organizer phải tự kiểm tra chéo danh sách đăng ký hợp lệ và quân số tối thiểu của từng đội trước khi bấm sinh nhánh.
- **Cơ hội cho ArenaHub:** Áp dụng chuỗi ràng buộc chuyển trạng thái (`Registration Open` → `Registration Closed / Roster Locked` → `Bracket Generated` → `Published`), chỉ cho phép sinh nhánh từ tập đơn đăng ký đã được duyệt và tự động ưu tiên cấp suất `BYE` cho các hạt giống đứng đầu.

### Gap 3: Thiếu hỗ trợ luật thi đấu đặc thù của từng tựa game (`Custom Rulesets`)

- **Hiện trạng trên 3 nền tảng tham khảo:** Ở Tiêu chí 4 (`Tournament Formats`), cả Toornament, Challonge và Battlefy đều ở trạng thái **`Not Supported (Custom Rules)`** — chỉ hỗ trợ tầng quy tắc phổ quát (`Generic Ruleset`: đếm số ván thắng `BO-N` hoặc tổng điểm nguyên).
- **Tác động tới người dùng mục tiêu:**
  - Với **Clash of Clans** (thể thức 5v5 Clan War), hệ thống hiện hành không thể kiểm tra hợp lệ và tự động phân định thắng thua theo bộ 3 chỉ số ưu tiên (**Tổng số Sao → Tổng % phá hủy → Thời gian tấn công trung bình**) hay kích hoạt trận phân định hòa 1v1.
  - Với **Liên Quân Mobile (Arena of Valor)**, các nền tảng phổ thông không quản lý đặc thù thay người dự bị tối đa theo từng mốc ván của loạt `BO3/BO5/BO7`, luân phiên chọn bên Xanh/Đỏ hay ghi nhận tỉ số xử thua tối thiểu theo điều lệ.
- **Cơ hội cho ArenaHub:** Thiết kế kiến trúc tách rời Core Tournament Engine khỏi Game Rules Engine (định hướng Strategy Pattern), hỗ trợ song song `Generic Ruleset` cho game phổ thông và `Custom Ruleset` gắn với phiên bản điều lệ cụ thể cho **Clash of Clans** và **Liên Quân Mobile**.

### Gap 4: Phân mảnh quy trình bằng chứng, xác nhận chéo & thiếu lưu vết phân xử

- **Hiện trạng trên 3 nền tảng tham khảo:** Ở Tiêu chí 7 (`Result Verification`), Challonge cho phép tải ảnh bằng chứng trực tiếp trong biểu mẫu nhập điểm nhưng thiếu cơ chế xác nhận chéo có thời hạn (`Auto-accept`) và thao tác xử thua `Remove` áp dụng cho toàn giải thay vì từng trận lẻ. Battlefy hỗ trợ `Confirm / Dispute / Auto-accept on timeout` và kiểm tra logic tỉ số `BO-N`, nhưng tách rời ảnh bằng chứng sang `Match Chat` và thiếu `Audit Log` khi Organizer nhấn `Reset`. Toornament có luồng `Unvalidated → Definitive Report` chuẩn mực nhưng cũng thiếu nhật ký lưu vết chi tiết các lần chỉnh sửa kết quả.
- **Tác động tới người dùng mục tiêu:** Người chơi phải gửi ảnh qua nhiều kênh khi có tranh chấp, còn Organizer thiếu công cụ truy vết lịch sử can thiệp tỉ số để đảm bảo tính minh bạch của giải đấu.
- **Cơ hội cho ArenaHub:** Hợp nhất luồng nộp tỉ số (kiểm tra hợp lệ theo thể thức/luật game) gắn liền tải ảnh bằng chứng trực tiếp (`Evidence Upload`), xác nhận chéo từ đối thủ kèm cơ chế tự động chấp nhận khi quá hạn, trạng thái tranh chấp (`Disputed`) để Organizer chốt quyết định cuối cùng, xử thua linh hoạt từng trận (`Forfeit`) và lưu nhật ký chỉnh sửa (`Audit Log`).

### Gap 5: Độ trễ cập nhật tiến độ giải đấu thời gian thực cho người chơi và khán giả

- **Hiện trạng trên 3 nền tảng tham khảo:** Ở Tiêu chí 8 (`Real-time Updates`), Toornament và Challonge ở mức `Partial / Workaround` — khán giả theo dõi nhánh đấu thường phải tải lại trang thủ công hoặc chờ Organizer nhắn cập nhật trên kênh chat ngoài nền tảng. Battlefy cập nhật tốt trên trang trận đấu của hai đội tham gia (`Full Support`), nhưng trải nghiệm theo dõi toàn cảnh nhánh đấu trực tiếp cho người xem công khai vẫn còn độ trễ.
- **Tác động tới người dùng mục tiêu:** Spectator (`Lan`) và các đội chờ thi đấu ở vòng kế tiếp không nắm bắt được kết quả vừa kết thúc ngay lập tức, làm tăng lượng câu hỏi lặp lại gửi tới ban tổ chức.
- **Cơ hội cho ArenaHub:** Tích hợp giao tiếp thời gian thực qua WebSocket để tự động đẩy cập nhật tỉ số trận đấu, tiến trình đi tiếp trên sơ đồ nhánh đấu và thông báo trạng thái giải tới cả người tham gia lẫn Spectator mà không cần tải lại trang.

---

## 3. ArenaHub's Differentiation (Định vị điểm khác biệt của ArenaHub)

Thay vì cạnh tranh trực diện ở phân khúc giải đấu esports thương mại quy mô hàng nghìn đội như Toornament hay Battlefy, **ArenaHub** định vị trở thành **nền tảng quản lý giải đấu cộng đồng đa trò chơi gọn nhẹ, minh bạch và am hiểu luật game**, tạo ra 5 điểm khác biệt cốt lõi:

1. **Kiến trúc luật thi đấu hai tầng (`Generic + Game-Specific Custom Rulesets`):** Cho phép vận hành mọi tựa game cơ bản thông qua `Generic Ruleset` (`BO1`, `BO3`, `BO5`), đồng thời cung cấp bộ quy tắc chuyên biệt gắn với phiên bản điều lệ cho **Clash of Clans** (tự động tính và phân định thắng thua theo Sao, % phá hủy, Thời gian tấn công trung bình) và **Liên Quân Mobile** (quản lý đội hình chính/dự bị và loạt trận `BO3/BO5/BO7`).
2. **Cân bằng giữa tốc độ khởi tạo và kỷ luật vận hành (`Draft Mode + Pre-Bracket State Gate`):** Học hỏi luồng thiết lập tinh gọn của Challonge kết hợp chế độ lưu nháp `Draft` của Toornament/Battlefy để xóa bỏ `Organizer Launch Anxiety`, đồng thời khóa chặt dữ liệu đăng ký trước khi sinh nhánh nhằm ngăn ngừa sai lệch hạt giống và suất `BYE`.
3. **Vòng khép kín xác nhận kết quả & lưu vết minh bạch:** Gắn trực tiếp `Evidence Upload` vào biểu mẫu nộp kết quả, kết hợp xác nhận chéo có thời hạn (`Confirm / Dispute / Auto-accept`), kiểm tra tính hợp lệ của tỉ số theo luật giải và lưu trữ `Audit Log` cho mọi thao tác phân xử/đặt lại tỉ số của Organizer.
4. **Cập nhật nhánh đấu & trận đấu thời gian thực cho toàn bộ cộng đồng:** Sử dụng WebSocket để đồng bộ tức thì trạng thái trận đấu và sơ đồ nhánh đấu cho cả người tham gia lẫn Spectator truy cập công khai không cần đăng nhập.
5. **Trải nghiệm tập trung, không phình tính năng (`Focused Community UX`):** Loại bỏ các cấu hình quảng cáo, bán vé hay phân cấp tổ chức phức tạp của nền tảng doanh nghiệp, giúp Organizer, Đội trưởng và Khán giả thao tác trực quan ngay từ lần truy cập đầu tiên trên cả máy tính và điện thoại.

---

## 4. Proposed Feature List (`PROPOSED` – Đầu vào cho Phase 3)

### 4.1. Nhóm A: Ứng viên cho phiên bản MVP (`Proposed MVP Candidates` – Trạng thái: `PROPOSED`)

Danh sách dưới đây tổng hợp các tính năng ứng viên được đề xuất để giải quyết trực tiếp 5 Competitive Gaps đã xác định. Mục 4.1.1 là bảng tóm tắt; Mục 4.1.2 là chi tiết từng tính năng.

#### 4.1.1. Bảng tóm tắt

| Mã đề xuất    | Module nghiệp vụ         | Tên tính năng (`PROPOSED`)                                         |
| ------------- | ------------------------ | ------------------------------------------------------------------ |
| `FEAT-MVP-01` | User & Profile           | Đăng ký, Đăng nhập & Phân quyền theo vai trò (`RBAC`)              |
| `FEAT-MVP-02` | User & Profile           | Hồ sơ người dùng & Hồ sơ game thủ (`Player Gaming Profile`)        |
| `FEAT-MVP-03` | Team Management          | Quản lý đội tuyển & Thành viên (`Team & Roster Management`)        |
| `FEAT-MVP-04` | Game & Ruleset           | Quản lý danh mục trò chơi & Phiên bản bộ quy tắc                   |
| `FEAT-MVP-05` | Game & Ruleset           | Bộ quy tắc phổ quát (`Generic Ruleset`)                            |
| `FEAT-MVP-06` | Game & Ruleset           | Bộ quy tắc đặc thù Clash of Clans (`CoC Ruleset`)                  |
| `FEAT-MVP-07` | Game & Ruleset           | Bộ quy tắc đặc thù Liên Quân Mobile (`AoV Ruleset`)                |
| `FEAT-MVP-08` | Tournament               | Khởi tạo giải đấu & Chế độ lưu nháp (`Draft / Publish`)            |
| `FEAT-MVP-09` | Tournament               | Khám phá giải đấu & Trang chi tiết giải công khai                  |
| `FEAT-MVP-10` | Registration             | Đăng ký tham gia (Cá nhân / Đội) & Xét duyệt đơn                   |
| `FEAT-MVP-11` | Registration             | Nhập danh sách nhanh cho giải cộng đồng (`Quick Add`)              |
| `FEAT-MVP-12` | Bracket Engine           | Khóa danh sách & Tự động sinh nhánh `Single Elimination`           |
| `FEAT-MVP-13` | Bracket Engine           | Tự động cập nhật tiến trình nhánh đấu (`Auto-Progression`)         |
| `FEAT-MVP-14` | Match & Verification     | Lập lịch trận đấu & Nộp kết quả kèm bằng chứng (`Evidence Upload`) |
| `FEAT-MVP-15` | Match & Verification     | Xác nhận chéo từ đối thủ & Tự động duyệt khi quá hạn               |
| `FEAT-MVP-16` | Match & Verification     | Xử lý tranh chấp (`Dispute`), xử thua (`Forfeit`) & `Audit Log`    |
| `FEAT-MVP-17` | Real-time & Notification | Cập nhật trạng thái trận đấu & nhánh đấu qua `WebSocket`           |
| `FEAT-MVP-18` | Organizer Dashboard      | Bảng điều khiển quản lý giải đấu (`Organizer Dashboard`)           |

#### 4.1.2. Chi tiết từng tính năng

**Module User & Profile**

- **`FEAT-MVP-01` – Đăng ký, Đăng nhập & Phân quyền theo vai trò (`RBAC`)**
  - _Gap / Căn cứ:_ Nền tảng cốt lõi (`AH-DISC-004`).
  - _Mô tả:_ Hỗ trợ phân tách quyền rõ ràng giữa `Admin`, `Organizer`, `Player` và quyền xem công khai của `Spectator`.
- **`FEAT-MVP-02` – Hồ sơ người dùng & Hồ sơ game thủ (`Player Gaming Profile`)**
  - _Gap / Căn cứ:_ Gap 1, `[EVID-05]`.
  - _Mô tả:_ Lưu trữ thông tin tài khoản và định danh trong game (`In-Game Name / ID`) theo từng tựa game để tái sử dụng khi đăng ký giải.

**Module Team Management**

- **`FEAT-MVP-03` – Quản lý đội tuyển & Thành viên (`Team & Roster Management`)**
  - _Gap / Căn cứ:_ Gap 1, Gap 3 (`[EVID-04]`, `[EVID-06]`).
  - _Mô tả:_ Tạo đội, gán vai trò Đội trưởng (`Captain`), mời/thêm thành viên với ngưỡng `Min/Max Roster` (phân tách thành viên chính thức và dự bị).

**Module Game & Ruleset**

- **`FEAT-MVP-04` – Quản lý danh mục trò chơi & Phiên bản bộ quy tắc**
  - _Gap / Căn cứ:_ Gap 3 (`[EVID-16]`).
  - _Mô tả:_ Cho phép `Admin` quản lý danh mục game và kích hoạt các bộ quy tắc gắn với phiên bản điều lệ cụ thể.
- **`FEAT-MVP-05` – Bộ quy tắc phổ quát (`Generic Ruleset`)**
  - _Gap / Căn cứ:_ Gap 3 (`[EVID-16]`).
  - _Mô tả:_ Hỗ trợ giải cá nhân hoặc đội tuyển, thể thức `BO1`, `BO3`, `BO5` và nhập/xác nhận tỉ số tiêu chuẩn.
- **`FEAT-MVP-06` – Bộ quy tắc đặc thù Clash of Clans (`CoC Ruleset`)**
  - _Gap / Căn cứ:_ Gap 3 (`[EVID-17]`).
  - _Mô tả:_ Hỗ trợ nhập và tự động kiểm tra/phân định thắng thua theo bộ 3 chỉ số: **Tổng số Sao → Tổng % phá hủy → Thời gian tấn công trung bình** (kèm xử lý trận tie-breaker).
- **`FEAT-MVP-07` – Bộ quy tắc đặc thù Liên Quân Mobile (`AoV Ruleset`)**
  - _Gap / Căn cứ:_ Gap 3 (`[EVID-18]`, `[EVID-19]`).
  - _Mô tả:_ Hỗ trợ giải đồng đội với giới hạn đội hình chính/dự bị, loạt trận `BO3`, `BO5`, `BO7`, theo dõi tỉ số từng ván và luật Cấm-Chọn Quốc tế.

**Module Tournament**

- **`FEAT-MVP-08` – Khởi tạo giải đấu & Chế độ lưu nháp (`Draft / Publish`)**
  - _Gap / Căn cứ:_ Gap 1 (`[EVID-01]`, `[EVID-25]`).
  - _Mô tả:_ Biểu mẫu tạo giải tinh gọn, cho phép lưu trạng thái `Draft` để kiểm tra cấu hình trước khi `Publish` công khai.
- **`FEAT-MVP-09` – Khám phá giải đấu & Trang chi tiết giải công khai**
  - _Gap / Căn cứ:_ Gap 5 (`[EVID-01]`).
  - _Mô tả:_ Cho phép người chơi và Spectator tìm kiếm, lọc giải theo trò chơi/trạng thái và xem toàn bộ thể lệ, lịch trình, danh sách tham gia.

**Module Registration**

- **`FEAT-MVP-10` – Đăng ký tham gia (Cá nhân / Đội) & Xét duyệt đơn**
  - _Gap / Căn cứ:_ Gap 1, Gap 2 (`[EVID-02]`, `[EVID-06]`).
  - _Mô tả:_ Kiểm tra điều kiện quân số đội tối thiểu, chặn đăng ký trùng lặp, hỗ trợ luồng duyệt đơn (`Pending → Accepted / Refused`) hoặc tự động duyệt.
- **`FEAT-MVP-11` – Nhập danh sách nhanh cho giải cộng đồng (`Quick Add`)**
  - _Gap / Căn cứ:_ Gap 1 (`[EVID-03]`, `[EVID-24]`).
  - _Mô tả:_ Cho phép Organizer thêm trực tiếp người chơi/đội tham gia vào giải cộng đồng nhỏ để giảm ma sát thao tác sát giờ đấu.

**Module Bracket Engine**

- **`FEAT-MVP-12` – Khóa danh sách & Tự động sinh nhánh `Single Elimination`**
  - _Gap / Căn cứ:_ Gap 2 (`[EVID-07]`, `[EVID-08]`, `[EVID-22]`).
  - _Mô tả:_ Ràng buộc đóng đăng ký trước khi chia nhánh; hỗ trợ xếp hạt giống (`Seeding`), tự động tính và cấp suất `BYE` cho hạt giống cao nhất khi N ≠ 2^k.
- **`FEAT-MVP-13` – Tự động cập nhật tiến trình nhánh đấu (`Auto-Progression`)**
  - _Gap / Căn cứ:_ Gap 2 (`[EVID-10]`, `[EVID-14]`).
  - _Mô tả:_ Tự động đẩy đội thắng vào đúng cặp đấu của vòng kế tiếp ngay khi kết quả trận đấu được xác nhận chính thức.

**Module Match & Verification**

- **`FEAT-MVP-14` – Lập lịch trận đấu & Nộp kết quả kèm bằng chứng (`Evidence Upload`)**
  - _Gap / Căn cứ:_ Gap 4 (`[EVID-09]`, `[EVID-11]`, `[EVID-12]`).
  - _Mô tả:_ Gán thời gian thi đấu theo vòng/trận; cho phép người chơi nộp tỉ số (tự động kiểm tra hợp lệ theo Ruleset) kèm tải ảnh chụp màn hình trực tiếp.
- **`FEAT-MVP-15` – Xác nhận chéo từ đối thủ & Tự động duyệt khi quá hạn**
  - _Gap / Căn cứ:_ Gap 4 (`[EVID-10]`).
  - _Mô tả:_ Cho phép đối thủ nhấn `Confirm` hoặc `Dispute` kết quả đã nộp; tự động xác nhận kết quả nếu hết thời gian chờ mà không có phản hồi.
- **`FEAT-MVP-16` – Xử lý tranh chấp (`Dispute`), xử thua (`Forfeit`) & `Audit Log`**
  - _Gap / Căn cứ:_ Gap 4 (`[EVID-12]`, `[EVID-13]`, `[EVID-14]`).
  - _Mô tả:_ Chuyển trận có khiếu nại sang trạng thái chờ phân xử để Organizer đối chiếu bằng chứng, chốt quyết định cuối cùng, xử thua từng trận và lưu vết mọi thay đổi tỉ số.

**Module Real-time & Notification**

- **`FEAT-MVP-17` – Cập nhật trạng thái trận đấu & nhánh đấu qua `WebSocket`**
  - _Gap / Căn cứ:_ Gap 5 (`[EVID-15]`, `[EVID-23]`).
  - _Mô tả:_ Đồng bộ tức thì tỉ số trận đấu, thay đổi trên sơ đồ nhánh đấu và thông báo giải đấu tới người chơi và Spectator.

**Module Organizer Dashboard**

- **`FEAT-MVP-18` – Bảng điều khiển quản lý giải đấu (`Organizer Dashboard`)**
  - _Gap / Căn cứ:_ Gap 1, Gap 4 (`[EVID-20]`).
  - _Mô tả:_ Tập trung toàn bộ tác vụ duyệt đăng ký, điều phối nhánh đấu, giám sát các trận đang diễn ra và hàng đợi xử lý tranh chấp tại một màn hình.

---

### 4.2. Nhóm B: Loại trừ khỏi MVP / Đẩy sang Post-MVP (`Excluded / Deferred Features` – Trạng thái: `DEFERRED`)

Nhằm tuân thủ nguyên tắc chống phình phạm vi (**Scope Creep** – Phần VII, Mục 7.1 của Kế hoạch phát triển dự án) và đảm bảo hoàn thành MVP trong 8 tuần, các tính năng sau được loại trừ khỏi phạm vi MVP ban đầu:

| Mã đề xuất    | Tên tính năng (`DEFERRED`)                                        | Nền tảng tham chiếu             |
| ------------- | ----------------------------------------------------------------- | ------------------------------- |
| `FEAT-FUT-01` | Thể thức nhánh thắng – nhánh thua (`Double Elimination`)          | Challonge, Battlefy, Toornament |
| `FEAT-FUT-02` | Thể thức vòng tròn (`Round Robin`) & Hệ Thụy Sĩ (`Swiss`)         | Challonge, Battlefy, Toornament |
| `FEAT-FUT-03` | Mô phỏng Cấm-Chọn (`Ban/Pick`) trực tiếp theo từng lượt tướng     | Liên Quân Mobile (`[EVID-18]`)  |
| `FEAT-FUT-04` | Chia sẻ chiến thuật (`Strategy Sharing`) & Bình luận cộng đồng    | Mở rộng cộng đồng               |
| `FEAT-FUT-05` | Bảng xếp hạng toàn hệ thống bằng `Redis Sorted Set`               | Mở rộng hiệu năng               |
| `FEAT-FUT-06` | Tích hợp API chính thức từ nhà phát hành game                     | Supercell / Garena APIs         |
| `FEAT-FUT-07` | Quản lý lệ phí tham gia & Phân phối quỹ giải thưởng               | Matcherino (`[EVID-21]`)        |
| `FEAT-FUT-08` | Hệ thống nhắn tin trực tiếp trong từng trận (`In-app Match Chat`) | Battlefy (`[EVID-10]`)          |
| `FEAT-FUT-09` | Thống kê chuyên sâu & Xuất báo cáo phân tích giải đấu             | Toornament (Gói Pro)            |

**Lý do trì hoãn sang Post-MVP:**

- **`FEAT-FUT-01`:** Tăng đáng kể độ phức tạp của thuật toán ghép nhánh rớt và kiểm thử trường hợp biên; `Single Elimination` đủ đáp ứng luồng cốt lõi của MVP.
- **`FEAT-FUT-02`:** Yêu cầu thêm bộ tính điểm xếp hạng vòng bảng và thuật toán ghép cặp động qua từng vòng.
- **`FEAT-FUT-03`:** Cần đồng bộ trạng thái thời gian thực theo từng giây cho 10 người chơi; ở MVP chỉ cần ghi nhận kết quả ván đấu và ràng buộc tỉ số loạt trận.
- **`FEAT-FUT-04`:** Thuộc nhóm tính năng mạng xã hội, không giải quyết trực tiếp 5 điểm nghẽn vận hành cốt lõi của vòng đời giải đấu.
- **`FEAT-FUT-05`:** Ở quy mô MVP, thứ hạng trong từng giải đấu được suy xuất trực tiếp từ nhánh đấu PostgreSQL; chỉ bổ sung Leaderboard tích lũy khi có nhiều chuỗi giải.
- **`FEAT-FUT-06`:** Phụ thuộc vào quyền truy cập API bên thứ ba và cơ chế xác thực tài khoản game phức tạp; quy trình nộp ảnh bằng chứng + xác nhận chéo đã đảm bảo tính khả thi cho MVP.
- **`FEAT-FUT-07`:** Liên quan đến thanh toán tài chính và quy định pháp lý, vượt ngoài phạm vi kỹ thuật của dự án cá nhân 8 tuần.
- **`FEAT-FUT-08`:** Các cộng đồng hiện tại đã sử dụng quen thuộc Discord/Zalo để trao đổi; việc xây dựng thêm hệ thống chat riêng làm phân tán nguồn lực phát triển MVP.
- **`FEAT-FUT-09`:** Chỉ mang lại giá trị rõ rệt sau khi hệ thống đã tích lũy lịch sử nhiều giải đấu thực tế.

---

## 5. Rà soát nghiệm thu Phase 2 & Đầu vào chuyển giao sang Phase 3

### 5.1. Đối chiếu tiêu chí hoàn thành Phase 2 (`AH-002`)

1. **Khảo sát & phân tích 3 sản phẩm tham khảo (Toornament, Challonge, Battlefy):** Đạt (`01-product-benchmarking-report.md` – `AH-PROD-001`).
2. **Hoàn thiện Feature Comparison Matrix theo đủ 10 tiêu chí chuẩn:** Đạt (Mục 3 của `AH-PROD-001`).
3. **Đánh giá Competitive Gap gắn với bằng chứng Phase 1:** Đạt (5 Competitive Gaps tại Mục 2 của tài liệu này).
4. **Xác định điểm khác biệt của ArenaHub (`Differentiation`):** Đạt (5 trụ cột định vị tại Mục 3).
5. **Xây dựng Proposed Feature List tách bạch MVP vs. Post-MVP:** Đạt (`18` ứng viên MVP và `9` tính năng trì hoãn tại Mục 4, giữ nguyên trạng thái `PROPOSED`).

### 5.2. Các quyết định cần chốt tại Phase 3 – Requirement Analysis (`AH-003`)

Khi chuyển sang xây dựng tài liệu **Software Requirements Specification (SRS)** ở Phase 3, Product Owner / Tech Lead cần xem xét và chốt chính thức các nội dung đang ở trạng thái **`OPEN`** sau:

1. **Chốt phạm vi MVP chính thức (`CONFIRMED`):** Xác nhận danh sách chính thức từ 18 ứng viên `FEAT-MVP-01` → `FEAT-MVP-18`, đặc biệt là quyết định triển khai đồng thời cả hai `Custom Ruleset` (`Clash of Clans` và `Liên Quân Mobile`) hay ưu tiên một bộ quy tắc trước.
2. **Quy tắc nghiệp vụ chi tiết (`Business Rules`):**
   - Quy tắc xác định thứ tự hạt giống (`Seeding`) và sơ đồ phân bổ suất `BYE` chuẩn hóa cho nhánh `Single Elimination`.
   - Thời gian chờ mặc định cho cơ chế tự động chấp nhận tỉ số (`Auto-accept timeout`) và quy định xử thua (`Forfeit / Walkover`) từng trận.
   - Giới hạn định dạng, dung lượng tệp ảnh bằng chứng (`Evidence Upload`) và các trường thông tin bắt buộc lưu trong `Audit Log` khi Organizer can thiệp kết quả.
3. **Mô hình trạng thái (`State Machine`):** Chuẩn hóa đầy đủ các trạng thái và điều kiện chuyển trạng thái của `Tournament`, `Registration`, `Match` và `Match Result / Dispute`.
