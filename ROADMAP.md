# Backend Roadmap (Auth-first, Microservices)

## Эпик A — Базовый репозиторий и локальный подъём

### A1. Создать структуру репозитория (monorepo)

- infra/compose/
- services/gateway/
- services/catalog/
- services/review/
- libs/common/ # позже, можно пустой

**Acceptance:**
- Репозиторий собирается
- Есть README с командами запуска

---

### A2. Поднять базовый docker-compose “пустой”

- Создать `infra/compose/docker-compose.yml`
  - Пока без сервисов
  - Только сеть + заглушки
- Добавить `.env` (порты, пароли)
- Добавить `.env.example`

**Acceptance:**
- `docker compose up -d` поднимает инфраструктуру без ошибок

---

## Эпик B — Auth каркас (первым делом)

### B1. Добавить Keycloak в docker-compose

- Контейнер Keycloak
- Внешний порт (например `8081:8080`)
- Volume для данных **или** dev-mode без сохранения
- Healthcheck

**Acceptance:**
- Keycloak доступен на http://localhost:8081

---

### B2. Создать и зафиксировать Realm-конфиг

- Realm: `anki`
- Роли:
  - `USER`
  - `ADMIN`
- Тестовый пользователь: `test1`
- Настроить token claims (роли в JWT)
- Экспортировать realm в  
  `infra/compose/keycloak/realm-export.json`

**Acceptance:**
- Realm воспроизводимо поднимается после пересоздания контейнера

---

### B3. Создать клиентов (clients)

- `anki-web` (public) — будущий фронт
- `anki-dev-cli` (public или confidential) — для тестов
- Настроить redirect URI / origins для локалки

**Acceptance:**
- Можно получить JWT для `test1`
- В токене видны роли

---

### B4. Auth contract для микросервисов

Документировать в `docs/security.md`:

- issuer URI (Keycloak realm)
- где лежат роли в токене  
  (например `realm_access.roles`)
- правила авторизации:
  - любой endpoint кроме health → требует `USER`
- единый формат `X-Request-Id`
- политика CORS (через gateway)

**Acceptance:**
- Документ есть
- Все сервисы подключаются одинаково

---

## Эпик C — API Gateway

### C1. Создать gateway сервис

- Spring Boot 3.x
- Java 21
- Spring Cloud Gateway
- Зависимости:
  - gateway
  - security
  - oauth2-resource-server
  - actuator

**Acceptance:**
- Gateway поднимается локально (без compose)

---

### C2. Подключить gateway к Keycloak

- Настроить `issuer-uri`
- Включить JWT validation
- Разрешить без токена:
  - `/actuator/health`
  - `/actuator/info` (опционально)

**Acceptance:**
- Любой защищённый endpoint без токена → `401`

---

### C3. Настроить маршруты

- `/api/catalog/**` → `http://catalog:8080`
- `/api/review/**` → `http://review:8080`

**Acceptance:**
- Маршрутизация работает (даже если сервис отвечает 404)

---

### C4. Cross-cutting фильтры

- Генерация / прокидывание `X-Request-Id`
- Логирование request/response metadata (без body)
- Rate limit stub (флагом)

**Acceptance:**
- В логах один и тот же request-id на всём пути

---

## Эпик D — Эталонный шаблон микросервиса

### D1. Общий baseline

- Actuator + `/actuator/prometheus`
- Единый формат ошибок
- Flyway
- Healthcheck
- Стандартные:
  - `server.port`
  - `spring.application.name`

**Acceptance:**
- Новый сервис создаётся копированием шаблона

---

### D2. Сборка и запуск

- Gradle multi-module **или** отдельные сборки (зафиксировать)
- BOM / version catalog

**Acceptance:**
- `./gradlew build` собирает всё

---

## Эпик E — Инфраструктура данных

### E1. PostgreSQL

- Один контейнер Postgres
- Отдельные базы или схемы:
  - catalog
  - review
- Init scripts (БД + пользователи)

**Acceptance:**
- Flyway применяет миграции

---

### E2. Redis

- Redis контейнер
- Конфиг + healthcheck

**Acceptance:**
- Redis доступен сервисам

---

## Эпик F — Catalog Service

### F1. Создать catalog-service

- Зависимости:
  - web
  - security
  - oauth2-resource-server
  - data-jpa
  - flyway
  - actuator
- Подключение к своей БД

**Acceptance:**
- Сервис поднимается в compose

---

### F2. Ping endpoint

- `GET /api/catalog/v1/ping`
- Требует роль `USER`
- Ответ:
  - status
  - service
  - time

**Acceptance:**
- Без токена → `401`
- С токеном → `200` через gateway

---

### F3. Минимальный домен колод

Таблица `deck_template`:
- id
- title
- description
- visibility
- authorId
- createdAt

CRUD:
- `POST /decks`
- `GET /decks/{id}`

**Acceptance:**
- Можно создать и прочитать колоду через gateway

---

## Эпик G — Review Service

### G1. Создать review-service

- По шаблону
- Своя БД
- Auth включён

**Acceptance:**
- Сервис поднимается и защищён

---

### G2. Ping endpoint

- `GET /api/review/v1/ping`

**Acceptance:**
- Аналогично Catalog

---

### G3. User Deck

Таблица `user_deck`:
- id
- userId
- sourceDeckId
- createdAt

Endpoints:
- `POST /me/decks`
- `GET /me/decks`

**Acceptance:**
- User deck привязан к catalog deck

---

## Эпик H — Наблюдаемость

### H1. Prometheus + Grafana

- Scrape:
  - gateway
  - catalog
  - review
- Endpoint `/actuator/prometheus`
- Минимальный dashboard

**Acceptance:**
- Видны RPS / latency / error rate

---

### H2. Tracing (OTel)

- Tempo или Jaeger
- OTel в gateway и сервисах
- traceId в логах

**Acceptance:**
- Один запрос = один trace с несколькими спанами

---

## Эпик I — CI

### I1. CI pipeline

- Build
- Unit tests
- Docker images

**Acceptance:**
- Зелёный pipeline
- Воспроизводимые образы

---

### I2. Quality gates

- Spotless
- Checkstyle / PMD (минимум)

**Acceptance:**
- Стиль кода стабилен

---

## Эпик J — Дальнейшее развитие

### J1. Library Service
- Добавление публичной колоды
- Статусы импорта

### J2. Асинхронщина
- Kafka / RabbitMQ
- Outbox
- Идемпотентность

### J3. Scheduling
- SM-2 или модификация
- `review_log`
- `user_card_state`
- Queue + answer API

---

## Definition of Done (Auth-first каркас)

- Keycloak поднимается из repo-конфига
- Есть тестовый пользователь и роли
- Gateway валидирует JWT
- Catalog и Review защищены
- Всё запускается одной командой (`docker compose`)
- Проверяется `curl`-ом
