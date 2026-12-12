# Host Workflow

[Host Data Models](host-data-models.md) · [All Data Models](data-models.md)

A host is a community venue, such as a library, church, community center, private hall, or parks department, that offers spaces to student initiatives. A venue is a `HostOrganization`. The people who manage it are `HostMember` records.

```mermaid
flowchart TD
    A["Host registers (new or returning)"]
    B["Host lists a space"]
    C["Student initiative requests a date and time"]
    R["Reviewer approves the request"]
    D{"Host reviews the request"}
    E["Request confirmed and time slot reserved"]
    F["Request declined and time slot stays open"]

    A --> B --> C
    C -->|Request starts as PendingReview| R
    R -->|Request moves to PendingHost| D
    D -->|Approve if available| E
    D -->|Decline| F
```

## Onboarding

Hosts register as a **New Host** (venue not yet on the platform) or a **Returning Host** (signing in again, joining an organization a colleague already registered, or reactivating a lapsed organization). Full steps and validation rules are in [host-registration.md](host-registration.md).

1. New hosts create an account, enter organization details, pass [address validation](address-validation.md), and upload proof of authority.
2. The organization stays `PendingVerification` until an Admin verifies it. Returning hosts who are already verified skip this step.
3. The host lists spaces. The first listing goes to Admin as `PendingApproval` before it's `Live`.

## Information the host provides

- **Registration:** contact name, email, phone, role, organization name and type, validated address, website, and proof of authority. See [host-registration.md](host-registration.md).
- **Each space:** name, type, description, location, capacity, amenities, accessibility, pricing type (Free, Discounted, Sponsored, or Paid), house rules, photos, availability, and booking settings. See [host-space-listing.md](host-space-listing.md).

## Actions

- Create, edit, pause, or delete spaces
- Set and update availability
- Approve or decline requests in `PendingHost`
- Turn on auto-approve for a space
- Cancel a confirmed request with a reason (for example, a venue emergency)
- Message the student and reviewer about a request through the platform
- Invite colleagues and approve join requests (`Owner` role)
- Report a problem to Admin

## Rules and permissions

- Only members of a `Verified` organization can publish spaces.
- A member can only manage spaces owned by their own organization, within their role (`Owner`, `Manager`, or `Viewer`).
- Hosts only see requests that a reviewer has approved (`PendingHost`), not drafts.
- Approval is blocked if the time overlaps a `Confirmed` request or falls outside availability.
- Hosts see the initiative name, type, and mission, the lead's first name, and the adult on site. They don't see students' contact details or dates of birth.
- The platform doesn't take payments. For `Paid` or `Discounted` spaces, the host and initiative arrange payment directly.
- Cancelling a confirmed request within 24 hours of the start requires a reason and is reported to Admin.
