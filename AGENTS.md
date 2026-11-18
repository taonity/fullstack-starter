# AGENTS.md

## Decision history and documentation

- Read the titles/indexes in [upstream history](docs/DECISION_HISTORY_UPSTREAM.md) and [local history](docs/DECISION_HISTORY_LOCAL.md), then read records relevant to the task. Upstream history explains the starter's foundational choices; local history explains this application's business requirements and related product/technical decisions.
- Record only durable, consequential decisions whose rationale future developers cannot safely recover from the code or existing guides. Consider whether a record belongs in every fork. Routine UI adjustments, one-off preferences, session progress, test logs, and implementation summaries belong in issues/PRs, not these histories. Empty histories are valid.
- Maintain upstream records in the starter's source repository. In a fork, treat that file as an imported snapshot; put business decisions and deliberate local deviations in the local file. Commit local history with the fork so its team can use it; it is not machine-local memory. Initialize it once and exclude it from recurring upstream documentation imports.
- Import upstream history only as part of an authorized source update. Record the source repository, path, immutable commit, and import date as described in that file. Compare changed upstream decisions with accepted local decisions; preserve local records and flag conflicts. An upstream import does not automatically revoke a local decision or authorize unrelated code changes. No background synchronization is implied by these files.
- Give records stable IDs (`UP-0001` or `LOCAL-0001`), status, date, scope, evidence, context, decision, and consequences. Link available issues, PRs, commits, or short scoped user quotations. Use only accessible evidence; distinguish explicit developer intent from agent interpretation and never imply knowledge of other chats.
- Use `Accepted` for explicit developer decisions or reviewed agreements, `Proposed` for unconfirmed interpretations/experiments, `Rejected` for declined proposals, and `Superseded` for replaced decisions. Implementation, tests, silence, or permission to try an idea does not establish acceptance. Recording an already authorized decision adds no approval gate.
- Preserve accepted/rejected rationale. Append a new record for a substantive change, link replacements in both directions, and update the earlier status in the same owned history. Record a fork's exception as a local deviation referencing the upstream ID and source commit; do not mark the source's decision superseded merely because a fork differs. Correct factual mistakes with dated notes and keep indexes accurate.
- Apply decisions within their stated scope and the applicable instruction hierarchy. Accepted local exceptions describe the fork's intended behavior; reconcile discrepancies with current guides/code during relevant work. Follow current explicit user directions and ask only about consequential unresolved ambiguity. Keep existing guides stable but accurate when authorized changes affect them; history does not replace current instructions, API references, or runbooks. Include relevant documentation changes in the normal diff/review and handoff.

## Architecture

Multi-project Gradle monorepo (Spring Boot 4 / Kotlin backend + Next.js TypeScript frontend).

- **`backend/`** — Main backend. Kotlin, Spring Boot 4, JPA/Hibernate, Spring Security OAuth2 (Google login). Package-per-feature layout under `org.taonity.fullstackstarter`: `common/`, `config/`, `console/`, `security/`, `user/`, and supporting infrastructure packages.
- **`google-stubs/`** — WireMock stubs for Google OAuth2 (resources under `src/main/resources/wiremock/google/`). Used by the `stub-google` profile for local development without real Google credentials.
- **`frontend/`** — Next.js app (`src/app/` App Router). All backend calls go through Next.js API routes (`src/app/api/`) which proxy to the backend via `src/lib/backend.ts` using `fetchFromBackend()`.
- **`templates/docker/`** — Docker Compose templates with Flyway migrations in `flyway/sql/tables/`.

### Key data flow

1. User logs in via Google OAuth2 → `security/service/OAuth2UserPersistenceService` persists/updates user.
2. Frontend calls `/api/console/access/me` → Next.js route → backend `/console/access/me` → returns the current user's console access info.
3. All API calls are proxied through Next.js API routes (never call backend directly from client).

## Build & Run

Run each command from the repository root.

Full build:

```bash
./gradlew clean build
```

Run backend locally:

```bash
./gradlew :backend:bootRun --args='--spring.profiles.active=h2,stub-google,local'
```

Run frontend:

```bash
npm ci --prefix frontend; npm run dev --prefix frontend
```

Backend runs on port **8080**, frontend on **3000**.

### Profile system (one per resource group)

| Resource | Local/stub       | Production    |
|----------|------------------|---------------|
| DB       | `h2`             | `postgres`    |
| OAuth2   | `stub-google`    | `prod-google` |
| Logging  | `plain-log`      | *(default)*   |
| General  | `local`          | *(none)*      |

Local set: `h2,stub-google,local` (`local` auto-includes `plain-log`). Add `demo-data` for local feature fixtures. Production set: `postgres,prod-google`. Never activate `demo-data` in production. Stubs use WireMock (classpath mode).

## Conventions & Patterns

- **Package-per-feature**: each feature has `controller/`, `service/`, `dto/`, `entity/`, `repository/`, `exception/` sub-packages. Follow this layout when adding features.
- **Logging**: use `io.github.oshai.kotlinlogging.KotlinLogging` (`private val LOGGER = KotlinLogging.logger {}`), placed in a `companion object`.
- **Controller pattern**: `@RestController`, inject services, use `@AuthenticationPrincipal principal: GoogleUserPrincipal` for auth. `ControllerLoggingInterceptor` automatically logs every controller method invocation.
- **CSRF**: SPA pattern with `CookieCsrfTokenRepository` + `SpaCsrfTokenRequestHandler`. Frontend reads CSRF cookie and sends `X-XSRF-TOKEN` header on mutating requests.
- **Frontend API proxy**: every backend call is proxied through Next.js API routes in `src/app/api/`. Never call the backend directly from client components.
- **Data tables**: use `frontend/src/features/console/DataTab.tsx` for paginated tables. Every column must define `sortKey` and `defaultWidth`, and each table must define `columnWidthsKey` and `defaultSortKey`; resizing, overflow previews, sortable headers, column visibility, and silent refresh are mandatory shared behaviors.
- __DB migrations__: Flyway SQL scripts in `templates/docker/flyway/sql/tables/` (naming: `V100000__description.sql`). H2 profile uses Flyway with `filesystem:` locations.
- **Demo data**: when a persistent feature benefits from local examples, add an idempotent `DemoDataContributor` in that feature package under `@Profile("demo-data")`. Use deterministic markers, never overwrite existing records, and extend `DemoDataProfileTest`.

## Testing

- **MVC integration tests**: use `@SpringBootTest` + `@AutoConfigureMockMvc` + `@ActiveProfiles("h2")` with `oauth2Login()` mock.
- **Authenticated browser checks**: protected frontend functionality requires a session. If Playwright or another browser tool lands on `/login` or receives `401`, open **Developer tools** using the bottom-right bug button (or `Alt+Shift+D`), choose **Owner (test@example.com)**, wait for the redirect to `/`, and only then inspect the protected UI. Reuse that authenticated browser page for subsequent checks.
- Do not report `/login`, missing protected elements, or pre-login `401` responses as application failures until the dev Owner shortcut has been used.
- Run tests from the repository root with `./gradlew test`.

## Adding Features

See `docs/ADD_FEATURE.md` for the step-by-step guide.
