# Phase 1 – Problem Discovery: Research Plan

- **Mã tài liệu:** `AH-DISC-001`
- **Dự án:** ArenaHub – Multi-game Community Tournament Management Platform
- **Giai đoạn:** Phase 1 – Problem Discovery (`AH-001`)
- **Phương pháp áp dụng:** Desk Research (Secondary Research) & Business Analysis
- **Trạng thái:** Ready for Execution
- **Cập nhật lần cuối:** 06/12/2026

---

## 1. Mục tiêu & Nguyên tắc phương pháp luận

### 1.1. Mục tiêu nghiên cứu

Do điều kiện triển khai dự án cá nhân không thực hiện khảo sát định lượng hoặc phỏng vấn người dùng trực tiếp, Phase 1 được thực hiện thông qua **Desk Research (Secondary Research)** kết hợp **Business Analysis** nhằm:

1. Tìm hiểu cách thức vận hành và các quy tắc nghiệp vụ cốt lõi xuyên suốt vòng đời một giải đấu game cộng đồng dựa trên tài liệu chính thức và nguồn mở đáng tin cậy.
2. Phân tích cách các nền tảng quản lý giải đấu hiện hành (Toornament, Challonge, Battlefy) và các công cụ phổ thông hỗ trợ từng khâu nghiệp vụ.
3. Nghiên cứu cấu trúc điều lệ, thể thức và quy tắc ghi nhận kết quả của các tựa game ứng viên (Clash of Clans, Liên Quân Mobile) gắn với từng phiên bản điều lệ chính thức.
4. Xây dựng nền tảng phân tích minh bạch, phân tách rõ ràng giữa **bằng chứng có nguồn**, **giả định hợp lý** và **giả thuyết chưa kiểm chứng** trước khi bước sang Phase 2 (Product Research / Benchmarking).

### 1.2. Các nguyên tắc kiểm soát thiên kiến (Methodological Guardrails)

Toàn bộ quá trình thu thập dữ liệu và phân tích trong Phase 1 tuân thủ 8 nguyên tắc sau:

1. **Không thu thập dữ liệu sơ cấp giả tạo:** Không thực hiện Google Forms, khảo sát định lượng hay phỏng vấn thực tế; tuyệt đối không tự tạo số liệu thống kê hoặc trích dẫn phản hồi người dùng giả.
2. **Không đồng nhất tính năng sản phẩm với nhu cầu thực tế:** Việc một nền tảng tham khảo (Toornament, Challonge, Battlefy) có một tính năng cụ thể không đồng nghĩa người dùng giải đấu cộng đồng đều gặp khó khăn ở khâu đó hoặc bắt buộc cần tính năng tương tự.
3. **Không mặc định mô hình sử dụng công cụ đồng nhất:** Không giả định mọi cộng đồng game đều sử dụng Google Forms, Excel/Sheets, Discord hoặc Zalo theo cùng một quy trình.
4. **Gắn chặt luật game với ngữ cảnh điều lệ cụ thể:** Không áp dụng chung luật của Clash of Clans hoặc Liên Quân Mobile cho mọi giải đấu; mọi quy tắc được ghi nhận phải đi kèm nguồn chính thức, thể thức thi đấu và phiên bản điều lệ tương ứng.
5. **Không ép buộc chỉ tiêu số lượng Pain Points:** Không đặt tiêu chí bắt buộc phải tìm ra một số lượng điểm nghẽn nhất định; kết quả nghiên cứu có thể chỉ ra rằng một số giả định ban đầu không có đủ cơ sở thực tế.
6. **Đánh giá khách quan giới hạn của ý tưởng:** Không mặc định ArenaHub là giải pháp tối ưu nhất; cần xem xét cả những rào cản/hạn chế của một nền tảng mới lẫn khả năng các công cụ hiện có đã đáp ứng đủ nhu cầu của cộng đồng.
7. **Minh bạch nguồn gốc quy trình As-Is:** Phân biệt rõ quy trình được mô tả trực tiếp trong tài liệu, quy trình suy luận từ sự kết hợp nhiều công cụ và quy trình giả định dùng để minh họa tình huống.
8. **Đánh giá tính hiện hành thay vì tuổi tài liệu:** Không loại bỏ một tài liệu chỉ vì đã xuất bản quá 5 năm nếu đó là tài liệu chính thức có giá trị lịch sử hoặc quy định vẫn còn hiệu lực.

---

## 2. Phạm vi nghiên cứu (Scope & Boundaries)

### 2.1. Trong phạm vi nghiên cứu (In-Scope)

- **9 miền nghiệp vụ vòng đời giải đấu (Business Analysis Domains):**
  1. `Tournament Creation` (Khởi tạo & cấu hình giải đấu)
  2. `Participant Registration` (Đăng ký & xét duyệt tham gia)
  3. `Team Management` (Quản lý đội tuyển & đội hình)
  4. `Bracket Generation` (Tạo nhánh đấu, seeding & xử lý BYE)
  5. `Match Scheduling` (Lập lịch & quản lý thời hạn trận đấu)
  6. `Result Submission` (Nộp kết quả & cung cấp bằng chứng)
  7. `Result Verification` (Kiểm tra & xác nhận kết quả)
  8. `Dispute Resolution` (Xử lý tranh chấp, khiếu nại & vi phạm)
  9. `Tournament Updates` (Cập nhật tiến độ & thông báo thông tin giải)
- **Đối tượng nguồn nghiên cứu:**
  - Tài liệu hướng dẫn chính thức của **Toornament**, **Challonge**, **Battlefy**.
  - Điều lệ/sổ tay luật giải đấu chính thức của **Clash of Clans** và **Liên Quân Mobile (Arena of Valor)**.
  - Tài liệu hướng dẫn tổ chức giải đấu cộng đồng (Tournament Organizer Guides) và thảo luận công khai từ cộng đồng game.

### 2.2. Ngoài phạm vi nghiên cứu (Out-of-Scope)

- Thực hiện khảo sát người dùng hoặc phỏng vấn thực tế (Primary Research).
- Đưa ra kết luận khẳng định về vấn đề thực tế của người dùng hoặc chốt danh sách tính năng MVP (chỉ thực hiện sau khi hoàn tất phân tích ở Phase 1–3).
- Thiết kế kiến trúc hệ thống, mô hình hóa UML, thiết kế cơ sở dữ liệu (ERD/Schema), thiết kế UI/UX (Figma) hoặc viết mã nguồn ứng dụng.
- Thực hiện so sánh chi tiết tính năng, ưu nhược điểm, giao diện và trải nghiệm người dùng giữa Toornament, Challonge và Battlefy. Nội dung này thuộc Phase 2 – Product Research.
- Đánh giá Competitive Gap và xác định lợi thế cạnh tranh của ArenaHub so với các sản phẩm hiện có. Chỉ thực hiện sau khi hoàn thành Product Benchmarking ở Phase 2.

---

## 3. Hệ thống câu hỏi nghiên cứu (Research Questions)

### Nhóm A: Quy trình nghiệp vụ qua 9 miền vòng đời giải đấu

- **RQ-01 (Tournament Creation & Participant Registration):** Các nền tảng giải đấu và tài liệu hướng dẫn cung cấp những mô hình nào để khởi tạo giải, tiếp nhận người tham gia (tự đăng ký, mời trực tiếp hoặc ban tổ chức nhập danh sách) và kiểm soát điều kiện/xác nhận tham gia tùy theo tính chất giải đấu?
- **RQ-02 (Team Management):** Việc quản lý đơn vị tham gia dạng đội tuyển được tổ chức ở những mức độ nào (từ chỉ quản lý tên đội đại diện đến quản lý danh sách thành viên, vai trò đội trưởng, dự bị hoặc thay đổi nhân sự)?
- **RQ-03 (Bracket Generation & Match Scheduling):** Các quy tắc chia nhánh, xếp hạt giống (nếu áp dụng), xử lý số lượng người/đội lẻ, cập nhật tiến trình vòng đấu và sắp xếp thời gian/hạn chót thi đấu được vận hành theo những cách thức nào?
- **RQ-04 (Result Submission & Result Verification):** Có những cơ chế nào để ghi nhận kết quả trận đấu, đính kèm bằng chứng (nếu yêu cầu) và xác nhận tính hợp lệ của tỉ số (ban tổ chức tự nhập, người chơi báo cáo, xác nhận chéo hoặc tự động)?
- **RQ-05 (Dispute Resolution):** Những tình huống bất thường nào thường phát sinh trong lúc thi đấu (như mâu thuẫn kết quả, bỏ cuộc, vắng mặt) và ban tổ chức có những phương thức xử lý hoặc phân xử nào?
- **RQ-06 (Tournament Updates):** Diễn biến giải đấu, trạng thái nhánh đấu, kết quả và thông báo thay đổi được cập nhật tới người tham gia và người theo dõi bằng những hình thức nào?

### Nhóm B: Đặc thù luật thi đấu & Tính đa trò chơi

- **RQ-07 (Generic vs. Game-specific Rules):** Trong vận hành giải đấu đa trò chơi, những quy tắc nào có thể áp dụng chung (như cấu trúc nhánh đấu, thể thức loạt trận BO1/BO3/BO5) và những yếu tố nào thay đổi tùy thuộc vào đặc thù từng trò chơi hoặc quy định riêng của từng giải?
- **RQ-08 (Clash of Clans – Ngữ cảnh điều lệ cụ thể):** Theo các điều lệ hoặc hướng dẫn tổ chức giải đấu Clash of Clans được tham chiếu (gắn với thể thức và phiên bản cụ thể), trận đấu được cấu hình và ghi nhận kết quả dựa trên những chỉ số và quy tắc phân định thắng thua nào?
- **RQ-09 (Liên Quân Mobile / Arena of Valor – Ngữ cảnh điều lệ cụ thể):** Theo các điều lệ hoặc hướng dẫn tổ chức giải đấu Liên Quân Mobile được tham chiếu (gắn với thể thức và phiên bản cụ thể), các quy định về đội hình, thể thức loạt trận và ghi nhận kết quả ván đấu được tổ chức ra sao?

### Nhóm C: Hiện trạng quy trình và bằng chứng về khó khăn

- **RQ-10 (Tool Ecosystem & Workflow Variations):** Các nguồn tài liệu công khai ghi nhận những công cụ và cách phối hợp quy trình nào trong việc tổ chức giải đấu cộng đồng, và sự khác biệt này phụ thuộc ra sao vào quy mô giải đấu, tựa game hoặc nguồn lực của ban tổ chức?
- **RQ-11 (Documented Tournament Workflows):** Các tài liệu hướng dẫn hiện có mô tả những luồng nghiệp vụ tiêu biểu nào từ khâu chuẩn bị đến khi kết thúc giải đấu, và những thông tin đầu vào/đầu ra cốt lõi nào thường xuất hiện?
- **RQ-12 (Documented Operational Frictions):** Những khó khăn, sai sót hoặc thao tác thủ công nào được ghi nhận trực tiếp trong tài liệu hướng dẫn và thảo luận cộng đồng công khai, gắn với bối cảnh nào và có xác định được mức độ phổ biến hay không?
- **RQ-13 (Potential Adoption Constraints):** Những rào cản hoặc đánh đổi nào có thể phát sinh khi áp dụng một nền tảng quản lý giải đấu tập trung so với cách tổ chức linh hoạt hiện có (như yêu cầu tạo tài khoản, thói quen dùng công cụ sẵn có, độ phức tạp khi cấu hình hoặc giới hạn gói dịch vụ)?

**Lưu ý về phạm vi:**
RQ-10 đến RQ-12 phục vụ việc tìm hiểu hiện trạng và quy trình nghiệp vụ trong Phase 1.

RQ-13 chỉ được sử dụng để ghi nhận các rào cản đã có nguồn tài liệu hỗ trợ hoặc các giả thuyết cần nghiên cứu thêm. Không được coi đây là kết luận về hành vi người dùng.

Việc so sánh chi tiết tính năng, giao diện, ưu nhược điểm và Competitive Gap giữa các nền tảng được chuyển sang Phase 2 – Product Research.

---

## 4. Tiêu chí lựa chọn, đánh giá & trích dẫn nguồn tài liệu

### 4.1. Phân loại nguồn tài liệu hợp lệ

1. **Nguồn cấp 1 – Tài liệu chính thức của nền tảng giải đấu:** Help Center, Knowledge Base, User Guide, Feature Documentation của Toornament, Challonge và Battlefy.
2. **Nguồn cấp 2 – Điều lệ & Luật thi đấu chính thức:** Rulebook, Tournament Regulations do nhà phát hành game (Supercell, Garena / Level Infinite) hoặc ban tổ chức giải đấu chính thống phát hành.
3. **Nguồn cấp 3 – Cẩm nang hướng dẫn tổ chức giải đấu:** Các bài viết hướng dẫn quy trình vận hành giải đấu cộng đồng (Tournament Organizer Handbooks / Guides) từ các tổ chức esports hoặc nền tảng cộng đồng uy tín.
4. **Nguồn cấp 4 – Thảo luận cộng đồng công khai:** Các chủ đề thảo luận, hỏi đáp công khai trên diễn đàn (Reddit, diễn đàn game chính thức) phản ánh kinh nghiệm vận hành giải đấu thực tế của người tổ chức và người chơi.

### 4.2. Tiêu chí đánh giá chất lượng & tính hiện hành

- **Đánh giá tính hiện hành (Currency & Validity):** Không loại bỏ một nguồn chỉ vì thời điểm xuất bản đã quá 5 năm. Tính hợp lệ của nguồn được đánh giá dựa trên:
  1. _Thẩm quyền phát hành:_ Nguồn có thuộc đơn vị sở hữu nền tảng/trò chơi hoặc tổ chức có chuyên môn hay không.
  2. _Hiệu lực hiện hành:_ Tính năng hoặc điều lệ được mô tả có còn đang áp dụng hoặc có giá trị tham chiếu nghiệp vụ chuẩn mực hay không.
  3. _Tính minh bạch ngữ cảnh:_ Có xác định rõ thể thức thi đấu, quy mô hoặc phiên bản điều lệ áp dụng hay không.
- **Tiêu chí loại trừ:**
  - Bài viết quảng cáo tiếp thị thuần túy không mô tả cơ chế nghiệp vụ.
  - Nguồn ẩn danh, không có đường dẫn gốc hoặc không thể kiểm chứng đơn vị phát hành.
  - Tài liệu điều lệ cũ đã có phiên bản mới thay thế trực tiếp cho cùng một giải đấu/thể thức (trừ trường hợp dùng để đối chiếu lịch sử thay đổi luật).

### Nguyên tắc đánh giá thảo luận cộng đồng

Đối với các bài đăng và thảo luận công khai, cần áp dụng thêm các nguyên tắc:

- Chỉ xác định vai trò của người đăng khi họ trực tiếp công khai thông tin đó. Không tự suy luận người đăng là Organizer hoặc Player nếu chưa có căn cứ.
- Phân biệt trải nghiệm trực tiếp (First-hand Experience) với thông tin được kể lại hoặc suy đoán.
- Ghi nhận bối cảnh cụ thể nếu nguồn có đề cập: trò chơi, thể thức, quy mô giải đấu và thời điểm xảy ra.
- Một bài đăng phản ánh một trường hợp cá nhân, không chứng minh vấn đề đó phổ biến trong toàn bộ cộng đồng.
- Lượt tương tác, bình luận hoặc chia sẻ không được xem là bằng chứng đại diện thống kê cho người dùng.
- Phân biệt nội dung được nguồn mô tả trực tiếp với nhận định và suy luận của người phân tích.

Mọi kết luận tổng quát phải được diễn đạt phù hợp với phạm vi và độ tin cậy của nguồn tham khảo.

### 4.3. Quy chuẩn ghi nhận trích dẫn bắt buộc

Mọi nguồn tài liệu được sử dụng làm bằng chứng trong tệp `02-secondary-research.md` bắt buộc phải ghi nhận đầy đủ **6 trường thông tin** theo mẫu sau:

```markdown
- **[EVID-XX]**
- **Tên nguồn:** <Tiêu đề chính xác của tài liệu / bài viết>
- **URL:** <Đường dẫn đầy đủ tới nguồn>
- **Đơn vị phát hành:** <Tên tổ chức / công ty / nền tảng / tác giả công bố>
- **Ngày xuất bản / cập nhật:** <Ngày công bố hoặc cập nhật hiển thị trên tài liệu, hoặc ghi "Không rõ" nếu không có>
- **Ngày truy cập:** <DD/MM/YYYY>
- **Nội dung được sử dụng làm bằng chứng:** <Tóm tắt khách quan quy định / cơ chế / thông tin được trích xuất và bối cảnh áp dụng>
```

---

## 5. Khung phân loại dữ liệu & Quy trình trong Business Analysis

### 5.1. Phân loại mức độ xác thực thông tin (3 cấp độ)

Mọi nhận định trong tệp `03-problem-analysis.md` và `04-problem-statement-and-personas.md` phải được gắn một trong ba nhãn sau:

- **`[Documented Evidence]`**: Thông tin được trích xuất trực tiếp từ nguồn tài liệu đáp ứng tiêu chí ở Mục 4 và có mã tham chiếu `[EVID-XX]`.
- **`[Reasonable Assumption]`**: Suy luận logic có cơ sở từ cấu trúc nghiệp vụ hoặc sự kết nối các bằng chứng đã thu thập, nhưng chưa có dữ liệu đo lường trực tiếp từ người dùng.
- **`[Unverified Hypothesis]`**: Giả thuyết chưa có đủ bằng chứng tài liệu, cần được kiểm chứng thêm qua thực nghiệm hoặc thử nghiệm sản phẩm ở các giai đoạn tiếp theo.

### 5.2. Phân loại quy trình As-Is (3 cấp độ)

Khi mô tả hiện trạng quy trình tổ chức giải đấu (As-Is Process) qua 9 miền nghiệp vụ, tài liệu phân tích phải phân biệt rõ:

- **`[Documented Workflow]`**: Luồng nghiệp vụ được mô tả trực tiếp từng bước trong một nguồn tài liệu chính thức (ví dụ: quy trình tạo nhánh và báo cáo tỉ số được hướng dẫn trong tài liệu của Challonge hoặc Toornament).
- **`[Inferred Multi-tool Workflow]`**: Luồng nghiệp vụ được suy luận từ việc kết hợp nhiều công cụ độc lập (ví dụ: thu nhận đăng ký qua công cụ biểu mẫu, chia nhánh trên nền tảng bracket, trao đổi qua kênh chat), trong đó phải tách bạch phần nào đến từ tài liệu và phần nào là suy luận kết nối của người phân tích.
- **`[Illustrative Hypothetical Workflow]`**: Kịch bản quy trình giả định được xây dựng nhằm minh họa một tình huống sử dụng hoặc trường hợp biên (edge case) cụ thể để kiểm tra logic nghiệp vụ.

### 5.3. Quy chuẩn xây dựng Proto-personas

- Các chân dung người dùng trong tệp `04-problem-statement-and-personas.md` phải được đặt tên là **Proto-personas** và kèm ghi chú cảnh báo rõ ràng ở đầu mục rằng đây là **chân dung người dùng giả định** được tổng hợp từ tài liệu thứ cấp và phân tích nghiệp vụ, không phải kết quả phỏng vấn hay khảo sát người dùng thực tế.

---

## 6. Kế hoạch thực hiện & Deliverables Phase 1

Toàn bộ kết quả Phase 1 được lưu tại `docs/01-discovery/` theo 4 bước tuần tự:

| Tài liệu                               | Nội dung                                                  | Tiêu chí hoàn thành                             |
| -------------------------------------- | --------------------------------------------------------- | ----------------------------------------------- |
| `01-research-plan.md`                  | Mục tiêu, phạm vi, RQ và phương pháp nghiên cứu.          | Xác định đủ 9 miền nghiệp vụ và tiêu chí nguồn. |
| `02-secondary-research.md`             | Tổng hợp tài liệu và bằng chứng.                          | Có mã EVID, đủ thông tin nguồn và bối cảnh.     |
| `03-problem-analysis.md`               | Phân tích 9 miền nghiệp vụ và As-Is.                      | Phân loại đúng workflow và mức độ bằng chứng.   |
| `04-problem-statement-and-personas.md` | Problem Statement, Proto-personas và Solution Hypothesis. | Có căn cứ, phân biệt rõ bằng chứng và giả định. |

### Nguyên tắc nghiệm thu Phase 1

Phase 1 được xem là hoàn thành khi:

1. Hoàn thiện đầy đủ 4 tài liệu theo danh sách trên.
2. Các nhận định quan trọng có nguồn tham khảo hoặc được phân loại rõ mức độ tin cậy.
3. Phân tích được các quy trình nghiệp vụ chính của một giải đấu cộng đồng.
4. Xác định được những vấn đề có bằng chứng hỗ trợ và những giả định chưa được kiểm chứng.
5. Xây dựng được Problem Statement và Proto-personas phù hợp với kết quả nghiên cứu.
6. Ghi nhận các giới hạn nghiên cứu và những vấn đề cần tiếp tục xác minh.

### Ranh giới với Phase 2 – Product Research

Phase 1 tập trung vào Problem Discovery, nghiên cứu nghiệp vụ và xác định vấn đề.

Các nội dung sau được chuyển sang Phase 2:

- So sánh chi tiết tính năng giữa Toornament, Challonge và Battlefy.
- Đánh giá ưu điểm và hạn chế của từng nền tảng.
- Phân tích giao diện và trải nghiệm người dùng.
- Đánh giá Competitive Gap.
- Xác định điểm khác biệt và cơ hội phát triển của ArenaHub.

Sau khi hoàn thành 4 deliverables, tiến hành rà soát kết quả, cập nhật trạng thái các giả định và chuẩn bị đầu vào cho Phase 2 – Product Research.

**Lưu ý:** Không tự tạo dữ liệu khảo sát, phản hồi phỏng vấn hoặc số liệu thống kê. Những vấn đề chưa đủ bằng chứng phải được giữ nguyên trạng thái chưa kiểm chứng.
