# Host Registration

[Host Workflow](host-workflow.md) · [Host Data Models](host-data-models.md) · [Address Validation](address-validation.md)

Hosts register in two ways. **New Hosts** are venues (organizations) that aren't on the platform yet. **Returning Hosts** are people or organizations that already have a record, either because they signed up before or because a colleague already registered the venue.

To support both, the host model is split:
- `HostOrganization`: the venue or organization, such as Mill Creek Library. It owns the spaces.
- `HostMember`: a person who manages spaces for that organization. One organization can have several members.

## Choosing the path

```mermaid
flowchart TD
    A["Visitor selects List your space"]
    B{"Already have an account?"}
    C["Sign in: Returning Host"]
    D["Enter organization name and address"]
    E{"Organization already on the platform?"}
    F["New Host registration"]
    G["Request to join the existing organization"]

    A --> B
    B -->|Yes| C
    B -->|No| D --> E
    E -->|No| F
    E -->|Yes| G
```

The match check uses the validated address (`placeId`) and the organization's email domain. That way two staff members at the same library don't create duplicate organizations.

## New Host registration

```mermaid
flowchart TD
    A["Create account: name, email, phone"]
    B["Verify email"]
    C["Enter organization details"]
    D["Validate address"]
    E["Upload proof of authority"]
    F["Accept host terms and youth-safety policy"]
    G["Status PendingVerification"]
    H{"Admin review"}
    I["Verified: can publish spaces"]
    J["Rejected or more info requested"]

    A --> B --> C --> D --> E --> F --> G --> H
    H -->|Approve| I
    H -->|Reject or ask| J
```

**Required information and validation**

| Field | Required | Validation |
| --- | --- | --- |
| Contact name | Yes | 2–80 characters |
| Contact email | Yes | Verified by link. An organization-domain email speeds up verification. |
| Contact phone | Yes | Valid US phone number |
| Contact role | Yes | Such as "Branch manager" or "Facilities coordinator" |
| Organization name | Yes | 2–120 characters |
| Organization type | Yes | `Library`, `Church`, `CommunityCenter`, `School`, `ParkDepartment`, `PrivateHall`, `Business`, `Other` |
| Organization address | Yes | Must pass [address validation](address-validation.md) |
| Website | No | Valid URL |
| Proof of authority | Yes | One of: organization email domain, staff ID or letter, or a public page listing the contact. Admin checks it. |
| Terms accepted | Yes | Timestamp stored |

Spaces can be drafted while the host is `PendingVerification`, but they can't go `Live` until the host is `Verified`.

## Returning Host registration

Three cases:

| Case | What happens | Validation |
| --- | --- | --- |
| **Signs in again** | Goes straight to the host dashboard | Email and password, or a magic link. Accounts unused for 12 months must re-confirm their contact details. |
| **Joins an existing organization** | Creates a `HostMember` account and sends a join request | The organization's `Owner` approves the request. If no owner responds in 5 days, an Admin decides. Matching email domain can be auto-approved if the owner allows it. |
| **Reactivates a lapsed organization** | Organization was `Inactive` (no activity for 12 months) | Re-confirm contact details and address. No full re-verification unless the address or legal name changed. |

A returning host who is already `Verified` doesn't repeat verification, and their new spaces skip the first-listing review.

## Member roles

| Role | Can do |
| --- | --- |
| `Owner` | Everything, plus approve join requests and remove members |
| `Manager` | Create and edit spaces, set availability, approve or decline requests |
| `Viewer` | See spaces and requests only |

Each organization must have at least one `Owner`.

## Statuses

- `HostOrganization`: `PendingVerification` → `Verified` | `Rejected`; `Verified` → `Inactive` → `Verified`; any → `Suspended`
- `HostMember`: `Invited` | `PendingApproval` → `Active` → `Removed`
