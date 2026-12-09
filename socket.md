# Socket.io — Connection, Authentication & Events

> **Source of truth:** the DoneBuddy NestJS API (`Doneshops/donebuddy-nest`, `src/infra/realtime/realtime.gateway.ts`,
> event registry `src/modules/api-docs/socket-events.ts`). Last updated **2026-12-09**.
> Production runs with **`SOCKET_REQUIRE_AUTH=true`**: the access token is mandatory. Token lifecycle: [auth.md](./auth.md).
> This page replaces the connection / authentication parts of [chat.md](./chat.md) and [shared-cart.md](./shared-cart.md).

## 1. Connect

```js
import { io } from "socket.io-client";

const socket = io("https://done.gloryfitclub.com", {
  path: "/socket.io",
  transports: ["websocket"],
  auth: { token: accessToken },   // the access token, with or without "Bearer "
});
```

- **Identity comes from the token only.** The server reads the user id from the JWT; any `userId` in the query or in
  event payloads is ignored. Remove `?userId=` from the app — on its own it is refused.
- Also accepted (prefer `auth.token`): `?token=<jwt>` or an `Authorization: Bearer <jwt>` header.
- The server checks the token signature and expiry, that the account is active, and that the token's session is still
  live (not logged out).

## 2. Handshake errors — `connect_error`

```js
socket.on("connect_error", async (err) => {
  const code = err.data?.code;            // stable code; err.message is English text
  if (code === "ACCESS_TOKEN_EXPIRED") {
    await refreshTokens();                // POST /api/auth/refresh (single-flight)
    socket.auth.token = newAccessToken;
    socket.connect();
  } else if (["SESSION_REVOKED", "AUTH_TOKEN_MISSING", "ACCESS_TOKEN_INVALID", "ACCOUNT_NOT_FOUND",
              "ACCOUNT_INACTIVE", "ACCOUNT_BLOCKED"].includes(code)) {
    logoutLocally();                      // clear tokens, go to login
  }
  // no code: network problem → socket.io retries by itself
});
```

| `err.data.code` | `err.message` | Client action |
|---|---|---|
| `AUTH_TOKEN_MISSING` | `Unauthorized: authentication token required` | login |
| `ACCESS_TOKEN_INVALID` | `Unauthorized: <jwt error>` | login |
| `ACCESS_TOKEN_EXPIRED` | `Unauthorized: jwt expired` / `token expired` | refresh, set `socket.auth.token`, reconnect |
| `SESSION_REVOKED` | `Unauthorized: session expired or revoked, please login again` | login |
| `ACCOUNT_NOT_FOUND` | `Unauthorized: account not found` | login |
| `ACCOUNT_INACTIVE` / `ACCOUNT_BLOCKED` | `Unauthorized: account is not active` | show message, login |

## 3. While connected — `auth_error`

The server closes an open socket in two cases and tells the client why first:

```js
socket.on("auth_error", ({ code, message }) => { /* the socket is closed right after */ });
```

| `code` | When | Client action |
|---|---|---|
| `ACCESS_TOKEN_EXPIRED` | the access token used for this connection expired (1 hour) | refresh, set `socket.auth.token`, `socket.connect()` |
| `SESSION_REVOKED` | logout, logout-all, password change from another device, account deleted, refresh-token theft | login |

Best practice: after **every** token refresh, set `socket.auth.token` to the new token and reconnect, so the socket
never reaches its expiry. A server-side disconnect does not auto-reconnect in socket.io; call `socket.connect()`.

## 4. Rooms and membership

| Client → server | Payload | Check |
|---|---|---|
| `join_conversation` | `{ conversationId }` | the token's user must be a participant of the conversation (DB), else ignored |
| `leave_conversation` | `{ conversationId }` | — |
| `join_shopping_session` | `{ sessionId }` | the token's user must be a participant of the session's conversation, else ignored |
| `leave_shopping_session` | `{ sessionId }` | — |
| `typing` | `{ conversationId, userName, isTyping, isRecording, participantIds? }` | participants only; delivered to real participants only |
| `join` (legacy) | `{ receiverId }` | joins only the pair room of the token's own user; use `join_conversation` instead |

Denied joins are ignored silently (no event); the REST endpoints return `403` for non-participants
(messages, reactions, edit/delete own messages only, shopping-session endpoints).

Shopping session flow: `GET /api/shopping-sessions/conversation/{conversationId}/active` →
`POST /api/shopping-sessions/{id}/join` → socket `join_shopping_session { sessionId }`.

## 5. Server → client events

| Event | Sent to | Trigger | Payload |
|---|---|---|---|
| `auth_error` | the socket | token expired / session revoked (then closed) | `{ code, message }` |
| `catalog_updated` | every client | Shopify product/inventory changes (batched ~400 ms) | `{ shop, source, products: [{ id, gid, handle, deleted? }], collections, inventory, at }` |
| `order_updated` | the buyer | order webhooks / admin actions | `{ uuid, orderNumber, displayStatus, status, paymentStatus, fulfillmentStatus, updatedAt }` |
| `new_message` | `conversation_<id>` (not the sender) + participants | message sent | `{ conversationId, message: { id, conversationId, senderId, type, content, meta, mentions, createdAt, readAt, sender, … } }` |
| `last_message_update` | each participant | message sent | `{ conversationId, lastMessage, unreadCount }` |
| `messages_read` | `conversation_<id>` | `PATCH /api/messages/:conversationId/read` | `{ conversationId, readBy, messageIds }` |
| `message_edited` | `conversation_<id>` | edit | `{ conversationId, message: { id, content, editedAt, originalContent } }` |
| `message_deleted` | `conversation_<id>` | delete | `{ conversationId, messageId }` |
| `message_reaction_added` / `message_reaction_removed` | `conversation_<id>` | reactions | `{ conversationId, messageId, reaction }` / `{ conversationId, messageId, reactionId, profileId }` |
| `conversation_created` / `conversation_updated` / `conversation_deleted` | each participant | conversation endpoints | `{ conversation }` / `{ conversationId }` |
| `participant_added` / `participant_removed` / `participant_promoted` | each participant | group endpoints | `{ conversationId, participant }` / `{ conversationId, participantId }` |
| `user_online` / `user_offline` | `conversation_<id>` | presence | `{ userId, conversationId }` |
| `typing` | `conversation_<id>` + other participants | client `typing` | `{ conversationId, userId, userName, isTyping, isRecording }` |
| `session:started` | `conversation_<id>` | `POST /api/shopping-sessions/start` | `{ sessionId, conversationId, hostId, status, participants }` |
| `session:joined` | `shopping_session:<id>` | join | `{ sessionId, profileId, participant: { id, displayName, avatarUrl } }` |
| `session:ended` | `shopping_session:<id>` | end | `{ sessionId, status, copiedItemsCount, generatedCarts }` |
| `session:item_added` / `session:item_updated` | `shopping_session:<id>` | cart item add / update | `{ sessionId, item }` |
| `session:item_removed` | `shopping_session:<id>` | delete item | `{ sessionId, itemId }` |
| `session:item_like_toggled` | `shopping_session:<id>` | like | `{ sessionId, itemId, profileId, liked, likesCount }` |
