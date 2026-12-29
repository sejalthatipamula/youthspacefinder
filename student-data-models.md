# Student Data Models

[Student Workflow](student-workflow.md) · [Initiative Registration](initiative-registration.md) · [All Data Models](data-models.md)

## Student

```json
{
  "id": "stu_001",
  "firstName": "Aria",
  "lastName": "Patel",
  "email": "aria@example.com",
  "signInMethod": "Google",
  "dateOfBirth": "2011-04-12",
  "school": "Jackson High School",
  "zip": "98012",
  "status": "Active",
  "noShowCount": 0,
  "createdAt": "2026-11-26T10:00:00Z"
}
```

`signInMethod`: `Google` | `Microsoft` | `MagicLink`. Passwords aren't stored.
`status`: `PendingGuardian` | `Active` | `Paused` | `Suspended`

## GuardianConsent

```json
{
  "id": "gc_001",
  "studentId": "stu_001",
  "guardianName": "Priya Patel",
  "guardianEmail": "priya@example.com",
  "guardianPhone": "+1-425-555-0100",
  "status": "Approved",
  "approvedAt": "2026-11-26T12:00:00Z"
}
```

`status`: `Pending` | `Approved` | `Revoked`

## Initiative

The student group that requests spaces. Registration rules are in [initiative-registration.md](initiative-registration.md).

```json
{
  "id": "ini_001",
  "name": "Mill Creek Math Circle",
  "type": "SchoolClub",
  "mission": "Free weekly peer tutoring so middle schoolers build confidence in math.",
  "category": "Education",
  "focusArea": "Middle school math",
  "leadStudentId": "stu_001",
  "coLeadStudentIds": ["stu_002"],
  "reviewerId": "rev_001",
  "expectedGroupSize": 15,
  "homeZip": "98012",
  "typeDescription": null,
  "schoolDetails": { "schoolName": "Jackson High School", "advisorName": "Anil Rao", "advisorEmail": "arao@school.edu" },
  "nonprofitDetails": null,
  "publishEventAds": true,
  "approvedAt": "2026-09-10T17:00:00Z",
  "renewalDueAt": "2027-08-31",
  "status": "Approved"
}
```

`type`: `SchoolClub` | `StudentNonprofit` | `IndependentInitiative` | `Other`. `typeDescription` is required for `Other`.
`category`: `Education` | `Service` | `Arts` | `STEM` | `Sports` | `Cultural` | `Other`
`publishEventAds`: `true` (Yes) | `false` (No)
`status`: `Draft` | `PendingReviewerReview` | `PendingAdminReview` | `Approved` | `ChangesRequested` | `Rejected` | `RenewalDue` | `Archived`

For a `SchoolClub`, `reviewerId` is the club advisor named in `schoolDetails`. There's no participant age field, since there's no age limit for participants.

`nonprofitDetails` (for `StudentNonprofit` only): `{ "legalName": "...", "ein": "123456789", "website": "..." }`

No fundraising, budget, or donation fields. Raising funds is out of scope.

## CoLeadInvite

Created when the lead invites a co-lead by email.

```json
{
  "id": "cli_001",
  "initiativeId": "ini_001",
  "invitedByStudentId": "stu_001",
  "inviteeEmail": "sam@example.com",
  "studentId": "stu_002",
  "status": "Accepted",
  "sentAt": "2026-09-01T12:00:00Z",
  "expiresAt": "2026-09-08T12:00:00Z"
}
```

`status`: `Sent` | `Accepted` | `Declined` | `Expired` | `Revoked`. The co-lead must sign in with an account that has `inviteeEmail`.

## EventAd

An ad for a confirmed event. Only initiatives with `publishEventAds` set to `true` can publish one.

```json
{
  "id": "ad_001",
  "bookingId": "bkg_001",
  "initiativeId": "ini_001",
  "title": "Free Math Help Night",
  "description": "Drop-in tutoring for grades 6-8",
  "openToPublic": true,
  "status": "Published"
}
```

`status`: `Published` | `Unpublished`. Shows the initiative name, title, date, and venue only, with no student names, ages, or schools.

## Booking (student-facing fields)

```json
{
  "id": "bkg_001",
  "spaceId": "spc_001",
  "initiativeId": "ini_001",
  "requestedByStudentId": "stu_001",
  "start": "2026-12-05T16:00:00-08:00",
  "end": "2026-12-05T18:00:00-08:00",
  "purpose": "Math tutoring session",
  "attendeeCount": 12,
  "adultOnSite": { "name": "Mr. Rao", "phone": "+1-425-555-0111" },
  "equipment": ["whiteboard"],
  "status": "PendingReview",
  "statusHistory": [
    { "status": "PendingReview", "by": "stu_001", "at": "2026-11-26T14:00:00Z" }
  ]
}
```

## CheckIn and Review

```json
{ "id": "chk_001", "bookingId": "bkg_001", "studentId": "stu_001", "at": "2026-12-05T16:02:00-08:00" }
```

```json
{ "id": "rvw_001", "bookingId": "bkg_001", "spaceId": "spc_001", "rating": 5, "comment": "Quiet and clean" }
```

## Relationships

- One `Student` can lead or co-lead any number of `Initiative` records.
- One `Initiative` can have up to 5 co-leads, each joined through a `CoLeadInvite`.
- Each `Initiative` has one `Reviewer`.
- One `Initiative` can have many `Booking` records.
- Each `Booking` can have one `CheckIn`, one `Review`, and one `EventAd`.
