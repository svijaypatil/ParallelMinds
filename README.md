# ParallelMinds

![Project Status](https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)

ParallelMinds is a full-stack mental-health community platform that connects people into hyperlocal **Support Circles** based on clinical assessments (**PHQ-9** and **GAD-7**), shared interests, life transitions, and geographic proximity. Instead of random social feeds, a PostgreSQL + PostGIS matching engine places users into small, compatible groups (within 50 km) with AES-256-GCM encrypted real-time chat, live Redis presence tracking, and curated local events.

The application consists of two full-stack portals backed by shared infrastructure:
* **Client Portal (`client/`)** — Clinical onboarding, automated group placement, encrypted real-time group chat, matched event discovery, event feedback, and support ticketing.
* **Admin Portal (`admin/`)** — Platform metrics, group & chat moderation, event hosting with automated group matching and real-time broadcasts, support ticket resolution, and account management.

---

## Table of Contents

* [Key Features](#key-features)
* [Tech Stack](#tech-stack)
* [System Architecture](#system-architecture)
* [Core Engineering Deep Dive](#core-engineering-deep-dive)
  * [PostGIS Spatial Matching Engines](#1-postgis-spatial-matching-engines)
  * [AES-256-GCM Chat Encryption](#2-aes-256-gcm-chat-encryption-at-rest)
  * [Redis Pipelined TTL Presence](#3-redis-pipelined-ttl-presence)
  * [Transactional Concurrency Control](#4-transactional-concurrency-control)
  * [MongoDB to PostgreSQL Migration](#5-architectural-evolution-mongodb--postgresql)
* [Performance & Benchmarks](#performance--benchmarks)
* [Project Structure](#project-structure)
* [Getting Started](#getting-started)
* [Contact](#contact)

---

## Key Features

### Client Portal
* **Authentication & Onboarding Flow:** Custom JWT authentication stored in `httpOnly`, `sameSite: 'strict'` cookies. Protected routes verify onboarding status via `/api/auth/authorized`, guiding new users through registration and a mandatory **PHQ-9 / GAD-7**, interests, and life-transitions assessment before entering the platform.
* **Automated Support Circles:** On login, ungrouped users are automatically matched to the highest-scoring open group within 50 km—or placed into a newly provisioned group centered on their location.
* **Encrypted Real-Time Chat:** Socket.io rooms (`/community` namespace, keyed by `groupId`) with AES-256-GCM encryption at rest, live Redis online member counts, and a Group Info drawer showing members, join date, shared interests, and matched event count.
* **Hyperlocal Events & Feedback:** Browse matched upcoming, joined, and completed events with tag/type filters and sorting, RSVP (`join` / `leave`), and submit 1–5 star feedback after attending.
* **Support Ticketing:** Submit categorized queries to administrators and track ticket status and responses.

### Admin Portal
* **Dashboard & Activity Logs:** Overview metrics (registered users, ongoing events, completed events) alongside daily system activity logs.
* **Group & Chat Moderation:** Paginated group explorer with open/closed filtering, member/event counts, and decrypted chat inspection.
* **Event Hosting & Auto-Broadcast:** Create and list upcoming/past events. Hosting an event runs PostGIS group matching and broadcasts real-time `system` event alerts directly into matched group chat rooms via Socket.io.
* **Support & Account Management:** Paginated Open/Closed support ticket queue with response/close workflows, plus paginated user and admin account search and deletion.

---

## Tech Stack

**Backend & Data**  
![Bun](https://img.shields.io/badge/Bun-000000?style=for-the-badge&logo=bun&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-43853D?style=for-the-badge&logo=node.js&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-404D59?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![PostGIS](https://img.shields.io/badge/PostGIS-2E7D32?style=for-the-badge)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)
![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socket.io&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=JSON%20web%20tokens&logoColor=white)

**Frontend**  
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![TanStack Query](https://img.shields.io/badge/TanStack_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white)
![Zustand](https://img.shields.io/badge/Zustand-443E38?style=for-the-badge)

**Infrastructure & Geocoding**  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![GeoApify](https://img.shields.io/badge/GeoApify-0077B6?style=for-the-badge)

---

## System Architecture

```plaintext
                          +------------------------------------+
                          |        External API: GeoApify      |
                          |   (Address Autocomplete & Geocode) |
                          +--------+------------------+--------+
                                   ^                  ^
                                   |                  |
   +-------------------------------+---+          +---+-------------------------------+
   |       CLIENT PORTAL (Docker)      |          |       ADMIN PORTAL (Docker)       |
   |   React + Vite  (client-web:5174) |          |   React + Vite  (admin-web:5173)  |
   +--------+--------------------+-----+          +-----+--------------------+--------+
            |                    |                      |                    |
   HTTP/JWT |       Socket.io    |                      | Socket.io          | HTTP
   Cookies  |     (/community)   |                      | (Event Alerts)     |
            v                    v                      v                    v
   +--------+--------------------+----------------------+---+     +----------+--------+
   |           CLIENT API (Docker: client-api:4002)         |     |     ADMIN API     |
   |   Express 5 + Socket.io + AES-256-GCM + Matching SQL   |     | (admin-api:4001)  |
   +------------------+-------------------+-----------------+     +---------+---------+
                      |                   |                                 |
         Pipelines /  |                   | SQL + PostGIS                   | SQL + PostGIS
         15s TTL Keys |                   | (ST_DWithin, GIST)              | (CTE Matching)
                      v                   v                                 v
             +--------+-------+   +-------+---------------------------------+-------+
             |     Redis      |   |            PostgreSQL 15 + PostGIS              |
             |  (redis:6379)  |   |                   (db:5432)                     |
             | Online Presence|   |  Users, Groups, Events, Encrypted Chats, Logs   |
             +----------------+   +------------------------+------------------------+
                                                           ^
                                                           |
                                                  +--------+--------+
                                                  |     pgAdmin     |
                                                  | (pgadmin:5050)  |
                                                  +-----------------+
```

---

## Core Engineering Deep Dive

### 1. PostGIS Spatial Matching Engines

Address inputs on both portals are resolved to `[Longitude, Latitude]` via **GeoApify** autocomplete and stored in PostgreSQL as `GEOGRAPHY(POINT, 4326)` columns backed by **GIST spatial indexes** (`idx_users_location`, `idx_groups_centroid`, `idx_events_location`). Matching runs directly inside the database across two complementary engines:

#### User → Support Group Matching (`client/backend/services/matching.js`)
Filters open groups with available capacity within **50 km** via `ST_DWithin`, then ranks candidates by a 4-factor weighted compatibility score:

$$Score = 0.3 \cdot \left(1 - \frac{|\text{avg\_phq} - \text{user\_phq}|}{27}\right) + 0.2 \cdot \left(1 - \frac{|\text{avg\_gad} - \text{user\_gad}|}{21}\right) + 0.2 \cdot \frac{|I_{\text{group}} \cap I_{\text{user}}|}{5} + 0.3 \cdot |L_{\text{group}} \cap L_{\text{user}}|$$

```sql
SELECT id,
(
    ($1 * (1 - (ABS(avg_phq_score - $2) / 27.0))) +
    ($3 * (1 - (ABS(avg_gad_score - $4) / 21.0))) +
    ($5 * (cardinality(ARRAY(SELECT UNNEST(shared_interests) INTERSECT SELECT UNNEST($6::text[]))) / 5.0)) +
    ($7 * (cardinality(ARRAY(SELECT UNNEST(common_life_transitions) INTERSECT SELECT UNNEST($8::text[]))) / 1.0))
) AS compatibility_score
FROM groups
WHERE ST_DWithin(centroid, ST_SetSRID(ST_MakePoint($9, $10), 4326), $11)
  AND current_size < max_size
  AND is_open = true
ORDER BY compatibility_score DESC
LIMIT 1;
```

#### Event → Support Groups Matching (`admin/backend/controllers/eventController.js`)
When an admin hosts an event, a SQL **CTE** (`candidates` → `scored_groups`) filters groups within 50 km, computes **Jaccard Similarity** on interest and life-transition arrays alongside clinical severity range overlap, applies event-type-specific weights (`EVENT_TYPE_WEIGHTS`), and inserts all groups scoring $\ge 0.40$ directly into `event_recommendations`.

### 2. AES-256-GCM Chat Encryption at Rest
Because group chat messages contain sensitive mental-health conversations, messages are encrypted before persistence using Node's `crypto` module (`aes-256-gcm` with a 32-byte `ENCRYPTION_KEY`):
* A fresh random **IV** is generated per message, storing `{ iv, encrypted_payload, auth_tag }` in `group_chat_messages`.
* Decryption verifies the GCM authentication tag (`setAuthTag`) on read to guarantee both confidentiality and integrity.

### 3. Redis Pipelined TTL Presence
Live online member counts per support group are tracked without database writes or background cleanup cron jobs:
* Connected clients emit a Socket.io `heartbeat` every **10 seconds**.
* `handleHeartBeat` uses an `ioredis` **pipeline** to add the user to a group Set (`SADD group:{groupId}:online {userId}`) and refresh a **15-second self-expiring TTL** key (`SET user:{userId}:status "online" EX 15`).
* `getOnlineUserCount` pipelines `EXISTS` checks across set members and lazily prunes expired users via `SREM`, keeping counts accurate even on abrupt disconnects.

### 4. Transactional Concurrency Control
Group placement on login runs inside an explicit PostgreSQL transaction (`BEGIN` / `COMMIT` / `ROLLBACK`). Updating group averages and member count uses an atomic conditional guard:
```sql
WHERE id = $5 AND current_size < max_size AND is_open = true
```
If concurrent logins compete for the final slot in a group, the losing transaction rolls back cleanly and returns `409 Conflict` instead of overfilling the group.

### 5. Architectural Evolution: MongoDB → PostgreSQL
ParallelMinds originally started on MongoDB, then migrated to PostgreSQL + PostGIS for three reasons:
* **Referential Integrity & Schema Guarantees:** Foreign Keys (`ON DELETE CASCADE` / `ON DELETE SET NULL`), custom `ENUM` types (`severity_enum`, `event_category_enum`, `message_type_enum`, `support_ticket_status`, `log_event_enum`), `UNIQUE` / `CHECK` constraints (`rating >= 1 AND rating <= 5`), and an `AFTER INSERT` trigger (`delete_old_logs`) for daily log retention.
* **Query Consolidation:** Multi-collection lookups were replaced by indexed `JOIN`s, `EXISTS` subqueries, and `Promise.all` parallel queries.
* **Database-Level Matching:** Moving spatial filtering and scoring out of an $O(N)$ JavaScript loop in Node.js into GIST-indexed PostGIS queries reduced matching latency by **27.8×**.

---

## Performance & Benchmarks

Benchmarked against **PostgreSQL 15 + PostGIS 3.3** and **Redis 7** on **10,000 synthetic support groups** distributed across 20 cities (238 groups within the 50 km query radius):

| Workload | Metric | Result | Notes |
| :--- | :--- | :--- | :--- |
| **User → Group Matching (App-Layer JS)** | p50 / p95 (100 runs) | **101.61 ms / 118.28 ms** | Full fetch into Node.js + Haversine & weighted scoring in JS |
| **User → Group Matching (PostGIS SQL)** | p50 / p95 (100 runs) | **3.66 ms / 5.61 ms** | **27.8× faster (96.4% lower latency)** via GIST index |
| **Event → Groups CTE Matching + Insert** | p50 / p95 (50 runs) | **7.15 ms / 9.97 ms** | Matches 37 eligible groups & inserts into `event_recommendations` |
| **AES-256-GCM Chat Encrypt + Decrypt** | Avg / Throughput (10k msgs) | **19.93 µs / 50,170 ops/sec** | ~120-byte messages with per-message random IV & GCM auth tag |
| **Redis Presence: `handleHeartBeat`** | p50 / p95 (500 runs) | **0.75 ms / 1.34 ms** | Pipelined `SADD` + `SET EX 15` |
| **Redis Presence: `getOnlineUserCount`** | p50 / p95 (500 runs) | **1.53 ms / 2.15 ms** | `SMEMBERS` + 10× pipelined `EXISTS` checks (10-member group) |

**Query Plan (`EXPLAIN (ANALYZE, BUFFERS)` on `matchGroupSQL`):**
* `Bitmap Index Scan on idx_groups_centroid` (GIST R-Tree) pruned **96.6%** of the table in **0.12 ms**, scanning only 338 bounding-box candidates out of 10,000 rows before exact 50 km filtering (238 rows).
* Ranked the top candidate via `top-N heapsort` in **25 kB** of memory (`Planning Time: 0.45 ms`, `Execution Time: 4.12 ms`).

---

## Project Structure

```text
ParallelMinds/
├── client/
│   ├── backend/          # Client Express API, Socket.io chat, Redis presence, PostGIS user matching
│   └── frontend/         # Client React + Vite + Tailwind app
├── admin/
│   ├── backend/          # Admin Express API, PostGIS event matching, moderation & support endpoints
│   └── frontend/         # Admin React + Vite + Tailwind app
├── config_templates/
│   ├── init_schema.sql           # PostgreSQL + PostGIS schema, ENUMs, GIST indexes & triggers
│   ├── env_examples.md           # Sample environment variables for all services
│   └── docker-compose_example.md # Standalone infrastructure-only Compose reference
└── docker-compose.yml    # Multi-container orchestration (db, redis, pgadmin, APIs, frontends)
```

---

## Getting Started

### Prerequisites

* **Docker** & **Docker Compose**
* *(Optional, for running without Docker)* **Bun** and **Node.js**

### Run with Docker

1. **Clone the repository**
   ```bash
   git clone https://github.com/CodeDevvv/ParallelMinds
   cd ParallelMinds
   ```

2. **Configure environment variables**
   Create a `.env` file in the project root with your database credentials, `JWT_SECRET_KEY`, 32-byte hex `ENCRYPTION_KEY`, `PGADMIN_DEFAULT_EMAIL`/`PASSWORD`, and `VITE_GEOAPIFY_API_KEY`. See `config_templates/env_examples.md` for reference values and key generation commands.

3. **Start all services**
   ```bash
   docker compose up --build -d
   ```

   | Service | Purpose | Default URL / Port |
   | :--- | :--- | :--- |
   | `client-web` | Client Portal Frontend | `http://localhost:5174` |
   | `client-api` | Client Backend + Socket.io | `http://localhost:4002` |
   | `admin-web` | Admin Portal Frontend | `http://localhost:5173` |
   | `admin-api` | Admin Backend | `http://localhost:4001` |
   | `db` | PostgreSQL 15 + PostGIS | `localhost:5432` |
   | `redis` | Redis (Presence Heartbeats) | `localhost:6379` |
   | `pgadmin` | Database GUI | `http://localhost:5050` |

4. **Initialize the database schema**
   Open pgAdmin at `http://localhost:5050` (or connect via `psql`) and execute `config_templates/init_schema.sql` against the `parallelminds` database to create the PostGIS extension, tables, ENUMs, GIST indexes, and log-cleanup trigger.

### Run Locally Without Docker (Optional)
Start `db` and `redis` via Docker, then launch each service in its own terminal:
```bash
# Client Backend                # Client Frontend
cd client/backend               cd client/frontend
bun install && bun run server   bun install && bun run dev

# Admin Backend                 # Admin Frontend
cd admin/backend                cd admin/frontend
bun install && bun run server   bun install && bun run dev
```