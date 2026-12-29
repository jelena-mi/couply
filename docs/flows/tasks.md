# Tasks flows

See [ADR 0002](../decisions/0002-private-visible-shared-data.md) for the visibility levels.

## Suggesting a task

Jelena has made a list visible to Ivan.

```mermaid
sequenceDiagram
    actor Jelena
    actor Ivan
    participant API
    participant Handler
    participant List as TaskList
    participant DB as Database
    Ivan->>API: POST /task-lists/{id}/suggestions
    API->>Handler: SuggestTask
    Handler->>DB: get list
    DB-->>Handler: list
    Handler->>Handler: check that Ivan can see it
    Handler->>List: SuggestTask(title, ivanId)
    Handler->>DB: save changes
    Handler-->>Ivan: suggestion sent
    Handler--)Jelena: suggestion notification
    Jelena->>API: POST /suggestions/{id}/approve or reject
    API->>Handler: AnswerSuggestion
    Handler->>DB: get list
    DB-->>Handler: list
    Handler->>Handler: check that Jelena owns it
    alt approved
        Handler->>List: ApproveSuggestion(id, jelenaId)
        Note right of List: adds the task and<br/>makes the list shared
        Handler->>DB: save changes
        Handler-->>Jelena: list is now shared
        Handler--)Ivan: suggestion approved
    else rejected
        Handler->>List: RejectSuggestion(id, jelenaId)
        Handler->>DB: save changes
        Handler-->>Jelena: list stays visible
        Handler--)Ivan: suggestion rejected
    end
```

Before approving, the app warns Jelena that the whole list will be shared.

## Making a shared list private during a concurrent edit

Jelena shared a list that Ivan hasn't changed yet. She makes it private at the same moment as he adds a task.

```mermaid
sequenceDiagram
    actor Jelena
    actor Ivan
    participant API as API and handlers
    participant List as TaskList
    participant DB as Database
    Jelena->>API: make the list private
    API->>DB: get list
    DB-->>API: list, version 5
    Ivan->>API: add a task
    API->>DB: get list
    DB-->>API: list, version 5
    API->>List: AddTask(title, ivanId)
    Note right of List: records that the<br/>partner has contributed
    API->>DB: save, expecting version 5
    DB-->>API: saved as version 6
    API-->>Ivan: task added
    API->>List: MakePrivate(jelenaId)
    Note right of List: allowed, because version 5<br/>doesn't include Ivan's task
    API->>DB: save, expecting version 5
    DB-->>API: version conflict
    API-->>Jelena: 409 Conflict, list has changed
```

If Jelena tries again, `MakePrivate` is refused because Ivan has contributed. If her request is saved first, Ivan gets the conflict instead and no longer has access to the list.
