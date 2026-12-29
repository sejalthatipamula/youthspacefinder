# Host Data Models

[Host Workflow](host-workflow.md) · [Host Registration](host-registration.md) · [Host Space Listing](Host-space-listing.md) · [Admin Data Models](admin-data-models.md) · [All Data Models](data-models.md)

## EventSpace object

```json
{
  "id": "evt_001",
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
  "verificationProof": {
    "type": "EmailDomain",
    "value": "maplecc.org"
  },
  "status": "Verified",
  "reminderDueAt": null,
  "reminderSentAt": null,
  "deactivateAt": null,
  "createdAt": "2026-11-26T15:00:00Z",
  "verifiedAt": "2026-11-27T10:00:00Z"
}
```

`type`: `Library` | `Church` | `CommunityCenter` | `ParksDept` | `PrivateHall` | `Other`

`verificationProof.type`: `EmailDomain` | `Website` | `StaffContact`

`status`: `PendingVerification` | `Verified` | `Paused` | `Suspended` | `Deactivated`

An EventSpace represents the venue. Its `addressId` points to an `Address` (see [Address Validation](address-validation.md)). Contact email and phone are never shown to students.

A reminder must be sent to the Host before deactivation. The system records when the reminder was sent and when deactivation is scheduled.

## HostMember object

```json
{
  "id": "mem_001",
  "eventSpaceId": "evt_001",
  "name": "Jordan Lee",
  "email": "jordan@maplecc.org",
  "emailVerified": true,
  "verificationMethod": "MagicLink",
  "phone": "+1-425-555-0123",
  "role": "Host",
  "termsVersion": "1.0",
  "termsAcceptedAt": "2026-11-26T15:00:00Z",
  "lastConfirmedAt": "2026-11-26T15:00:00Z",
  "status": "Active"
}
```

`role`: `Host` | `Co-Host`

`verificationMethod`: `MagicLink` | `EmailCode`

`status`: `Active` | `Removed`

A HostMember is a staff person who manages an Event Space.

During registration, a magic link or verification code is sent to the registered email address. The Host must complete verification before accessing listing management.

Passwords and verification secrets are handled by the sign-in provider and are not stored in this object.

## JoinRequest object

```json
{
  "id": "jr_001",
  "eventSpaceId": "evt_001",
  "requesterName": "Sam Rivera",
  "requesterEmail": "sam@maplecc.org",
  "roleAtVenue": "Front desk coordinator",
  "requestedRole": "Co-Host",
  "message": "I schedule rooms for the center.",
  "status": "Pending",
  "createdAt": "2026-11-26T15:00:00Z",
  "respondedAt": null,
  "respondedBy": null
}
```

`requestedRole`: `Co-Host`

`status`: `Pending` | `Approved` | `Declined` | `Escalated`

A new staff member sends a JoinRequest to the Host. If the Host does not respond within 7 days, the request is escalated to Admin.

## Space object

```json
{
  "id": "spc_001",
  "eventSpaceId": "evt_001",
  "name": "Community Room B",
  "type": "LibraryRoom",
  "isDefault": true,
  "description": "Quiet room with tables and a whiteboard.",
  "addressId": "addr_001",
  "capacity": 25,
  "limitations": [
    "No amplified sound",
    "Indoor activities only",
    "No open flames"
  ],
  "amenities": [
    "whiteboard",
    "wifi",
    "projector"
  ],
  "accessibility": "Wheelchair accessible",
  "rules": "No food. Adult must be present.",
  "requirementAttachments": [
    {
      "fileId": "file_001",
      "name": "Space Requirements.pdf",
      "fileType": "application/pdf",
      "uploadedAt": "2026-11-26T15:00:00Z"
    }
  ],
  "sitePhotos": [
    {
      "url": "https://example.com/photos/spc_001_1.jpg",
      "alt": "Front of the room",
      "isCover": true
    }
  ],
  "pricing": {
    "type": "Free",
    "amount": 0,
    "currency": "USD",
    "per": "hour",
    "details": ""
  },
  "minNoticeHours": 72,
  "withdrawalNoticeHours": 48,
  "withdrawalRequestedAt": null,
  "withdrawalEffectiveAt": null,
  "autoApprove": false,
  "status": "Live",
  "createdAt": "2026-11-26T15:00:00Z",
  "updatedAt": "2026-11-26T15:00:00Z"
}
```

`type`: `LibraryRoom` | `ChurchHall` | `ParkShelter` | `CommunityCenter` | `Other`

`pricing.type`: `Free` | `Discounted` | `Sponsored` | `Paid`

`status`: `Draft` | `PendingApproval` | `Live` | `Hidden`

`isDefault`: `true` | `false`

Pricing is informational only. The platform does not process payments. A `Free` space must have an amount of 0.

### Default Space

A default space is created during Host Registration.

- Set `isDefault` to `true`.
- Collect space details during registration.
- Include capacity, limitations, rules and pricing.
- Allow the Host to upload site photos and requirement attachments.
- Each Event Space must have exactly one default space.

### Additional Space

A Host or Co-Host can create additional spaces after registration.

- Set `isDefault` to `false`.
- Associate the space with the existing `eventSpaceId`.
- Collect the same required information as the default space.
- Submit each additional space for approval independently.

### Space Capacity and Limitations

`capacity` defines the maximum number of attendees allowed.

`limitations` contains restrictions associated with the space.

- Capacity must be a positive integer.
- Attendee count must not exceed capacity.
- Limitations must be displayed before submitting a booking.
- Capacity and applicable limitations must be checked during booking approval.

### Rules

The Rules section contains the conditions that must be followed when using the space.

### Requirement Attachments

Hosts can upload supporting documents containing space requirements, restrictions and usage instructions.

Each attachment stores its file ID, name, file type and upload timestamp.

### Site Photos

Hosts can upload up to 5 site photos. The photo with `isCover` set to `true` is displayed first.

### Withdrawal Notice Period

`withdrawalNoticeHours` specifies how much advance notice is required before a Host withdraws a space listing.

`withdrawalRequestedAt` records when the withdrawal was requested.

`withdrawalEffectiveAt` records when the withdrawal becomes effective.

The space status changes to `Hidden` when the notice period ends.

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
| Register a new host | Name, email, phone, Event Space details, contact person, address, proof, terms and default space details | Create `HostMember` with role `Host`, `EventSpace` with status `PendingVerification` and default `Space` with status `Draft` |
| Verify host | Registered email, magic link or verification code | Set `emailVerified` to true after successful verification |
| Verify Event Space | Verified Host and supporting verification proof | Set Event Space status to `Verified` and record `verifiedAt` |
| Join an existing Event Space | Member details, Event Space ID, requested role and message | Create `JoinRequest` with status `Pending` |
| Host responds to a join request | `JoinRequest` and Host role | Set request status and create a `Co-Host` member if approved |
| Create default space | Registration details, capacity, limitations, rules and pricing | Save `Space` with `isDefault` set to true |
| Add additional space | Member ID, role, Event Space ID and space details | Create `Space` with `isDefault` set to false and status `Draft` |
| Upload requirements | Space ID and supporting documents | Save file references in `requirementAttachments` |
| Upload site photos | Space ID, image files and cover selection | Save images in `sitePhotos` |
| Submit a space | Verified Event Space and completed required fields | Set status to `PendingApproval` and create an Admin case |
| Set availability | Space ID, start time, end time and availability type | Save `Availability` with `spaceId` |
| Browse spaces | Live spaces from verified Event Spaces, availability, capacity, limitations and confirmed bookings | None |
| Request a space | Space ID, initiative ID, start time, end time, purpose and attendee count | Validate capacity and limitations before creating a `Booking` with status `PendingReview` |
| Initiative review approved | Booking and initiative | Set status to `PendingHost` |
| Review a request | Booking details, initiative name, adult on site, capacity and limitations | None |
| Approve a request | Pending booking, member role, availability, capacity and limitations | Set status to `Confirmed` if the authorized Host or Co-Host approves and all requirements are satisfied |
| Decline a request | Pending booking, member role and Event Space ID | Set status to `Declined` if authorized |
| Request withdrawal | Space ID, withdrawal request time and notice period | Save `withdrawalRequestedAt` and calculate `withdrawalEffectiveAt` |
| Complete withdrawal | Withdrawal effective time | Set space status to `Hidden` |
| Send deactivation reminder | Host email and scheduled deactivation date | Send reminder and record `reminderSentAt` |
| Deactivate Event Space | Scheduled deactivation date and reminder confirmation | Set status to `Deactivated` after the reminder has been sent and the scheduled date has arrived |

## Relationships

- One `EventSpace` has many `HostMember` records.
- Each `EventSpace` must have at least one `Host`.
- An `EventSpace` can have multiple `Co-Host` members.
- One `EventSpace` has one `Address`.
- One `EventSpace` has exactly one default `Space`.
- One `EventSpace` can have multiple additional `Space` records.
- One `JoinRequest` belongs to one `EventSpace` and, once approved, creates one `HostMember`.
- One `Space` has one `Address`.
- One `Space` can have multiple requirement attachments.
- One `Space` can have up to five site photos.
- One `Space` can have multiple `Availability` and `Booking` records.
- Each `Booking` belongs to one `Space` and one `Initiative`.
