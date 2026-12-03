# Chirpy

A JSON REST API for a small Twitter-style app, written in Go with the standard library's `net/http` router and PostgreSQL. Users sign up, log in, and post short "chirps" (140 characters max). Authentication uses short-lived JWT access tokens plus long-lived refresh tokens that can be revoked.

Built as a guided project in the [Boot.dev](https://www.boot.dev) Backend Developer path.

## What it covers

- **REST endpoints** using Go 1.22+ method-and-path routing (`GET /api/chirps/{chirpID}`)
- **Password hashing** with Argon2id
- **JWT access tokens** (HS256, 1-hour expiry) and **refresh tokens** (random 256-bit, 60-day expiry, stored in Postgres, revocable)
- **Authorization**: only a chirp's author can delete it (403 otherwise)
- **Webhooks**: a payment-provider webhook ("Polka") upgrades a user to Chirpy Red, checked with an API key
- **Type-safe SQL** generated with [sqlc](https://sqlc.dev), schema migrations with [goose](https://github.com/pressly/goose)
- **Unit tests** for password hashing and JWT validation
- Middleware that counts file-server hits, shown on an admin page

## Tech stack

Go · PostgreSQL · sqlc · goose · `golang-jwt/jwt` · `alexedwards/argon2id` · `lib/pq`

## Project layout

```
main.go               server setup, config, routes
handler_*.go          HTTP handlers (users, chirps, refresh, revoke, polka, reset)
internal/auth/        hashing, JWT, bearer and API-key header parsing (+ tests)
internal/database/    sqlc-generated query code
sql/schema/           goose migrations
sql/queries/          SQL that sqlc compiles into Go
```

## Running it locally

Requires Go 1.25+, PostgreSQL, and [goose](https://github.com/pressly/goose).

1. Create a database and a `.env` file in the project root:

   ```
   DB_URL="postgres://user:password@localhost:5432/chirpy?sslmode=disable"
   PLATFORM="dev"
   SECRET="<long random string used to sign JWTs>"
   POLKA_KEY="<API key the webhook must send>"
   ```

   `PLATFORM="dev"` enables `POST /admin/reset`, which deletes all users. Use any other value outside development.

2. Run the migrations:

   ```
   goose -dir sql/schema postgres "<your DB_URL>" up
   ```

3. Start the server (listens on `:8080`):

   ```
   go run .
   ```

## Running the tests

```
go test ./internal/auth/...
```

## Auth flow

1. `POST /api/users` with `{"email", "password"}` creates an account. The password is stored only as an Argon2id hash.
2. `POST /api/login` with the same fields returns the user plus a `token` (JWT, valid 1 hour) and a `refresh_token` (valid 60 days).
3. Send the JWT on protected requests: `Authorization: Bearer <token>`.
4. When the JWT expires, `POST /api/refresh` with `Authorization: Bearer <refresh_token>` returns a new JWT. Expired or revoked refresh tokens get a 401.
5. `POST /api/revoke` with `Authorization: Bearer <refresh_token>` revokes it (logout).

## API

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/users` | none | Create a user |
| `PUT` | `/api/users` | JWT | Update your own email and password |
| `POST` | `/api/login` | none | Log in; returns JWT and refresh token |
| `POST` | `/api/refresh` | refresh token | Get a new JWT |
| `POST` | `/api/revoke` | refresh token | Revoke a refresh token (204) |
| `POST` | `/api/chirps` | JWT | Post a chirp `{"body"}` (max 140 chars, profanity filtered) |
| `GET` | `/api/chirps` | none | List chirps. Optional `?author_id=<uuid>` and `?sort=asc\|desc` (by created time, default `asc`) |
| `GET` | `/api/chirps/{chirpID}` | none | Get one chirp |
| `DELETE` | `/api/chirps/{chirpID}` | JWT | Delete your own chirp (204; 403 if not yours) |
| `POST` | `/api/polka/webhooks` | API key | Webhook: `user.upgraded` marks the user as Chirpy Red. Send `Authorization: ApiKey <POLKA_KEY>` |
| `POST` | `/api/validate_chirp` | none | Check length and return the filtered body |
| `GET` | `/api/healthz` | none | Readiness check, returns `OK` |
| `GET` | `/admin/metrics` | none | HTML page with the file-server hit count |
| `POST` | `/admin/reset` | dev only | Delete all users (and their chirps and tokens) |
| `GET` | `/app/` | none | Static files, counted by the metrics middleware |

### Example

```bash
# sign up and log in
curl -X POST localhost:8080/api/users -d '{"email":"a@example.com","password":"hunter2"}'
curl -X POST localhost:8080/api/login -d '{"email":"a@example.com","password":"hunter2"}'

# post a chirp with the token from the login response
curl -X POST localhost:8080/api/chirps \
  -H "Authorization: Bearer <token>" \
  -d '{"body":"Hello from Chirpy"}'

# newest first
curl "localhost:8080/api/chirps?sort=desc"
```
