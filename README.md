# Real-Time Chat: Spring Boot backend + React frontend

A chat app with one-to-one and group chats, real-time delivery over STOMP/WebSocket, and **end-to-end encryption**:
messages are encrypted in the browser, so the server only stores ciphertext.

```
realtime-chat/
├── backend/             Spring Boot 4.2, Java 25 (REST + STOMP WebSocket, JWT + refresh tokens, JPA, Flyway, PostgreSQL)
├── frontend/            React 19 + TypeScript + Vite (@stomp/stompjs, Web Crypto)
├── docker/              RabbitMQ STOMP plugin list (+ a standalone dev RabbitMQ compose file)
└── docker-compose.yml   the whole stack: PostgreSQL + RabbitMQ + backend + frontend (Nginx)
```

## Features

- **Accounts**: register (name, username, password, optional email / phone / bio) and log in
- **Sessions**: short-lived JWT access token (30 min) and a rotating refresh token (7 days) in an HttpOnly cookie.
  The client refreshes the access token on its own, and reusing a stolen refresh token ends the session.
  All tabs of a browser share one login
- **Direct chats**: search users by username and chat one to one
- **Group chats**: create groups, add members, leave. Admins can rename the group, remove members, promote / demote
  admins and delete the group. Everyone affected sees changes live
- **Real time**: messages and group changes are pushed over STOMP/WebSocket through RabbitMQ (broker relay), so
  more than one backend instance can run. The client reconnects automatically and catches up on what it missed
- **End-to-end encryption**: each user has an ECDH P-256 key pair, created in the browser. Every message gets its
  own AES-256-GCM key, wrapped for each recipient. The private key is backed up on the server, encrypted with a
  recovery passphrase only the user knows, so it can be restored on a new device
- **History and conversation list**: paged history, previews of the latest message, unread badges, toasts for
  new messages in other chats, and day separators

How each part works is described in [`backend/README.md`](backend/README.md) and
[`frontend/README.md`](frontend/README.md).

## Run with Docker (single command)

Requires only Docker (with Compose v2). From the project root:

```bash
docker compose up --build -d
```

Open http://localhost:3000. This starts four containers:

| Service    | What it is                                                           | Exposed to host                                  |
|------------|----------------------------------------------------------------------|--------------------------------------------------|
| `frontend` | React build served by Nginx; proxies `/api` and `/ws` to the backend | `3000` → 80                                      |
| `backend`  | Spring Boot jar on port 8080 (Flyway migrates the DB on start)       | no                                               |
| `postgres` | PostgreSQL 18.6, data in the `postgres_data` volume                  | `5436` → 5432                                    |
| `rabbitmq` | RabbitMQ with the STOMP plugin (broker relay for WebSocket)          | `61613` (STOMP), `15772` → 15672 (management UI) |

Useful commands:

```bash
docker compose logs -f backend    # follow backend logs
docker compose down               # stop (data is kept)
docker compose down -v            # stop and delete the database / broker volumes
```

Settings can be overridden with environment variables or a `.env` file next to `docker-compose.yml`:
`APP_PORT` (default `3000`), `CORS_ORIGINS` (default `http://localhost:3000,http://127.0.0.1:3000`),
`POSTGRES_USER`, `POSTGRES_PASSWORD`, `RABBITMQ_USER`, `RABBITMQ_PASSWORD`, and the published host ports
`POSTGRES_PORT` (default `5436`), `RABBITMQ_STOMP_PORT` (default `61613`), `RABBITMQ_MANAGEMENT_PORT` (default `15772`).
If you change `APP_PORT`, or open the app from another host name, add that origin to `CORS_ORIGINS`.

The Compose file pins the backend to port 8080 inside its container (`SERVER_PORT`), because Nginx proxies to
`backend:8080`.

Note: browsers only provide Web Crypto (needed for E2EE) and Web Locks on HTTPS or `localhost`. Over plain HTTP the
app therefore works only via `localhost` / `127.0.0.1`. To use it from other devices, put it behind HTTPS.

## Run in development

Start only the database and the broker from the Compose file (their ports are published on localhost):

```bash
docker compose up -d postgres rabbitmq
```

Terminal 1 (backend, port 8080). The defaults in `application.yml` point to PostgreSQL and RabbitMQ on localhost.
Make sure the datasource port matches the published PostgreSQL port (`5436` by default). Override settings with
`SPRING_DATASOURCE_URL`, `APP_RABBITMQ_HOST`, `APP_RABBITMQ_STOMP_PORT`, etc. if needed:

```bash
cd backend
mvn spring-boot:run
```

Terminal 2 (frontend, port 5173):

```bash
cd frontend
npm install
npm run dev
```

The dev server uses HTTPS with a self-signed certificate. Open https://localhost:5173 and accept the browser warning
once. It also listens on your LAN IP, so other devices on the network can join.

In development the Vite dev server proxies `/api` and `/ws` to `http://localhost:8080` (`BACKEND_URL` in
`frontend/vite.config.ts`), so the browser only talks to one origin. If you change the backend's `server.port`,
change `BACKEND_URL` too.

### Trying it out

The login is shared by all tabs of a browser, so use **two different browsers** (or a normal and a private window)
for two users:

1. Register `alice` in one and `bob` in the other.
2. Each user is asked to create a **recovery passphrase** (at least 12 characters) and to re-enter their login
   password. This creates their encryption key. Remember the passphrase: it is needed to unlock messages on another
   device or after clearing browser data, and nobody can recover it.
3. Search for each other and chat, or create a group with "+ New group".

A user who hasn't created a key yet can't receive direct messages, because there is nothing to encrypt them for.

## Deploying (frontend on a different origin than the API)

1. Build the frontend with the API address baked in:
   ```bash
   cd frontend
   echo "VITE_API_URL=https://api.example.com" > .env.production
   npm run build            # static files in frontend/dist
   ```
2. Host `frontend/dist` on any static host (Nginx, S3 + CloudFront, Netlify, ...), over HTTPS.
3. Configure the backend:
   ```bash
   export CORS_ORIGINS=https://chat.example.com      # REST CORS and the WebSocket handshake
   export REFRESH_COOKIE_SAME_SITE=None              # the refresh cookie must be sent cross-site
   export REFRESH_COOKIE_SECURE=true
   ```
4. Replace the bundled JWT signing keys (`backend/src/main/resources/certs/`) with your own; see
   [`backend/README.md`](backend/README.md#jwt-signing-keys).

Alternative: serve `dist` and proxy `/api` and `/ws` (with WebSocket upgrade) from the same domain via Nginx, like
`frontend/docker/nginx.conf` does. Leave `VITE_API_URL` empty. Then no CORS is needed and the default
`SameSite=Strict` cookie works.

## More documentation

- [`backend/README.md`](backend/README.md): REST and STOMP API, configuration, security model, database
- [`frontend/README.md`](frontend/README.md): component tree, state, data flows, encryption, token refresh
- [`e2ee-key-backup-restore.md`](e2ee-key-backup-restore.md): design notes on the key backup and restore
