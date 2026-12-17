# web-dev-slot-1
Open Source Code Camp web-dev slot #1. Open a 'slot-allocation' PR to claim maintainer access.

## Slot Allocation Proposal

- [x] `slot-allocation` — Claim this slot and become maintainer

**Thumbnail:** https://placehold.co/1200x630/png

**Tech:** Node.js, Express, MongoDB, TypeScript (React dashboard optional)

**Help needed:** Contributors can help with REST endpoints, click analytics, security and abuse prevention, tests, API docs, Docker/CI, and a React dashboard.

**Describe what you are building:**

LinkSnap is a self-hosted, privacy-friendly URL shortener with click analytics — a free, open-source alternative to Bitly.

**What it does**
- Shorten a URL with an optional custom slug (collision-safe base62 IDs)
- `GET /:slug` returns a `302` redirect and records the click
- Per-link analytics: total clicks, unique visitors, referrer, country (IP → geo), device/user-agent, and clicks over time
- Auth + API keys so users only manage their own links

**Security and abuse prevention**
- Destination validation and internal-IP/SSRF blocking
- Rate-limited link creation
- Safe redirects (no open-redirect misuse)

**Extras**
- Link expiry, password-protected links, QR codes
- Redis caching for hot slugs
- React dashboard and a public stats page

**Stack:** Node.js, Express, MongoDB (Mongoose), JWT + bcrypt, Zod/Joi validation; Jest + Supertest + mongodb-memory-server for tests; Docker + GitHub Actions for CI.

**Where contributors can help**
- REST endpoints (links, redirects, stats, auth)
- Request validation and automated tests
- Pagination, search, and analytics aggregation
- OpenAPI/Swagger docs
- Docker and CI setup
- React dashboard and public stats page
