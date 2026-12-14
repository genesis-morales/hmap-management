# HMAP | Hotel Management and Reservations

HMAP is a Spanish-language web application for Hotel Manuel Antonio Park. It brings room availability, guest reservations, and front-desk operations into one system. Génesis Morales developed it as the final project for the Computer Engineering program at Universidad Estatal a Distancia (UNED), Costa Rica.

## What HMAP does

| Area | Features |
| --- | --- |
| Public site | Browse the hotel and room catalog. Search availability by dates and guest count. |
| Guest portal | Register, sign in, recover access, update a profile, and create or manage reservations within the booking policy. |
| Reception | View occupancy and the reservation calendar, make manual bookings, confirm bookings, record check-in and check-out, and manage room inventory. |
| Administration | Create and edit accounts, assign roles, and activate or deactivate users. Administrators also have access to reception. |
| Notifications | Send password recovery and reservation emails through SMTP. |

## Architecture

```mermaid
flowchart LR
    Guests["Guests and hotel staff"] --> Web["React web application"]
    Web -->|"REST / JSON with bearer JWT"| API["Spring Boot API"]
    API -->|"Spring Data JPA"| DB[("PostgreSQL")]
    API -->|"SMTP"| Mail["Mail service"]
    Web -->|"Room photos"| CDN["Optional image CDN"]
```

| Component | Technology | Repository |
| --- | --- | --- |
| Backend | Java 17, Spring Boot 3.2.5, Spring Security, Spring Data JPA, PostgreSQL, Flyway, and OpenAPI | [hmap-api](https://github.com/genesis-morales/hmap-api#readme) |
| Frontend | React 19, TypeScript 6, Vite 8, React Router 7, Ant Design 6, Sass, and Axios | [hmap-front](https://github.com/genesis-morales/hmap-front#readme) |
| Integration | Git submodules with pinned commits and a manual GitHub Actions review | [hmap-management](https://github.com/genesis-morales/hmap-management) |

### Access control and reservation consistency

Spring Security validates signed, expiring JWTs and checks that the account is active. The API enforces staff roles and ownership of guest reservations. It stores passwords as BCrypt hashes. The frontend uses route guards and keeps the bearer token in local storage.

Booking creation and date changes run in transactions. The API obtains a pessimistic write lock on the room, then checks for overlapping reservations before saving. The checkout date is exclusive, so another stay may start that day. Reservation conflicts return HTTP 409. The API validates check-in dates in the hotel’s `America/Costa_Rica` time zone.

## Run locally

Clone the integration repository to check out both components at the revisions recorded in Git.

```bash
git clone --recurse-submodules https://github.com/genesis-morales/hmap-management.git
cd hmap-management
```

1. Follow the [backend setup](https://github.com/genesis-morales/hmap-api#readme) in `backend/`. Use JDK 17, Maven, a dedicated local PostgreSQL database, and a generated `JWT_SECRET` of at least 32 bytes. The default development profile loads `.env` and runs Flyway at startup. The API listens on `http://localhost:8080` by default.
2. Follow the [frontend setup](https://github.com/genesis-morales/hmap-front#readme) in `frontend/`. Install the locked dependencies with `npm ci` and start Vite with `npm run dev`. Open `http://localhost:5173`. `VITE_API_URL` defaults to `http://localhost:8080`.

After pulling the integrator, run `git submodule update --init --recursive` to use the recorded revisions. The [submodule maintenance guide](docs/submodule-maintenance.md) explains how to review newer revisions.

## Testing

| Suite | Command and location | Requirements |
| --- | --- | --- |
| Maven | `mvn test` in `backend/` | JUnit and Mockito cover backend behavior. The Spring context test uses an isolated, in-memory H2 database. |
| Vitest API integration | `npm run test:api` in `frontend/` | A running loopback API with a disposable local PostgreSQL database and test accounts. |
| Playwright browser tests | `npm run e2e` in `frontend/` | Chromium and the isolated API. Playwright starts its own local Vite server. |

The component guides cover browser installation, fixture accounts, and the test environment variables. Integration and browser tests write data to their isolated database.

## Deployments

- Vercel hosts the web application. [Hotel Manuel Antonio Park](https://hmap-front.vercel.app/)
- The API is packaged with Docker for Render. [Render service definition](https://github.com/genesis-morales/hmap-api/blob/main/render.yaml) · [Render security checks](docs/render-security-check.md)

## Author and license

**Génesis Morales**, Computer Engineering, UNED, Costa Rica. [GitHub profile](https://github.com/genesis-morales)

The integration repository includes the [MIT license](LICENSE).
