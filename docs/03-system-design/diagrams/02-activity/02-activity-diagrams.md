# 4.2 Activity Diagrams (AH-004)

## AD-01: Tạo giải đa giai đoạn & Công bố

```mermaid
flowchart LR
    subgraph L0 ["ORGANIZER"]
        1A1((" "))
        1A2["Nhập thông tin giải<br>(Tên, Game, Ruleset,<br>Cá nhân/Đội, Max Slots,<br>Duyệt đơn, Auto-Accept phút)"]
        1A3["Thêm & cấu hình Stage<br>(thứ tự, thể thức,<br>chế độ khởi tạo Auto/Manual)"]
        1A4{"Thêm Stage?"}
        1A6["Chọn Lưu bản nháp"]
        1A8{"Publish ngay?"}
        1E1(((" ")))
        1A9["Nhấn Publish (UC-08)"]
        1A11["Xem lỗi &<br>chỉnh sửa cấu hình"]
    end
    subgraph L1 ["ArenaHub System"]
        1A5["Kiểm tra ràng buộc Stage<br>(VD: Swiss chỉ Liên Quân,<br>tối đa 16 đội - BR-09)"]
        1V{"Hợp lệ?"}
        1A7["Lưu Tournament & Stages<br>trạng thái DRAFT"]
        1A10{"Đủ điều kiện<br>Publish?"}
        1A13["Cập nhật trạng thái<br>REGISTRATION_OPEN"]
        1E2(((" ")))
    end
    1A1 --> 1A2
    1A2 --> 1A3
    1A3 --> 1A4
    1A4 -->|"Có"| 1A3
    1A4 -->|"Không"| 1A6
    1A6 --> 1A5
    1A5 --> 1V
    1V -->|"Hợp lệ"| 1A7
    1V -->|"Không"| 1A11
    1A7 --> 1A8
    1A8 -->|"Chưa"| 1E1
    1A8 -->|"Có"| 1A9
    1A9 --> 1A10
    1A10 -->|"Hợp lệ"| 1A13
    1A10 -->|"Không"| 1A11
    1A13 --> 1E2
    1A11 --> 1A3
```

## AD-02: Đăng ký, Xét duyệt & Khóa danh sách

```mermaid
flowchart LR
    subgraph L0 ["PLAYER / Captain"]
        2B1((" "))
        2B2["Xem chi tiết giải &<br>nhấn Đăng ký (UC-10)"]
        2B3["Chọn Cá nhân /<br>Đội tuyển & Roster"]
        2B6["Nhận thông báo lỗi"]
        2E1(((" ")))
    end
    subgraph L1 ["ArenaHub System"]
        2B4["Khóa giao dịch, kiểm tra:<br>giải đang mở, trùng đơn (BR-01),<br>trùng thành viên (BR-02),<br>quân số Roster & suất trống (BR-03)"]
        2B5{"Hợp lệ?"}
        2B7{"Chế độ duyệt?"}
        2B8["Tạo đơn APPROVED &<br>tăng số lượng"]
        2E2(((" ")))
        2B9["Tạo đơn PENDING &<br>thông báo Organizer"]
        2C{"Còn suất?"}
        2F["Báo hết suất,<br>không duyệt"]
        2E3(((" ")))
        2B12["Cập nhật APPROVED &<br>tăng số lượng"]
        2E4(((" ")))
        2B13["Cập nhật REJECTED &<br>lưu lý do"]
        2E5(((" ")))
        2B16["REGISTRATION_CLOSED &<br>Lock Roster (BR-04)"]
        2E6(((" ")))
    end
    subgraph L2 ["ORGANIZER"]
        2B10["Xem đơn trên<br>Dashboard (UC-11)"]
        2B11{"Duyệt đơn?"}
        2S2((" "))
        2B15["(Tùy chọn Quick Add UC-12)<br>Đóng đăng ký (UC-13)"]
    end
    2B1 --> 2B2
    2B2 --> 2B3
    2B3 --> 2B4
    2B4 --> 2B5
    2B5 -->|"Không"| 2B6
    2B6 --> 2E1
    2B5 -->|"Hợp lệ"| 2B7
    2B7 -->|"AUTO"| 2B8
    2B8 --> 2E2
    2B7 -->|"MANUAL"| 2B9
    2B9 --> 2B10
    2B10 --> 2B11
    2B11 -->|"Duyệt"| 2C
    2B11 -->|"Từ chối"| 2B13
    2C -->|"Không"| 2F
    2F --> 2E3
    2C -->|"Còn"| 2B12
    2B12 --> 2E4
    2B13 --> 2E5
    2S2 --> 2B15
    2B15 --> 2B16
    2B16 --> 2E6
```

## AD-03: Khởi tạo Nhánh / Bảng đấu & Chuyển giai đoạn

```mermaid
flowchart LR
    subgraph L0 ["ORGANIZER"]
        3C1((" "))
        3C2["Chọn Stage cần<br>khởi tạo"]
        3C5["Nhận cảnh báo"]
        3E1(((" ")))
        3C7{"Chế độ?"}
        3C8["AUTO (UC-14):<br>chọn Random / Seeded"]
        3C9["MANUAL (UC-15):<br>gán cặp đấu Vòng 1"]
        3C10["Nhập thủ công bảng /<br>nhánh / cặp đấu (UC-15)"]
        3S2((" "))
        3C14["Stage trước hoàn tất:<br>chọn đội đi tiếp (UC-22)"]
    end
    subgraph L1 ["ArenaHub System"]
        3C3["Kiểm tra cổng:<br>REGISTRATION_CLOSED &<br>N >= 2 APPROVED (BR-04)"]
        3C4{"Đạt?"}
        3C6{"Thể thức?"}
        3C11["M = 2^ceil(log2 N), B = M-N<br>BYE cho Seed 1..B,<br>đẩy vào Vòng 2 (BR-05)"]
        3C12["Khởi tạo nhánh / bảng<br>& danh sách Match"]
        3C13["Lưu trong Transaction,<br>IN_PROGRESS,<br>phát WebSocket"]
        3E2(((" ")))
    end
    3C1 --> 3C2
    3C2 --> 3C3
    3C3 --> 3C4
    3C4 -->|"Không"| 3C5
    3C5 --> 3E1
    3C4 -->|"Đạt"| 3C6
    3C6 -->|"Single Elim"| 3C7
    3C6 -->|"Group / Swiss / Double"| 3C10
    3C7 -->|"AUTO"| 3C8
    3C7 -->|"MANUAL"| 3C9
    3C8 --> 3C11
    3C9 --> 3C12
    3C10 --> 3C12
    3C11 --> 3C12
    3C12 --> 3C13
    3C13 --> 3E2
    3S2 --> 3C14
    3C14 --> 3C6
```

## AD-04: Nộp kết quả & Xác nhận / Auto-Accept

```mermaid
flowchart LR
    subgraph L0 ["PLAYER (Bên nộp)"]
        4D1((" "))
        4D2["Mở trận SCHEDULED/LIVE,<br>chọn Nộp kết quả (UC-17)"]
        4D3["Nhập tỉ số theo Ruleset,<br>tải 1-3 ảnh"]
        4D6["Nhận thông báo lỗi"]
        4E1(((" ")))
    end
    subgraph L1 ["ArenaHub System & Scheduler"]
        4D4["Khóa trận, kiểm tra tỉ số<br>& ảnh (JPG/PNG/WEBP,<br><= 5MB)"]
        4D5{"Hợp lệ?"}
        4D7["PENDING_CONFIRMATION,<br>autoAcceptAt = now +<br>autoAcceptMinutes (30)"]
        4D8{"Chờ phản hồi"}
        4D13["Lưu bằng chứng phản bác,<br>DISPUTED,<br>cảnh báo Organizer"]
        4E2(((" ")))
        4D12["Kết quả CONFIRMED"]
        4D14["Trận COMPLETED"]
        4D15["Cập nhật nhánh /<br>BXH Group / Swiss"]
        4D16["Phát WebSocket (UC-23)"]
        4E3(((" ")))
    end
    subgraph L2 ["PLAYER (Đối thủ)"]
        4D9["Kiểm tra tỉ số & ảnh<br>(UC-18)"]
        4D10{"Đồng ý?"}
    end
    4D1 --> 4D2
    4D2 --> 4D3
    4D3 --> 4D4
    4D4 --> 4D5
    4D5 -->|"Không"| 4D6
    4D6 --> 4E1
    4D5 -->|"Hợp lệ"| 4D7
    4D7 --> 4D8
    4D8 -->|"Có phản hồi"| 4D9
    4D9 --> 4D10
    4D8 -->|"Hết hạn (UC-19)"| 4D12
    4D10 -->|"Confirm"| 4D12
    4D10 -->|"Dispute"| 4D13
    4D13 --> 4E2
    4D12 --> 4D14
    4D14 --> 4D15
    4D15 --> 4D16
    4D16 --> 4E3
```

## AD-05: Phân xử tranh chấp, Xử thua & Audit Log

```mermaid
flowchart LR
    subgraph L0 ["ORGANIZER"]
        5E1((" "))
        5E2["Mở hàng đợi tranh chấp<br>(UC-24)"]
        5E3["Đối chiếu tỉ số &<br>bằng chứng (UC-20)"]
        5E4["Nhập tỉ số cuối / Forfeit<br>và lý do bắt buộc"]
        5S2((" "))
        5F1["Chọn trận cần xử thua<br>(UC-21)"]
    end
    subgraph L1 ["ArenaHub System"]
        5E5["Kiểm tra quyền &<br>tỉ số quyết định"]
        5E6{"Hợp lệ?"}
        5E7["Báo thiếu lý do /<br>sai tỉ số"]
        5E8["Mở Transaction: CONFIRMED,<br>trận COMPLETED / FORFEITED"]
        5E9["Ghi Audit Log append-only<br>(BR-16)"]
        5E10["Cập nhật nhánh /<br>BXH Group / Swiss"]
        5E11["Commit &<br>phát WebSocket (UC-23)"]
        5Z(((" ")))
    end
    5E1 --> 5E2
    5E2 --> 5E3
    5E3 --> 5E4
    5S2 --> 5F1
    5F1 --> 5E4
    5E4 --> 5E5
    5E5 --> 5E6
    5E6 -->|"Không"| 5E7
    5E7 --> 5E4
    5E6 -->|"Hợp lệ"| 5E8
    5E8 --> 5E9
    5E9 --> 5E10
    5E10 --> 5E11
    5E11 --> 5Z
```
