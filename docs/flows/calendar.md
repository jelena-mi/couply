# Calendar flow

## Approving a shared event

```mermaid
sequenceDiagram
    actor Jelena
    actor Ivan
    participant API
    participant Handler
    participant Event
    participant DB as Database
    Jelena->>API: POST /events
    API->>Handler: CreateEvent
    Handler->>Handler: check that the couple is active
    Handler->>Event: create as shared
    Note right of Event: status is Pending
    Handler->>DB: save new event
    Handler-->>Jelena: event created, awaiting approval
    Handler--)Ivan: approval request
    Ivan->>API: POST /events/{id}/approve or reject
    API->>Handler: AnswerEvent
    Handler->>DB: get event
    DB-->>Handler: event
    Handler->>Handler: check that Ivan is a member
    alt approved
        Handler->>Event: Approve(ivanId)
        Note right of Event: refused for the creator
        Handler->>DB: save changes
        Handler-->>Ivan: event confirmed
        Handler--)Jelena: event confirmed
        Note over Jelena,Ivan: the event appears in both calendars
    else rejected
        Handler->>Event: Reject(ivanId)
        Handler->>DB: save changes
        Handler-->>Ivan: event rejected
        Handler--)Jelena: event rejected
    end
```

Private and visible events don't need approval.
