# ADR 0003: Couple lifecycle

## Context

A couple has one member until the partner accepts the invitation, so "exactly two members" can't be a permanent rule. Couples also separate, which raises the question of who can end the couple and what happens to shared data. Storing only a `CoupleId` on the user would leave no history and no way to grant limited access afterwards.

## Decision

A couple has one member while pending and exactly two members while active. It can never have more than two members.

```mermaid
stateDiagram-v2
    [*] --> Pending: couple created
    Pending --> Active: partner accepts
    Active --> Ended: either partner ends it
    Ended --> Active: both confirm
    Ended --> [*]: shared data deleted
```

| Status | Shared data |
|---|---|
| Pending | Not available |
| Active | Read and edit |
| Ended | Read-only until deleted |

**Ending.** Either partner can end the couple without the other's consent. Shared data is retained for a limited period, proposed as 90 days. During that period, each former partner can read shared data, delete photos and messages they added, or permanently give up their own access. If both give up access, deletion is triggered immediately. Otherwise, access expires at the end of the retention period and the remaining shared data is deleted. Visible items are no longer visible to the former partner, and private data is unaffected. Both users can start a new couple right away.

**Restoring.** During the retention period, the couple can be restored if both former partners confirm, neither has given up access, and neither is a member of another pending or active couple.

### Data model

| Table | Columns |
|---|---|
| `Couple` | `Id`, `Status`, `CreatedAt`, `EndedAt?`, `DeleteAfter?` |
| `CoupleMember` | `CoupleId`, `UserId`, `Slot`, `JoinedAt`, `LeftAt?`, `AccessGivenUpAt?` |

- `Slot` is 1 or 2 and unique within a couple, which limits a couple to two members.
- `UserId` is unique among memberships without `LeftAt`, which limits a person to one current couple.
- When a couple ends, `LeftAt` is set for both memberships, allowing both users to join another couple while preserving their former memberships.
- Restoring a couple makes both memberships current again. This must happen atomically to prevent either user from belonging to multiple current couples.

## Alternatives considered

- **Require both partners to end the couple.** Prevents mistakes, but one person could be kept in the couple against their will.
- **Delete shared data immediately.** One person could erase both people's memories.
- **Copy shared data to each person.** Nothing is lost, but it duplicates the other person's content.
- **Keep shared data indefinitely.** Difficult to justify in terms of privacy.

## Consequences

- Authorization for shared operations must check the user's membership, the couple's status, the retention period and whether the user has given up access.
- Former partners retain limited access to shared data during the retention period unless they give up access. The app cannot revoke copies they have already saved.
- A scheduled job is needed to delete expired data.

## Open questions (Phase 3)

- How long is the retention period?
- What happens to a pending couple when its creator accepts someone else's invitation?
