# Phase 1 – Problem Discovery: Secondary Research Evidence Log

- **Mã tài liệu:** `AH-DISC-002`
- **Tài liệu tham chiếu:** `01-research-plan.md` (`AH-DISC-001`)
- **Trạng thái:** Completed (25 EVIDs – Phủ đủ RQ-01 → RQ-13)
- **Cập nhật lần cuối:** 07/12/2026

---

## Bảng theo dõi độ phủ bằng chứng (RQ Coverage Tracker)

| Mã RQ     | Chủ đề nghiên cứu                              | Mã EVID đã gắn                                        | Trạng thái |
| :-------- | :--------------------------------------------- | :---------------------------------------------------- | :--------- |
| **RQ-01** | Tournament Creation & Participant Registration | `[EVID-01]`, `[EVID-02]`, `[EVID-03]`                 | Completed  |
| **RQ-02** | Team Management                                | `[EVID-04]`, `[EVID-05]`, `[EVID-06]`                 | Completed  |
| **RQ-03** | Bracket Generation & Match Scheduling          | `[EVID-07]`, `[EVID-08]`, `[EVID-09]`                 | Completed  |
| **RQ-04** | Result Submission & Result Verification        | `[EVID-10]`, `[EVID-11]`, `[EVID-12]`                 | Completed  |
| **RQ-05** | Dispute Resolution                             | `[EVID-13]`, `[EVID-14]`                              | Completed  |
| **RQ-06** | Tournament Updates                             | `[EVID-15]`                                           | Completed  |
| **RQ-07** | Generic vs. Game-specific Rules                | `[EVID-16]`                                           | Completed  |
| **RQ-08** | Clash of Clans – Điều lệ cụ thể                | `[EVID-17]`                                           | Completed  |
| **RQ-09** | Liên Quân Mobile – Điều lệ cụ thể              | `[EVID-18]`, `[EVID-19]`                              | Completed  |
| **RQ-10** | Tool Ecosystem & Workflow Variations           | `[EVID-20]`, `[EVID-21]`                              | Completed  |
| **RQ-11** | Documented Tournament Workflows                | `[EVID-22]` (kèm tổng hợp chéo `EVID-01` → `EVID-14`) | Completed  |
| **RQ-12** | Documented Operational Frictions               | `[EVID-23]`, `[EVID-24]` (kèm tổng hợp `EVID-06..22`) | Completed  |
| **RQ-13** | Potential Adoption Constraints                 | `[EVID-25]` (kèm tổng hợp `EVID-03, 05, 21, 24`)      | Completed  |

---

### 1. Phân bổ bằng chứng theo 4 cấp nguồn hợp lệ

- **Nguồn cấp 1 – Tài liệu chính thức của nền tảng giải đấu (`[EVID-01]` → `[EVID-16]` | 16 nguồn):**
  - **Toornament (7):** `[EVID-01]`, `[EVID-02]`, `[EVID-04]`, `[EVID-05]`, `[EVID-09]`, `[EVID-13]`, `[EVID-16]`
  - **Challonge (5):** `[EVID-03]`, `[EVID-07]`, `[EVID-11]`, `[EVID-14]`, `[EVID-15]`
  - **Battlefy (4):** `[EVID-06]`, `[EVID-08]`, `[EVID-10]`, `[EVID-12]`
- **Nguồn cấp 2 – Điều lệ & Luật thi đấu chính thức (`[EVID-17]` → `[EVID-19]` | 3 nguồn):**
  - **Supercell – Clash of Clans (1):** `[EVID-17]`
  - **Garena – Liên Quân Mobile (2):** `[EVID-18]`, `[EVID-19]`
- **Nguồn cấp 3 – Cẩm nang hướng dẫn tổ chức giải đấu (`[EVID-20]` → `[EVID-22]` | 3 nguồn):**
  - **YouthGeekers (1):** `[EVID-20]`
  - **GamerPlug (1):** `[EVID-21]`
  - **Brackify Docs (1):** `[EVID-22]`
- **Nguồn cấp 4 – Thảo luận cộng đồng công khai & Tài liệu bổ trợ (`[EVID-23]` → `[EVID-25]` | 3 nguồn):**
  - **Cộng đồng `r/esports` trên Reddit (2):** `[EVID-23]`, `[EVID-24]`
  - **Lifecycle Architect – Phân tích sản phẩm bổ trợ (1):** `[EVID-25]`

### 2. Đánh giá tính hiện hành & ngữ cảnh áp dụng (Theo Mục 4.2)

- **Các nguồn cấp 1 có mốc cập nhật trên 5 năm (`[EVID-04]`, `[EVID-07]`, `[EVID-13]`):** Được giữ lại theo Nguyên tắc #8 của `01-research-plan.md` vì đều thuộc Knowledge Base chính thức đang hoạt động của Toornament và Challonge, mô tả các quy tắc nghiệp vụ cốt lõi vẫn còn hiệu lực (cấu hình `Min/Max` đội hình, nguyên tắc toán học dồn suất `BYE` về lũy thừa của 2, và luồng trạng thái khiếu nại `unvalidated` → `definitive report`).
- **Các nguồn cấp 2 gắn với ngữ cảnh điều lệ cụ thể (`[EVID-17]`, `[EVID-18]`, `[EVID-19]`):**
  - `[EVID-17]`: Áp dụng cho thể thức **5v5 Clan War (Friendly War)**, cấp độ **Town Hall 16**, điều lệ **Clash of Clans World Championship 2024** (Supercell).
  - `[EVID-18]`: Áp dụng cho giải bán chuyên **Đấu Trường Danh Vọng Series B** (Garena Việt Nam, ban hành **04/07/2023**), thể thức `BO3 / BO5 / BO7` áp dụng luật Cấm-Chọn Quốc tế (Global Ban-Pick).
  - `[EVID-19]`: Áp dụng cho giải cộng đồng **Tứ Phương Đại Chiến – Thập Kỷ Hội Ngộ** (Garena Việt Nam, công bố **15/09/2026**), thể thức `BO3 / BO5` Cấm-Chọn Quốc tế kết hợp giám sát video call từ xa.
- **Rà soát xác minh vai trò người đăng ở Nguồn cấp 4 (`[EVID-23]`, `[EVID-24]`):**
  - Trong `[EVID-23]`, tác giả bài đăng (`followteaser`) đặt câu hỏi dưới góc độ người chuẩn bị tổ chức giải đầu tiên; các tài khoản bình luận (`Least-Movie-4045`, `matchupselect-gaming`) chia sẻ kinh nghiệm vận hành giải nhỏ trên Discord nhưng **không công khai chức danh chính thức**, do đó chỉ ghi nhận nội dung tình huống được mô tả trực tiếp mà không gán nhãn vai trò mặc định.
  - Trong `[EVID-24]`, tài khoản `_Richter_Belmont_` **trực tiếp công khai** vai trò người tổ chức giải định kỳ hàng tuần (`run weeklies/locals`); tài khoản `ClassyChris23` chia sẻ góc nhìn sử dụng công cụ nhưng không công khai vai trò quản trị giải đấu.

## Nhóm A: Quy trình nghiệp vụ qua 9 miền vòng đời giải đấu

### RQ-01: Tournament Creation & Participant Registration

_(Mục tiêu: Khởi tạo/cấu hình giải, các hình thức đưa người tham gia vào giải, điều kiện/duyệt đăng ký & xác nhận hiện diện)_

- **[EVID-01]**
  - **Tên nguồn:** Organize your First Tournament | Toornament
  - **URL:** https://help.toornament.com/starter/your-first-tournament
  - **Đơn vị phát hành:** Toornament (Toornament Knowledge Base)
  - **Ngày xuất bản / cập nhật:** Xuất bản 09/08/2017; cập nhật gần nhất 03/09/2024 (theo metadata của trang; trang chỉ hiển thị mốc tương đối "Updated 2 years ago").
  - **Ngày truy cập:** 06/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu hướng dẫn quy trình cơ bản để Organizer khởi tạo, công bố và đưa người tham gia vào một giải đấu trên Toornament:
    - **Khởi tạo dự án và giải đấu:** Organizer đăng nhập vào Organizer Dashboard, tạo một Project mới bằng cách nhập tên dự án, sau đó tạo Tournament mới trong Project. Hệ thống hỗ trợ phân quyền nhiều Administrator cùng quản lý.
    - **Lựa chọn cấu trúc thi đấu:** Organizer chọn cấu trúc giải đấu (ví dụ: League, Swiss System hoặc chia nhiều Groups rồi đưa đội đủ điều kiện vào Bracket) tùy theo số lượng Participant và cách thức thi đấu.
    - **Công bố và chia sẻ giải đấu:** Organizer có thể chọn chế độ **Publish** (công khai để người chơi tìm thấy và gửi đăng ký) hoặc giữ giải ở chế độ **Private**. Việc chia sẻ thực hiện qua 3 cách: nhúng widget vào website, gửi liên kết trang công khai của giải, hoặc gửi liên kết trang đăng ký (nằm ở menu Registrations). Tài liệu lưu ý nếu dùng quy trình tự đăng ký thì phải chia sẻ liên kết sớm trước khi giải bắt đầu.
    - **Hai phương thức đưa người tham gia vào giải:** (1) Mở cổng đăng ký để người chơi tự gửi đơn; hoặc (2) Organizer tự tạo Participant trực tiếp trong giải (cần nhập email tài khoản Toornament nếu muốn người chơi sử dụng đầy đủ tính năng nền tảng).
    - **Giới hạn thông tin của nguồn:** Không mô tả chi tiết cấu hình giới hạn số lượng đăng ký, thời điểm mở/đóng đăng ký, quy trình duyệt/từ chối đơn và cơ chế Waitlist.
  - **RQ liên quan:** RQ-01, RQ-11 (một phần)
  - **Miền nghiệp vụ:** Tournament Creation, Participant Registration
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Làm rõ luồng khởi tạo giải đấu theo phân cấp (Project → Tournament), chế độ hiển thị (Public/Private) và hai con đường tiếp nhận người tham gia (tự đăng ký qua liên kết vs. Organizer nhập trực tiếp).

- **[EVID-02]**
  - **Tên nguồn:** Manage your Registrations | Toornament
  - **URL:** https://help.toornament.com/organizer/manage-your-registrations
  - **Đơn vị phát hành:** Toornament (Toornament Knowledge Base)
  - **Ngày xuất bản / cập nhật:** Xuất bản 09/08/2017; cập nhật gần nhất 25/09/2025 (theo metadata của trang; trang chỉ hiển thị mốc tương đối "Updated 1 year ago").
  - **Ngày truy cập:** 06/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả cách Organizer cấu hình, kiểm soát điều kiện và xét duyệt đơn đăng ký tham gia giải đấu:
    - **Cấu hình cổng đăng ký:** Tại **Settings → Registration**, Organizer bật chức năng đăng ký, thiết lập thời điểm mở và kết thúc đăng ký (Opening and Ending Dates), đặt giới hạn số lượng đăng ký (Limit the Number of Registrations) và có thể bật chế độ tự động chấp nhận đơn đăng ký.
    - **Thiết lập điều kiện tham gia (Restrictions):** Với giải đồng đội, Organizer có thể bắt buộc chỉ sử dụng **Permanent Teams** (đội đã tồn tại sẵn trên nền tảng cùng đầy đủ thành viên, không cho tạo đội tạm chỉ cho giải đó). Với cá nhân, có thể đặt điều kiện dựa trên thông tin **Country** và **Birthdate** từ tài khoản người chơi (các trường dùng làm điều kiện bắt buộc phải cấu hình là Required).
    - **Thu thập thông tin & Tùy biến thông báo:** Organizer có thể thêm Custom Fields ở cấp Team và/hoặc Player (ví dụ: In-Game Name), đặt thông điệp đầu trang đăng ký, tùy chỉnh nội dung email chấp nhận (Acceptance) hoặc từ chối (Refusal), và bật email thông báo khi có đơn đăng ký mới.
    - **Tiếp nhận và duyệt đơn:** Organizer truy cập **Registrations → List**, lọc các đơn ở trạng thái **Pending** và thực hiện duyệt/từ chối từng đơn hoặc xử lý hàng loạt. Participant nhận email tự động khi gửi đơn và khi trạng thái đơn thay đổi.
    - **Giới hạn thông tin của nguồn:** Không mô tả chi tiết cơ chế Waitlist độc lập hoặc quy tắc ưu tiên giữa các đơn đang ở trạng thái Pending khi vượt quá giới hạn số lượng.
  - **RQ liên quan:** RQ-01, RQ-02 (một phần), RQ-11 (một phần)
  - **Miền nghiệp vụ:** Tournament Creation, Participant Registration
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Cung cấp bằng chứng đầy đủ về vòng đời xét duyệt đơn đăng ký (`Pending` → `Accepted/Refused`), cơ chế ràng buộc điều kiện đầu vào theo dữ liệu hồ sơ người chơi/đội tuyển và thông báo trạng thái tự động.

- **[EVID-03]**
  - **Tên nguồn:** Participant Management | Challonge
  - **URL:** https://kb.challonge.com/en/article/participant-management-1m6ooqe/
  - **Đơn vị phát hành:** Challonge (Challonge Knowledge Base / Help Center)
  - **Ngày xuất bản / cập nhật:** 14/10/2024 (cập nhật; hiển thị cuối bài)
  - **Ngày truy cập:** 06/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả mô hình quản lý và đưa người tham gia vào giải đấu của Challonge, đặc biệt trong trường hợp Organizer chủ động kiểm soát danh sách:
    - **Mô hình không yêu cầu tài khoản (Display Name):** Bên cạnh trang đăng ký công khai (sign-up page), Organizer có thể nhập trực tiếp **Display Name** (tên hiển thị tùy chỉnh cho cá nhân hoặc đội) để tự quản lý nhánh đấu mà không yêu cầu người chơi tạo tài khoản Challonge (tuy nhiên một số tính năng như community rating sẽ không khả dụng).
    - **Mời theo tài khoản & Nhập hàng loạt (Bulk Add):** Organizer có thể mời trực tiếp qua **Email** hoặc **Username** (người được mời nhận thông báo qua trang Notifications và email), hoặc dùng **Bulk Add** để nhập danh sách nhiều người/đội cùng lúc (mỗi dòng một mục theo 3 định dạng: `Display Name`, `Display Name + Username`, hoặc `Display Name + Email`).
    - **Điều chỉnh danh sách tham gia:** Trước và trong giải, Organizer có thể **Edit** (đổi tên hiển thị), **Substitute** (thay thế một đơn vị tham gia bằng Display Name khác hoặc tài khoản khác), hoặc **Remove** (xóa khỏi giải / ghi nhận bỏ cuộc).
    - **Giới hạn thông tin của nguồn:** Không mô tả quy trình cấu hình trang sign-up, cơ chế duyệt đơn tự đăng ký của người chơi hay danh sách chờ (waiting list).
  - **RQ liên quan:** RQ-01, RQ-02 (một phần), RQ-03 (một phần)
  - **Miền nghiệp vụ:** Participant Registration, Team Management
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Bổ sung góc nhìn nghiệp vụ quan trọng cho các giải đấu cộng đồng quy mô nhỏ: cơ chế nhập danh sách linh hoạt (`Display Name` / `Bulk Add`) giúp Organizer vận hành giải nhanh mà không bắt buộc toàn bộ người chơi phải đăng ký tài khoản trên nền tảng.

### RQ-02: Team Management

_(Mục tiêu: Quản lý đơn vị đội tuyển, quy mô đội hình chính/dự bị, vai trò đội trưởng & thay đổi nhân sự)_

- **[EVID-04]**
  - **Tên nguồn:** How can i change the size of teams? | Toornament
  - **URL:** https://help.toornament.com/faq/how-can-i-change-the-size-of-teams
  - **Đơn vị phát hành:** Toornament (Toornament Knowledge Base)
  - **Ngày xuất bản / cập nhật:** Không rõ (trang chỉ hiển thị mốc tương đối "Updated 6 years ago", không có ngày cụ thể).
  - **Ngày truy cập:** 06/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả cách Organizer cấu hình quy mô đội hình (Team Roster Size) cho một giải đấu đồng đội:
    - **Thiết lập giới hạn thành viên:** Organizer truy cập **Settings → Participant** để cấu hình số lượng thành viên tối thiểu (**Minimum**) và tối đa (**Maximum**) cho mỗi đội.
    - **Vị trí thành viên tùy chọn (Optional Players):** Khoảng chênh lệch giữa giá trị tối đa và tối thiểu tạo thành các vị trí tùy chọn trong đội hình. Các vị trí này có thể được sử dụng cho người chơi thay thế/dự bị (**Stand-Ins**) hoặc Huấn luyện viên (**Coach**).
    - **Giới hạn thông tin của nguồn:** Tài liệu không mô tả quy trình thêm, xóa hoặc thay thế thành viên sau khi đăng ký; không trình bày quyền hạn của Đội trưởng (Captain), quy trình chốt đội hình thi đấu chính thức từng trận hoặc giới hạn thay người trong lúc giải đang diễn ra.
  - **RQ liên quan:** RQ-02
  - **Miền nghiệp vụ:** Team Management
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Xác nhận mô hình cấu hình quy mô đội tuyển linh hoạt bằng ngưỡng `Min/Max` thay vì một con số cố định, giúp tách bạch nhóm thành viên thi đấu chính thức với nhóm dự bị/ban huấn luyện.

- **[EVID-05]**
  - **Tên nguồn:** Participants' Custom Fields | Toornament
  - **URL:** https://help.toornament.com/organizer/participants-custom-fields
  - **Đơn vị phát hành:** Toornament (Toornament Knowledge Base)
  - **Ngày xuất bản / cập nhật:** Xuất bản 09/08/2017; cập nhật gần nhất 02/11/2022 (theo metadata của trang; trang chỉ hiển thị mốc tương đối "Updated 3 years ago").
  - **Ngày truy cập:** 06/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả cơ chế quản lý thuộc tính thông tin định danh ở cả cấp đội tuyển và từng thành viên:
    - **Phân cấp dữ liệu Team và Player:** Tại **Organizer Dashboard → Settings → Participants → Team/Player Custom Fields**, Organizer có thể tạo các trường thông tin áp dụng chung cho cả đội (Team) hoặc áp dụng riêng cho từng thành viên trong đội (Player), với trạng thái bắt buộc (**Required**) hoặc tùy chọn (**Optional**).
    - **Định danh trò chơi & liên lạc:** Nhóm trường tiêu chuẩn (**Standard**) hỗ trợ thu thập `Discord ID`, `In-game IDs` (như Steam, Xbox Live, Nintendo ID, PlayStation Network), `Full Name`, `Country`, `Birth Date`, `Address`, `Opt-in`. Nhóm trường tiếp thị (**Marketing**, từ gói Pro) hỗ trợ `Custom`, `Checkbox`, `Website`, `Social Networks`.
    - **Kiểm soát hiển thị & ràng buộc đăng ký:** Các trường có thể đặt chế độ **Private** (mặc định) hoặc **Public** (hiển thị trên trang công khai của Participant và Participant Dashboard). Nếu thiếu trường `Required`, hệ thống ngăn hoàn tất đăng ký.
    - **Giới hạn thông tin của nguồn:** Không mô tả cơ chế xác thực tính chính xác của `Discord ID`/`In-game IDs`, không mô tả phân quyền chỉnh sửa giữa đội trưởng và thành viên, và không mô tả việc đồng bộ dữ liệu với nền tảng game bên ngoài.
  - **RQ liên quan:** RQ-02, RQ-01 (một phần), RQ-13 (một phần)
  - **Miền nghiệp vụ:** Team Management, Participant Registration
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Làm rõ cấu trúc dữ liệu hai tầng (`Team` và `Team Member / Player`) cần thiết trong giải đấu đa trò chơi, đặc biệt là nhu cầu lưu trữ `In-game ID` và kênh liên lạc (`Discord ID`) gắn với từng thành viên.

- **[EVID-06]**
  - **Tên nguồn:** Team-Based Tournament Join Flow | Battlefy Help Center
  - **URL:** https://help.battlefy.com/en/articles/5749112-team-based-tournament-join-flow
  - **Đơn vị phát hành:** Battlefy (Battlefy Help Center)
  - **Ngày xuất bản / cập nhật:** 20/11/2024
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả quy trình đăng ký và quản lý đội hình từ phía người chơi/đội tuyển trong một giải đấu đồng đội trên Battlefy:
    - **Tạo đội hoặc chọn đội sẵn có:** Người chơi chọn **Join as a Team** trong mục Player Guide (hoặc **Join** trên di động), xác nhận nắm rõ quy định giải đấu, sau đó chọn một đội đã tạo sẵn cho đúng tựa game của giải hoặc nhấn **Create a New Team** (nhập thông tin hiển thị của đội và nhấn **Confirm Team**).
    - **Mời đồng đội & Cơ chế Auto-Join:** Khi đội mới tạo hoặc chưa đủ quân số tối thiểu, hệ thống cung cấp liên kết mời (**invite link**) trong luồng đăng ký; đồng đội truy cập liên kết và điền thông tin cá nhân để gia nhập đội. Trên trang giải đấu hiển thị số lượng thành viên còn thiếu và tùy chọn **Auto-Join** để tự động hoàn tất đăng ký ngay khi đội đạt đủ số lượng yêu cầu.
    - **Quản lý đội hình & Khóa thay đổi khi giải bắt đầu:** Trong suốt giải đấu, đội được phép tự do luân chuyển sử dụng các thành viên thuộc danh sách đăng ký đang hoạt động (**active registered roster members**), bao gồm cả thành viên chính thức (**starters**) và dự bị (**substitutes**) giữa các trận đấu, nhưng **không được phép thay đổi danh sách roster hoặc sử dụng thành viên không hoạt động (inactive members)** trong trận. Khi giải đấu đã bắt đầu, người chơi cũng không thể tự sửa thông tin đăng ký (như `In-Game Name`); nếu muốn cập nhật phải rời giải (**Unjoin**) và đăng ký lại hoặc nhờ Organizer chỉnh sửa trực tiếp.
    - **Giới hạn thông tin của nguồn:** Tài liệu không mô tả chi tiết thao tác chuyển đổi trạng thái thành viên giữa `Active` và `Inactive` trên giao diện quản lý đội, cũng không mô tả quy trình chuyển quyền Đội trưởng (Captain).
  - **RQ liên quan:** RQ-02, RQ-01 (một phần)
  - **Miền nghiệp vụ:** Team Management, Participant Registration
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Hoàn thiện bức tranh nghiệp vụ quản lý đội tuyển từ góc nhìn người chơi: luồng tạo đội, mời thành viên qua liên kết, điều kiện đủ quân số tối thiểu để kích hoạt tham gia (`Auto-Join`), cơ chế luân chuyển `Starters/Substitutes` trong tập `Active Roster` và quy tắc khóa danh sách thành viên khi giải bắt đầu.

### RQ-03: Bracket Generation & Match Scheduling

_(Mục tiêu: Quy tắc chia nhánh tổng quát, xử lý số lượng lẻ/BYE, seeding & lập lịch trận đấu)_

- **[EVID-07]**
  - **Tên nguồn:** Why Some Participants Go Straight to Round 2 | Challonge
  - **URL:** https://kb.challonge.com/en/article/why-some-participants-go-straight-to-round-2-1r639q3/
  - **Đơn vị phát hành:** Challonge (Challonge Knowledge Base / Help Center)
  - **Ngày xuất bản / cập nhật:** 08/03/2019 (cập nhật; hiển thị cuối bài — giữ giá trị tham chiếu theo Nguyên tắc #8 vì mô tả quy tắc toán học chuẩn của nhánh loại trực tiếp).
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu giải thích nguyên tắc tổng quát khi sinh nhánh đấu loại trực tiếp (Single Elimination và Double Elimination) với số lượng người tham gia bất kỳ:
    - **Điều kiện phát sinh suất miễn đấu (BYE):** Trong nhánh loại trực tiếp, nếu tổng số người/đội tham gia không phải là lũy thừa của 2 ($2, 4, 8, 16, 32, \dots$), một số người tham gia sẽ bỏ qua vòng 1 và đi thẳng vào vòng 2 (nhận suất **BYE**).
    - **Cơ chế cân bằng nhánh từ vòng 2:** Thay vì tạo cặp đấu thiếu đối thủ ở vòng 1, hệ thống tổ chức một vòng sơ loại ban đầu cho nhóm hạt giống thấp hơn để đưa số lượng người tham gia về lũy thừa của 2 ở vòng kế tiếp (ví dụ với 5 người: vòng 1 chỉ diễn ra trận `4 vs 5`, người thắng tiến vào vòng 2 cùng với 1, 2 và 3 để tạo thành nhánh cân bằng 4 người).
    - **Giới hạn thông tin của nguồn:** Không trình bày công thức tổng quát cho mọi kích thước nhánh đấu và không mô tả quy tắc xử lý số lượng lẻ ở các thể thức vòng tròn (Round Robin) hay Swiss.
  - **RQ liên quan:** RQ-03, RQ-11 (một phần)
  - **Miền nghiệp vụ:** Bracket Generation
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Xác nhận quy tắc nghiệp vụ cốt lõi khi tự động sinh nhánh Single Elimination cho số lượng đội lẻ ($N \neq 2^k$): dồn các suất BYE ở vòng đầu để đưa nhánh đấu về cấu trúc chuẩn $2^n$ từ vòng thứ hai.

- **[EVID-08]**
  - **Tên nguồn:** What is a BYE? | Battlefy Help Center
  - **URL:** https://help.battlefy.com/en/articles/8987347-what-is-a-bye
  - **Đơn vị phát hành:** Battlefy (Battlefy Help Center)
  - **Ngày xuất bản / cập nhật:** 27/03/2024
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu bổ sung quy tắc kiểm soát suất miễn đấu (BYE) của Organizer trong quá trình chia nhánh:
    - **Định nghĩa & tính bắt buộc:** BYE là cơ chế một đội tự động tiến vào vòng tiếp theo mà không cần thi đấu ở vòng trước đó; cơ chế này là bắt buộc khi nhánh đấu không phải nhánh hoàn chỉnh ($4, 8, 16, 32, 64\dots$ đội).
    - **Mối liên hệ giữa Seeding và BYE:** Organizer không thể xóa bỏ các suất BYE khi số đội lẻ, nhưng có thể kiểm soát đội nào nhận BYE thông qua việc xếp hạt giống (seeding); theo quy tắc của hệ thống, các suất BYE luôn được ưu tiên cấp cho các hạt giống cao nhất (**higher seeds first**).
    - **Giới hạn thông tin của nguồn:** Không mô tả chi tiết sơ đồ ghép cặp các vòng tiếp theo sau vòng 1.
  - **RQ liên quan:** RQ-03
  - **Miền nghiệp vụ:** Bracket Generation
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Làm rõ mối ràng buộc nghiệp vụ giữa hai thao tác: Organizer xếp thứ tự hạt giống (`Seeding` — xem thêm `[EVID-03]`) và hệ thống tự động phân bổ suất `BYE` cho nhóm hạt giống đứng đầu.

- **[EVID-09]**
  - **Tên nguồn:** How do i schedule my Tournament? | Toornament Knowledge Base
  - **URL:** https://help.toornament.com/faq/how-do-i-schedule-my-tournament
  - **Đơn vị phát hành:** Toornament (Toornament Knowledge Base)
  - **Ngày xuất bản / cập nhật:** 01/09/2023 (theo metadata của trang; trang hiển thị mốc tương đối "Updated 3 years ago").
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả cách thức lập lịch thi đấu tổng quát trên nền tảng giải đấu:
    - **Tự động tổng hợp lịch từ cấp độ trận đấu:** Lịch thi đấu của toàn giải được tự động hình thành khi Organizer gán ngày và giờ cho các trận đấu.
    - **Lập lịch đơn lẻ hoặc hàng loạt:** Organizer có thể mở từng trận tại menu **Matches → Info** để nhập thời gian thi đấu (**Scheduled Date**), hoặc dùng bộ lọc tại menu **Match Overview** để chọn nhiều trận cùng lúc (ví dụ theo vòng đấu) và thiết lập lịch hàng loạt.
    - **Ràng buộc múi giờ:** Thời gian thi đấu của các trận phải tuân theo múi giờ đã cấu hình chung cho giải đấu (**Tournament's Timezone**).
    - **Giới hạn thông tin của nguồn:** Không mô tả cơ chế tự động tính giãn cách giờ giữa các vòng đấu, không đề cập thời hạn chót (deadline) tự động xử thua khi quá giờ hoặc cơ chế hai đội tự hẹn giờ thi đấu.
  - **RQ liên quan:** RQ-03, RQ-11 (một phần)
  - **Miền nghiệp vụ:** Match Scheduling
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Cho thấy mô hình lập lịch linh hoạt ở cấp độ trận đấu (hỗ trợ cả gán giờ từng trận lẫn gán hàng loạt theo bộ lọc vòng đấu) gắn với múi giờ chuẩn của giải.

### RQ-04: Result Submission & Result Verification

_(Mục tiêu: Cơ chế nộp tỉ số, đính kèm bằng chứng & xác nhận kết quả)_

- **[EVID-10]**
  - **Tên nguồn:** Game Day Guide - Match Page | Battlefy Help Center
  - **URL:** https://help.battlefy.com/en/articles/4662216-game-day-guide-match-page
  - **Đơn vị phát hành:** Battlefy (Battlefy Help Center)
  - **Ngày xuất bản / cập nhật:** 20/11/2024
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả quy trình người chơi xác nhận sẵn sàng trận đấu, báo cáo kết quả và cơ chế xác nhận chéo từ đối thủ trên Match Page:
    - **Check-in cấp độ trận đấu (Match Check-in):** Nếu Organizer bật tính năng này, người chơi truy cập Match Page qua thông báo trận đấu (`Go to Match`) và nhấn nút **I'm Ready** trước khi đồng hồ đếm ngược kết thúc; nếu đối thủ không sẵn sàng đúng hạn, hệ thống tự động xử thua đối thủ và đẩy người chơi đi tiếp.
    - **Báo cáo kết quả từng ván đấu:** Sau khi thi đấu, người chơi nhấn **Report Score** → **Report Score Game 1**, chọn đội thắng và lặp lại thao tác cho từng ván của loạt trận.
    - **Xác nhận chéo & Tự động xác nhận (Auto-accept):** Nếu Organizer cấu hình yêu cầu đối thủ xác nhận tỉ số, hệ thống hiển thị một đồng hồ đếm ngược ngay sau khi điểm được nhập. Người báo cáo chờ đối thủ xác nhận (**confirm**) hoặc phản đối (**dispute**); nếu hết thời gian đếm ngược mà đối thủ không phản hồi, tỉ số được **tự động chấp nhận (accepted automatically)**.
    - **Giới hạn thông tin của nguồn:** Tài liệu khuyến nghị người chơi lưu ảnh/video chiến thắng để cung cấp trong Match Chat khi phát sinh tranh chấp, nhưng không mô tả giao diện tải tệp bằng chứng trực tiếp trong biểu mẫu nhập tỉ số.
  - **RQ liên quan:** RQ-04, RQ-05 (một phần), RQ-11 (một phần)
  - **Miền nghiệp vụ:** Result Submission, Result Verification
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Cung cấp bằng chứng đầy đủ về luồng tự báo cáo kết quả của người chơi kết hợp cơ chế xác nhận chéo có giới hạn thời gian (`Confirm / Dispute / Auto-accept on timeout`), giúp giảm tải thao tác duyệt tay cho Organizer.

- **[EVID-11]**
  - **Tên nguồn:** How To Upload Match Attachments & Report Scores | Challonge
  - **URL:** https://kb.challonge.com/en/article/how-to-upload-match-attachments-report-scores-47g9zp/
  - **Đơn vị phát hành:** Challonge (Challonge Knowledge Base / Help Center)
  - **Ngày xuất bản / cập nhật:** 19/12/2025 (cập nhật; hiển thị cuối bài)
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả quy trình người tham gia tải bằng chứng hình ảnh và nộp điểm số trận đấu:
    - **Đính kèm tệp bằng chứng:** Khi Organizer bật tùy chọn `Match Attachments`, người tham gia tải hình ảnh chứng minh kết quả vào mục **Attachments**, có thể nhập thêm mô tả giải thích và nhấn **Submit**.
    - **Nhập tỉ số & xác nhận đội thắng:** Sau khi tải tệp đính kèm, người tham gia chuyển sang mục **Report Scores** để nhập điểm số cho từng đội, sử dụng các tùy chọn như **Add A Set** (thêm ván/set đấu) và **Verify The Winner** trước khi nhấn **Submit**.
    - **Giới hạn thông tin của nguồn:** Không nêu rõ ai là người kiểm duyệt tệp đính kèm, không mô tả cơ chế đối thủ xác nhận chéo hay quy trình xử lý khi tệp đính kèm không khớp với điểm số đã nhập.
  - **RQ liên quan:** RQ-04, RQ-11 (một phần)
  - **Miền nghiệp vụ:** Result Submission
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Làm rõ cấu trúc dữ liệu nộp kết quả gồm hai thành phần gắn liền nhau: tệp bằng chứng đính kèm kèm ghi chú (`Evidence Attachment + Description`) và dữ liệu tỉ số theo từng đội/từng set đấu.

- **[EVID-12]**
  - **Tên nguồn:** How do I Manually report a score as an Organizer? | Battlefy Help Center
  - **URL:** https://help.battlefy.com/en/articles/2616733-how-do-i-manually-report-a-score-as-an-organizer
  - **Đơn vị phát hành:** Battlefy (Battlefy Help Center)
  - **Ngày xuất bản / cập nhật:** 19/05/2024
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả quy trình Organizer kiểm tra bằng chứng, tự nhập hoặc đặt lại kết quả trận đấu:
    - **Kiểm tra thông tin & bằng chứng trên Match Page:** Organizer mở Match Page (từ Bracket hoặc từ mục Match Dispute) để xem số vòng, số trận, tên đội, `In-game Name` của người chơi và ảnh chụp bằng chứng do người chơi cung cấp, sau đó nhấn **Change Score**.
    - **Nhập điểm cấp ván hoặc cấp trận & Ràng buộc thể thức:** Organizer nhập điểm cho từng ván (**Report Game 1 Score**, lặp lại theo số ván) hoặc nhập tổng tỉ số ở cấp trận đấu (**Match level**) nếu không ghi nhận chỉ số từng ván. Hệ thống kiểm tra tính hợp lệ của tỉ số theo thể thức `Best of N` (ví dụ: với trận Best of 3, hệ thống chỉ chấp nhận `2-0` hoặc `2-1` và báo lỗi nếu nhập `3-0`).
    - **Đặt lại kết quả (Reset):** Nếu người chơi đã báo cáo kết quả nhưng Organizer cần nhập lại, Organizer nhấn **Report Score** và chọn **Reset** ở góc dưới bên trái để đưa trận đấu về trạng thái ban đầu (nếu bật Match Check-in, hai bên phải check-in lại để tự báo cáo hoặc Organizer tự nhập thay).
    - **Giới hạn thông tin của nguồn:** Không mô tả cơ chế lưu lịch sử chỉnh sửa (audit log) sau khi Organizer đặt lại hoặc thay đổi kết quả.
  - **RQ liên quan:** RQ-04, RQ-07 (một phần)
  - **Miền nghiệp vụ:** Result Verification
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Xác nhận vai trò can thiệp của Organizer trong việc đối chiếu ảnh bằng chứng, ghi nhận tỉ số ở hai cấp độ (`Game-level` và `Match-level`), kiểm tra ràng buộc logic tỉ số theo `Best-of-N` và thao tác `Reset` trận đấu.

### RQ-05: Dispute Resolution

_(Mục tiêu: Xử lý mâu thuẫn kết quả, bỏ cuộc/vắng mặt & quy trình phân xử)_

- **[EVID-13]**
  - **Tên nguồn:** Participant Match Reporting | Toornament Knowledge Base
  - **URL:** https://help.toornament.com/match/participant-match-reporting
  - **Đơn vị phát hành:** Toornament (Toornament Knowledge Base)
  - **Ngày xuất bản / cập nhật:** 05/02/2020 (theo metadata của trang; trang hiển thị mốc tương đối "Updated 6 years ago").
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả quy trình phát sinh tranh chấp tỉ số giữa hai bên thi đấu và cơ chế trọng tài/Organizer phân xử trên Toornament:
    - **Khởi tạo tranh chấp (Match Dispute):** Sau khi một người tham gia gửi báo cáo kết quả, đối thủ có thể kiểm tra báo cáo ban đầu trên bảng điều khiển của mình; nếu phát hiện sai sót hoặc không đồng ý với kết quả, đối thủ nhấn **Dispute** và nhập báo cáo tỉ số của riêng mình.
    - **Trạng thái tạm treo (`unvalidated`):** Ngay khi có khiếu nại, trận đấu tự động chuyển sang trạng thái **unvalidated** cho đến khi quản trị viên (Admin) đưa ra quyết định.
    - **Phân xử & Kết quả quyết định (`Definitive Report`):** Organizer nhận thông báo tranh chấp (**Dispute Notification**) trên Match Dashboard, xem xét đồng thời cả hai báo cáo và có thể **đóng tranh chấp** hoặc nhập báo cáo của chính mình làm **kết quả quyết định (definitive report)**. Người tham gia không thể tiếp tục gửi khiếu nại đối với quyết định của Admin, tuy nhiên Admin vẫn có thể chỉnh sửa lại kết quả này sau đó nếu cần.
    - **Giới hạn thông tin của nguồn:** Tài liệu không quy định tiêu chí đánh giá bằng chứng, định dạng tệp chứng minh bắt buộc, thời hạn phản hồi tranh chấp hay nhật ký lưu vết các quyết định phân xử.
  - **RQ liên quan:** RQ-05, RQ-04 (một phần), RQ-11 (một phần)
  - **Miền nghiệp vụ:** Dispute Resolution, Result Verification
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Xác định rõ mô hình trạng thái trận đấu khi có mâu thuẫn (`Reported` → `Disputed / Unvalidated` → `Admin Definitive Decision`), tách bạch quyền khiếu nại hai chiều của người chơi với quyền chốt kết quả cuối cùng của Organizer.

- **[EVID-14]**
  - **Tên nguồn:** How to Report & Indicate Forfeits by Removing Participants | Challonge
  - **URL:** https://kb.challonge.com/en/article/how-to-report-indicate-forfeits-by-removing-participants-vsb6tt/
  - **Đơn vị phát hành:** Challonge (Challonge Knowledge Base / Help Center)
  - **Ngày xuất bản / cập nhật:** 18/12/2025 (cập nhật; hiển thị cuối bài)
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả cách thức Organizer ghi nhận và xử lý trường hợp người chơi hoặc đội tuyển bỏ cuộc (Forfeit) trong quá trình diễn ra giải đấu:
    - **Thao tác ghi nhận bỏ cuộc:** Tại tab **Participants**, Organizer tìm cá nhân hoặc đội tuyển bỏ cuộc và thực hiện xóa (**Remove**) khỏi giải đấu, sau đó xác nhận hộp thoại cảnh báo rằng tất cả các trận đấu đang mở của đối tượng này sẽ được tính là **Forfeit**.
    - **Cập nhật nhánh đấu tự động:** Sau khi xác nhận, tên của người/đội bỏ cuộc bị gạch ngang (**stricken**) trực tiếp trên nhánh đấu (bracket) và đối thủ được tự động đẩy đi tiếp vào vòng sau mà không cần nhập điểm số trận đấu.
    - **Giới hạn thông tin của nguồn:** Cơ chế xóa khỏi tab Participants áp dụng bỏ cuộc cho toàn bộ các trận đang mở của đối tượng trong giải (chưa mô tả cách xử thua từng trận đơn lẻ mà vẫn giữ đội ở vòng bảng/nhánh thua), đồng thời không đề cập quy trình khôi phục người tham gia hoặc xử lý tranh chấp về lý do bỏ cuộc.
  - **RQ liên quan:** RQ-05, RQ-03 (một phần)
  - **Miền nghiệp vụ:** Dispute Resolution, Bracket Generation
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Bổ sung cơ chế xử lý ngoại lệ vắng mặt/bỏ cuộc (`Forfeit / Walkover`) gắn liền với việc tự động cập nhật tiến trình nhánh đấu, giúp nhận diện sự khác biệt nghiệp vụ giữa xử thua một trận đơn lẻ (như cơ chế hết giờ Match Check-in ở `[EVID-10]`) và loại khỏi toàn bộ giải đấu.

### RQ-06: Tournament Updates

_(Mục tiêu: Cập nhật trạng thái giải đấu, nhánh đấu, tỉ số & thông báo tới người chơi và khán giả)_

- **[EVID-15]**
  - **Tên nguồn:** How to create a Tournament Announcement | Challonge
  - **URL:** https://kb.challonge.com/en/article/how-to-create-a-tournament-announcement-k40pk/
  - **Đơn vị phát hành:** Challonge (Challonge Knowledge Base / Help Center)
  - **Ngày xuất bản / cập nhật:** 17/12/2025 (cập nhật; hiển thị cuối bài)
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả cơ chế Organizer chủ động phát hành và quản lý thông báo cập nhật thông tin giải đấu tới người tham gia:
    - **Nội dung thông báo:** Organizer có thể tạo thông báo (**Tournament Announcements**) để phổ biến luật thi đấu, cập nhật lịch thi đấu, gửi lời nhắc và các thông tin quan trọng trong suốt quá trình tổ chức giải.
    - **Kênh phân phối tới người chơi:** Những người tham gia đăng ký bằng tài khoản Challonge nhận được thông báo trực tiếp trong hệ thống và qua email.
    - **Quản trị & chia sẻ thông báo:** Organizer có thể ghim (**pin**) thông báo quan trọng, chỉnh sửa (**edit**), xóa (**delete**) hoặc lấy liên kết chia sẻ (**share link**) để gửi trực tiếp qua các kênh bên ngoài.
    - **Giới hạn thông tin của nguồn:** Tài liệu không mô tả cơ chế tự động gửi thông báo khi dữ liệu nhánh đấu hoặc tỉ số trận đấu thay đổi, không hỗ trợ hẹn giờ đăng thông báo, và không mô tả cơ chế cập nhật diễn biến nhánh đấu/tỉ số tới người theo dõi bên ngoài (**Spectator**).
  - **RQ liên quan:** RQ-06, RQ-10 (một phần)
  - **Miền nghiệp vụ:** Tournament Updates
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Xác nhận cơ chế truyền thông chủ động từ Organizer tới người tham gia (`Announcement` qua thông báo nội bộ, email và liên kết chia sẻ), đồng thời làm rõ khoảng trống giữa thông báo thủ công của ban tổ chức với việc cập nhật trạng thái trận đấu/nhánh đấu tới khán giả.

---

## Nhóm B: Đặc thù luật thi đấu & Tính đa trò chơi

### RQ-07: Generic vs. Game-specific Rules

_(Mục tiêu: Phân tách quy tắc phổ quát cho nhiều game với quy tắc đặc thù từng trò chơi)_

- **[EVID-16]**
  - **Tên nguồn:** Define your Match Format | Toornament Knowledge Base
  - **URL:** https://help.toornament.com/match/define-your-match-format
  - **Đơn vị phát hành:** Toornament (Toornament Knowledge Base)
  - **Ngày xuất bản / cập nhật:** 15/06/2021 (theo metadata của trang; trang hiển thị mốc tương đối).
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả cách nền tảng cấu hình các quy tắc tổ chức trận đấu mang tính phổ quát (Match Format) áp dụng chung cho nhiều trò chơi và các tùy chọn điều chỉnh theo đặc thù thể loại:
    - **Cấu hình phân cấp và kế thừa (`Inherited Format`):** Thể thức trận đấu quản lý cách vận hành các ván đấu (`games`) bên trong một trận (`match`), có thể thiết lập ở 5 cấp độ từ tổng quát đến chi tiết gồm **Tournament**, **Stage**, **Group**, **Round** và **Match** (mặc định kế thừa từ cấp trên).
    - **Các thể thức trận đấu phổ quát:**
      - _No games:_ Trận đấu không chia thành các ván con; chỉ ghi nhận bên thắng và có thể nhập kèm tỉ số tùy chọn.
      - _Single game:_ Trận đấu gồm một ván duy nhất quyết định trực tiếp kết quả.
      - _Home and away:_ Thi đấu 2 ván (lượt đi/lượt về), xác định người thắng theo tổng điểm tích lũy của cả hai ván.
      - _Best-of (BO-N):_ Bên thắng là bên giành chiến thắng hơn một nửa tổng số $N$ ván; hỗ trợ tùy chọn kết thúc sớm trận đấu khi một bên không còn khả năng thắng chung cuộc.
      - _Fixed games:_ Thi đấu đủ số ván cố định bất kể kết quả trung gian, xác định người thắng sau khi hoàn tất toàn bộ số ván.
      - _Fixed games (advanced):_ Phiên bản mở rộng của _Fixed games_, thiết kế phù hợp cho các thể loại đặc thù như **Battle Royale** và **Free-for-all**.
    - **Cơ chế tính toán kết quả (`Calculations`):** Hỗ trợ 3 chế độ gồm **Score-based** (nhập điểm từng ván để hệ thống tự xác định kết quả ván và tính tỉ số trận), **Result-based** (nhập kết quả thắng/thua từng ván để cộng điểm trận, điểm số ván chỉ mang tính tham khảo) và **None** (nhập thủ công toàn bộ).
    - **Giới hạn thông tin của nguồn:** Tài liệu chỉ mô tả khung cấu hình thể thức trận đấu và quy tắc tổng hợp điểm/kết quả chung của nền tảng; không trình bày luật thi đấu chi tiết, chỉ số chuyên môn hay quy tắc phân định hòa (tie-breaker) đặc thù của từng tựa game cụ thể.
  - **RQ liên quan:** RQ-07, RQ-11 (một phần)
  - **Miền nghiệp vụ:** Tournament Creation, Match Management, Game Rules
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Cung cấp bằng chứng trực tiếp cho việc phân tách tầng quy tắc phổ quát (`Generic Ruleset`: cấu hình `BO-N`, `Single game`, `Fixed games`, chế độ tính điểm `Score-based` vs. `Result-based` theo từng cấp vòng đấu) khỏi tầng chỉ số chuyên biệt của từng tựa game sẽ được làm rõ ở `RQ-08` và `RQ-09`.

### RQ-08: Clash of Clans – Ngữ cảnh điều lệ cụ thể

_(Mục tiêu: Chỉ số trận đấu & quy tắc phân định hòa gắn với thể thức và phiên bản điều lệ cụ thể)_

- **[EVID-17]**
  - **Tên nguồn:** Clash of Clans World Championship 2024 Official Rulebook | Supercell
  - **URL:** https://esports.clashofclans.com/news/2024-world-championship-rules
  - **Đơn vị phát hành:** Supercell (Clash of Clans Esports)
  - **Ngày xuất bản / cập nhật:** 01/04/2024 (Áp dụng cho mùa giải Clash of Clans World Championship 2024)
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu quy định luật thi đấu chính thức cho thể thức **5v5 Clan War (Friendly War)** trong hệ thống giải Clash of Clans World Championship 2024, làm rõ các chỉ số ghi nhận kết quả và cơ chế phân định hòa (Tie-breaker):
    - **Cấu trúc trận đấu & chỉ số ghi nhận:** Mỗi trận đấu diễn ra giữa 2 đội (mỗi đội gồm 5 thành viên thi đấu ở cấp độ Town Hall 16). Mỗi tuyển thủ chỉ được thực hiện **1 lượt tấn công** (tổng cộng 5 lượt tấn công mỗi đội; thời gian chuẩn bị 15 phút và thời gian chiến đấu 60 phút). Kết quả trận đấu được ghi nhận dựa trên 3 chỉ số chính theo thứ tự ưu tiên:
      1. **Tổng số Sao (Total Stars):** Tối đa 15 sao (3 sao/trận đánh). Đội có tổng số sao cao hơn giành chiến thắng.
      2. **Tổng phần trăm phá hủy (Total Destruction Percentage):** Nếu hai đội bằng số sao, đội có tổng tỷ lệ phần trăm phá hủy trung bình cao hơn sẽ thắng.
      3. **Thời gian tấn công trung bình (Average Attack Duration):** Nếu cả tổng số sao và tổng phần trăm phá hủy đều bằng nhau, đội có thời gian tấn công trung bình ngắn hơn (tính trên các lượt tấn công có sao / hoàn thành nhanh hơn) sẽ giành chiến thắng.
    - **Xử lý trường hợp hòa tuyệt đối (Sudden Death / Rematch):** Trong trường hợp hiếm hoi cả 3 chỉ số trên đều cân bằng tuyệt đối, hai đội sẽ thi đấu một trận **1v1 Tie-breaker** (mỗi đội cử 1 đại diện tấn công lẫn nhau; áp dụng lại thứ tự ưu tiên: Số sao → Phần trăm phá hủy → Thời gian tấn công) cho đến khi phân định được đội thắng.
    - **Giới hạn thông tin của nguồn:** Tài liệu áp dụng cho thể thức thi đấu chuyên nghiệp 5v5 chuẩn của Supercell (Town Hall 16, năm 2024); chưa bao quát các biến thể quy mô khác ở giải cộng đồng như 1v1, 3v3 hay Clan War 10v10/15v15 (nơi mỗi người chơi có thể có 2 lượt tấn công thay vì 1 lượt).
  - **RQ liên quan:** RQ-08, RQ-07 (một phần)
  - **Miền nghiệp vụ:** Game Rules, Result Submission, Result Verification
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Cung cấp bộ thông số kết quả đặc thù của Clash of Clans (`Stars` + `Destruction %` + `Average Attack Duration`) và chuỗi quy tắc phân định hòa đa tầng (`Tie-breaker`), chứng minh rằng cấu trúc lưu trữ kết quả trận đấu của Clash of Clans không thể chỉ dùng cặp tỉ số nguyên đơn giản (`Score A - Score B`) như các game đối kháng thông thường.

### RQ-09: Liên Quân Mobile (Arena of Valor) – Ngữ cảnh điều lệ cụ thể

_(Mục tiêu: Quy định đội hình, thể thức loạt trận & ghi nhận kết quả ván đấu gắn với phiên bản điều lệ cụ thể)_

- **[EVID-18]**
  - **Tên nguồn:** Luật thi đấu Thể thao điện tử Liên Quân Mobile (Đấu Trường Danh Vọng Series B) | Garena Liên Quân Mobile
  - **URL:** https://lienquan.garena.vn/luat-thi-dau-the-thao-dien-tu-lien-quan-mobile-dau-truong-danh-vong-series-b/
  - **Đơn vị phát hành:** Garena (Trang chủ Liên Quân Mobile Việt Nam)
  - **Ngày xuất bản / cập nhật:** 04/07/2023
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu quy định luật thi đấu chính thức cho hệ thống giải Đấu Trường Danh Vọng Series B với các quy tắc cụ thể về đội hình, loạt trận Best-of-Series và ghi nhận kết quả:
    - **Quy định đội hình & thay người trong loạt trận:** Trong thời gian diễn ra trận đấu, khu vực thi đấu chỉ giới hạn cho các thành viên thuộc đội hình chính thức (kèm tối đa 3 thành viên Ban huấn luyện gồm HLV trưởng, trợ lý HLV và phân tích viên hỗ trợ khâu cấm-chọn). Mỗi đội được phép thay đổi tối đa **3 thành viên dự bị** trong một cặp đấu `BO3`, `BO5` hoặc `BO7`; thành viên đã thay ra không thể quay lại thi đấu trong cùng trận đó. Thời điểm thay người chỉ có hiệu lực sau ván 1 hoặc ván 2 (đối với `BO3`), sau ván 2 hoặc ván 4 (đối với `BO5`), và sau ván 3 hoặc ván 5 (đối với `BO7`).
    - **Thể thức Best-of-Series & Luật Cấm-Chọn (Global Ban-Pick):** Ở thể thức `BO3` và `BO5`, mỗi đội không được phép chọn lại các vị tướng mà chính đội đó đã sử dụng ở những ván trước trong cùng trận (việc chọn tướng đối thủ đã dùng không bị hạn chế). Ở thể thức `BO7`, từ ván 1 đến ván 6 mỗi đội chỉ được chọn mỗi vị tướng tối đa một lần, riêng ván 7 áp dụng chế độ **Chọn Ẩn** (hai đội chọn 5 tướng khác nhau và không thấy lượt cấm/chọn của đối thủ). Đội chọn cấm-chọn trước ở bên đội xanh, chọn sau ở bên đội đỏ và đổi bên luân phiên từ ván thứ 2.
    - **Ghi nhận kết quả ván đấu & quy tắc xử thua/xử thắng:** Trọng tài chịu trách nhiệm xác nhận và ghi lại kết quả trận đấu (Mục 6.1). Nếu một đội bị xử thua cuộc (Mục 6.4), kết quả được ghi nhận theo điểm số tối thiểu để thắng loạt trận (ví dụ `3-0` cho `BO5` và `4-0` cho `BO7`) và không ghi nhận các chỉ số thống kê khác. Trường hợp phát sinh sự cố kỹ thuật sau phút thứ 3, BTC có thể quyết định xử thắng nếu một đội đạt điều kiện chênh lệch rõ rệt (tỷ lệ vàng $> 4/3$, chênh lệch trụ còn lại $> 3$, hoặc chênh lệch trụ nhà lính $> 1$).
    - **Giới hạn thông tin của nguồn:** Tài liệu không nêu chi tiết quy trình đăng ký danh sách thành viên tối thiểu/tối đa trước mùa giải hay công cụ phần mềm lưu trữ bảng điểm của trọng tài.
  - **RQ liên quan:** RQ-09, RQ-07 (một phần), RQ-02 (một phần)
  - **Miền nghiệp vụ:** Game Rules, Team Management, Result Verification
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Cung cấp bằng chứng đặc thù của Liên Quân Mobile ở cấp độ giải đấu quy chuẩn: cơ chế thay người theo từng mốc ván của `BO3/BO5/BO7`, ràng buộc lịch sử chọn tướng giữa các ván trong cùng một trận (Global Ban-Pick), quy tắc đổi bên xanh/đỏ và cách ghi nhận tỉ số tối thiểu khi xử thua (`3-0`, `4-0`).

- **[EVID-19]**
  - **Tên nguồn:** Tứ Phương Đại Chiến - Thập Kỷ Hội Ngộ | Liên Quân Mobile
  - **URL:** https://lienquan.garena.vn/khoi-tranh-giai-dau-danh-cho-game-thu-26-tu-phuong-dai-chien/
  - **Đơn vị phát hành:** Garena (Trang chủ Liên Quân Mobile Việt Nam)
  - **Ngày xuất bản / cập nhật:** 15/09/2026
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu công bố thể lệ giải đấu cộng đồng toàn quốc _Tứ Phương Đại Chiến – Thập Kỷ Hội Ngộ (2026)_ cho thấy cách áp dụng luật Liên Quân Mobile trong bối cảnh giải phong trào nhiều giai đoạn:
    - **Quy định đội hình & giám sát thi đấu:** Đội tuyển đăng ký tham gia cần tập trung tối thiểu **5 thành viên** thi đấu tại cùng một địa điểm và thực hiện gọi video (video call) với trọng tài giám sát trong suốt quá trình thi đấu trực tuyến.
    - **Áp dụng thể thức Best-of-Series theo từng vòng:** Giai đoạn 1 (vòng loại nội bộ từng tỉnh) áp dụng **BO3 cấm chọn quốc tế** theo thể thức loại trực tiếp; Giai đoạn 2 (34 tỉnh thành chia 8 nhánh) áp dụng **BO3 cấm chọn quốc tế** theo thể thức nhánh thắng – nhánh thua; Giai đoạn 3 (vòng 16 đội) và Vòng PlayOffs áp dụng **BO5 cấm chọn quốc tế**.
    - **Giới hạn thông tin của nguồn:** Bản tin thể lệ không nêu chi tiết số lượng thành viên dự bị tối đa được đăng ký hay quy tắc xử lý tranh chấp tỉ số từng ván.
  - **RQ liên quan:** RQ-09, RQ-07 (một phần), RQ-10 (một phần)
  - **Miền nghiệp vụ:** Game Rules, Team Management, Tournament Creation
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Làm rõ sự biến thiên khi tổ chức giải Liên Quân Mobile ở quy mô cộng đồng: vẫn duy trì thể thức `BO3/BO5 cấm chọn quốc tế` từ vòng loại nhưng kết hợp giám sát từ xa qua video call và yêu cầu tối thiểu 5 thành viên thi đấu tập trung.

---

## Nhóm C: Hiện trạng quy trình và bằng chứng về khó khăn

### RQ-10: Tool Ecosystem & Workflow Variations

_(Mục tiêu: Các công cụ và cách phối hợp quy trình trong thực tế theo quy mô/tựa game)_

- **[EVID-20]**
  - **Tên nguồn:** Esports Event Checklist: 50-Point Guide for Tournament Organizers | YouthGeekers
  - **URL:** https://youthgeekers.com/blogs/esports-event-checklist
  - **Đơn vị phát hành:** YouthGeekers (Esports Operations & Tournament Guide)
  - **Ngày xuất bản / cập nhật:** 02/07/2026
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu cẩm nang quy trình tổ chức giải đấu esports trình bày danh mục các công cụ phổ biến và cách phân công vận hành theo quy mô sự kiện:
    - **Hệ sinh thái công cụ phối hợp đa nền tảng:** Trong vận hành thực tế, ban tổ chức thường kết hợp nhiều công cụ chuyên biệt thay vì một hệ thống duy nhất, bao gồm: **Battlefy hoặc Challonge** (quản lý nhánh đấu và cấu hình đăng ký), **Discord** (làm trung tâm điều phối giải đấu với các kênh riêng cho thông báo, check-in, hỗ trợ và liên lạc trận đấu), **Notion hoặc Google Sheets** (quản lý kịch bản điều hành theo phút / run-of-show), **OBS hoặc Streamlabs** (phát sóng trực tiếp) và **Figma** (thiết kế đồ họa phủ sóng).
    - **Sự biến thiên quy trình theo quy mô & hình thức tổ chức:** Các giải đấu quy mô lớn thường chuyển sang sử dụng **Toornament**; các sự kiện thi đấu trực tiếp (LAN) đòi hỏi thời gian chuẩn bị gấp 3–4 lần so với giải đấu trực tuyến có cùng quy mô.
    - **Cơ chế phân vai nhân sự điều hành:** Tài liệu mô tả mô hình tách bạch trách nhiệm theo từng đầu việc cụ thể gồm Trưởng trọng tài (Head Referee), Quản lý nhánh đấu (Bracket Manager), Điều phối phát sóng (Stream Producer), Bình luận viên (Caster) và Quản lý cộng đồng (Community Manager), kèm các mốc thời gian kiểm soát tiến độ (theo dõi tỷ lệ check-in mỗi 5 phút, phản hồi tranh chấp trong vòng 5 phút và cảnh báo chậm tiến độ vòng đấu sau 10 phút).
    - **Giới hạn thông tin của nguồn:** Tài liệu mang tính chất cẩm nang tổng hợp quy trình vận hành chuẩn, không cung cấp số liệu thống kê tỷ lệ sử dụng từng công cụ trong cộng đồng và không đi sâu vào đặc thù của từng tựa game mobile cụ thể.
  - **RQ liên quan:** RQ-10, RQ-11 (một phần)
  - **Miền nghiệp vụ:** Tool Ecosystem, Tournament Operations, Tournament Updates
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Cung cấp bằng chứng trực tiếp cho mô hình quy trình kết hợp nhiều công cụ rời rạc (`Bracket Tool + Discord Hub + Sheets/Notion`) trong tổ chức giải đấu thực tế, đồng thời làm rõ sự phân hóa lựa chọn công cụ giữa giải cộng đồng quy mô nhỏ/nhanh và giải quy mô lớn.

- **[EVID-21]**
  - **Tên nguồn:** 10 Online Tournament Organizer Tools for Esports | GamerPlug
  - **URL:** https://gamerplug.app/en/blog/online-tournament-organizer
  - **Đơn vị phát hành:** GamerPlug (Esports Community Platform Blog)
  - **Ngày xuất bản / cập nhật:** 16/09/2026
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu tổng hợp các nhóm công cụ được các cộng đồng và ban tổ chức giải đấu trực tuyến sử dụng dựa trên đặc thù cộng đồng, tựa game và mục tiêu vận hành:
    - **Phân hóa lựa chọn công cụ theo đặc thù vận hành:**
      - _Nhóm giải nhanh, gọn nhẹ:_ Sử dụng **Challonge** khi cần tạo nhánh đấu nhanh, cấu trúc đơn giản và hạn chế thời gian làm quen hệ thống quản trị phức tạp.
      - _Nhóm giải tích hợp toàn diện & tìm kiếm người chơi:_ Sử dụng **Battlefy** hoặc **Toornament** khi cần quản lý trọn vòng đời (đăng ký, check-in, nhánh đấu, tranh chấp, chat trận đấu) hoặc vận hành các chuỗi giải đấu dài hạn có thương hiệu riêng.
      - _Nhóm cộng đồng sinh hoạt tập trung trên Discord & game mobile:_ Sử dụng các công cụ gắn liền với Discord (như bot **Game.tv**) cho phép người chơi đăng ký, check-in và cập nhật nhánh đấu ngay trong máy chủ Discord mà không cần chuyển sang giao diện quản trị bên ngoài, giúp giảm tỷ lệ bỏ cuộc ở các giải cộng đồng định kỳ hàng tuần và các tựa game di động.
    - **Các công cụ bổ trợ chuyên biệt:** Với các giải có huy động quỹ giải thưởng hoặc bán vé, ban tổ chức thường kết hợp thêm nền tảng chuyên về tài chính/trả thưởng (như **Matcherino**) thay vì xử lý trực tiếp trên công cụ chia nhánh.
    - **Giới hạn thông tin của nguồn:** Tài liệu tập trung phân loại nhóm công cụ và ngữ cảnh áp dụng theo quy mô/cộng đồng, không ghi nhận chi tiết các lỗi kỹ thuật cụ thể phát sinh khi đồng bộ dữ liệu giữa các công cụ.
  - **RQ liên quan:** RQ-10, RQ-13 (một phần)
  - **Miền nghiệp vụ:** Tool Ecosystem, Participant Registration, Adoption Constraints
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Làm rõ lý do tồn tại của các mô hình tổ chức giải khác nhau (từ `Discord-first` cho giải tuần/game mobile đến nền tảng web chuyên biệt cho giải quy mô lớn) và gợi mở yếu tố đánh đổi về mức độ tiện lợi khi người chơi tham gia giải ngay trên kênh giao tiếp quen thuộc.

### RQ-11: Documented Tournament Workflows

_(Mục tiêu: Tổng hợp quy trình nghiệp vụ xuyên suốt từ đăng ký, quản lý người tham gia, chia nhánh, lập lịch đến xác nhận kết quả — kèm đầu vào, đầu ra và quy tắc xử lý)_

- **[EVID-22]**
  - **Tên nguồn:** Tournament Organizer Checklist | Brackify Docs
  - **URL:** https://brackify.gg/docs/tournament-organizer-checklist
  - **Đơn vị phát hành:** Brackify (Brackify Documentation)
  - **Ngày xuất bản / cập nhật:** Không rõ (tài liệu hướng dẫn trực tuyến trên Brackify Docs, không hiển thị ngày xuất bản/cập nhật cụ thể).
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu mô tả trình tự vận hành quy chuẩn xuyên suốt vòng đời một giải đấu từ khâu chuẩn bị, chốt danh sách, sinh nhánh đấu đến ghi nhận kết quả và kết thúc giải:
    - **Giai đoạn 1 – Thiết lập thông tin & điều lệ (Pre-Event Setup):** Công bố thông tin cốt lõi (ngày giờ, địa điểm/nền tảng, tựa game, điều kiện tham gia, thể thức giải, độ dài loạt trận, quy định thiết bị/cài đặt hợp lệ, luật chung kết), thiết lập hạn chót đăng ký, hạn chót check-in, quy định xử thua vắng mặt (no-show/lateness) và quy trình giải quyết tranh chấp/khiếu nại.
    - **Giai đoạn 2 – Đóng đăng ký, Check-in & Ổn định danh sách trước khi chia nhánh (Pre-Bracket Freeze):** Thực hiện tuần tự 7 bước khóa dữ liệu trước khi công bố nhánh đấu: (1) Đóng/đóng băng cổng đăng ký (`Close or freeze registration`) → (2) Chạy quy trình điểm danh (`Run check-in`) → (3) Loại bỏ các trường hợp xác nhận vắng mặt (`Remove confirmed no-shows`) → (4) Xử lý các trường hợp đăng ký muộn được duyệt trước khi xếp hạt giống → (5) Xếp hạt giống trên tập danh sách thực tế đã xác nhận (`Seed the actual confirmed field`) → (6) Tính toán suất miễn đấu (`BYE`) chính xác → (7) Chỉ công bố nhánh đấu sau khi danh sách tham gia đã ổn định (`Publish the bracket only after the field is stable`).
    - **Giai đoạn 3 – Điều phối trận đấu, ghi nhận kết quả & phân xử (Live Event Execution):** Gọi trận liên tục để tránh lãng phí thời gian chờ; ghi nhận kết quả ngay lập tức lên một nhánh đấu thống nhất duy nhất (`one authoritative bracket`); áp dụng nhất quán quy định xử phạt đi muộn; xử lý tranh chấp thông qua nhân sự được chỉ định (lưu giữ bằng chứng như ảnh chụp màn hình, bản phát lại/replay, video stream và kiểm tra riêng thông tin từ hai bên khi có mâu thuẫn).
    - **Giai đoạn 4 – Chốt giải & lưu trữ hậu kiểm (Post-Event Closure):** Xác nhận trạng thái cuối cùng của nhánh đấu, công bố thứ hạng chung cuộc (`Publish placements`), xử lý trao thưởng và ghi chép lại các sự cố vận hành để cải thiện cho giải sau.
    - **Giới hạn thông tin của nguồn:** Tài liệu cung cấp khung quy trình vận hành tuần tự (checklist) cho cả giải đấu cộng đồng tại chỗ (local) và trực tuyến, nhưng không quy định chi tiết cấu trúc dữ liệu kỹ thuật hay cơ chế tự động hóa bằng phần mềm cho từng bước.
  - **RQ liên quan:** RQ-11, RQ-01 (một phần), RQ-03 (một phần), RQ-05 (một phần)
  - **Miền nghiệp vụ:** Tournament Creation, Participant Registration, Bracket Generation, Match Scheduling, Result Verification, Dispute Resolution
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Cung cấp trình tự ràng buộc chuyển trạng thái (state transition constraints) cốt lõi giữa đăng ký và chia nhánh: nhánh đấu chỉ được sinh và công bố sau khi đã đóng đăng ký, hoàn tất check-in, loại bỏ no-show và khóa tập danh sách hợp lệ để xếp hạt giống và phân bổ `BYE`.

#### Tổng hợp luồng quy trình nghiệp vụ tiêu biểu (Tham chiếu chéo `EVID-01` → `EVID-22`)

1. **Đăng ký tham gia** (`[EVID-01]`, `[EVID-02]`, `[EVID-03]`)
   - **Đầu vào:** Cấu hình giải (giới hạn suất, thời gian mở/đóng, điều kiện quốc gia/độ tuổi, Custom Fields) và hồ sơ đăng ký cá nhân/đội.
   - **Xử lý:** Chặn gửi đơn nếu thiếu trường `Required` hoặc sai điều kiện; đưa đơn vào trạng thái `Pending` (hoặc tự duyệt nếu bật Auto-accept); hỗ trợ nhập trực tiếp `Display Name` / `Bulk Add`.
   - **Đầu ra:** Danh sách đơn đăng ký (`Pending` / `Accepted` / `Refused`) và thông báo trạng thái.

2. **Quản lý người tham gia & đội** (`[EVID-04]`, `[EVID-05]`, `[EVID-06]`, `[EVID-22]`)
   - **Đầu vào:** Ngưỡng thành viên `Min/Max`, danh sách thành viên chính/dự bị, liên kết mời đội và trạng thái Check-in.
   - **Xử lý:** Đội chỉ hợp lệ khi đủ quân số tối thiểu (`Auto-Join`); khóa thay đổi `Active Roster` khi giải bắt đầu; đóng đăng ký và loại các trường hợp `No-show` sau Check-in trước khi chia nhánh.
   - **Đầu ra:** Tập danh sách người chơi/đội hình hợp lệ đã khóa (`Confirmed Field`).

3. **Chia nhánh đấu** (`[EVID-07]`, `[EVID-08]`, `[EVID-22]`)
   - **Đầu vào:** Danh sách đội đã xác nhận, thứ tự hạt giống (`Seeding`) và cấu trúc nhánh (`Single Elimination`).
   - **Xử lý:** Nếu số lượng $N \neq 2^k$, tự động tính suất `BYE` và ưu tiên cấp cho nhóm hạt giống cao nhất để đưa nhánh về lũy thừa của 2 từ vòng 2; chỉ công bố sau khi danh sách ổn định.
   - **Đầu ra:** Cây nhánh đấu (`Bracket`) với các cặp đấu vòng 1 và các suất đi thẳng vòng 2.

4. **Lập lịch trận đấu** (`[EVID-09]`, `[EVID-10]`)
   - **Đầu vào:** Danh sách trận đấu đã sinh, múi giờ chuẩn của giải (`Timezone`) và khung giờ từng trận/vòng đấu.
   - **Xử lý:** Gán thời gian thi đấu đơn lẻ hoặc hàng loạt theo vòng dựa trên múi giờ giải; kết hợp `Match Check-in` (`I'm Ready`) trước giờ đấu để tự động xử thua nếu quá hạn.
   - **Đầu ra:** Lịch thi đấu công khai theo trận/vòng và trạng thái sẵn sàng của từng trận.

5. **Xác nhận kết quả & phân xử** (`[EVID-10]`, `[EVID-11]`, `[EVID-12]`, `[EVID-13]`, `[EVID-14]`)
   - **Đầu vào:** Tỉ số từng ván/trận, tệp ảnh bằng chứng đính kèm, xác nhận của đối thủ hoặc khiếu nại (`Dispute`).
   - **Xử lý:** Kiểm tra ràng buộc tỉ số theo `Best-of-N`; tự động chấp nhận nếu đối thủ không phản hồi hết giờ đếm ngược; nếu có `Dispute` thì chuyển trận sang `Unvalidated` để Organizer đối chiếu bằng chứng và nhập `Definitive Report` (hoặc ghi nhận `Forfeit` / `Reset`).
   - **Đầu ra:** Kết quả trận đấu chính thức, tự động đẩy đội thắng vào vòng tiếp theo và cập nhật nhánh đấu.

### RQ-12: Documented Operational Frictions

_(Mục tiêu: Khó khăn, sai sót, thao tác thủ công trong tài liệu hướng dẫn & thảo luận cộng đồng kèm bối cảnh và mức độ phổ biến)_

- **[EVID-23]**
  - **Tên nguồn:** What are the biggest mistakes new esports tournament organizers make? | r/esports (Reddit)
  - **URL:** https://www.reddit.com/r/esports/comments/1u84uxe/what_are_the_biggest_mistakes_new_esports/
  - **Đơn vị phát hành:** Cộng đồng r/esports trên Reddit (Thảo luận công khai)
  - **Ngày xuất bản / cập nhật:** 17/06/2026
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    - **Ngữ cảnh nguồn:** Thảo luận công khai trên diễn đàn `r/esports` (tháng 06/2026) chia sẻ kinh nghiệm thực tế về các sự cố vận hành thường gặp ở các giải đấu esports trực tuyến quy mô nhỏ đến vừa (8–64 đội/người chơi) điều phối qua Discord và công cụ tạo nhánh.
    - **Trải nghiệm trực tiếp & sự cố vận hành được ghi nhận:**
      - _Trôi thông tin lịch thi đấu trên kênh chat:_ Người tham gia bình luận (`Least-Movie-4045`) ghi nhận việc đăng lịch thi đấu trong kênh chat Discord khiến thông tin nhanh chóng bị chìm dưới hàng trăm tin nhắn, dẫn đến tình trạng người chơi không nắm được giờ đấu và liên tục nhắn hỏi ban tổ chức.
      - _Vắng mặt giờ thi đấu (No-show) do thiếu nhắc lịch & quy định chờ quá dài:_ Các giải quy mô nhỏ thường gặp tình trạng người chơi quên giờ thi đấu khi thiếu nhắc nhở trước giờ và không công bố rõ khung thời gian chờ ngắn hạn (ví dụ 5 phút thay vì 15 phút).
      - _Phát sinh tranh chấp kết quả & thắc mắc luật ngay trong ngày thi đấu:_ Chủ bài viết và người bình luận (`followteaser`, `matchupselect-gaming`) phản ánh việc người chơi không xác nhận điều lệ từ lúc đăng ký khiến ban tổ chức phải giải đáp dồn dập câu hỏi luật ngay trong giờ đấu, đồng thời các trận có khiếu nại kết quả (`contested results`) bắt buộc phải có quản trị viên trực tiếp kiểm tra phân xử.
      - _Hiệu ứng dây chuyền khi mở rộng quy mô quá sớm:_ Tổ chức giải 64 đội ngay từ đầu khi quy trình chưa chuẩn khiến các lỗi nhỏ tích tụ và làm chậm tiến độ các vòng đấu tiếp theo.
    - **Phân tách nhận định chủ quan & giới hạn nguồn:** Các gợi ý như giới hạn giải đầu tiên ở mức 8–16 đội hoặc dùng lịch đăng ký tự động (`subscription calendar`) là kinh nghiệm cá nhân của người bình luận. Thảo luận này phản ánh góc nhìn định tính của một nhóm thành viên cộng đồng, **không có dữ liệu thống kê định lượng để suy diễn tỷ lệ phổ biến trên toàn thị trường**.
  - **RQ liên quan:** RQ-12, RQ-05 (một phần), RQ-06 (một phần)
  - **Miền nghiệp vụ:** Operational Frictions, Match Scheduling, Dispute Resolution, Tournament Updates
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Cung cấp bằng chứng từ cộng đồng về các điểm nghẽn giao tiếp và điều phối thời gian thực (trôi lịch thi đấu trên chat, quên giờ check-in, xử lý tranh chấp kết quả thủ công và áp lực trả lời luật lặp lại trong ngày thi đấu).

- **[EVID-24]**
  - **Tên nguồn:** Question for people who run E-Sports tournaments | r/esports (Reddit)
  - **URL:** https://www.reddit.com/r/esports/comments/1ry237a/question_for_people_who_run_esports_tournaments/
  - **Đơn vị phát hành:** Cộng đồng r/esports trên Reddit (Thảo luận công khai)
  - **Ngày xuất bản / cập nhật:** 19/03/2026
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    - **Ngữ cảnh nguồn:** Thảo luận công khai trên diễn đàn `r/esports` (tháng 03/2026) giữa những người trực tiếp tổ chức giải đấu cộng đồng định kỳ (`weeklies / locals`) và người chơi tham gia các nền tảng như Challonge, Battlefy, start.gg.
    - **Trải nghiệm trực tiếp & vướng mắc vận hành được ghi nhận:**
      - _Biến động danh sách tham gia sát giờ buộc phải dựng nhánh thủ công:_ Người tổ chức giải định kỳ (`_Richter_Belmont_`) chia sẻ thực tế tại các giải cộng đồng quy mô nhỏ: người chơi thường xác nhận tham gia ngay sát giờ đấu, buộc ban tổ chức phải nhập tay danh sách và dựng nhánh trên Challonge ngay tại thời điểm tập hợp thay vì dùng quy trình đăng ký đóng trước.
      - _Đánh đổi giữa tính đơn giản và độ đầy đủ tính năng:_ Người tham gia bình luận (`ClassyChris23`) ghi nhận sự phân mảnh thói quen giữa các cộng đồng game (Challonge, Battlefy, start.gg); trong đó nền tảng nhiều tính năng như start.gg bị đánh giá là cồng kềnh, khó cấu hình nâng cao và khó tìm kiếm, còn Challonge dễ thiết lập nhanh nhưng thiếu các chức năng quản lý giải thưởng/thanh toán tích hợp.
    - **Phân tách nhận định chủ quan & giới hạn nguồn:** Các ý kiến đánh giá triển vọng của nền tảng giải đấu mới trong chuỗi bình luận là quan điểm cá nhân; bài thảo luận phản ánh trải nghiệm thực tế của một nhóm người tổ chức giải nhỏ/định kỳ, **không đại diện thống kê cho toàn bộ cộng đồng esports**.
  - **RQ liên quan:** RQ-12, RQ-10 (một phần), RQ-13 (một phần)
  - **Miền nghiệp vụ:** Operational Frictions, Tool Ecosystem, Adoption Constraints
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Làm rõ mâu thuẫn vận hành giữa tốc độ thiết lập tại chỗ của các giải cộng đồng nhỏ (cần nhập nhanh người chơi sát giờ) với độ phức tạp cấu hình của các nền tảng giải đấu lớn.

#### Tổng hợp điểm nghẽn vận hành đã ghi nhận (`[EVID-01]` → `[EVID-24]`)

- **Rủi ro lệch nhánh đấu khi danh sách chưa ổn định:** Công bố nhánh trước khi đóng đăng ký, hoàn tất check-in và loại `no-show` dễ làm sai lệch hạt giống và suất `BYE`, buộc chỉnh sửa lại nhánh (`[EVID-22]`).
- **Thao tác thủ công & độ trễ cập nhật thông tin:** Ban tổ chức phải theo dõi liên tục theo chu kỳ 5–10 phút (`[EVID-20]`), xử lý các yêu cầu sửa tên/đội hình sau giờ bắt đầu giải (`[EVID-06]`), và giải đáp các câu hỏi trùng lặp về lịch đấu/luật lệ khi thông tin bị trôi trên kênh chat (`[EVID-23]`).
- **Giới hạn xử lý ngoại lệ & lưu vết hậu kiểm:** Cơ chế xử thua bỏ cuộc ở một số công cụ áp dụng cho toàn bộ giải thay vì từng trận đơn lẻ (`[EVID-14]`), thiếu nhật ký lịch sử chỉnh sửa/đặt lại tỉ số (`[EVID-12]`, `[EVID-13]`) và thiếu công cụ quản lý giải thưởng tích hợp ở các công cụ chia nhánh gọn nhẹ (`[EVID-21]`, `[EVID-24]`).
- **Mức độ phổ biến:** Các tình huống trên được ghi nhận trực tiếp trong tài liệu hướng dẫn vận hành và thảo luận cộng đồng định tính, chưa có khảo sát định lượng để kết luận tỷ lệ xảy ra chung trên thị trường.

### RQ-13: Potential Adoption Constraints

_(Mục tiêu: Ghi nhận các rào cản ảnh hưởng đến việc áp dụng nền tảng quản lý giải đấu tập trung dựa trên tài liệu tham chiếu & phân tách giả thuyết cần kiểm chứng thêm)_

- **[EVID-25]**
  - **Tên nguồn:** Onboarding Optimization for Tournament Platforms | Lifecycle Architect
  - **URL:** https://lifecyclearchitect.com/guides/onboarding-optimization-for-tournament-platforms/
  - **Đơn vị phát hành:** Lifecycle Architect (Product & Growth Guide)
  - **Ngày xuất bản / cập nhật:** 27/04/2026
  - **Ngày truy cập:** 07/12/2026
  - **Nội dung được sử dụng làm bằng chứng:**
    Tài liệu phân tích các rào cản đặc thù trong quá trình tiếp cận và sử dụng nền tảng quản lý giải đấu từ góc độ trải nghiệm đa vai trò và chu kỳ sự kiện:
    - **Tính chất sử dụng theo chu kỳ sự kiện (`Episodic / Burst Usage`):** Khác với các công cụ làm việc hàng ngày, người dùng nền tảng giải đấu chỉ truy cập theo từng đợt ngắn hạn khi mở đăng ký, công bố nhánh đấu hoặc đến lịch thi đấu, sau đó rời đi cho đến sự kiện kế tiếp. Việc tham gia đột xuất dưới áp lực hạn chót (ví dụ đội trưởng đăng ký sát giờ đóng cổng hoặc quản trị viên chuyển dữ liệu từ bảng tính ngay trước ngày thi đấu) khiến người dùng dễ gặp lúng túng nếu phải học lại cách thao tác trên hệ thống mỗi lần quay lại.
    - **Độ phức tạp từ môi trường đa vai trò (`Multi-role Complexity`):** Một nền tảng giải đấu phục vụ đồng thời nhiều nhóm đối tượng có mục tiêu và mức độ khẩn cấp khác nhau (Organizer, Team Captain, Player, Referee). Việc áp đặt một luồng khởi đầu tuyến tính giống nhau cho mọi vai trò làm tăng rào cản tiếp cận ngay từ phiên truy cập đầu tiên.
    - **Tâm lý e ngại sai sót khi thiết lập giải của Organizer (`Organizer Launch Anxiety`):** Người tổ chức mới thường lo ngại việc vô tình công bố công khai một giải đấu chưa hoàn chỉnh hoặc gửi sai thông tin lịch trình tới hàng trăm người chơi. Thiếu các cơ chế hỗ trợ như lưu bản nháp (`Draft`), xem trước giao diện người chơi (`Preview Mode`) hoặc chạy thử đăng ký (`Test Registration`) làm giảm sự tự tin khi chuyển đổi sang nền tảng mới.
    - **Giới hạn thông tin của nguồn:** Tài liệu tập trung phân tích rào cản thiết kế luồng tiếp cận sản phẩm; các con số ước tính về tỷ lệ rời bỏ người dùng nêu trong bài viết mang tính nhận định tham khảo của tác giả và không kèm dữ liệu khảo sát thực nghiệm độc lập.
  - **RQ liên quan:** RQ-13, RQ-10 (một phần)
  - **Miền nghiệp vụ:** Adoption Constraints, User Onboarding, Tournament Creation
  - **Ý nghĩa đối với nghiên cứu ArenaHub:** Bổ sung góc nhìn về rào cản tiếp nhận mang tính cấu trúc của nền tảng giải đấu (sử dụng gián đoạn theo sự kiện, phân tách luồng thao tác theo vai trò và nhu cầu có chế độ nháp/xem trước để giảm áp lực cho Organizer).

#### Tổng hợp các rào cản áp dụng & giả thuyết cần kiểm chứng thêm

_(Lưu ý phạm vi theo `01-research-plan.md`: Các nội dung dưới đây chỉ ghi nhận rào cản đã có bằng chứng tài liệu hoặc giả thuyết định hướng cho các bước phân tích tiếp theo, không coi là kết luận định lượng về hành vi người dùng cuối.)_

1. **Các rào cản đã có nguồn tài liệu hỗ trợ (`[EVID-03]`, `[EVID-05]`, `[EVID-21]`, `[EVID-24]`, `[EVID-25]`):**
   - **Rào cản yêu cầu tạo tài khoản & nhập liệu ban đầu:** Việc bắt buộc người tham gia đăng ký tài khoản nền tảng hoặc điền nhiều trường thông tin tùy chỉnh (`Custom Fields`) làm tăng độ trễ ở các giải phong trào nhanh, dẫn đến việc các nền tảng như Challonge phải duy trì cơ chế nhập tên thủ công không cần tài khoản (`[EVID-03]`, `[EVID-05]`).
   - **Thói quen sinh hoạt cố định trên kênh giao tiếp hiện có:** Cộng đồng game thủ và các giải mobile thường vận hành tập trung trên Discord; việc yêu cầu người chơi chuyển sang một nền tảng web độc lập dễ phát sinh rào cản chuyển đổi và làm tăng tỷ lệ bỏ cuộc ở các giải định kỳ quy mô nhỏ (`[EVID-21]`, `[EVID-24]`).
   - **Độ phức tạp cấu hình & tâm lý e ngại sai sót của Organizer:** Các hệ thống nhiều tính năng dễ bị đánh giá là cồng kềnh, khó thiết lập khi cần dựng giải nhanh (`[EVID-24]`), đồng thời Organizer mới có tâm lý e ngại công bố nhầm giải đấu chưa hoàn tất thông tin nếu thiếu cơ chế lưu nháp hoặc xem trước (`[EVID-25]`).
   - **Tần suất sử dụng gián đoạn theo sự kiện (`Episodic Usage`):** Người dùng chỉ tương tác với hệ thống trong thời gian ngắn diễn ra giải đấu dưới áp lực hạn chót, đòi hỏi giao diện và luồng thao tác theo từng vai trò phải trực quan ngay lập tức mà không cần thời gian đào tạo (`[EVID-25]`).

2. **Các giả thuyết cần nghiên cứu thêm (Chưa có bằng chứng kiểm chứng trực tiếp):**
   - Mức độ sẵn sàng tạo tài khoản mới trên một nền tảng độc lập như ArenaHub của người chơi cộng đồng tại Việt Nam (đặc biệt với nhóm người chơi mobile như Clash of Clans và Liên Quân Mobile) khi chưa tích hợp đăng nhập xã hội hoặc liên kết Discord.
   - Ngưỡng tối đa về số bước cấu hình giải đấu mà một Organizer phong trào chấp nhận trước khi quay lại sử dụng tổ hợp công cụ quen thuộc (Google Forms + Google Sheets + ứng dụng nhắn tin).
   - Mức độ tác động của việc thiếu tính năng quản lý quỹ giải thưởng/lệ phí tích hợp đến quyết định lựa chọn nền tảng của các giải đấu cộng đồng có thu phí hoặc trao thưởng hiện kim.

---

## Tổng kết nghiên cứu thứ cấp & Bàn giao sang `03-problem-analysis.md`

1. **Mức độ bao phủ phạm vi nghiên cứu:**
   - Hoàn thành trích xuất **25 bản ghi bằng chứng (`[EVID-01]` → `[EVID-25]`)** phủ đủ **13 câu hỏi nghiên cứu (`RQ-01` → `RQ-13`)** và **9 miền nghiệp vụ vòng đời giải đấu** theo đúng quy chuẩn 6 trường trích dẫn của `01-research-plan.md`.
2. **Các giới hạn dữ liệu của nghiên cứu thứ cấp (Secondary Research Limitations):**
   - **Thiếu dữ liệu định lượng:** Toàn bộ 25 nguồn cung cấp bằng chứng định tính về quy trình, cấu hình hệ thống, điều lệ thi đấu và các tình huống sự cố; không có số liệu thống kê để kết luận tỷ lệ phổ biến của từng điểm nghẽn trên thị trường.
   - **Độ phủ biến thể luật game:** Dữ liệu điều lệ Clash of Clans (`[EVID-17]`) tập trung vào thể thức 5v5 chuẩn giải đấu; các thể thức cộng đồng quy mô khác (1v1, 3v3, 10v10) chưa có tài liệu điều lệ riêng trong tập nguồn này.
   - **Thiên lệch nguồn tiếng Anh ở nhóm công cụ:** Các tài liệu nền tảng (`Toornament`, `Challonge`, `Battlefy`) và thảo luận cộng đồng (`r/esports`) chủ yếu phản ánh thói quen sử dụng công cụ quốc tế (Discord, Challonge, start.gg); thói quen sử dụng công cụ đặc thù của cộng đồng game thủ Việt Nam (như Zalo, Facebook Group) vẫn thuộc nhóm giả định cần lưu ý khi phân tích.
3. **Đầu vào bàn giao cho bước tiếp theo (`03-problem-analysis.md`):**
   - Sử dụng cụm `[EVID-01]` → `[EVID-16]` và `[EVID-22]` làm cơ sở mô tả **`[Documented Workflow]`** qua 9 miền nghiệp vụ.
   - Sử dụng cụm `[EVID-20]`, `[EVID-21]`, `[EVID-23]`, `[EVID-24]` làm cơ sở phân tích **`[Inferred Multi-tool Workflow]`** và các điểm nghẽn vận hành có bằng chứng (`[Documented Evidence]`).
   - Sử dụng cụm `[EVID-17]` → `[EVID-19]` làm cơ sở đối chiếu cấu trúc dữ liệu giữa `Generic Ruleset` và `Custom Ruleset` (Clash of Clans, Liên Quân Mobile).
