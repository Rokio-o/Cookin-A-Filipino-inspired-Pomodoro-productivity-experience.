# Cookin' – Skills & Implementation Reference

## Database Schema (Cloudflare D1)

### Core Tables

```sql
-- Users
CREATE TABLE users (
  id          TEXT PRIMARY KEY,       -- UUID
  username    TEXT UNIQUE NOT NULL,
  email       TEXT UNIQUE NOT NULL,
  password    TEXT NOT NULL,          -- bcrypt hash
  peso        REAL NOT NULL DEFAULT 0,
  language    TEXT NOT NULL DEFAULT 'en',  -- 'en' | 'tl'
  created_at  INTEGER NOT NULL
);

-- Cooking environments
CREATE TABLE environments (
  id    INTEGER PRIMARY KEY,
  slug  TEXT UNIQUE NOT NULL,  -- 'home' | 'street_food' | 'fiesta'
  name_en TEXT NOT NULL,
  name_tl TEXT NOT NULL
);

-- Ingredient catalog
CREATE TABLE ingredients (
  id           INTEGER PRIMARY KEY,
  name_en      TEXT NOT NULL,
  name_tl      TEXT NOT NULL,
  unit         TEXT NOT NULL,   -- e.g. 'g', 'tbsp', 'pc'
  price_per_unit REAL NOT NULL
);

-- Recipes
CREATE TABLE recipes (
  id              INTEGER PRIMARY KEY,
  environment_id  INTEGER NOT NULL REFERENCES environments(id),
  name_en         TEXT NOT NULL,
  name_tl         TEXT NOT NULL,
  description_en  TEXT,
  description_tl  TEXT
);

-- Recipe → Ingredient requirements
CREATE TABLE recipe_ingredients (
  id            INTEGER PRIMARY KEY,
  recipe_id     INTEGER NOT NULL REFERENCES recipes(id),
  ingredient_id INTEGER NOT NULL REFERENCES ingredients(id),
  quantity      REAL NOT NULL,
  cost          REAL NOT NULL,  -- pre-calculated: quantity × price_per_unit
  UNIQUE(recipe_id, ingredient_id)
);

-- Pomodoro sessions
CREATE TABLE pomodoro_sessions (
  id              TEXT PRIMARY KEY,  -- UUID (idempotency key)
  user_id         TEXT NOT NULL REFERENCES users(id),
  study_session_id TEXT REFERENCES study_sessions(id),
  focus_minutes   INTEGER NOT NULL,
  status          TEXT NOT NULL DEFAULT 'active',  -- 'active' | 'completed' | 'cancelled'
  camera_enabled  INTEGER NOT NULL DEFAULT 0,      -- 0 | 1
  peso_awarded    REAL,
  started_at      INTEGER NOT NULL,
  completed_at    INTEGER
);

-- Private study sessions
CREATE TABLE study_sessions (
  id              TEXT PRIMARY KEY,  -- UUID
  host_user_id    TEXT NOT NULL REFERENCES users(id),
  invite_code     TEXT UNIQUE NOT NULL,
  focus_minutes   INTEGER NOT NULL,
  break_minutes   INTEGER NOT NULL,
  status          TEXT NOT NULL DEFAULT 'waiting',  -- 'waiting' | 'focusing' | 'break' | 'paused' | 'ended'
  created_at      INTEGER NOT NULL
);

-- Study session participants
CREATE TABLE study_participants (
  study_session_id TEXT NOT NULL REFERENCES study_sessions(id),
  user_id          TEXT NOT NULL REFERENCES users(id),
  joined_at        INTEGER NOT NULL,
  PRIMARY KEY (study_session_id, user_id)
);

-- Ingredient purchases (per user, per recipe)
CREATE TABLE ingredient_purchases (
  id            INTEGER PRIMARY KEY,
  user_id       TEXT NOT NULL REFERENCES users(id),
  recipe_id     INTEGER NOT NULL REFERENCES recipes(id),
  ingredient_id INTEGER NOT NULL REFERENCES ingredients(id),
  cost_paid     REAL NOT NULL,
  purchased_at  INTEGER NOT NULL,
  UNIQUE(user_id, recipe_id, ingredient_id)  -- prevents duplicate purchases
);

-- Completed recipes
CREATE TABLE cooked_recipes (
  id         INTEGER PRIMARY KEY,
  user_id    TEXT NOT NULL REFERENCES users(id),
  recipe_id  INTEGER NOT NULL REFERENCES recipes(id),
  cooked_at  INTEGER NOT NULL,
  UNIQUE(user_id, recipe_id)  -- each recipe counted once per user
);

-- Achievements
CREATE TABLE achievements (
  id           INTEGER PRIMARY KEY,
  slug         TEXT UNIQUE NOT NULL,
  name_en      TEXT NOT NULL,
  name_tl      TEXT NOT NULL,
  description_en TEXT NOT NULL,
  description_tl TEXT NOT NULL
);

CREATE TABLE user_achievements (
  user_id        TEXT NOT NULL REFERENCES users(id),
  achievement_id INTEGER NOT NULL REFERENCES achievements(id),
  earned_at      INTEGER NOT NULL,
  PRIMARY KEY (user_id, achievement_id)
);

-- Peso transaction ledger
CREATE TABLE peso_transactions (
  id          INTEGER PRIMARY KEY,
  user_id     TEXT NOT NULL REFERENCES users(id),
  amount      REAL NOT NULL,  -- positive = earn, negative = spend
  reason      TEXT NOT NULL,  -- 'pomodoro' | 'camera_bonus' | 'ingredient_purchase'
  ref_id      TEXT,           -- pomodoro session ID or ingredient purchase ID
  created_at  INTEGER NOT NULL
);
```

## Backend API Endpoints (Cloudflare Workers)

### Auth
| Method | Path | Description |
|---|---|---|
| POST | `/api/v1/auth/register` | Create account |
| POST | `/api/v1/auth/login` | Login, returns JWT |
| GET  | `/api/v1/auth/me` | Get current user info |

### Pomodoro
| Method | Path | Description |
|---|---|---|
| POST | `/api/v1/sessions/start` | Start a Pomodoro session, returns `session_id` |
| POST | `/api/v1/sessions/:id/complete` | Validate and complete session, award Peso |
| POST | `/api/v1/sessions/:id/cancel` | Cancel session (no reward) |

### Study Sessions
| Method | Path | Description |
|---|---|---|
| POST | `/api/v1/study-sessions` | Create study session, returns `invite_code` |
| POST | `/api/v1/study-sessions/join` | Join by invite code |
| GET  | `/api/v1/study-sessions/:id` | Get session state |
| POST | `/api/v1/study-sessions/:id/start` | Host starts timer |
| POST | `/api/v1/study-sessions/:id/pause` | Host pauses timer |
| POST | `/api/v1/study-sessions/:id/end` | Host ends session |
| DELETE | `/api/v1/study-sessions/:id/leave` | Participant leaves |

### Cooking / Recipes
| Method | Path | Description |
|---|---|---|
| GET  | `/api/v1/environments` | List all cooking environments |
| GET  | `/api/v1/environments/:slug/recipes` | List recipes in environment |
| GET  | `/api/v1/recipes/:id` | Get recipe details + ingredients |
| GET  | `/api/v1/recipes/:id/progress` | Get user's purchase progress for recipe |
| POST | `/api/v1/recipes/:id/purchase-ingredient` | Buy one ingredient |
| POST | `/api/v1/recipes/:id/purchase-all` | Buy all remaining ingredients |
| POST | `/api/v1/recipes/:id/cook` | Complete cooking activity, record dish |

### Profile & Achievements
| Method | Path | Description |
|---|---|---|
| GET  | `/api/v1/profile` | Get full profile + stats |
| GET  | `/api/v1/profile/transactions` | Peso transaction history |
| GET  | `/api/v1/achievements` | All achievements + earned status |

### Settings
| Method | Path | Description |
|---|---|---|
| PATCH | `/api/v1/settings/language` | Update language preference (`en` or `tl`) |

## Frontend Pages & Routes

| Route | Page | Notes |
|---|---|---|
| `/` | Landing / Login | Entry point |
| `/register` | Register | |
| `/dashboard` | Dashboard | Timer + Peso balance |
| `/environments` | Environment Select | Home, Street Food, Fiesta |
| `/environments/:slug` | Recipe List | Browse recipes in env |
| `/recipes/:id` | Recipe Detail | Ingredients, buy, cook |
| `/profile` | Profile | Stats, collection, achievements |
| `/study` | Study Session Lobby | Create or join |
| `/study/:id` | Study Session Room | Shared timer |
| `/settings` | Settings | Language toggle |

## i18n Keys Convention

Translation files live in `src/i18n/en.json` and `src/i18n/tl.json`.

Key format: `section.subsection.key`

Examples:
```json
{
  "timer.start": "Start",
  "timer.pause": "Pause",
  "timer.session_complete": "Session complete! You earned ₱{{amount}}",
  "recipe.buy_ingredient": "Buy Ingredient",
  "recipe.buy_all": "Buy All Ingredients",
  "recipe.cook_now": "Cook Now!",
  "profile.total_sessions": "Total Sessions",
  "achievements.first_dish.name": "First Dish",
  "achievements.first_dish.description": "Successfully cook your first recipe."
}
```

## Achievement Slugs & Trigger Logic

| Slug | Trigger Condition |
|---|---|
| `first_dish` | cooked_recipes count = 1 |
| `beginner_cook` | cooked_recipes count ≥ 5 |
| `home_cook` | cooked_recipes in Home environment ≥ 3 |
| `street_food_explorer` | cooked_recipes in Street Food ≥ 3 |
| `fiesta_celebrator` | cooked_recipes in Fiesta ≥ 3 |
| `dedicated_cook` | cooked_recipes count ≥ 10 |

Achievements are evaluated **after** every successful `POST /api/v1/recipes/:id/cook` call. Use a single DB query to check all conditions and insert new `user_achievements` rows as needed.

## Peso Reward Values

| Activity | Reward |
|---|---|
| Completed 25-min Pomodoro | ₱25 |
| Camera-assisted bonus | +₱5 (TBD during balancing) |
| Completed cooking activity | ₱0 (collection reward only, no Peso) |

Values are configured as constants in the backend — not hardcoded per endpoint.

## Placeholder Asset Guidelines

Since this is a 3-hour build, use these placeholder conventions:

- **Environment backgrounds**: Colored `<div>` with label (e.g., brown for Home, yellow for Street Food, red for Fiesta).
- **Dish images**: 80×80px colored square with the dish name as text.
- **Cooking animation**: A simple progress bar or countdown — no animation library needed.
- **App logo**: Text-based "Cookin'" in a styled `<h1>` with a 🍳 emoji.
- **Icons**: Use emoji inline (🍚 🍖 🥘 ⏱ 🏆 ₱) until replaced.
- Mark every placeholder with a `{/* TODO: asset */}` comment.

## Durable Object (Study Session Timer)

The `StudySessionDO` Durable Object manages real-time timer state:

```typescript
// State shape
interface TimerState {
  status: 'waiting' | 'focusing' | 'break' | 'paused' | 'ended';
  remainingSeconds: number;
  focusMinutes: number;
  breakMinutes: number;
  participants: string[];  // user IDs
}
```

- Uses WebSockets to broadcast state to all connected participants.
- On timer completion, calls the Workers REST endpoint to trigger Peso rewards for each participant — Durable Object does NOT write to D1 directly.
- Host commands: `start`, `pause`, `resume`, `end`.

## Common Pitfalls to Avoid

1. Never award Peso on the frontend — always call the backend endpoint and await confirmation.
2. Never trust `recipe_id` or `ingredient_id` from the client without verifying ownership and eligibility server-side.
3. The `UNIQUE(user_id, recipe_id, ingredient_id)` constraint in `ingredient_purchases` is the primary guard against double-purchases — let the DB enforce it, then catch the conflict error (HTTP 409).
4. The `UNIQUE(user_id, recipe_id)` constraint in `cooked_recipes` prevents cooking the same recipe twice for achievement credit.
5. D1 uses SQLite syntax — no `RETURNING` clause support in older versions; use `last_insert_rowid()` or a follow-up SELECT.
