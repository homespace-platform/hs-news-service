<div align="center">

# HomeSpace News Service

**Tin tức và thông báo chung với trình soạn thảo cho admin và media trên S3.**

**Tiếng Việt** · [English](README.md)

![NestJS 12](https://img.shields.io/badge/NestJS%2012-2563eb?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-2563eb?style=flat-square) ![MongoDB](https://img.shields.io/badge/MongoDB-2563eb?style=flat-square) ![AWS S3](https://img.shields.io/badge/AWS%20S3-2563eb?style=flat-square) ![Kafka](https://img.shields.io/badge/Kafka-2563eb?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/homespace-platform/hs-news-service?style=flat-square&label=last%20commit) ![Commits](https://img.shields.io/github/commit-activity/t/homespace-platform/hs-news-service?style=flat-square&label=commits) [![CI](https://img.shields.io/github/actions/workflow/status/homespace-platform/hs-news-service/publish-image.yml?style=flat-square&label=build)](https://github.com/homespace-platform/hs-news-service/actions)

</div>

---

## Tổng quan

Miền tin tức độc lập (MongoDB `homespace_news`, cổng `8083`). Admin soạn bài và tải media; người dùng đọc bài đã xuất bản theo slug. Khi xuất bản, sự kiện được Core mở rộng thành thông báo cho từng người dùng.

## Tính năng chính

- **API công khai** — danh sách và đọc bài đã xuất bản.
- **API admin** — tạo, sửa, xóa, xuất bản (chỉ ADMIN).
- **Upload media** — presigned S3 kèm bước xác nhận hoàn tất.
- **Sự kiện** — gửi sự kiện tin tức sang Kafka có topic dead-letter.

## Vai trò trong hệ thống

| | |
|---|---|
| **Cổng / điểm truy cập** | `8083` |
| **Phụ thuộc** | MongoDB, Kafka, AWS S3, Eureka |
| **Được dùng bởi** | Web, Mobile and Admin via the gateway |
| **Triển khai** | Docker image → Dokploy Application |

### Kiến trúc

```mermaid
flowchart LR
    web["Web<br/>Next.js"] & mobile["Mobile<br/>Expo"] & admin["Admin<br/>React + Vite"] --> gw["API Gateway<br/>:8080"]
    gw --> core["Core API<br/>:8081"] & ai["AI Service<br/>:8084"] & chat["Chat<br/>:8082"] & news["News<br/>:8083"] & notif["Notification<br/>:8085"]
    gw -. discovery .-> eureka["Discovery<br/>:8761"]
    kc["Keycloak"] -. JWT .-> gw
    core --> pg[("PostgreSQL")] & redis[("Redis")]
    core --> chain["Smart contracts<br/>Sepolia"]
    ai --> pgv[("pgvector")] & mongo[("MongoDB")]
    ai -. price model .- ml["Machine learning lab"]
    chat & news & notif --> mongo
    core & chat & news & kc --> kafka{{"Kafka"}} --> notif
    classDef cur fill:#2563eb,stroke:#1e3a8a,color:#fff,stroke-width:3px
    class news cur
```

## Công nghệ

| Hạng mục | Công nghệ |
|---|---|
| Language | TypeScript 6, Node.js ≥ 22 |
| Framework | NestJS 12 |
| Data | MongoDB (Mongoose), Kafka |
| Storage | AWS S3 |

## Bắt đầu

**Yêu cầu:** Node.js ≥ 22, MongoDB và Kafka từ `hs-infra`.

**Chạy local**

```bash
cp .env.example .env.dev
npm install
npm run start:dev
```

**Kiểm thử và build**

```bash
npm test
```

## Cấu hình

Xem `.env.example`: MongoDB, Eureka, S3, topic Kafka (`KAFKA_NEWS_TOPIC`, `KAFKA_NEWS_DLT_TOPIC`). Endpoint admin dựa vào header `X-User-*` đã được gateway xác thực và yêu cầu role `ADMIN`.

## Cấu trúc thư mục

| Đường dẫn | Mô tả |
|---|---|
| `src/` | Các module NestJS |
| `test/` | Test |
| `deploy/` | Hướng dẫn triển khai Dokploy |

## Tài liệu

- [Triển khai Dokploy](deploy/dokploy.md)
- [Ghi chú phát triển gốc](docs/DEV_NOTES.md)

## Repo liên quan

[`hs-notification-service`](https://github.com/homespace-platform/hs-notification-service) · [`hs-core-api`](https://github.com/homespace-platform/hs-core-api) · [`hs-admin-portal`](https://github.com/homespace-platform/hs-admin-portal)

---

<div align="center">

Thuộc **[Nền tảng HomeSpace](https://github.com/homespace-platform)**

</div>
