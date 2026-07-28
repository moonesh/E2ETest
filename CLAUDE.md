# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This repo is a demo/tutorial project for software testing: a small e-commerce app ("TechMart") plus two parallel test suites exercising it — a traditional Playwright suite and a KaneAI natural-language scenario suite. There is no build step or TypeScript; everything is plain JS/HTML/CSS served statically by an Express server with in-memory data.

## Repo layout

- `sample-app/` — the app under test. Express server (`server.js`) + static frontend (`public/`). No database; all state (products, users, carts) lives in memory and resets on restart.
- `tests/traditional/` — Playwright test suite (`tests/traditional/tests/*.spec.js`) that drives the running app.
- `tests/kaneai/test-scenarios.md` — natural-language test scenarios written for KaneAI's test-authoring interface (not executable code; used to prompt KaneAI to generate/run tests).

## Commands

Run the app:
```bash
cd sample-app
npm install
npm start        # node server.js, serves on http://localhost:3000
npm run dev       # nodemon, auto-restart on change
```

Run the Playwright suite (from `tests/traditional/`):
```bash
npm install
npm test                      # runs playwright test; auto-starts sample-app via webServer config if not already running
npm run test:headed
npm run test:ui
npm run test:report            # opens the last HTML report
npx playwright test tests/cart.spec.js       # single file
npm run test -- --grep="should calculate correct totals"   # single test by name
```

Notes:
- `playwright.config.js` sets `fullyParallel: false` and `workers: 1` — the app's in-memory storage is shared/global across requests, so tests must run serially to avoid cross-test state pollution (e.g. one test's cart/login leaking into another).
- The Playwright `webServer` block starts `sample-app` automatically (`cd ../../sample-app && npm start`) and reuses an already-running server outside CI, so you usually don't need to start the app manually before testing.
- Demo login: `demo@techmart.com` / `demo123`.

## Architecture notes

**Backend (`sample-app/server.js`)**: a single-file Express app.
- Session state is cookie-based but *not* using `express-session` — `ensureSession` middleware manually issues a `sessionId` cookie and keys an in-memory `sessions` object (`{ cart, currentUser }`) off it. Restarting the server drops all sessions/carts.
- `users` is a single global array shared across all sessions (not per-session) — registrations/logins mutate this shared list, so test order can matter for auth-related tests.
- `products` stock is mutated directly on checkout (`product.stock -= item.quantity`), with an explicit comment noting this isn't transactional — relevant if writing concurrent/race-condition tests.
- Routes are grouped by resource: products, cart, auth (login/logout/register/user), checkout, health.

**Frontend (`sample-app/public/`)**: no framework/bundler — plain HTML pages (`index.html`, `cart.html`, `checkout.html`, `login.html`, `register.html`) each paired with logic in `app.js`, calling the REST API via `fetch` and re-rendering via direct DOM/`innerHTML` manipulation. Filtering/sorting state (`currentFilters`) lives in a module-level JS object and is sent as query params to `GET /api/products`.

**Test suites are intentionally parallel, not layered**: `tests/traditional` and `tests/kaneai` both cover the same app behaviors (homepage, search/filter, cart, auth, checkout) but are independent — one is real Playwright code, the other is prose for KaneAI. When asked to add "a test for X," clarify (or infer from context) which suite is intended rather than assuming both need updating.

The Playwright suite spans multiple concerns per spec file: `accessibility.spec.js`/`axe.spec.js` (axe-core scans), `api.spec.js` (REST endpoints directly), `auth.spec.js`, `cart.spec.js`, `checkout.spec.js`, `homepage.spec.js`, `edge-cases.spec.js`, `mocking.spec.js` (network mocking patterns). Config runs across Chromium, Firefox, WebKit, and two mobile viewport projects (Pixel 5, iPhone 12).
