# HMAP · Hotel Management and Reservations

HMAP is a web application for **Hotel Manuel Antonio Park**. It brings room availability, guest reservations and front-desk operations into one system. It was developed by Génesis Morales as the final graduation project for the Computer Engineering program at Universidad Estatal a Distancia (UNED), Costa Rica.

The project lets guests check room availability and manage their stays, gives hotel staff a shared view of reservations and room inventory, and enforces access and availability rules on the server.

## Functional modules

| Area | Implemented features |
| --- | --- |
| Public site | Hotel information, room catalog and availability search by dates and guest count. |
| Guest portal | Registration, sign-in and password recovery. Guests can manage their profile and create, view, edit or cancel their own reservations within policy. |
| Reception | Occupancy dashboard, reservation calendar and search, manual bookings, confirmation, check-in and check-out, plus room inventory and maintenance status. |
| Administration | User listing, creation, editing, role assignment and account activation or deactivation. Administrators can also use the reception tools. |
| Notifications | SMTP email for password recovery and reservation events. |

## Architecture

```mermaid
flowchart LR
    Users["Guests and hotel staff"] --> Web["React single-page application"]
    Web -->|"REST / JSON · bearer JWT"| API["Spring Boot API"]
    API -->|"Spring Data JPA"| DB[("PostgreSQL")]
    API -->|"SMTP"| Mail["Mail service"]
    Web -->|"Room images"| CDN["Image CDN (optional)"]
```

| Component | Technologies | Source |
| --- | --- | --- |
| Web | React 19, TypeScript, Vite, React Router, Ant Design, Sass and Axios | [hmap-front](https://github.com/genesis-morales/hmap-front) |
| API | Java 17, Spring Boot 3, Spring Security, Spring Data JPA, Spring Mail and springdoc OpenAPI | [hmap-api](https://github.com/genesis-morales/hmap-api) |
| Data | PostgreSQL and Flyway migrations | [Database migrations](https://github.com/genesis-morales/hmap-api/tree/main/src/main/resources/db/migration) |

### Authentication and access

Spring Security verifies signed, expiring JWTs sent as bearer tokens. The web client stores the token in local storage and uses route guards for navigation. The API applies role checks for reception and administration and ownership checks for guest reservations. Passwords are stored as BCrypt hashes. Password recovery uses expiring tokens that are marked as used after a successful reset.

### Reservation concurrency

Online and staff-created bookings and date changes run in transactions. The API locks the selected room row for writing, then checks for overlapping stays in blocking statuses before saving. The overlap test uses an exclusive checkout boundary, so one stay can start on the day another ends. Customer booking also checks for a repeated pending reservation, and a booking conflict returns HTTP 409. Check-in date validation uses the hotel’s `America/Costa_Rica` time zone.

## Run locally

Install Git, JDK 17, Maven, PostgreSQL and Node.js 22.13 or later in the 22.x line (or Node.js 24 LTS), with npm.

```bash
git clone --recurse-submodules https://github.com/genesis-morales/hmap-managment.git hmap-management
cd hmap-management
```

For an existing clone, check out the revisions recorded by the central repository with `git submodule update --init --recursive`.

Create a dedicated local PostgreSQL database. In `backend/`, copy `.env.example` to `.env` and set `DATABASE_URL` (a JDBC URL), `DATABASE_USERNAME` and `DATABASE_PASSWORD`. Set a generated `JWT_SECRET` of at least 32 bytes in the backend terminal's environment. Configure a test SMTP service if you need to exercise email. The default `dev` profile uses port 8080 and runs the Flyway migrations on startup.

Start the API from the root of the clone.

```bash
cd backend
mvn spring-boot:run
```

The API exposes health at `http://localhost:8080/actuator/health` and interactive API documentation at `http://localhost:8080/swagger-ui/index.html`.

Start the web app from the root in a separate terminal.

```bash
cd frontend
npm ci
npm run dev
```

Open `http://localhost:5173`. The checked-in public `VITE_API_URL` targets `http://localhost:8080`. Set `VITE_API_URL` in `frontend/.env.local` to override it. Vite exposes `VITE_*` values to the browser.

### Update submodules

To reproduce a central revision after pulling, run `git submodule update --init --recursive`. To preview the latest upstream `main` commits, start with clean submodule checkouts and run these commands.

```bash
git submodule update --init --remote -- backend frontend
git diff --submodule=log
```

Each central commit pins an exact backend and frontend revision. The manual workflow reports candidate revisions for pull-request review. See the [maintainer guide](docs/submodule-maintenance.md) for the update process.

## Testing

| Suite | Command and scope |
| --- | --- |
| API tests | `mvn test` in `backend/` with the local database configured for the Spring context test. JUnit and Mockito cover service logic and exception handling, including reservation overlap and permissions. For unit tests only, run `mvn '-Dtest=*ServiceTest,GlobalExceptionHandlerTest' test`. |
| API integration tests | `npm run test:api` in `frontend/`. Vitest exercises the reception workflow against a running local API with test data. |
| Browser tests | `npx playwright install chromium` followed by `npm run e2e` in `frontend/`. Playwright starts Vite and expects a running API with test fixtures for guest, receptionist and administrator flows. |
| Frontend checks | `npm run lint` and `npm run build` in `frontend/`. |

The integration and browser suites can create or change records. Use an isolated local database and local test accounts.

## Deployments

- Frontend on Vercel. [Hotel Manuel Antonio Park](https://hmap-front.vercel.app/)
- The backend repository includes a Docker-based Render service definition. [Render configuration](https://github.com/genesis-morales/hmap-api/blob/main/render.yaml)

## Author

**Génesis Morales** · Computer Engineering, Universidad Estatal a Distancia (UNED), Costa Rica. [GitHub profile](https://github.com/genesis-morales)

This repository includes the [MIT license](LICENSE). The [Render security guide](docs/render-security-check.md) covers operational verification.
