# Host Space Listing

[Host Workflow](host-workflow.md) · [Host Registration](host-registration.md) · [Host Data Models](host-data-models.md) · [Address Validation](address-validation.md) · [Admin Workflow](admin-workflow.md) · [All Data Models](data-models.md)

Host Space Listing lets verified hosts publish the spaces they offer, so students can discover them and request them. It supports the platform goals of providing a centralized space directory, displaying availability and time slots, and making free, discounted, and sponsored spaces easier to find.

**Out of scope:** the platform does not collect payments, donations, or fundraising money. Pricing is informational only. If a space has a fee, the initiative and the host arrange it directly.

## 1. Requirements

### Who uses it

| User | What they do |
| --- | --- |
| Host member (Owner or Manager) | Creates and manages spaces and availability |
| Host member (Viewer) | Views spaces and requests, read-only |
| Student initiative | Searches, filters, and views spaces, then requests one |
| Admin | Approves new listings and handles reports |

### What hosts can do

- Create a space (saved as `Draft` until submitted)
- Edit a space's details, photos, rules, and pricing type
- Set availability: recurring open hours, one-time open slots, and blocked dates
- Hide a space temporarily and show it again
- Delete a space (blocked while it has `Confirmed` future bookings)
- Set booking settings: minimum notice and auto-approve on or off

### Rules

1. Only `Verified` host organizations can publish spaces.
2. Only `Owner` and `Manager` members can create, edit, hide, or delete spaces. `Viewer` is read-only.
3. A member can only manage spaces whose `hostOrgId` matches their organization.
4. A new listing goes to Admin as `PendingApproval` before it is `Live`.
5. Every space needs a validated address (or a map pin for parks), as defined in [Address Validation](address-validation.md).
6. A `Free` space must have an amount of 0. Pricing type is informational only.
7. Only `Live` spaces from `Verified` organizations appear to students.
8. Hiding or deleting a space never cancels a `Confirmed` booking. The host must cancel it separately with a reason.

## 2. Listing flow

```mermaid
flowchart TD
    A["Verified host starts a new space"] --> B["Fill in space details"]
    B --> C["Address validated"]
    C --> D["Set availability"]
    D --> E["Save as Draft"]
    E --> F["Host submits for approval"]
    F --> G{"Admin reviews listing"}
    G -->|Approve| H["Space is Live and visible to students"]
    G -->|Needs changes| I["Host edits and resubmits"]
    I --> F
    H --> J["Host can edit, hide, or update availability"]
```

## 3. Information required

### Host organization (public listing profile)

| Field | Required | Shown to students |
| --- | --- | --- |
| Organization name | Yes | Yes |
| Organization type | Yes | Yes |
| Address (validated) | Yes | Yes (city on cards, full address on the detail page) |
| Contact person name and role | Yes | Name and role only |
| Public description | Yes | Yes |
| Logo | No | Yes |
| Website | No | Yes |
| Contact email and phone | Yes | **No.** Used for admin and booking notifications only |

### Space

| Field | Required | Notes |
| --- | --- | --- |
| Name | Yes | e.g. "Community Room B" |
| Type | Yes | `LibraryRoom`, `ChurchHall`, `ParkShelter`, `CommunityCenter`, `Other` |
| Description | Yes | 20 to 500 characters |
| Address | Yes | Validated. Parks can use `PinOnly` |
| Capacity | Yes | Whole number, 1 or more |
| Amenities | No | Tags such as whiteboard, wifi, projector, tables, kitchen, parking |
| Accessibility | No | Short text, e.g. "Step-free entrance, accessible restroom" |
| House rules | No | e.g. "No food. Adult must be present." |
| Photos | Recommended | Up to 5. The first is the cover photo |
| Pricing type | Yes | `Free`, `Discounted`, `Sponsored`, `Paid` |
| Pricing details | If not Free | Short informational text, e.g. "$10 per hour, arranged with host" |
| Minimum notice | Yes | Hours of notice required, default 72 |
| Auto-approve | Yes | On or off, default off |
| Availability | Yes, at least one open slot | See below |

### Availability

| Field | Notes |
| --- | --- |
| Type | `Open` or `Blocked` |
| Start and end | Date and time with time zone |
| Recurrence | Optional, e.g. `WEEKLY;SA` |

A slot that overlaps a `Confirmed` booking shows as unavailable to students.

## 4. Data models

### Space

```json
{
  "id": "spc_001",
  "hostOrgId": "org_001",
  "name": "Community Room B",
  "type": "LibraryRoom",
  "description": "Quiet room with tables and a whiteboard. Seats up to 25.",
  "addressId": "addr_001",
  "capacity": 25,
  "amenities": ["whiteboard", "wifi", "projector"],
  "accessibility": "Wheelchair accessible",
  "rules": "No food. Adult must be present.",
  "photos": [
    { "url": "https://example.com/photos/spc_001_1.jpg", "alt": "Front of the room", "isCover": true }
  ],
  "pricing": {
    "type": "Free",
    "amount": 0,
    "currency": "USD",
    "per": "hour",
    "details": ""
  },
  "minNoticeHours": 72,
  "autoApprove": false,
  "status": "Live",
  "createdAt": "2026-11-26T15:00:00Z",
  "updatedAt": "2026-11-26T15:00:00Z"
}
```

- `type`: `LibraryRoom` | `ChurchHall` | `ParkShelter` | `CommunityCenter` | `Other`
- `pricing.type`: `Free` | `Discounted` | `Sponsored` | `Paid`
- `status`: `Draft` | `PendingApproval` | `Live` | `Hidden`

### Host organization public profile

```json
{
  "id": "org_001",
  "name": "Maple Community Center",
  "type": "CommunityCenter",
  "publicProfile": {
    "description": "Maple Community Center serves families in Mill Creek.",
    "logoUrl": "https://example.com/logo.png",
    "website": "https://maplecc.org",
    "contactName": "Jordan Lee",
    "contactRole": "Facilities Manager"
  },
  "status": "Verified"
}
```

### Availability

```json
{
  "id": "avl_001",
  "spaceId": "spc_001",
  "start": "2026-12-05T09:00:00-08:00",
  "end": "2026-12-05T20:00:00-08:00",
  "type": "Open",
  "recurrence": "WEEKLY;SA"
}
```

### Validation rules

| Field | Rule |
| --- | --- |
| Name | 2 to 80 characters |
| Description | 20 to 500 characters |
| Capacity | Integer, 1 or more |
| Photos | Maximum 5, JPG or PNG, each under 5 MB, with alt text |
| Pricing type | Must be one of the four values |
| Pricing amount | Must be 0 when type is `Free`, greater than 0 otherwise |
| Minimum notice | Integer, 0 or more |
| Availability | End must be after start. At least one `Open` slot before the space can be submitted |
| Address | Must pass [Address Validation](address-validation.md) |

## 5. How information is shown to students

### Visibility

A space appears to students only when:
- `Space.status` is `Live`
- the host organization is `Verified`
- the space's address is `Verified`, `Corrected`, or `PinOnly`

### Search and list view

Each space card shows:
- Cover photo
- Space name
- Host organization name
- Pricing badge (`Free`, `Discounted`, `Sponsored`, `Paid`)
- Capacity
- City and neighborhood
- Next available time slot
- Top 3 amenities

Sort options: soonest available, closest, and lowest capacity that fits.

### Filters

| Filter | Based on |
| --- | --- |
| Location and distance | Address coordinates |
| Capacity (minimum) | `capacity` |
| Pricing type | `pricing.type` |
| Space type | `type` |
| Amenities | `amenities` |
| Date and time | `Availability`, excluding `Confirmed` bookings |
| Accessibility | `accessibility` is set |

### Space detail page

| Section | Content |
| --- | --- |
| Photos | All photos, cover first |
| Summary | Name, type, capacity, pricing badge |
| Description | Full description |
| Amenities and accessibility | Full list |
| House rules | Full text, shown before a request |
| Pricing details | Informational text, with the note "Any payment is arranged directly with the host" |
| Location | Full address and map (or pin for `PinOnly` spaces) |
| Availability | Calendar showing open slots and unavailable times |
| Host profile | Name, type, description, logo, website, contact person's name and role |
| Actions | **Request this space**, **Report a problem** |

### What stays private

Students never see:
- Host member emails or phone numbers
- Other students' or initiatives' booking details
- Host internal settings such as auto-approve and `Draft` or `PendingApproval` spaces
- Admin notes and case history

Contact between students and hosts goes through in-platform messages tied to a booking.

## 6. Data used at each step

| Step | Data read | Data saved or updated |
| --- | --- | --- |
| Create a space | Member ID and role, organization ID and status | Create `Space` with status `Draft` |
| Validate the address | Address fields | Save `Address` with validation status |
| Set availability | Space ID, start, end, type, recurrence | Save `Availability` with `spaceId` |
| Submit for approval | Draft space and required fields | Set status to `PendingApproval` and create an Admin case (`ListingApproval`) |
| Admin approves | Space, organization status, address status | Set status to `Live` and save an `AuditEntry` |
| Edit a live space | Member role, `Space.hostOrgId` | Update `Space`. Major changes (address, capacity, type, pricing type) return it to `PendingApproval` |
| Hide or show a space | Member role, `Space.hostOrgId` | Toggle status between `Live` and `Hidden` |
| Delete a space | Member role, future `Confirmed` bookings | Delete `Space`, or block with a message listing the bookings |
| Browse spaces | `Live` spaces, availability, `Confirmed` bookings | None |
| View a space | Space, organization public profile, address, availability | None |

## 7. Relationships

- One `HostOrganization` has many `Space` records.
- One `Space` has one `Address`, and many `Availability` and `Booking` records.
- A `HostMember` can manage a `Space` only through their organization's `HostOrganization`.

## 8. Open items for the team

1. Confirm which edits send a live space back to `PendingApproval` (proposed: address, capacity, type, and pricing type).
2. Confirm the photo limit (5) and whether photos require admin review.
3. Confirm the default minimum notice (72 hours).
4. Confirm whether `Paid` spaces should show pricing details publicly or only after a request is approved.
