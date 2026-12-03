# URL Shortener System Design

| | |
|---|---|
| **Category** | System Design & Kubernetes |
| **Status** | ✅ Completed |
| **Repo** | [nextwork-url-shortener-system-design](https://github.com/SFitz911/nextwork-url-shortener-system-design) |
| **Original NextWork guide** | [nextwork.ai](https://nextwork.ai/projects/02a35a5b-1d8b-43ee-9982-6ceef44145e5) |
| **Proof** | [my NextWork write-up](https://nextwork.ai/build_a_rag_api_with_fastapi_sfitz9111/docs/02a35a5b-1d8b-43ee-9982-6ceef44145e5) |

!!! note "Learning project"
    Practice work following a NextWork guide, separate from my production projects.

> 📚 **NextWork learning project.** This is a practice project I built while working through NextWork's
> [URL Shortener System Design](https://nextwork.ai/projects/02a35a5b-1d8b-43ee-9982-6ceef44145e5) guide.
> It is part of my **Learning** portfolio and is fully separate from my production projects.

**Category:** Learning › System Design & Kubernetes
**Status:** ✅ Completed. Every step in the guide, plus the secret mission (rate limiting), was built and tested end to end on Docker. See [Test evidence](#test-evidence).

**Proof:** [my write-up of this project on NextWork](https://nextwork.ai/build_a_rag_api_with_fastapi_sfitz9111/docs/02a35a5b-1d8b-43ee-9982-6ceef44145e5)

## Overview

A URL shortener turns a long link into a short code (`http://localhost:5000/1`) that redirects back to the original.
This project builds one as a small distributed system of three services orchestrated with Docker Compose:

| Service | Image | Role |
|---|---|---|
| `web` | `python:3.12-slim` + Flask | REST API: `POST /shorten`, `GET /<code>` (302 redirect), `GET /health` |
| `db` | `postgres:16-alpine` | Source of truth. An auto-increment ID is Base62-encoded into the short code |
| `redis` | `redis:7-alpine` | Cache-aside lookups for fast redirects, plus fixed-window rate-limit counters |

```mermaid
flowchart LR
  C[Client] -- POST /shorten --> W[Flask API]
  W -- INSERT ... RETURNING id --> P[(PostgreSQL)]
  W -- SET code=url --> R[(Redis)]
  C -- GET /code --> W
  W -- 1. GET code --> R
  W -- 2. on miss: SELECT by id --> P
  W -- 3. SET code=url --> R
  W -- 302 Location --> C
```

## Skills & tools

System design fundamentals, REST API design, Base62 encoding, the cache-aside pattern, rate limiting,
health checks, Docker, Docker Compose, Python/Flask, PostgreSQL, Redis, and bash end-to-end testing.

## What I built

- `app/app.py`: Flask API with Base62 encode/decode, cache-aside redirects that log `CACHE HIT` or `CACHE MISS`, and health checks that verify Redis and Postgres.
- **Secret mission:** a Redis `INCR` + `EXPIRE` fixed-window rate limiter on `POST /shorten`. The default is 10 requests per 60 s per client IP, and it returns `429` with `Retry-After`.
- Hardening beyond the guide:
  - URL validation (only absolute `http(s)` URLs are accepted).
  - Short-code validation, so out-of-range codes return 404 instead of a database error.
  - Transactional inserts.
  - Rate limiting keyed on the peer address, so clients can't bypass it by spoofing `X-Forwarded-For`.
- `docker-compose.yml`: three services with `pg_isready` and `redis-cli ping` health checks and `depends_on: service_healthy`.
- `docker-compose.hostnet.yml`: an optional override that runs the stack on the host network. I added it because my build sandbox's firewall drops container-to-container bridge traffic.
- `tests/test_base62.py`: pytest unit tests for encoding and validation.
- `tests/e2e.sh`: an end-to-end script that drives the running stack. It covers shorten, the 302 redirect, cache hit, flush, DB fallback, cache re-population, 404, 400, and the 429 rate limit.

## Steps (following the NextWork guide)

1. **Set up the environment:** terminal, Docker, and a code editor; create `url-shortener/app`.
2. **Create the architecture:** `docker-compose.yml`, `app/Dockerfile`, `app/requirements.txt`, and `app/init.sql` (the `urls` table).
3. **Build the shortener logic:** Base62 encoding, `POST /shorten`, `GET /<short_code>` with cache-aside, and `/health`.
4. **Launch and verify:** `docker compose up --build -d`, `docker compose ps`, and `curl /health`.
5. **Test and observe:** create links, inspect the 302 with `curl -I`, `FLUSHALL` Redis to force a cache miss, and watch it re-populate.
6. **Secret mission:** add Redis-backed rate limiting.
7. **Clean up:** `docker compose down -v`.

## How to run

```bash
docker compose up --build -d
curl http://localhost:5000/health
curl -X POST http://localhost:5000/shorten -H "Content-Type: application/json" -d '{"url": "https://www.google.com"}'
curl -I http://localhost:5000/1          # 302 -> https://www.google.com
docker compose logs web --tail 5         # CACHE HIT / CACHE MISS
./tests/e2e.sh                           # full end-to-end check
docker compose down -v                   # clean up (deletes the DB volume)
```

If containers can't reach each other on your Docker bridge network, use the host-network override instead:

```bash
docker compose -f docker-compose.yml -f docker-compose.hostnet.yml up --build -d
DC="docker compose -f docker-compose.yml -f docker-compose.hostnet.yml" ./tests/e2e.sh
```

Unit tests: `pip install flask redis psycopg2-binary pytest && pytest -q tests`

Configuration lives in environment variables (see `.env.example`): `RATE_LIMIT`, `RATE_WINDOW_SECONDS`, `BASE_URL`, and `POSTGRES_PASSWORD`.
The defaults are local development values only.

## Test evidence

Run on 2026-12-02 with Docker 26.1 and Compose v2.30:

- [`docs/e2e-run.txt`](https://github.com/SFitz911/nextwork-url-shortener-system-design/blob/main/docs/e2e-run.txt): all 11 end-to-end checks passed, including the 429 rate limit.
- [`docs/unit-tests.txt`](https://github.com/SFitz911/nextwork-url-shortener-system-design/blob/main/docs/unit-tests.txt): 3 pytest tests passed.
- [`docs/sample-web-logs.txt`](https://github.com/SFitz911/nextwork-url-shortener-system-design/blob/main/docs/sample-web-logs.txt): Flask logs showing `CACHE HIT`, then `CACHE MISS - querying database`.

Environment note: in my build sandbox the default bridge network dropped container-to-container traffic because of a host firewall policy.
So the recorded run used `docker-compose.hostnet.yml`. The images, health checks, services and application code are the same either way.

## Design notes (interview talking points)

- **302 vs 301:** 302 keeps every click going through the server, so you keep analytics. 301 is cached by browsers, which is faster but you lose that visibility.
- **Cache-aside vs write-through:** cache-aside is simpler and resilient to cache loss, but entries can go stale. Write-through keeps the cache in sync at the cost of slower writes.
- **Base62 of the DB ID:** codes are short and collision-free, but they are guessable and sequential. Hashing, a random salt, or a distributed ID generator (Snowflake) fixes that at scale.
- **Scaling ideas:** read replicas, Redis TTL and LRU eviction, horizontal API replicas behind a load balancer, a sliding-window or token-bucket limiter, and async click analytics.

---
Original project: <https://nextwork.ai/projects/02a35a5b-1d8b-43ee-9982-6ceef44145e5> · Part of my NextWork Learning portfolio.
