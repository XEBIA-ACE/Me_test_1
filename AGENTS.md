# AGENTS.md — User Management Service

## 1. Stack

| Technology | Version | Role |
|---|---|---|
| Node.js | 18+ | Runtime environment |
| TypeScript | 5.x | Static typing, compilation |
| Express.js | 4.x | HTTP API framework, routing, middleware |
| Sequelize ORM | 6.x | Database access, migrations, model definitions |
| PostgreSQL | 15+ | Primary relational database |
| Joi | 17.x | Request and business rule validation schemas |
| bcrypt | 5.x | Password hashing and comparison |
| nodemailer | 6.x | Email dispatch for OTP delivery |
| crypto (Node built-in) | — | OTP token generation |
| uuid | 9.x | UUID generation for entity IDs |
| dotenv | 16.x | Environment variable loading |
| Winston | 3.x | Structured logging |
| Jest | 29.x | Unit and integration test runner |
| Supertest | 6.x | HTTP integration testing |
| ts-jest | 29.x | TypeScript transformer for Jest |
| ESLint + Prettier | latest | Code style enforcement |

---

## 2. Project Structure

```
user-management-service/
├── src/
│   ├── config/
│   │   ├── database.ts          # Sequelize instance, connection config
│   │   ├── environment.ts       # Typed env var loader and validator
│   │   └── logger.ts            # Winston logger instance
│   │
│   ├── models/
│   │   ├── index.ts             # Sequelize model registry and associations
│   │   ├── User.model.ts        # User entity: id, name, email, passwordHash, status, timestamps
│   │   └── OtpToken.model.ts    # OTP entity: id, userId, token, expiresAt, usedAt
│   │
│   ├── repositories/
│   │   ├── interfaces/
│   │   │   ├── IUserRepository.ts      # User persistence contract
│   │   │   └── IOtpRepository.ts       # OTP persistence contract
│   │   ├── UserRepository.ts           # Sequelize implementation of IUserRepository
│   │   └── OtpRepository.ts            # Sequelize implementation of IOtpRepository
│   │
│   ├── services/
│   │   ├── interfaces/
│   │   │   ├── IUserService.ts         # User business logic contract
│   │   │   ├── IOtpService.ts          # OTP lifecycle contract
│   │   │   └── IEmailService.ts        # Email dispatch contract
│   │   ├── UserService.ts              # Core business logic: registration, update, deletion
│   │   ├── OtpService.ts               # OTP generation, validation, expiry
│   │   └── EmailService.ts             # Nodemailer wrapper for OTP emails
│   │
│   ├── controllers/
│   │   └── UserController.ts           # Express route handlers; delegates to UserService
│   │
│   ├── routes/
│   │   ├── index.ts                    # Root router; mounts all sub-routers
│   │   └── user.routes.ts              # /users endpoint definitions
│   │
│   ├── middleware/
│   │   ├── errorHandler.ts             # Global Express error handler
│   │   ├── requestLogger.ts            # Per-request Winston logging
│   │   └── validate.ts                 # Joi validation middleware factory
│   │
│   ├── validators/
│   │   └── user.validators.ts          # Joi schemas: registerSchema, updateProfileSchema
│   │
│   ├── dto/
│   │   ├── RegisterUserDto.ts          # Inbound registration payload shape
│   │   ├── UpdateProfileDto.ts         # Inbound profile update payload shape
│   │   └── UserResponseDto.ts          # Outbound user representation (no passwordHash)
│   │
│   ├── errors/
│   │   ├── AppError.ts                 # Base custom error class with statusCode
│   │   ├── ValidationError.ts          # 400 — Joi / business rule failures
│   │   ├── ConflictError.ts            # 409 — email uniqueness violations
│   │   └── NotFoundError.ts            # 404 — user not found
│   │
│   ├── container/
│   │   └── index.ts                    # Manual DI wiring: instantiate repos → services → controllers
│   │
│   ├── migrations/
│   │   ├── 20240101000001-create-users.ts
│   │   └── 20240101000002-create-otp-tokens.ts
│   │
│   ├── seeders/                        # Optional dev/test seed data
│   │
│   ├── app.ts                          # Express app factory (no listen); applies middleware and routes
│   └── server.ts                       # Entry point: loads env, connects DB, calls app.listen
│
├── tests/
│   ├── unit/
│   │   ├── services/
│   │   │   ├── UserService.test.ts
│   │   │   ├── OtpService.test.ts
│   │   │   └── EmailService.test.ts
│   │   ├── repositories/
│   │   │   ├── UserRepository.test.ts
│   │   │   └── OtpRepository.test.ts
│   │   └── validators/
│   │       └── user.validators.test.ts
│   ├── integration/
│   │   └── users.api.test.ts           # Supertest against real Express app + test DB
│   └── helpers/
│       ├── testDb.ts                   # Setup/teardown for test database transactions
│       └── factories.ts                # Object factories for test data
│
├── .env.example                        # Template for all required environment variables
├── .env.test                           # Test-specific env overrides (committed, no secrets)
├── .eslintrc.json
├── .prettierrc
├── jest.config.ts
├── tsconfig.json
├── tsconfig.build.json                 # Excludes tests/ from production build
├── Dockerfile
├── docker-compose.yml
├── docker-compose.test.yml
├── .github/
│   └── workflows/
│       └── ci.yml
└── tasks.md                            # Agent-generated task checklist (created before coding)
```

---

## 3. Required Workflow

The agent **must** follow these steps in order. Do not skip or reorder steps.

### Step 1 — Read and Understand Specifications
- Read all story-level spec documents provided in the repository or prompt context.
- Identify every business rule, validation constraint, workflow, and data model mentioned.
- List ambiguities; apply the most conservative interpretation if unresolved.

### Step 2 — Create `tasks.md`
- Before writing any source code, create `tasks.md` at the project root.
- Break the implementation into atomic, checkable tasks grouped by layer (models → repositories → services → controllers → routes → middleware → tests → Docker → CI).
- Each task must be a checkbox: `- [ ] Task description`.
- Do not proceed to Step 3 until `tasks.md` is complete and saved.

### Step 3 — Scaffold Skeleton
- Create the full folder/file layout from Section 2 with empty stubs.
- Every file must export at least a placeholder (empty class, empty function, or `export {}`).
- Install all dependencies listed in Section 1 via `npm install`.
- Configure `tsconfig.json`, `jest.config.ts`, `.eslintrc.json`, and `.prettierrc` before writing logic.

### Step 4 — Implement Bottom-Up
Implement in this strict order to respect dependency direction:

1. `src/config/` — environment loader, database connection, logger.
2. `src/models/` — Sequelize models and associations.
3. `src/migrations/` — migration files matching models exactly.
4. `src/errors/` — custom error classes.
5. `src/repositories/` — interfaces first, then Sequelize implementations.
6. `src/validators/` — all Joi schemas.
7. `src/services/` — interfaces first, then implementations consuming repository interfaces.
8. `src/dto/` — plain TypeScript interfaces/types.
9. `src/middleware/` — validate factory, error handler, request logger.
10. `src/controllers/` — thin handlers; no business logic.
11. `src/routes/` — wire controllers to Express Router.
12. `src/container/` — DI wiring.
13. `src/app.ts` and `src/server.ts`.

### Step 5 — Write Tests Concurrently with Each Layer
- Write unit tests for each module immediately after implementing it.
- Do not batch all tests to the end.
- Mock all external dependencies (DB, email) in unit tests using `jest.mock()` or manual mocks.

### Step 6 — Run Validation Gates
Execute these commands in order; all must pass before marking the task complete:

```bash
npm run lint          # ESLint — zero errors, zero warnings
npm run format:check  # Prettier — no formatting violations
npm run build         # tsc --project tsconfig.build.json — zero type errors
npm test              # Jest — all tests green, coverage ≥ 90%
```

### Step 7 — Update `tasks.md`
- Check off every completed task.
- Add a `## Summary` section at the bottom noting any deviations and their justifications.

---

## 4. Coding Conventions

### Naming
| Construct | Convention | Example |
|---|---|---|
| Files | PascalCase for classes, camelCase for others | `UserService.ts`, `user.routes.ts` |
| Classes | PascalCase | `UserService`, `UserRepository` |
| Interfaces | `I` prefix + PascalCase | `IUserService`, `IUserRepository` |
| Methods | camelCase, verb-first | `registerUser()`, `findByEmail()`, `deleteAccount()` |
| Variables | camelCase | `hashedPassword`, `otpToken` |
| Constants | UPPER_SNAKE_CASE | `OTP_EXPIRY_MINUTES`, `SALT_ROUNDS` |
| DTOs | PascalCase + `Dto` suffix | `RegisterUserDto`, `UserResponseDto` |
| Enums | PascalCase enum name, UPPER_SNAKE_CASE members | `UserStatus.ACTIVE` |
| Database tables | snake_case, plural | `users`, `otp_tokens` |
| Database columns | snake_case | `password_hash`, `created_at` |
| Environment vars | UPPER_SNAKE_CASE | `DATABASE_URL`, `SMTP_HOST` |

### Architecture Patterns
- **Dependency Injection**: All services and repositories receive their dependencies via constructor parameters. No `new` calls inside business logic classes.
- **Repository Pattern**: Controllers never import Sequelize models directly. All DB access flows through repository interfaces.
- **Service Layer Owns Transactions**: Sequelize transactions are started and committed/rolled back inside service methods only. Repositories accept an optional `transaction` parameter of type `Transaction | undefined`.
- **Thin Controllers**: Controllers parse the request, call one service method, and return the response. No `if/else` business logic in controllers.
- **Immutable DTOs**: DTOs are plain `interface` or `readonly` types — never classes with methods.
- **Error Propagation**: Services throw typed `AppError` subclasses. The global `errorHandler` middleware maps them to HTTP responses.

### TypeScript
- `strict: true` in `tsconfig.json` — no exceptions.
- No `any` type. Use `unknown` and narrow explicitly.
- Prefer `async/await` over `.then()` chains.
- All async Express handlers must be wrapped with a `asyncHandler` utility to forward errors to `next()`.
- Export one primary symbol per file; named exports only (no default exports).

### Sequelize
- Define models using the TypeScript class syntax with `@Table`, `@Column` decorators (`sequelize-typescript`) **or** the static `init()` approach — pick one and be consistent throughout.
- Always specify `underscored: true` on model options to enforce snake_case columns.
- Never use `sync({ force: true })` in any environment. Migrations only.
- Soft-delete user records using a `deletedAt` timestamp (Sequelize `paranoid: true`) before hard-deleting related data in the cleanup transaction.

### Security
- Hash passwords with `bcrypt.hash(password, SALT_ROUNDS)` where `SALT_ROUNDS = 12`.
- Never log or return `passwordHash` in any response or log line.
- OTP tokens must be generated with `crypto.randomBytes(32).toString('hex')` and stored hashed.
- OTP expiry must be enforced at the database query level (compare `expiresAt > NOW()`), not only in application code.

---

## 5. Testing

### Configuration — `jest.config.ts`
```typescript
import type { Config } from 'jest';

const config: Config = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  roots: ['<rootDir>/tests'],
  moduleNameMapper: {
    '^@/(.*)$': '<rootDir>/src/$1',
  },
  collectCoverageFrom: [
    'src/**/*.ts',
    '!src/server.ts',
    '!src/migrations/**',
    '!src/seeders/**',
    '!src/**/*.d.ts',
  ],
  coverageThreshold: {
    global: {
      lines: 90,
      functions: 90,
      branches: 90,
      statements: 90,
    },
  },
  coverageReporters: ['text', 'lcov'],
  setupFilesAfterFramework: ['<rootDir>/tests/helpers/testDb.ts'],
};

export default config;
```

### Unit Tests (`tests/unit/`)
- **Scope**: One `describe` block per class. One `it` per logical behaviour, not per line.
- **Mocking**: Use `jest.mock()` at the module level for repositories, email service, and `bcrypt`. Pass mock instances via constructor injection.
- **Assertions**: Assert both the happy path and every error branch (duplicate email → `ConflictError`, weak password → `ValidationError`, missing user → `NotFoundError`).
- **Sequelize Transactions**: Mock the `sequelize.transaction()` callback pattern. Verify `transaction.commit()` and `transaction.rollback()` are called in the correct branches.

#### Example unit test structure for `UserService`
```typescript
describe('UserService', () => {
  describe('registerUser', () => {
    it('should hash the password and persist a new user', async () => { /* ... */ });
    it('should throw ConflictError when email already exists', async () => { /* ... */ });
    it('should rollback the transaction when email dispatch fails', async () => { /* ... */ });
  });

  describe('deleteAccount', () => {
    it('should soft-delete user and hard-delete related OTP records in one transaction', async () => { /* ... */ });
    it('should throw NotFoundError when user does not exist', async () => { /* ... */ });
  });
});
```

### Integration Tests (`tests/integration/`)
- Use a dedicated test PostgreSQL database configured via `.env.test`.
- Wrap each test in a Sequelize transaction rolled back in `afterEach` to guarantee isolation.
- Use `supertest(app)` — import `app` from `src/app.ts`, not `server.ts`, to avoid port binding.
- Test the full HTTP round-trip: correct status codes, response body shape, and database side-effects.

### Running Tests
```bash
npm test                        # All tests with coverage
npm test -- --testPathPattern=unit    # Unit tests only
npm test -- --testPathPattern=integration  # Integration tests only
npm test -- --watch             # Watch mode during development
```

---

## 6. Docker & CI

### `Dockerfile`
```dockerfile
# ── Build stage ──────────────────────────────────────────────
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --ignore-scripts
COPY tsconfig.build.json tsconfig.json ./
COPY src ./src
RUN npm run build

# ── Production stage ─────────────────────────────────────────
FROM node: