# Real-Time Chat: Frontend (React + TypeScript + Vite)

## Features

- **Login / register** against the Spring Boot API
- **Sessions that refresh themselves**: a short-lived access token (JWT) plus a refresh token in an HttpOnly
  cookie. The access token is renewed 2 minutes before it expires and after an unexpected 401. All tabs of the
  browser share one login (`localStorage`) and follow each other's logins, refreshes and logouts
- **End-to-end encryption** (Web Crypto): messages are encrypted in the browser for every recipient. The server only
  stores ciphertext. The private key lives in IndexedDB as a non-extractable key. Its encrypted backup (protected by
  a recovery passphrase) restores it on a new device
- **Direct chats**: debounced user search, conversation list with previews and unread badges
- **Group chats**: create a group, add members, leave. Sender names appear in group bubbles
- **Group admins**: rename, delete, remove members, promote / demote admins
- **Real-time messaging** over STOMP/WebSocket with auto-reconnect. After a reconnect the conversation list and the
  open chat are refetched, so nothing pushed in the meantime is lost
- **Paged history** when a conversation is opened, merged with live messages. Day separators ("Today",
  "Yesterday", …), and old unencrypted messages are labelled "Not encrypted"
- **Toast notifications** for new messages in other chats, group changes and errors

Stack: React 19, TypeScript 7 (strict), Vite 8, `@stomp/stompjs` 7. No router and no state library: React state
plus one context is enough for this app. No crypto library either: everything uses the browser's Web Crypto API.

## Requirements

- Node `^20.19.0 || >=22.12.0` (required by Vite 8)
- The backend running on `localhost:8080` (see `../backend/README.md`)
- A **secure context** (HTTPS or `localhost`): Web Crypto and Web Locks don't exist on plain HTTP

## Run

```bash
npm install
npm run dev          # https://localhost:5173
```

The dev server uses HTTPS with a self-signed certificate (`@vitejs/plugin-basic-ssl`), so accept the browser
warning once. It listens on all interfaces (`host: true`), so phones and other PCs on the LAN can open
`https://<your-ip>:5173` and still get Web Crypto.

| Script              | What it does                                            |
|---------------------|---------------------------------------------------------|
| `npm run dev`       | Vite dev server with hot reload                         |
| `npm run typecheck` | `tsc -b`: type-checks app + `vite.config.ts`, no output |
| `npm run build`     | type-check, then bundle into `dist/`                    |
| `npm run preview`   | serve `dist/` locally                                   |

Tip: the login is shared by all tabs of a browser. To chat with yourself as two users, use two browsers or a normal
and a private window.

## Configuration

| Setting               | How                                                                                                                              |
|-----------------------|----------------------------------------------------------------------------------------------------------------------------------|
| Backend origin (prod) | `VITE_API_URL=https://api.example.com` in `.env.production` **before** `npm run build` (see `.env.example`)                      |
| Backend origin (dev)  | leave `VITE_API_URL` empty; `vite.config.ts` proxies `/api` and `/ws` to `BACKEND_URL` (`http://localhost:8080`)                 |
| Docker image          | `Dockerfile` builds with `VITE_API_URL` empty; `docker/nginx.conf` serves `dist/` and proxies `/api` and `/ws` to `backend:8080` |

With `VITE_API_URL` empty, every request goes to the page's own origin, so the WebSocket URL becomes
`ws(s)://<current host>/ws`. With it set, `http` is swapped for `ws` (`https` -> `wss`). Requests are sent with
`credentials: 'include'`, so the refresh cookie also works when the API is on another origin (the backend then needs
`REFRESH_COOKIE_SAME_SITE=None`).

The dev proxy rewrites the `Origin` header to `BACKEND_URL`. That way, opening the app via a LAN IP isn't rejected by
the backend's CORS / WebSocket origin checks.

## Project layout

```
src
├── main.tsx                 entry: <StrictMode><AuthProvider><App/></AuthProvider></StrictMode>
├── App.tsx                  AuthPage, or KeyGate -> ChatPage once a user is logged in
├── index.css                all styles (plain CSS, class names used by the components below)
├── vite-env.d.ts            typing for import.meta.env.VITE_API_URL
├── types/
│   └── api.ts               wire types mirroring the backend DTOs
├── api/
│   ├── client.ts            request<T>() fetch wrapper (JWT, cookies), ApiError, wsUrl()
│   └── endpoints.ts         authApi (public) + createChatApi() (JWT-bound): users, chats, groups, keys
├── context/
│   ├── AuthContext.ts       the context object + AuthContextValue / AuthUser types
│   ├── AuthProvider.tsx     owns the session; login / register / logout; token refresh; builds chatApi
│   └── session.ts           session in localStorage, cross-tab sync, refreshSession() under a Web Lock
├── crypto/                  end-to-end encryption, Web Crypto only
│   ├── encoding.ts          Base64 helpers, the ECDH P-256 algorithm constant
│   ├── keyStore.ts          identity key pair in IndexedDB (private key non-extractable)
│   ├── keyBackup.ts         key generation; passphrase backup (PBKDF2-SHA256 600k + AES-256-GCM)
│   ├── identity.ts          checkKeyStatus / setupKeys / restoreKeys / changePassphrase
│   ├── messageCrypto.ts     envelope format; per-message AES key wrapped per recipient via ECDH
│   └── messageCipher.ts     encrypt for a chat; decrypt history / live messages / previews (cached)
├── hooks/
│   ├── useAuth.ts           reads AuthContext (throws outside the provider)
│   ├── useChat.ts           conversations, unread counts, open chat, its messages, group actions, resync
│   ├── useChatSocket.ts     STOMP connection: subscribe, send, reconnect
│   ├── useUserSearch.ts     debounced + abortable user search
│   └── useToast.ts          one auto-dismissing toast
├── utils/
│   ├── classNames.ts        cx('a', cond && 'b') -> "a b"
│   ├── errors.ts            getErrorMessage(unknown) -> string
│   ├── conversation.ts      ChatTarget (direct | group), targetKey() -> "u:bob" / "g:12", messageTarget()
│   └── format.ts            formatTime / formatDateTime / formatDay / isSameDay
└── components/
    ├── auth/
    │   ├── AuthPage.tsx     tabs, busy flag, error line
    │   ├── LoginForm.tsx
    │   ├── RegisterForm.tsx
    │   └── KeyGate.tsx      create / restore the E2EE key before the chat is shown
    └── chat/
        ├── ChatPage.tsx     wires hooks + message cipher to the chat UI
        ├── ChatHeader.tsx
        ├── Sidebar.tsx
        ├── UserSearch.tsx
        ├── ConversationList.tsx
        ├── ChatWindow.tsx
        ├── MessageBubble.tsx
        ├── MessageComposer.tsx
        ├── Modal.tsx        native <dialog>, shown on mount
        ├── GroupDialog.tsx  create a group / add members
        ├── GroupSettingsDialog.tsx  member list; admin: rename, roles, remove, delete
        ├── MemberPicker.tsx user search + chips
        └── Toast.tsx
```

## Architecture

The code is layered; each layer only imports from the layers below it.

```
components/   UI: render props, keep only local UI state (form inputs, search text)
    │
hooks/        stateful logic: chat state, socket, search, toast   ◄── context/  (session, token refresh, chatApi)
    │                                                                   │
crypto/       encryption / decryption, key storage; no React            │
    │                                                                   │
api/          HTTP + WebSocket URL; no React                       ◄────┘
    │
types/        plain TypeScript interfaces matching the backend
```

Three rules keep the data flow easy to follow:

1. **State lives in one place, data flows down as props, changes flow up as callbacks.** No component reaches into
   another's state. Components only receive what they render plus `on…` callbacks.
2. **Only the page-level components touch the context.** `App` reads `user`; `AuthPage` reads `login` /
   `register`; `KeyGate` reads `chatApi` / `logout`; `ChatPage` reads `chatApi` / `logout` / `getAccessToken`.
   Everything below them gets data through props, so they can be read (and tested) on their own.
3. **Plaintext never leaves the browser.** Everything coming from the server goes through `MessageCipher.decrypt` /
   `decryptPreview` before it reaches state. Everything sent goes through `MessageCipher.encrypt`.

### Component tree and props

```
<AuthProvider>                                   context: { user, login, register, logout, getAccessToken, chatApi }
└── <App>                                        useAuth() -> user
    ├── <AuthPage>               (user == null)  useAuth() -> login, register
    │   ├── <LoginForm    busy onSubmit(credentials)>
    │   └── <RegisterForm busy onSubmit(registerRequest)>
    │
    └── <KeyGate key=username user>  (user != null)  useAuth() -> chatApi, logout
        │                                        until the key is ready: passphrase form (setup / restore)
        └── <ChatPage user identity>             useAuth() -> chatApi, logout, getAccessToken
            │                                    createMessageCipher(), useToast(), useChat(), useChatSocket(); dialog state
            ├── <ChatHeader user connected onLogout>
            ├── <Sidebar chatApi conversations unread active onSelect onNewGroup onError>
            │   ├── <UserSearch chatApi onSelect onError>          useUserSearch()
            │   └── <ConversationList conversations unread active onSelect>
            ├── <ChatWindow me active title group messages onSend onShowMembers onAddMembers onLeave>
            │   ├── day divider + <MessageBubble message mine showSender>  × messages.length
            │   └── <MessageComposer disabled onSend>
            ├── <GroupDialog mode chatApi exclude onSubmit onClose onError>   (while open)
            │   └── <MemberPicker chatApi selected exclude onChange onError>  useUserSearch()
            ├── <GroupSettingsDialog me group onRename onSetAdmin onRemove onDelete onClose>   (while open)
            └── <Toast message>
```

### Who owns which state

| State                                                          | Owner                                            | Read by                                          |
|----------------------------------------------------------------|--------------------------------------------------|--------------------------------------------------|
| session `{token, username, name, expiresAt}`                   | `AuthProvider` (+ localStorage, shared by tabs)  | `user` -> `App` -> `KeyGate`, `ChatPage`         |
| `chatApi` (endpoints that fetch a fresh token per call)        | `AuthProvider` (stable across token refreshes)   | `KeyGate`, `ChatPage` -> `useChat`, `Sidebar`, … |
| key status, passphrase form, `identity`                        | `KeyGate`                                        | `ChatPage` (`identity`)                          |
| identity key pair                                              | IndexedDB `chat-keys` (per username)             | `KeyGate` via `crypto/identity.ts`               |
| `cipher` (shared-key + decryption caches)                      | `ChatPage` (memoized on user, identity, chatApi) | `useChat`, `handleSend`                          |
| `conversations`, `unread`, `active`, `activeGroup`, `messages` | `useChat` (in `ChatPage`)                        | `Sidebar`, `ConversationList`, `ChatWindow`      |
| open group dialog (`'create'` / `'add'` / `'settings'` / none) | `ChatPage`                                       | `GroupDialog`, `GroupSettingsDialog`             |
| socket `connected`                                             | `useChatSocket` (in `ChatPage`)                  | `ChatHeader` (green / red dot)                   |
| `toast`                                                        | `useToast` (in `ChatPage`)                       | `Toast`                                          |
| active auth tab, `busy`, `error`                               | `AuthPage`                                       | `LoginForm`, `RegisterForm`                      |
| form field values                                              | `LoginForm` / `RegisterForm` / `MessageComposer` | themselves                                       |
| search `query` / `results`                                     | `UserSearch` / `useUserSearch`                   | `UserSearch`                                     |

`showToast` from `useToast` is the chat's single error/notification sink. It is passed as `onNotify` to `useChat`,
as `onError` to `useChatSocket` and `Sidebar` -> `UserSearch`, and it reports `handleSend` failures.

## Data flows

### 1. App start / session restore

```
main.tsx ─► AuthProvider: useState(loadSession)   reads localStorage['chat-auth']
                │
                ├─ found  ─► session ─► App renders <KeyGate> ─► <ChatPage>   (flow 3)
                └─ absent ─► null    ─► App renders <AuthPage>
```

The stored session is used as is. If its access token has expired, the first request refreshes it (flow 9). A
timer refreshes the token 2 minutes before `expiresAt`.

Other tabs' changes arrive through the `storage` event (`onSessionChange`): logging in, out, or refreshing in one tab
updates every tab.

### 2. Login and register

```
LoginForm ──onSubmit({username, password})──► AuthPage.run(() => login(credentials))
                                                 │   busy = true, error = ''
                                                 ▼
                    AuthProvider.login ──► authApi.login ──► POST /api/auth/login
                                                 │
                     ◄── {token, username, name, expiresIn}  + Set-Cookie: refresh_token (HttpOnly)
                                                 │
                    toSession() (expiresAt = now + expiresIn) ──► saveSession + applySession
                                                 │
                    App re-renders ──► <KeyGate>   (AuthPage unmounts)

  on failure: ApiError(message from {"error": "..."}) ──► AuthPage shows it in .error, busy = false
```

`RegisterForm` turns its all-string form into a `RegisterRequest`: values are trimmed and empty optional fields
become `null`. Then `AuthProvider.register` calls `POST /api/auth/register` and, on success, `login()` with the same
credentials. So a successful registration goes straight to the key setup.

### 3. Unlocking the encryption key (KeyGate)

Before the chat is shown, `KeyGate` makes sure this device holds the user's key pair:

```
checkKeyStatus(username)
  ├─ loadKeyPair(username)   IndexedDB
  └─ GET /api/users/me/keys  {publicKey, encryptedPrivateKey}
        │
        ├─ local key, matches the server's public key ─► 'ready'         ─► render <ChatPage identity>
        ├─ no local key, backup on the server          ─► 'needs-restore' ─► "Unlock your messages"
        ├─ local key, but a different one on the server ─► 'mismatch'     ─► "Unlock your messages"
        └─ nothing on the server                        ─► 'needs-setup'  ─► "Create your recovery passphrase"
```

**Setup** (passphrase ≥ 12 characters, entered twice, plus the login password):

```
generateIdentity()            ECDH P-256; the private key is extractable only inside this function
encryptBackup(jwk, passphrase) PBKDF2-SHA256 (600k iterations, random salt) -> AES-256-GCM, bound to the username
PUT /api/users/me/keys {publicKey, encryptedPrivateKey, rotate, password}   upload first...
saveKeyPair()                 ...then store the NON-extractable pair in IndexedDB
```

**Restore**: `GET /api/users/me/keys`, decrypt the backup with the passphrase, import the key as non-extractable,
check that its public key equals the server's, then store it.

**"Forgot passphrase? Start over"** (after a `confirm()`): runs setup with `rotate: true` to create a new key pair.
Old messages become unreadable and contacts encrypt to the new key from then on.

### 4. Entering the chat

When `ChatPage` mounts, it builds the `MessageCipher` and starts two things in parallel:

```
useChat       effect ──► GET /api/messages/conversations ──► decryptPreview() each ──► conversations
useChatSocket effect ──► new STOMP Client(wsUrl()).activate()
                             beforeConnect ──► connectHeaders = {Authorization: Bearer <getAccessToken()>}
                             onConnect ──► connected = true
                                         ├─ subscribe /user/queue/messages ──► receiveMessage (flow 7)
                                         ├─ subscribe /user/queue/groups   ──► receiveGroupEvent (flow 8)
                                         └─ subscribe /user/queue/errors   ──► showToast(error)
```

`beforeConnect` runs before every (re)connect, so a reconnect always uses a fresh token. The server checks the token
on CONNECT only. An open socket keeps working after the token expires, so refreshing the token never reconnects.

In development `StrictMode` runs effects twice. You will see the conversation request twice, and the socket will
connect, disconnect and connect again. This is expected and does not happen in production builds.

### 5. Searching for a user

```
UserSearch input ──► query ──► useUserSearch(query, chatApi, onError)
                                 │  q = query.trim(); empty -> results = []
                                 │  300 ms debounce (timer reset on every keystroke)
                                 ▼
                       chatApi.searchUsers(q, abortSignal) ──► GET /api/users/search?q=...
                                 │
                       results ──► <ul> of matches
```

When the query changes before the previous request finishes, the old request is **aborted** (not just ignored), and
the abort error is not shown as a toast. Clicking a result clears the query and calls `onSelect(username)`, the same
callback the conversation list uses (flow 6).

### 6. Opening a conversation

A chat is identified by a `ChatTarget`: `{type: 'direct', username}` or `{type: 'group', groupId}`. `targetKey()`
turns it into a string (`"u:bob"`, `"g:12"`). That string is used for `unread`, React keys and "is this the open
chat?" checks. `onSelect` in `ConversationList` is `useChat.openConversation`; `Sidebar` wraps `UserSearch`'s
username into a direct target first.

```
openConversation({type: 'direct', username: 'bob'})
  ├─ activeRef = target, active = target       ChatWindow title becomes "@bob", composer enabled
  ├─ messages = [], activeGroup = null         old chat cleared immediately
  ├─ unread['u:bob'] = 0                       badge disappears
  └─ chatApi.getHistory('bob', 0, 50) ──► GET /api/messages/bob?page=0&size=50   (newest first)
         │
         ├─ cipher.decrypt() every message
         ├─ if the open chat changed meanwhile ──► drop the result (user clicked another chat)
         └─ messages = mergeHistory(history reversed to oldest-first, messages that arrived live meanwhile)
```

For a group, two requests are loaded in parallel instead: `getGroup(id)` (`GET /api/groups/{id}`, the member list,
stored as `activeGroup`) and `getGroupHistory(id)` (`GET /api/groups/{id}/messages`).

`activeRef` mirrors `active` in a ref. That way async code (these requests, socket callbacks) always sees the *current*
chat, not the one captured when the callback was created. `mergeHistory` deduplicates by message `id`, so
a message that arrived over the socket during loading is not shown twice.

After `messages` or `active` change, `ChatWindow` scrolls to the bottom. A day divider appears before the first
message of each local calendar day.

### 7. Sending and receiving messages

The server echoes every message you send back to you on `/user/queue/messages`. So both directions go through the
same handler; the UI never adds a message optimistically. The server fans group messages out to every member's own
`/user/queue/messages`, so there is no per-group subscription.

```
MessageComposer submit
  │ content = text.trim(); empty -> ignored; button disabled while sending
  ▼
ChatPage.handleSend(content)
  │ group whose members haven't loaded yet ──► toast 'Still loading the group members…', return false
  │
  ├─ cipher.encrypt(active, content, member usernames)                        (see "Encryption" below)
  │     GET /api/users/public-keys?usernames=<recipients + me>
  │     ├─ my key on the server ≠ mine          ──► error "Your encryption key was changed on another device…"
  │     ├─ direct recipient without a key       ──► error "@bob hasn't set up encryption yet…"
  │     └─ envelope > 60,000 characters         ──► error "Message is too long for a chat this size"
  │        (errors ──► toast, return false; input keeps the text)
  │
  └─ useChatSocket.send(active, envelope)
        │ not connected -> return false ──► toast 'Not connected, retrying…'
        └ publish /app/chat.send {to, content} or {groupId, content} -> return true ──► composer clears the input

                         ─── server persists & delivers ───

/user/queue/messages frame (to the receiver / every group member, AND the sender)
  ▼
useChatSocket ──► useChat.receiveMessage(raw)
  │ queued: messages are decrypted one after another, so they're applied in arrival order
  │ cipher.decrypt(raw) ──► DisplayMessage {…, content: text, security}
  │ target = message.groupId ? the group : the participant who isn't me
  ├─ conversations: move/insert the chat at the top with this message as preview
  │                 (a group we don't know yet is left to the CREATED / MEMBER_ADDED event)
  ├─ if target is the open chat ──► append to messages (skip if id already present)
  └─ else if I'm not the sender ──► unread[key] += 1, showToast('New message from @sender' / '… in <group> …')
```

Server-side errors (e.g. "Recipient not found", "You are not a member of this group") come back on
`/user/queue/errors` and are shown as a toast.

### 8. Groups

```
"+ New group" (Sidebar) ──► dialog = 'create' ──► <GroupDialog>: name + MemberPicker
  └─ submit ──► useChat.createGroup(name, usernames) ──► POST /api/groups {name, members}
                  ├─ ok    ──► add the row, open the group, close the dialog
                  └─ error ──► toast; the dialog stays open

"Add members" (ChatWindow) ──► dialog = 'add' (existing members excluded from the picker)
  └─ submit ──► useChat.addMembers(usernames) ──► POST /api/groups/{id}/members {usernames}

"Leave" (ChatWindow, after confirm()) ──► useChat.leaveGroup() ──► DELETE /api/groups/{id}/members/me
  └─ row removed, chat closed

"N members" (ChatWindow) ──► dialog = 'settings' ──► <GroupSettingsDialog>: member list, admins tagged
  admins also get:
  ├─ Rename              ──► useChat.renameGroup(name)         ──► PATCH  /api/groups/{id} {name}
  ├─ Make / Remove admin ──► useChat.setAdmin(username, admin) ──► PATCH  /api/groups/{id}/members/{username} {admin}
  ├─ Remove (confirm())  ──► useChat.removeMember(username)    ──► DELETE /api/groups/{id}/members/{username}
  └─ Delete group (confirm()) ──► useChat.deleteGroup()        ──► DELETE /api/groups/{id}
```

Roles:

- The creator starts as the only admin. Admins can promote or demote others, but the last admin can't be demoted.
- When the last admin leaves, the longest-standing member becomes admin.
- Any member can add others. The group is deleted when its last member leaves.
- The buttons are only shown to admins, but the server enforces the rules (403).

Group messages are encrypted for the members in `activeGroup` at send time. Someone who joins later can't read
earlier messages (they show as "Unable to decrypt this message"). Members without a key are skipped.

The actions that return the updated group (`addMembers`, `renameGroup`, `setAdmin`, `removeMember`) go through
`updateActiveGroup`. It applies the group to `activeGroup` and the conversation row, so the open dialog updates in
place.

Every change is also pushed to the affected users on `/user/queue/groups` as a `GroupEvent`. Its type is one of
`CREATED`, `MEMBER_ADDED`, `MEMBER_LEFT`, `MEMBER_REMOVED`, `ROLE_CHANGED`, `RENAMED` or `DELETED`. It carries the
group after the change, the `actor`, and the `target` user for removals and role changes. `receiveGroupEvent`:

- drops the group when it was deleted, when I was removed (`target` is me), or when I left (e.g. from another tab).
  It shows a toast unless I did it myself ("@alice removed you from Team"). The settings dialog closes by itself
  because `activeGroup` becomes `null`.
- otherwise adds or renames the row ("@alice added you to Team" for a new one) and refreshes `activeGroup` if it's
  the open chat.

### 9. Access token refresh

The access token lasts 30 minutes. The refresh token is an HttpOnly cookie that page scripts can't read. Each
refresh rotates it, so it's single-use.

```
when?   timer: 2 min before expiresAt (REFRESH_MARGIN_MS)
        getAccessToken(): token within 2 min of expiry
        chatApi call answered 401: refresh once, retry the call once
            │
            ▼
AuthProvider.refresh(staleToken)   one refresh at a time per tab (shared promise)
  └─ refreshSession(staleToken)    navigator.locks 'chat-auth-refresh': one tab at a time
        ├─ another tab already stored a fresh token ──► use it (no request)
        └─ POST /api/auth/refresh (cookie) ──► new token + rotated cookie ──► saveSession ──► every tab updates
              ├─ 401 (session over: expired, revoked, logged in elsewhere) ──► session = null ──► AuthPage
              └─ network error ──► keep the old token while it's still valid; the timer retries in 30 s
```

The lock matters because the refresh token is single-use: two tabs refreshing at the same moment would otherwise
present the same token twice. The backend also tolerates a repeat within 10 seconds. Later than that, it treats a
repeat as theft and ends the session.

### 10. Connection loss

On socket close `connected` becomes `false` (red dot in `ChatHeader`). The STOMP client retries every 5 s
(`RECONNECT_DELAY_MS`), fetching a fresh token in `beforeConnect`, and re-subscribes in `onConnect`. While
disconnected, `send` returns `false` (flow 7).

Nothing pushed while you were disconnected is replayed over the socket. So on every connect after the first one,
`useChatSocket` calls `onReconnect`, which is `useChat.resync`:

```
resync()
  ├─ loadConversations()       GET /api/messages/conversations: new groups, removed groups, new previews
  └─ loadChat(open chat)       history again, merged by id into what's shown (+ group details for groups)
                                 └─ 403 for a group ──► I was removed / it was deleted meanwhile:
                                                       drop it, toast "You are no longer a member of that group"
```

Unread counts for messages missed in *other* chats are not recovered (they're client-side only). Those messages
appear when you open the chat.

### 11. Errors

```
any chatApi call ──► token = await getAccessToken()   (null ──► ApiError 401 'Session expired…')
  └─ request<T>(path, {token})
       ├─ 401 ──► refresh + retry once (flow 9); still 401 / session over ──► logged out
       ├─ other non-2xx ──► throw ApiError(body.error ?? 'Request failed (status)')
       └─ caller catches ──► getErrorMessage(err) ──► showToast / AuthPage or KeyGate error line
```

A 401 from `login` itself is not a session problem; it means a wrong password. `PUT /api/users/me/keys` answers a
wrong password with 403 (not 401) for the same reason.

### 12. Logout

`ChatHeader` (or `KeyGate`) button ──► `logout()`:

1. The session is removed from `localStorage`, `session = null`, and every tab shows `AuthPage`.
2. `POST /api/auth/logout` revokes the refresh token and clears the cookie (best effort; the next login replaces
   the cookie anyway).
3. `ChatPage` unmounts. `useChatSocket` cleanup calls `client.deactivate()`, and the toast timer is cleared. All
   chat state, including the decryption caches, lived inside `ChatPage`, so it is discarded and the next login
   starts clean.

The key pair stays in IndexedDB, so logging in again on the same device doesn't ask for the passphrase.

## Encryption

`crypto/` implements end-to-end encryption with Web Crypto only. The server stores public keys, an encrypted key
backup and encrypted messages; it never has anything that decrypts them.

**Identity**: one ECDH P-256 key pair per user. It is generated in the browser, and the private key is stored in
IndexedDB as a non-extractable `CryptoKey`, so page scripts can use it but never read it.

**Backup**: the private key's JWK is encrypted with AES-256-GCM under a key derived from the recovery passphrase
(PBKDF2-SHA256, 600,000 iterations, random 16-byte salt). The account name is bound in as associated data, so the
blob only decrypts for its owner. It is uploaded as a versioned JSON blob (`v`, `kdf`, `iter`, `salt`, `iv`, `ct`).
Use a passphrase different from the login password: the server sees the login password on every login.

**Messages**: each message is stored in `content` as a JSON envelope:

```
{ "e2ee": 1,
  "spk":  "<sender's public key at send time>",
  "iv": "…", "ct": "…",                         the text, AES-256-GCM with a fresh random message key
  "keys": { "alice": {"iv": "…", "wk": "…"},    the message key, wrapped for every recipient (sender included)
            "bob":   {"iv": "…", "wk": "…"} } }
```

- The wrapping key for each recipient is derived with ECDH from the sender's private key and the recipient's public
  key (cached per peer in `SharedKeyCache`). The recipient derives the same key from their private key and `spk`.
- Associated data binds the text to `sender>u:<receiver>` or `sender>g:<groupId>`, and each wrapped key to
  `sender>recipient`. So the server can't make a message appear to come from someone else, or move it to another
  chat, without decryption failing.
- Storing `spk` keeps history readable after the sender rotates their key.
- Each message is shown with a `security` value: `encrypted`, `unencrypted` (plain text from before E2EE; shown as
  "Not encrypted") or `unreadable` (not encrypted for my current key: I rotated, or joined the group later).

**Limits**: the server still sees metadata (who talks to whom, and when, plus group membership). Public keys are
not verified out of band, so a malicious server could hand out a fake key. There's no forward secrecy: a leaked
private key decrypts all past messages sent to it.

## Module reference

### Entry

- **`main.tsx`**: mounts the app into `#root` inside `StrictMode` and `AuthProvider`; fails loudly if `#root` is
  missing.
- **`App.tsx`**: the only "router". Passes the non-null `user` down as a prop, so `KeyGate`, `ChatPage` and below
  never have to handle "not logged in". `KeyGate` is keyed by username, so switching users starts it fresh.

### `api/`

- **`client.ts`**
  - `request<T>(path, {method, body, token, signal})`: JSON in/out. It adds `Authorization: Bearer` and sends
    cookies (`credentials: 'include'`). It throws `ApiError` (with `status`) on non-2xx, using the backend's
    `{"error": "..."}` message when there is one.
    - `wsUrl()`: the STOMP endpoint URL (see Configuration).
- **`endpoints.ts`**: the only place that knows URL paths.
  - `authApi`: `login`, `register`, `refresh`, `logout` (public; the refresh token travels in the cookie).
  - `createChatApi(authed)`: `searchUsers`, `getConversations`, `getHistory`. For groups: `createGroup`,
    `getGroup`, `addMembers`, `leaveGroup`, `renameGroup`, `deleteGroup`, `removeMember`, `updateMember`,
    `getGroupHistory`. For keys: `getMyKeys`, `putMyKeys`, `getPublicKey`, `getPublicKeys`. `authed` is a
    `request` with the token handling already filled in, so callers never deal with tokens.
    - `ChatApi` type: `ReturnType<typeof createChatApi>`, so it stays in sync automatically.

### `context/`

- **`AuthContext.ts`**: `AuthContext` and its value type. Kept separate from the provider so the provider file only
  exports a component (better hot reload).
- **`AuthProvider.tsx`**: owns the session. It provides `login`, `register`, `logout`, `getAccessToken`, the refresh
  timer, cross-tab sync, and `chatApi`. `chatApi` is built once and reads the token at call time, so a refresh
  doesn't recreate everything built on it. `user` keeps its identity while the token changes underneath.
- **`session.ts`**: `loadSession` / `saveSession` (localStorage), `needsRefresh`, `onSessionChange` (`storage`
  event), and `refreshSession` (Web Lock + "did another tab already refresh?" check).

### `crypto/`

- **`keyStore.ts`**: `saveKeyPair` / `loadKeyPair` / `deleteKeyPair` in IndexedDB `chat-keys`, keyed by username.
  `saveKeyPair` also asks for persistent storage so the browser doesn't evict it.
- **`keyBackup.ts`**: `generateIdentity`, `importIdentity`, `exportPublicKey`, `encryptBackup` / `decryptBackup`.
  `requireSecureCrypto()` fails early with a clear message on plain HTTP. `decryptBackup` rejects unknown formats
  and out-of-range iteration counts.
- **`identity.ts`**: `checkKeyStatus`, `setupKeys` (also used to rotate), `restoreKeys`, `changePassphrase`
  (re-encrypts the backup under a new passphrase; not wired into the UI yet).
- **`messageCrypto.ts`**: `Envelope`, `parseEnvelope`, `encryptMessage` / `decryptMessage`, `SharedKeyCache`.
- **`messageCipher.ts`**: `createMessageCipher(me, identity, chatApi)` returns `{encrypt, decrypt, decryptPreview}`.
  `decrypt` never throws: failures become `security: 'unreadable'`. Results are cached by sender, destination and
  ciphertext.

### `hooks/`

- **`useAuth()`**: `use(AuthContext)` with a clear error when used outside `<AuthProvider>`.
- **`useChat({me, chatApi, cipher, onNotify})`**: chat state, see flows 4, 6, 7, 8, 10. Returns
  `{conversations, unread, active, activeGroup, messages, receiveMessage, receiveGroupEvent, resync,
  openConversation, createGroup, addMembers, leaveGroup, renameGroup, removeMember, setAdmin, deleteGroup}`. The pure
  helpers `bumpConversation`, `upsertGroup` and `mergeHistory` at the top of the file hold the list logic.
- **`useChatSocket({getToken, onMessage, onGroupEvent, onReconnect, onError})`**: returns
  `{connected, send(target, content): boolean}`. The socket is created once per `ChatPage`. The callbacks are wrapped
  in `useEffectEvent`, so passing new callbacks on re-render never reconnects. STOMP destinations are in the
  `Destinations` constant.
- **`useUserSearch(query, chatApi, onError)`**: returns the matching `UserSummary[]`, see flow 5.
- **`useToast()`**: `{toast, showToast}`. It shows one message at a time; a new one replaces the old and restarts
  the 3.5 s timer. `showToast` is stable, so it's safe in dependency arrays.

### `components/auth/`

- **`AuthPage`**: Login / Register tabs (switching clears the error). `run(action)` wraps a submit: it sets `busy`,
  clears and then sets `error`. The forms don't know about the context; they only report what was submitted.
- **`LoginForm`**: username + password; trims the username.
- **`RegisterForm`**: name, username (min 3; letters, digits, `_` and `.`), password (min 6), and optional
  email / phone / bio. `toRegisterRequest` converts the form strings to the API shape. Browser validation (`required`,
  `minLength`, `type="email"`) runs first; if the backend rejects the data, its validation message is
  shown.

  Each form keeps its own field state, so switching tabs resets the form you leave.
- **`KeyGate`**: flow 3. It shows "Loading keys…", then the setup form (passphrase, confirmation, login password) or
  the restore form (passphrase, plus "Forgot passphrase? Start over"). It also has a Log out button. Once the key is
  ready it renders `children(identity)`.

### `components/chat/`

- **`ChatPage`**: the composition root of the chat. It builds the `MessageCipher`, calls `useToast`, `useChat` and
  `useChatSocket`, and passes their outputs down. `handleSend` encrypts for the open chat and hands the envelope to
  `socket.send`. It also owns which group dialog is open and computes the chat title.
- **`ChatHeader`**: name, `@username`, connection dot (`.dot.on` / `.dot.off`), Logout button.
- **`Sidebar`**: layout only: `UserSearch` above, "Conversations" heading with the "+ New group" button,
  `ConversationList` below.
- **`UserSearch`**: the search box and results list; owns `query`. Results are only shown while the query is
  non-empty.
- **`ConversationList`**: one row per direct chat (`@bob`) or group (`# Team`, preview `@sender: text` or "No
  messages yet"). Each row has an unread badge, and the open chat gets the `.active` highlight.
- **`ChatWindow`**: title, message list with day dividers, and composer; auto-scrolls to the newest message. `mine`
  (sender is me) decides the bubble side. For groups the title has "N members" (opens the settings dialog), "Add
  members" and "Leave".
- **`MessageBubble`**: the decrypted content and local time. `<time dateTime>` keeps the exact timestamp, and the
  full date is in the tooltip. `showSender` adds `@sender` on top (other people's messages in groups). Unreadable
  messages are styled differently, and unencrypted ones get a "Not encrypted" label.
- **`Modal`**: native `<dialog>` opened with `showModal()` on mount, with a title. The parent closes it by unmounting
  it; `onClose` also fires on Escape.
- **`GroupDialog`**: `mode` `'create'` (name + members) or `'add'` (members only). Closes on Cancel, Escape or a
  successful `onSubmit`.
- **`GroupSettingsDialog`**: the open group's members with admin tags. Admins also get a rename field, Make / Remove
  admin and Remove per member, and Delete group. `busy` allows one action at a time; destructive ones ask
  `confirm()` first.
- **`MemberPicker`**: search box + results like `UserSearch`. It picks several users, shown as removable chips;
  `exclude` hides users who can't be picked.
- **`MessageComposer`**: owns the input text. `maxLength` is 2,000 characters; the backend limits the whole
  encrypted envelope to 60,000. It is disabled while a message is being encrypted, and clears the input only when
  `onSend` resolves to `true`.
- **`Toast`**: renders nothing when there is no message; `role="status"` so screen readers announce it.

## Conventions

- Types for anything crossing the network live in `types/api.ts` and follow the backend DTO names (`ChatMessageDto` ->
  `ChatMessage`, `ConversationDto` -> `Conversation`).
- Catch errors as `unknown` and turn them into text with `getErrorMessage`.
- Components get data via props; only page-level components (`App`, `AuthPage`, `KeyGate`, `ChatPage`) call
  `useAuth`.
- Named constants for tunables: `TOAST_DURATION_MS`, `DEBOUNCE_MS`, `HISTORY_PAGE_SIZE`, `RECONNECT_DELAY_MS`,
  `REFRESH_MARGIN_MS`, `REFRESH_RETRY_MS`, `MAX_MESSAGE_LENGTH`, `MAX_ENVELOPE_LENGTH`, `MAX_GROUP_NAME_LENGTH`,
  `MIN_PASSPHRASE_LENGTH`, `PBKDF2_ITERATIONS`.
- The TypeScript config is strict, including `noUncheckedIndexedAccess` (e.g. `unread[name]` is
  `number | undefined`, hence `?? 0`).

### Adding a REST call

1. Add the request/response interfaces to `types/api.ts`.
2. Add a method to `createChatApi` (or `authApi` if it's public) in `api/endpoints.ts`.
3. Call it from a hook (e.g. `useChat`), catch with `getErrorMessage` and report through `onNotify`.

If the response contains message content, pass it through the `MessageCipher` before putting it into state.

### Adding a STOMP subscription

Add the destination to `Destinations` in `useChatSocket.ts`, subscribe in `onConnect`, and expose a new callback
option wrapped in `useEffectEvent`, the same way `onMessage` is.

## Going further

- Load older history on scroll (`getHistory` / `getGroupHistory` already take `page`)
- Show online status (`GET /api/users/{username}/online` exists on the backend)
- A settings screen for changing the recovery passphrase (`changePassphrase` in `crypto/identity.ts` already exists)
- Key verification (safety numbers), so users can detect a server swapping public keys
- Queue messages typed while disconnected instead of rejecting them
- Persist unread counts server-side; today they reset on reload
- Add tests (Vitest + React Testing Library); the pure helpers in `useChat.ts`, `RegisterForm.tsx` and the
  `crypto/` round trips are easy starting points
