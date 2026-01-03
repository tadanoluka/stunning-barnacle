# Security Contract (Keycloak + JWT)

## 1. Identity Provider
We use Keycloak as an OIDC provider.

- Realm: `memory`
- Local Keycloak base URL: `http://localhost:8081`
- Issuer URI: `http://localhost:8081/realms/memory`

All backend services are **OAuth2 Resource Servers** validating JWT access tokens issued by this realm.

## 2. Token requirements
All protected API calls must include:

- Header: `Authorization: Bearer <access_token>`
- Token type: JWT access token (not ID token)

## 3. Roles and authorization model
Authorization is role-based at the realm level.

Realm roles:
- `USER` — normal authenticated user
- `ADMIN` — platform administration (moderation, etc.)

Roles are expected in JWT under:
- `realm_access.roles` (Keycloak default)

Service rule:
- All application endpoints require `USER` unless explicitly stated otherwise.
- Admin-only endpoints require `ADMIN`.

## 4. Public (unauthenticated) endpoints
Allowed without authentication:
- `GET /actuator/health`
- `GET /actuator/info` (optional)
- (Later) `GET /public/**` for public catalog browsing, if needed

Everything else is protected by default.

## 5. Audience / client
For local development we do not enforce a strict `aud` claim check initially.

Clients:
- `memory-web` — public client for browser app (Auth Code + PKCE)
- `memory-dev-cli` — dev-only confidential client for password grant to simplify manual testing

Note: password grant must never be used in production.

## 6. Request correlation
All incoming HTTP requests must have an `X-Request-Id` header.
- Gateway generates it if missing.
- Gateway forwards it to downstream services.
- Services must include this id in logs.

Later we may add W3C trace context (`traceparent`) via OpenTelemetry, but `X-Request-Id`
remains useful for simple correlation.

## 7. CORS policy
CORS is configured at the API Gateway only.
Backend services do not implement CORS.

Local dev allowed origins:
- `http://localhost:3000` (frontend dev server)

Allowed headers include:
- `Authorization`
- `Content-Type`
- `X-Request-Id`

## 8. URL layout
All external API is exposed via the gateway under `/api/*`.

Suggested routing:
- `/api/catalog/**` -> catalog-service
- `/api/review/**` -> review-service

Services may also expose internal endpoints not routed publicly (optional, later).

## 9. Minimal Spring configuration snippets

### 9.1 Resource Server (service-side)
Common properties:
- `spring.security.oauth2.resourceserver.jwt.issuer-uri = http://localhost:8081/realms/memory`

Authorization (conceptual):
- protect all endpoints by default
- allow only actuator health/info without token
- require `ROLE_USER` for normal endpoints

Note: Keycloak realm roles are mapped to Spring `ROLE_*` authorities.

### 9.2 Gateway
Gateway validates JWT and routes requests.
Gateway may additionally apply rate limiting and request-id filter.

### Role mapping note
Keycloak realm roles are plain strings like `USER`.
Spring Security typically expects `ROLE_USER`.

Implementation must map `USER` -> `ROLE_USER` (and `ADMIN` -> `ROLE_ADMIN`).

## 10. Error response rules (security-related)
- Missing/invalid token -> `401 Unauthorized`
- Authenticated but insufficient role -> `403 Forbidden`
No sensitive information should be leaked in error messages.
