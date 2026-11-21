# Real-Time Chat: Backend (Spring Boot + STOMP/WebSocket + JWT)

The API behind the React app in `../frontend`. It doesn't serve a UI.

## Features

- **Accounts**: register (name, username, password, optional email / phone / bio) and log in. Usernames are stored
  lowercase and may contain letters, digits, `_` and `.`. Passwords are hashed with BCrypt
- **Sessions**: RS256-signed JWT access tokens (30 min) and opaque refresh tokens (7 days) in an HttpOnly cookie.
  Refresh tokens are single-use and rotated on every refresh. Reusing an already-rotated token revokes the whole
  session. Logging in again in the same browser ends the previous session there
- **Users**: search by partial username, check whether a user is online
- **Direct and group chats**: one `conversation` table for both. Groups have admin and member roles; admins can
  rename, delete, remove members and change roles
- **Real-time delivery**: STOMP over WebSocket at `/ws`, with RabbitMQ as the broker relay so several instances can
  run side by side. Messages are pushed to each recipient's own queue and echoed to the sender. Group changes go to
  everyone affected
- **History**: paged message history and a conversation list with the latest message, most recent first
- **E2EE support**: the server stores each user's public key and an encrypted backup of their private key, and
  hands out public keys. Message content is a client-encrypted envelope the server can't read
- **Database**: PostgreSQL with Flyway migrations (`ddl-auto: none`)

## Requirements

- Java 25
- Maven 3.9+ (or import into IntelliJ / VS Code / Eclipse)
- PostgreSQL and RabbitMQ with the STOMP plugin. The easiest way is `docker compose up -d postgres rabbitmq` from
  the project root

## Run

```bash
mvn spring-boot:run
```

Then start the React app from `../frontend` (see the root README). To run the whole stack in Docker, use
`docker compose up --build -d` from the project root.

Tests (`mvn test`) are `@SpringBootTest`s against the database configured in `application.yml`, so PostgreSQL and
RabbitMQ must be running. They use random usernames, so they don't clash with existing data.

## Configuration

Everything is in `src/main/resources/application.yml`; the values in `${…}` can be overridden with environment
variables.

| Setting                                      | Environment variable(s)                                                                          | Default                                                             |
|----------------------------------------------|--------------------------------------------------------------------------------------------------|---------------------------------------------------------------------|
| HTTP port                                    | `SERVER_PORT`                                                                                    | `server.port` in `application.yml` (8080 in Docker)                 |
| Database                                     | `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`              | PostgreSQL `chat_db` on localhost, `postgres` / `pass_1234`         |
| SQL logging                                  | `SPRING_JPA_SHOW_SQL`                                                                            | `true`                                                              |
| RabbitMQ STOMP relay                         | `APP_RABBITMQ_HOST`, `APP_RABBITMQ_STOMP_PORT`, `APP_RABBITMQ_USERNAME`, `APP_RABBITMQ_PASSWORD` | `localhost:61613`, `admin` / `admin123`                             |
| Allowed front-end origins (CORS + WebSocket) | `CORS_ORIGINS` (comma-separated)                                                                 | `http://localhost:5173,http://127.0.0.1:5173,http://localhost:3000` |
| Refresh cookie `Secure` flag                 | `REFRESH_COOKIE_SECURE`                                                                          | `true` (browsers treat `http://localhost` as secure)                |
| Refresh cookie `SameSite`                    | `REFRESH_COOKIE_SAME_SITE`                                                                       | `Strict`; use `None` if the app and API are on different sites      |
| Access token lifetime                        | `app.jwt.access-token-validity`                                                                  | `30m`                                                               |
| Refresh token lifetime / reuse grace         | `app.auth.refresh-token.validity` / `.reuse-grace`                                               | `7d` / `10s`                                                        |
| Simple in-memory broker instead of RabbitMQ  | `app.rabbitmq.enabled: false`                                                                    | `true`; the simple broker only works with a single instance         |

### JWT signing keys

Access tokens are signed with RS256 using the key pair in `src/main/resources/certs/`
(`app.jwt.private-key-path` / `public-key-path`, loaded from the classpath). The files contain the **bare Base64**
of the key (PKCS#8 private key, X.509 public key), without the `-----BEGIN …-----` lines.

The bundled keys are for development only. Generate your own for any real deployment:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out private.pem
openssl pkey -in private.pem -pubout -out public.pem
grep -v -- '-----' private.pem | tr -d '\n' > src/main/resources/certs/private_key.pem
grep -v -- '-----' public.pem  | tr -d '\n' > src/main/resources/certs/public_key.pem
rm private.pem public.pem
```

## REST API

Every error response has the body `{"error": "..."}`. Status codes: 400 for validation errors, 401 when the session
is missing or expired, 403 for not allowed, 404 for not found, 409 for conflicts.

### Auth (public)

| Method | Path                 | Description                                                                                                                |
|--------|----------------------|----------------------------------------------------------------------------------------------------------------------------|
| POST   | `/api/auth/register` | `{name, username, password, email?, phone?, bio?}` -> 201; 409 if the username is taken                                    |
| POST   | `/api/auth/login`    | `{username, password}` -> `{token, username, name, expiresIn}` and sets the `refresh_token` cookie                         |
| POST   | `/api/auth/refresh`  | uses the `refresh_token` cookie -> new `{token, …}` and a rotated cookie; 401 if the cookie is missing, expired or revoked |
| POST   | `/api/auth/logout`   | revokes the refresh token's session and clears the cookie -> 204                                                           |

`expiresIn` is in seconds, so the client doesn't depend on its own clock. The `refresh_token` cookie is `HttpOnly`
and scoped to `/api/auth`, so no other request carries it. Only its SHA-256 hash is stored.

### Users and keys (JWT)

| Method | Path                                   | Description                                                                                                                              |
|--------|----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| GET    | `/api/users/search?q=`                 | up to 20 users whose username contains `q` (without me)                                                                                  |
| GET    | `/api/users/{username}/online`         | `{online: true/false}`: has an open WebSocket session                                                                                    |
| GET    | `/api/users/me/keys`                   | my `{publicKey, encryptedPrivateKey}` (both null before setup)                                                                           |
| PUT    | `/api/users/me/keys`                   | `{publicKey, encryptedPrivateKey, rotate, password}`; 403 on a wrong password, 409 when replacing a different key without `rotate: true` |
| GET    | `/api/users/{username}/public-key`     | `{username, publicKey}`; 404 if the user has no key                                                                                      |
| GET    | `/api/users/public-keys?usernames=a,b` | public keys of up to 500 users; users without a key are left out                                                                         |

`PUT /me/keys` re-checks the login password, so a stolen access token alone can't replace someone's keys.

### Conversations and messages (JWT)

| Method | Path                                      | Description                                                                                                                                            |
|--------|-------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| GET    | `/api/messages/conversations`             | my direct chats and groups, most recent activity first: `{type: "direct" \| "group", username \| groupId + name, lastMessage, lastSender, lastSentAt}` |
| GET    | `/api/messages/{username}?page=0&size=30` | history with a user, newest first                                                                                                                      |

### Groups (JWT, members only)

| Method | Path                                       | Who    | Description                                           |
|--------|--------------------------------------------|--------|-------------------------------------------------------|
| POST   | `/api/groups`                              | anyone | `{name, members: [usernames]}` -> 201, I become admin |
| GET    | `/api/groups/{id}`                         | member | `{id, name, createdBy, createdAt, members, admins}`   |
| GET    | `/api/groups/{id}/messages?page=0&size=30` | member | history, newest first                                 |
| POST   | `/api/groups/{id}/members`                 | member | `{usernames}` -> updated group                        |
| DELETE | `/api/groups/{id}/members/me`              | member | leave -> 204                                          |
| PATCH  | `/api/groups/{id}`                         | admin  | rename: `{name}` -> updated group                     |
| PATCH  | `/api/groups/{id}/members/{username}`      | admin  | `{admin: true/false}` -> updated group                |
| DELETE | `/api/groups/{id}/members/{username}`      | admin  | remove a member -> updated group                      |
| DELETE | `/api/groups/{id}`                         | admin  | delete the group and its messages -> 204              |

Rules:

- A group needs at least one other member when it's created.
- The creator is the first admin. The last admin can't be demoted.
- When the last admin leaves, the longest-standing member becomes admin.
- When the last member leaves, the group and its messages are deleted.

## WebSocket (STOMP)

- Endpoint: `ws://localhost:8080/ws` (the origin must be in `CORS_ORIGINS`)
- CONNECT header: `Authorization: Bearer <access token>`. The token is checked on CONNECT only, so an open
  connection outlives the token
- Send: publish to `/app/chat.send` with `{"to": "bob", "content": "…"}` or `{"groupId": 12, "content": "…"}`.
  Exactly one target must be set. `content` can be up to 60,000 characters, which keeps it under STOMP's 64 KiB
  frame limit. The sender always comes from the authenticated session, never from the payload
- `/user/queue/messages`: `{id, sender, receiver, groupId, content, sentAt}` for incoming messages and the echo of
  my own (that keeps my other tabs in sync)
- `/user/queue/groups`: `{type, group, actor, target}` whenever a group I'm (or was) in changes. `type` is
  `CREATED`, `MEMBER_ADDED`, `MEMBER_LEFT`, `MEMBER_REMOVED`, `ROLE_CHANGED`, `RENAMED` or `DELETED`
- `/user/queue/errors`: `{"error": "…"}`, e.g. "Recipient not found", "You cannot message yourself"

Nothing is queued for offline users: they load what they missed through the REST history.

## End-to-end encryption (server side)

The browser generates the key pair and does all the encrypting. The server only:

1. Stores the user's public key (Base64 SPKI) and `key_backup`, the private key encrypted with the user's recovery
   passphrase (PBKDF2 + AES-GCM). The server never sees the passphrase.
2. Serves public keys so senders can encrypt to every recipient.
3. Stores and relays message `content` as an opaque JSON envelope.

So a database leak exposes metadata (who talked to whom, and when) but not message text. See
`../frontend/README.md` for the client side.

## curl quick test

```bash
curl -s -X POST localhost:8080/api/auth/register -H 'Content-Type: application/json' \
  -d '{"name":"Alice","username":"alice","password":"secret1"}'

# -c/-b keep the refresh-token cookie in a file
TOKEN=$(curl -s -c cookies.txt -X POST localhost:8080/api/auth/login -H 'Content-Type: application/json' \
  -d '{"username":"alice","password":"secret1"}' | python3 -c 'import sys,json;print(json.load(sys.stdin)["token"])')

curl -s "localhost:8080/api/users/search?q=bo" -H "Authorization: Bearer $TOKEN"

# new access token (the cookie is rotated)
curl -s -b cookies.txt -c cookies.txt -X POST localhost:8080/api/auth/refresh
```

## Project layout

```
src/main/java/com/example/chat
  config/        SecurityConfig, CorsConfig, WebSocketConfig (STOMP endpoint, RabbitMQ relay)
  security/      JwtService (RS256), JwtAuthFilter (REST), JwtChannelInterceptor (STOMP CONNECT)
  auth/          AuthController, AuthService, RefreshTokenService (rotation, reuse detection, cleanup),
                 RefreshTokenCookie, RefreshToken entity + repository, DTOs
  user/          User entity + repository, UserController (search, online), KeyController (E2EE keys), DTOs
  conversation/  Conversation (ONE_TO_ONE | GROUP), ConversationMember (ADMIN | MEMBER), repositories,
                 ConversationService
  group/         GroupController, GroupService (membership, roles, GroupEvents after commit), DTOs
  message/       ChatMessage, repository, MessageService, ChatController (STOMP), MessageController (REST)
  exception/     GlobalExceptionHandler + NotFound / Forbidden / Conflict / Unauthorized exceptions
src/main/resources
  application.yml
  certs/                         JWT signing keys (development only)
  db/migration/V1.0__…sql        the schema: _user, conversation, conversation_member, chat_message, refresh_token
src/test/java/com/example/chat   AuthFlowTest, RefreshTokenFlowTest, KeyFlowTest, GroupFlowTest, ConversationFlowTest
```

## Going further

- Read receipts and server-side unread counts (unread counts are only kept in the browser today)
- Presence and typing indicators via `SessionConnectedEvent` / `SessionDisconnectEvent`
- Check the token's expiry on the open WebSocket too, not only on CONNECT
- Rate-limit login and message sending
