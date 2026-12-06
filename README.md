<div align="center">

# HomeSpace News Service

**News and announcements with an admin editor and S3 media.**

**English** · [Tiếng Việt](README.vi.md)

![NestJS 12](https://img.shields.io/badge/NestJS%2012-2563eb?style=flat-square) ![TypeScript](https://img.shields.io/badge/TypeScript-2563eb?style=flat-square) ![MongoDB](https://img.shields.io/badge/MongoDB-2563eb?style=flat-square) ![AWS S3](https://img.shields.io/badge/AWS%20S3-2563eb?style=flat-square) ![Kafka](https://img.shields.io/badge/Kafka-2563eb?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/homespace-platform/hs-news-service?style=flat-square&label=last%20commit) ![Commits](https://img.shields.io/github/commit-activity/t/homespace-platform/hs-news-service?style=flat-square&label=commits) [![CI](https://img.shields.io/github/actions/workflow/status/homespace-platform/hs-news-service/publish-image.yml?style=flat-square&label=build)](https://github.com/homespace-platform/hs-news-service/actions)

</div>

---

## Overview

Independent news domain (`homespace_news` in MongoDB, port `8083`). Admins author articles and upload media; the public reads published articles by slug. Publishing emits events that Core expands into per-user notifications.

## Key features

- **Public API** — list and read published articles.
- **Admin API** — create, update, delete and publish (ADMIN only).
- **Media uploads** — presigned S3 upload with completion check.
- **Events** — publishes news events to Kafka with a dead-letter topic.

## Role in the platform

| | |
|---|---|
| **Port / endpoint** | `8083` |
| **Depends on** | MongoDB, Kafka, AWS S3, Eureka |
| **Used by** | Web, Mobile and Admin via the gateway |
| **Deployment** | Docker image → Dokploy Application |

### Architecture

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

## Tech stack

| Layer | Technology |
|---|---|
| Language | TypeScript 6, Node.js ≥ 22 |
| Framework | NestJS 12 |
| Data | MongoDB (Mongoose), Kafka |
| Storage | AWS S3 |

## Getting started

**Prerequisites:** Node.js ≥ 22, MongoDB and Kafka from `hs-infra`.

**Run locally**

```bash
cp .env.example .env.dev
npm install
npm run start:dev
```

**Test and build**

```bash
npm test
```

## Configuration

See `.env.example`: MongoDB, Eureka, S3, Kafka topics (`KAFKA_NEWS_TOPIC`, `KAFKA_NEWS_DLT_TOPIC`). Admin endpoints rely on the gateway's verified `X-User-*` headers and require role `ADMIN`.

## Project structure

| Path | Description |
|---|---|
| `src/` | NestJS modules |
| `test/` | Tests |
| `deploy/` | Dokploy deployment guide |

## Documentation

- [Dokploy deployment](deploy/dokploy.md)
- [Original development notes](docs/DEV_NOTES.md)

## Related repositories

[`hs-notification-service`](https://github.com/homespace-platform/hs-notification-service) · [`hs-core-api`](https://github.com/homespace-platform/hs-core-api) · [`hs-admin-portal`](https://github.com/homespace-platform/hs-admin-portal)

---

<div align="center">

Part of **[HomeSpace Platform](https://github.com/homespace-platform)**

</div>
