# Fore — Design Spec

**Date:** 2026-08-20
**Status:** Approved design, ready for implementation planning

## Overview

Fore is a minimalist web app in the spirit of *Yo*. Instead of "Yo", golfers send a
**Fore** — a single, message-free signal that says "I'm teeing off" — tagged with the
sender's geolocation. Recipients see Fores in a live in-app feed.

The first release is a web app only (no native client). It uses in-app notifications and
a live feed, and is architected so browser-native web push notifications can be added in a
later release without reworking feature code.

## Goals

- Send a Fore (the signal + location + time) to friends and/or a public feed.
- Maintain a mutual friends list.
- See received Fores in a live-updating feed.
- Keep the interaction pure and simple, true to Yo.

## Non-Goals (this release)

- Native mobile clients.
- Browser-native web push notifications (architected for, not built).
- Nearest-golf-course lookup / course database (future feature; raw coordinates for now).
- Email verification and password reset.
- Free-text messages attached to a Fore.

## Tech Stack

- **Framework:** Next.js (App Router), React, TypeScript throughout.
- **Database:** Postgres via Prisma ORM.
- **Auth:** Session-based via signed, HTTP-only cookie. Passwords hashed (bcrypt/argon2).
- **Live feed:** Server-Sent Events (SSE) — a single streaming endpoint pushes new Fores
  to connected clients.
- **Deploy:** Single Next.js app + a Postgres instance.

### Why this stack

For a low-frequency broadcast like a Fore, SSE + Postgres is the sweet spot: minimal
infrastructure, one TypeScript codebase, one deployable, and a clean seam to add native
web push next release. Websockets would be overkill; a BaaS would trade control for
convenience we don't need given the simple schema and minimal auth.

## Architecture

Feature-oriented modules, each with its own data access, API handlers, and UI, talking
through typed interfaces so they remain independently understandable and testable:

- `auth` — registration, login, logout, session.
- `friends` — requests, accept/decline, friends list.
- `fores` — creating a Fore, fan-out to recipients.
- `feed` — assembling and streaming a user's feed.

### Delivery abstraction

Delivery is wrapped behind a `Notifier` interface:

```
Notifier.notify(recipientIds, fore)
```

- **Now:** `SseNotifier` pushes to connected SSE clients.
- **Later:** `WebPushNotifier` slots in beside it (VAPID) with no changes to feature code.

## Data Model

### User
| field | notes |
|---|---|
| id | primary key |
| username | unique |
| email | unique |
| passwordHash | hashed password |
| createdAt | timestamp |

### Friendship
| field | notes |
|---|---|
| id | primary key |
| requesterId | user who sent the request |
| addresseeId | user who received the request |
| status | `pending` \| `accepted` |
| createdAt | timestamp |
| respondedAt | timestamp, set on accept/decline |

A single row represents the relationship. "Friends" = an `accepted` row with the current
user as either `requesterId` or `addresseeId`.

### Fore
| field | notes |
|---|---|
| id | primary key |
| senderId | user who sent the Fore |
| latitude | nullable (geolocation may be denied/unavailable) |
| longitude | nullable |
| createdAt | timestamp |
| isPublic | boolean — whether this Fore also appears in the global public feed |

A Fore carries no free-text message — just the signal, location, and time.

**Audience is a combination, not an enum.** A single Fore can target friends *and* be
public at the same time. This is modeled by two independent facts: `isPublic` (does it hit
the global feed?) and the set of `ForeRecipient` rows (which specific users receive it
directly). "All friends" creates recipient rows for every friend; "specific friends"
creates rows for the selected subset; "public" sets `isPublic = true`. Any combination is
valid, including public-only (no recipient rows).

### ForeRecipient
| field | notes |
|---|---|
| id | primary key |
| foreId | the Fore |
| recipientId | targeted user |
| readAt | nullable; set when the recipient views it |

Rows are created for **targeted** delivery (`friends`, `specific`). **Public** Fores are
read from the global feed rather than fanned out per user.

## Core Flows

### Registration / login
- `POST /api/auth/register` — create user, hash password, start session.
- `POST /api/auth/login` — verify credentials, start session.
- `POST /api/auth/logout` — clear session.
- Session cookie gates all authenticated routes.

### Friends
- Search users by username, then send a request: `POST /api/friends/requests`.
- View incoming requests; accept/decline: `PATCH /api/friends/requests/:id`.
- View friends list (accepted rows in either direction).

### Sending a Fore
1. Client requests browser geolocation → lat/long (graceful fallback if denied).
2. User picks audience: **all friends**, **specific friends** (multi-select), and/or
   **public** — any combination.
3. `POST /api/fores` with coords + audience selection (`isPublic` flag and/or a set of
   target friend ids; "all friends" expands to the full friends list server-side). The
   server creates the Fore, sets `isPublic`, fans out `ForeRecipient` rows for the targeted
   users, and pushes to the `Notifier`.

### Feed / receiving
- **Your feed** = public Fores + Fores where you are a recipient, newest first. Each item
  shows sender, relative time, and a map/coords link.
- **Live:** the SSE stream appends new relevant Fores in real time and shows an in-app
  notification indicator. Unread count clears as items are viewed (`readAt`).

## Error Handling

- **Geolocation denied/unavailable:** location is optional at the API level; a Fore can be
  sent without coords. The feed shows "location unavailable" for such Fores. User may retry.
- **Auth failures:** clear 401s redirect to login; duplicate username/email → friendly 409.
- **SSE drop:** client auto-reconnects and refetches the feed to catch anything missed
  while disconnected.
- **Validation:** coordinate ranges checked; audience validated; self-friending and
  duplicate friend requests rejected.

## Testing

- **Unit:** friendship state logic (request/accept, dedup, symmetric lookup) and fan-out
  logic.
- **API/integration:** auth; sending a Fore for each audience type; feed contents and
  visibility rules.
- **Targeted delivery:** a focused test that a targeted Fore reaches exactly the intended
  recipients and that public Fores are visible to all.

## Future Considerations

- Browser-native web push (`WebPushNotifier` via VAPID) — architecture already accounts for it.
- Nearest-golf-course lookup from coordinates (course dataset + spatial lookup).
- Email verification and password reset.
- Native mobile clients.
