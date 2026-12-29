# ADR 0006: Dates and times

## Context

Storing everything in UTC doesn't work for planned events. A weekly yoga class at 09:00 in Belgrade is at 08:00 UTC in winter. If it is stored as "Mondays at 08:00 UTC", the calendar shows it at 10:00 once daylight saving time starts. Dates without a time, such as anniversaries, can also move to another day when converted between time zones.

## Decision

| Kind | Examples | Stored as |
|---|---|---|
| Past moment | Created, accepted, sent | UTC timestamp |
| Planned time | Calendar events, recurring reminders | Local date and time with an IANA time zone |
| Calendar date | Anniversary, trip dates | Date only |

For locally planned events, a derived UTC timestamp may also be stored for efficient searching and scheduling. The local date, time and associated time zone remain the source of truth. Recurring events are calculated using their original local time and time zone.

*Proposed for Phase 1:* Application code obtains the current time through .NET's `TimeProvider`, allowing time-dependent behaviour such as token expiration and scheduling to be tested reliably.

## Alternatives considered

- **UTC for everything.** One rule, but recurring events shift with daylight saving time.
- **Local time without a time zone.** Does not uniquely identify a moment in time and cannot reliably account for time zone differences or daylight saving time transitions.

## Consequences

- Recurring events keep their local time, and dates stay on the right day.
- Every new date or time field has to be assigned to one of the three kinds.
- Local times that are skipped or repeated when the clocks change need a defined behaviour.

## Open questions (Phase 7)

- Are the date and time types built into .NET sufficient, or is the [NodaTime](https://nodatime.org) library needed for time zones and recurring events?
- When the clocks change, some local times are skipped and others occur twice. When does an event planned for such a time take place?
