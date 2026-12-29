# ADR 0001: Modular monolith

## Context

The solution is divided into technical layers: API, Infrastructure, Application and Domain. Layers control the direction of dependencies, but they don't separate features from each other. Without module boundaries, code for trips could directly modify task lists or access database tables that belong to expenses, and a change in one feature could then break another. Each module therefore needs a clear boundary and a defined way to communicate with other modules.

## Decision

Couply is a single application with one PostgreSQL database, organized into modules: Identity, Couples, Tasks, Notifications, Calendar, Travel, Expenses, Gallery and Messaging.

- The solution has four projects: API, Infrastructure, Application and Domain. Each organizes its code into folders by module.
- Each module owns its entities, business logic and database tables. Other modules reference its entities by ID and communicate through explicitly exposed interfaces or published events, rather than accessing its internal implementation or tables directly.
- Architecture tests verify layer and module dependency rules.
- Identity (accounts, passwords, tokens) is separate from Couples (couples, members, invitations), because they have different responsibilities and change for different reasons.

## Alternatives considered

- **Layers without modules.** Less structure to maintain, but no explicit boundaries to prevent coupling between features.
- **Separate projects per module.** The compiler could enforce dependency boundaries between module projects, at the cost of maintaining several projects for each of the nine modules.

## Consequences

- There is one application to build, debug and deploy.
- Clear module boundaries make it easier to extract a module into a separate project later if that becomes useful.
- Folder-based module boundaries are not enforced by the compiler and rely on architecture tests and development discipline.
- Architecture tests must also prevent the API project from directly using database access components, since it references Infrastructure.