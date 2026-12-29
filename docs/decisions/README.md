# Decision log

The main product and architecture decisions, with the reasoning behind them. Decisions that are hard to reverse have a separate record (ADR).

*Accepted* decisions remain in effect until superseded. *Proposed* decisions are reviewed at the start of the phase in which they are needed. Phases are described in the [roadmap](../roadmap.md). Examples use a couple named Jelena and Ivan.



## Architecture decision records

| ADR | Status |
|---|---|
| [0001 Modular monolith](0001-modular-monolith.md) | Accepted |
| [0002 Private, visible and shared data](0002-private-visible-shared-data.md) | Accepted |
| [0003 Couple lifecycle](0003-couple-lifecycle.md) | Accepted |
| [0004 Command and query handlers](0004-command-and-query-handlers.md) | Accepted |
| [0005 Authentication and tokens](0005-identity-and-tokens.md) | Accepted |
| [0006 Dates and times](0006-dates-and-times.md) | Accepted |
| [0007 Mobile client in .NET MAUI](0007-maui-android-first.md) | Accepted |
| [0008 Trips in the calendar](0008-trips-in-the-calendar.md) | Proposed |

## Domain model

### Small aggregates

Couples, task lists, events, trips and expenses are separate aggregates. Shared aggregates reference the couple by `CoupleId`, while personal aggregates reference their owner by `OwnerUserId`.

Making Couple the root of everything would create an unnecessarily large consistency boundary and could cause conflicts between unrelated operations, such as editing a trip and updating a task. Rules that span multiple aggregates require explicit coordination.

### Business rules in the domain

Entities protect their own rules through methods such as `Event.Approve(userId)`. Handlers load an aggregate, call it and save. If handlers changed the status directly, each one would have to repeat the check that creators can't approve their own events.

Entities with little or no domain behaviour can remain simple, without introducing unnecessary domain abstractions.

### Separate approval statuses

Events, trip activities and task suggestions each have their own status type. They look alike today but will diverge: an event can be cancelled after approval, while a suggestion can't.

## Data access and messaging

### Repositories for commands, projections for queries

Commands load a full aggregate through a specific repository, such as `IEventRepository`. Queries select only the fields they return, without loading a full aggregate.

There is no generic repository. EF Core's `DbSet<T>` already provides common data access operations, while aggregate-specific repositories expose only the operations required by their use cases. A shared interface would expose operations that some aggregates must not allow, such as deleting a couple. The trade-off is having two data access patterns that need to be applied consistently.

Whether query handlers use EF Core directly or access data through interfaces implemented in Infrastructure will be decided in Phase 1.

### Domain events

Modules communicate indirectly through published events. When a partner joins, Couples publishes `PartnerJoined` and Notifications reacts to it, without Couples depending on Notifications.

*Proposed for Phase 6:* A transactional outbox stores outgoing events in the same database transaction as the business changes, allowing pending events to be dispatched reliably even after an application crash. Messages may be delivered more than once, so processing the same message multiple times must not produce duplicate effects.

### Constraints and concurrency

Rules that must hold under concurrent requests are reinforced by PostgreSQL constraints, such as a maximum of two members per couple and at most one current couple membership per user. Application-level checks alone may not prevent conflicting concurrent requests.

Items that both partners can edit carry a version, so a stale update is rejected instead of overwriting newer data.

## Security and privacy

### Authorization

Couple membership alone is not sufficient to authorize an operation. Each protected operation checks ownership, visibility, membership, couple status and applicable business rules. Protected endpoints have integration tests covering unauthenticated and unauthorized access.

### Invitations

- `GET` on an invitation link returns a preview only. Accepting requires an authenticated `POST`, because chat apps open links automatically to build previews.
- Tokens are random, single-use, valid for 48 hours and stored as hashes. A lost link has to be replaced by a new invitation.
- An invitation cannot be accepted by its sender or by a user who already belongs to an active couple. The handling of existing pending couples is defined in Phase 3.

### Data retention

Each module defines its own data retention and deletion rules. Soft deletion is used only where justified by business requirements, with explicit rules for permanent deletion.

## Travel, expenses and media

### Cancelling and deleting trips

Cancelling and deleting are separate actions. Both partners can perform these actions on shared trips, while private trips remain under their owner's control. Cancelling a trip leaves its expenses unchanged, because the app cannot determine which expenses have been refunded. The couple adjusts expenses manually.

### Expense shares

An expense stores the total amount, currency, payer and each person's exact share. The shares must add up to the total. Storing only "split equally" would leave the remaining cent of 10.01 undefined.

Rules for rounding expense shares, calculating outstanding balances and settling debts between partners will be defined in Phase 9.

### Photos

A memory can have several photos. Files are kept in private storage and served through short-lived links issued only to authorized users. Location metadata is removed on upload.
