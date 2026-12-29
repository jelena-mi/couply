# Notification flow

*Proposed.* The outbox is confirmed at the start of Phase 6.

The example shows Jelena being notified after her partner accepts an invitation.

```mermaid
sequenceDiagram
    actor Jelena
    participant Handler as AcceptInvitation handler
    participant DB as Database
    participant Worker as Outbox worker
    participant Notif as Notifications module
    participant Channel as Push or email service
    Handler->>DB: save the couple and a PartnerJoined message
    Note over Handler,DB: one transaction
    loop at a short interval
        Worker->>DB: get unprocessed messages
        DB-->>Worker: PartnerJoined
        Worker->>Notif: PartnerJoined
        alt message was already handled
            Notif-->>Worker: nothing to do
        else new message
            Notif->>DB: store notification for Jelena
            Notif-->>Worker: handled
        end
        Worker->>DB: mark message as processed
    end
    Notif->>Channel: send through her chosen channels
    alt sent
        Channel-->>Jelena: "Your partner has joined"
        Notif->>DB: mark as delivered
    else failed
        Notif->>Notif: try again later
    end
```

- The message can't be lost, because it is saved together with the change.
- If the worker stops before marking a message as processed, the message is handled again. The Notifications module recognizes it by its ID and doesn't store a second notification.
- Delivery is a separate step with its own retries, so a failing email service doesn't block other messages. In-app notifications are available as soon as they are stored.
