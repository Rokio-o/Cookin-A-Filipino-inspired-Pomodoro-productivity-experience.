# 🍳 Cookin'
### Turn Focus Time into Filipino Flavors.

> A Filipino-inspired Pomodoro productivity web app. Complete focus sessions, earn virtual Peso, and cook traditional Filipino dishes.

---

## What is Cookin'?

Cookin' gamifies productivity using the Pomodoro technique. Every completed focus session rewards you with **Peso** — virtual currency you spend on ingredients to cook Filipino dishes across three environments: **Home**, **Street Food**, and **Fiesta**.

The core loop: **Focus → Earn → Cook → Collect**

---

## Features

- ⏱ **Pomodoro Timer** — Configurable focus and break durations. Earn ₱25 per completed session.
- 📷 **Camera Bonus** — Optionally enable your camera for an extra ₱5 per session.
- 🍚 **Filipino Cooking Environments** — Home (Lutong Bahay), Street Food (Meryenda sa Labas), Fiesta (Pyestang Pagkain).
- 🛒 **Ingredient System** — Browse recipes, buy ingredients with Peso, and cook when you have them all.
- 🏆 **Achievements** — Unlock milestones as you cook more dishes.
- 👥 **Private Study Sessions** — Study with friends via invite link on a shared synchronized timer. Rewards stay individual.
- 🌐 **Bilingual** — English and Filipino (Tagalog) interface.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React + Vite + TypeScript |
| Backend | Cloudflare Workers + Hono |
| Database | Cloudflare D1 (SQLite) |
| Real-time | Cloudflare Durable Objects |
| Deployment | Cloudflare Pages + Workers |

---

## Project Structure

```
cookin/
├── frontend/        # React + Vite app
├── backend/         # Cloudflare Workers API
├── shared/          # Shared TypeScript types
└── .kiro/           # Kiro steering and agent config
```

---

## Getting Started

### Prerequisites

- Node.js 18+
- npm 9+
- [Wrangler CLI](https://developers.cloudflare.com/workers/wrangler/) (`npm install -g wrangler`)
- Cloudflare account

---

### 1. Clone and install

```bash
git clone <your-repo-url>
cd cookin
npm install
```

---

### 2. Backend setup

```bash
cd backend
```

**Create the D1 database:**
```bash
npx wrangler d1 create cookin-db
```
Copy the `database_id` into `wrangler.jsonc`.

**Apply the schema:**
```bash
npx wrangler d1 execute cookin-db --local --file=src/schema.sql
```

**Seed recipes and ingredients:**
```bash
npx wrangler d1 execute cookin-db --local --file=src/seed.sql
```

**Set up local secrets** — create `backend/.dev.vars`:
```
JWT_SECRET=your-secret-key-here
```

**Upload secret to Cloudflare (for production):**
```bash
npx wrangler secret put JWT_SECRET
```

**Run the backend locally:**
```bash
npx wrangler dev
```
API will be available at `http://localhost:8787`.

---

### 3. Frontend setup

```bash
cd frontend
npm install
npm run dev
```
App will be available at `http://localhost:5173`.

---

## API Overview

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/v1/auth/register` | Create account |
| POST | `/api/v1/auth/login` | Login, returns JWT |
| GET  | `/api/v1/auth/me` | Get current user |
| POST | `/api/v1/sessions/start` | Start Pomodoro session |
| POST | `/api/v1/sessions/:id/complete` | Complete session, earn Peso |
| POST | `/api/v1/sessions/:id/cancel` | Cancel session |
| GET  | `/api/v1/environments` | List cooking environments |
| GET  | `/api/v1/environments/:slug/recipes` | List recipes in environment |
| GET  | `/api/v1/recipes/:id` | Get recipe + ingredients |
| POST | `/api/v1/recipes/:id/purchase-ingredient` | Buy one ingredient |
| POST | `/api/v1/recipes/:id/purchase-all` | Buy all ingredients |
| POST | `/api/v1/recipes/:id/cook` | Cook recipe, earn achievements |
| GET  | `/api/v1/profile` | Get profile + stats |
| PATCH| `/api/v1/settings/language` | Update language preference |

---

## Peso & Recipe Costs

Each completed 25-minute Pomodoro session rewards **₱25**.

| Environment | Cheapest Recipe | Most Expensive |
|---|---|---|
| Street Food | ₱20.50 (Kamote Cue) | ₱39.50 (Isaw) |
| Home | ₱36.50 (Sopas) | ₱115.50 (Bulalo) |
| Fiesta | ₱28.50 (Puto) | ₱98.50 (Crispy Pata) |

---

## Achievements

| Achievement | Condition |
|---|---|
| First Dish | Cook your first recipe |
| Beginner Cook | Cook 5 unique recipes |
| Home Cook | Cook 3 dishes from Home |
| Street Food Explorer | Cook 3 dishes from Street Food |
| Fiesta Celebrator | Cook 3 dishes from Fiesta |
| Dedicated Cook | Cook 10 unique recipes |

---

## Development Notes

- The frontend **never** directly modifies the database or user balance — all state changes go through the backend API.
- Peso transactions use D1 batch operations to stay atomic.
- The `UNIQUE` constraints on `ingredient_purchases` and `cooked_recipes` are the primary guards against duplicate purchases and double-cooking.
- `.dev.vars` is for local secrets only — never commit it.

---

## Developed by

**Jeancess Gallo** — Computer Science

# Cookin--A-Filipino-inspired-Pomodoro-productivity-experience.