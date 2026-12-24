<div align="center">
  <img src="project/assets/cbc-coin.svg" alt="CobyaCoin token" width="86">
  <h1>CobyaCoin Web</h1>
  <p><strong>A simulated exchange with a shared in-game economy</strong></p>
  <p>
    <a href="#quick-start">Quick start</a> ·
    <a href="#authentication">Sign-in</a> ·
    <a href="#screens">Screens</a> ·
    <a href="#architecture">Architecture</a> ·
    <a href="#development">Development</a>
  </p>
</div>

Place a buy order for CBC and watch the shared order book change. Players can also build virtual mining farms, bid in NFT auctions and enter a weekly jackpot. **CBC coins and MPL maple leaves exist only in the game and have no monetary value.**

## Stack

| Layer | Components |
| --- | --- |
| [Web client](frontend/src/) | React 18, TypeScript, Vite, React Router and Zustand. The UI follows the [Claude Design mockup](project/CobyaCoin%20Web.html). |
| [Server](backend/app/) | FastAPI, Pydantic v2 and WebSockets. [Game services](backend/app/services/game/) match orders, credit mining rewards and close auctions. |
| [Storage](backend/alembic/) | SQLAlchemy 2, Alembic and PostgreSQL via asyncpg. SQLite is available for local runs without Docker. |
| [Sign-in](backend/app/services/auth/) | Telegram Login Widget, Google Sign-In and Sign in with Apple. The server issues a JWT after authentication. |

## Quick start

From the repository root, start the stack with Docker Compose.

```bash
cp .env.example .env
docker compose up --build
```

| Open | Expected result |
| --- | --- |
| [Web client](http://localhost:5173/) | Login screen. [Set up a provider](#authentication) to sign in. |
| [Health check](http://localhost:8000/healthz) | A running API returns `{"ok":true}`. |
| [OpenAPI](http://localhost:8000/docs) | Routes, parameters and responses. |

Compose runs PostgreSQL on `localhost:5432`. The server applies migrations and seeds four auction lots on first launch, along with the promo code `COBYA26` worth 50,000 MPL.

> [!IMPORTANT]
> Compose defaults are intended for development. Before deployment, replace the default passwords and `JWT_SECRET`, review `ADMIN_HANDLES` and keep tokens in a local `.env` file.

### Without Docker

Start the API with SQLite in the first terminal. Run these commands from the repository root using Python 3.12, as in the [backend checks](.github/workflows/backend.yml).

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
export DATABASE_URL="sqlite+aiosqlite:///./cobya.db"
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

Start the web client with Node.js 22 in a second terminal, also from the repository root.

```bash
cd frontend
npm ci
VITE_API_URL=http://localhost:8000 npm run dev
```

Outside Compose, the API looks for `.env` in its working directory, `backend/`. Set the browser client configuration separately in `frontend/`.

## Authentication

Set provider credentials in `.env`. [Docker Compose](docker-compose.yml) exposes three switches, `ENABLE_TELEGRAM_AUTH`, `ENABLE_GOOGLE_AUTH` and `ENABLE_APPLE_AUTH`. Telegram is enabled by default.

- **`TELEGRAM_BOT_TOKEN`** — Create a bot with `@BotFather` and use `/token`.
- **`TELEGRAM_BOT_USERNAME`** — Use the bot username without the leading `@`.
- **`GOOGLE_CLIENT_ID`** — In [Google Cloud Console](https://console.cloud.google.com), create an OAuth 2.0 web client under Credentials.
- **`APPLE_CLIENT_ID`** — Configure a Services ID with Sign in with Apple in [Apple Developer](https://developer.apple.com).
- **`ADMIN_HANDLES`** — List comma-separated `@handle` values. These users receive admin access on first login.

Set the Telegram bot domain with `/setdomain` to match the frontend domain. For Google or Apple, enable the corresponding switch and supply the client ID.

## Architecture

```text
repo/
├── docker-compose.yml
├── backend/
│   ├── app/
│   │   ├── main.py           # App, lifespan and background ticker
│   │   ├── config.py         # pydantic-settings
│   │   ├── db.py             # Async SQLAlchemy
│   │   ├── core/security.py  # JWT and dependencies
│   │   ├── models/           # Users, finances and game state
│   │   ├── schemas/          # Pydantic response models
│   │   ├── routes/           # HTTP and WebSocket endpoints
│   │   └── services/
│   │       ├── auth/         # Telegram, Google and Apple verification
│   │       ├── game/         # Orders, mining, casino, auction and ticker
│   │       ├── pubsub.py     # Internal WebSocket hub
│   │       └── provisioning.py  # User, wallet, farm and referral setup
│   └── alembic/              # Migrations
└── frontend/
    └── src/
        ├── App.tsx           # Routing
        ├── api/              # HTTP client and endpoints
        ├── stores/           # Zustand session, market and toast stores
        ├── components/       # Buttons, chips, charts, ticker and layout
        ├── pages/            # Login, seven main screens and admin
        └── styles/           # OKLCH design tokens and glass effects
```

### How the market runs

- **Order matching.** Open orders on the opposite side of the book fill by price and then by time. The Reserve fills any remainder. Funds are locked when an order enters the book and released on execution or cancellation.
- **Server-side outcomes.** The server uses `secrets` to determine roulette and coin-flip results. The browser animates to the angle returned by the server.
- **Ticker.** A background asyncio task applies a random walk to prices, credits all mining farms, closes expired auctions and stores chart data in `price_ticks`.
- **Live updates.** `/ws?token=…` delivers a market snapshot every second plus order book and trade events from the hub. The client reconnects automatically.
- **Administration.** Users with `is_admin=true` can access `/admin` to manage accounts, bans, balance grants, promo codes, auction moderation, the jackpot and aggregate statistics. Lots can be active, rejected or featured.

## Screens

| Route | Features |
| --- | --- |
| `/login` | Telegram, Google and Apple sign-in with support for `?ref=CODE` |
| `/home` | CBC/MPL price, portfolio, order book, Reserve and activity feed |
| `/trade` | Buy and sell orders, percentage shortcuts, book, trades and open orders |
| `/mining` | GPU slots, purchases, sales, upgrades and daily bonus |
| `/auction` | NFT rarity, countdown, bids in 500 MPL increments and a listing form |
| `/casino` | Animated roulette, coin flip and hall of fame |
| `/ranks` | Top three and top 50 by CBC, MPL, equity or trades |
| `/me` | Name, badges, balances, settings, promo codes, referrals and history |
| `/admin` | Restricted administration panel |

## Shared economy

- Players can buy CBC at another player's listed price through the shared book.
- Roulette, coin flips and trades all contribute to one jackpot.
- Live rankings include every player.
- The referrer earns 30,000 MPL and 90 CBC. The new player receives 10,000 MPL.

## Development

Run checks from the repository root. Use Node.js 22 and the Python environment from the [local setup](#without-docker).

```bash
python -m compileall -q backend/app
npm --prefix frontend ci
npm --prefix frontend test
npm --prefix frontend run typecheck
npm --prefix frontend run build
```

Frontend tests cover session restoration, signing out during a request, token expiry, recovery from transient errors and returning to the original route after sign-in. They mock the API and provider responses and replace the economy pages with inert components. These checks never run the backend, contact real OAuth providers or change balances.

If session verification is temporarily unavailable, the client offers retry and sign-in options without repeatedly sending requests. A 401 for the current token ends the session and returns to login. A delayed 401 for an older token leaves a newer session intact.

Successful verification restores a recognized route, including its query string and fragment. The login page displays sign-in errors. Success messages appear only after session verification.

### Migrations

```bash
cd backend
alembic revision --autogenerate -m "describe the change"
alembic upgrade head
```

## Licensing and branding

SF Pro requires appropriate licensing on Apple platforms. The web client uses Geist by Vercel for similar metrics. JetBrains Mono is open source. The CobyaCoin logo belongs to the project author.

CobyaCoin is an educational exchange simulation. CBC and MPL have no real-world monetary value.
