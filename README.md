# NutriVerse — Connected Full-Stack Demo

All frontend pages are connected to a single Express backend and run
together as one app. The UI has been redesigned around a distinctive
"Nutrition Facts label" visual language — thick keylines, condensed
display type, mono data figures — instead of a generic template look.

## How to run

```
cd backend
npm install
npm start
```

Then open: http://localhost:5000

## What's connected

- **Home (`/index.html`)** — live search + category filter chips hit
  `GET /api/foods?q=&category=`, food cards link to Food Details.
- **Food Details (`/food-details.html?id=..`)** — loads a food by id from
  `GET /api/foods/:id`, rendered as a full Nutrition Facts label
  (calories, macros, %DV, vitamins, minerals, benefits, side effects).
  Add/Remove Favorite button calls `POST/DELETE /api/favorites/:id`.
- **Compare Foods (`/compare-foods.html`)** — pick any two foods from
  dropdowns, calls `GET /api/compare?ids=`, highlights which food wins
  on each nutrient.
- **Daily Vitamin Calculator (`/daily-vitamin-calculator.html`)** — slider
  inputs for age/weight + gender toggle, submits to
  `POST /api/vitamin-calculator`, shows a simplified demo RDA table
  (not medical advice).
- **Favorites (`/favorites.html`)** — reads/removes from
  `GET/DELETE /api/favorites`, with an empty-state prompt.
- **Login (`/frontend/login.html`)** — demo credentials
  `admin@nutriverse.com` / `admin123`, posts to `POST /api/login`,
  redirects to the admin dashboard.
- **Admin Dashboard (`/frontend/admin-dashboard.html`)** — real stats from
  `GET /api/stats`, food table from `GET /api/foods`, full CRUD: add via
  `POST /api/foods`, edit via `PUT /api/foods/:id`, delete via
  `DELETE /api/foods/:id`.
- **Settings (`/frontend/settings.html`)** — dark mode toggle (in-memory),
  database completion bar driven by real food count vs. a demo target.

## Design system

All pages share `/backend/public/css/theme.css` — a "Nutrition Facts
label" visual language: thick black keylines, a condensed display
typeface (Big Shoulders Display) for headings, IBM Plex Mono for all
data figures (calories, %DV, stats), and a warm parchment background.
The signature element is the label-style card (`.label-card`) used for
every food, stat, and form panel across the app.

## Notes / limitations

- Data is stored **in memory only** — restarting the server resets foods,
  favorites, and users back to the seed data.
- Login is a demo only: plaintext password check, no real sessions or
  hashing. Don't use this auth approach in production.
- Only 8 seed foods are included (Mango, Carrot, Spinach, Orange, Banana,
  Apple, Broccoli, Almond). Add more via the Admin Dashboard or by editing
  the `foods` array in `backend/server.js`.
- Next real step for production: swap the in-memory arrays for a database
  (e.g. MongoDB/Postgres), add proper password hashing + JWT auth, and
  move off `cdn.tailwindcss.com` to a built Tailwind setup.
