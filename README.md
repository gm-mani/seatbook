# Seatbook

Seatbook is the backend for a movie ticket booking system, in the style of BookMyShow. Users browse shows, pick seats, hold them for a few minutes and pay to confirm.

The hard part is concurrency: when two people try to book the same seat at the same moment, exactly one of them must win, and nobody is charged twice. This project is built step by step to solve that properly, and every design choice is written down along the way.

It is a learning project, built in small, tested steps, so the commit history shows how it grew.

## Tech stack

- Java 21, Spring Boot 4.2
- PostgreSQL 17, run with Docker Compose
- Maven (the wrapper is included, so no Maven install is needed)

## Prerequisites

- JDK 21
- Docker Desktop, running

## Run it locally

1. Start the database:

   ```
   docker compose up -d
   ```

2. Start the app:

   ```
   ./mvnw spring-boot:run
   ```

   On Windows PowerShell, use `.\mvnw spring-boot:run`.

3. Check that it works:

   - http://localhost:8080/api/health returns `{"status":"UP"}`
   - http://localhost:8080/actuator/health also lists the database status

To stop the database, run `docker compose stop`. To delete its data as well, run `docker compose down -v`.

## Configuration

Settings are split into profiles:

| File | Purpose |
| --- | --- |
| `application.yaml` | Settings that are safe everywhere. Makes `dev` the default profile. |
| `application-dev.yaml` | Local development: database connection and detailed health output. |
| `application-test.yaml` | Tests: a separate database (`seatbook_test`), so tests never touch dev data. |

Any setting can be overridden with an environment variable. For example, `SPRING_DATASOURCE_PASSWORD` overrides `spring.datasource.password`. To pick another profile, set `SPRING_PROFILES_ACTIVE`.

## Troubleshooting

**`invalid value for parameter "TimeZone": "Asia/Calcutta"`**

Java reports the old timezone name, and newer PostgreSQL versions reject it. Start the app with `-Duser.timezone=Asia/Kolkata`, or set the environment variable `JAVA_TOOL_OPTIONS=-Duser.timezone=Asia/Kolkata` and restart your IDE and terminals.

**`Connection refused` on the health check**

The database is not running. Start it with `docker compose up -d`.

**Port 5432 is already in use**

Another PostgreSQL is running on your machine. Change the left side of the port mapping in `docker-compose.yaml` (for example `5433:5432`) and update the URL in `application-dev.yaml` to match.

## Status

Work in progress.

- [x] Project skeleton and health endpoint
- [x] PostgreSQL with Docker Compose
- [x] Dev and test configuration profiles
- [ ] Data model and migrations
- [ ] Browse movies and shows
- [ ] Concurrency-safe seat holds
- [ ] Authentication and roles
- [ ] Payments and idempotency
- [ ] Frontend, deployment and load testing

## Design notes

Coming soon.
