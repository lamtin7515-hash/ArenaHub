# Phase 1 – Problem Discovery: Problem Statement, Proto-personas & Solution Hypothesis

- **Mã tài liệu:** `AH-DISC-004`
- **Tài liệu tham chiếu:** `01-research-plan.md` (`AH-DISC-001`), `02-secondary-research.md` (`AH-DISC-002`), `03-problem-analysis.md` (`AH-DISC-003`)
- **Trạng thái:** Completed
- **Cập nhật lần cuối:** 07/12/2026

---

## 1. Tuyên bố vấn đề (Problem Statement)

### 1.1. Tuyên bố vấn đề cốt lõi

Trong quá trình tổ chức các giải đấu game cộng đồng quy mô nhỏ và vừa, **Người tổ chức giải đấu (Tournament Organizer)** và **Người tham gia (Player / Team)** thường phải vận hành quy trình trên nhiều công cụ rời rạc (kênh nhắn tin cộng đồng, biểu mẫu/bảng tính và công cụ vẽ nhánh độc lập) hoặc sử dụng các nền tảng quản lý giải đấu chưa hỗ trợ cấu trúc luật thi đấu đặc thù của từng trò chơi (`[Documented Evidence]`: `[EVID-20]`, `[EVID-21]`, `[EVID-24]`).

Sự phân mảnh này tạo ra **5 điểm nghẽn vận hành trực tiếp**:

1. Tốn công nhập liệu và đồng bộ dữ liệu thủ công giữa các công cụ rời rạc (`[Documented Evidence]`: `[EVID-20]`, `[EVID-24]`).
2. Rủi ro sai lệch nhánh đấu và phân bổ suất miễn đấu (`BYE`) khi danh sách tham gia biến động sát giờ mà thiếu cơ chế khóa trạng thái trước khi chia nhánh (`[Documented Evidence]`: `[EVID-07]`, `[EVID-08]`, `[EVID-22]`).
3. Thất lạc thông tin lịch thi đấu và quy định giải đấu trên kênh chat, làm tăng tình trạng vắng mặt (`No-show`) và áp lực giải đáp lặp lại trong ngày thi đấu (`[Documented Evidence]`: `[EVID-15]`, `[EVID-23]`).
4. Áp lực kiểm tra bằng chứng, xác nhận tỉ số và phân xử tranh chấp trong thời gian ngắn nhưng thiếu cơ chế lưu vết chỉnh sửa kết quả (`Audit Log`) hoặc xử thua linh hoạt từng trận (`[Documented Evidence]`: `[EVID-12]`, `[EVID-13]`, `[EVID-14]`, `[EVID-20]`).
5. Thiếu công cụ hỗ trợ kiểm tra hợp lệ và phân định thắng thua tự động theo các chỉ số đặc thù của từng tựa game như **Clash of Clans** (sao, phần trăm phá hủy, thời gian tấn công trung bình) hay **Liên Quân Mobile** (loạt trận `BO3/BO5/BO7`, giới hạn dự bị, cấm-chọn quốc tế) (`[Documented Evidence]`: `[EVID-16]`, `[EVID-17]`, `[EVID-18]`, `[EVID-19]`).

### 1.2. Ranh giới khẳng định & Giới hạn bằng chứng

- **Phạm vi khẳng định:** Các vấn đề nêu trên được tổng hợp từ tài liệu hướng dẫn chính thức của các nền tảng giải đấu, điều lệ thi đấu của nhà phát hành game, cẩm nang tổ chức giải đấu và thảo luận công khai từ cộng đồng (`[EVID-01]` → `[EVID-25]`).
- **Nội dung không khẳng định (`[Unverified Hypothesis]`):** Tài liệu này **không** đưa ra kết luận định lượng về tỷ lệ phần trăm các giải đấu gặp sự cố trên thị trường, và **không** mặc định mức độ nghiêm trọng của từng vấn đề đối với cộng đồng game thủ tại Việt Nam khi chưa có dữ liệu đo lường thực tế.

---

## 2. Chân dung người dùng giả định (Proto-personas)

> **LƯU Ý QUAN TRỌNG VỀ PHƯƠNG PHÁP LUẬN (Theo Mục 5.3 – `01-research-plan.md`):**
> Toàn bộ 4 chân dung dưới đây là **Proto-personas (chân dung người dùng giả định)** được tổng hợp từ dữ liệu nghiên cứu thứ cấp (`[EVID-01]` → `[EVID-25]`) và phân tích nghiệp vụ trong `03-problem-analysis.md`. Các chân dung này **không** phải là kết quả của hoạt động phỏng vấn người dùng hay khảo sát định lượng thực tế, và được dùng làm cơ sở định hướng trải nghiệm cho các giai đoạn thiết kế tiếp theo.

### 2.1. Proto-persona 1: Tournament Organizer (Người tổ chức giải đấu cộng đồng)

- **Hồ sơ giả định:** Minh (22 tuổi) – Quản trị viên cộng đồng game / Trưởng câu lạc bộ esports sinh viên, thường tổ chức các giải đấu online quy mô 8–32 đội cho Clash of Clans hoặc Liên Quân Mobile.
- **Mục tiêu nghiệp vụ:**
  - Thiết lập nhanh một giải đấu với đầy đủ thông tin thể thức, thời gian và điều lệ rõ ràng (`[Documented Evidence]`: `[EVID-01]`, `[EVID-22]`).
  - Chốt danh sách đội hợp lệ, loại bỏ các đội vắng mặt (`No-show`) trước giờ đấu và tạo nhánh đấu chính xác (`[Documented Evidence]`: `[EVID-07]`, `[EVID-08]`, `[EVID-22]`).
  - Theo dõi tiến độ toàn bộ các trận đấu đang diễn ra, duyệt kết quả có bằng chứng và xử lý tranh chấp nhanh để không làm trễ các vòng sau (`[Documented Evidence]`: `[EVID-12]`, `[EVID-13]`, `[EVID-20]`).
- **Điểm nghẽn & Khó khăn hiện tại:**
  - Phải mở song song nhiều công cụ (kênh chat, biểu mẫu, bảng tính, trang vẽ nhánh) và nhập tay lại danh sách đội khi có biến động sát giờ (`[Documented Evidence]`: `[EVID-20]`, `[EVID-24]`).
  - Liên tục nhận tin nhắn hỏi lại giờ đấu và luật thi đấu do thông báo trên kênh chat bị trôi (`[Documented Evidence]`: `[EVID-23]`).
  - Lo ngại công bố nhầm giải đấu chưa hoàn chỉnh thông tin hoặc cấu hình sai nhánh đấu (`[Documented Evidence]`: `[EVID-25]`).
  - Phải tự tính toán thủ công các chỉ số phụ của Clash of Clans (tổng sao, % phá hủy, thời gian tấn công trung bình) khi hai đội hòa sao (`[Documented Evidence]`: `[EVID-17]`; `[Reasonable Assumption]`).
- **Rào cản tiếp nhận công cụ mới:**
  - Ngại sử dụng các hệ thống có quá nhiều bước cấu hình phức tạp khi cần dựng giải cộng đồng nhanh (`[Documented Evidence]`: `[EVID-24]`, `[EVID-25]`).

### 2.2. Proto-persona 2: Team Captain & Player (Đội trưởng & Tuyển thủ tham gia)

- **Hồ sơ giả định:** Hoàng (20 tuổi) – Đội trưởng một đội tuyển bán chuyên/phong trào Liên Quân Mobile (5 thành viên chính thức + 1–2 dự bị) hoặc thành viên Clan tham gia giải 5v5 Clash of Clans.
- **Mục tiêu nghiệp vụ:**
  - Tìm kiếm giải đấu phù hợp, tạo đội, mời đồng đội tham gia nhanh và theo dõi trạng thái duyệt đơn (`[Documented Evidence]`: `[EVID-02]`, `[EVID-06]`).
  - Nắm rõ lịch thi đấu theo múi giờ chính xác, đối thủ sắp gặp và quy định đội hình/thay người của từng vòng (`[Documented Evidence]`: `[EVID-09]`, `[EVID-18]`).
  - Nộp kết quả trận đấu kèm ảnh chụp màn hình bằng chứng và được cập nhật tiến trình đi tiếp ngay sau khi thắng (`[Documented Evidence]`: `[EVID-10]`, `[EVID-11]`).
- **Điểm nghẽn & Khó khăn hiện tại:**
  - Phải lục tìm lịch thi đấu và cặp đấu trong hàng trăm tin nhắn trên nhóm chat (`[Documented Evidence]`: `[EVID-23]`).
  - Gặp bất tiện khi cần cập nhật `In-Game Name` hoặc nhân sự đội hình nếu hệ thống khóa cứng thông tin ngay khi giải bắt đầu (`[Documented Evidence]`: `[EVID-06]`).
  - Khi đối thủ báo cáo sai tỉ số hoặc không xác nhận kết quả, phải gửi ảnh bằng chứng qua chat riêng và chờ trọng tài phản hồi thủ công (`[Documented Evidence]`: `[EVID-10]`, `[EVID-13]`).
- **Rào cản tiếp nhận công cụ mới:**
  - Ngại tạo tài khoản mới hoặc điền biểu mẫu đăng ký quá dài cho một giải đấu phong trào ngắn ngày nếu cộng đồng đã quen sinh hoạt trên ứng dụng nhắn tin sẵn có (`[Documented Evidence]`: `[EVID-03]`, `[EVID-21]`, `[EVID-25]`).

### 2.3. Proto-persona 3: Spectator (Khán giả & Người theo dõi giải đấu)

- **Hồ sơ giả định:** Lan (21 tuổi) – Thành viên trong cộng đồng game / bạn bè cổ vũ các đội tuyển tham gia giải đấu.
- **Mục tiêu nghiệp vụ:**
  - Xem thông tin tổng quan giải đấu, theo dõi sơ đồ nhánh đấu (`Bracket`), lịch thi đấu và kết quả các trận đang diễn ra một cách trực quan (`[Reasonable Assumption]`).
- **Điểm nghẽn & Khó khăn hiện tại:**
  - Phải hỏi người chơi hoặc chờ ban tổ chức chụp ảnh nhánh đấu gửi lên nhóm chat mới biết đội mình cổ vũ đã thắng hay thua (`[Documented Evidence]`: `[EVID-15]`, `[EVID-23]`; `[Reasonable Assumption]`).
  - Trang xem nhánh đấu tĩnh thiếu cập nhật tức thì khi có trận đấu vừa kết thúc (`[Documented Evidence]`: `[EVID-15]`; `[Reasonable Assumption]`).

### 2.4. Proto-persona 4: System Administrator (Quản trị viên nền tảng)

- **Hồ sơ giả định:** Quản trị viên hệ thống ArenaHub (Vai trò vận hành nội bộ nền tảng).
- **Mục tiêu nghiệp vụ:**
  - Quản lý danh mục trò chơi được hỗ trợ trên nền tảng, cấu hình và kích hoạt các phiên bản bộ quy tắc (`Generic Ruleset` và `Custom Ruleset` cho Clash of Clans, Liên Quân Mobile) (`[Reasonable Assumption]`).
  - Giám sát hoạt động chung của nền tảng, quản lý tài khoản người dùng và xử lý các vi phạm cấp hệ thống (`[Reasonable Assumption]`).

---

## 3. Giả thuyết giải pháp & Đánh giá rào cản tiếp nhận

### 3.1. Giả thuyết giải pháp đề xuất (Solution Hypothesis)

Nếu **ArenaHub** cung cấp một nền tảng quản lý giải đấu cộng đồng tập trung kết hợp kiến trúc tách biệt luật trò chơi (`Generic Ruleset` và `Game-specific Ruleset`), hệ thống có thể giải quyết trực tiếp 5 nhóm vấn đề đã xác định ở Mục 1:

1. **Hợp nhất vòng đời giải đấu trên một nguồn dữ liệu duy nhất (`Single Source of Truth`):** Tích hợp xuyên suốt từ khâu khởi tạo giải (có chế độ lưu nháp `Draft`), đăng ký cá nhân/đội tuyển, check-in, chia nhánh đến quản lý trận đấu để loại bỏ thao tác sao chép dữ liệu thủ công giữa biểu mẫu, bảng tính và công cụ vẽ nhánh (`[Reasonable Assumption]`).
2. **Kiểm soát chặt chẽ trạng thái trước khi chia nhánh (`Pre-Bracket State Gate`):** Ràng buộc quy trình đóng đăng ký → hoàn tất check-in → loại bỏ `No-show` → khóa tập danh sách hợp lệ trước khi thuật toán tự động xếp hạt giống (`Seeding`), phân bổ suất `BYE` cho nhánh $N \neq 2^k$ và công bố nhánh đấu (`[Documented Evidence]`: `[EVID-07]`, `[EVID-08]`, `[EVID-22]`).
3. **Minh bạch hóa quy trình nộp kết quả, xác nhận chéo & phân xử có lưu vết:** Kết hợp biểu mẫu nộp tỉ số gắn liền tệp ảnh bằng chứng (`Evidence Attachment`), cơ chế xác nhận chéo có giới hạn thời gian (`Confirm / Dispute / Auto-accept`), trạng thái tạm treo `Unvalidated` khi có khiếu nại và lưu nhật ký mọi thao tác can thiệp (`Definitive Report`, `Forfeit`, `Reset`) của Organizer (`[Documented Evidence]`: `[EVID-10]`, `[EVID-11]`, `[EVID-12]`, `[EVID-13]`).
4. **Kiến trúc luật thi đấu mở rộng (`Configurable Ruleset Engine`):** Tách rời Core Tournament Engine khỏi luật từng trò chơi; hỗ trợ `Generic Ruleset` (`Single game`, `BO-N`) cho các game phổ thông và `Custom Ruleset` gắn với phiên bản điều lệ cụ thể cho **Clash of Clans** (tự động kiểm tra và phân định hòa theo Sao → % phá hủy → Thời gian tấn công trung bình) và **Liên Quân Mobile** (quản lý đội hình chính/dự bị và tỉ số loạt trận `BO3/BO5/BO7`) (`[Documented Evidence]`: `[EVID-16]`, `[EVID-17]`, `[EVID-18]`).
5. **Cập nhật nhánh đấu & trạng thái trận đấu theo thời gian thực:** Đồng bộ tức thì kết quả trận đấu, tiến trình đi tiếp trên nhánh đấu và thông báo giải đấu tới người tham gia và khán giả (`Spectator`), giảm phụ thuộc vào việc nhắn tin thủ công trên kênh chat (`[Reasonable Assumption]`).

_(Lưu ý phạm vi: Danh sách tính năng chính thức cho phiên bản MVP sẽ được cân đối và chốt tại Phase 3 – Requirement Analysis sau khi hoàn thành đối chiếu sản phẩm tham khảo ở Phase 2)._

### 3.2. Đánh giá khách quan các rào cản tiếp nhận & Đánh đổi (Theo Nguyên tắc #6)

Theo nguyên tắc đánh giá khách quan giới hạn của ý tưởng trong `01-research-plan.md`, ArenaHub phải đối mặt với 4 rào cản áp dụng thực tế sau:

- **Rào cản thói quen sử dụng kênh giao tiếp sẵn có (`[Documented Evidence]`: `[EVID-21]`, `[EVID-24]`):** Các cộng đồng game thường đã có sẵn máy chủ Discord hoặc nhóm Zalo/Facebook hoạt động ổn định. Nếu buộc người dùng rời bỏ hoàn toàn kênh giao tiếp quen thuộc mà không có liên kết chia sẻ nhanh hoặc trải nghiệm đơn giản, tỷ lệ tham gia có thể bị ảnh hưởng.
- **Ma sát tạo tài khoản & nhập liệu ban đầu (`[Documented Evidence]`: `[EVID-03]`, `[EVID-05]`, `[EVID-25]`):** Yêu cầu mọi thành viên trong đội phải đăng ký tài khoản và khai báo nhiều thông tin ngay từ đầu có thể gây chậm trễ cho các giải cộng đồng quy mô nhỏ hoặc giải tổ chức nhanh trong ngày.
- **Tính chất sử dụng gián đoạn theo sự kiện (`Episodic Usage`) (`[Documented Evidence]`: `[EVID-25]`):** Người dùng chỉ truy cập nền tảng theo từng đợt giải đấu dưới áp lực hạn chót; nếu giao diện không phân tách rõ luồng thao tác theo từng vai trò (Organizer vs. Player vs. Spectator), người dùng dễ gặp lúng túng khi quay lại sử dụng.
- **Đánh đổi giữa tính linh hoạt và tính chuẩn hóa (`[Reasonable Assumption]`):** Các giải cộng đồng thường thay đổi luật linh hoạt theo từng mùa hoặc từng quy mô (ví dụ Clash of Clans 1v1, 3v3 thay vì 5v5 chuẩn). Nếu `Custom Ruleset` thiết kế quá cứng nhắc theo một phiên bản điều lệ duy nhất, hệ thống sẽ mất tính ứng dụng cho các giải biến thể.

---

## 4. Rà soát nghiệm thu Phase 1 & Đầu vào cho Phase 2

### 4.1. Đối chiếu điều kiện nghiệm thu Phase 1 (Theo Mục 6 – `01-research-plan.md`)

1. **Hoàn thiện đầy đủ 4 deliverables trong `docs/01-discovery/`:** Đạt (`01-research-plan.md`, `02-secondary-research.md`, `03-problem-analysis.md`, `04-problem-statement-and-personas.md`).
2. **Minh bạch nguồn tham khảo & mức độ tin cậy:** Đạt (25 bản ghi `EVID-01` → `EVID-25` đủ 6 trường trích dẫn; mọi phân tích đều gắn nhãn `[Documented Evidence]`, `[Reasonable Assumption]` hoặc `[Unverified Hypothesis]`).
3. **Phân tích xuyên suốt 9 miền nghiệp vụ & quy trình As-Is:** Đạt (đã phân tích đủ 9 miền và tách bạch 3 cấp độ workflow trong `03-problem-analysis.md`).
4. **Phân tách vấn đề có bằng chứng với giả thuyết chưa kiểm chứng:** Đạt (đã tách bạch rõ ở Mục 1.1 và Mục 1.2).
5. **Xây dựng Problem Statement, Proto-personas và Solution Hypothesis phù hợp:** Đạt (kèm cảnh báo giả định cho Proto-personas và đánh giá rủi ro/rào cản tiếp nhận).
6. **Ghi nhận giới hạn nghiên cứu & đầu vào giai đoạn tiếp theo:** Đạt (trình bày tại Mục 4.2 bên dưới).

### 4.2. Các vấn đề chuyển tiếp sang Phase 2 (`Product Research / Benchmarking`)

- **Trọng tâm nghiên cứu ở Phase 2 (`AH-002`):**
  - Trải nghiệm và đối chiếu chi tiết cơ chế vận hành, giao diện và trải nghiệm người dùng (UX) của **Toornament**, **Challonge** và **Battlefy** qua các tiêu chí: khởi tạo giải, đăng ký/check-in, quản lý đội, chia nhánh & xử lý `BYE`, nộp/xác nhận kết quả, phân xử tranh chấp và cập nhật thời gian thực.
  - Đánh giá **Competitive Gap** để xác định cách ArenaHub thiết kế luồng thao tác gọn nhẹ (giảm `Launch Anxiety` và ma sát nhập liệu) đồng thời giải quyết khoảng trống hỗ trợ luật thi đấu đặc thù của **Clash of Clans** và **Liên Quân Mobile**.
- **Danh sách giả thuyết chưa kiểm chứng (`[Unverified Hypothesis]`) cần tiếp tục theo dõi ở Phase 3–9:**
  - Mức độ chấp nhận tạo tài khoản mới của người chơi mobile tại Việt Nam khi tham gia giải cộng đồng.
  - Ngưỡng số bước cấu hình tối đa mà Organizer phong trào chấp nhận khi khởi tạo giải đấu mới.
  - Mức độ cần thiết của tính năng lưu vết chỉnh sửa tỉ số (`Audit Log`) và cấu hình luật biến thể trong giai đoạn thử nghiệm người dùng thực tế (Phase 9).
