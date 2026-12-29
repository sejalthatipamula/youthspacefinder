# Student Workflow

[Student Data Models](student-data-models.md) · [Initiative Registration](initiative-registration.md) · [All Data Models](data-models.md)

A `Student` leads or co-leads an initiative, such as a school club, a student nonprofit, an independent project, or another kind of youth group. They use the platform to find and request community spaces. The initiative stays responsible for its own event planning and execution. Raising funds is out of scope: the platform doesn't raise, collect, or manage money for initiatives. It only helps them find a space.

```mermaid
flowchart TD
    A["Student creates an account"]
    B{"Under 18?"}
    C["Guardian approves by email"]
    D["Student registers an Initiative or joins one"]
    E["Reviewer, then Admin, approves the Initiative"]
    F["Student searches the space directory"]
    G["Student requests a time slot"]
    H["Reviewer approves the request"]
    I["Host approves the request"]
    J["Event ad is published (if ad publishing is Yes)"]
    K["Session happens and student checks in"]
    L["Student leaves feedback"]

    A --> B
    B -->|Yes| C --> D
    B -->|No| D
    D --> E --> F --> G --> H --> I --> J --> K --> L
```

## 1. Onboarding

Onboarding has two parts. The **student account** identifies the person. The **initiative** identifies the group that requests spaces.

1. Student signs in with Google, Microsoft, or an email magic link. See [Co-lead sign-in](initiative-registration.md#co-lead-sign-in). The platform doesn't store passwords.
2. Student enters profile details: name, date of birth, school (optional for independent initiatives), and ZIP.
3. If the student is under 18, the app emails their guardian. The account stays `PendingGuardian` until the guardian approves.
4. The account becomes `Active`.
5. The student registers a new initiative or accepts an invite to co-lead an existing one. See [initiative-registration.md](initiative-registration.md).
6. The initiative goes through Reviewer review, then Admin review. Once it's `Approved`, the student can request spaces.

Students under 13 aren't supported in version 1. Supporting them would require verifiable parental consent under COPPA.

## 2. Information the student provides

| When | Information |
| --- | --- |
| Account sign-up | Sign-in method (Google, Microsoft, or email magic link), name, email, date of birth, school (optional), ZIP |
| Guardian consent (under 18) | Guardian name, guardian email, guardian phone |
| Initiative registration | Type (`SchoolClub`, `StudentNonprofit`, `IndependentInitiative`, `Other`), name, mission, category, group size, the Reviewer (the club advisor for a `SchoolClub`, otherwise the Reviewer's email), co-lead emails, type-specific details, and whether to publish event ads (Yes or No). There's no age limit for participants. See [initiative-registration.md](initiative-registration.md). |
| Space request | Space, date, start and end time, session purpose, attendee count, adult on site, and any equipment needed |
| Event ad (optional) | Ad title, short description, and whether the event is open to the public |

The platform does **not** collect fundraising goals, budgets, donation links, or payment details.

## 3. Actions

- Register, edit, renew, and archive initiatives
- Invite co-leads by email, or accept an invite to an existing initiative
- Search the space directory by location, date, capacity, space type, pricing type (Free, Discounted, Sponsored, Paid), amenities, and accessibility
- Request a space, edit it before review, or cancel it
- See request status and messages from the host or reviewer
- Publish an ad for a confirmed event on the public events page (only if the initiative's ad publishing is Yes)
- Check in at the start of a session
- Leave a rating and feedback for the space
- Report a problem with a space or host, which creates a `Case` for Admin

## 4. Rules and permissions

- The student must have an `Active` account. Under-18 accounts need guardian approval.
- The student must be the lead or a co-lead of an `Approved` initiative to request a space. Initiatives in `RenewalDue` can't make new requests.
- Every request needs a named adult (the Reviewer or someone they assign) present on site.
- Attendee count can't exceed the space's capacity.
- The requested time must fall inside the space's open `Availability`, can't overlap a `Confirmed` request, and must respect the space's minimum notice and maximum length.
- At most 3 pending requests per initiative at a time.
- A student can cancel without penalty up to 24 hours before the session. Three no-shows lead to a temporary pause on new requests.
- For `Paid` or `Discounted` spaces, the initiative pays the host directly. The platform isn't involved.
- Students can't see other students' personal details. Hosts only see the initiative name, type, and mission, the lead's first name, and the adult on site.
- Event ads never show students' full names, ages, or schools. They show only the initiative name, event title, date, and venue.

## 5. How actions move through the system

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> PendingReview: Student submits
    PendingReview --> PendingHost: Reviewer approves
    PendingReview --> Declined: Reviewer declines
    PendingHost --> Confirmed: Host approves
    PendingHost --> Declined: Host declines
    PendingReview --> Cancelled: Student cancels
    PendingHost --> Cancelled: Student cancels
    Confirmed --> Cancelled: Student or host cancels
    Confirmed --> Completed: Session ends with check-in
    Confirmed --> NoShow: No check-in
    Completed --> [*]
```

Each status change notifies the student, the reviewer, and (from `PendingHost` onward) the host. When a request is `Confirmed` and the initiative's ad publishing is Yes, the student can publish an event ad. Cancelling removes the ad.

## 6. Data used at each step

| Step | Data used | Data saved or updated |
| --- | --- | --- |
| Sign up | Sign-in identity (Google, Microsoft, or magic link), name, date of birth, ZIP | Create `Student` with status `PendingGuardian` or `Active` |
| Guardian consent | Guardian contact and consent token | Create `GuardianConsent` and set `Student.status` to `Active` |
| Register an initiative | Initiative details, Reviewer (or club advisor) email, co-lead emails | Create `Initiative` with status `PendingReviewerReview`, a `ReviewerInvite`, and a `CoLeadInvite` for each co-lead |
| Search spaces | Filters, `Space`, `Availability`, `Booking` (confirmed only) | None |
| Request a space | Space ID, initiative ID, times, purpose, attendee count, adult on site | Create `Booking` with status `PendingReview` |
| Publish an event ad | Confirmed booking, ad title and description | Create `EventAd` |
| Cancel | Booking ID and reason | Set `Booking.status` to `Cancelled` and unpublish any `EventAd` |
| Check in | Booking ID, time | Create `CheckIn` |
| Feedback | Booking ID, rating, comment | Create `Review` |
| Report a problem | Reason and linked records | Create `Case` with status `Open` |
