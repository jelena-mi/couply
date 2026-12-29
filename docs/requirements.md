# Requirements

Couply is a mobile app that helps two partners organize their shared life: tasks, calendar, trips, expenses and memories. Each person also has a private space and can use the app before their partner joins.

Requirements are grouped by module and linked to the phases of the [roadmap](roadmap.md). Those marked *proposed* are confirmed before their phase starts. The reasoning behind the rules is in the [decision log](decisions/README.md).

## Business rules

| ID | Rule |
|---|---|
| BR1 | A couple has at most two members, and exactly two while active |
| BR2 | A person has at most one current couple |
| BR3 | Shared features require an active couple. After it ends, shared data is read-only, except that each person can delete their own photos and messages |
| BR4 | Personal items are private by default |
| BR5 | Private items are accessible only to their owner. Visible items can be read by the partner, who can also suggest tasks on a visible list. Shared items can be edited by both |
| BR6 | A shared list can become private again only if the partner hasn't contributed to it |
| BR7 | Approving a partner's suggestion on a visible list makes the list shared |
| BR8 | Users can't approve their own events or suggestions |
| BR9 | An invitation can be used once and expires after 48 hours |
| BR10 | Either partner can end the couple alone |
| BR11 | The shares of an expense add up to its total |
| BR12 | Trip activities can be created without a time |
| BR13 | Cancelling a trip doesn't change its expenses |

## Identity

| ID | Requirement | Phase |
|---|---|---|
| ID1 | Register with email, password and name | 2 |
| ID2 | Sign in, stay signed in, and sign out of a single device | 2 |
| ID3 | Confirm the email address | 2 |
| ID4 | Reset a forgotten password | 2 |
| ID5 | Set a time zone and language | 2 |
| ID6 | Lock the account temporarily after repeated failed sign-ins *(proposed)* | 2 |
| ID7 | Delete the account and its personal data | 12 |
| ID8 | Export personal data *(proposed)* | 12 |
| ID9 | Resend the confirmation email *(proposed)* | 2 |

**Open questions**
- What can an unconfirmed user do? (Phase 2)
- What happens to the couple when one partner deletes their account? (Phase 12)
- Which service sends emails, and what does a confirmation link open before the mobile app exists? (Phase 2)

## Couples

| ID | Requirement | Phase |
|---|---|---|
| CO1 | Create a couple and invite a partner with a link | 3 |
| CO2 | Preview an invitation before accepting it | 3 |
| CO3 | Accept an invitation, unless it is one's own or the user already has a partner | 3 |
| CO4 | Cancel an invitation and create a new one *(proposed)* | 3 |
| CO5 | End the couple, which makes shared data read-only | 3 |
| CO6 | Give up access to an ended couple's data. The data is deleted once both have done so | 3 |
| CO7 | Delete an ended couple's data automatically after the retention period | 6 |
| CO8 | Delete one's own photos and messages from an ended couple | 10, 11 |
| CO9 | Restore an ended couple if both confirm | 12 |
| CO10 | Set the anniversary, currency and colour theme | 3 |

**Open questions**
- How long is the retention period? Proposed: 90 days. (Phase 3)
- What happens to a pending couple when its creator accepts someone else's invitation? (Phase 3)
- How can a new invitation be created when the previous one has expired but the pending couple still exists? (Phase 3)
- What does an invitation link open before the mobile app exists? (Phase 3)

## Tasks

| ID | Requirement | Phase |
|---|---|---|
| TA1 | Create, rename and delete task lists | 4 |
| TA2 | Add tasks with a title, status, priority and optional due date | 4 |
| TA3 | Assign a task on a shared list to either partner | 4 |
| TA4 | Make a list private, visible or shared | 4 |
| TA5 | Set the default visibility for new items | 4 |
| TA6 | Make several existing items visible at once | 4 |
| TA7 | Suggest tasks on a partner's visible list, and approve or reject suggestions | 4 |
| TA8 | Notify users about overdue tasks | 6 |

**Open questions**
- Who is notified about an overdue shared task without an assignee? (Phase 6)
- Does an approved suggestion count as a contribution by the partner? (Phase 4)

## Notifications

| ID | Requirement | Phase |
|---|---|---|
| NO1 | View notifications in the app and mark them as read | 6 |
| NO2 | Receive notifications by email | 6 |
| NO3 | Receive push notifications *(proposed)* | 6 |
| NO4 | Choose which channels to use | 6 |
| NO5 | Be notified when a partner joins, the couple ends, an approval is needed or answered, a trip is created or an expense is added | From 6 |

**Open question**
- Are channels chosen globally or per notification type? (Phase 6)

## Calendar

| ID | Requirement | Phase |
|---|---|---|
| CA1 | Create events with a title, type, start, end, time zone and optional location | 7 |
| CA2 | Make an event private, visible or shared | 7 |
| CA3 | Request the partner's approval for shared events, which then appear in both calendars | 7 |
| CA4 | Create recurring events | 7 |
| CA5 | Change or cancel a single occurrence of a recurring event *(proposed)* | 7 |
| CA6 | Request approval again when the time of an approved event changes *(proposed)* | 7 |
| CA7 | Add reminders to an event | 7 |
| CA8 | View the calendar by day, week, month or custom period | 7 |
| CA9 | Filter the calendar by person | 7 |

**Open questions**
- What happens to a rejected event? (Phase 7)
- When can a shared event become private again? (Phase 7)
- Does the creator see a shared event in the calendar while it awaits approval? (Phase 7)

## Travel

| ID | Requirement | Phase |
|---|---|---|
| TR1 | Create a trip with a destination, dates, and optional budget and notes | 8 |
| TR2 | Create a checklist automatically with each trip | 8 |
| TR3 | Suggest activities, and approve or reject the partner's suggestions | 8 |
| TR4 | Schedule an activity later, and reschedule it | 8 |
| TR5 | Show trips and scheduled activities in the calendar | 8 |
| TR6 | Show trips in the calendar without separate approval *(proposed)* | 8 |
| TR7 | Cancel a trip: either partner for a shared trip, only the owner for a private one | 8 |
| TR8 | Delete a trip: either partner for a shared trip, only the owner for a private one | 8 |
| TR9 | Make a trip private or shared | 8 |

**Open questions**
- How are trips shown in the calendar? See [ADR 0008](decisions/0008-trips-in-the-calendar.md). (Phase 8)
- What happens to scheduled activities when the trip dates change? (Phase 8)
- Can a private trip become shared later, and what happens to its checklist and expenses? (Phase 8)

## Expenses

| ID | Requirement | Phase |
|---|---|---|
| EX1 | Add an expense with an amount, currency, category, date and payer | 9 |
| EX2 | Split an expense equally, by custom shares, or assign it to one person | 9 |
| EX3 | View monthly summaries and charts | 9 |
| EX4 | Compare a trip's expenses with its budget | 9 |
| EX5 | See who owes whom *(proposed)* | 9 |
| EX6 | Record a settlement *(proposed)* | 9 |

**Open questions**
- Who gets the remainder when an amount can't be split evenly? (Phase 9)
- Are expenses in different currencies converted? (Phase 9)
- Which visibility levels do expenses support? (Phase 9)

## Gallery and memories

| ID | Requirement | Phase |
|---|---|---|
| GA1 | Upload photos with an optional description | 10 |
| GA2 | Create a memory with text, a date, an optional place and several photos | 10 |
| GA3 | Turn an event into a memory | 10 |
| GA4 | View memories as a timeline | 10 |
| GA5 | Remove location metadata from uploaded photos | 10 |

**Open questions**
- Where are photos stored, and what are the size limits? (Phase 10)
- Which visibility levels do photos and memories support? (Phase 10)

## Messaging

| ID | Requirement | Phase |
|---|---|---|
| ME1 | Exchange messages | 11 |
| ME2 | React to messages with emoji | 11 |
| ME3 | Comment on events and tasks | 11 |
| ME4 | Receive new messages in real time *(proposed)* | 11 |

## Quality requirements

| ID | Area | Requirement | Phase |
|---|---|---|---|
| QR1 | Security | Every endpoint has a test for a user without access | From 2 |
| QR2 | Security | Refresh and invitation tokens are stored only as hashes | 2, 3 |
| QR3 | Security | Sign-in, registration and invitation endpoints are rate limited *(proposed)* | 2 |
| QR4 | Correctness | Recurring events keep their local time across daylight saving changes | 7 |
| QR5 | Correctness | Concurrent edits can't silently overwrite each other | 4 |
| QR6 | Privacy | Every module defines how long data is kept and when it is deleted | All |
| QR7 | Platform | The app runs on Android first, with iOS to follow | 5 |
| QR8 | Platform | The API doesn't depend on the mobile client, so a web client can be added | All |
| QR9 | Cost | The system runs on a single small server | 5 |
| QR10 | Operations | Backups are automatic and restoring them is tested *(proposed)* | 5, 12 |

**Open question**
- Which features work offline? (Phase 5)

## Out of scope

- Groups of more than two people
- Processing payments
- Access for third-party applications
