# ADR 0008: Trips in the calendar

**Status:** Proposed, 2026-12-23. To be confirmed at the start of Phase 8.

## Context

Trips and scheduled activities should appear in the calendar alongside events. Copying them into the events table would require keeping the copies synchronized with their original data. Missed updates could result in outdated dates or duplicate entries. Trips also have their own business rules and should not be treated as ordinary calendar events subject to event approval.

## Proposal

Trips and scheduled activities remain owned by the Travel module. The calendar query retrieves entries overlapping the requested period from the relevant modules, combines them and sorts them chronologically.

Modules expose their calendar entries through a shared interface called in-process. Each module is responsible for applying its own ownership, visibility and access rules.

```mermaid
sequenceDiagram
    actor Jelena
    participant Calendar as GetCalendar handler
    participant Events as Calendar module
    participant Travel as Travel module
    Jelena->>Calendar: Show May
    Calendar->>Events: Entries for May
    Events-->>Calendar: Dinner, 3 May
    Calendar->>Travel: Entries for May
    Travel-->>Calendar: Rome 10–14 May, Colosseum 11 May
    Calendar-->>Jelena: Merged list, sorted by date
```


## Alternative

The Calendar module could maintain its own copies of trips and scheduled activities, updated through events published by the Travel module. This would simplify calendar queries but introduce duplicated data and synchronization logic. For Couply's current architecture, retrieving entries directly from the relevant modules is simpler and avoids unnecessary complexity.

The decision isn't needed before Phase 8. Until then, the calendar contains only events.
