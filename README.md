# Tradis, an AI trading journal

A web app that shows traders what is working and what is costing them.
Tradis gathers every trade into one record (MetaTrader sync, file import or manual entry), computes
honest statistics from it, and gives the trader the tools to review, plan and improve:
analytics, a P&L calendar, playbooks, a notebook, backtesting, trade replay, prop-challenge
tracking, market context, an economic calendar, and an AI coach that works from the trader's
own records.

> **The source code is private.** This repository is a showcase: screenshots, features, stack
> and architecture. A code walkthrough is available on request.

![Dashboard](screenshots/dashboard.webp)

| | |
|---|---|
| ![Trades](screenshots/journal.webp) | ![Trade details](screenshots/trade-drawer.webp) |
| ![Reports](screenshots/reports-overview.webp) | ![Pattern detection](screenshots/patterns.webp) |
| ![Daily journal](screenshots/day.webp) | ![Playbooks](screenshots/playbooks.webp) |
| ![Market context](screenshots/market.webp) | ![P&L calendar](screenshots/calendar.webp) |

![Dashboard, light theme](screenshots/dashboard-light.webp)

*Screenshots show a demo account with sample trades.*

## Features

**Journal**
- Trade log with sortable columns, saved views, bulk actions and CSV export
- Import from CSV or Excel with column mapping, explicit number and date formats, and duplicate detection
- Read-only MetaTrader 5 sync with an investor password, plus a read-only connector for MetaTrader 4 and 5
- File import for cTrader, Match-Trader, Tradovate and NinjaTrader
- Daily journal, notebook with folders, templates, links and version history, and attachments

**Analysis**
- Dashboard with KPI cards, cumulative P&L, a month calendar and a 0–100 performance score
- Reports: wins and losses, risk, R-multiples, MAE / MFE, and side-by-side comparisons
- Behavioural pattern detection with sample-size gates and linked evidence
- Price charts with trade markers, plus trade and day replay

**Process**
- Playbooks with rules, checklists, adherence tracking and missed trades
- Backtesting sessions on past market prices
- Prop Hub: challenge tracking with rule-breach alerts
- Routines, streaks, goals, spending and periodic reviews

**Market context**
- Per-pair scorecard from public data: CFTC Commitments of Traders positioning, FRED macro data,
  carry, seasonality and trend
- Every factor is shown separately; context for a review, not a signal
- Gold (XAUUSD) leads the list
- Global Intelligence page: open sessions, upcoming releases and official announcements

**Economic calendar**
- Shared calendar, plus manual entry and CSV import; rows show forecast, previous and actual
- An optional rule tags trades opened close to a high-impact release

**Community**
- Posts under a nickname, never the account's name or email, with reporting and moderation

**AI coach**
- Coaching chat grounded in the trader's own statistics, citing trades as `[#id]`
- Retrieval-augmented answers: the trades, journal days, notes and playbooks that fit each question
  are found by words and by meaning, scoped to the signed-in user
- Personal data is masked before anything reaches the model, and replies are checked before they are kept
- Voice: speak to the coach and hear its replies
- User-controlled memory and a privacy setting that decides what is shared
- Built never to give buy or sell instructions, and it cannot place trades

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS v4 with a token-based design system, light and dark themes |
| Data | PostgreSQL with pgvector, versioned migrations; PGlite in development |
| Validation | Zod at every API boundary |
| Charts | Lightweight Charts, custom SVG charts |
| AI | Kimi (Moonshot AI) behind a model gateway; retrieval with pgvector, Postgres full-text search and all-MiniLM-L6-v2 |
| Voice | Python voice service, browser speech recognition |
| Broker | Python bridge using the `MetaTrader5` package, and MetaTrader 4 and 5 connectors (all read-only) |
| Marketing site | GSAP, Lenis, Motion, Three.js / React Three Fiber |
| Testing | Node test runner (unit and integration), Playwright (end-to-end) |

## Architecture

```mermaid
flowchart LR
  B[Browser UI<br/>React 19] -->|same-origin API| N[Next.js 16<br/>route handlers]
  N --> D[(PostgreSQL<br/>pgvector)]
  N --> F[(File storage<br/>S3-compatible)]
  N --> A[Coach pipeline<br/>mask · retrieve · check]
  A --> K[Kimi<br/>Moonshot AI]
  N --> V[Voice service<br/>Python]
  N --> M[Read-only MT5 bridge<br/>Python]
  M --> T[Broker's MT5 server]
  C[MT4 / MT5 connector<br/>read-only] --> N
  N --> P[Public data<br/>CFTC · FRED · ECB]
```

- **Derived, not stored.** P&L, R and every statistic are computed on read from the raw
  executions, so a corrected trade updates every figure at once.
- **Unknown stays unknown.** Missing fees, stops or prices are kept as `null` and flagged,
  never turned into zero.
- **Currencies are never mixed.** Totals cover one account currency at a time.
- **Providers are swappable.** AI and market data sit behind interfaces; adding one needs no UI changes.

## Security and privacy

- Accounts with scrypt-hashed passwords, constant-time comparison, a login rate limit
  and one-time recovery codes
- Per-user data isolation on every query, verified by cross-user end-to-end tests
- HTTP-only, same-site session cookies and a strict Content-Security-Policy
- MT5 investor passwords encrypted with AES-256-GCM, with the key stored apart from the database
- The MT5 bridge contains no trading calls: it signs in read-only, reads and signs out
- A backup job that encrypts each copy and test-restores it
- Traders can export their data and delete their account; administrators have no screen for reading a journal

## Testing

Linting, strict TypeScript, unit and integration tests on Node's test runner, and a Playwright
end-to-end suite covering the main journeys, phone and desktop layouts, and
security: every API route rejects missing, forged and revoked sessions, and one user can never
read or change another user's data.

## Disclaimer

Tradis is a journaling and education tool. It does not place trades and does not provide
financial, investment or psychological advice.

---

© Abdul Rehman. All rights reserved. No licence is granted to use, copy or modify Tradis.
