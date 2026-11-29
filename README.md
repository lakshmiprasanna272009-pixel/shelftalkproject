# ShelfTalk: ReadingRing Hack

[![CI](https://github.com/YOUR_USERNAME/shelftalk/actions/workflows/ci.yml/badge.svg)](https://github.com/YOUR_USERNAME/shelftalk/actions/workflows/ci.yml)
[![Node.js](https://img.shields.io/badge/Node.js-v20%2B-green.svg)](https://nodejs.org/)
[![Express](https://img.shields.io/badge/Express-v5.0-blue.svg)](https://expressjs.com/)
[![SQLite](https://img.shields.io/badge/SQLite-v3%20WAL-orange.svg)](https://www.sqlite.org/)
[![React](https://img.shields.io/badge/React-v18.3-cyan.svg)](https://react.dev/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-v3.4-38bdf8.svg)](https://tailwindcss.com/)
[![Test Suite](https://img.shields.io/badge/Tests-23%20Passing-brightgreen.svg)](#automated-testing-suite)

> ShelfTalk is an interactive reading-circle web application and book review suite designed for campus book clubs and literature enthusiasts. It enables readers to organize discussions by chapter, track reading progress with animated completion odometers, submit accessible community reviews with real-time score recalculation, and persist data across a 3-tier Node.js/Express + SQLite architecture.

---

## 🏛️ System Architecture & Engineering Design

ShelfTalk implements a modern 3-Tier Client-Server Architecture adhering to clean separation of concerns:

```
┌─────────────────────────────────────────────────────────────────┐
│                     PRESENTATION LAYER (CLIENT)                 │
│  React 18 (Hooks, Context API) • React Router v6 • Tailwind CSS │
│  - Accessible Star Rating Radiogroup (WCAG 2.1 AA)              │
│  - Animated SVG Circular Progress Rings                         │
│  - Spoiler-Shielded Discussion Components (blur filter)         │
└────────────────────────────────┬────────────────────────────────┘
                                 │ HTTP / REST & SSE
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                   APPLICATION LAYER (EXPRESS API)               │
│  Node.js • Express Router • MVC Architecture                    │
│  - Security: Helmet CSP/HSTS, CORS, Rate Limiting               │
│  - Input Validation & Sanitization Middleware                   │
│  - Dynamic Score Aggregator & Vector Affinity Matcher Engine    │
└────────────────────────────────┬────────────────────────────────┘
                                 │ Prepared Statements
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                    DATA PERSISTENCE LAYER (SQLITE)              │
│  SQLite Relational Database (shelftalk.db) • WAL Mode           │
│  - Foreign Keys, Indexes on book_id & circle_id                 │
│  - Tables: authors, books, reviews, reading_circles, posts      │
│  - Hybrid Client Fallback to LocalStorage for zero-setup demos  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 📋 Core Functional Specifications

### 1. Curated Book Showcase & Author Spotlight
- **16 Literary Titles**: Spanning Fiction (*The Midnight Library*, *Klara and the Sun*, *Tomorrow, and Tomorrow, and Tomorrow*, *The Song of Achilles*, *Circe*), Sci-Fi (*Project Hail Mary*, *Dune*, *Neuromancer*, *Foundation*), Non-Fiction (*Atomic Habits*, *Sapiens*, *Thinking, Fast and Slow*), and Biographies (*Educated*, *Steve Jobs*, *Born a Crime*, *A Promised Land*).
- **Genre Filter Pills**: Dynamic filtering with badge count indicators.
- **Dedicated Author Spotlights**: Complete biographical dossiers for 15 authors including celebrated bibliographies and literary awards.

### 2. Accessible 5-Star Rating Engine (WCAG 2.1 AA)
- Form control using `<div role="radiogroup">` with styled SVG star `<label>` elements and hidden `<input type="radio" class="sr-only">`.
- Keyboard accessibility:
  - `Left / Down Arrow`: Decrement rating
  - `Right / Up Arrow`: Increment rating
  - `Spacebar / Enter`: Confirm rating
  - Visual `:focus-visible` focus rings and hover state previews.

### 3. Automated Average Score Recalculation
- Dynamic calculation of weighted average star scores rounded to 1 decimal place:
  $$\text{Average Rating} = \frac{\sum_{i=1}^5 (i \times \text{Count}_i)}{N_{total}}$$
- Initial seed state for *The Midnight Library*: **4.4 stars** across 18 reviews (Sum = 80).
- Submitting a 5-star review instantly updates the score to **4.5 stars** ($85 / 19 = 4.4736 \rightarrow 4.5$) and recalculates the 5-star tier bar to $57.9\%$.

### 4. Reading Circle Progress Odometer
- Personal page tracker:
  $$\text{Completion Percentage} = \min\left(100, \left(\frac{\text{Current Page}}{\text{Total Pages}}\right) \times 100\right)$$
- Animated SVG completion ring with CSS `stroke-dashoffset` transition.
- Entering **Page 210 of 304** animates smoothly to **69%**.

### 5. Chapter Discussion Threads with Spoiler Shield
- Discussions segmented by chapter (e.g. Chapter 1, Chapter 5, Chapter 12).
- Spoiler protection: Posts with `containsSpoilers: true` apply `filter: blur(6px)`.
- Clicking the blurred post removes the blur and reveals the text.

### 6. Stretch Capabilities
- **Annual Reading Goal Odometer**: Tracks target progress (e.g. '14 of 25 Books Read' = 56%), with milestone streaks and completed bookshelf.
- **Digital Quote Highlighter Scrapbook**: Save, filter, copy, and share inspirational passages.
- **3-Question Match Quiz**: Algorithmic vector affinity engine recommending reads based on mood, pacing, and theme.
- **Exportable Reading Journal**: Formatted printable/PDF layout (`window.print()`) and Markdown export.

---

## 📡 REST API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/health` | Health check & SQLite database status |
| `GET` | `/api/books` | List books (supports `?genre=...&search=...&page=...&limit=...`) |
| `GET` | `/api/books/:id` | Get book details & rating breakdown |
| `GET` | `/api/books/:id/reviews` | List paginated community reviews (`?page=...&limit=...`) |
| `POST` | `/api/reviews` | Submit review & recalculate average rating in SQLite |
| `GET` | `/api/authors` | List author biography dossiers |
| `GET` | `/api/circles` | List reading circles with active progress |
| `PUT` | `/api/circles/:id/progress` | Update reading progress odometer |
| `GET` | `/api/discussions` | Get chapter posts (`?circleId=...&chapterId=...`) |
| `POST` | `/api/discussions` | Post thought with spoiler flag |
| `GET` | `/api/discussions/stream` | Server-Sent Events (SSE) live discussion stream |
| `GET` | `/api/quotes` | Get saved quotes scrapbook |
| `POST` | `/api/quotes` | Save inspirational quote |
| `DELETE` | `/api/quotes/:id` | Remove quote |
| `GET` | `/api/goal` | Get annual reading target |
| `PUT` | `/api/goal` | Update reading goal |
| `POST` | `/api/recommendations/match` | Algorithmic book recommendation engine |
| `POST` | `/api/reset` | Reset SQLite database to seed state |

---

## 🧪 Automated Testing Suite

ShelfTalk includes a comprehensive automated test suite with **23 tests** covering unit calculations, edge cases, and API integration. The test files live in the `test/` directory and are included in this submission.

```bash
# Run all tests (Unit + Integration + Demo Acceptance)
npm test

# Run unit tests only
npm run test:unit

# Run API & SQLite integration tests only
npm run test:api
```

**Test files included:**
- `test/unit.test.mjs` — Pure calculation tests (ratings, progress clamping, spoiler logic)
- `test/api.test.mjs` — API + SQLite integration tests (all endpoints, validation, security headers)
- `test/acceptance.test.mjs` — Full demo walkthrough acceptance tests

### Verified Test Cases:
1. `Seed Catalog & Authors Integrity`: Verifies 16 books, 15 authors, and 40 reviews.
2. `Rating Aggregator Mathematical Rounding`: Verifies 80/18 = 4.4 $\rightarrow$ 85/19 = 4.5.
3. `Progress Odometer Clamping & SVG Geometry`: Verifies 210/304 = 69%, bounds clamping [0, 100].
4. `Chapter 12 Spoiler Shielding`: Verifies blurred initial state and click unblur.
5. `Security & Validation Enforcement`: Rejects out-of-bounds ratings (HTTP 400), invalid page numbers, missing text.
6. `Security Headers`: Verifies Helmet protection (`nosniff`, `SAMEORIGIN`).

---

## 🔐 JWT Authentication

ShelfTalk implements stateless JWT-based authentication using **PBKDF2-SHA256** password hashing (100 000 iterations, node:crypto — no external dependency).

### Endpoints

| Method | Endpoint | Description |
|:---|:---|:---|
| `POST` | `/api/auth/register` | Create account (`reader` or `organizer` role) |
| `POST` | `/api/auth/login` | Exchange credentials for a signed JWT |

### Protected routes (Bearer token required in production)

| Route | Minimum role |
|:---|:---|
| `POST /api/reviews` | reader |
| `POST /api/discussions` | reader |
| `PUT /api/circles/:id/progress` | reader |
| `POST /api/quotes` | reader |
| `DELETE /api/quotes/:id` | reader |

```bash
# Register
curl -X POST http://localhost:5000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"securepass123","role":"reader"}'

# Login → copy the token
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"alice","password":"securepass123"}'

# Use token on a protected route
curl -X POST http://localhost:5000/api/reviews \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{"bookId":"book-1","starRating":5,"headline":"Brilliant"}'
```

> **Demo / test mode**: when `JWT_SECRET` is not set, auth middleware allows all requests through with a demo identity. Set `JWT_SECRET` in production (see `.env.example`).

---

## 🐳 Docker Deployment

```bash
# Build and start
cp .env.example .env          # fill in JWT_SECRET
docker compose up -d

# Check health
curl http://localhost:5000/api/health

# Stop
docker compose down
```

The SQLite database is persisted in a named Docker volume (`shelftalk_db`) and survives container restarts. The multi-stage `Dockerfile` produces a lean `node:20-alpine` runtime image (~150 MB) with no devDependencies included.

---

## ⚡ Recommendation Caching

Recommendation results are memoised with a **60-second TTL in-process LRU cache** (`server/cache.js`). The cache uses an identical `get / set / del` interface to Redis, so migrating to `ioredis` for horizontal scale requires changing only that one file. Cache hit/miss stats are exposed on `GET /api/health`:

```json
{
  "cache": { "size": 3, "hits": 12, "misses": 4, "hitRate": "75.0%" }
}
```

The cache is invalidated on `POST /api/reset` to prevent stale results after a database seed restore.

---

## 🔄 CI/CD Pipeline (GitHub Actions)

A five-stage pipeline runs on every push and pull request to `main`:

```
Lint → Unit Tests → API Integration Tests → Acceptance Tests → Production Build
```

Configuration: `.github/workflows/ci.yml`. To activate the CI badge, replace `YOUR_USERNAME` in the README badge URL with your GitHub username.

---

## 📋 API Documentation

A full OpenAPI 3.0 spec is provided at [`server/openapi.json`](server/openapi.json). You can load it into [Swagger Editor](https://editor.swagger.io/) or any OpenAPI-compatible tool to browse and test every endpoint interactively.

---

## 🪵 Structured Logging

The server uses **pino** for structured JSON logging (falls back to a JSON console shim if pino is not installed). All request errors, DB lock contention events, and server startup messages are emitted as structured log lines.

```bash
# Install pino for pretty dev output
npm install

# Set log level via environment variable (default: debug in dev, info in prod)
LOG_LEVEL=info npm run server
```

---

## 🚀 Quickstart & Setup Guide

### 1. Installation
```bash
# Clone or extract repository
cd ShelfTalk

# Install dependencies
npm install
```

### 2. Running in Full-Stack Mode (Express + SQLite + React)
```bash
# Start Express backend server (Port 5000)
npm run server

# In a second terminal, start Vite frontend dev server (Port 3000)
npm run dev

# Open http://localhost:3000 in your browser
```

### 3. Production Deployment Mode
```bash
# Build React production bundle
npm run build

# Start production server (serves both API and optimized React frontend)
npm start
# -> Server running on http://localhost:5000
```

---

## 🎯 Acceptance Demo Walkthrough Script

1. **Catalog Navigation**: Open [http://localhost:3000](http://localhost:3000), click the **"Fiction"** genre pill, and select ***The Midnight Library***. Verify initial rating displays **4.4 stars** across **18 reviews**.
2. **Review Submission & Recalculation**: Click **"Write a Review"**, select **5 stars**, enter headline `"A poignant exploration of life choices and parallel regrets"`, critique text, and submit. The average rating dynamically recalculates to **4.5 stars** in SQLite and total reviews updates to **19**.
3. **Reading Circle Progress**: Navigate to **"Reading Circles"** (`/circles`), select **Campus Book Club**, and update progress to **"Page 210 of 304"**. Confirm the SVG progress ring animates smoothly to **69%**.
4. **Spoiler Shielding**: Filter to **Chapter 12**. Observe that the Arctic glaciology post is blurred with `filter: blur(6px)`. Click the post or *"Reveal Spoiler"* to unblur.
5. **Reset Demo State**: Click **"Reset Demo Data"** in the navigation bar to restore the initial seed state.
