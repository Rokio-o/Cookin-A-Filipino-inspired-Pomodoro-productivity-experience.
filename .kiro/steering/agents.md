# Cookin' – Agent Guidelines

## Project Overview

Cookin' is a web-based Filipino-inspired Pomodoro productivity app. Users complete focus sessions to earn virtual Peso, then spend it on ingredients to cook traditional Filipino dishes. The core loop is: **Focus → Earn → Cook**.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React + Vite |
| Backend | Cloudflare Workers (REST API) |
| Database | Cloudflare D1 (SQLite-compatible) |
| Real-time | Cloudflare Durable Objects (private study sessions) |
| Deployment | Cloudflare Pages + Workers |
| Language | TypeScript throughout |

## Project Structure

```
cookin/
├── frontend/              # React + Vite app
│   ├── src/
│   │   ├── components/    # Reusable UI components
│   │   ├── pages/         # Route-level page components
│   │   ├── hooks/         # Custom React hooks
│   │   ├── context/       # React context (auth, language, etc.)
│   │   ├── i18n/          # English and Filipino (Tagalog) translations
│   │   ├── assets/        # Placeholder images and icons
│   │   └── lib/           # API client utilities
├── backend/               # Cloudflare Workers
│   ├── src/
│   │   ├── routes/        # API route handlers
│   │   ├── middleware/     # Auth, validation middleware
│   │   ├── db/            # D1 query helpers and schema
│   │   └── durable/       # Durable Object for study sessions
│   └── wrangler.toml
└── shared/                # Shared TypeScript types
```

## Core Domain Rules (always enforce)

### Peso & Rewards
- Only **completed** Pomodoro sessions generate Peso. Paused, cancelled, or incomplete sessions get nothing.
- The backend validates every session before awarding Peso — the frontend never self-awards.
- Repeated reward claims for the same session ID are rejected (idempotency key).
- Peso cannot be transferred between users or purchased with real money.
- Camera-assisted sessions may earn **additional** Peso, subject to backend validation, but camera is never mandatory.

### Ingredients & Recipes
- Each recipe has its own predefined ingredient list. Ingredients bought for Recipe A do **not** count toward Recipe B.
- Purchasing ingredients does not automatically complete a recipe — the user must complete the cooking activity.
- Duplicate ingredient purchases for already-fulfilled requirements are blocked.
- The backend calculates total ingredient cost; the frontend never trusts client-submitted prices.

### Cooking & Achievements
- A recipe is only added to the user's collection after the backend confirms cooking completion.
- Achievements are evaluated server-side using verified cooking records, not frontend counts.
- Duplicate cooking records do not increase achievement progress.

### Private Study Sessions
- All participants share one synchronized Pomodoro timer controlled by the host.
- Each participant earns Peso **independently** in their own account.
- Sessions never share wallets, ingredient inventories, recipe collections, or achievements.
- Joining a session alone does not qualify a user for rewards — they must satisfy completion requirements.

### Language
- Default language: **English**. Alternative: **Filipino (Tagalog)**.
- Translations cover UI labels, menus, buttons, notifications, and system messages.
- Recipe names may retain their Filipino names even in English mode.
- Language preference is stored per user account; switching language never affects Peso or progress.

## Security & Data Integrity

- **The frontend must never directly modify database records or user balances.**
- All state-changing operations go through backend API endpoints.
- Use JWT or Cloudflare Access for authentication.
- Use parameterized queries for all D1 operations — no string interpolation in SQL.
- Backend uses idempotency keys to prevent duplicate Pomodoro reward claims.

## API Design Conventions

- REST API, JSON request/response bodies.
- All endpoints under `/api/v1/`.
- Auth header: `Authorization: Bearer <token>`.
- Error responses: `{ "error": { "code": "ERROR_CODE", "message": "..." } }`.
- Success responses: `{ "data": { ... } }`.
- HTTP status codes must be semantically correct (200, 201, 400, 401, 403, 404, 409, 500).

## Frontend Conventions

- Use React functional components and hooks only — no class components.
- Use React Context for global state (auth, Peso balance, language).
- API calls go through a typed `api` client in `src/lib/api.ts` — never `fetch` directly in components.
- Use `i18n` utility for all user-facing strings — no hardcoded English strings in JSX.
- Assets that are not yet designed should use placeholder components (colored divs, emoji, or simple SVG), clearly marked with `// TODO: replace with final asset`.

## 3-Hour Build Scope

Given the time constraint, prioritize in this order:
1. Auth (register/login)
2. Pomodoro timer with Peso reward
3. Recipe browsing (one environment minimum)
4. Ingredient purchase flow
5. Cooking completion
6. User profile + achievements (basic)
7. Private study sessions (if time allows)
8. Language switching (if time allows)

Placeholders are acceptable for: illustrations, environment backgrounds, dish images, cooking animations, and camera integration.
