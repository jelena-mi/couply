# Travel flows

How trips appear in the calendar is described in [ADR 0008](../decisions/0008-trips-in-the-calendar.md).

## Creating a shared trip

```mermaid
sequenceDiagram
    actor Jelena
    actor Ivan
    participant API
    participant Handler as CreateTrip handler
    participant Trip
    participant Tasks as Tasks module
    participant DB as Database
    Jelena->>API: POST /trips
    API->>Handler: CreateTrip
    Handler->>Handler: check that the couple is active
    Handler->>Trip: create with destination and dates
    Note right of Trip: refused if the end date<br/>is before the start date
    Trip-->>Handler: TripCreated event
    Handler->>Tasks: TripCreated
    Tasks->>Tasks: create a shared checklist
    Tasks-->>Handler: checklist added
    Handler->>DB: save trip and checklist together
    Handler-->>Jelena: trip created
    Handler--)Ivan: new trip notification
```

The Travel module only raises the event. It doesn't know that the Tasks module creates a checklist.

## Planning an activity on a shared trip

```mermaid
sequenceDiagram
    actor Jelena
    actor Ivan
    participant API
    participant Handler
    participant Trip
    participant DB as Database
    Jelena->>API: POST /trips/{id}/activities
    API->>Handler: SuggestActivity
    Handler->>DB: get trip
    DB-->>Handler: trip with its activities
    Handler->>Trip: SuggestActivity(title, jelenaId)
    Handler->>DB: save changes
    Handler-->>Jelena: suggestion sent
    Handler--)Ivan: activity suggested
    Ivan->>API: POST /activities/{id}/approve or reject
    API->>Handler: AnswerActivity
    Handler->>DB: get trip
    DB-->>Handler: trip with its activities
    alt approved
        Handler->>Trip: ApproveActivity(id, ivanId)
        Note right of Trip: refused for the person<br/>who suggested it
        Handler->>DB: save changes
        Handler-->>Ivan: activity confirmed
        Handler--)Jelena: activity confirmed
    else rejected
        Handler->>Trip: RejectActivity(id, ivanId)
        Handler->>DB: save changes
        Handler-->>Ivan: activity rejected
        Handler--)Jelena: activity rejected
    end
    Note over Jelena: later, when the time is known
    Jelena->>API: PUT /activities/{id}/schedule
    API->>Handler: ScheduleActivity
    Handler->>DB: get trip
    DB-->>Handler: trip with its activities
    Handler->>Trip: ScheduleActivity(id, time)
    Handler->>DB: save changes
    Handler-->>Jelena: activity scheduled
```

Each handler also checks that the user is a member of an active couple. Scheduling is optional, so an activity can stay without a time.

## Private trips

A private trip follows the same steps, with these differences:

- It doesn't require an active couple.
- Its checklist is private.
- Activities don't need approval, and the partner isn't notified.
