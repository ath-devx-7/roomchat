# RoomChat

**Live app:** https://roomchat-y3wl.onrender.com

RoomChat is a full-stack real-time communication platform that allows authenticated users to create and join chat rooms using unique room codes. Unlike traditional request-response web applications, RoomChat leverages WebSockets to provide instant message delivery, live presence updates, room invitations, and moderation actions without requiring page refreshes.

The project was built to explore modern real-time web application architecture on ASGI, while implementing features commonly found in collaborative communication platforms. It started on Django and Django Channels and was later migrated to FastAPI, with a small in-house WebSocket and Redis pub/sub layer in place of Channels.


## Key Features

- 🔐 **Authentication System** – User registration, login, and session-based authentication.
- 👥 **Friend Management** – Send, accept, and remove friend requests.
- 🏠 **Room-Based Chat** – Create or join rooms using unique 6-character room codes. Rooms are ephemeral: once in use, a room is deleted as soon as its last member disconnects (see [Room lifecycle](#room-lifecycle)).
- 🔑 **Private Rooms** – Optional password protection and a configurable capacity of 2–100 members [default 10].
- ⚡ **Real-Time Messaging** – Instant message delivery using WebSockets and a Redis pub/sub channel layer.
- 💬 **Message Actions** – Reply to, edit, and delete messages.
- 👤 **Presence Tracking** – Live active-user list with join/leave notifications.
- 📨 **Room Invitations** – Invite friends to rooms with real-time notification delivery.
- 🛡️ **Room Moderation** – Kick users, transfer ownership, and delete rooms. A kick persists for the life of the room: the removed user cannot rejoin it.
- 🔄 **Live Synchronization** – Messages, presence, and room events update without page refreshes.


## Tech Stack
 
| Layer | Technology |
|---|---|
| Backend framework | FastAPI (on Starlette) |
| Data Validation and serialization | Pydantic v2 |
| Database access | SQLAlchemy 2.x, migrations with Alembic |
| Real-time layer | In-house WebSocket consumers (`roomchat/realtime.py`) |
| ASGI server | uvicorn |
| Database | PostgreSQL |
| Channel layer | Redis (`redis.asyncio`, pub/sub) |
| Admin panel | sqladmin |
| Frontend | React 19, react-router, Tailwind CSS, shadcn/ui (Radix) |
| Frontend build | Create React App via craco |
| Protocol | WebSockets (alongside a JSON HTTP API) |

## Architecture Overview

RoomChat is a React single-page app talking to a FastAPI backend that serves both a JSON API and
WebSockets from one ASGI application.

- **HTTP** is a JSON API under `/api/` (authentication, friend management, room creation, room
  history), plus the shell page that boots the SPA. Every non-API path returns that shell, so
  client-side routes survive a refresh or a pasted link.
- **WebSockets** handle real-time messaging, active user updates, room invitations, and moderation
  events.

Both are authenticated by the same server-side session cookie, so signing in over HTTP is what authorises
the WebSocket handshake.

```text
Browser
   │
   ▼
ASGI Application
   │
┌──┴──┐
│     │
▼     ▼
HTTP  WebSocket
│       │
JSON   Consumers
API      │
+ SPA    │
shell    │
│       │
└───┬───┘
    ▼
 Database
```

The application uses room-based channel groups for message broadcasting and a `RoomMembership` model for real-time presence tracking. The channel layer is backed by Redis, so broadcasts cross process boundaries and the application can be run with multiple ASGI workers.

### Room lifecycle

Rooms are throwaway sessions, not persistent channels. `RoomMembership` doubles as the presence table — a row is created when a user's WebSocket connects and deleted when it disconnects — and **when the last member disconnects, the room is deleted along with its entire message history.** Closing the last tab is enough.

Two other ways a room ends: the owner can delete it outright, or transfer ownership to another connected member and leave.

Kick bans hang off the room row and are removed by the same cascade, so a kick lasts exactly as long as the room does and there is no unban flow to build.

Cleanup and message history each have a gap, listed under [Known limitations](#known-limitations).

## Design decisions

### Sessions instead of JWT

I wanted to be able to take away a user's access at once. A JWT (a signed token the client holds)
stays valid until it expires, so I keep sessions in the database, where deleting the row makes the
next request or WebSocket handshake anonymous. The cost is a database lookup for the session on
each signed-in request. The session is only checked when a WebSocket opens, so deleting it does not
close a socket that is already open.

### Redis pub/sub instead of an in-memory layer

An in-memory layer only reaches sockets inside its own process. With Redis pub/sub, a room event
reaches every process that has a member of that room connected. Redis does not store these events,
so I accepted that anything published while it is down is lost. Redis also holds the rate-limit
counters, so login, sign-up and joining by code fail during an outage too.

### From Django Channels to FastAPI

When I moved the app from Django to FastAPI, I replaced Channels with a small in-house layer in
`roomchat/realtime.py`. It covers only the parts of Channels this app used: consumers, groups and
Redis delivery. Channels depends on Django, so keeping it would have meant keeping Django installed
as well. The cost is that connection handling, cleanup and Redis errors are now my code to maintain,
and it supports only a single Redis host.

### Kicks stored as bans

A broadcast can be lost, so a kick must not depend on message delivery. I write a ban row and remove
the member in one database commit before telling their socket to close, and both the room API and the
WebSocket check for a ban on entry. Only sending a "kicked" event would have been simpler, but the
user could reconnect straight away. Closing the open socket still goes through Redis, so if that one
event is lost, the socket stays open and the ban only applies the next time the user tries to enter.

### One socket per user per room

Presence tracks one socket per user. With two tabs open, a kicked user could keep one alive, and
the room could be deleted while someone was still in it. Now the newest socket takes over and the
old one is closed, instead of the app tracking every tab separately. The cost is that you cannot
keep the same room open on a laptop and a phone at the same time.

### Validating WebSocket messages by type

A client can send any JSON over a WebSocket. I use Pydantic discriminated unions, where the
message's `type` field picks the schema, so every message is validated before a handler runs. The
alternative is checking fields by hand inside each handler. The cost is that each new message type
needs a schema, a place in the union and an entry in the handler table, and forgetting that last
entry means the message is silently ignored.

### React bundle committed to the repo

Render's Python runtime has no npm, so I build the frontend locally and commit the result. The
alternative is hosting it separately, but serving it from the same origin as the API keeps cookies
and routing simple. The cost is generated files in git and a manual build step after every frontend
change (step 8 of [Installation & Setup](#installation--setup)).

### Rooms deleted when the last member leaves

Rooms are temporary by design, as described in [Room lifecycle](#room-lifecycle). The app checks for
an empty room when a member disconnects, and deleting the room row removes everything attached to it.
The alternative is to keep rooms until the owner deletes them. The cost is that there is no grace
period: if the only person in a room refreshes the page or loses their connection, the room and its
messages are gone.

### One uvicorn worker on Render

`render.yaml` sets `--workers 1` explicitly, so Render's `WEB_CONCURRENCY` setting cannot change it.
The alternative is several workers, which the Redis layer allows. With one, a single process carries
all HTTP and WebSocket traffic, and a normal restart closes every socket and so ends every live room.

## Feature gaps

The UI is deliberately a little larger than the backend: some affordances are visible but not yet
functional (avatars, friend presence, member counts on invitations, typing indicators, password
reset). They are known gaps rather than bugs, so check this list before assuming something is
broken.

## Known limitations

- The capacity check and the join are separate steps, so two users arriving together can both take
  the last slot and push a room over its limit. Locking the room row for both steps would fix it.
- Opening a room loads its oldest 100 messages instead of the newest. Anything beyond that is not
  sent to the client.
- A room that is created but never entered is never deleted. Cleanup only runs when a WebSocket
  disconnects, and a room is created by an ordinary HTTP request, so there is nothing to trigger it.
- There is no CI pipeline, so the tests only run when I run them. There is no monitoring beyond
  Render's own health check.

## Prerequisites

Make sure you have the following installed on your machine:
- [Python 3.13+](https://www.python.org/downloads/) (the deployment pins 3.13.5)
- [pip](https://pip.pypa.io/en/stable/installation/) (Python package manager)
- **Node.js 18+ and Yarn** — *only if you intend to change the frontend.* The compiled bundle is
  committed to `static/react/`, so running the app does not require Node at all.
- **PostgreSQL 14+** — the application database
- **Redis 7+** — backs the real-time channel layer. All real-time features (messaging, presence, invitations, moderation) stop working without it.

The quickest way to get both services running, identically on any OS, is Docker:

```bash
docker run -d --name roomchat-postgres --restart unless-stopped \
  -e POSTGRES_DB=roomchat -e POSTGRES_PASSWORD=your_db_password \
  -p 5432:5432 postgres:16-alpine

docker run -d --name roomchat-redis --restart unless-stopped \
  -p 6379:6379 redis:7-alpine
```

Or install them natively — `apt install postgresql redis-server` on Debian/Ubuntu, `brew install postgresql redis` on macOS, or on Windows the PostgreSQL installer plus [Memurai](https://www.memurai.com/) (Redis has no official Windows build).

## Installation & Setup

Follow these steps to get your development environment running:

**1. Clone the repository**
```bash
git clone https://github.com/ath-devx-7/roomchat.git
cd roomchat
```

**2. Create and activate a virtual environment (Recommended)**
```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# macOS/Linux
python3 -m venv .venv
source .venv/bin/activate
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Set up environment variables**
Copy the example environment file to create your own configuration:
```bash
# Windows
copy .env.example .env

# macOS/Linux
cp .env.example .env
```
Next, you need to generate a new `SECRET_KEY`. Run the following command:
```bash
python -c "import secrets; print(secrets.token_urlsafe(50))"
```
Open the `.env` file and replace `your_generated_secret_key_here` with the key that was just printed in your terminal.

Then set the remaining values to match your setup:

| Variable | Notes |
|---|---|
| `SECRET_KEY` | Generated with the command above. |
| `DEBUG` | `True` for local development. |
| `ALLOWED_HOSTS` | Comma-separated list; `*` is fine locally. |
| `CSRF_TRUSTED_ORIGINS` | Optional locally; only needed when the site is served from another origin (e.g. behind a TLS proxy). |
| `DB_NAME` / `DB_USER` / `DB_PASSWORD` / `DB_HOST` / `DB_PORT` | Must match your PostgreSQL server. |
| `REDIS_URL` | Optional — defaults to `redis://127.0.0.1:6379/0` if left unset. |

**5. Create the database**
```bash
createdb -U postgres roomchat
```
Skip this if you used the Docker command above — `POSTGRES_DB=roomchat` already created it.

**6. Apply database migrations**
```bash
alembic upgrade head
```

**7. Create an admin user (Optional)**
```bash
python -m roomchat.cli createsuperuser
```
It asks for a username, an optional email and a password, and creates a staff user. That gives you the admin panel at `http://127.0.0.1:8000/admin/` (it has its own login), where rooms, memberships, invitations, messages and friendships are all browsable. Handy during development for watching presence rows appear and disappear as users connect.

**8. Build the frontend (only if you changed it)**

The production bundle in `static/react/` is committed, so you can skip this entirely unless you have
edited something under `frontend/src/`:
```bash
cd frontend
yarn install
yarn build          # writes ../static/react/js/main.js and ../static/react/css/main.css
cd ..
```
Commit the rebuilt bundle along with your source change — the deployment has no Node runtime and
builds nothing, so an uncommitted bundle means your change never reaches the browser. Restart the
server after a build: asset URLs carry a content hash that is computed once per server process.

For faster iteration, `yarn start` runs the CRA dev server on `:3000` and proxies HTTP to the backend on
`:8000`. It does not reliably proxy WebSockets, so verify anything real-time against a real build.

**9. Run the development server**

Make sure PostgreSQL and Redis are both running first. The server starts fine without Redis, but every real-time feature will silently fail once you use the app, so it is worth confirming:
```bash
docker exec roomchat-redis redis-cli ping    # -> PONG
```
Then start the server:
```bash
uvicorn roomchat.asgi:application
```
There is deliberately no `--reload`: every restart closes all WebSockets, and a room is deleted when its last member disconnects.

The application will be available at `http://127.0.0.1:8000/`.

## Running the tests

The suite (pytest) covers validation-error formatting, the Pydantic error middleware, Redis channel-layer delivery between independent layer instances, live consumers driven through an in-process `WebsocketCommunicator` (the notification socket, the room password gate, kick-ban enforcement across both entry points), the JSON auth endpoints, and the SPA shell — including that client-side routes survive a hard refresh and that `/api/` paths never fall through to it.

```bash
pip install -r requirements-dev.txt
pytest
```

Two things to know before you run it:

- **PostgreSQL and Redis must both be running.** There is no in-memory channel-layer override in the test settings, so the suite stops before running any test if Redis is unreachable. It creates its own database, `test_<DB_NAME>`, and drops it at the end, so the database user needs permission to create databases (the default `postgres` superuser has it).
- **Don't run the suite while a dev server is live on the same Redis.** The tests use fixed channel-group names, and Redis pub/sub is not scoped by database number — so pointing the suite at a different `/N` will not isolate it from a running server. The suite checks for this and refuses to start.

## How this was built

I designed the backend. I planned the Django to FastAPI migration and carried it out in phases with
Claude Code. The frontend was built with AI tools.
