# Host Workflow

[Host Registration](host-registration.md) · [Host Space Listing](Host-space-listing.md) · [Host Data Models](host-data-models.md) · [Admin Workflow](admin-workflow.md) · [All Data Models](data-models.md)

A host organization (`HostOrganization`) is a venue, such as a library, church, community center, or parks department, that offers spaces to student initiatives. Staff of the venue (`HostMember`) manage its spaces and booking requests.

Youth Space Finder only connects initiatives with spaces. It does not collect payments, donations, or fundraising money. Any fee for a space is arranged directly between the initiative and the host.

```mermaid
flowchart TD
    A["Host lists a space"]
    AA["Admin approves the listing"]
    B["Student initiative requests a date and time"]
    R["Reviewer approves the request"]
    C{"Host reviews the request"}
    D["Booking confirmed and time slot reserved"]
    E["Booking declined and time slot stays open"]

    A -->|Space starts as PendingApproval| AA
    AA -->|Space becomes Live| B
    B -->|Booking starts as PendingReview| R
    R -->|Booking moves to PendingHost| C
    C -->|Approve if available| D
    C -->|Decline| E
```

## Onboarding

Hosts register as a new venue, as a returning host, or as a new member joining an existing venue. See [Host Registration](host-registration.md) for the full workflows, flowchart, and validation rules.

A new organization stays `PendingVerification` until an Admin verifies it. Only `Verified` organizations can publish spaces. See [Host Space Listing](Host-space-listing.md).

## Information the host provides

- Organization name, type, address, contact person, and phone
- For each space: name, type (library room, church hall, park shelter), description, address, capacity, photos, amenities, pricing type (Free, Discounted, Sponsored, or Paid) with optional details, house rules, and accessibility details
- Availability: recurring open hours and blocked dates
- Booking settings: minimum notice, auto-approve on or off

## Actions

- Create, edit, hide, or delete spaces
- Submit a space for Admin approval
- Set and update availability
- Approve or decline requests in `PendingHost`
- Turn on auto-approve for trusted initiatives
- Cancel a confirmed booking with a reason (for example, a venue emergency)
- Message the student and reviewer about a booking
- Approve or decline requests from new staff to join the organization (Owner only)
- Report a problem to Admin

## Roles

| Role | Can do |
| --- | --- |
| Owner | Everything a Manager can do, plus approve join requests, change member roles, remove members, and edit organization details |
| Manager | Create, edit, hide, and delete spaces, set availability, approve or decline booking requests, and cancel confirmed bookings |
| Viewer | View spaces and booking requests, read-only |

## Rules and permissions

- Only members of a `Verified` organization can publish spaces.
- Members of an organization that is `PendingVerification` can edit the profile and create `Draft` spaces, but cannot submit spaces for approval.
- Members of an organization that is `Paused` or `Suspended` cannot create or edit spaces or respond to requests.
- A member can manage a space only if they belong to the space's organization (`Space.hostOrgId`) with a role that allows the action (Owner or Manager). Viewers are read-only.
- Every new listing goes to Admin as `PendingApproval` before it is `Live`. Major edits to a live space (address, capacity, type, or pricing type) send it back to `PendingApproval`.
- A host only sees requests that a reviewer has approved (`PendingHost`), not drafts.
- Approval is blocked if the time overlaps a `Confirmed` booking or falls outside availability.
- Hosts see the initiative name, the lead's first name, and the adult on site. They don't see students' contact details or dates of birth.
- Hiding or deleting a space does not cancel a `Confirmed` booking. The host must cancel it separately with a reason.
- Cancelling a confirmed booking within 24 hours of the start requires a reason and is reported to Admin.
