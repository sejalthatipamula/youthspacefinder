# Youth Space Finder Data Models (Overview)

Role details: [Host](host-data-models.md) · [Student](student-data-models.md) · [Reviewer](reviewer-data-models.md) · [Admin](admin-data-models.md) · [Reviewer Registration](reviewer-registration.md) · [Address](address-validation.md)

```mermaid
erDiagram
    HOST_ORGANIZATION ||--|{ HOST_MEMBER : has
    HOST_ORGANIZATION ||--o{ JOIN_REQUEST : receives
    HOST_ORGANIZATION ||--|| ADDRESS : "located at"
    HOST_ORGANIZATION ||--o{ SPACE : owns
    SPACE ||--|| ADDRESS : "located at"
    SPACE ||--o{ AVAILABILITY : has
    SPACE ||--o{ BOOKING : receives
    STUDENT ||--o| GUARDIAN_CONSENT : "needs if under 18"
    STUDENT ||--o{ INITIATIVE : leads
    REVIEWER ||--o{ INITIATIVE : sponsors
    INITIATIVE ||--o{ SPONSOR_INVITE : sends
    REVIEWER ||--o{ SPONSOR_INVITE : receives
    INITIATIVE ||--o{ BOOKING : makes
    REVIEWER ||--o{ REVIEW_DECISION : makes
    INITIATIVE ||--o{ STANDING_APPROVAL : has
    BOOKING ||--o| CHECK_IN : has
    BOOKING ||--o| REVIEW : has
    BOOKING ||--o| PUBLIC_EVENT : "promoted as"
    CASE ||--o{ ADMIN_ACTION : has
    ADMIN ||--o{ ADMIN_ACTION : takes
```

Out of scope, so there are no models for donations, fundraising campaigns, grants, budgets, or payments. Space pricing is informational only.

## Status enums in one place

| Entity | Statuses |
| --- | --- |
| Student | `PendingGuardian`, `Active`, `Paused`, `Suspended` |
| HostOrganization | `PendingVerification`, `Verified`, `Rejected`, `Inactive`, `Suspended` |
| HostMember | `Invited`, `PendingApproval`, `Active`, `Removed` |
| JoinRequest | `Pending`, `Approved`, `Declined`, `Escalated` |
| Reviewer | `PendingVerification`, `Verified`, `Rejected`, `ReverificationDue`, `Suspended` |
| SponsorInvite | `Sent`, `Accepted`, `Declined`, `Expired`, `Blocked` |
| Space | `Draft`, `PendingApproval`, `Live`, `Paused`, `Hidden` |
| Address | `Validated`, `CorrectedAccepted`, `PinOnly`, `NeedsReview`, `Invalid` |
| Initiative | `Draft`, `PendingReview`, `Approved`, `ChangesRequested`, `Rejected`, `RenewalDue`, `Archived` |
| Booking | `Draft`, `PendingReview`, `PendingHost`, `Confirmed`, `Declined`, `Cancelled`, `Completed`, `NoShow` |
| PublicEvent | `Published`, `Unpublished` |
| Case | `Open`, `InReview`, `WaitingForInfo`, `Resolved` |

## Who can change a booking's status

| From → To | Who |
| --- | --- |
| `Draft` → `PendingReview` | Student (lead or co-lead of an `Approved` initiative) |
| `PendingReview` → `PendingHost` or `Declined` | Reviewer (skipped if a `StandingApproval` matches) |
| `PendingHost` → `Confirmed` or `Declined` | Host member with `Owner` or `Manager` role (automatic if the space has auto-approve on) |
| any pending or `Confirmed` → `Cancelled` | Student, Host, or Admin |
| `Confirmed` → `Completed` or `NoShow` | System, after the end time, based on `CheckIn` |
