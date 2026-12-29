# ADR 0004: Command and query handlers

## Context

Application services such as `TripService` tend to accumulate methods and dependencies that only some callers need. Cross-cutting concerns such as logging and validation should be handled consistently without duplicating logic across use cases.

## Decision

Each use case is a command or a query with its own handler. Commands request state changes, while queries read data without modifying business state. Both use the same database. A lightweight, custom mediator dispatches commands and queries to their corresponding handlers using dependency injection.

Handlers implement interfaces defined in the Application project:

```csharp
public interface ICommandHandler<TCommand, TResult>
{
    Task<TResult> HandleAsync(TCommand command, CancellationToken ct);
}

public interface IQueryHandler<TQuery, TResult>
{
    Task<TResult> HandleAsync(TQuery query, CancellationToken ct);
}
```

Cross-cutting behaviour is added through decorators that implement the same handler interfaces. Logging wraps validation, which runs before the handler. EF Core automatically ensures that database changes within a single SaveChanges call are atomic, so explicit transaction management is not needed for most commands. If multiple database operations need to share a single transaction, explicit transaction management can be introduced. A transaction decorator may be added later to centralize this responsibility across command handlers.

## Alternatives considered

- **Application services.** Familiar and compact at first, but classes grow with every use case.
- **[MediatR](https://github.com/LuckyPennySoftware/MediatR/blob/main/LICENSE.md).** Well known and has pipeline behaviours. Current versions require a licence, which is free for small projects.
- **[Mediator](https://github.com/martinothamar/Mediator).** MIT-licensed with a similar API. Couply needs only dispatching and two decorators, a small amount of code that the project can own without an external dependency.
- **[Wolverine](https://github.com/JasperFx/wolverine).** Includes an outbox and messaging, but is much larger in scope than the project needs.

## Consequences

- Each handler is a small class that receives only the dependencies its use case needs.
- Use cases can be developed and tested independently.
- Endpoints depend only on the mediator, so the handler that runs isn't visible in the endpoint.
- A missing handler registration is discovered only at runtime. A test verifies that every command and query has a handler.
- There are more files than with application services.
- The built-in container has no direct support for decorators, so registration needs custom code or a small library.
