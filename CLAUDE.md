# CLAUDE.md — payment-core-platform

## Architecture Decisions

### Deployment Topology: Modular Monolith
One deployable Spring Boot application, split into self-contained domain modules. Each module enforces its own boundaries and owns its DB schema (Flyway migrations scoped per module). Modules communicate through well-defined interfaces — not direct cross-module DB queries.

This was chosen over microservices to avoid distributed systems overhead (Sagas, DLQ, service discovery) while keeping domain boundaries clean enough to extract services later if needed.

### Internal Layer Architecture: Layered (Controller → Service → Repository)
Each module follows this internal structure:

```
<module>/
├── controller/     ← REST endpoints, request validation
├── service/        ← business logic
├── repository/     ← Spring Data JPA interfaces
├── domain/         ← JPA entities, value objects
├── dto/            ← request/response DTOs (no domain objects leak out)
└── mapper/         ← MapStruct mappers (DTO ↔ domain)
```

---

## Package Structure

```
com.example.demo/
├── core/
│   ├── domain/         ← shared value objects (Money, Currency)
│   ├── exception/      ← base exceptions
│   └── audit/          ← audit fields, AuditLog
│
├── payment/
│   ├── controller/
│   ├── service/
│   ├── repository/
│   ├── domain/
│   ├── dto/
│   └── mapper/
│
├── ledger/             ← same internal structure
├── fraud/              ← same internal structure
└── reconciliation/     ← same internal structure
```

---

## Module Responsibilities

| Module | Responsibility |
|---|---|
| `payment` | Receive payment requests, validate, enforce idempotency, orchestrate payment lifecycle |
| `ledger` | Double-entry accounting, debit/credit entries, account balance, append-only audit trail |
| `fraud` | Real-time risk scoring, rule evaluation, velocity checks, approve/reject/flag |
| `reconciliation` | Compare records across modules, detect inconsistencies, trigger reprocessing |
| `core` | Shared kernel: Money type, base exceptions, audit fields — no business logic |

---

## Cross-Module Rules

- Modules must **not** import each other's `domain`, `repository`, or `service` classes directly.
- Cross-module communication goes through **application events** (`ApplicationEventPublisher`) or **Kafka** (for async flows).
- Only `core` is a shared dependency across all modules.
- Each module owns its own DB tables. No cross-module JOINs in repositories.

---

## Tech Stack

- **Java 21** + **Spring Boot**
- **Spring Data JPA** → repositories
- **PostgreSQL** → persistence (schema-per-module via Flyway)
- **Flyway** → DB migrations, located at `resources/db/migration/<module>/`
- **Redis** → caching and idempotency key storage
- **Apache Kafka** → async event streaming between modules
- **Spring Security + OAuth2 Resource Server** → JWT authentication
- **MapStruct** → DTO ↔ domain mapping (no manual mapping code)
- **Lombok** → boilerplate reduction (`@Data`, `@Builder`, `@RequiredArgsConstructor`)
- **Testcontainers** → integration tests (PostgreSQL, Kafka, Redis)

---

## Code Conventions

- DTOs never expose domain entities directly — always map through MapStruct.
- Services depend on repositories via constructor injection (no `@Autowired` on fields).
- Domain entities are never returned from controllers — always map to response DTOs.
- Validation annotations (`@Valid`, `@NotNull`, etc.) go on DTOs, not domain entities.
- Idempotency keys are validated at the `service` layer before any DB write.
- All financial amounts use the `Money` value object from `core`, never raw `BigDecimal`.

---

## Testing Strategy

- **Unit tests:** service layer with mocked repositories.
- **Integration tests:** full Spring context with Testcontainers (PostgreSQL, Kafka, Redis).
- **No mocking of the database** in integration tests — always use Testcontainers.
- Test class naming: `<ClassName>Test` for unit, `<ClassName>IT` for integration.

## TDD Requirement

Every change or new feature **must** include tests before the task is considered done:

1. Write or update **unit tests** (`<ClassName>Test`) covering the service layer logic.
2. Write or update **integration tests** (`<ClassName>IT`) covering the full flow with real infrastructure via Testcontainers.
3. After implementation, **run the tests** with `./mvnw test` (unit) and `./mvnw verify` (integration) and confirm they pass.
4. Do **not** mark a task complete if tests are failing — fix the code or the test first.

---

## README Rules

- The `README.md` describes the **what** and **why** of the platform (purpose, domain concepts, payment flow, observability, security).
- The `CLAUDE.md` describes **how to build it** (architecture decisions, conventions, structure).
- Do not duplicate architecture details between the two files. `README.md` stays domain-focused; `CLAUDE.md` stays implementation-focused.
