# ADR 0002: Private, visible and shared data

## Context

Couply holds both personal and shared data. If every item belonged to a couple, Jelena couldn't use the app before Ivan joins, and she could lose access to her own tasks if they separated. A simple `IsPersonal` flag would not fully represent ownership and visibility and could allow contradictory states, such as a personal item owned by a couple.

## Decision

Personal data belongs to a user and shared data belongs to a couple. There are three visibility levels:

| Level | Owner | Partner's access |
|---|---|---|
| Private (default) | User | None |
| Visible | User | Read, and suggest tasks on a list |
| Shared | Couple | Read and edit |

```mermaid
stateDiagram-v2
    [*] --> Private
    Private --> Visible: owner makes it visible
    Visible --> Private: owner, at any time
    Private --> Shared: owner shares it
    Visible --> Shared: owner shares it or approves a suggestion
    Shared --> Private: creator, if the partner hasn't contributed
```

- Each module defines which levels it supports. Task lists and events support all three, while trips are either private or shared.
- Visibility is set per item. A user setting defines the default for new items and never affects existing ones. Several items can be made visible at once.
- Items can be made visible or shared only if the user belongs to an active couple.
- Approving a partner's suggestion on a visible list turns it into a shared list. The app warns the owner first.
- Only the original creator can make a shared list private again, and only if the partner has not contributed to it. Once the partner has contributed, the list must remain shared to protect the partner's work.

### Data model

| Column | Set for |
|---|---|
| `CreatedByUserId` | All items |
| `OwnerUserId` | Private and visible items |
| `CoupleId` | Shared items |
| `VisibleToCoupleId` | Visible items |

Check constraints ensure that exactly one of `OwnerUserId` and `CoupleId` is set, and that `VisibleToCoupleId` is only used together with `OwnerUserId`.

`VisibleToCoupleId` identifies the specific couple to which the item was made visible. This prevents items shared for viewing with a previous partner from automatically becoming visible to a future partner.

## Alternatives considered

- **Require a couple for all data.** A single access rule, but the app is unusable until the partner joins.
- **Start every user in a couple of one.** Uniform data, but two workspaces have to be merged when the partner joins.
- **One global switch for personal items.** Simple, but one tap would expose everything, including a list of surprise gifts.
- **Let the creator always take a shared list back.** The partner could lose their own work without agreeing to it.

## Consequences

- Personal data is available from registration onwards and remains owned by the user after a separation. Creating a couple does not require merging or transferring existing personal data.
- Authorization has to handle ownership, visibility and membership.
- The app has to show clearly who can see each item.
- Making a shared list private can conflict with a concurrent contribution from the partner. Optimistic concurrency control (shown in [Tasks flows](../flows/tasks.md)) ensures that the ownership and visibility change cannot succeed based on an outdated version of the list.
