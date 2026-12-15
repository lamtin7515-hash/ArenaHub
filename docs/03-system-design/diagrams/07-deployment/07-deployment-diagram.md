# 4.7. Deployment Diagram – ArenaHub (AH-004)

- **Tài liệu tham chiếu:** `docs/02-requirements/03-srs.md` (`AH-REQ-001`), `docs/07-project-management/ArenaHub_Project_Development_Plan.docx` (Mục 4.6 & 4.7)
- **Thư mục lưu trữ:** `docs/03-system-design/diagrams/07-deployment/`
- **Tệp Draw.io tương ứng:** `07-deployment-diagram.drawio`
- **Phạm vi:** Mô hình triển khai hệ thống đóng gói bằng **Docker** và **Docker Compose** cho môi trường phát triển/demo, thể hiện các container ứng dụng, cơ sở dữ liệu, bộ nhớ đệm, reverse proxy, giao thức kết nối và vùng lưu trữ bền vững (`Persistent Volumes`).

---

## 1. Tổng quan các nút triển khai (Deployment Nodes)

| Thành phần / Node      | Container & Công nghệ                                                | Cổng / Giao thức          | Vai trò & Trạng thái kiến trúc                                                                                                                                                                                  |
| :--------------------- | :------------------------------------------------------------------- | :------------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Client Device**      | Trình duyệt Web (Desktop / Mobile)                                   | `HTTP/HTTPS`, `WS/WSS`    | Giao diện người dùng cuối (Organizer, Player, Admin, Spectator) truy cập ứng dụng SPA và nhận cập nhật trận đấu thời gian thực.                                                                                 |
| **Reverse Proxy**      | `arenahub-nginx` (`Nginx` – cấu hình tại `infra/nginx/`)             | `80` / `443` (Public)     | Điểm tiếp nhận lưu lượng duy nhất từ bên ngoài; điều hướng tài nguyên tĩnh tới Frontend, chuyển tiếp `/api/v1/*` và nâng cấp kết nối WebSocket `/ws/*` tới Backend _(PROPOSED – chốt chi tiết ở Phase 6)_.      |
| **Frontend Container** | `arenahub-frontend` (`React`, `TypeScript`, `Tailwind CSS`)          | Nội bộ (`Docker Network`) | Phục vụ gói giao diện Single Page Application (SPA) đã biên dịch tối ưu qua Multi-stage Build _(CONFIRMED)_.                                                                                                    |
| **Backend Container**  | `arenahub-backend` (`Java 21`, `Spring Boot 3.x` – Modular Monolith) | `8080` (Nội bộ)           | Xử lý toàn bộ nghiệp vụ REST API, RBAC, Bracket Engine, Strategy luật game và WebSocket STOMP Broker _(CONFIRMED)_.                                                                                             |
| **Database Container** | `arenahub-postgres` (`PostgreSQL`)                                   | `5432` (Nội bộ)           | Nguồn dữ liệu chính thức duy nhất (**Single Source of Truth**), đảm bảo tính toàn vẹn giao dịch ACID cho giải đấu, nhánh đấu và kết quả _(CONFIRMED / ADR-002)_.                                                |
| **Cache & Broker**     | `arenahub-redis` (`Redis`)                                           | `6379` (Nội bộ)           | Hỗ trợ cache danh sách giải đấu thường xuyên truy cập hoặc Pub/Sub phân phối sự kiện khi cần thiết; không lưu dữ liệu gốc thay thế PostgreSQL _(PROPOSED – chốt phạm vi ở Phase 6)_.                            |
| **Persistent Volumes** | `pg_data`, `redis_data`, `evidence_data`                             | Volume Mount              | Đảm bảo dữ liệu PostgreSQL không bị mất khi khởi động lại container; lưu trữ tệp ảnh bằng chứng trận đấu nếu chọn giải pháp Local Volume ở Phase 6 _(CONFIRMED cho DB Volume / PROPOSED cho Evidence Storage)_. |

---

## 2. Sơ đồ Deployment Diagram (Mermaid)

```mermaid
flowchart TB
    %% ==================== CLIENT TIER ====================
    subgraph ClientTier["Client Environment"]
        Client["Trình duyệt Người dùng\n(Desktop / Mobile Web Browser)"]
    end

    %% ==================== DOCKER HOST ====================
    subgraph DockerHost["Docker Host (docker-compose.yml | Network: arenahub-net)"]
        Nginx["Nginx Reverse Proxy\n(Container: arenahub-nginx)\nPort 80 / 443 | Routing & WS Upgrade"]

        subgraph AppTier["Application Containers"]
            Frontend["Frontend SPA\n(Container: arenahub-frontend)\nReact + TypeScript + Tailwind CSS"]
            Backend["Backend Modular Monolith\n(Container: arenahub-backend)\nJava 21 + Spring Boot 3.x | Port 8080\nREST API + WebSocket (STOMP)"]
        end

        subgraph DataTier["Data & Cache Containers"]
            Postgres[("PostgreSQL Database\n(Container: arenahub-postgres)\nPort 5432 | Single Source of Truth")]
            Redis[("Redis Cache / Pub-Sub\n(Container: arenahub-redis)\nPort 6379 | Optional Cache")]
        end

        subgraph StorageTier["Persistent Storage (Docker Volumes)"]
            PgVolume[("Volume: pg_data\n/var/lib/postgresql/data")]
            RedisVolume[("Volume: redis_data\n/data")]
            EvidenceVolume[("Volume: evidence_data\n/app/uploads/evidence")]
        end
    end

    %% ==================== CONNECTIONS ====================
    Client -->|"HTTP / HTTPS (Port 80/443)"| Nginx
    Client <-.->|"WS / WSS (STOMP Real-time)"| Nginx

    Nginx -->|"Static Assets (/)"| Frontend
    Nginx -->|"REST API (/api/v1/*)"| Backend
    Nginx <-.->|"WebSocket Upgrade (/ws/*)"| Backend

    Backend -->|"JDBC / TCP (Port 5432)\nACID Transactions & Migration"| Postgres
    Backend <-.->|"RESP / TCP (Port 6379)\nCache & Pub-Sub (Proposed)"| Redis
    Backend -->|"File I/O Mount\n1-3 ảnh bằng chứng (<= 5MB)"| EvidenceVolume

    Postgres ---|"Persistent Mount"| PgVolume
    Redis ---|"Persistent Mount"| RedisVolume
```
