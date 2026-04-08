# Architecture Overview

Capuchin features a thoroughly decoupled Full-Stack architecture, physically splitting out the presentation layer from the API layer payload rules.

## High-Level Component Diagram
`(User interacts) -> [React Frontend] -> HTTP JSON (via Fetch) -> [Go API Router] -> [Services] -> [Database]`

## Backend Service Integration (`/backend`)
The backend is crafted around a Clean Architecture methodology, segmenting files rigidly into domains.

### Request Flow
1. **Router Map (`cmd/server/main.go` & `internal/routes/`)**
   Traffic hits `:8080` where Gin routes the query to a pre-defined path.
2. **Middleware Wall (`internal/middleware/`)**
   Before reaching any data operation, the payload traverses Auth Middleware which extracts the JWT, verifies structural integrity, blocks blacklisted tokens via DB, and strictly injects the `userID` context.
3. **Handlers (`internal/handlers/`)**
   The application intercepts raw HTTP context, performs JSON `ShouldBind` verifications mapping into ad-hoc structs, and routes clean domain objects to Services.
4. **Services (`internal/services/`)**
   Contains purely agnostic business code (hashing passwords, updating rows) completely decoupled from Gin. Services yield distinct native `Errors` rather than abstract ones.
5. **Database (`internal/database/`)**
   Execution layer touching Postgres securely mapped with parameterized strings (`$1`, `$2`).

## Frontend Integration (`/frontend`)
The presentation layer behaves entirely reactive to API context.

### The `useTodos` Architecture
Our `useTodos` hook acts as a sophisticated state-balancer ensuring optimal offline UX.
- If **Guest User**: Changes write persistently into browser `localStorage` as `capuchin_guest_todos`.
- If **Logged In User**: Data traverses to `todosApi.create()` seamlessly fetching and writing to the database.

It employs Optimistic UI updates. For example when toggling a Todo state, the UI flips instantly. If the upstream network fetch fails, the hook gracefully rolls back the UI state in the `catch` block.
