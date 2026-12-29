# Couples flows

See [ADR 0003](../decisions/0003-couple-lifecycle.md) for the couple lifecycle.

## Inviting a partner

```mermaid
sequenceDiagram
    actor Jelena
    actor Ivan
    participant API
    participant Handler as CreateCouple handler
    participant Domain as Couple, Invitation
    participant DB as Database
    Jelena->>API: POST /couples
    API->>Handler: CreateCouple(jelenaId)
    Handler->>DB: get Jelena's current couple
    DB-->>Handler: couple or nothing
    alt Jelena already has a couple
        Handler-->>Jelena: 409 Conflict
    else no current couple
        Handler->>Handler: create random token
        Handler->>Domain: create pending couple and invitation
        Handler->>DB: save both, with the token hash
        Handler-->>Jelena: invitation link
    end
    Jelena->>Ivan: share the link
```

The link is returned only once, because the database contains only the token's hash.

## Joining a couple

```mermaid
sequenceDiagram
    actor Jelena
    actor Ivan
    participant API
    participant Handler as AcceptInvitation handler
    participant Domain as Couple, Invitation
    participant DB as Database
    Note over Ivan: opens the link, which contains the token
    Ivan->>API: GET /invitations/{token}
    API-->>Ivan: preview: invited by Jelena
    Note over Ivan,API: Ivan signs in or registers, then taps Accept
    Ivan->>API: POST /invitations/{token}/accept
    API->>Handler: AcceptInvitation(token, ivanId)
    Handler->>DB: get invitation by token hash, and its couple
    DB-->>Handler: invitation and couple
    Handler->>DB: get Ivan's current couple
    DB-->>Handler: couple or nothing
    alt Ivan already has a couple
        Handler-->>Ivan: 409 Conflict
    else no current couple
        Handler->>Domain: Invitation.Accept(ivanId, now)
        Note right of Domain: refused if expired, used<br/>or his own invitation
        Handler->>Domain: Couple.AddMember(ivanId)
        Note right of Domain: the couple becomes active
        Handler->>DB: save both in one transaction
        Handler-->>Ivan: couple is active
        Handler--)Jelena: PartnerJoined notification
    end
```

The preview changes nothing and works without signing in. Accepting requires a signed-in user.

If two requests arrive at the same time, both can pass the check for an existing couple. The unique index in the database then rejects the second one.

## Ending a couple

```mermaid
sequenceDiagram
    actor Jelena
    actor Ivan
    participant API
    participant Handler as EndCouple handler
    participant Couple
    participant DB as Database
    participant Job as Cleanup job
    Jelena->>API: POST /couples/current/end
    API->>Handler: EndCouple(jelenaId)
    Handler->>DB: get Jelena's current couple
    DB-->>Handler: couple with its members
    Handler->>Couple: End(jelenaId)
    Note right of Couple: status becomes Ended,<br/>both memberships end,<br/>deletion date is set
    Handler->>DB: save changes
    Handler-->>Jelena: couple ended
    Handler--)Ivan: CoupleEnded notification
    Note over Jelena,Ivan: shared data is read-only for both
    Note over DB,Job: after the retention period
    Job->>DB: get couples past their deletion date
    DB-->>Job: couples to clean up
    Job->>DB: delete their shared data
```

Because both memberships have ended, each person can start a new couple. If both give up access earlier, the data is deleted immediately.
