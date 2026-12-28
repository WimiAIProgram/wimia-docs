# Архитектура WimiAi

Документ описывает компоненты системы, потоки данных, модель данных,
безопасность и текущий статус реализации (что работает, а что — заглушка).
Полное описание продукта — в [PROJECT.md](PROJECT.md), принятые решения — в
[DECISIONS.md](DECISIONS.md).

## 1. Компоненты

| Компонент | Репозиторий | Назначение | Порт (внутр.) |
|---|---|---|---|
| Telegram-бот | `wimia-bot` | интерфейс в Telegram (aiogram), тарифы, лимиты, учёт токенов, кредиты, заказы, внутренний HTTP API | 8081 |
| Сайт | `wimia-web` | лендинг, профиль, покупка кредитов, Telegram Login Widget, вебхук RollyPay | 8000 |
| Диспетчер | `wimia-dispatcher` | сессии, маршрутизация команд между ботом/CLI и коннекторами (WSS), пересылка approval | 8000 |
| Sandbox | `wimia-sandbox` | изолированный запуск Python-кода агента в эфемерных Docker-контейнерах по HTTP (внутренний сервис) | 8090 |
| Коннектор | `wimia-connector` | CLI на ПК пользователя: исходящее WSS-соединение к диспетчеру, выполнение разрешённых команд | — |
| Документация | `wimia-docs` | `PROJECT.md`, `PRIVACY.md`, `TERMS.md`, `ARCHITECTURE.md`, `DECISIONS.md` | — |
| Инфраструктура | `wimia-infra` | `docker-compose.yml`, `nginx/nginx.conf`, скрипты деплоя и бэкапа | 80 / 443 |
| Инфраструктура данных | — | PostgreSQL 16 (users, subscriptions, credits, orders, usage, connectors, sessions), Redis 7 (FSM, дедупликация, антифлуд, кэш контекста) | 5432 / 6379 (только внутри сети) |
| Внешние сервисы | — | Telegram Bot API, AllTokens.ru (LLM API), RollyPay (платежи), MGRAM (реклама), Telegram Stars | — |

## 2. Схема развёртывания (ASCII)

```text
                          ИНТЕРНЕТ
                             |
          +------------------+--------------------+
          |                  |                    |
    Telegram users      Браузер (сайт)       RollyPay (вебхук)
          |                  |                    |
          v                  v                    |
   Telegram Bot API     HTTPS :443 (в плане)      |
          |                  |                    |
          |              +---v----+               |
          |              | nginx  |<--------------+
          |              |  :80   |  POST /api/rollpay/callback
          |              +---+----+
          |           +------+-------+
          |           |              |
          |    location /         location /ws/ , /api/sessions
          |           |              |
          |           v              v
          |     +-----------+   +----------------+
          |     | wimia-web |   | wimia-        |
          |     |   :8000   |   | dispatcher     |
          |     +-----+-----+   |   :8000        |
          |           |         +--------+-------+
          |           | HTTP             ^   ^
          |           | (bot internal API)|   | WSS (исходящее
          |           | Bearer token    |   | соединение с ПК)
          |           v                 |   |
          |     +-----------+           |   |   +-----------------+
          +---->| wimia-bot |-----------+   +---| wimia-connector |
                |  :8081    |  HTTP /api/sessions  |   (ПК юзера)    |
                +-----+-----+                   +-----------------+
                      |
                      | HTTPS (Bearer ALLTOKENS_API_KEY)
                      v
                +----------------+
                | AllTokens.ru   |
                |  alltokens/free|  <-- бесплатный пул (free-тариф)
                |  платные модели|  <-- тарифы и кредиты
                +----------------+

  Внутренние сервисы Docker-сети wimia (наружу НЕ публикуются):
     postgres:5432  <-- bot, dispatcher, web(через bot API)
     redis:6379     <-- bot (контекст ctx:{id}, дедупликация dedup:overload:{id}, антифлуд flood:{id}, FSM)
     sandbox:8090   <-- bot (HTTP POST /run, Bearer SANDBOX_API_TOKEN) --> docker.sock --> эфемерные контейнеры кода
     sandbox НЕ публикуется наружу (expose без ports) и не проксируется nginx; docker.sock — только у sandbox
```

## 3. Потоки

### 3.1. Чат (бот → AllTokens)

1. Пользователь отправляет текст в Telegram. Бот получает обновление через
   long polling от Telegram Bot API.
2. `get_or_create_user` находит или создаёт запись в `users`.
3. `resolve_model(plan, selected_model)` выбирает модель из курируемого
   списка тарифа (недоступная выбранная модель заменяется моделью по
   умолчанию для тарифа).
4. `check_message_allowed` проверяет лимиты за календарный день/неделю/месяц
   по `Europe/Moscow`:
   - бесплатный тариф — счётчики запросов и токенов, затем баланс кредитов;
   - платный тариф — сумма `cost_rub` по `usage.source = 'subscription'` в
     пределах лимитов тарифа, затем баланс кредитов;
   - премиум-модели (`credits_only`) — только при положительном балансе
     кредитов.
   При отказе бот отвечает причиной и inline-кнопками «Тарифы»/«Купить
   кредиты».
5. Бот вызывает AllTokens `POST /chat/completions` с `model =
   api_model(plan, model)` (`alltokens/free` для free-тарифа, иначе id
   модели) и системным промптом WimiAi.
6. Ответ: `record_usage` считает стоимость (`prompt*input +
   completion*output` / 1e6), пишет строку в `usage` и при источнике
   `credits` списывает стоимость из леджера `credit_transactions` с
   `idempotency_key = usage:{usage.id}`. Коммит до отправки ответа.
7. Ошибки:
   - `AllProvidersFailedError` (HTTP 503, код `all_providers_failed`) —
     короткое уведомление о перегрузке с дедупликацией 10 минут на
     пользователя и кнопкой перехода на тарифы; `request_id` логируется;
   - прочие `AllTokensError` — извинение и лог.
8. На бесплатном тарифе после успешного ответа вызывается MGRAM (если `MGRAM_ENABLED=true`;
   см. ниже) — отдельным сообщением, с маркировкой и только при отсутствии approval.

### 3.2. Оплата кредитов (два канала: Stars в боте и RollyPay на сайте)

Кредиты продаются **двумя способами** и пополняют один и тот же баланс кредитов:
- **Telegram Stars в боте** — одноразовый счёт (без `subscription_period`); идемпотентность по
  `telegram_payment_charge_id`;
- **RollyPay на сайте** — существующий поток заказов; идемпотентность по `order_id`.

#### 3.2.1. Stars в боте

1. `/buy` или кнопка «💳 Купить кредиты» в `/balance` показывает пакеты кредитов за Stars:
   кредитов столько же, сколько за рубли, а цена в Stars чуть выше и компенсирует комиссию
   вывода Stars (~6–8% против ~4% у RollyPay; 30% в мобильных покупках — наценка
   Apple/Google для покупателя, а не вычет из выплаты). Цены в
   `STARS_PRICE_CREDITS_PACKAGE_*` и кредиты в `STARS_CREDITS_PACKAGE_*` — предварительные
   (решение 61). Цена пересчитывается по живому курсу USD/RUB: `ExchangeRateService`
   (`services/exchange_rate.py`) запрашивает `USD_RUB_API_URL` не чаще
   `USD_RUB_CACHE_TTL_SECONDS`, кэширует в Redis `exchange:usd_rub`/`exchange:usd_rub:last` и
   памяти; при сбое API — последний успешный курс или `USD_RUB_FALLBACK=81,9726`. Формула:
   `stars_price = round(credits_target_rub / (0,013 × USD/RUB × 0,93))`; при 81,9726 ₽/USD
   базовые 105/315/520/1030 ⭐, при 90 ₽/USD p100 ≈ 96 ⭐ (решение 64).
2. Пользователь выбирает пакет (`credits:choose:{package_id}`); бот вызывает
   `create_invoice_link` (`currency="XTR"`, `provider_token=""`,
   `payload="credits:{package_id}:{telegram_id}"`, `title`, `description`, `prices`, без
   `subscription_period` — разовая покупка) и присылает ссылку «Оплатить N ⭐». Создание счёта
   ограничено rate limit `ratelimit:subscribe:{telegram_id}` (5/час).
3. `pre_checkout_query` (фильтр `credits:`) проверяет формат payload, владельца и
   `total_amount` по актуальному динамическому курсу; при несовпадении — отказ.
4. `successful_payment` (фильтр `credits:`): `credit_service.apply_stars_credits_payment` в одной
   транзакции проверяет `telegram_payment_charge_id` в `payment_events`/`credit_transactions`,
   пишет `payment_events` (`event_type="stars_credits_purchase"`, `plan=package_id`,
   `stars_amount`, payload), начисляет кредиты в `credit_transactions` (`reason="stars_purchase"`,
   `idempotency_key="stars:{charge_id}"`, `telegram_payment_charge_id`) и отвечает «Зачислено N
   кредитов. Ваш баланс: M». Повтор с тем же `charge_id` → ответ «платёж уже учтён», повторного
   начисления нет. Полный `telegram_payment_charge_id` не логируется (только последние 4 символа).
5. Хендлеры кредитов подключены в `build_router` **до** `subscription.router`: у подписки
   `pre_checkout_query`/`successful_payment` без фильтра по payload, поэтому счета кредитов
   перехватываются фильтрами `CreditsPreCheckoutFilter`/`CreditsPaymentFilter`.

#### 3.2.2. RollyPay на сайте

1. Пользователь авторизуется на сайте через Telegram Login Widget. Бэкенд
   проверяет HMAC-SHA256 подпись данных (ключ — SHA-256 от токена бота),
   возраст `auth_date` и кладёт `telegram_id` в подписанную cookie-сессию.
2. На странице `/buy` пользователь выбирает пакет (например, 300 ₽ → 160
   кредитов) и отправляет форму.
3. `wimia-web` вызывает внутренний API бота `POST /internal/orders`
   (`Authorization: Bearer BOT_BACKEND_TOKEN`). Бот создаёт заказ со статусом
   `pending`: `order_id = "ord_" + secrets.token_hex(8)`, сумма и количество
   кредитов берутся из каталога, не от клиента.
4. `wimia-web` вызывает RollyPay `POST /payments` с `order_id`, суммой,
   `callback_url = {WEB_BASE_URL}/api/rollpay/callback`, `metadata.telegram_id`
   и получает `pay_url`. Пользователь перенаправляется на `pay_url`.
5. После оплаты RollyPay отправляет `POST /api/rollpay/callback` с заголовком
   `X-Signature`.
6. `wimia-web`:
   - проверяет подпись `HMAC-SHA256(raw_body, ROLLPAY_CALLBACK_SECRET)`
     (`compare_digest`); неверная подпись → `401`, зачисление не происходит;
   - разбирает событие (толерантный парсер, ожидается `event ==
     "payment.paid"`); прочие события → `200 {"status": "ignored"}`;
   - при отсутствии `order_id`/`telegram_id`/`amount` → `400`;
   - вызывает внутренний API бота `POST /internal/orders/{order_id}/confirm`
     с `paid_amount_rub`.
7. Бот `confirm_order`:
   - заказа нет → `404`;
   - сумма не совпадает с суммой заказа → `409` (статус остаётся `pending`,
     warning в лог);
   - заказ уже `paid` → `200` с `already_paid: true`, повторного начисления
     нет;
   - иначе статус → `paid`, `paid_at = now`, в леджер `credit_transactions`
     добавляется начисление с `reason = "purchase"` и
     `idempotency_key = "order:{order_id}"`.
8. Вебхук возвращает `200 {"status": "ok", "already_paid": ...}`. Если бот
   недоступен — `503`, RollyPay повторит доставку.

Идемпотентность обеспечивается на двух уровнях: бот не начисляет повторно по
`order_id` (статус `paid` + уникальный `idempotency_key` в леджере), вебхук
терпим к повторной доставке. Сумма и состав пакета никогда не берутся из
браузера.

Оба канала (Stars в боте и RollyPay на сайте) пополняют один баланс кредитов
(`credit_transactions`). История покупок в профиле
(`GET /internal/users/{telegram_id}/profile`) объединяет заказы RollyPay
(`source="rollypay"`) и покупки Stars (`source="stars"`, `stars_amount`,
`amount_rub=null`) в `purchases` (последние 20 покупок).

### 3.3. Агент v1 и sandbox-сервис

Поток `/agent <задача>` → `AgentLoop` (этап 6):

1. Бот проверяет доступ пользователя (`check_message_allowed`), эффективный тариф и модель;
   `supports_tools=false`/неизвестно → отказ «Выбранная модель не поддерживает агентский режим…».
2. Прогресс-сообщение с кнопкой «⏹ Отменить»; `AgentLoop` вызывает модель с `tools`
   (`web_search`, `run_python`, `read_file`, `write_file`), до 12 шагов / 240 с.
3. Каждый шаг — обычный вызов `chat_completion`: usage списывается как чат (бюджет подписки →
   кредиты), стоимость шага делится между tool calls и пишется в `agent_actions.cost_tokens`.
   При исчерпании лимита токенов — остановка «Лимит токенов исчерпан…».
4. `web_search` — адаптеры Tavily/Serper/DuckDuckGo/SearXNG; `read_file`/`write_file` —
   `AGENT_FILES_DIR/{telegram_id}/` (защита от `..`/абсолютных путей/симлинков). `run_python` и
   `write_file` требуют approval (`pending_actions`, Approve/Reject, TTL 300 с, одноразово);
   `web_search`/`run_python` проверяют дневные квоты (5/20/100/300 и 0/10/50/150, +1 демо на free).
5. После лимита шагов/времени/отмены/ошибки — принудительный частичный ответ, цикл не падает.
6. MGRAM получает фактический `approval_pending` (`pending_actions`) и не показывается во время
   ожидания подтверждения.

`run_python`: поток бот → sandbox → Docker (этап 6.5):

```text
  wimia-bot (AgentLoop/RunPythonTool)              wimia-sandbox (FastAPI, :8090)                Docker-хост
  ----------------------------------- HTTP POST /run ------------------------- docker run --rm ... --------
  HttpSandboxRunner(settings, bot) --------------> verify_token (Bearer) --------> python -I - (stdin)
    Authorization: Bearer <token>                    rate limit 60/мин, 10 параллельно   --network none, --read-only
    {"code", "timeout_seconds", "max_output_chars"}  DockerRunner.run()                  --user 1000:1000, --cap-drop ALL
    <-- {"ok", "stdout", "stderr", "exit_code",...}  logs sandbox_run_* (без кода)       --memory/--cpus/--pids-limit
  ошибка: sandbox_unavailable / sandbox_auth_failed  429 (Retry-After) / docker_unavailable  эфемерный контейнер
  (алерты админам, дедупликация)                     docker.sock — только у sandbox
```

- Сервис `sandbox` в `wimia-infra` собирается из `../wimia-sandbox`, доступен только в сети `wimia`
  (`expose: 8090`, без `ports`), nginx его не проксирует. `docker.sock` проброшен только ему; у бота
  доступа к Docker нет.
- `DockerRunner` запускает новый контейнер на каждый запрос:
  `docker run --rm --interactive --network none --memory 256m --cpus 0.5 --pids-limit 64 --read-only
  --tmpfs /tmp:rw,noexec,nosuid,size=64m --user 1000:1000 --cap-drop ALL --security-opt
  no-new-privileges --env PYTHONDONTWRITEBYTECODE=1 --env HOME=/tmp python:3.11-slim python -I -`;
  код — через stdin, хост-директории не монтируются. Таймаут (по умолчанию 30 с, максимум 60)
  принудительно удаляет контейнер (`docker rm -f <name>`) и убивает процесс CLI; вывод обрезается до
  `max_output_chars` (`truncated=true`). Docker недоступен
  (нет бинаря или `exit 125`) → `ok=false, error=docker_unavailable`, код на хосте не выполняется.
- `run_python` проверяет квоту и получает approval до вызова инструмента; результат уходит модели
  JSON-ом. Ошибки sandbox (`sandbox_unavailable`, `sandbox_auth_failed`, `timeout`, `memory_limit`)
  не роняют цикл: модель получает JSON с ошибкой и завершает задачу.
- Бот: `HttpSandboxRunner` шлёт `POST {SANDBOX_URL}/run` с Bearer `SANDBOX_API_TOKEN` и HTTP-таймаутом
  `timeout + 5 с` (не меньше `SANDBOX_TIMEOUT_SECONDS=35`). Сеть/5xx → `sandbox_unavailable`
  (алерт админам, если сбой длится дольше `SANDBOX_OUTAGE_ALERT_SECONDS=300`, состояние
  `sandbox:down_since` в Redis); 401/403 → `sandbox_auth_failed` + немедленный алерт
  (`alert:dedup:{type}`).

### 3.4. Управление ПК (бот/CLI → dispatcher ← коннектор)

```text
  Бот (или CLI)                     wimia-dispatcher                  Коннектор (ПК)
      |                                   |                                 |
      |  WSS /ws/client?telegram_id=...   |                                 |
      |  Authorization: Bearer <secret>   |                                 |
      |---------------------------------->|                                 |
      |  {"type":"command", session_id,   |                                 |
      |   command, args, request_id}      |                                 |
      |                                   |  WSS /ws/connector              |
      |                                   |<---- исходящее соединение ------|
      |                                   |  Authorization: Bearer <token>  |
      |                                   |  register {connector_id}        |
      |                                   |-------------------------------->|
      |                                   |  {"type":"command", request_id, |
      |                                   |   command, args}                |
      |                                   |-------------------------------->|
      |                                   |                        Executor (sandbox)
      |                                   |<---- {"type":"result", ...} ----|
      |<--- {"type":"result", ...} -------|                                 |
      |                                   |                                 |
      |  (опасное действие)               |                                 |
      |<--- {"type":"approval_request"} --|<--- approval_request -----------|
      |--- {"type":"approval_decision"} ->|---- approval_decision --------->|
```

- Коннектор открывает **исходящее** WSS-соединение к диспетчеру; входящие
  порты на ПК не открываются.
- Диспетчер проверяет `Authorization: Bearer DISPATCHER_SECRET` (или
  query-параметр `token`) при подключении; неверно/пусто → закрытие с кодом
  4401.
- Команда принимается только для существующей активной сессии, где
  `telegram_id` совпадает; `connector_id` берётся из сессии или сообщения.
- Если коннектор offline или сессия не найдена — клиенту возвращается
  `{"type":"error", ...}`.
- Pending-запросы, клиенты и approvals хранятся в памяти процесса (TODO:
  Redis для горизонтального масштабирования и таймаутов/аудита approvals).
- Sandbox коннектора ограничивает файловые операции разрешёнными
  директориями (`allowed_dirs`); `run_python` на стороне коннектора —
  заглушка.

### 3.5. Модель данных

Все таблицы — PostgreSQL, id — целые PK. Суммы — `Decimal`/`Numeric`.

| Таблица | Назначение | Ключевые поля |
|---|---|---|
| `users` | профиль пользователя | `telegram_id` (unique), `username`, `first_name`, `plan` (`free`/`start`/`pro`/`max`), `selected_model`, `message_count`, `is_blocked` |
| `subscriptions` | активные/исторические подписки | `user_id` FK, `plan`, `started_at`, `expires_at`, индекс `(user_id, expires_at)` |
| `credit_transactions` | леджер кредитов (баланс = `SUM(amount)`) | `user_id` FK, `amount` `Numeric(12,4)` (со знаком), `reason` (`purchase`/`usage`/`admin_grant`/`stars_purchase`), `idempotency_key` (unique, nullable), `telegram_payment_charge_id` (unique, nullable; Stars) |
| `payment_events` | журнал платежей Telegram Stars (идемпотентность) | `id`, `user_id` FK, `telegram_id`, `event_type` (`stars_payment`/`stars_credits_purchase`), `plan` (тариф или package_id), `stars_amount`, `telegram_payment_charge_id` (unique), `provider_payment_charge_id`, `invoice_payload`, `created_at` |
| `orders` | заказы на покупку кредитов | `order_id` (unique), `user_id` FK, `package_id`, `amount_rub`, `credits`, `status` (`pending`/`paid`/`failed`/`canceled`), `provider` (`rollypay`), `paid_at` |
| `usage` | учёт запросов к моделям | `user_id` FK, `model`, `prompt_tokens`, `completion_tokens`, `total_tokens`, `cost_rub`, `source` (`free`/`subscription`/`credits`), `request_id`, `created_at`, индекс `(user_id, created_at)` |
| `connectors` | зарегистрированные CLI-коннекторы | `connector_id` (unique), `name`, `owner_telegram_id`, `is_active`, `last_seen_at` |
| `sessions` | агентские сессии диспетчера | `session_id` (unique), `telegram_id`, `connector_id`, `title`, `status` (`active`/`closed`) |

Redis: контекст диалога бота — ключ `ctx:{telegram_id}`, JSON-список
`{role, content}`, последние 12 сообщений, TTL 24 часа, обрезка по оценке
длины (порог 4000 токенов, последние 4 сообщения сохраняются), команда
`/reset`. При недоступном Redis бот работает одношагово. Дедупликация уведомлений
о перегрузке — `dedup:overload:{telegram_id}` (`SET NX EX 600`, 10 минут),
антифлуд — `flood:{telegram_id}` (`INCR` + `EXPIRE 60`, лимит 10 сообщений/мин).
При недоступном Redis обе структуры работают через fallback в память процесса
(лог `redis_unavailable=True`). FSM сценария оплаты подписки
(`choosing_plan → waiting_payment → confirming`) хранится в `RedisStorage`
(TTL 1 час), при недоступном Redis — `MemoryStorage`.

Подписки Telegram Stars: `/subscribe` → выбор тарифа → счёт `create_invoice_link`
(`currency="XTR"`, `provider_token=""`, `subscription_period = 30 × 86400`,
`payload="sub:{plan}:{telegram_id}"`) → `pre_checkout_query` (проверка payload,
пользователя и суммы) → `successful_payment`: идемпотентность по
`telegram_payment_charge_id` (`payment_events` + уникальный ключ в `subscriptions`),
активация или продление `expires_at` на 30 дней, смена тарифа закрывает старую
подписку. Фоновая задача `subscription_maintenance_loop` (интервал
`SUBSCRIPTION_CHECK_INTERVAL_SECONDS`, по умолчанию 3600 с) помечает истёкшие
подписки (`is_active=False`), возвращает `users.plan` на free, отправляет
уведомление об истечении и напоминание за `SUBSCRIPTION_REMINDER_DAYS` (3) дня
(однократно — `expired_notified_at`, `reminder_sent_at`). Истёкшая подписка
откатывает на free и лениво — при `sync_user_plan` в чате, `/balance`, `/model`
и профиле внутреннего API. Лимит премиум-моделей (Fable/Astra) —
`PREMIUM_MONTHLY_TOKEN_LIMIT` (50 000) токенов на пользователя за календарный
месяц (Москва) по `usage`; сверх лимита — отказ с предложением купить кредиты
или выбрать другую модель.

Динамические цены моделей: при старте и далее раз в `MODELS_CACHE_TTL_SECONDS` (по умолчанию
3600 с, фоновая задача `model_prices_refresh_loop`) бот берёт каталог `GET {ALLTOKENS_BASE_URL}/models`
(заголовок `Authorization: Bearer ALLTOKENS_API_KEY`), применяет цены к курируемым моделям
(`tariff_service.apply_model_prices`: `price_changed` в лог и алерт, исчезнувшая модель →
`available=False`), кладёт каталог в Redis `alltokens:models` (TTL) и в память процесса. Если API
недоступен — используется свежий кэш Redis, затем последний удачный кэш в памяти, затем аварийный
набор `FALLBACK_MODEL_PRICES`; в двух последних случаях — лог `models_fetch_failed=True` и алерт
администраторам (`ADMIN_IDS`). Матрица доступа §8.2 (min_plan, credits_only, премиум) не меняется.

Оплата кредитов через сайт: `wimia-web` → `POST /internal/orders` (pending-заказ в БД бота, сумма и
кредиты из каталога) → `POST {ROLLYPAY_BASE_URL}/api/v1/payments` с `X-API-Key` и уникальным
`X-Nonce` → редирект на `pay_url`. Вебхук `POST /api/rollpay/callback`: rate limit по IP → чтение
сырого тела → `X-Signature = HMAC_SHA256(ROLLYPAY_SIGNING_SECRET, X-Timestamp + "." + raw_body)`
(constant-time) → окно `X-Timestamp` 300 с → только после этого JSON → только `payment.paid` →
`POST /internal/orders/{order_id}/confirm` с суммой и `telegram_id` (бот сверяет с заказом и
владельцем; несовпадение → 409 → сайт отвечает 403 и шлёт алерт через `POST /internal/alerts`) →
повтор для paid-заказа → `200 already_paid`. Фоновая задача сайта `reconcile_loop` (lifespan,
раз в `ROLLYPAY_RECONCILE_INTERVAL_SECONDS`) сверяет pending-заказы старше
`RECONCILE_MIN_AGE_MINUTES` через `GET /internal/orders/pending` и `GET /api/v1/payments/{order_id}`;
оплаченный, но не подтверждённый вебхуком заказ подтверждается идемпотентно (логи
`reconcile_paid`/`reconcile_failed`). Rate limiting сайта — in-memory скользящее окно
(`order_limiter`, `webhook_limiter`), бот — Redis-антифлуд и дедупликация (fallback в память).

Безопасность сайта (этап 4.5): rate limiting — Redis `ratelimit:{scope}:{key}` (INCR + EXPIRE
окна), fallback в память процесса (`redis_unavailable=True`); серверные сессии — `session:{id}` →
`telegram_id` в Redis с TTL 7 дней, `session_id` лежит в подписанной cookie, логаут удаляет ключ,
`resolve_session_telegram_id` проверяет наличие сессии на `/profile`, `/buy` (нет — очистка cookie и
редирект на `/`); реестр исходящих `X-Nonce` — `rollpay:nonce:{nonce}` (`SET NX EX 600`), повтор не
отправляется (`nonce_reuse`). Ключи Redis бота: `ctx:{telegram_id}`, `dedup:overload:{telegram_id}`,
`flood:{telegram_id}`, `alltokens:models`; сайта: `ratelimit:*`, `session:*`, `rollpay:nonce:*`.

MGRAM (этап 5): после успешного ответа чата (и только тогда) `chat.py` вызывает
`MgramService.maybe_send_ad`: `MGRAM_ENABLED=true` → пользователь на free без активной подписки →
не в FSM оплаты подписки и без активного approval-запроса (`pending_actions`) → счётчик
`mgram:counter:{telegram_id}` (Redis INCR + EXPIRE 24 ч) → каждое N-е сообщение (по умолчанию 3) →
`GET {MGRAM_BASE_URL}/ads?telegram_id=...` (Bearer `MGRAM_API_KEY`, таймаут 3 с, 1 ретрай на
сеть/5xx) → объявление с `erid` и рекламодателем (иначе `mgram_unlabeled_skipped`, не показываем) →
отдельное сообщение с пометкой «Реклама», `erid`, рекламодателем и inline-кнопкой → лог
`mgram_ad_shown`, счётчик `metrics:mgram_impressions:{day}`, `POST /impressions`. Любая ошибка или
пустой ответ — тихий пропуск, лог `mgram_unavailable`, состояние `mgram:down_since`; алерт
`mgram_unavailable` администраторам — только если сбой длится дольше
`MGRAM_OUTAGE_ALERT_SECONDS` (300 с) с дедупликацией `alert:dedup:mgram_unavailable`; успешный
показ сбрасывает `mgram:down_since`.

Наблюдаемость и алерты: `notify_admins(bot, type, text)` — дедупликация `alert:dedup:{type}`
(TTL `ALERT_DEDUP_TTL_SECONDS`, 10 мин) + отправка в `ADMIN_IDS` + метрика `metrics:alerts:{day}`.
Типы: `overload_503` (503 `all_providers_failed`), `prices` (`price_changed`,
`unexpected_price_format`, `models_fetch_failed`, `model_missing`), `mgram_unavailable`,
`low_balance`; алерты сайта (RollyPay mismatch/unknown order, `nonce_reuse` из покупки/сверки) идут
через `POST /internal/alerts`. Фоновый цикл `observability_loop` (запускается в `main.py`): после
`DAILY_SUMMARY_HOUR_MSK` (10:00 МСК) раз в сутки отправляет сводку (`summary:sent:{YYYY-MM-DD}`,
NX EX 2 суток; лог `daily_summary_sent`) и раз в `LOW_BALANCE_CHECK_INTERVAL_SECONDS` проверяет
баланс AllTokens (`low_balance`; при неподтверждённом эндпоинте — лог `balance_check_unavailable=True`).
Суточные счётчики: `metrics:overload_503|errors|alerts|mgram_impressions|mgram_unavailable:{YYYY-MM-DD}`
(INCRBY + EXPIRE 2 суток). Rate limit `/subscribe` — `ratelimit:subscribe:{telegram_id}`
(5/час, INCR + EXPIRE), fallback в память. Логи при `LOG_JSON=true` — JSON-строки с `timestamp`,
`level`, `event`, `telegram_id`, `request_id`.

Агент v1 (этап 6): `/agent <задача>` → проверка тарифа и модели (`supports_tools`; неизвестно → False) →
прогресс-сообщение с кнопкой «⏹ Отменить» → `AgentLoop` вызывает модель с `tools`
(`web_search`, `run_python`, `read_file`, `write_file`); до 12 шагов / 240 с. Usage каждого шага
списывается как обычный чат (бюджет подписки → кредиты), стоимость шага делится между tool calls
и пишется в `agent_actions`. `web_search` — адаптеры Tavily / Serper / DuckDuckGo / SearXNG
(`WEB_SEARCH_BACKEND`); `run_python` — через `HttpSandboxRunner` в сервис `wimia-sandbox`
(`POST {SANDBOX_URL}/run`), который запускает Docker-контейнер (`--network none`, `--read-only` + tmpfs
`/tmp`, `--user 1000:1000`, `--cap-drop ALL`, лимиты memory/cpus/pids, код через stdin, таймаут
30 с, вывод ≤ 10 000 симв.; бот к Docker-хоста доступа не имеет); `read_file`/`write_file` — `AGENT_FILES_DIR/{telegram_id}/`
(абсолютные пути, `..`, `~`, симлинки наружу запрещены). Опасные действия (`run_python`,
`write_file`) требуют approval: запись в `pending_actions`, сообщение с кнопками `approve:{id}` /
`reject:{id}`, ожидание в `ApprovalBroker` (TTL `AGENT_APPROVAL_TTL_SECONDS`), одноразовое решение
только владельца. Квоты в день по Москве: web_search 5/20/100/300, run_python 0/10/50/150
(+1 демо на free при `AGENT_FREE_DEMO_RUN_PYTHON`) — по `agent_actions`
(approved/completed/failed). Отмена — `agent:cancel:{telegram_id}` (Redis, TTL 300 с) с кнопки
«⏹ Отменить», проверяется перед каждым шагом и tool call. MGRAM получает реальный
`approval_pending` (активный `pending_actions`) и не показывается в момент ожидания подтверждения.
После лимита шагов/времени/отмены — принудительный частичный ответ. Модели данных этапа 6:
`agent_actions` (журнал действий и стоимости шагов), `pending_actions` (запросы подтверждения).

Sandbox-сервис (этап 6.5): отдельный репозиторий `wimia-sandbox` (FastAPI, `POST /run` с Bearer
`SANDBOX_API_TOKEN`, `GET /healthz` → `{status, docker_available}`); rate limiting 60/мин и 10
одновременных контейнеров → 429 + `Retry-After`; Docker-раннер — `docker run` с флагами изоляции
(см. §3.3), исходы `timeout`/`memory_limit`/`docker_unavailable`/`internal_error`; логи
`sandbox_run_started/finished` без кода. В `wimia-infra`: сервис `sandbox`, `docker.sock` только у
него, `bot` зависит от `sandbox` и получает `SANDBOX_URL=http://sandbox:8090` и `SANDBOX_API_TOKEN`.

## 4. Безопасность

- Секреты только в `.env`/GitHub Secrets; в репозиториях и compose нет
  паролей/токенов. `.env` в `.gitignore`.
- Наружу публикуется только nginx (80, в плане 443 с TLS). Внутренние
  сервисы (бот API 8081, web 8000, dispatcher 8000, postgres 5432, redis
  6379, sandbox 8090) доступны только в Docker-сети `wimia`.
- Sandbox-сервис — единственный владелец `docker.sock` (root-эквивалент) и единственный,
  кто запускает Docker-контейнеры с кодом пользователя; бот ходит только в его HTTP API
  (Bearer `SANDBOX_API_TOKEN`, `hmac.compare_digest`, rate limiting 60/мин и 10 параллельных,
  порт наружу не публикуется, nginx не проксирует). Без/неверный токен → 401.
- Внутренний API бота защищён `Authorization: Bearer BOT_BACKEND_TOKEN`
  (`hmac.compare_digest`); пустой токен → отказ.
- API сессий и WebSocket диспетчера защищены `DISPATCHER_SECRET`.
- Вебхук RollyPay: проверка HMAC-SHA256 подписи `X-Signature`; без валидной
  подписи зачисление невозможно.
- Telegram Login Widget: проверка `hash` через HMAC-SHA256 с ключом из токена
  бота, проверка `auth_date`.
- Cookie сессии сайта подписаны (`itsdangerous`), `SameSite=Lax`,
  `Secure` — в продакшене через `SESSION_COOKIE_SECURE=true`.
- Идемпотентность платежей по `order_id` и `idempotency_key` в леджере.
- Белый список Telegram User ID для управления ПК (цель), sandbox для
  файловых операций, подтверждение опасных действий, аудит/логирование.
- Агентский цикл ограничен по шагам (12) и времени (240 с); запуск кода —
  только в изолированном контейнере с лимитами (`--network none`, `--read-only`, non-root,
  `--cap-drop ALL`, `no-new-privileges`, лимиты памяти/CPU/PIDs, таймаут, лимит вывода);
  при недоступном Docker код на хосте не выполняется (fail-closed).
- Ограничения: rate limit/антифлуд и allowlist пользователей для управления
  ПК — в плане; in-memory структуры диспетчера не переживают рестарт и не
  масштабируются горизонтально без Redis.

## 5. Что реализовано, а что — заглушки

Реализовано (этапы 1–6.5):
- бот: команды `/start`, `/help`, `/reset`, `/subscribe`, `/balance`, `/tariff`,
  `/model`, `/buy`, `/admin`, `/agent`; чат через AllTokens (контекст в Redis,
  стриминг), лимиты и учёт `usage`, леджер кредитов, заказы и их подтверждение,
  подписки Telegram Stars (инвойс, `pre_checkout_query`, `successful_payment`,
  автопродление, истечение и напоминания), лимит премиум-моделей, админ-операции,
  внутренний API, Redis-дедупликация уведомлений о перегрузке и антифлуд;
- агент v1: `/agent` → `AgentLoop` (tool calling, до 12 шагов / 240 с), `web_search`
  (4 адаптера), `run_python` через `wimia-sandbox` по HTTP, `read_file`/`write_file`
  в `AGENT_FILES_DIR/{telegram_id}/`, approval Approve/Reject (`pending_actions`,
  TTL, одноразово), дневные квоты и отмена (`agent:cancel:{telegram_id}`), стоимость
  шагов в `agent_actions`; неизвестный `supports_tools` → False + лог
  `supports_tools_unknown`;
- MGRAM (клиент, счётчик, правила показа, тихий пропуск, алерты), наблюдаемость
  (дедупликация алертов, ежедневная сводка, проверка низкого баланса, JSON-логи);
- sandbox-сервис `wimia-sandbox`: FastAPI `POST /run` (Bearer) и `GET /healthz`,
  rate limiting (60/мин, 10 параллельных), Docker-раннер с флагами изоляции,
  fail-closed при недоступном Docker, логи без кода;
- сайт: лендинг, профиль, покупка кредитов, Telegram Login Widget, проверка
  подписи вебхука RollyPay и проксирование подтверждения в бот;
- диспетчер: WebSocket коннекторов и клиентов, пересылка команд/результатов,
  пересылка запросов и решений approval, CRUD сессий, upsert коннекторов;
- коннектор: подключение с ретраями, `ping`, `read_file` в sandbox,
  заглушка `run_python`;
- инфраструктура: docker-compose (postgres, redis, bot, web, dispatcher, sandbox,
  nginx), nginx-конфиг, скрипты-заглушки деплоя и бэкапа.

Заглушки / TODO:
- `run_python` в коннекторе — заглушка (этап 7);
- `docker compose up` не проверялся в окружении без Docker; реальный запуск
  контейнеров и `run_python` в Docker-песочнице нужно подтвердить на машине с Docker
  (моки покрывают флаги, таймаут, OOM, rate limiting и API);
- `ApprovalBroker` и rate limiter sandbox — in-memory (TODO Redis при нескольких
  инстансах); `allowlist` пользователей для управления ПК — в плане;
- создание платежа RollyPay (`RollPayClient.create_payment`) — по
  предполагаемому контракту, требует сверки с документацией; проверка
  подписи и разбор вебхука реализованы;
- контракт MGRAM API не подтверждён (реклама выключена по умолчанию);
- approval-логика диспетчера — только пересылка, без таймаутов,
  персистентности, аудита и авто-отказа;
- `deploy.sh` / `backup.sh` — безопасные заглушки;
- возвраты Stars (`refundStarPayment`) — не реализованы; цены Stars (`STARS_PRICE_*`)
  предварительные и требуют уточнения курса;
- при недоступном Redis дедупликация, антифлуд, FSM и состояние `sandbox:down_since`
  работают в памяти процесса (не переживают рестарт и не общие для инстансов);
- автоматический fallback при 503 `all_providers_failed` выключен по умолчанию
  (`ALLTOKENS_FALLBACK_ENABLED=false`) и требует сверки эндпоинта баланса AllTokens;
- горизонтальное масштабирование диспетчера и sandbox через Redis — TODO;
- проверка `mypy`: `mypy src` проходит без ошибок в `wimia-bot` и `wimia-sandbox`.
