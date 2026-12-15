# Biểu đồ 1: Use Case Diagram (AH-004)

Đối chiếu với `docs/02-requirements/03-srs.md`: 4 Actors, 1 System Scheduler Actor, 24 Use Cases (UC-01 → UC-24).

## 1. Tác nhân

| Actor                            | Kế thừa   | Use Case                                                |
| -------------------------------- | --------- | ------------------------------------------------------- |
| SPECTATOR                        | —         | UC-09, UC-23                                            |
| PLAYER (Người chơi / Đội trưởng) | SPECTATOR | UC-01, 03, 04, 10, 17, 18                               |
| ORGANIZER                        | SPECTATOR | UC-01, 03, 06, 08, 11–16, 20–22, 24 (UC-07 qua include) |
| ADMIN                            | —         | UC-01, 02, 05                                           |
| System (Scheduler)               | —         | UC-19 (khi hết hạn `autoAcceptAt`)                      |

## 2. Phân nhóm Use Case

1. Xác thực, Hồ sơ & Đội tuyển: UC-01 → UC-04
2. Quản lý Game & Luật thi đấu: UC-05
3. Quản lý Giải đấu & Công khai: UC-06 → UC-09
4. Đăng ký & Khóa danh sách: UC-10 → UC-13
5. Nhánh/Bảng đấu & Chuyển giai đoạn: UC-14, UC-15, UC-22
6. Lịch đấu, Kết quả & Tranh chấp: UC-16 → UC-21
7. Giám sát & Thời gian thực: UC-23, UC-24

## 3. Quan hệ include / extend

| Quan hệ             | Ý nghĩa                                    |
| ------------------- | ------------------------------------------ |
| UC-06 include UC-07 | Tạo giải bao gồm cấu hình giai đoạn        |
| UC-24 include UC-23 | Dashboard tích hợp cập nhật thời gian thực |
| UC-20 extend UC-18  | Chỉ phân xử khi đối thủ chọn Dispute       |

### Điều kiện tiên quyết (không vẽ thành quan hệ)

| Use Case     | Pre-condition                                            |
| ------------ | -------------------------------------------------------- |
| UC-08        | Giải đã cấu hình giai đoạn thi đấu                       |
| UC-14, UC-15 | Đã đóng đăng ký và khóa đội hình (BR-04)                 |
| UC-22        | Giải có từ 2 stage trở lên và stage hiện tại đã kết thúc |

## 4. Sơ đồ Mermaid

```mermaid
flowchart LR
    Spectator(["👤 SPECTATOR"])
    Player(["👤 PLAYER / Captain"])
    Organizer(["👤 ORGANIZER"])
    Admin(["👤 ADMIN"])
    Scheduler(["⚙️ System Scheduler"])

    Player -->|kế thừa| Spectator
    Organizer -->|kế thừa| Spectator

    subgraph ArenaHub ["ArenaHub System (MVP Scope)"]
        subgraph G1 ["1. Auth, Profile & Team"]
            UC01(["UC-01: Đăng ký & Đăng nhập"])
            UC02(["UC-02: Quản lý trạng thái tài khoản"])
            UC03(["UC-03: Cập nhật Profile & Gaming ID"])
            UC04(["UC-04: Tạo đội & Quản lý Roster"])
        end
        subgraph G2 ["2. Game & Ruleset"]
            UC05(["UC-05: Quản lý Game & Ruleset"])
        end
        subgraph G3 ["3. Tournament Management"]
            UC06(["UC-06: Tạo giải & Lưu Draft"])
            UC07(["UC-07: Cấu hình Stages"])
            UC08(["UC-08: Công bố giải (Publish)"])
            UC09(["UC-09: Tìm kiếm & Xem giải công khai"])
        end
        subgraph G4 ["4. Registration & Gate"]
            UC10(["UC-10: Đăng ký tham gia giải"])
            UC11(["UC-11: Duyệt / Từ chối đăng ký"])
            UC12(["UC-12: Nhập nhanh (Quick Add)"])
            UC13(["UC-13: Đóng đăng ký & Khóa Roster"])
        end
        subgraph G5 ["5. Bracket & Stage Engine"]
            UC14(["UC-14: Sinh nhánh Single Elim tự động"])
            UC15(["UC-15: Nhập thủ công nhánh/bảng đấu"])
            UC22(["UC-22: Chuyển tiếp giai đoạn"])
        end
        subgraph G6 ["6. Match & Verification"]
            UC16(["UC-16: Lập & Cập nhật lịch đấu"])
            UC17(["UC-17: Nộp kết quả & Ảnh bằng chứng"])
            UC18(["UC-18: Confirm / Dispute kết quả"])
            UC19(["UC-19: Auto-Accept khi hết hạn"])
            UC20(["UC-20: Phân xử tranh chấp"])
            UC21(["UC-21: Xử thua trận (Forfeit)"])
        end
        subgraph G7 ["7. Real-time & Dashboard"]
            UC23(["UC-23: Theo dõi tiến trình Real-time"])
            UC24(["UC-24: Giám sát Organizer Dashboard"])
        end
    end

    Spectator --- UC09 & UC23
    Player --- UC01 & UC03 & UC04 & UC10 & UC17 & UC18
    Organizer --- UC01 & UC03 & UC06 & UC08 & UC11 & UC12 & UC13 & UC14 & UC15 & UC16 & UC20 & UC21 & UC22 & UC24
    Admin --- UC01 & UC02 & UC05
    UC19 --- Scheduler

    UC06 -. "«include»" .-> UC07
    UC24 -. "«include»" .-> UC23
    UC20 -. "«extend»" .-> UC18
```

## 5. Mã nguồn PlantUML

```plantuml
@startuml ArenaHub_Use_Case_Diagram
left to right direction
skinparam packageStyle rectangle
skinparam actorStyle awesome
skinparam shadowing false
skinparam usecase {
  BackgroundColor #F8FAFC
  BorderColor #334155
  ArrowColor #475569
}

actor "SPECTATOR" as Spectator
actor "PLAYER\n(Player / Captain)" as Player
actor "ORGANIZER" as Organizer
actor "ADMIN" as Admin
actor "System\n(Scheduler)" as Scheduler

Player --|> Spectator
Organizer --|> Spectator

rectangle "ArenaHub System (MVP Scope)" {
  package "1. Auth, Profile & Team" {
    usecase "UC-01: Đăng ký tài khoản &\nĐăng nhập hệ thống" as UC01
    usecase "UC-02: Quản lý trạng thái\ntài khoản người dùng" as UC02
    usecase "UC-03: Cập nhật hồ sơ cá nhân &\nHồ sơ game thủ (In-Game ID)" as UC03
    usecase "UC-04: Tạo đội tuyển &\nQuản lý thành viên (Roster)" as UC04
  }
  package "2. Game & Ruleset" {
    usecase "UC-05: Quản lý danh mục trò chơi &\nPhiên bản bộ quy tắc" as UC05
  }
  package "3. Tournament Management" {
    usecase "UC-06: Tạo giải đấu mới &\nLưu bản nháp (Draft)" as UC06
    usecase "UC-07: Cấu hình các giai đoạn\nthi đấu (Stages) của giải" as UC07
    usecase "UC-08: Công bố giải đấu\n(Publish)" as UC08
    usecase "UC-09: Tìm kiếm & Xem chi tiết\ngiải đấu công khai" as UC09
  }
  package "4. Registration & State Gate" {
    usecase "UC-10: Đăng ký tham gia giải đấu\n(Cá nhân / Đội tuyển)" as UC10
    usecase "UC-11: Xét duyệt / Từ chối\nđơn đăng ký tham gia" as UC11
    usecase "UC-12: Nhập nhanh người chơi /\nđội tham gia (Quick Add)" as UC12
    usecase "UC-13: Đóng đăng ký &\nKhóa đội hình (Lock Roster)" as UC13
  }
  package "5. Bracket & Stage Engine" {
    usecase "UC-14: Khởi tạo nhánh Single Elimination\ntự động (Random / Seeded)" as UC14
    usecase "UC-15: Khởi tạo & Nhập thủ công\nnhánh / bảng đấu (Manual Setup)" as UC15
    usecase "UC-22: Chuyển tiếp đội đi tiếp\nsang giai đoạn kế tiếp" as UC22
  }
  package "6. Match & Verification" {
    usecase "UC-16: Thiết lập & Cập nhật\nlịch thi đấu theo vòng/trận" as UC16
    usecase "UC-17: Nộp kết quả trận đấu &\nTải ảnh bằng chứng" as UC17
    usecase "UC-18: Xác nhận (Confirm) hoặc\nKhiếu nại (Dispute) kết quả" as UC18
    usecase "UC-19: Tự động chấp nhận kết quả\nkhi hết hạn (Auto-Accept)" as UC19
    usecase "UC-20: Phân xử tranh chấp &\nChốt kết quả cuối cùng" as UC20
    usecase "UC-21: Xử thua từng trận đấu\n(Forfeit / Walkover)" as UC21
  }
  package "7. Real-time & Dashboard" {
    usecase "UC-23: Theo dõi tiến trình giải đấu\nthời gian thực (Real-time View)" as UC23
    usecase "UC-24: Giám sát vận hành giải đấu\ntrên Organizer Dashboard" as UC24
  }
}

Spectator --> UC09
Spectator --> UC23

Player --> UC01
Player --> UC03
Player --> UC04
Player --> UC10
Player --> UC17
Player --> UC18

Organizer --> UC01
Organizer --> UC03
Organizer --> UC06
Organizer --> UC08
Organizer --> UC11
Organizer --> UC12
Organizer --> UC13
Organizer --> UC14
Organizer --> UC15
Organizer --> UC16
Organizer --> UC20
Organizer --> UC21
Organizer --> UC22
Organizer --> UC24

Admin --> UC01
Admin --> UC02
Admin --> UC05

UC19 <-- Scheduler

UC06 ..> UC07 : <<include>>
UC24 ..> UC23 : <<include>>

UC20 ..> UC18 : <<extend>>
@enduml
```
