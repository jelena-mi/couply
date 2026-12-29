# Architecture

Couply is a modular monolith: an ASP.NET Core API with a PostgreSQL database, used by a .NET MAUI app. This document describes the target architecture. The repository currently contains the solution structure and a health check, and the [roadmap](roadmap.md) shows the order in which the rest is built.

The reasoning behind these choices is in the [decision log](decisions/README.md).

```mermaid
flowchart LR
    App["Mobile app<br/>.NET MAUI"] -->|HTTPS| API["Couply API<br/>.NET 11"]
    API --> DB[("PostgreSQL")]
    API --> Delivery["Email and push services"]
    API --> Files["Photo storage"]
```

## Layers

```mermaid
flowchart LR
    API[Couply.API] --> Infrastructure[Couply.Infrastructure] --> Application[Couply.Application] --> Domain[Couply.Domain]
```

| Project | Responsibility |
|---|---|
| `Couply.API` | Endpoints, authentication setup, composition root |
| `Couply.Infrastructure` | EF Core, repositories, token issuing, email, file storage |
| `Couply.Application` | Commands, queries, handlers, and interfaces for external dependencies |
| `Couply.Domain` | Entities, business rules, domain events |

The Domain project has no dependencies on frameworks or other projects.

## Modules

| Module | Responsibility |
|---|---|
| Identity | Accounts, passwords, tokens, user settings |
| Couples | Couples, members, invitations |
| Tasks | Task lists, tasks, suggestions |
| Notifications | Notifications, channels, delivery |
| Calendar | Events, approval, recurrence, reminders |
| Travel | Trips, activities |
| Expenses | Expenses, shares, summaries |
| Gallery | Photos, memories |
| Messaging | Messages, reactions, comments |

Each project has a folder per module:

```text
Couply.Domain/Couples/            Couple.cs, CoupleMember.cs, Invitation.cs
Couply.Application/Couples/       AcceptInvitation/, EndCouple/, GetCouple/
Couply.Infrastructure/Couples/    CoupleRepository.cs, CoupleConfiguration.cs
Couply.API/Couples/               endpoints
```

Modules don't access each other's entities or tables. They reference other modules by ID, call an interface that the other module exposes, or react to a domain event. Architecture tests verify these rules.

## Request handling

Every use case is a command or a query with its own handler. Endpoints send it to a mediator, which finds the handler. Decorators add logging and validation.

```mermaid
sequenceDiagram
    actor Jelena
    participant API as Endpoint
    participant Med as Mediator
    participant Log as Logging decorator
    participant Val as Validation decorator
    participant Handler as CreateTaskList handler
    participant List as TaskList
    participant DB as Database
    Jelena->>API: POST /task-lists
    API->>Med: CreateTaskList command
    Med->>Log: forward
    Log->>Val: forward
    alt invalid input
        Val-->>Log: validation errors
    else valid input
        Val->>Handler: forward
        Handler->>List: Create(name, ownerId)
        Handler->>DB: save new list
        Handler-->>Val: list ID
        Val-->>Log: list ID
    end
    Log-->>Med: result
    Med-->>API: result
    API-->>Jelena: 201 Created or 400 Bad Request
```

Commands load a full aggregate through a repository, so that its rules can be applied. Queries read only the required fields, without loading a full aggregate. Errors are returned as Problem Details.

## Core model

The model below covers users, couples and data ownership. `TaskList` represents all items that can be private, visible or shared.

```mermaid
classDiagram
    class User {
        +Guid Id
        +string Email
        +string Name
        +string TimeZone
        +string Language
        +Visibility DefaultVisibility
    }
    class Couple {
        +Guid Id
        +CoupleStatus Status
        +DateTimeOffset CreatedAt
        +DateTimeOffset? EndedAt
        +DateTimeOffset? DeleteAfter
        +DateOnly? Anniversary
        +string Currency
        +string ColorTheme
        +AddMember(userId)
        +End(userId)
        +GiveUpAccess(userId)
    }
    class CoupleMember {
        +Guid CoupleId
        +Guid UserId
        +int Slot
        +DateTimeOffset JoinedAt
        +DateTimeOffset? LeftAt
        +DateTimeOffset? AccessGivenUpAt
    }
    class Invitation {
        +Guid Id
        +Guid CoupleId
        +Guid CreatedByUserId
        +string TokenHash
        +DateTimeOffset ExpiresAt
        +DateTimeOffset? AcceptedAt
        +Accept(userId, now)
    }
    class TaskList {
        +Guid Id
        +string Name
        +Guid CreatedByUserId
        +Guid? OwnerUserId
        +Guid? CoupleId
        +Guid? VisibleToCoupleId
        +bool PartnerHasContributed
        +MakeVisible(coupleId)
        +ShareWith(coupleId)
        +MakePrivate(userId)
        +AddTask(title, userId)
        +SuggestTask(title, userId)
        +ApproveSuggestion(id, userId)
        +RejectSuggestion(id, userId)
    }
    class CoupleStatus {
        <<enumeration>>
        Pending
        Active
        Ended
    }
    Couple "1" *-- "1..2" CoupleMember
    CoupleMember "0..*" ..> "1" User : UserId
    Invitation "0..*" ..> "1" Couple : CoupleId
    TaskList "0..*" ..> "0..1" User : OwnerUserId
    TaskList "0..*" ..> "0..1" Couple : CoupleId or VisibleToCoupleId
    Couple ..> CoupleStatus
```

Dashed lines are references by ID between aggregates.

## Access rules

| Item | Owner | Partner | Former partner |
|---|---|---|---|
| Private | Full access | No access | No access |
| Visible | Full access | Read, suggest tasks | No access |

| Item | Active couple | Ended couple |
|---|---|---|
| Shared | Both read and edit | Both read, unless they gave up access |

Nobody outside the couple has access to any of its data. Operations can add their own rules, such as preventing users from approving their own events.

## Data integrity

| Rule | Enforced by |
|---|---|
| At most two members per couple | Unique index on `CoupleId` and `Slot`, check constraint on `Slot` |
| One current couple per person | Partial unique index on `UserId` where `LeftAt` is null |
| Items belong to a user or a couple, never both | Check constraint |
| No lost updates | Concurrency token |

## Key flows

The diagrams leave out the mediator and decorators and show handlers replying directly to the user. Endpoint paths are provisional.

- [Identity](flows/identity.md): registration, sign-in, token refresh
- [Couples](flows/couples.md): inviting a partner, joining and ending a couple
- [Tasks](flows/tasks.md): suggesting a task, making a list private
- [Notifications](flows/notifications.md): from a domain event to delivery
- [Calendar](flows/calendar.md): approving a shared event
- [Travel](flows/travel.md): creating a trip, planning an activity

## Testing

| Type | Scope |
|---|---|
| Unit | Domain rules and decorators |
| Integration | Endpoints with a real PostgreSQL database, including access by unauthorized users |
| Architecture | Layer and module boundaries |

## Deployment

The API and PostgreSQL run in Docker containers on a single server. Secrets are kept in .NET user secrets during development and in the server configuration in production.
