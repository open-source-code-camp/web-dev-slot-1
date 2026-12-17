# LinkSnap
![LinkSnap thumbnail](https://res.cloudinary.com/w3xddy0q/image/upload/v1797526036/LinkSnap.png)

A self-hosted, privacy-friendly URL shortener with click analytics — a free, open-source alternative to Bitly.

Status: early development. This repository was claimed through Open Source Code Camp web-dev slot #1; the API scaffold is the next milestone.

## Why

Hosted shorteners own your links, your click data, and your visitors' IP addresses. LinkSnap runs on your own server: you keep the redirects, the analytics, and the data, and visitors are not handed to a third party.

## Features

Shortening
- Create a short link with an optional custom slug, using collision-safe base62 IDs
- `GET /:slug` returns a `302` redirect and records the click
- Link expiry and password-protected links

Analytics
- Total clicks, unique visitors, and clicks over time per link
- Referrer, country (IP to geo), and device/user-agent breakdowns
- Public stats page for links you choose to publish

Access control
- Accounts with JWT sessions, plus API keys for programmatic use
- Users can only read and manage their own links

Security and abuse prevention
- Destination validation and internal-IP/SSRF blocking
- Rate-limited link creation
- Safe redirects, so the service cannot be used as an open redirect

## Stack

- Node.js and Express
- MongoDB with Mongoose
- JWT and bcrypt for auth, Zod or Joi for request validation
- Jest, Supertest, and mongodb-memory-server for tests
- Redis for caching hot slugs (optional)
- Docker and GitHub Actions for CI
- React dashboard and public stats page (optional, later milestone)

## Roadmap

- [ ] Scaffold the Express app, config, and error handling
- [ ] Link model, creation endpoint, and base62 slug generation
- [ ] Redirect handler with click recording
- [ ] Analytics aggregation endpoints
- [ ] Auth, API keys, and per-link ownership
- [ ] SSRF and open-redirect protections with tests
- [ ] Dockerfile, Compose file, and CI pipeline
- [ ] OpenAPI specification
- [ ] React dashboard and public stats page

## Contributing

Help is welcome on any roadmap item. Good starting points:

- REST endpoints for links, redirects, stats, and auth
- Request validation and automated tests
- Pagination, search, and analytics aggregation
- OpenAPI/Swagger documentation
- Docker and CI setup
- React dashboard and the public stats page

Open an issue describing what you want to work on before sending a pull request, keep changes focused, and include tests for behaviour changes.

## Camp metadata

- Maintainer: [@EPIC-555](https://github.com/EPIC-555)
- Slot: Open Source Code Camp web-dev slot #1
-Thumbnail: ![LinkSnap thumbnail]([LinkSnap.png](https://res.cloudinary.com/w3xddy0q/image/upload/v1797526036/LinkSnap.png)
- Tech: Node.js, Express, MongoDB, TypeScript (React dashboard optional)

## License

Not chosen yet. A license will be added before the first public release.
