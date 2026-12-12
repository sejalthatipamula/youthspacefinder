# Reviewer Data Models

[Reviewer Workflow](reviewer-workflow.md) · [Reviewer Registration](reviewer-registration.md) · [All Data Models](data-models.md)

## Reviewer

```json
{
  "id": "rev_001",
  "name": "Anil Rao",
  "email": "arao@school.edu",
  "phone": "+1-425-555-0111",
  "role": "FacultyAdvisor",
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
  "sponsorCode": "RAO-4821",
  "maxActiveInitiatives": 10,
  "status": "Verified"
}
```

`role`: `FacultyAdvisor` | `Teacher` | `SchoolStaff` | `Coach` | `Librarian` | `FaithLeader` | `NonprofitBoardMember` | `CommunityStaff` | `Mentor` | `Other`
`verification.method`: `SchoolEmailDomain` | `OrgEmailDomain` | `PublicListing` | `Reference` | `Letter`
`status`: `PendingVerification` | `Verified` | `Rejected` | `ReverificationDue` | `Suspended`

`verifiedByAdminId` is null when the school email domain verified the reviewer automatically. `sponsorCode` is issued only after verification.

## SponsorInvite

The request for a reviewer to sponsor one initiative. It's created from an email invite or a sponsor code.

```json
{
  "id": "inv_001",
  "initiativeId": "ini_001",
  "invitedByStudentId": "stu_001",
  "reviewerEmail": "arao@school.edu",
  "reviewerId": "rev_001",
  "source": "Email",
  "conflictAttestedAt": "2026-09-02T15:00:00Z",
  "conflictCheck": "Pass",
  "status": "Accepted",
  "sentAt": "2026-09-01T12:00:00Z",
  "expiresAt": "2026-09-08T12:00:00Z"
}
```

`source`: `Email` | `SponsorCode`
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

- One `Reviewer` can sponsor many `Initiative` records (default maximum 10 active).
- Each `Initiative` has one accepted `SponsorInvite` for its current reviewer.
- Each `ReviewDecision` belongs to one `Reviewer` and points to one `Initiative` or `Booking`.
- One `Initiative` can have several `StandingApproval` records.
