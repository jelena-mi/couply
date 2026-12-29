# Roadmap

Couply is built in vertical slices, so each phase ends with working, tested functionality. Phases 1 to 7 make up the MVP. Later phases are planned in detail shortly before they start.

| Phase | Outcome |
|---|---|
| **1. Foundation**  | Database, request handling, error format, tests and CI |
| **2. Identity** | Registration, email confirmation, sign-in, token refresh, password reset |
| **3. Couples** | Invitations, joining and ending a couple, read-only access |
| **4. Tasks** | Private, visible and shared lists, suggestions |
| **5. Mobile app and first deployment** | Sign-in, pairing and tasks on Android, using a hosted API |
| **6. Notifications** | In-app, email and push notifications, scheduled data deletion |
| **7. Calendar** | Events, approval, recurrence, reminders |
| **8. Travel** | Trips, activities, checklists |
| **9. Expenses** | Shares, balances, summaries |
| **10. Gallery and memories** | Photos and timeline |
| **11. Messaging** | Chat, reactions, comments |
| **12. Release** | Demo environment, couple restoration, account deletion, monitoring, tested backups |

## Definition of done

A feature is complete when:

- its business rules have unit tests
- its endpoints have integration tests, including access by an unauthorized user
- the documentation and diagrams match the implementation
- the CI build and all automated tests pass

## Phase 1: Foundation

**Goal:** one use case works from the HTTP request to the database and back, with tests and CI. Later features follow the same structure.

The use case is creating and reading a task list. It has only a name at this stage and is extended in Phase 4. 
Until authentication is implemented in Phase 2, a simulated identity with at least two selectable users is available, only in the Development environment. The first use case is developed and tested locally.

### Tasks

**Repository**
- [ ] README with setup instructions
- [ ] `global.json` with the .NET 11 SDK, and `.editorconfig`
- [ ] Update `Couply.API.http` to match the current endpoints
- [ ] Restore all projects in the Dockerfile, and verify the image

**Database**
- [ ] PostgreSQL in Docker for local development
- [ ] EF Core with an initial migration
- [ ] Database health check

**Request handling**
- [ ] Command and query handler interfaces
- [ ] Lightweight custom mediator for command and query dispatching
- [ ] Global exception handling
- [ ] Logging and validation decorators
- [ ] Problem Details for all error responses
- [ ] Dependency injection and service registration

**First use case**
- [ ] `TaskList` entity with an identifier, owner reference and validated name
- [ ] Create and read endpoints

**Quality**
- [ ] Unit tests for the entity and decorators
- [ ] Integration tests with PostgreSQL
- [ ] Architecture tests for layer and module boundaries
- [ ] GitHub Actions workflow for build and tests

### Decisions to make

| Topic | Options |
|---|---|
| Endpoints | Controllers or minimal APIs |
| Query code | In Application with an EF Core reference, or in Infrastructure |
| Expected failures | Result type or exceptions |
| Decorator registration | Custom code or Scrutor |
| Validation | FluentValidation or built-in validation |
| Persistence | One `DbContext` or one per module |
| Hidden items | Respond with 404 or 403 |
| Mediator | How it finds a handler and determines the result type |
| Test tools | Test framework, assertions and architecture test library |
| Test database | Testcontainers or a shared PostgreSQL container |
| Identifiers | Random GUIDs or time-ordered GUIDs (version 7) |
| Current time | `TimeProvider`, proposed in [ADR 0006](decisions/0006-dates-and-times.md) |

### Completion criteria

- [ ] A fresh clone builds and runs by following the README
- [ ] All tests pass locally and in CI
- [ ] Decisions are recorded in the [decision log](decisions/README.md)
