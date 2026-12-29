# Reviewer Data Models

[Reviewer Workflow](reviewer-workflow.md) · [Reviewer Registration](reviewer-registration.md) · [All Data Models](data-models.md)

## Reviewer

```json
{
  "id": "rev_001",
  "name": "Anil Rao",
  "email": "arao@school.edu",
  "phone": "+1-425-555-0111",
  "role": "ClubAdvisor",
  "affiliation": "Jackson High School",
  "affiliationWebsite": "https://jhs.example.edu",
  "ageConfirmed18Plus": true,
  "conductPolicyAcceptedAt": "2026-09-01T16:00:00Z",
  "verification": {
    "method": "SchoolEmailDomain",
    "evidence": "school.edu",
    "backgroundCheckConfirmed": true,
    "verifiedByAdminId": null,
    "verifiedAt": "2026-09-01T16:05:00Z",
    "expiresAt": "2028-09-01"
  },
  "maxActiveInitiatives": 10,
  "status": "Verified",
  "statusReason": null,
  "lastActiveAt": "2026-12-10T18:00:00Z"
}
```

`role`: `ClubAdvisor` | `Teacher` | `SchoolStaff` | `Coach` | `Librarian` | `FaithLeader` | `NonprofitBoardMember` | `CommunityStaff` | `Mentor` | `Other`
`verification.method`: `SchoolEmailDomain` | `OrgEmailDomain` | `PublicListing` | `Reference` | `Letter`
`status`: `PendingVerification` | `WaitingForInfo` | `Verified` | `Rejected` | `ReverificationDue` | `Inactive` | `Suspended`. Each status is defined in [reviewer-registration.md](reviewer-registration.md#reviewer-profile-status).

`verifiedByAdminId` is null when the school email domain verified the reviewer automatically. `statusReason` holds the reason for `WaitingForInfo`, `Rejected`, `Inactive`, or `Suspended`. `lastActiveAt` drives the 12-month inactivity rule.

## ReviewerInvite

The request for a reviewer to take on one initiative. It's created when a student names the reviewer at registration. For a `SchoolClub`, the club advisor's email is used.

```json
{
  "id": "inv_001",
  "initiativeId": "ini_001",
  "invitedByStudentId": "stu_001",
  "reviewerEmail": "arao@school.edu",
  "reviewerId": "rev_001",
  "conflictAttestedAt": "2026-09-02T15:00:00Z",
  "conflictCheck": "Pass",
  "status": "Accepted",
  "sentAt": "2026-09-01T12:00:00Z",
  "expiresAt": "2026-09-08T12:00:00Z"
}
```

`conflictCheck`: `Pass` | `GuardianMatch` | `MemberMatch`
`status`: `Sent` | `Accepted` | `Declined` | `Expired` | `Blocked`

## ReviewDecision

```json
{
  "id": "rd_001",
  "reviewerId": "rev_001",
  "targetType": "Booking",
  "targetId": "bkg_001",
  "decision": "Approved",
  "reason": "Supervised by me on site",
  "at": "2026-11-26T18:00:00Z"
}
```

`targetType`: `Initiative` | `Booking`
`decision`: `Approved` | `ChangesRequested` | `Rejected` | `Declined`

## StandingApproval

Lets repeat sessions skip reviewer review.

```json
{
  "id": "sa_001",
  "reviewerId": "rev_001",
  "initiativeId": "ini_001",
  "spaceId": "spc_001",
  "pattern": "WEEKLY;TU;16:00-18:00",
  "validUntil": "2027-06-15",
  "active": true
}
```

## Relationships

- One `Reviewer` can be the Reviewer for many `Initiative` records (default maximum 10 active).
- Each `Initiative` has one accepted `ReviewerInvite` for its current reviewer.
- Each `ReviewDecision` belongs to one `Reviewer` and points to one `Initiative` or `Booking`.
- One `Initiative` can have several `StandingApproval` records.
