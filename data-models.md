# Youth Space Finder Data Models (Overview)

Role details: [Host](host-data-models.md) · [Student](student-data-models.md) · [Reviewer](reviewer-data-models.md) · [Admin](admin-data-models.md) · [Reviewer Registration](reviewer-registration.md) · [Address](address-validation.md)

```mermaid
erDiagram
    EVENT_SPACE ||--|{ HOST_MEMBER : has
    EVENT_SPACE ||--o{ JOIN_REQUEST : receives
    EVENT_SPACE ||--|| ADDRESS : "located at"
    EVENT_SPACE ||--|{ SPACE : owns
    SPACE ||--|| ADDRESS : "located at"
    SPACE ||--o{ AVAILABILITY : has
    SPACE ||--o{ BOOKING : receives
    STUDENT ||--o| GUARDIAN_CONSENT : "needs if under 18"
    STUDENT ||--o{ INITIATIVE : leads
    REVIEWER ||--o{ INITIATIVE : reviews
    INITIATIVE ||--o{ REVIEWER_INVITE : sends
    REVIEWER ||--o{ REVIEWER_INVITE : receives
    INITIATIVE ||--o{ CO_LEAD_INVITE : sends
    INITIATIVE ||--o{ BOOKING : makes
    REVIEWER ||--o{ REVIEW_DECISION : makes
    INITIATIVE ||--o{ STANDING_APPROVAL : has
    BOOKING ||--o| CHECK_IN : has
    BOOKING ||--o| REVIEW : has
    BOOKING ||--o| EVENT_AD : "advertised by"
    CASE ||--o{ ADMIN_ACTION : has
    ADMIN ||--o{ ADMIN_ACTION : takes
```

Raising funds is out of scope, so there are no models for donations, fundraising campaigns, grants, budgets, or payments. Space pricing is informational only.

## Status enums in one place

| Entity | Statuses |
| --- | --- |
| Student | `PendingGuardian`, `Active`, `Paused`, `Suspended` |
| EventSpace (venue) | `PendingVerification`, `Verified`, `Paused`, `Suspended`, `Deactivated` |
| HostMember | `Active`, `Removed` (roles: `Host`, `Co-Host`) |
| JoinRequest | `Pending`, `Approved`, `Declined`, `Escalated` |
| Reviewer | `PendingVerification`, `WaitingForInfo`, `Verified`, `Rejected`, `ReverificationDue`, `Inactive`, `Suspended` |
| ReviewerInvite | `Sent`, `Accepted`, `Declined`, `Expired`, `Blocked` |
| CoLeadInvite | `Sent`, `Accepted`, `Declined`, `Expired`, `Revoked` |
| Space | `Draft`, `PendingApproval`, `Live`, `Hidden` |
| Address | `Validated`, `CorrectedAccepted`, `PinOnly`, `NeedsReview`, `Invalid` |
| Initiative | `Draft`, `PendingReviewerReview`, `PendingAdminReview`, `Approved`, `ChangesRequested`, `Rejected`, `RenewalDue`, `Archived` |
| Booking | `Draft`, `PendingReview`, `PendingHost`, `Confirmed`, `Declined`, `Cancelled`, `Completed`, `NoShow` |
| EventAd | `Published`, `Unpublished` |
| Case | `Open`, `InReview`, `WaitingForInfo`, `Resolved` |

## Who can change a booking's status

| From → To | Who |
| --- | --- |
| `Draft` → `PendingReview` | Student (lead or co-lead of an `Approved` initiative) |
| `PendingReview` → `PendingHost` or `Declined` | Reviewer (skipped if a `StandingApproval` matches) |
| `PendingHost` → `Confirmed` or `Declined` | Host member with the `Host` or `Co-Host` role (automatic if the space has auto-approve on) |
| any pending or `Confirmed` → `Cancelled` | Student, Host, or Admin |
| `Confirmed` → `Completed` or `NoShow` | System, after the end time, based on `CheckIn` |

## Who can change an initiative's status

| From → To | Who |
| --- | --- |
| `Draft` → `PendingReviewerReview` | Lead student |
| `PendingReviewerReview` → `PendingAdminReview`, `ChangesRequested`, or `Rejected` | Reviewer (the club advisor for a `SchoolClub`) |
| `PendingAdminReview` → `Approved`, `ChangesRequested`, or `Rejected` | Admin |
| `ChangesRequested` → `PendingReviewerReview` | Lead or co-lead, after editing |
| `Approved` → `RenewalDue` | System, every August 31 |
| `Approved` → `Archived` | Lead student |
