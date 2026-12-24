<div align="center">
  <img src="project/assets/cbc-coin.svg" alt="Монета CobyaCoin" width="86">
  <h1>CobyaCoin Web</h1>
  <p><strong>Учебная биржа с общей игровой экономикой</strong></p>
  <p>
    <a href="#быстрый-старт">Запуск</a> ·
    <a href="#настройка-auth">Вход</a> ·
    <a href="#экраны">Экраны</a> ·
    <a href="#архитектура">Архитектура</a> ·
    <a href="#разработка">Разработка</a>
  </p>
</div>

Поставь заявку на покупку CBC и посмотри, как меняется общий стакан. На той же площадке игроки развивают фермы, делают ставки на NFT-аукционе и участвуют в еженедельном джекпоте. Монеты CBC и кленовые листья MPL существуют только в игре и не имеют денежной ценности.

## Стек

| Часть проекта | Что внутри |
| --- | --- |
| [Интерфейс](frontend/src/) | React 18, TypeScript, Vite, React Router и Zustand. Визуальный стиль основан на [макете Claude Design](project/CobyaCoin%20Web.html). |
| [Сервер](backend/app/) | FastAPI, Pydantic v2 и WebSockets. [Игровые сервисы](backend/app/services/game/) сводят заявки, начисляют майнинг и закрывают аукционы. |
| [Данные](backend/alembic/) | SQLAlchemy 2, Alembic и PostgreSQL через asyncpg. Для запуска без Docker доступен SQLite. |
| [Вход](backend/app/services/auth/) | Telegram Login Widget, Google Sign-In и Sign in with Apple. После входа сервер выдаёт JWT. |

## Быстрый старт

Из корня проекта с Docker Compose выполни

```bash
cp .env.example .env
docker compose up --build
```

| Что открыть | Что проверить |
| --- | --- |
| [Интерфейс](http://localhost:5173/) | Страница входа. Для авторизации [настрой провайдера](#настройка-auth). |
| [Проверка сервера](http://localhost:8000/healthz) | Запущенный API вернёт `{"ok":true}`. |
| [OpenAPI](http://localhost:8000/docs) | Маршруты, параметры запросов и ответы сервера. |

Compose запускает PostgreSQL на `localhost:5432`. Сервер применяет миграции и при первом старте добавляет четыре аукционных лота и промокод `COBYA26` на 50 000 MPL.

> [!IMPORTANT]
> Конфигурация Compose рассчитана на разработку. Перед публикацией замени стандартные пароли и `JWT_SECRET`, проверь список `ADMIN_HANDLES`. Оставь токены в локальном `.env`.

### Без Docker

В первом терминале из корня проекта запусти API с SQLite. Для этих команд подойдёт Python 3.12, как в [проверках сервера](.github/workflows/backend.yml).

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
export DATABASE_URL="sqlite+aiosqlite:///./cobya.db"
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

Во втором терминале из корня проекта запусти интерфейс на Node.js 22.

```bash
cd frontend
npm ci
VITE_API_URL=http://localhost:8000 npm run dev
```

При запуске без Compose сервер ищет `.env` в текущем каталоге `backend/`. Настройки клиента задаются отдельно в `frontend/`.

## Настройка auth

Задай параметры провайдера в `.env`. В [Docker Compose](docker-compose.yml) за доступность способов входа отвечают `ENABLE_TELEGRAM_AUTH`, `ENABLE_GOOGLE_AUTH` и `ENABLE_APPLE_AUTH`. По умолчанию включён Telegram.

| Переменная | Где взять |
| --- | --- |
| `TELEGRAM_BOT_TOKEN` | `@BotFather` → создать бота → `/token` |
| `TELEGRAM_BOT_USERNAME` | username бота без `@` |
| `GOOGLE_CLIENT_ID` | [Google Cloud Console](https://console.cloud.google.com) → Credentials → OAuth 2.0 Client ID (Web) |
| `APPLE_CLIENT_ID` | [Apple Developer](https://developer.apple.com) → Services ID + Sign-in-with-Apple |
| `ADMIN_HANDLES` | список `@handle` через запятую — они получат админку при первом входе |

У Telegram-бота нужно указать домен (`/setdomain`), равный тому, на котором
крутится frontend. Для входа через Google или Apple включи соответствующий флаг и задай идентификатор клиента.

## Архитектура

```
repo/
├── docker-compose.yml
├── backend/                  # FastAPI
│   ├── app/
│   │   ├── main.py           # приложение, lifespan, фоновый ticker
│   │   ├── config.py         # pydantic-settings
│   │   ├── db.py             # async SQLAlchemy
│   │   ├── core/security.py  # JWT + зависимости
│   │   ├── models/           # User, Balance, Order, Trade, Mining, Auction, Casino, Jackpot, Feed, Promo, Referral, DailyBonus
│   │   ├── schemas/          # pydantic-модели ответов
│   │   ├── routes/           # auth, market, wallet, exchange, mining, auction, casino, leaderboard, profile, admin, ws
│   │   └── services/
│   │       ├── auth/         # telegram/google/apple верификаторы
│   │       ├── game/         # matching, mining, casino, auction, ticker
│   │       ├── pubsub.py     # внутренний hub для WebSocket
│   │       └── provisioning.py  # создание юзера + кошелька + фермы + рефералка
│   └── alembic/              # миграции
└── frontend/                 # Vite + React SPA
    └── src/
        ├── App.tsx           # роутинг
        ├── api/              # HTTP-клиент + endpoints
        ├── stores/           # zustand: session, market, toast
        ├── components/       # Glass / Btn / Chip / Chart / Ticker / Avatar / Row / Layout …
        ├── pages/            # LoginPage + 7 основных экранов + AdminPage
        └── styles/           # design tokens из дизайна (оригинальные oklch + glass)
```

### Ключевые решения

- **Единый матчинг-движок**: ордеры исполняются по price-time priority против
  открытого стакана противоположной стороны, а остаток добивается Резервом
  (центробанком). Баланс замораживается на входе, освобождается при отмене
  или после матча.
- **Авторитетное казино**: результат рулетки/coinflip считается на сервере
  через `secrets`, клиент получает угол поворота и анимирует к нему.
- **Ticker**: фоновая asyncio-корутина крутит цену случайным блужданием,
  начисляет майнинг всем фермам, закрывает просроченные лоты и пишет
  историю в `price_ticks` для графика.
- **WebSocket** `/ws?token=…` — отправляет снимок рынка раз в секунду плюс
  события из `hub` (обновление стакана, сделки). При реконнекте клиент
  восстанавливается автоматически.
- **Админка** (`/admin`, только для `is_admin=true`): пользователи + бан +
  грант баланса, промокоды, модерация аукционных лотов (active/rejected/featured),
  джекпот и сводная статистика.

## Экраны

| Маршрут | Что делает |
| --- | --- |
| `/login` | Вход через Telegram / Google / Apple. Подхватывает `?ref=CODE` |
| `/home` | Дашборд: цена CBC/MPL, портфель, стакан, Резерв, лента событий |
| `/trade` | Биржа: форма ордера (buy/sell), быстрое %-заполнение, стакан/сделки/мои ордера |
| `/mining` | Ферма GPU: визуализация слотов, купить/продать GPU, апгрейд, ежедневный бонус |
| `/auction` | NFT-лоты с редкостями, таймер, ставки +500 MPL, форма создания лота |
| `/casino` | Рулетка (анимированное колесо) + Coin-flip + hall of fame |
| `/ranks` | Пьедестал топ-3 и таблица топ-50 по CBC/MPL/эквити/сделкам |
| `/me` | Профиль: имя, бейджи, балансы, настройки, промокод, рефералка, история |
| `/admin` | Админка (скрыта для не-админов) |

## Общая игровая экономика

- P2P-сделки идут через общий стакан — вы реально покупаете CBC у другого
  пользователя по его цене
- Рулетка/coinflip и сделки автоматически кормят один джекпот
- Рейтинг — выборка из всех пользователей, обновляется в реальном времени
- Реферал приносит +30 000 MPL + 90 CBC инвайтеру и +10 000 MPL приглашённому

## Разработка

Запускай проверки из корня проекта. Для интерфейса нужна Node.js 22, для компиляции Python подойдёт окружение, созданное [выше](#без-docker).

```bash
python -m compileall -q backend/app
npm --prefix frontend ci
npm --prefix frontend test
npm --prefix frontend run typecheck
npm --prefix frontend run build
```

Frontend-тесты проверяют восстановление сессии, выход во время запроса,
истечение токена, повтор после временной ошибки и возврат на исходный маршрут
после входа. API и ответы провайдеров подменены, экономические страницы в
интеграционных тестах заменены инертными компонентами. Тесты не запускают
backend, не обращаются к провайдерам и не выполняют операции с балансом.

Если проверка сохранённой сессии временно недоступна, интерфейс предлагает
«Повторить» или «Войти заново», без автоматического цикла запросов. Ответ 401
с текущим токеном завершает сессию и возвращает на вход; запоздавший ответ
от старого токена не отменяет новый вход. После успешной проверки пользователя
восстанавливается исходный известный маршрут, включая query и fragment.
Ошибки входа видны и на странице `/login`; сообщения об успехе появляются
только после проверки сессии. Реальные OAuth-провайдеры этими тестами не проверяются.

Миграции:

```bash
cd backend
alembic revision --autogenerate -m "описание"
alembic upgrade head
```

## Лицензирование и имена

SF Pro нужно лицензировать для Apple-платформ; в вебе подставляется Geist
(Vercel) как близкий по метрикам. JetBrains Mono — open. Логотип CobyaCoin —
собственность автора проекта.

CobyaCoin — обучающая симуляция криптовалютной биржи. MPL и CBC не являются
реальной валютой и не имеют денежной ценности.
