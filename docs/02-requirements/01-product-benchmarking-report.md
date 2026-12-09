# Phase 2 – Product Research: Product Benchmarking Report

- **Mã tài liệu:** `AH-PROD-001`
- **Dự án:** ArenaHub – Multi-game Community Tournament Management Platform
- **Giai đoạn:** Phase 2 – Product Research (`AH-002`)
- **Tài liệu tham chiếu:** `01-research-plan.md` (`AH-DISC-001`), `02-secondary-research.md` (`AH-DISC-002`), `03-problem-analysis.md` (`AH-DISC-003`), `04-problem-statement-and-personas.md` (`AH-DISC-004`)
- **Trạng thái:** Completed
- **Cập nhật lần cuối:** 07/12/2026

---

## 1. Mục tiêu, Phạm vi & Quy chuẩn đánh giá

### 1.1. Mục tiêu nghiên cứu sản phẩm tham khảo

Báo cáo này thực hiện đối chiếu chuyên sâu ba nền tảng quản lý giải đấu hiện hành gồm **Toornament**, **Challonge** và **Battlefy** nhằm:

1. Phân tích cách từng nền tảng thiết kế luồng nghiệp vụ xuyên suốt vòng đời giải đấu dưới góc nhìn của ba nhóm vai trò chính: **Organizer**, **Player / Team**, và **Spectator**.
2. Đánh giá điểm mạnh nghiệp vụ cần học hỏi cùng các hạn chế về trải nghiệm người dùng (UI/UX) hoặc rào cản tiếp nhận đã được nhận diện ở Phase 1 (`[EVID-01]` → `[EVID-25]`).
3. Tạo cơ sở dữ liệu khách quan cho tài liệu `02-competitive-gap-and-features.md` (`AH-PROD-002`) để xác định khoảng trống cạnh tranh (Competitive Gap) và đề xuất danh sách tính năng định hướng cho ArenaHub.

### 1.2. Ranh giới phạm vi Phase 2

- **Không sao chép máy móc:** Việc một nền tảng tham khảo sở hữu một tính năng cụ thể không đồng nghĩa ArenaHub phải triển khai tính năng tương tự; mọi tính năng học hỏi đều phải gắn với bài toán và điểm nghẽn đã chứng minh ở Phase 1.
- **Chưa chốt phạm vi MVP:** Các nhận định trong báo cáo này phục vụ việc định vị sản phẩm; việc chốt chính thức danh sách tính năng MVP (`CONFIRMED`), viết Functional/Non-functional Requirements và Business Rules thuộc **Phase 3 – Requirement Analysis (`AH-003`)**.

### 1.3. Quy chuẩn nhãn đánh giá & Phân loại nguồn nhận định

**Nhãn mức độ hỗ trợ tính năng trên phiên bản miễn phí / tiêu chuẩn:**

- **`Full Support`**: Nền tảng hỗ trợ đầy đủ quy trình nghiệp vụ ngay ở gói miễn phí, không cần công cụ ngoài hỗ trợ.
- **`Partial / Workaround`**: Nền tảng chỉ hỗ trợ một phần quy trình hoặc buộc người dùng xử lý gián tiếp thông qua thao tác thủ công/công cụ bên ngoài.
- **`Paid Tier Only`**: Tính năng chỉ mở khóa khi nâng cấp lên gói trả phí (như gói Pro/Enterprise).
- **`Not Supported`**: Nền tảng không hỗ trợ cơ chế nghiệp vụ này.

**Nhãn phân loại nguồn nhận định:**

- **`[Verified Mechanism]`**: Cơ chế nghiệp vụ đã được xác minh trực tiếp qua tài liệu chính thức của nền tảng (`[EVID-01]` → `[EVID-16]`) hoặc giao diện vận hành thực tế.
- **`[UI/UX Observation]`**: Đánh giá về độ trực quan, số bước thao tác, luồng điều hướng và khả năng hiển thị trên thiết bị của người phân tích.
- **`[Reasonable Assumption]`**: Suy luận logic từ cấu trúc sản phẩm kết hợp với bối cảnh giải đấu cộng đồng đã phân tích ở Phase 1.

---

## 2. Phân tích chuyên sâu từng nền tảng tham khảo

### 2.1. Toornament

#### Định vị & Đối tượng mục tiêu

- Toornament được thiết kế theo hướng nền tảng quản trị giải đấu chuyên sâu, phục vụ các đơn vị tổ chức sự kiện esports bán chuyên đến chuyên nghiệp, giải đấu nhiều giai đoạn hoặc chuỗi giải có hệ thống phân quyền quản trị nhiều nhân sự (`[Verified Mechanism]`: `[EVID-01]`, `[EVID-20]`).

#### Cơ chế vận hành nổi bật (`[Verified Mechanism]`)

- **Kiến trúc khởi tạo phân cấp (`Project → Tournament`):** Organizer tạo một `Project` tổng trước khi khởi tạo từng `Tournament` bên trong, hỗ trợ mời nhiều `Administrator` cùng phân quyền quản lý và kiểm soát trạng thái hiển thị `Private` (ẩn khi đang cấu hình) hoặc `Publish` (công khai kèm widget nhúng và liên kết đăng ký) (`[EVID-01]`).
- **Kiểm soát đăng ký & hồ sơ hai tầng (`Team` vs. `Player`):** Cho phép giới hạn số lượng đăng ký, đặt khung thời gian mở/đóng, bắt buộc sử dụng đội cố định (`Permanent Teams`), kiểm tra điều kiện hồ sơ (`Country`, `Birthdate`) và tạo các trường thông tin tùy chỉnh (`Custom Fields`) tách biệt cho cấp đội và cấp từng thành viên (`In-Game ID`, `Discord ID`) (`[EVID-02]`, `[EVID-05]`). Đơn đăng ký đi qua vòng đời `Pending` → `Accepted / Refused` (hoặc tự động duyệt) kèm email thông báo tùy biến (`[EVID-02]`).
- **Cấu hình quy mô đội hình & thể thức trận kế thừa:** Thiết lập ngưỡng thành viên `Min/Max` (khoảng chênh lệch dành cho dự bị `Stand-Ins` và huấn luyện viên `Coach`) (`[EVID-04]`). Hỗ trợ cấu hình thể thức trận (`Single game`, `BO-N`, `Home and away`, `Fixed games`) và cơ chế tính điểm (`Score-based`, `Result-based`) theo 5 cấp kế thừa từ `Tournament` xuống `Stage`, `Group`, `Round` và `Match` (`[EVID-16]`).
- **Quy trình phân xử tranh chấp chuẩn hóa:** Khi một bên báo cáo tỉ số và đối thủ nhấn `Dispute` kèm tỉ số đối lập, trận đấu tự động chuyển sang trạng thái tạm treo `unvalidated` cho đến khi Admin xem xét cả hai báo cáo và nhập kết quả quyết định cuối cùng (`definitive report`) (`[EVID-13]`).

#### Điểm mạnh nên học hỏi

- Tách bạch rõ trạng thái chuẩn bị (`Private`) với công bố (`Publish`), giúp giảm tâm lý lo công bố nhầm giải chưa hoàn thiện (`[EVID-01]`, `[EVID-25]`).
- Cấu trúc dữ liệu `Team` và `Player` hai tầng kèm `In-Game ID` rõ ràng (`[EVID-05]`).
- Luồng trạng thái tranh chấp `Reported → Unvalidated → Admin Definitive Report` mạch lạc, bảo toàn tính toàn vẹn nhánh đấu (`[EVID-13]`).

#### Hạn chế & Rào cản UX cần tránh

- **Độ phức tạp cấu hình cao (`[UI/UX Observation]`):** Bảng điều khiển chia nhiều tầng menu (`Settings`, `Participants`, `Structure`, `Matches`, `Placements`) khiến người tổ chức giải cộng đồng nhỏ mất nhiều thời gian làm quen và dễ gặp `Organizer Launch Anxiety` (`[EVID-25]`).
- **Giới hạn gói miễn phí (`[Verified Mechanism]`):** Một số trường tùy biến mở rộng (như nhóm trường tiếp thị/mạng xã hội) chỉ khả dụng từ gói trả phí `Pro` (`[EVID-05]`).
- **Thiếu luật đặc thù game (`[Verified Mechanism]`):** Không tích hợp sẵn logic kiểm tra và phân định hòa đa tầng cho Clash of Clans (`[EVID-17]`) hay ràng buộc đội hình/tỉ số loạt trận cho Liên Quân Mobile (`[EVID-18]`).

---

### 2.2. Challonge

#### Định vị & Đối tượng mục tiêu

- Challonge tập trung vào sự gọn nhẹ, tốc độ khởi tạo nhánh đấu nhanh và khả năng tiếp cận tức thì, là lựa chọn phổ biến cho các giải cộng đồng quy mô nhỏ và giải định kỳ hàng tuần (`weeklies / locals`) (`[Verified Mechanism]`: `[EVID-21]`, `[EVID-24]`).

#### Cơ chế vận hành nổi bật (`[Verified Mechanism]`)

- **Tiếp nhận người tham gia không ma sát tài khoản (`Display Name` & `Bulk Add`):** Ngoài trang đăng ký công khai, Organizer có thể nhập trực tiếp tên hiển thị (`Display Name`) hoặc dán danh sách nhiều người/đội cùng lúc (`Bulk Add` theo định dạng `Display Name`, `Username` hoặc `Email`) mà **không bắt buộc người chơi phải tạo tài khoản Challonge** (`[EVID-03]`). Hỗ trợ chỉnh sửa tên (`Edit`), thay thế người chơi (`Substitute`) hoặc xóa (`Remove`) trực tiếp trên danh sách (`[EVID-03]`).
- **Thuật toán sinh nhánh loại trực tiếp & Xử lý `BYE`:** Tự động tính toán suất miễn đấu (`BYE`) khi tổng số đội N ≠ 2^k bằng cách tổ chức vòng sơ loại cho nhóm hạt giống thấp và dồn các suất `BYE` để đưa nhánh về lũy thừa của 2 từ Vòng 2 (`[EVID-07]`).
- **Đính kèm bằng chứng & Nhập tỉ số theo set:** Khi bật `Match Attachments`, người chơi có thể tải ảnh chụp màn hình kèm mô tả giải thích trước khi nhập tỉ số từng set (`Add A Set`) và xác nhận đội thắng (`Verify The Winner`) (`[EVID-11]`).
- **Xử lý bỏ cuộc & Thông báo giải:** Thao tác `Remove` một người/đội đang thi đấu sẽ gạch tên trên nhánh đấu và tự động tính xử thua (`Forfeit`) cho toàn bộ các trận đang mở của đối tượng đó để đẩy đối thủ đi tiếp (`[EVID-14]`). Hỗ trợ tạo và ghim thông báo (`Tournament Announcements`) gửi qua thông báo nội bộ, email và liên kết chia sẻ (`[EVID-15]`).

#### Điểm mạnh nên học hỏi

- Luồng tạo giải đấu gói gọn trong một biểu mẫu trực quan, cho phép dựng nhánh và vận hành chỉ trong vài phút (`[UI/UX Observation]`).
- Cơ chế `Display Name` và `Bulk Add` giải quyết hiệu quả tình trạng người chơi xác nhận sát giờ hoặc ngại tạo tài khoản mới ở giải phong trào (`[EVID-03]`, `[EVID-24]`).
- Gộp chung bước tải ảnh bằng chứng (`Attachments`) và nhập điểm (`Report Scores`) trong cùng một luồng thao tác của người chơi (`[EVID-11]`).

#### Hạn chế & Khoảng trống nghiệp vụ

- **Quản lý đội tuyển sơ sài (`[Verified Mechanism]`):** Không hỗ trợ cấu trúc quản lý thành viên chính thức/dự bị (`Min/Max Roster`), liên kết mời đồng đội hay phân quyền đội trưởng chuyên sâu ở gói cơ bản.
- **Thiếu quy trình xác nhận chéo & tự động duyệt (`[Verified Mechanism]`):** Không có đồng hồ đếm ngược để đối thủ `Confirm / Dispute` và tự động chấp nhận tỉ số khi hết giờ (`Auto-accept`).
- **Xử thua thiếu linh hoạt (`[Verified Mechanism]`):** Cơ chế `Remove` áp dụng `Forfeit` cho toàn bộ các trận đang mở trong giải thay vì xử thua từng trận đơn lẻ (`[EVID-14]`).
- **Cập nhật nhánh đấu tĩnh (`[UI/UX Observation]`):** Khán giả theo dõi nhánh đấu thường phải tải lại trang thủ công để thấy tỉ số mới nhất nếu không bật tính năng truyền hình/tích hợp mở rộng.

---

### 2.3. Battlefy

#### Định vị & Đối tượng mục tiêu

- Battlefy định vị theo hướng vận hành giải đấu trực tuyến khép kín trong ngày thi đấu (`Game Day Experience`), mạnh về tự động hóa quy trình lập đội, điểm danh trận đấu và xác nhận kết quả giữa hai bên thi đấu (`[Verified Mechanism]`: `[EVID-06]`, `[EVID-10]`, `[EVID-21]`).

#### Cơ chế vận hành nổi bật (`[Verified Mechanism]`)

- **Luồng lập đội & Kích hoạt tham gia tự động (`Auto-Join`):** Đội trưởng chọn đội sẵn có theo game hoặc tạo đội mới ngay trong luồng đăng ký, chia sẻ `Invite Link` để đồng đội tự điền thông tin gia nhập; hệ thống hiển thị số thành viên còn thiếu và kích hoạt `Auto-Join` ngay khi đội đạt đủ quân số tối thiểu (`[EVID-06]`).
- **Quản lý đội hình `Active Roster` & Khóa nhân sự:** Cho phép đội tự do luân chuyển sử dụng các thành viên chính thức (`Starters`) và dự bị (`Substitutes`) thuộc danh sách `Active Roster` giữa các trận, đồng thời khóa chỉnh sửa danh sách và thông tin đăng ký (`In-Game Name`) khi giải bắt đầu (`[EVID-06]`).
- **Kiểm soát `Seeding` gắn với phân bổ `BYE`:** Bắt buộc tạo suất `BYE` khi số đội không phải lũy thừa của 2 và luôn ưu tiên cấp suất `BYE` cho nhóm hạt giống cao nhất (`higher seeds first`), cho phép Organizer điều phối đội nhận `BYE` thông qua thứ tự hạt giống (`[EVID-08]`).
- **Tự động hóa điều phối & Xác nhận chéo trên `Match Page`:** Hỗ trợ điểm danh từng trận (`Match Check-in`: nút `I'm Ready` kèm đồng hồ đếm ngược tự động xử thua bên vắng mặt) (`[EVID-10]`). Sau trận đấu, người chơi báo cáo tỉ số từng ván; nếu bật xác nhận đối thủ, hệ thống chạy đồng hồ đếm ngược để đối thủ `Confirm` hoặc `Dispute`, và tự động chấp nhận kết quả (`accepted automatically`) nếu hết giờ mà đối thủ không phản hồi (`[EVID-10]`).
- **Kiểm tra hợp lệ tỉ số theo `Best-of-N` & Đặt lại trận (`Reset`):** Hệ thống tự động chặn các tỉ số vô lý so với thể thức đã chọn (ví dụ trận `BO3` chỉ nhận `2-0` hoặc `2-1`, báo lỗi nếu nhập `3-0`), đồng thời cho phép Organizer nhấn `Reset` để đưa trận đấu về trạng thái ban đầu khi cần (`[EVID-12]`).

#### Điểm mạnh nên học hỏi

- Cơ chế `Auto-Join` dựa trên quân số tối thiểu giúp tự động hóa việc kiểm tra điều kiện đủ người của đội tuyển (`[EVID-06]`).
- `Match Check-in` (`I'm Ready` + đếm ngược) giảm mạnh khối lượng gọi trận và xử thua vắng mặt thủ công của Organizer (`[EVID-10]`).
- Quy trình xác nhận chéo có thời hạn (`Confirm / Dispute / Auto-accept on timeout`) giúp trận đấu tự động trôi chảy mà không phụ thuộc 100% vào trọng tài (`[EVID-10]`).
- Kiểm tra ràng buộc logic tỉ số theo `Best-of-N` ngăn ngừa lỗi nhập liệu cơ bản (`[EVID-12]`).

#### Hạn chế & Rào cản UX cần tránh

- **Rào cản tài khoản bắt buộc cho toàn đội (`[Verified Mechanism]`):** Mọi thành viên trong đội đều phải có tài khoản Battlefy và truy cập link mời để điền thông tin trước khi đội hoàn tất đăng ký, gây ma sát lớn cho các giải phong trào nhanh (`[EVID-06]`, `[EVID-25]`).
- **Bất tiện khi sửa thông tin sau giờ bắt đầu (`[Verified Mechanism]`):** Người chơi muốn sửa `In-Game Name` sau khi giải chạy phải rời giải (`Unjoin`) đăng ký lại hoặc nhờ Organizer sửa tay từng người (`[EVID-06]`).
- **Tách rời biểu mẫu nhập điểm với ảnh bằng chứng & Thiếu Audit Log (`[Verified Mechanism]`):** Ảnh bằng chứng thường phải gửi qua `Match Chat` thay vì gắn trực tiếp vào form báo cáo tỉ số (`[EVID-10]`), và thao tác `Reset` của Organizer chưa lưu vết lịch sử chỉnh sửa (`[EVID-12]`).

---

## 3. Feature Comparison Matrix (Ma trận so sánh 10 tiêu chí)

Phần này đối chiếu trực tiếp ba nền tảng tham khảo theo 10 tiêu chí chuẩn của dự án. Mục 3.1 là bảng tóm tắt nhãn mức độ hỗ trợ; Mục 3.2 là chi tiết cơ chế cốt lõi của từng tiêu chí.

### 3.1. Bảng tóm tắt mức độ hỗ trợ

| STT | Tiêu chí                 | Toornament                                        | Challonge                                         | Battlefy                                             |
| --- | ------------------------ | ------------------------------------------------- | ------------------------------------------------- | ---------------------------------------------------- |
| 1   | Tournament Creation      | `Full Support`                                    | `Full Support`                                    | `Full Support`                                       |
| 2   | Participant Registration | `Full Support`                                    | `Full Support`                                    | `Full Support`                                       |
| 3   | Team Management          | `Full Support`                                    | `Partial / Workaround`                            | `Full Support`                                       |
| 4   | Tournament Formats       | `Full (Generic)` / `Not Supported (Custom Rules)` | `Full (Generic)` / `Not Supported (Custom Rules)` | `Full (Generic)` / `Not Supported (Custom Rules)`    |
| 5   | Bracket Management       | `Full Support`                                    | `Full Support`                                    | `Full Support`                                       |
| 6   | Match Management         | `Full Support`                                    | `Partial / Workaround`                            | `Full Support`                                       |
| 7   | Result Verification      | `Full (Dispute)` / `Partial (Evidence & Audit)`   | `Partial / Workaround`                            | `Full (Verification)` / `Partial (Evidence & Audit)` |
| 8   | Real-time Updates        | `Partial / Workaround`                            | `Partial / Workaround`                            | `Full Support`                                       |
| 9   | Leaderboard              | `Full Support`                                    | `Full Support`                                    | `Full Support`                                       |
| 10  | User Experience (UI/UX)  | `Partial / Workaround`                            | `Full (Simplicity)`                               | `Partial / Workaround`                               |

### 3.2. Chi tiết theo từng tiêu chí

#### Tiêu chí 1 – Tournament Creation

_Thiết lập giải, Draft/Preview, độ phức tạp._

- **Toornament – `Full Support`:** Phân cấp `Project → Tournament`, tách trạng thái `Private` và `Publish`, phân quyền nhiều Admin (`[EVID-01]`). Nhiều tầng cấu hình nên độ phức tạp cao (`[UI/UX Observation]`).
- **Challonge – `Full Support`:** Khởi tạo trên một màn hình gọn nhẹ, tốc độ dựng giải nhanh nhất; hỗ trợ lưu nháp/ẩn giải trước khi công bố (`[UI/UX Observation]`).
- **Battlefy – `Full Support`:** Khởi tạo theo từng bước hướng dẫn (`Wizard`: Basic Info, Format, Registration, Rules), hỗ trợ lưu nháp `Draft` trước khi `Publish` (`[UI/UX Observation]`).

#### Tiêu chí 2 – Participant Registration

_Cá nhân/Đội, duyệt đơn, nhập nhanh, check-in._

- **Toornament – `Full Support`:** Tự đăng ký qua link, duyệt đơn `Pending → Accepted/Refused`, điều kiện hồ sơ (`Country`, `Birthdate`), `Custom Fields` (`[EVID-02]`, `[EVID-05]`). Cần tài khoản để dùng đủ tính năng (`[EVID-01]`).
- **Challonge – `Full Support`:** Đăng ký công khai hoặc nhập tay `Display Name` / `Bulk Add` **không cần tài khoản** (`[EVID-03]`), hỗ trợ check-in trước giải. Thiếu kiểm tra điều kiện hồ sơ chuyên sâu.
- **Battlefy – `Full Support`:** Tự đăng ký cá nhân/đội, hỗ trợ Check-in trước giải và danh sách chờ. Bắt buộc người tham gia phải đăng ký tài khoản nền tảng (`[EVID-06]`).

#### Tiêu chí 3 – Team Management

_Giới hạn Min/Max, mời thành viên, đội trưởng, khóa đội hình._

- **Toornament – `Full Support`:** Cấu hình `Min/Max Roster` (tách chính thức và `Stand-Ins/Coach`), ràng buộc `Permanent Teams`, `Custom Fields` hai cấp `Team/Player` (`[EVID-02]`, `[EVID-04]`, `[EVID-05]`).
- **Challonge – `Partial / Workaround`:** Hỗ trợ đăng ký theo tên đội hoặc mời qua tài khoản (`[EVID-03]`), nhưng gói cơ bản thiếu quản lý chi tiết thành viên chính/dự bị và phân quyền đội trưởng.
- **Battlefy – `Full Support`:** Tạo đội, mời đồng đội qua `Invite Link`, tự động kích hoạt khi đủ quân số (`Auto-Join`), luân chuyển `Starters/Substitutes` trong `Active Roster` và khóa khi giải chạy (`[EVID-06]`).

#### Tiêu chí 4 – Tournament Formats

_Cấu trúc nhánh, BO-N, hỗ trợ luật riêng từng game._

- **Toornament – `Full Support (Generic)` / `Not Supported (Custom Rules)`:** Hỗ trợ đa giai đoạn (`Groups`, `Swiss`, `Elimination`), thể thức trận kế thừa 5 cấp (`BO-N`, `Fixed games`), tính điểm `Score/Result-based` (`[EVID-16]`). Không có engine tính luật riêng cho CoC/Liên Quân.
- **Challonge – `Full Support (Generic)` / `Not Supported (Custom Rules)`:** Hỗ trợ `Single/Double Elimination`, `Round Robin`, `Swiss`, `Two-Stage` và ghi nhận điểm theo set. Không có bộ kiểm tra luật đặc thù cho CoC hay Liên Quân Mobile.
- **Battlefy – `Full Support (Generic)` / `Not Supported (Custom Rules)`:** Hỗ trợ `Single/Double Elimination`, `Round Robin`, `Swiss`, `Battle Royale` và ràng buộc tỉ số `Best-of-N` (`[EVID-12]`). Không hỗ trợ tính chỉ số đặc thù CoC hay Global Ban-Pick Liên Quân.

#### Tiêu chí 5 – Bracket Management

_Sinh nhánh tự động, Seeding, BYE, đẩy đội thắng._

- **Toornament – `Full Support`:** Tự động sinh nhánh theo cấu trúc giai đoạn, hỗ trợ xếp hạt giống, phân bổ `BYE` cho số đội lẻ và tự động đẩy đội thắng vào vòng sau.
- **Challonge – `Full Support`:** Tự động sinh nhánh, kéo-thả xếp hạt giống, tự động dồn suất `BYE` về lũy thừa của 2 từ vòng 2 (`[EVID-07]`) và tự động cập nhật tiến trình.
- **Battlefy – `Full Support`:** Tự động sinh nhánh, xếp hạt giống gắn chặt với quy tắc cấp `BYE` cho hạt giống cao nhất trước (`higher seeds first`) (`[EVID-08]`) và tự động đẩy đội thắng.

#### Tiêu chí 6 – Match Management

_Lập lịch vòng/trận, Match Check-in, phòng đấu._

- **Toornament – `Full Support`:** Gán giờ thi đấu từng trận hoặc hàng loạt theo vòng (`Match Overview`) gắn với `Tournament Timezone` (`[EVID-09]`), hỗ trợ thông tin phòng đấu.
- **Challonge – `Partial / Workaround`:** Hỗ trợ gán giờ dự kiến cho trận đấu và mở phòng thảo luận trận, nhưng thiếu cơ chế điểm danh tự động xử thua ở cấp từng trận (`Match Check-in`).
- **Battlefy – `Full Support`:** Lập lịch theo vòng/trận, tích hợp `Match Check-in` (`I'm Ready` kèm đếm ngược tự động xử thua vắng mặt) và `Match Chat` riêng từng trận (`[EVID-10]`).

#### Tiêu chí 7 – Result Verification

_Nộp tỉ số, Evidence Upload, xác nhận chéo, Dispute, lưu vết._

- **Toornament – `Full Support (Dispute)` / `Partial (Evidence & Audit)`:** Người chơi báo cáo tỉ số, đối thủ `Dispute` → chuyển trạng thái `unvalidated` → Admin chốt `definitive report` (`[EVID-13]`). Thiếu nhật ký lưu vết (`Audit Log`) chi tiết.
- **Challonge – `Partial / Workaround`:** Hỗ trợ đính kèm ảnh bằng chứng (`Match Attachments`) ngay lúc nhập điểm (`[EVID-11]`) và xử thua toàn giải (`Forfeit`) (`[EVID-14]`). Thiếu xác nhận chéo `Auto-accept` và xử thua từng trận lẻ.
- **Battlefy – `Full Support (Verification)` / `Partial (Evidence & Audit)`:** Báo cáo tỉ số từng ván, đối thủ xác nhận chéo (`Confirm / Dispute / Auto-accept on timeout`), kiểm tra logic `BO-N`, hỗ trợ `Reset` (`[EVID-10]`, `[EVID-12]`). Ảnh gửi qua chat; thiếu `Audit Log`.

#### Tiêu chí 8 – Real-time Updates

_Cập nhật tức thì nhánh đấu & tỉ số cho người chơi/khán giả._

- **Toornament – `Partial / Workaround`:** Cập nhật dữ liệu trên trang công khai và widget nhúng (`[EVID-01]`), nhưng người xem thường phải làm mới trang để cập nhật diễn biến nhánh đấu mới nhất (`[UI/UX Observation]`).
- **Challonge – `Partial / Workaround`:** Nhánh đấu cập nhật ngay sau khi lưu tỉ số; có tính năng đồng bộ trực tiếp hạn chế, khán giả phổ thông thường phải tải lại trang thủ công (`[UI/UX Observation]`).
- **Battlefy – `Full Support`:** Trang trận đấu (`Match Page`) và nhánh đấu cập nhật trạng thái check-in, đồng hồ đếm ngược và tỉ số gần như tức thì cho hai đội tham gia (`[EVID-10]`, `[UI/UX Observation]`).

#### Tiêu chí 9 – Leaderboard

_Bảng xếp hạng / Thứ hạng chung cuộc sau giải._

- **Toornament – `Full Support`:** Tự động tính bảng xếp hạng vòng bảng (`Standings`) và tổng hợp thứ hạng chung cuộc (`Placements`) toàn giải.
- **Challonge – `Full Support`:** Tự động hiển thị bảng xếp hạng (`Standings`) cho vòng tròn/Swiss và thứ hạng cuối cùng (`Final Standings`) cho nhánh loại trực tiếp.
- **Battlefy – `Full Support`:** Tự động cập nhật bảng xếp hạng vòng bảng và danh sách thứ hạng chung cuộc (`Standings`) sau khi kết thúc nhánh đấu.

#### Tiêu chí 10 – User Experience (UI/UX)

_Trực quan theo vai trò, Responsive mobile, rào cản người mới._

- **Toornament – `Partial / Workaround`:** Phân tách rõ `Organizer Dashboard` và `Participant Dashboard`, nhưng mật độ tính năng lớn gây độ dốc làm quen cao cho giải cộng đồng nhỏ (`[UI/UX Observation]`).
- **Challonge – `Full Support (Simplicity)`:** Giao diện đơn giản, dễ thao tác nhanh cho người mới và xem nhánh đấu tốt trên di động; đánh đổi bằng việc thiếu các luồng quản trị chuyên sâu (`[UI/UX Observation]`).
- **Battlefy – `Partial / Workaround`:** Trải nghiệm ngày thi đấu (`Match Page`) trực quan trên cả web và di động (`[EVID-06]`, `[EVID-10]`), nhưng quy trình tạo tài khoản và mời đội nhiều bước gây ma sát ban đầu (`[UI/UX Observation]`).

---

## 4. Đánh giá trải nghiệm đa vai trò & Soi chiếu rào cản tiếp nhận

Đối chiếu ba nền tảng tham khảo với 4 **Proto-personas** và các rào cản tiếp nhận đã nhận diện ở Phase 1 (`AH-DISC-004`) cho thấy các đánh đổi quan trọng sau:

### 4.1. Góc nhìn Tournament Organizer (`Proto-persona: Minh`)

- **Sự đánh đổi giữa tốc độ và khả năng kiểm soát:** Challonge giúp Organizer dựng giải nhanh trong vài phút (`[EVID-24]`), nhưng thiếu kiểm soát chặt chẽ đội hình và xác nhận kết quả tự động. Ngược lại, Toornament và Battlefy cung cấp bộ công cụ kiểm soát đầy đủ (`Custom Fields`, `Match Check-in`, `Dispute`), nhưng yêu cầu cấu hình nhiều bước dễ gây tâm lý lo ngại công bố nhầm (`Organizer Launch Anxiety`) (`[EVID-25]`).
- **Gánh nặng vận hành luật game đặc thù:** Cả ba nền tảng đều dừng ở tầng `Generic Ruleset` (đếm số ván thắng hoặc tổng điểm nguyên). Khi tổ chức giải **Clash of Clans 5v5** (`[EVID-17]`) hoặc **Liên Quân Mobile** (`[EVID-18]`, `[EVID-19]`), Organizer vẫn phải tự kiểm tra ảnh chụp màn hình bên ngoài để tính tổng sao, phần trăm phá hủy, thời gian tấn công trung bình hay kiểm soát lượt thay người dự bị.

### 4.2. Góc nhìn Team Captain & Player (`Proto-persona: Hoàng`)

- **Ma sát tài khoản & Nhập liệu ban đầu:** Mô hình bắt buộc toàn bộ thành viên phải tạo tài khoản và tự điền thông tin qua link mời như Battlefy (`[EVID-06]`) đảm bảo tính chính xác dữ liệu nhưng làm chậm quá trình đăng ký ở các giải cộng đồng quy mô nhỏ (`[EVID-03]`, `[EVID-25]`).
- **Trải nghiệm nộp kết quả & Bằng chứng:** Challonge cho phép đính kèm ảnh bằng chứng trực tiếp trong biểu mẫu nhập điểm (`[EVID-11]`), trong khi Battlefy tối ưu quy trình xác nhận chéo có thời hạn (`Confirm / Dispute / Auto-accept`) (`[EVID-10]`). Việc kết hợp cả hai cơ chế này trong cùng một luồng sẽ giúp người chơi thao tác liền mạch trên cả máy tính lẫn điện thoại.

### 4.3. Góc nhìn Spectator (`Proto-persona: Lan`)

- **Truy cập công khai & Cập nhật tức thì:** Cả ba nền tảng đều cho phép Spectator xem thông tin giải và nhánh đấu mà không cần đăng nhập (`[EVID-01]`). Tuy nhiên, nếu thiếu cập nhật nhánh đấu theo thời gian thực (WebSocket), người theo dõi giải cộng đồng vẫn phải tải lại trang liên tục hoặc chờ thông báo thủ công trên kênh chat (`[EVID-15]`, `[EVID-23]`).

---

## 5. Kết luận Benchmarking & Bàn giao sang `02-competitive-gap-and-features.md`

### 5.1. Bài học thiết kế chắt lọc từ 3 nền tảng tham khảo

- **Từ Challonge:** Học hỏi luồng khởi tạo giải gọn nhẹ và trải nghiệm hiển thị nhánh đấu trực quan, dễ tiếp cận cho người dùng mới.
- **Từ Battlefy:** Học hỏi cơ chế kích hoạt đội theo quân số tối thiểu, xác nhận kết quả chéo có giới hạn thời gian (`Confirm / Dispute / Auto-accept`) và kiểm tra tính hợp lệ của tỉ số theo thể thức `Best-of-N`.
- **Từ Toornament:** Học hỏi việc tách trạng thái lưu nháp (`Private/Draft`) trước khi công bố (`Publish`), cấu trúc dữ liệu hai tầng `Team/Player` (`In-Game ID`) và luồng trạng thái phân xử tranh chấp (`Unvalidated → Definitive Report`).

### 5.2. Đầu vào bàn giao sang Tài liệu 2 (`02-competitive-gap-and-features.md` – `AH-PROD-002`)

- Sử dụng bảng tóm tắt 10 tiêu chí ở Mục 3.1 (và chi tiết ở Mục 3.2) làm căn cứ chỉ ra **5 khoảng trống cạnh tranh (Competitive Gaps)** của thị trường hiện tại đối với giải đấu cộng đồng.
- Xây dựng định vị khác biệt (**ArenaHub's Differentiation**) và phân loại danh sách tính năng đề xuất (**Proposed Feature List**) chuẩn bị cho Phase 3 (`Requirement Analysis`).
