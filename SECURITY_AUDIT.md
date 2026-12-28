# Аудит безопасности WimiAi — этапы 4–6.5 (сайт, RollyPay, агент, sandbox)

Дата: 2026-12-29. Область: `wimia-bot`, `wimia-web`, `wimia-infra`, `wimia-docs` (в объёме,
затронутом этапом 4). Формат: чек-лист → статус → подтверждение в коде → остаточный риск / TODO.

Легенда: ✅ закрыто, ⚠️ принятый риск / ограничение MVP, 📝 TODO.

---

## 1. Секреты

| Проверка | Статус | Подтверждение |
|---|---|---|
| Нет ключей и токенов (известные префиксы провайдеров, PEM-заголовки) и паролей в коде и `.env.example` | ✅ | Статический скан всех 6 репозиториев по шаблонам префиксов ключей провайдеров и PEM-заголовкам — совпадений нет (в этом документе сами шаблоны не приводятся) |
| `.env.example` — только пустые `KEY=` с комментариями | ✅ | `wimia-bot/.env.example` (35 переменных), `wimia-web/.env.example` (33), `wimia-infra/.env.example` — значения пустые, проверено скриптом |
| `.env` в `.gitignore` во всех репозиториях, реальных `.env` нет | ✅ | `.gitignore` каждого репо содержит `.env`; файлов `.env` в репозиториях нет |
| Секреты читаются только через `pydantic-settings`/env | ✅ | `wimia-bot/src/bot/config.py`, `wimia-web/src/web/config.py`; дефолты секретов — пустая строка |
| В `docker-compose.yml` нет паролей/токенов, только `${...}` | ✅ | `wimia-infra/docker-compose.yml` (у `POSTGRES_PASSWORD` нет дефолта-секрета) |

⚠️ Вне репозиториев, в `/home/link/WimiAI`, лежат `api_github.txt` и `github-recovery-codes.txt`.
В репозитории они не попадали (папка не является git-репозиторием). Рекомендация: вынести за
пределы рабочей папки и перевыпустить ключ, если он реальный.

## 2. Вебхук RollyPay

| Проверка | Статус | Подтверждение |
|---|---|---|
| Подпись считается по СЫРОМУ телу (до разбора JSON) | ✅ | `wimia-web/src/web/routes/rollpay_callback.py`: `raw_body = await request.body()` → `verify_signature(raw_body, timestamp, signature, secret)` → только потом `json.loads(raw_body)`. Тест `test_signature_computed_over_raw_body_with_unusual_formatting` |
| Алгоритм `X-Signature = HMAC_SHA256(secret, X-Timestamp + "." + raw_body)` | ✅ | `wimia-web/src/web/services/rollpay.py::verify_signature`; секрет — `ROLLYPAY_SIGNING_SECRET` (fallback — устаревший `ROLLYPAY_CALLBACK_SECRET`), пустой секрет → отказ |
| Constant-time сравнение | ✅ | `hmac.compare_digest` в `verify_signature` (hex-подпись нормализуется к нижнему регистру, допускается префикс `sha256=`) |
| Свежесть `X-Timestamp` (окно 300 с) | ✅ | `is_timestamp_fresh`; просроченный/будущий/нечисловой timestamp → `401 stale timestamp`; окно — `ROLLYPAY_TIMESTAMP_TOLERANCE_SECONDS` |
| Событие только `payment.paid` (`payment.canceled`/`payment.expired` игнорируются) | ✅ | `event = parse_webhook(payload)` (`event_type`/`event`/`type`), иначе `200 {"status":"ignored"}`; тест `test_non_paid_event_ignored` |
| Сверка `order_id` и суммы с заказом в БД бота, а не с телом вебхука | ✅ | Сайт вызывает `POST /internal/orders/{order_id}/confirm` с `paid_amount_rub` и `telegram_id`; бот сверяет сумму (409) и владельца (409) с заказом в `orders`; сайт при несовпадении отдаёт `403 amount mismatch` + алерт. Тесты `test_amount_mismatch_returns_403_and_alerts`, `test_unknown_order_returns_403_and_alerts` |
| Неизвестный `order_id` отклоняется | ✅ | Бот: 404 → `OrderNotFoundError` → сайт `403 unknown order` + алерт |
| Идемпотентность: повтор не зачисляет кредиты дважды | ✅ | `payment_events.telegram_payment_charge_id` (unique) + `subscriptions.telegram_payment_charge_id`; `confirm_order` для `paid`-заказа возвращает `already_paid: true` без начисления; сайт на повтор отвечает `200 {"already_paid": true}` (тест `test_repeat_webhook_is_idempotent_via_bot`) |
| Зачисление кредитов в одной транзакции с леджером | ✅ | `credit_service.confirm_order`: `status=paid`, `paid_at`, `add_credits` (`idempotency_key=order:{order_id}`) — один `commit` в роуте бота |
| Учёт исходящих `X-Nonce` | ✅ | Реестр `rollpay:nonce:{nonce}` в Redis (`SET NX EX 600`, `web/services/nonce_registry.py`): nonce резервируется до отправки запроса, повтор не отправляется (`RollPayError`, лог `nonce_reuse`); fallback в память; тесты `test_registry_redis_reserve_ttl_and_restart`, `test_client_refuses_reused_nonce` |
| Секрет/подпись не логируются целиком | ✅ | В логах только факт «неверная подпись» и длина тела; алерты содержат `order_id`/`telegram_id`, но не заголовки |

⚠️ Контракт RollyPay (`POST /api/v1/payments`, `GET /api/v1/payments/{order_id}`,
`X-API-Key`, `X-Nonce`, формат `event_type`/`metadata`) взят из аудита-задания и вынесен в
`web/services/rollpay.py`. Перед продакшеном сверить с актуальной документацией RollyPay
(особенно: идентификатор платежа для запроса статуса — сейчас используется `order_id`).
📝 TODO: `X-Nonce` генерируется `secrets.token_hex(16)` на каждый запрос (уникален с
вероятностной гарантией; повтор в течение 10 минут у RollyPay → 401). Тест
`test_reused_nonce_gets_401` проверяет поведение клиента при 401 и уникальность nonce.

## 3. Telegram Login Widget и сессия

| Проверка | Статус | Подтверждение |
|---|---|---|
| `hash`: data-check-string (все поля кроме `hash`, сортировка), `secret_key = SHA256(bot_token)`, `HMAC-SHA256` | ✅ | `wimia-web/src/web/services/telegram_auth.py::verify_telegram_login` |
| Constant-time сравнение `hash` | ✅ | `hmac.compare_digest(expected_hash, received_hash)` |
| Проверка `auth_date` (не старше 86400 с, не из будущего > 300 с) | ✅ | `verify_telegram_login`; тесты `test_expired_auth_date_rejected`, `test_future_auth_date_rejected` |
| `telegram_id` берётся только из проверенных данных, не из произвольного query | ✅ | `/auth/telegram` принимает только подписанные Telegram поля; сессия хранит `id` после проверки; `/buy` и `/profile` берут `telegram_id` только из сессии |
| Сессия: обновление перед входом (защита от фиксации) | ✅ | `request.session.clear()` перед установкой `telegram_id` |
| Cookie: HttpOnly, SameSite=Lax, Secure в продакшене | ✅ | `SessionMiddleware` (`httponly=True` по умолчанию Starlette), `same_site="lax"`, `https_only=SESSION_COOKIE_SECURE` (в прод-`.env` — `true`); `SESSION_SECRET` обязателен в проде, пустой → эфемерный секрет + warning |
| Серверный отзыв сессий | ✅ | При `/auth/telegram` создаётся `session:{session_id}` → `telegram_id` в Redis (TTL 7 дней = срок cookie), `session_id` кладётся в подписанную cookie. `resolve_session_telegram_id` вызывается на `/profile`, `/buy` (GET/POST): при отсутствии/несовпадении ключа cookie очищается и происходит редирект на `/` (вход). `/logout` удаляет ключ — старая cookie перестаёт работать (тесты `test_logout_revokes_session_and_blocks_old_cookie`, `test_forced_revocation_redirects_to_login`, `test_login_creates_server_session_in_redis`). Fallback в память при недоступном Redis |
| `TELEGRAM_BOT_TOKEN` не попадает на страницы и в логи | ✅ | Токен используется только в `telegram_auth.py`; шаблоны его не получают |

⚠️ Серверный реестр сессий хранится в Redis (`session:*`); при недоступном Redis сессии
ведутся в памяти процесса (не переживают рестарт и не общие для инстансов, лог
`redis_unavailable=True`). Старые cookie без `session_id` не принимаются.

## 4. Telegram webhook

Бот работает в режиме **polling** (`dp.start_polling`), HTTP-эндпоинта для апдейтов Telegram нет,
поэтому `secret_token` и проверка `X-Telegram-Bot-Api-Secret-Token` сейчас не применимы (✅ N/A).

📝 TODO при переходе на webhook: `setWebhook(..., secret_token=<random>)` и отклонять запросы
без совпадающего заголовка `X-Telegram-Bot-Api-Secret-Token` (constant-time).

## 5. Внутренний API бота

| Проверка | Статус | Подтверждение |
|---|---|---|
| Bearer-токен на каждом запросе | ✅ | `verify_backend_token` (router-level dependency): пустой `BOT_BACKEND_TOKEN` → всегда 401; сравнение `hmac.compare_digest`; healthz — без авторизации |
| Наружу не публикуется | ✅ | В compose у `bot` только `expose: 8081`; nginx проксирует на `web` и `dispatcher`, `location /` не ведёт на bot; отдельного публичного URL у внутреннего API нет |
| Новые эндпоинты этапа 4 не расширяют атакуемую поверхность | ✅ | `GET /internal/orders/pending` — параметры ограничены (`min_age_minutes` 0..1440, `limit` 1..200); `POST /internal/alerts` — `text` 1..2000 символов, отправляется только в `ADMIN_IDS`, возвращает число доставленных |

## 6. Rate limiting

| Где | Статус | Реализация |
|---|---|---|
| Вебхук RollyPay | ✅ | `webhook_limiter` (Redis `ratelimit:webhook:{ip}`, INCR + EXPIRE 60): 60 запросов/мин на IP (`WEBHOOK_RATE_LIMIT_PER_MINUTE`), проверяется до чтения/проверки подписи; превышение → `429` |
| Создание заказов на сайте | ✅ | `order_limiter` (Redis `ratelimit:order:{telegram_id}`, INCR + EXPIRE 600): 10 попыток за 10 минут на пользователя (`ORDER_RATE_LIMIT_PER_10MIN`), `429` |
| ИИ-чат бота | ✅ | Антифлуд 10 сообщений/мин на пользователя (Redis `flood:{telegram_id}`, `INCR` + `EXPIRE 60`; fallback в память) |
| Уведомления о 503 | ✅ | Дедупликация 10 минут (Redis `SET NX EX 600`; fallback в память) |
| Админ-команды | ✅ | Только `ADMIN_IDS`; не-админам — «Недостаточно прав», отказ логируется |

✅ Лимитеры сайта перенесены в Redis (`web/services/rate_limit.py`, ключи `ratelimit:{scope}:{key}`,
INCR + EXPIRE окна): лимиты общие для инстансов и переживают рестарт; ключи с TTL, не копятся
(тесты `test_rate_limit_redis.py`: лимит, TTL/истечение, «рестарт», fallback).
⚠️ При недоступном Redis лимитер переключается в память процесса (лог `redis_unavailable=True`);
это принятый риск MVP. За обратным прокси IP клиента берётся из `request.client` (uvicorn за nginx
должен получать реальный IP: настроить `--proxy-headers`/`forwarded-allow-ips` при деплое).

## 7. Валидация входных данных

| Данные | Статус | Проверка |
|---|---|---|
| `telegram_id` на сайте | ✅ | только из подписанной сессии (после проверки `hash`); в вебхуке — `int` из `metadata` и сверка с владельцем заказа в боте (409 → 403) |
| `package_id` | ✅ | только из серверного каталога `PACKAGES_BY_ID` (`p100/p300/p500/p1000`), иное → 400; сумма и кредиты считаются ботом, не браузером |
| `order_id` | ✅ | строка из БД бота; в URL экранируется (`quote`), в вебхуке — сверка с существующим заказом; неизвестный → 403 |
| Суммы | ✅ | `Decimal`; `paid_amount_rub` в боте — `Decimal` + `is_finite()`; сравнение с суммой заказа (409 → 403); отрицательные/нулевые не проходят |
| Вебхук: JSON, event, timestamp | ✅ | только dict; событие из белого списка (`payment.paid`); `X-Timestamp` — целое; `X-Signature` — hex (regex-семантика `compare_digest`, не-ASCII → отказ) |
| Параметры внутреннего API | ✅ | FastAPI/Pydantic (`Query` c `ge`/`le`, длина `text`), `min_age_minutes`/`limit` ограничены |
| Админ-аргументы | ✅ | `int`/`Decimal`/план из `PAID_PLANS`/дни 1..3650; ошибки → сообщение, не исключение |

## 8. Логирование

| Проверка | Статус | Подтверждение |
|---|---|---|
| Не логируются секреты, токены, пароли | ✅ | Логируются только статусы/ID; httpx-исключения не содержат API-ключ (ключ в заголовке, не в URL) |
| Не логируется содержимое сообщений пользователей | ✅ | Чат пишет `telegram_id`, модель, токены, стоимость, `request_id`; текст сообщений — нет (тест `test_chat_logs_request_id_without_message_text`) |
| `hash`/`signature` не логируются целиком | ✅ | `verify_signature`/callback пишут только «неверная подпись» и длину тела; `hash` Login Widget не логируется |
| Платежи: структурные логи с `telegram_id`, `plan`, `telegram_payment_charge_id` | ✅ | `subscription_service.apply_stars_payment` (`stars payment applied/duplicate`); RollyPay: `order_id`, `telegram_id`, `amount`, `already_paid` |
| Админ-операции и отказы | ✅ | `admin action: admin_id=… action=… args=… at=…`, `admin action denied` |
| 503-события с `request_id` | ✅ | `utils/errors.py::log_overload` (`telegram_id`, `request_id`, `status_code`, время UTC) |

## 9. Зависимости

`pip-audit` (29.12.2026) по окружениям `wimia-bot` и `wimia-web` (dev-зависимости включены):

- уязвимых прикладных зависимостей (aiogram, fastapi, sqlalchemy, httpx, starlette, jinja2, redis,
  pydantic и т.д.) **не найдено**;
- найдено 12 advisories в `pip 24.0` (PYSEC-2026-1795, -1796, -2875, -2876, -196, -3721) — это
  инструмент установки внутри виртуальных окружений, а не рантайм-зависимость приложения.
  Исправлено в Docker-сборках: `pip install --upgrade pip` перед установкой зависимостей
  (`wimia-bot/docker/Dockerfile`, `wimia-web/docker/Dockerfile`).

📝 TODO: добавить `pip-audit` в CI (GitHub Actions) для `pyproject.toml` бота и сайта; включать
Dependabot (по §15.3 PROJECT.md).

## 10. Docker и сеть

| Проверка | Статус | Подтверждение |
|---|---|---|
| Контейнеры не от root (где возможно) | ✅/⚠️ | `wimia-bot` и `wimia-web`: `USER app` (uid 10001, `useradd --create-home`), файлы `/app` принадлежат `app`; официальные образы postgres/redis/nginx уже используют непривилегированных пользователей для рабочих процессов. `wimia-dispatcher` (Dockerfile этапа 1) пока без `USER` — TODO вне объёма этапа 4 |
| Порты Postgres/Redis не опубликованы | ✅ | В `wimia-infra/docker-compose.yml` порты публикует только `nginx` (`80:80`); у postgres/redis/`bot`/`web`/`dispatcher` — `expose` или отсутствие портов |
| Внутренний API бота недоступен из интернета | ✅ | Только `expose: 8081` в сети `wimia`; nginx на него не проксирует |
| `docker compose up` проверен | ⚠️ | Docker в окружении аудита отсутствует — запуск не проверялся; YAML валиден, `/healthz` бота проверен через TestClient, миграции — офлайн-SQL для PostgreSQL |

## 11. Прочее (вне чек-листа, но важно для денег)

- **Динамические цены моделей (этап 4.5):** `GET /api/v1/models` AllTokens (суффиксы базы не
  дублируются) → кэш Redis `alltokens:models` (TTL 1 час) → память процесса → аварийный набор
  `FALLBACK_MODEL_PRICES` (только при недоступности API и кэша; лог `models_fetch_failed=True`
  и алерт). Эвристика единиц удалена: `ALLTOKENS_PRICE_UNIT` (`per_1m`/`per_token`) и
  `ALLTOKENS_PRICE_CURRENCY` (`RUB`/`USD`, курс `USD_RUB_RATE`) задаются явно; при USD — лог
  `price_currency_converted`, при `per_token` — `price_unit_converted`. Если API вернул иные
  unit/currency — лог `unexpected_price_format` + алерт, модели исключаются; USD без курса —
  ошибка и fallback. Изменение цены → `price_changed` + алерт; исчезнувшая модель →
  `available=False`. Остаточный риск: фактическая валюта ответа AllTokens не подтверждена
  документацией — проверить первым живым ответом (при отличии от настроек сработает
  `unexpected_price_format`); `FALLBACK_MODEL_PRICES` обновлять вручную/скриптом (TODO).
- **Сверка RollyPay:** фоновая задача сайта (`reconcile_loop`, интервал
  `ROLLYPAY_RECONCILE_INTERVAL_SECONDS`, по умолчанию 300 с) запрашивает pending-заказы старше
  `RECONCILE_MIN_AGE_MINUTES` через внутренний API, сверяет статус и сумму в RollyPay и
  подтверждает заказ идемпотентно; несовпадение суммы → `SECURITY ALERT reconcile` + алерт.
- **Возвраты Stars** (`refundStarPayment`) не реализованы (этап 3, TODO).
- **Цены Stars** (`STARS_PRICE_*`) предварительные — уточнить курс до продакшена.

## Итог

Критические пункты чек-листа закрыты: raw-body подпись вебхука с timestamp и constant-time
сравнением, сверка суммы/`order_id`/владельца с БД, идемпотентность, проверка Login `hash` и
`auth_date`, Bearer на внутреннем API, rate limiting, валидация, отсутствие секретов в коде.
Принятые для MVP ограничения: in-memory лимитеры сайта на процесс, cookie-сессии без
серверного отзыва, polling вместо webhook (N/A), `X-Nonce` без серверного реестра,
непроверенный `docker compose up`, контракт RollyPay по документации задания.

## 12. Обновление этапа 4.5 (закрытые замечания)

- **Эвристика единиц цен удалена**, единицы и валюта заданы явно (`ALLTOKENS_PRICE_UNIT`,
  `ALLTOKENS_PRICE_CURRENCY`, `USD_RUB_RATE`); конвертация USD→RUB и `per_token`→`per_1m`
  логируется (`price_currency_converted`, `price_unit_converted`); несовпадение с ответом API —
  `unexpected_price_format` + алерт.
- **Эндпоинт каталога** — всегда `GET /api/v1/models` (суффиксы `/api/v1`, `/v1`, `/api` у базы
  снимаются), тесты на все варианты базы.
- **Rate limiting сайта** — в Redis (`ratelimit:{scope}:{key}`), fallback в память; закрыто.
- **Серверный отзыв сессий** — `session:{id}` в Redis, логаут удаляет, проверка на каждом
  запросе; закрыто.
- **Реестр `X-Nonce`** — `rollpay:nonce:{nonce}` в Redis (TTL 600), повтор не отправляется
  (`nonce_reuse`); закрыто.
- **Возвраты Stars/RollyPay** — остаются принятым риском MVP (TODO, зафиксировано здесь и в
  `DECISIONS.md`, решение 36); реализовать до продакшена или явно принять.
- `docker compose up` по-прежнему не проверялся (Docker в окружении отсутствует).

## 13. MGRAM и наблюдаемость (этап 5)

| Проверка | Статус | Подтверждение |
|---|---|---|
| Реклама с маркировкой (РФ): `erid` + рекламодатель в тексте | ✅ | `wimia-bot/src/bot/services/mgram.py`: `Ad.is_labeled`, `format_ad_text` («Реклама. erid: …. Рекламодатель.»); без `erid`/рекламодателя — `mgram_unlabeled_skipped`, объявление не отправляется |
| `MGRAM_ENABLED=false` по умолчанию | ✅ | `config.py`; при выключенном флаге `maybe_send_ad` выходит до счётчика и HTTP-запросов |
| Реклама не показывается при ошибке/503, FSM оплаты, approval, антифлуде | ✅ | `handlers/chat.py`: ранние `return` при антифлуде/ошибках; `in_payment_fsm` по `FSMContext`; `approval_pending` — фактическое наличие активного запроса (`approvals.has_pending_for_telegram`); тесты `test_chat_no_ad_on_503`, `test_chat_no_ad_in_payment_fsm`, `test_chat_no_ad_after_flood`, `test_no_ad_for_active_subscriber`, `test_no_ad_in_payment_fsm_or_approval` |
| Тихий пропуск при недоступности MGRAM | ✅ | `MgramClient.fetch_ad` при таймауте/5xx/401/пустом ответе возвращает `None` (без исключений), лог `mgram_unavailable` с причиной и `telegram_id`; пользователю ничего не отправляется (тесты `test_fetch_ad_*`, `test_unavailable_ad_is_silent_and_counted`) |
| Приватность: в MGRAM уходит только `telegram_id` | ✅ | Запрос `GET /ads?telegram_id=…`; содержимое сообщений и контекст не передаются и не логируются; логи MGRAM — `mgram_ad_shown` (`telegram_id`, `ad_id`), `mgram_unavailable`, `mgram_impression_reported` |
| Алерты админам с дедупликацией по типу (`alert:dedup:{type}`, 10 мин) | ✅ | `utils/alerts.py::notify_admins`, `AlertDeduplicator` (Redis `SET NX EX`, fallback в память); типы `overload_503`, `prices`, `mgram_unavailable` (только при сбое дольше 5 мин), `low_balance`; подавленные — лог `alert_suppressed`. Тесты `tests/test_observability.py` |
| Алерты `nonce_reuse` доходят до админа | ✅ | Сайт: `routes/buy.py` и `services/reconcile.py` при `nonce_reuse` вызывают `backend.send_alert` → `POST /internal/alerts`; тесты `test_buy_nonce_reuse_sends_alert_to_admins`, `test_nonce_reuse_alerts_admins` |
| Секреты/`hash`/`signature` не логируются | ✅ | Новые логи содержат только ID/типы/статусы; JSON-форматтер (`LOG_JSON=true`) выводит `timestamp`, `level`, `event`, `telegram_id`, `request_id`, `message` |

Принятые риски / TODO:
- **Контракт MGRAM API не подтверждён** (`GET /ads`, `POST /impressions`, Bearer) — сверить с
  документацией до включения `MGRAM_ENABLED=true`; реклама без `erid` не показывается.
- **Возвраты Stars/RollyPay** — остаются TODO (см. раздел 12).
- **Низкий баланс AllTokens**: проверка работает только если `get_balance()` вернул число; пока
  эндпоинт не подтверждён — лог `balance_check_unavailable=True` и алерта нет.
- **`approval_pending`** — на этапе 6 передавать фактическое наличие approval-запроса.

## 14. Агент v1 (этап 6): песочница, approval, файлы, квоты

| Проверка | Статус | Подтверждение |
|---|---|---|
| Запуск кода — только в Docker-песочнице, без сети и доступа к хосту | ✅ (мок-тесты; реальный Docker не проверялся; с этапа 6.5 — см. раздел 15) | С этапа 6.5 запуск вынесен в `wimia-sandbox` (`services/docker_runner.py::build_docker_command`): `--network none`, `--read-only`, tmpfs `/tmp` (`noexec,nosuid`), `--user 1000:1000`, `--cap-drop ALL`, `--security-opt no-new-privileges`, лимиты `--memory`/`--cpus`/`--pids-limit`, код через stdin (`python -I -`), хост-директории не монтируются, таймаут 30 с → kill процесса, вывод ≤ 10 000 символов. Нет Docker → `ok=false, error=docker_unavailable` (код на хосте не выполняется). В боте — только HTTP-клиент `HttpSandboxRunner` |
| Никаких shell-команд | ✅ | Инструмент только `run_python` (Python-код в контейнере); shell-инструмента нет |
| Approval для `run_python` и `write_file` | ✅ | `services/approvals.py`, `handlers/agent.py`: `pending_actions` (TTL 300 с), кнопки «✅ Approve»/«❌ Reject», решение одноразово и только владельцем (`decide_pending_action`), истёкший запрос → `expired`/отказ, при отсутствии requester или ошибке запроса — отказ (fail-closed). Тесты `tests/test_agent_approvals.py` |
| MGRAM не показывается при активном approval | ✅ | `handlers/chat.py` передаёт реальный `approval_pending` (`approvals.has_pending_for_telegram`); тест `test_mgram_not_shown_when_approval_pending` |
| Файлы только в `AGENT_FILES_DIR/{telegram_id}/` | ✅ | `agent/files.py`: отклоняются абсолютные пути, `~`, `..`, симлинки наружу (`resolve()` + `is_relative_to()`); лимит 100 КБ; запись только после approval; тесты `tests/test_agent_tools.py` (включая симлинк-побег) |
| Квоты по тарифам и лимиты цикла | ✅ | `services/agent_service.py`: 5/20/100/300 поисков, 0(+1 демо)/10/50/150 запусков в день (Москва), счёт по `agent_actions` (approved/completed/failed), проверка до approval; `AgentLoop` — 12 шагов / 240 с, `supports_tools`, отмена `agent:cancel:{telegram_id}` |
| Логи без содержимого кода/файлов/результатов поиска/запроса | ✅ | Логи: типы инструментов, статусы, токены, длительность; `web_search_failed` — только backend/reason; `run_python_*` — exit_code/duration_ms |
| Стоимость каждого шага | ✅ | Usage каждого вызова модели пишется в `usage` и списывается как обычный чат; стоимость шага — в `agent_actions.cost_tokens`; при исчерпании лимита цикл прерывается |

Принятые риски / TODO:
- **Docker-песочница проверена только моками** (Docker в окружении отсутствует) — перед продом
  прогнать реальный `run_python` в контейнере и убедиться в флагах (`--network none`, лимиты).
  С этапа 6.5 запуск вынесен в `wimia-sandbox` (см. раздел 15).
- **`ApprovalBroker` — in-memory** (asyncio.Future): при нескольких инстансах бота решение,
  пришедшее на другой инстанс, не разбудит ожидающий цикл (статус в БД при этом фиксируется);
  TODO — Redis pub/sub. Кнопка «⏹ Отменить» использует Redis-флаг (fallback в память).
- HTTP-контракты адаптеров поиска (Tavily/Serper/DuckDuckGo/SearXNG) — по публичным API; при
  изменении провайдером формата ответа бэкенд вернёт пустой список и лог `web_search_failed`.
- `approval_pending` для MGRAM берётся из `pending_actions`; если пользователь оставил запрос
  висеть до TTL, реклама не показывается до истечения срока.

## 15. Sandbox-сервис `wimia-sandbox` (этап 6.5)

Цель: закрыть функциональный разрыв этапа 6 — в Docker-развёртывании `run_python` возвращал
`docker_unavailable`, потому что у контейнера `bot` не было доступа к Docker-хоста.

| Проверка | Статус | Подтверждение |
|---|---|---|
| Sandbox-сервис не доступен извне | ✅ (статически; `docker compose up` не проверялся) | `wimia-infra/docker-compose.yml`: у `sandbox` только `expose: "8090"`, нет `ports`; сеть `wimia` внутренняя; nginx не содержит upstream `sandbox`; в `nginx.conf` добавлен комментарий, что `sandbox:8090` не проксируется. `GET /healthz` отдаёт только `{status, docker_available}`, документация OpenAPI отключена (`docs_url=None`, `redoc_url=None`, `openapi_url=None`) |
| `docker.sock` только у sandbox, у бота доступа к Docker нет | ✅ | `docker-compose.yml`: том `/var/run/docker.sock:/var/run/docker.sock` есть только у сервиса `sandbox`; у `bot` тома — только `agentfiles`; в `wimia-bot/docker/Dockerfile` нет docker CLI. `wimia-bot` вызывает `POST {SANDBOX_URL}/run` по HTTP (`agent/sandbox.py::HttpSandboxRunner`) |
| Аутентификация: Bearer `SANDBOX_API_TOKEN` на каждом `POST /run` | ✅ | `wimia-sandbox/src/sandbox/api/routes.py::verify_token`: без заголовка / не `Bearer` / пустой / неверный токен → `401` (`WWW-Authenticate: Bearer`); сравнение `hmac.compare_digest`; пустой `SANDBOX_API_TOKEN` → сервис не стартует (`sandbox.main.run` → `SystemExit(1)`), а `verify_token` всегда отвечает 401. Тесты `test_run_requires_bearer_token`, `test_service_refuses_to_start_without_token`. В compose токен обязателен через `${SANDBOX_API_TOKEN:?…}` и у `bot`, и у `sandbox` |
| Rate limiting | ✅ | `services/rate_limit.py::SandboxLimiter` + `api/routes.py`: 60 запусков/мин (скользящее окно, `SANDBOX_RATE_LIMIT_PER_MINUTE`) → `429` с `Retry-After` и `detail=rate_limit_exceeded`; 10 одновременных контейнеров (`SANDBOX_MAX_CONCURRENT`) → `429` + `Retry-After: 1` и `detail=too_many_concurrent_runs`; слот освобождается в `finally`. Тесты `test_rate_limit_returns_429_with_retry_after`, `test_concurrency_limit_returns_429` |
| Изоляция контейнера с кодом пользователя | ✅ (мок-тесты; реальный Docker не проверялся) | `services/docker_runner.py::build_docker_command`: `--rm --interactive --network none --read-only --tmpfs /tmp:rw,noexec,nosuid,size=64m --user 1000:1000 --cap-drop ALL --security-opt no-new-privileges --memory 256m --cpus 0.5 --pids-limit 64`, код через stdin (`python -I -`), хост-директории не монтируются. Тест `test_build_docker_command_security_flags` проверяет каждый флаг и отсутствие `-v/--volume/--mount` |
| Таймаут, память, лимит вывода | ✅ (мок-тесты) | `DockerRunner.run`: `asyncio.wait_for(..., timeout)` → `docker rm -f <name>` (контейнер с уникальным `--name`) + kill процесса CLI + `ok=false, error=timeout, timed_out=true`; `exit_code=137` без таймаута → `ok=false, error=memory_limit`; `exit_code=125` (демон/запуск Docker) и `FileNotFoundError`/`OSError` → `docker_unavailable`; вывод обрезается до `max_output_chars` + `truncated=true`; ненулевой `exit_code` кода пользователя → `ok=true`, ошибка в `stderr`/`exit_code`. Тесты `test_docker_runner.py` |
| Fail-closed при недоступном Docker | ✅ | Нет `docker`/`OSError` → `docker_unavailable`; демон недоступен (`exit 125`) → `docker_unavailable`; `run()` никогда не запускает Python на хосте. `/healthz` возвращает `docker_available: false`; `docker_available()` через `docker version --format '{{.Server.Version}}'` с таймаутом 3 с. Тесты `test_run_docker_unavailable_fail_closed`, `test_run_docker_daemon_down_exit_125_is_unavailable`, `test_docker_available_checks` |
| Логирование без содержимого кода и секретов | ✅ | Sandbox: `sandbox_run_started`, `sandbox_run_finished` (`exit_code`, `duration_ms`, `error`) — без кода/вывода; `sandbox_rate_limited`/`sandbox_concurrency_limited` — без токена. Бот: `run_python_finished` (`exit_code`, `duration_ms`, `error`), `sandbox_unavailable`/`sandbox_auth_failed` — причина/статус без токена и кода. Тесты `test_run_success_stdin_and_logs_without_code`, `test_http_runner_success_request_headers_and_result`, `test_http_runner_auth_failed_alerts_and_dedups` |
| Ошибки sandbox не роняют агентский цикл; алерты админам | ✅ | `HttpSandboxRunner.run` не бросает исключения: сеть/таймаут HTTP/5xx/битый JSON/не сконфигурирован → `ok=false, error=sandbox_unavailable`; 401/403 → `sandbox_auth_failed` + `notify_admins`; `sandbox_unavailable` → алерт только если сбой длится ≥ `SANDBOX_OUTAGE_ALERT_SECONDS` (300 с), состояние `sandbox:down_since` (Redis, fallback в память), успех сбрасывает; дедупликация `alert:dedup:{type}`. Тесты `tests/test_sandbox_client.py` (включая алерты, дедупликацию, `run_python` в `AgentLoop`) |
| MGRAM не показывается при активном approval | ✅ | `handlers/chat.py` → `approvals.has_pending_for_telegram` → реальный `approval_pending` в `MgramService.maybe_send_ad`; тест `test_mgram_not_shown_when_approval_pending` |
| Бот не имеет зависимости от Docker | ✅ | `wimia-bot/docker/Dockerfile` не устанавливает docker CLI и не монтирует `docker.sock`; `agent/sandbox.py` содержит только `HttpSandboxRunner` и `SandboxOutageState`; `run_python` использует его через `build_tool_registry` |

Принятые риски / TODO:
- **Принятый риск MVP: контейнер `sandbox` имеет доступ к `/var/run/docker.sock` — это
  root-эквивалент на Docker-хосте.** На одном VPS оставляем как есть с компенсационными мерами.
  Компенсационные меры: только внутренняя сеть, нет публикации портов, Bearer-токен на `POST /run`
  (constant-time), rate limiting, минимальный образ, код пользователя запускается в отдельном
  контейнере с `--network none` и сброшенными capabilities. Компрометация контейнера `sandbox` или
  утечка `SANDBOX_API_TOKEN` = компрометация Docker-хоста. **План до продакшена:** вынести `sandbox`
  вместе с его Docker-демоном на отдельный хост/VM («зона риска» отдельно от бота, БД, Redis и сайта);
  альтернативы — rootless Docker или gVisor/Kata Containers. До выноса: не публиковать порт sandbox,
  хранить токен только в `.env` с `chmod 600`, ротировать при подозрении на утечку (алерт
  `sandbox_auth_failed` — сигнал о расхождении токенов). Зафиксировано в `DECISIONS.md`, решение 58.
- **Версии Python разделены осознанно:** сервис `wimia-sandbox` — `python:3.12-slim-bookworm`,
  пользовательский код — `SANDBOX_DOCKER_IMAGE` (по умолчанию `python:3.11-slim`). Это разные образы и
  процессы; дефолт 3.11 задан ТЗ этапа 6.5 и меняется одной переменной (решение 57).
- **Rate limiter sandbox — in-memory на процесс.** При горизонтальном масштабировании sandbox
  лимиты не общие; TODO — Redis-счётчик. Для MVP один инстанс.
- **Реальный Docker не проверялся в окружении агента** (Docker отсутствует). Моки покрывают флаги
  изоляции, stdin, таймаут, OOM/137, `exit 125`, обрезку вывода, `/healthz`, 401/429; на машине с
  Docker тесты `test_docker_runner.py::test_real_docker_sandbox_happy_path_and_isolation` выполняются
  автоматически (иначе `skipped`).
- **Образ `python:3.11-slim` должен быть доступен Docker-демону.** Песочница запускает контейнеры
  с `--network none`, но сам Docker при отсутствии образа может попытаться его скачать с хоста;
  перед продом выполнить `docker pull python:3.11-slim` (или загрузить образ в закрытый registry) и
  проверить, что пользовательский код сети не видит.
- **`ApprovalBroker` — in-memory** (как и на этапе 6): при нескольких инстансах бота решение с
  другого инстанса не разбудит ожидающий цикл; TODO Redis pub/sub.
- **MGRAM, RollyPay, остальные контуры этапов 4–5** не изменялись на этапе 6.5; их принятые риски
  остаются в разделах 12–14.
- `docker compose up` в окружении агента недоступен: проверены YAML compose, наличие/отсутствие
  томов и портов статически, юнит-тесты; реальный запуск стека — на машине с Docker.

**Блокирующий гейт до этапа 7** (зафиксирован в `DECISIONS.md`, решение 59): этап 7 (диспетчер +
CLI-коннектор) не начинается, пока на машине с Docker не выполнен `docker compose up -d --build` по
чек-листу (все сервисы healthy, `/healthz`, `/start`, `/balance`, `/model`, Stars, RollyPay и повтор
вебхука `200 already_paid`, `/agent` с поиском, `run_python` через sandbox, `write_file`, отменой и
квотами, сбои sandbox `sandbox_unavailable`/`sandbox_auth_failed` с алертами, MGRAM, ежедневная
сводка, `/logout`), не выполнен `docker pull python:3.11-slim`, не пройден реальный интеграционный
тест `test_real_docker_sandbox_happy_path_and_isolation` и не сделаны коммиты/пуш изменений.
