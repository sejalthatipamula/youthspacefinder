# Host Data Models

[Host Workflow](host-workflow.md) · [Host Registration](host-registration.md) · [Host Space Listing](host-space-listing.md) · [All Data Models](data-models.md)

The host model is split so several staff can manage one venue and returning hosts can join an existing organization.

## HostOrganization

The venue. It owns spaces.

```json
{
  "id": "horg_001",
  "name": "Maple Community Center",
  "type": "CommunityCenter",
  "addressId": "addr_001",
  "website": "https://maplecc.org",
  "emailDomain": "maplecc.org",
  "proofOfAuthority": { "method": "OrgEmailDomain", "verifiedByAdminId": "adm_001" },
  "allowDomainAutoJoin": true,
  "status": "Verified",
  "lastActiveAt": "2026-12-10T18:00:00Z"
}
```

`type`: `Library` | `Church` | `CommunityCenter` | `School` | `ParkDepartment` | `PrivateHall` | `Business` | `Other`
`status`: `PendingVerification` | `Verified` | `Rejected` | `Inactive` | `Suspended`

## HostMember

A person who manages spaces for an organization. Replaces the earlier `Host` object.

```json
{
  "id": "hmem_001",
  "hostOrganizationId": "horg_001",
  "name": "Jordan Lee",
  "email": "jordan@maplecc.org",
  "phone": "+1-425-555-0123",
  "title": "Facilities coordinator",
  "role": "Owner",
  "status": "Active",
  "termsAcceptedAt": "2026-12-01T09:00:00Z"
}
```

`role`: `Owner` | `Manager` | `Viewer`
`status`: `Invited` | `PendingApproval` | `Active` | `Removed`

## JoinRequest

Created when a returning host asks to join an existing organization.

```json
{
  "id": "jr_001",
  "hostOrganizationId": "horg_001",
  "requestedByMemberId": "hmem_002",
  "requestedRole": "Manager",
  "status": "Pending",
  "decidedBy": null,
  "createdAt": "2026-12-12T09:00:00Z"
}
```

`status`: `Pending` | `Approved` | `Declined` | `Escalated` (sent to Admin after 5 days with no response)

## Space

```json
{
  "id": "spc_001",
  "hostOrganizationId": "horg_001",
  "name": "Community Room B",
  "type": "MeetingRoom",
  "description": "Bright room with tables for up to 25.",
  "addressId": "addr_001",
  "entryNotes": "Use the side entrance on 2nd St",
  "capacity": 25,
  "layouts": ["Classroom", "RoundTables"],
  "amenities": ["Wifi", "Whiteboard", "Projector"],
  "accessibility": { "wheelchairAccessible": true, "notes": "Elevator to 2nd floor" },
  "pricing": { "type": "Sponsored", "note": "Free for student groups", "sponsorName": "Mill Creek Rotary" },
  "rules": "No food. Adult must be present. Leave room as found.",
  "insuranceRequired": false,
  "photos": ["https://.../room-b-1.jpg"],
  "minNoticeHours": 72,
  "maxRequestHours": 4,
  "autoApprove": false,
  "status": "Live"
}
```

`pricing.type`: `Free` | `Discounted` | `Sponsored` | `Paid`. Pricing is informational only. The platform doesn't process payments.
`status`: `Draft` | `PendingApproval` | `Live` | `Paused` | `Hidden`

## Availability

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

The `Address` model is in [address-validation.md](address-validation.md).

## Data used at each step

| Step | Data used | Data saved or updated |
| --- | --- | --- |
| New host registers | Contact details, organization details, address, proof of authority | Create `HostOrganization` (`PendingVerification`), `HostMember` (`Owner`, `Active`), and `Address` |
| Returning host joins an organization | Member details and matched organization | Create `HostMember` (`PendingApproval`) and `JoinRequest` |
| Owner approves a join | `JoinRequest` | Set `JoinRequest` to `Approved` and `HostMember` to `Active` |
| List a space | Space details, pricing, photos, address | Create `Space` (`PendingApproval` for the first listing, otherwise `Live`) |
| Set availability | Space ID, times, open or blocked | Save `Availability` |
| Browse spaces | Live spaces, availability, confirmed requests | None |
| Request a space | Space ID, initiative ID, times, purpose, attendee count | Create `Booking` with status `PendingReview` |
| Reviewer approves | Booking and initiative | Set status to `PendingHost` |
| Review a request | Booking details, initiative name and mission, adult on site | None |
| Approve a request | `PendingHost` booking, member's organization and role, availability | Set status to `Confirmed` if the time is still open |
| Decline a request | `PendingHost` booking | Set status to `Declined` |

## Relationships

- One `HostOrganization` has many `HostMember`, `Space`, and `JoinRequest` records, and one `Address`.
- One `Space` has one `Address` (the organization's or its own) and many `Availability` and `Booking` records.
- Each `Booking` belongs to one `Space` and one `Initiative`.
