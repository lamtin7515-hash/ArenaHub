# Phase 1 – Problem Discovery: Problem & As-Is Workflow Analysis

- **Mã tài liệu:** `AH-DISC-003`
- **Tài liệu tham chiếu:** `01-research-plan.md` (`AH-DISC-001`), `02-secondary-research.md` (`AH-DISC-002`)
- **Trạng thái:** Completed
- **Cập nhật lần cuối:** 07/12/2026

---

## Quy ước phân loại dữ liệu & ranh giới phân tích

Tài liệu này tổng hợp và phân tích nghiệp vụ từ 25 bản ghi bằng chứng (`[EVID-01]` → `[EVID-25]`) theo đúng khung kiểm soát thiên kiến của `01-research-plan.md`:

1. **Ba cấp độ xác thực thông tin (Mục 5.1):**
   - **`[Documented Evidence]`**: Dữ liệu được trích xuất trực tiếp từ tài liệu chính thức hoặc thảo luận công khai đã kiểm chứng (`[EVID-01]` → `[EVID-25]`).
   - **`[Reasonable Assumption]`**: Suy luận logic có cơ sở từ cấu trúc nghiệp vụ hoặc sự kết nối các bằng chứng đã thu thập, chưa có số liệu đo lường trực tiếp.
   - **`[Unverified Hypothesis]`**: Giả thuyết chưa có đủ bằng chứng tài liệu, cần tiếp tục kiểm chứng ở các giai đoạn sau.
2. **Ba cấp độ quy trình As-Is (Mục 5.2):**
   - **`[Documented Workflow]`**: Luồng nghiệp vụ được mô tả trực tiếp từng bước trong tài liệu chính thức.
   - **`[Inferred Multi-tool Workflow]`**: Luồng nghiệp vụ được suy luận từ việc phối hợp nhiều công cụ độc lập, tách bạch rõ phần có nguồn trích dẫn và phần suy luận kết nối.
   - **`[Illustrative Hypothetical Workflow]`**: Kịch bản quy trình giả định nhằm minh họa tình huống sử dụng hoặc trường hợp biên (edge case).
3. **Ranh giới phạm vi (Mục 2.2):** Không thực hiện so sánh chi tiết tính năng/UI giữa Toornament, Challonge, Battlefy (thuộc Phase 2) và không kết luận định lượng về tỷ lệ phổ biến của các điểm nghẽn.

---

## Phần 1: Phân tích hiện trạng quy trình tổ chức giải đấu (As-Is Process Analysis)

### 1.1. Luồng quy trình chuẩn hóa trên nền tảng giải đấu chuyên biệt — `[Documented Workflow]`

Dựa trên tài liệu vận hành của Toornament, Battlefy, Challonge và Brackify Docs (`[EVID-01]`–`[EVID-16]`, `[EVID-22]`), một giải đấu được vận hành khép kín trên nền tảng chuyên biệt trải qua 4 giai đoạn tuần tự với các điểm chốt trạng thái (state gates) rõ ràng:

1. **Giai đoạn 1 – Khởi tạo & Cấu hình giải đấu (`Pre-Event Setup`):**
   - Organizer tạo giải đấu, thiết lập cấu trúc vòng đấu (`Single Elimination`, `Groups`, `Swiss`, `League`), thể thức loạt trận (`Single game`, `Best-of-N`, `Fixed games`), múi giờ chuẩn (`Timezone`) và các trường thông tin định danh (`In-Game ID`, `Discord ID`) (`[EVID-01]`, `[EVID-05]`, `[EVID-09]`, `[EVID-16]`).
   - Giải đấu được giữ ở chế độ riêng tư (`Private`) trong lúc cấu hình và chỉ chuyển sang công khai (`Publish`) kèm liên kết đăng ký khi đã sẵn sàng (`[EVID-01]`, `[EVID-22]`).
2. **Giai đoạn 2 – Tiếp nhận đăng ký & Ổn định danh sách (`Pre-Bracket Freeze`):**
   - Người chơi/đội tuyển gửi đơn đăng ký qua trang công khai hoặc được Organizer nhập trực tiếp (`Display Name` / `Bulk Add`) (`[EVID-01]`, `[EVID-02]`, `[EVID-03]`). Với giải đồng đội, đội trưởng tạo đội, gửi liên kết mời thành viên và chỉ kích hoạt đăng ký hợp lệ khi đạt đủ ngưỡng quân số tối thiểu (`Min Roster Size` / `Auto-Join`) (`[EVID-04]`, `[EVID-06]`).
   - Trước khi sinh nhánh đấu, ban tổ chức thực hiện chuỗi khóa dữ liệu tuần tự: đóng đăng ký → mở điểm danh (`Check-in`) → loại bỏ các trường hợp vắng mặt (`No-show`) → xếp hạt giống (`Seeding`) trên tập danh sách thực tế → tính toán suất miễn đấu (`BYE`) → công bố nhánh đấu (`[EVID-07]`, `[EVID-08]`, `[EVID-22]`).
3. **Giai đoạn 3 – Điều phối trận đấu, Nộp kết quả & Phân xử (`Live Event Execution`):**
   - Hệ thống/Organizer gán lịch thi đấu theo múi giờ giải (`[EVID-09]`). Đến giờ thi đấu, hai bên xác nhận sẵn sàng (`Match Check-in`: nút `I'm Ready` kèm đồng hồ đếm ngược tự động xử thua nếu quá hạn) (`[EVID-10]`).
   - Sau trận đấu, người chơi nộp tỉ số từng ván kèm ảnh chụp bằng chứng (`[EVID-10]`, `[EVID-11]`). Đối thủ xác nhận (`Confirm`) hoặc hệ thống tự động chấp nhận khi hết giờ đếm ngược (`Auto-accept`); nếu đối thủ khiếu nại (`Dispute`), trận đấu chuyển sang trạng thái tạm treo (`Unvalidated`) để Organizer đối chiếu bằng chứng và nhập quyết định cuối cùng (`Definitive Report`) (`[EVID-10]`, `[EVID-13]`).
4. **Giai đoạn 4 – Chốt giải & Lưu trữ (`Post-Event Closure`):**
   - Nhánh đấu tự động cập nhật tiến trình đội thắng qua từng vòng cho đến trận chung kết, công bố thứ hạng chung cuộc (`Placements`) và kết thúc giải (`[EVID-14]`, `[EVID-22]`).

---

### 1.2. Luồng quy trình phối hợp đa công cụ rời rạc trong giải cộng đồng — `[Inferred Multi-tool Workflow]`

Trong thực tế tổ chức giải cộng đồng quy mô nhỏ và vừa, nhiều ban tổ chức không vận hành toàn bộ trên một nền tảng duy nhất mà phối hợp nhiều công cụ độc lập (`[EVID-20]`, `[EVID-21]`, `[EVID-23]`, `[EVID-24]`):

- **Phần được ghi nhận trực tiếp từ nguồn (`[Documented Evidence]`):**
  - Ban tổ chức sử dụng **Discord** làm trung tâm giao tiếp chính (tạo các kênh riêng cho thông báo, check-in, hỗ trợ và liên lạc trận đấu), kết hợp **Challonge hoặc Battlefy** để vẽ nhánh đấu, và **Notion hoặc Google Sheets** để theo dõi kịch bản điều hành (`run-of-show`) (`[EVID-20]`).
  - Ở các giải cộng đồng định kỳ hàng tuần (`weeklies / locals`), người chơi thường xác nhận tham gia sát giờ đấu, khiến ban tổ chức phải nhập tay danh sách và dựng nhánh trực tiếp trên Challonge ngay tại thời điểm tập hợp (`[EVID-24]`).
  - Các giải mobile hoặc giải cộng đồng thường ưu tiên thao tác ngay trong kênh chat quen thuộc (như Discord) để giảm tỷ lệ người chơi bỏ cuộc khi phải chuyển sang giao diện web bên ngoài (`[EVID-21]`).
- **Phần suy luận kết nối quy trình của người phân tích (`[Reasonable Assumption]`):**
  - Khi kết hợp **công cụ thu thập đăng ký** (như Google Forms hoặc tin nhắn đăng ký trên Discord/Zalo) với **công cụ quản lý danh sách** (Google Sheets) và **công cụ tạo nhánh** (Challonge), dữ liệu không tự động đồng bộ giữa các khâu.
  - Organizer phải thực hiện các bước chuyển tiếp thủ công: sao chép danh sách đội/tên in-game từ biểu mẫu sang bảng tính để kiểm tra trùng lặp và quân số → nhập thủ công (`Bulk Add`) sang công cụ chia nhánh → chụp ảnh nhánh đấu hoặc gửi link sang kênh chat → nhận ảnh chụp kết quả trận đấu qua tin nhắn riêng hoặc kênh chat → tự đối chiếu luật game rồi nhập tay tỉ số lên nhánh đấu.

---

### 1.3. Kịch bản biên minh họa quy trình — `[Illustrative Hypothetical Workflow]`

Hai kịch bản giả định dưới đây được xây dựng để kiểm tra logic xử lý ngoại lệ của hệ thống quản lý giải đấu:

- **Kịch bản A – Biến động danh sách sát giờ & Số lượng đội lẻ (5 đội đăng ký):**
  1. Giải đấu mở đăng ký cho 8 đội nhưng đến sát giờ đóng cổng chỉ có 6 đội đăng ký, trong đó 1 đội không thực hiện Check-in đúng hạn.
  2. Organizer loại đội `No-show` trước khi sinh nhánh, danh sách thực tế còn lại **5 đội** (`[EVID-22]`).
  3. Hệ thống tự động áp dụng quy tắc nhánh loại trực tiếp cho $N = 5 \neq 2^k$: cấp **3 suất `BYE`** đi thẳng vào Vòng 2 cho 3 đội hạt giống cao nhất (Seed #1, #2, #3) và chỉ tạo **1 cặp đấu Vòng 1** giữa Seed #4 và Seed #5 để đảm bảo Vòng 2 có đúng $4 = 2^2$ đội (`[EVID-07]`, `[EVID-08]`).
- **Kịch bản B – Tranh chấp kết quả trận đấu có luật đặc thù (Clash of Clans 5v5):**
  1. Hai đội hoàn tất trận đấu Clash of Clans 5v5 với cùng tổng số **14 sao**; Đội A đạt **94.6% phá hủy** (thời gian tấn công trung bình `1m 52s`), Đội B đạt **93.8% phá hủy** (thời gian `1m 45s`).
  2. Đội B nhập nhầm kết quả thắng do nhìn thời gian tấn công nhanh hơn và tải ảnh chụp màn hình lên hệ thống (`[EVID-11]`).
  3. Đội A nhấn `Dispute`, trận đấu chuyển sang trạng thái `Unvalidated` (`[EVID-13]`). Organizer mở đối chiếu ảnh chụp màn hình theo thứ tự ưu tiên của điều lệ Clash of Clans (`[EVID-17]`): xét tổng số sao bằng nhau (14–14) → xét tiếp tổng phần trăm phá hủy (`94.6% > 93.8%`) → nhập `Definitive Report` xác nhận Đội A thắng mà không cần xét đến chỉ số thời gian tấn công.

---

## Phần 2: Phân tích chi tiết 9 miền nghiệp vụ vòng đời giải đấu

### 2.1. `Tournament Creation` (Khởi tạo & cấu hình giải đấu)

- **Cơ chế nghiệp vụ hiện hành (`[Documented Evidence]`):**
  - Giải đấu được khởi tạo với các tham số lõi: tên giải, trò chơi áp dụng, cấu trúc thi đấu (`Single Elimination`, `Groups`, `Swiss`, `League`), thể thức loạt trận (`Single game`, `BO-N`, `Fixed games`), giới hạn số lượng tham gia, thời gian mở/đóng đăng ký, múi giờ chuẩn (`Timezone`) và chế độ hiển thị (`Private` / `Publish`) (`[EVID-01]`, `[EVID-02]`, `[EVID-09]`, `[EVID-16]`).
  - Hỗ trợ phân quyền nhiều quản trị viên (`Administrator`) cùng điều phối một giải đấu (`[EVID-01]`).
- **Điểm nghẽn & Nhu cầu phát sinh:**
  - `[Documented Evidence]`: Organizer mới thường có tâm lý e ngại việc công bố nhầm giải đấu chưa hoàn tất cấu hình hoặc sai lịch trình tới người chơi (`Organizer Launch Anxiety`), đòi hỏi cơ chế lưu nháp (`Draft`) và xem trước (`Preview Mode`) (`[EVID-25]`).
  - `[Reasonable Assumption]`: Nếu hệ thống bắt buộc cấu hình quá nhiều tham số nâng cao ngay từ đầu, các giải cộng đồng quy mô nhỏ sẽ gặp rào cản thời gian thiết lập tương tự phản ánh đối với các nền tảng phức tạp (`[EVID-24]`).

### 2.2. `Participant Registration` (Đăng ký & xét duyệt tham gia)

- **Cơ chế nghiệp vụ hiện hành (`[Documented Evidence]`):**
  - Tồn tại hai mô hình đưa người tham gia vào giải: (1) Người chơi tự đăng ký qua liên kết công khai kèm kiểm tra trường bắt buộc (`Required`) và điều kiện hồ sơ (`Country`, `Birthdate`), sau đó đơn vào trạng thái `Pending` chờ duyệt hoặc tự duyệt (`Auto-accept`); và (2) Organizer nhập trực tiếp danh sách (`Display Name` / `Bulk Add`) hoặc gửi lời mời qua Email/Username (`[EVID-01]`, `[EVID-02]`, `[EVID-03]`, `[EVID-05]`).
  - Hệ thống gửi thông báo tự động khi trạng thái đơn chuyển đổi (`Pending` → `Accepted` / `Refused`) (`[EVID-02]`).
- **Điểm nghẽn & Nhu cầu phát sinh:**
  - `[Documented Evidence]`: Người chơi thường bỏ qua việc đọc/xác nhận điều lệ lúc đăng ký dẫn đến thắc mắc dồn dập trong ngày thi đấu (`[EVID-23]`); đồng thời việc bắt buộc tạo tài khoản nền tảng gây chậm trễ cho các giải cộng đồng quy mô nhỏ (`[EVID-03]`, `[EVID-24]`).
  - `[Reasonable Assumption]`: Cần kiểm soát ràng buộc chống đăng ký trùng lặp trong cùng một giải đấu và xử lý trường hợp nhiều người đăng ký đồng thời vào suất cuối cùng khi giải đặt giới hạn số lượng (`Limit Registrations`).

### 2.3. `Team Management` (Quản lý đội tuyển & đội hình)

- **Cơ chế nghiệp vụ hiện hành (`[Documented Evidence]`):**
  - Quy mô đội tuyển được cấu hình bằng ngưỡng tối thiểu và tối đa (`Min/Max Roster Size`), phần chênh lệch dành cho thành viên dự bị (`Stand-Ins / Substitutes`) hoặc huấn luyện viên (`Coach`) (`[EVID-04]`).
  - Dữ liệu định danh tách thành hai cấp: thông tin cấp đội (`Team`) và thông tin từng thành viên (`Player`, như `In-Game ID`, `Discord ID`) (`[EVID-05]`).
  - Quy trình lập đội từ phía người chơi gồm: tạo đội → chia sẻ liên kết mời (`Invite Link`) → kích hoạt tham gia giải khi đủ quân số tối thiểu (`Auto-Join`) → luân chuyển `Starters/Substitutes` trong tập `Active Roster` giữa các trận và khóa thay đổi danh sách khi giải bắt đầu (`[EVID-06]`).
- **Điểm nghẽn & Nhu cầu phát sinh:**
  - `[Documented Evidence]`: Khi giải đã bắt đầu, việc khóa cứng thông tin đăng ký khiến người chơi muốn sửa `In-Game Name` hoặc nhân sự phải rời giải (`Unjoin`) đăng ký lại hoặc nhờ Organizer sửa tay từng trường hợp (`[EVID-06]`).
  - `[Reasonable Assumption]`: Nếu một giải đấu cho phép cả cá nhân lẫn đội tuyển hoặc đổi quy mô đội hình giữa chừng, cấu trúc dữ liệu tham gia giải (`Tournament Entry`) cần thống nhất một thực thể đại diện tham gia nhánh đấu để tránh làm gãy thuật toán chia nhánh.

### 2.4. `Bracket Generation` (Tạo nhánh đấu, seeding & xử lý BYE)

- **Cơ chế nghiệp vụ hiện hành (`[Documented Evidence]`):**
  - Với nhánh loại trực tiếp (`Single Elimination`), khi tổng số đội $N$ không phải lũy thừa của 2 ($N \neq 2^k$), hệ thống bắt buộc tạo các suất miễn đấu (`BYE`) ở Vòng 1 và ưu tiên cấp cho nhóm hạt giống cao nhất (`higher seeds first`), để nhóm hạt giống thấp đấu vòng sơ loại và đưa nhánh về cấu trúc chuẩn $2^n$ từ Vòng 2 (`[EVID-07]`, `[EVID-08]`).
  - Nhánh đấu chỉ được sinh và công bố sau khi đã đóng đăng ký, hoàn tất điểm danh (`Check-in`) và loại bỏ toàn bộ trường hợp vắng mặt (`No-show`) (`[EVID-22]`).
- **Điểm nghẽn & Nhu cầu phát sinh:**
  - `[Documented Evidence]`: Công bố nhánh đấu khi danh sách người chơi chưa ổn định gây sai lệch hạt giống và suất `BYE`, buộc ban tổ chức phải chỉnh sửa thủ công hoặc tạo lại nhánh (`[EVID-22]`, `[EVID-24]`).
  - `[Reasonable Assumption]`: Khi một đội thắng ở Vòng 1, hệ thống phải tự động ánh xạ đội đó vào đúng nhánh trên/dưới (`Slot A` hoặc `Slot B`) của trận tương ứng ở Vòng 2 và ngăn chặn việc sinh lại nhánh nếu giải đã có trận đấu hoàn tất.

### 2.5. `Match Scheduling` (Lập lịch & quản lý thời hạn trận đấu)

- **Cơ chế nghiệp vụ hiện hành (`[Documented Evidence]`):**
  - Lịch thi đấu của giải được tổng hợp từ thời gian gán cho từng trận (`Scheduled Date`), hỗ trợ thiết lập đơn lẻ hoặc gán hàng loạt theo vòng đấu (`Round`) dựa trên múi giờ chuẩn của giải (`Tournament Timezone`) (`[EVID-09]`).
  - Kết hợp cơ chế điểm danh từng trận (`Match Check-in`: nút `I'm Ready` kèm đồng hồ đếm ngược trước giờ đấu) để tự động xử thua bên vắng mặt (`[EVID-10]`).
- **Điểm nghẽn & Nhu cầu phát sinh:**
  - `[Documented Evidence]`: Việc đăng lịch thi đấu dưới dạng tin nhắn chat trên Discord khiến thông tin dễ bị trôi, làm tăng tỷ lệ quên giờ đấu (`No-show`) nếu thiếu nhắc lịch và khung thời gian chờ ngắn hạn rõ ràng (`[EVID-23]`).
  - `[Reasonable Assumption]`: Lịch thi đấu cần hiển thị tập trung theo từng trận/vòng trên trang giải đấu công khai và đồng bộ múi giờ rõ ràng để người chơi không phải dò lại lịch sử tin nhắn.

### 2.6. `Result Submission` (Nộp kết quả & cung cấp bằng chứng)

- **Cơ chế nghiệp vụ hiện hành (`[Documented Evidence]`):**
  - Dữ liệu nộp kết quả gồm hai thành phần gắn liền nhau: dữ liệu tỉ số (nhập theo từng ván `Game-level` hoặc tổng trận `Match-level`) và tệp ảnh chụp bằng chứng đính kèm kèm mô tả giải thích (`Evidence Attachment + Description`) (`[EVID-10]`, `[EVID-11]`, `[EVID-12]`).
  - Hệ thống kiểm tra tính hợp lệ của tỉ số theo thể thức loạt trận đã cấu hình (ví dụ: trận `BO3` chỉ chấp nhận `2-0` hoặc `2-1`, từ chối `3-0`) (`[EVID-12]`).
- **Điểm nghẽn & Nhu cầu phát sinh:**
  - `[Documented Evidence]`: Ở một số nền tảng, biểu mẫu nhập điểm và nơi gửi ảnh bằng chứng tách rời nhau (người chơi phải gửi ảnh qua Match Chat khi có tranh chấp), gây bất tiện khi trọng tài cần đối chiếu nhanh (`[EVID-10]`).
  - `[Reasonable Assumption]`: Việc cho phép đính kèm ảnh bằng chứng trực tiếp trong luồng nộp kết quả và chặn gửi trùng lặp khi một kết quả đang chờ duyệt sẽ giảm đáng kể sai sót dữ liệu.

### 2.7. `Result Verification` (Kiểm tra & xác nhận kết quả)

- **Cơ chế nghiệp vụ hiện hành (`[Documented Evidence]`):**
  - Tồn tại 3 cơ chế xác nhận hợp lệ: (1) **Xác nhận chéo từ đối thủ** (`Confirm` trên Match Page); (2) **Tự động xác nhận khi hết thời gian chờ** (`Auto-accept on timeout`) nếu đối thủ không phản hồi; và (3) **Organizer/Trọng tài trực tiếp kiểm tra bằng chứng và xác nhận** (`[EVID-10]`, `[EVID-12]`, `[EVID-18]`).
  - Ngay khi kết quả được xác nhận chính thức, hệ thống tự động đẩy đội thắng vào vòng tiếp theo trên nhánh đấu (`[EVID-10]`, `[EVID-14]`).
- **Điểm nghẽn & Nhu cầu phát sinh:**
  - `[Documented Evidence]`: Thiếu cơ chế lưu nhật ký lịch sử chỉnh sửa (`Audit Log`) khi Organizer đặt lại (`Reset`) hoặc thay đổi tỉ số trận đấu (`[EVID-12]`, `[EVID-13]`).
  - `[Reasonable Assumption]`: Cần phân quyền chặt chẽ để chỉ thành viên hợp lệ của hai đội tham gia trận đấu mới được nộp/xác nhận kết quả, và khóa không cho sửa đổi tỉ số một trận đã chốt trừ khi thực hiện quy trình can thiệp có lưu vết của Organizer.

### 2.8. `Dispute Resolution` (Xử lý tranh chấp, khiếu nại & vi phạm)

- **Cơ chế nghiệp vụ hiện hành (`[Documented Evidence]`):**
  - **Tranh chấp tỉ số:** Khi một bên nộp kết quả sai hoặc gian lận, đối thủ nhấn `Dispute` và gửi tỉ số của mình; trận đấu lập tức chuyển sang trạng thái tạm treo (`Unvalidated`), gửi thông báo tới Organizer để đối chiếu cả hai báo cáo/bằng chứng và nhập kết quả quyết định cuối cùng (`Definitive Report`) (`[EVID-13]`).
  - **Xử lý bỏ cuộc / vắng mặt (`Forfeit / Walkover`):** Phân tách thành 2 mức độ: xử thua một trận đơn lẻ (khi quá hạn `Match Check-in` ở `[EVID-10]` hoặc bị xử thua ván/loạt trận theo điều lệ ở `[EVID-18]`), và xử thua toàn giải bằng cách loại khỏi danh sách tham gia (`Remove` → gạch tên trên nhánh đấu và đẩy đối thủ đi tiếp ở `[EVID-14]`).
- **Điểm nghẽn & Nhu cầu phát sinh:**
  - `[Documented Evidence]`: Trong ngày thi đấu, ban tổ chức chịu áp lực phải phản hồi tranh chấp trong khung thời gian ngắn (ví dụ 5 phút) để tránh làm chậm tiến độ toàn bộ các vòng sau (`[EVID-20]`, `[EVID-23]`).
  - `[Reasonable Assumption]`: Khi giải quyết tranh chấp trên một nhánh đấu đã sinh, hệ thống phải ngăn chặn hoặc cảnh báo nếu trận ở vòng kế tiếp của nhánh đó đã bắt đầu thi đấu, tránh làm hỏng tính toàn vẹn dữ liệu nhánh.

### 2.9. `Tournament Updates` (Cập nhật tiến độ & thông báo thông tin giải)

- **Cơ chế nghiệp vụ hiện hành (`[Documented Evidence]`):**
  - Cập nhật trạng thái diễn ra theo 2 kênh: (1) **Trang công khai & Widget nhúng** hiển thị nhánh đấu và kết quả cho người chơi lẫn khán giả (`Spectator`) (`[EVID-01]`); và (2) **Thông báo chủ động của Organizer** (`Tournament Announcements`) gửi qua thông báo nội bộ, email hoặc liên kết chia sẻ để phổ biến luật, đổi lịch, nhắc giờ đấu (`[EVID-15]`).
- **Điểm nghẽn & Nhu cầu phát sinh:**
  - `[Documented Evidence]`: Một số nền tảng thiếu cơ chế tự động phát thông báo thời gian thực khi tỉ số trận đấu hoặc nhánh đấu thay đổi, khiến người chơi và khán giả phải tải lại trang hoặc hỏi lại ban tổ chức trên kênh chat (`[EVID-15]`, `[EVID-23]`).
  - `[Reasonable Assumption]`: Việc đồng bộ cập nhật nhánh đấu và kết quả trận đấu theo thời gian thực (ví dụ qua WebSocket) giúp Spectator và các đội chờ ở vòng sau nắm bắt tiến độ tức thì mà không cần Organizer nhắn thông báo thủ công sau mỗi trận.

---

## Phần 3: Phân tích đặc thù đa trò chơi (Generic vs. Game-specific Rulesets)

Dữ liệu từ Nhóm B (`[EVID-16]`–`[EVID-19]`) chứng minh rằng một nền tảng quản lý giải đấu đa trò chơi không thể dùng chung một công thức tính điểm cứng nhắc cho mọi tựa game, mà cần tách biệt hai tầng quy tắc:

### 3.1. Tầng quy tắc phổ quát (`Generic Ruleset`) — `[Documented Evidence]`

Áp dụng cho các trò chơi có cơ chế phân định thắng/thua/hòa chuẩn mực (`[EVID-16]`):

- **Cấu hình phân cấp kế thừa:** Cho phép thiết lập thể thức ở cấp giải đấu (`Tournament`) và kế thừa xuống từng giai đoạn (`Stage`), vòng đấu (`Round`) hoặc trận lẻ (`Match`).
- **Các thể thức trận phổ quát:** `Single game` (1 ván quyết định), `Best-of (BO-N)` (thắng quá nửa số $N$ ván, hỗ trợ kết thúc sớm khi đã phân định thắng thua), `Home and away` (2 lượt tính tổng điểm) và `Fixed games` (đấu đủ số ván cố định).
- **Chế độ tính kết quả:** `Score-based` (hệ thống tự so sánh điểm từng ván để xác định thắng/thua) hoặc `Result-based` (người dùng/trọng tài nhập trực tiếp bên thắng từng ván).

### 3.2. Tầng quy tắc đặc thù trò chơi (`Game-specific / Custom Rulesets`) — `[Documented Evidence]`

| Tiêu chí nghiệp vụ                  | Clash of Clans (`[EVID-17]`)                                                                                                                          | Liên Quân Mobile / Arena of Valor (`[EVID-18]`, `[EVID-19]`)                                                                                                                                               |
| :---------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Ngữ cảnh điều lệ tham chiếu**     | Clash of Clans World Championship 2024 Official Rulebook (Supercell, 01/04/2024) – Thể thức 5v5 Clan War (Town Hall 16).                              | Đấu Trường Danh Vọng Series B (04/07/2023) & Tứ Phương Đại Chiến (15/09/2026) – Garena Việt Nam.                                                                                                           |
| **Đơn vị & Quy mô đội hình**        | Đội 5 thành viên; mỗi người chơi chỉ thực hiện **1 lượt tấn công** (tổng 5 lượt/đội; 15 phút chuẩn bị + 60 phút chiến đấu).                           | Đội tối thiểu 5 thành viên chính thức; được thay tối đa **3 dự bị** trong loạt `BO3/BO5/BO7` tại các mốc ván quy định; người đã thay ra không được quay lại trận đó.                                       |
| **Thể thức loạt trận & Cấm-chọn**   | Thi đấu đối kháng Clan War (Friendly War) theo từng cặp trận.                                                                                         | `BO3`, `BO5`, `BO7` áp dụng **Global Ban-Pick** (mỗi đội không được chọn lại tướng chính đội đó đã dùng ở các ván trước; riêng ván 7 của `BO7` dùng **Chọn Ẩn**); luân phiên đổi bên Xanh/Đỏ qua từng ván. |
| **Cấu trúc chỉ số kết quả**         | Bộ 3 chỉ số bắt buộc: **Tổng số Sao** (tối đa 15), **Tổng % phá hủy**, và **Thời gian tấn công trung bình**.                                          | Tỉ số loạt trận (`Series Score`, vd `2-1`, `3-2`) tổng hợp từ kết quả thắng/thua từng ván lẻ (`Game 1..N`).                                                                                                |
| **Quy tắc phân định hòa & Xử thua** | So sánh tuần tự 3 cấp: **Sao → % phá hủy → Thời gian tấn công trung bình**. Nếu hòa tuyệt đối cả 3 chỉ số, đấu trận **1v1 Sudden Death Tie-breaker**. | Khi xử thua loạt trận, ghi nhận tỉ số tối thiểu để thắng loạt (`2-0` cho BO3, `3-0` cho BO5, `4-0` cho BO7). Có quy định xử thắng kỹ thuật sau phút thứ 3 dựa trên chênh lệch vàng/trụ.                    |
| **Khoảng trống chưa phủ của nguồn** | Chưa bao quát các biến thể giải cộng đồng quy mô khác (1v1, 3v3, 10v10/15v15 với 2 lượt tấn công/người).                                              | Giải cộng đồng trực tuyến yêu cầu thêm giám sát qua video call (`[EVID-19]`); chưa có API tự động lấy lịch sử cấm-chọn từ client game.                                                                     |

- **Hệ quả thiết kế nghiệp vụ (`[Reasonable Assumption]`):**
  - Core Tournament Engine không được gán cứng kiểu dữ liệu tỉ số đơn (`int scoreA, int scoreB`) để tự quyết định người thắng. Thay vào đó, mỗi trận đấu cần lưu kết quả thô đặc thù của trò chơi (`Game-specific Result Payload`) và ủy quyền việc xác định người thắng (`Winner Resolution`) cho bộ quy tắc gắn với phiên bản điều lệ của giải đấu đó.

---

## Phần 4: Tổng hợp vấn đề cốt lõi & Ma trận phân loại bằng chứng

### 4.1. Tổng hợp các điểm nghẽn vận hành có bằng chứng (`[Documented Evidence]`)

1. **Phân mảnh công cụ & Thao tác đồng bộ thủ công (`[EVID-20]`, `[EVID-21]`, `[EVID-24]`):** Ban tổ chức giải cộng đồng thường phải vận hành song song công cụ tạo nhánh (Challonge/Battlefy), kênh giao tiếp (Discord) và bảng tính (Google Sheets/Notion), dẫn đến việc phải nhập tay danh sách sát giờ và tự cập nhật dữ liệu chéo giữa các công cụ.
2. **Rủi ro sai lệch nhánh đấu do biến động danh sách trước giờ thi đấu (`[EVID-22]`, `[EVID-24]`):** Việc chốt danh sách đăng ký, kiểm tra `No-show` qua Check-in, xếp hạt giống và tính suất `BYE` có mối ràng buộc chặt chẽ; nếu công bố nhánh khi danh sách chưa ổn định sẽ gây sai lệch toàn bộ nhánh đấu.
3. **Độ trễ truyền thông & Vắng mặt giờ thi đấu (`[EVID-15]`, `[EVID-23]`):** Lịch thi đấu đăng trên kênh chat dễ bị trôi tin nhắn; thiếu nhắc lịch và cơ chế xác nhận sẵn sàng (`Match Check-in`) làm tăng tỷ lệ quên giờ đấu và khiến Organizer phải trả lời lặp lại các câu hỏi về lịch/luật trong ngày thi đấu.
4. **Áp lực xác nhận kết quả, phân xử tranh chấp & thiếu lưu vết (`[EVID-10]`, `[EVID-12]`, `[EVID-13]`, `[EVID-14]`, `[EVID-20]`):** Khi xảy ra mâu thuẫn tỉ số hoặc bỏ cuộc giữa giải, Organizer phải kiểm tra bằng chứng và phân xử trong thời gian gấp (chu kỳ 5–10 phút), trong khi một số công cụ hiện tại thiếu nhật ký lịch sử chỉnh sửa kết quả (`Audit Log`) hoặc chỉ hỗ trợ xử thua toàn giải thay vì từng trận lẻ.
5. **Thiếu cấu trúc hỗ trợ luật thi đấu đặc thù của từng tựa game (`[EVID-16]`, `[EVID-17]`, `[EVID-18]`):** Các công cụ chia nhánh phổ thông chỉ quản lý tỉ số nguyên cơ bản, không kiểm tra hợp lệ và tự động phân định thắng thua theo bộ chỉ số đa tầng của Clash of Clans (`Sao + % phá hủy + Thời gian`) hay ràng buộc đội hình/tỉ số loạt trận của Liên Quân Mobile.

### 4.2. Tổng hợp các rào cản áp dụng & giả thuyết chưa kiểm chứng

- **Rào cản áp dụng từ tài liệu (`[Documented Evidence]`):**
  - _Rào cản tạo tài khoản & nhập liệu ban đầu:_ Bắt buộc người chơi tạo tài khoản và điền nhiều trường thông tin gây độ trễ ở các giải phong trào nhanh (`[EVID-03]`, `[EVID-05]`).
  - _Thói quen sinh hoạt cố định trên kênh giao tiếp sẵn có:_ Người chơi giải định kỳ/mobile quen thao tác trực tiếp trên kênh chat cộng đồng, ngại chuyển sang nền tảng web độc lập (`[EVID-21]`, `[EVID-24]`).
  - _Sử dụng gián đoạn theo sự kiện (`Episodic Usage`) & Tâm lý lo sai sót (`Launch Anxiety`):_ Người dùng chỉ truy cập theo từng đợt giải đấu dưới áp lực hạn chót, nên sẽ rời bỏ nếu giao diện phức tạp theo đa vai trò hoặc thiếu chế độ nháp/xem trước cho Organizer (`[EVID-25]`).
- **Các giả thuyết cần tiếp tục kiểm chứng (`[Unverified Hypothesis]`):**
  - Mức độ sẵn sàng đăng ký tài khoản trên nền tảng độc lập của người chơi Clash of Clans và Liên Quân Mobile tại Việt Nam (nhóm cộng đồng thường sinh hoạt qua Zalo/Facebook Group thay vì Discord).
  - Ngưỡng phức tạp cấu hình tối đa mà một Organizer phong trào chấp nhận khi thiết lập giải đấu lần đầu.
  - Nhu cầu thực tế đối với tính năng quản lý lệ phí/quỹ giải thưởng tích hợp trong các giải cộng đồng quy mô nhỏ.

---

## Bàn giao sang `04-problem-statement-and-personas.md`

Toàn bộ kết quả phân tích ở tài liệu này làm cơ sở trực tiếp để xây dựng deliverable cuối cùng của Phase 1 (`04-problem-statement-and-personas.md`):

- **Problem Statement:** Tập trung vào 5 nhóm vấn đề đã có nhãn `[Documented Evidence]` ở Mục 4.1 (không đưa các giả thuyết chưa kiểm chứng thành khẳng định thực tế).
- **Proto-personas:** Xây dựng chân dung giả định có gắn nhãn cảnh báo minh bạch cho 4 nhóm vai trò (`Tournament Organizer`, `Team Captain / Player`, `Spectator`, `System Administrator`) phản ánh đúng các điểm nghẽn và rào cản áp dụng đã ghi nhận.
- **Solution Hypothesis:** Đề xuất hướng giải quyết của ArenaHub gắn liền với các rủi ro và rào cản tiếp nhận ở Mục 4.2.
