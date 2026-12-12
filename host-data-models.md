# Host Data Models

[Host Workflow](host-workflow.md) · [Host Registration](host-registration.md) · [Host Space Listing](Host-space-listing.md) · [Admin Data Models](admin-data-models.md) · [All Data Models](data-models.md)

## HostOrganization object

```json
{
  "id": "org_001",
  "name": "Maple Community Center",
  "type": "CommunityCenter",
  "publicProfile": {
    "description": "Maple Community Center serves families in Mill Creek.",
    "logoUrl": "https://example.com/logo.png",
    "website": "https://maplecc.org"
  },
  "contactPerson": {
    "name": "Jordan Lee",
    "role": "Facilities Manager",
    "email": "jordan@maplecc.org",
    "phone": "+1-425-555-0123"
  },
  "addressId": "addr_001",
  "verificationProof": { "type": "OrgEmailDomain", "value": "maplecc.org" },
  "status": "Verified",
  "createdAt": "2026-11-26T15:00:00Z",
  "verifiedAt": "2026-11-27T10:00:00Z"
}
```

`type`: `Library` | `Church` | `CommunityCenter` | `ParksDept` | `PrivateHall` | `Other`
`verificationProof.type`: `OrgEmailDomain` | `Website` | `StaffContact`
`status`: `PendingVerification` | `Verified` | `Paused` | `Suspended`

A HostOrganization is the venue. Its `addressId` points to an `Address` (see [Address Validation](address-validation.md)). Contact email and phone are never shown to students.

## HostMember object

```json
{
  "id": "mem_001",
  "hostOrgId": "org_001",
  "name": "Jordan Lee",
  "email": "jordan@maplecc.org",
  "emailVerified": true,
  "phone": "+1-425-555-0123",
  "role": "Owner",
  "termsVersion": "1.0",
  "termsAcceptedAt": "2026-11-26T15:00:00Z",
  "lastConfirmedAt": "2026-11-26T15:00:00Z",
  "status": "Active"
}
```

`role`: `Owner` | `Manager` | `Viewer`
`status`: `Active` | `Removed`

A HostMember is a staff person who manages an organization's spaces. Passwords are handled by the sign-in provider and are not stored in this object.

## JoinRequest object

```json
{
  "id": "jr_001",
  "hostOrgId": "org_001",
  "requesterName": "Sam Rivera",
  "requesterEmail": "sam@maplecc.org",
  "roleAtVenue": "Front desk coordinator",
  "requestedRole": "Manager",
  "message": "I schedule rooms for the center.",
  "status": "Pending",
  "createdAt": "2026-11-26T15:00:00Z",
  "respondedAt": null,
  "respondedBy": null
}
```

`requestedRole`: `Manager` | `Viewer`
`status`: `Pending` | `Approved` | `Declined` | `Escalated`

A new staff member sends a JoinRequest to the organization's Owner. If no Owner responds in 7 days, the request is escalated to Admin.

## Space object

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

`type`: `LibraryRoom` | `ChurchHall` | `ParkShelter` | `CommunityCenter` | `Other`
`pricing.type`: `Free` | `Discounted` | `Sponsored` | `Paid`
`status`: `Draft` | `PendingApproval` | `Live` | `Hidden`

Pricing is informational only. The platform does not process payments. A `Free` space must have an amount of 0. Up to 5 photos, and the one with `isCover` true is shown first.

## Availability object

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

`type`: `Open` | `Blocked`

## Data used at each step

| Step | Data used | Data saved or updated |
| --- | --- | --- |
| Register a new host | Name, email, phone, organization details, contact person, address, proof, and terms | Create `HostMember` (role `Owner`) and `HostOrganization` with status `PendingVerification` |
| Join an existing organization | Member details, organization ID, requested role, and message | Create `JoinRequest` with status `Pending` |
| Owner responds to a join request | `JoinRequest` and the Owner's role | Set the request status and create a `HostMember` if approved |
| List a space | Member ID and role, organization ID and status, name, address, capacity, pricing type, and rules | Create a `Space` with `hostOrgId` and status `Draft` |
| Submit a space | Draft space and required fields | Set status to `PendingApproval` and create an Admin case |
| Set availability | Space ID, start time, end time, and open or blocked status | Save `Availability` with `spaceId` |
| Browse spaces | `Live` spaces from `Verified` organizations, availability, and confirmed bookings | None |
| Request a space | Space ID, initiative ID, start time, end time, purpose, and attendee count | Create a `Booking` with status `PendingReview` |
| Reviewer approves | Booking and initiative | Set status to `PendingHost` |
| Review a request | Booking details, initiative name, adult on site, and the space's `hostOrgId` | None |
| Approve a request | `PendingHost` booking, member's role and organization, availability, and confirmed bookings | Set status to `Confirmed` if the member belongs to the space's organization with an Owner or Manager role and the time is still open |
| Decline a request | `PendingHost` booking, member's role and organization | Set status to `Declined` if the member belongs to the space's organization with an Owner or Manager role |

## Relationships

- One `HostOrganization` has many `HostMember` records. At least one must be an `Owner`.
- One `HostOrganization` has one `Address` and can manage multiple `Space` records.
- One `JoinRequest` belongs to one `HostOrganization` and, once approved, creates one `HostMember`.
- One `Space` has one `Address`, and can have multiple `Availability` and `Booking` records.
- Each `Booking` belongs to one `Space` and one `Initiative`.# Host Data Models

[Host Workflow](host-workflow.md) · [Host Registration](host-registration.md) · [Host Space Listing](Host-space-listing.md) · [Admin Data Models](admin-data-models.md) · [All Data Models](data-models.md)

## HostOrganization object

```json
{
  "id": "org_001",
  "name": "Maple Community Center",
  "type": "CommunityCenter",
  "publicProfile": {
    "description": "Maple Community Center serves families in Mill Creek.",
    "logoUrl": "https://example.com/logo.png",
    "website": "https://maplecc.org"
  },
  "contactPerson": {
    "name": "Jordan Lee",
    "role": "Facilities Manager",
    "email": "jordan@maplecc.org",
    "phone": "+1-425-555-0123"
  },
  "addressId": "addr_001",
  "verificationProof": { "type": "OrgEmailDomain", "value": "maplecc.org" },
  "status": "Verified",
  "createdAt": "2026-11-26T15:00:00Z",
  "verifiedAt": "2026-11-27T10:00:00Z"
}
```

`type`: `Library` | `Church` | `CommunityCenter` | `ParksDept` | `PrivateHall` | `Other`
`verificationProof.type`: `OrgEmailDomain` | `Website` | `StaffContact`
`status`: `PendingVerification` | `Verified` | `Paused` | `Suspended`

A HostOrganization is the venue. Its `addressId` points to an `Address` (see [Address Validation](address-validation.md)). Contact email and phone are never shown to students.

## HostMember object

```json
{
  "id": "mem_001",
  "hostOrgId": "org_001",
  "name": "Jordan Lee",
  "email": "jordan@maplecc.org",
  "emailVerified": true,
  "phone": "+1-425-555-0123",
  "role": "Owner",
  "termsVersion": "1.0",
  "termsAcceptedAt": "2026-11-26T15:00:00Z",
  "lastConfirmedAt": "2026-11-26T15:00:00Z",
  "status": "Active"
}
```

`role`: `Owner` | `Manager` | `Viewer`
`status`: `Active` | `Removed`

A HostMember is a staff person who manages an organization's spaces. Passwords are handled by the sign-in provider and are not stored in this object.

## JoinRequest object

```json
{
  "id": "jr_001",
  "hostOrgId": "org_001",
  "requesterName": "Sam Rivera",
  "requesterEmail": "sam@maplecc.org",
  "roleAtVenue": "Front desk coordinator",
  "requestedRole": "Manager",
  "message": "I schedule rooms for the center.",
  "status": "Pending",
  "createdAt": "2026-11-26T15:00:00Z",
  "respondedAt": null,
  "respondedBy": null
}
```

`requestedRole`: `Manager` | `Viewer`
`status`: `Pending` | `Approved` | `Declined` | `Escalated`

A new staff member sends a JoinRequest to the organization's Owner. If no Owner responds in 7 days, the request is escalated to Admin.

## Space object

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

`type`: `LibraryRoom` | `ChurchHall` | `ParkShelter` | `CommunityCenter` | `Other`
`pricing.type`: `Free` | `Discounted` | `Sponsored` | `Paid`
`status`: `Draft` | `PendingApproval` | `Live` | `Hidden`

Pricing is informational only. The platform does not process payments. A `Free` space must have an amount of 0. Up to 5 photos, and the one with `isCover` true is shown first.

## Availability object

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

`type`: `Open` | `Blocked`

## Data used at each step

| Step | Data used | Data saved or updated |
| --- | --- | --- |
| Register a new host | Name, email, phone, organization details, contact person, address, proof, and terms | Create `HostMember` (role `Owner`) and `HostOrganization` with status `PendingVerification` |
| Join an existing organization | Member details, organization ID, requested role, and message | Create `JoinRequest` with status `Pending` |
| Owner responds to a join request | `JoinRequest` and the Owner's role | Set the request status and create a `HostMember` if approved |
| List a space | Member ID and role, organization ID and status, name, address, capacity, pricing type, and rules | Create a `Space` with `hostOrgId` and status `Draft` |
| Submit a space | Draft space and required fields | Set status to `PendingApproval` and create an Admin case |
| Set availability | Space ID, start time, end time, and open or blocked status | Save `Availability` with `spaceId` |
| Browse spaces | `Live` spaces from `Verified` organizations, availability, and confirmed bookings | None |
| Request a space | Space ID, initiative ID, start time, end time, purpose, and attendee count | Create a `Booking` with status `PendingReview` |
| Reviewer approves | Booking and initiative | Set status to `PendingHost` |
| Review a request | Booking details, initiative name, adult on site, and the space's `hostOrgId` | None |
| Approve a request | `PendingHost` booking, member's role and organization, availability, and confirmed bookings | Set status to `Confirmed` if the member belongs to the space's organization with an Owner or Manager role and the time is still open |
| Decline a request | `PendingHost` booking, member's role and organization | Set status to `Declined` if the member belongs to the space's organization with an Owner or Manager role |

## Relationships

- One `HostOrganization` has many `HostMember` records. At least one must be an `Owner`.
- One `HostOrganization` has one `Address` and can manage multiple `Space` records.
- One `JoinRequest` belongs to one `HostOrganization` and, once approved, creates one `HostMember`.
- One `Space` has one `Address`, and can have multiple `Availability` and `Booking` records.
- Each `Booking` belongs to one `Space` and one `Initiative`.
