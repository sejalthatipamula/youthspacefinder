# Initiative Registration

[Student Workflow](student-workflow.md) · [Student Data Models](student-data-models.md) · [Reviewer Registration](reviewer-registration.md) · [All Data Models](data-models.md)

An `Initiative` is the student group that requests spaces. A student account identifies a person. An initiative identifies the group, its purpose, and the adult Reviewer responsible for it. A student must belong to an `Approved` initiative before requesting a space.

**Out of scope:** Youth Space Finder doesn't raise funds, collect donations, run fundraising campaigns, distribute grants, or manage initiative budgets. Registration doesn't collect fundraising goals, budgets, donation links, or payment details. Initiatives can fundraise on their own, outside the platform.

## Initiative types

| Type | Example | Extra information required | Reviewer |
| --- | --- | --- | --- |
| `SchoolClub` | Jackson High Robotics Club | School name and club advisor's name and email | **Must be the club advisor.** The advisor email entered here becomes the Reviewer. |
| `StudentNonprofit` | A student-run 501(c)(3) | Legal name, EIN (optional), website | An adult board member or director, an adult mentor, or a teacher who advises the nonprofit |
| `IndependentInitiative` | A group of friends running a park cleanup | Nothing extra | A trusted adult with a role that can be checked, such as a teacher, coach, librarian, or mentor |
| `Other` | A youth group at a place of worship, or a scout troop project | A short description of what kind of group it is (10–200 characters) | A trusted adult connected to the group, such as its leader or coordinator |

Full rules on who can be a Reviewer are in [reviewer-registration.md](reviewer-registration.md).

## Registration steps

```mermaid
flowchart TD
    A["Student selects Register an initiative"]
    B["Choose type: SchoolClub, StudentNonprofit, IndependentInitiative, or Other"]
    C["Enter basics: name, mission, category, focus area"]
    D["Enter type-specific details"]
    E{"SchoolClub?"}
    E1["Club advisor becomes the Reviewer"]
    E2["Enter the Reviewer's email"]
    F["Invite co-leads (optional)"]
    G["Choose whether to publish event ads (Yes or No)"]
    H["Submit: PendingReviewerReview"]
    I{"Reviewer decision"}
    J["PendingAdminReview"]
    K{"Admin decision"}
    L["Approved: can request spaces"]
    M["ChangesRequested: student edits and resubmits"]
    N["Rejected"]

    A --> B --> C --> D --> E
    E -->|Yes| E1 --> F
    E -->|No| E2 --> F
    F --> G --> H --> I
    I -->|Approve| J --> K
    I -->|Request changes| M --> H
    I -->|Reject| N
    K -->|Approve| L
    K -->|Request changes| M
    K -->|Reject| N
```

## Information required

| Field | Required | Validation |
| --- | --- | --- |
| Name | Yes | 3–80 characters. Duplicate names in the same ZIP are flagged so the student can join the existing initiative instead. |
| Type | Yes | `SchoolClub`, `StudentNonprofit`, `IndependentInitiative`, or `Other` |
| Type description | `Other` only | 10–200 characters |
| Mission statement | Yes | 20–500 characters |
| Category | Yes | `Education`, `Service`, `Arts`, `STEM`, `Sports`, `Cultural`, `Other` |
| Focus area | No | Free text, such as "middle school math" |
| Expected group size | Yes | 1–500 |
| Lead student | Yes | The signed-in student, whose account must be `Active` |
| Co-leads | No | Up to 5, invited by email. See [Co-lead sign-in](#co-lead-sign-in). |
| School name and club advisor | `SchoolClub` only | Advisor name and email. Advisor email should match the school's domain when possible. |
| Legal name, EIN, website | `StudentNonprofit` only | EIN must be 9 digits if provided |
| Reviewer email | All types except `SchoolClub` | Valid email. Can't be the lead's own email, a guardian's email, or a member's email. |
| Publish event ads | Yes | `Yes` or `No`. **Yes** lets the initiative publish ads for its confirmed events on the public events page. **No** keeps its events off public listings. |
| Home city or ZIP | Yes | 5-digit US ZIP |

There's **no age limit for participants**. The initiative's events can be open to any age. Student account rules, such as guardian consent for students under 18, still apply to leads and co-leads.

## Co-lead sign-in

Co-leads are students who help run the initiative. Each co-lead has their own student account, and accounts are never shared.

**Sign-in methods,** for all students including leads and co-leads:

| Method | Notes |
| --- | --- |
| Google sign-in | Works with school Google Workspace accounts and personal Google accounts |
| Microsoft sign-in | Works with school Microsoft 365 accounts and personal Microsoft accounts |
| Email magic link | For students without a Google or Microsoft account. A one-time sign-in link is sent by email and expires in 15 minutes. |

Passwords aren't stored by the platform. Sign-in is handled by the identity provider or the magic-link service.

**Invite flow:**

```mermaid
flowchart TD
    A["Lead enters the co-lead's email"]
    B["Co-lead gets an invite email (valid 7 days)"]
    C{"Has a student account?"}
    D["Sign in with Google, Microsoft, or a magic link"]
    E["Quick sign-up with the same methods"]
    F{"Under 18?"}
    G["Guardian approves by email"]
    H["Co-lead accepts the invite"]
    I["Added to the initiative"]

    A --> B --> C
    C -->|Yes| D --> H
    C -->|No| E --> F
    F -->|Yes| G --> H
    F -->|No| H
    H --> I
```

**Rules:**
- The invite is linked to the email it was sent to. The co-lead must sign in with an account that has that email. If they use a different email, the lead re-sends the invite to it.
- A co-lead under 18 must have guardian approval before joining.
- Co-leads can request spaces, edit the initiative's details, and see its requests. Only the lead can change the type, the Reviewer, or the co-lead list, or archive the initiative.
- The lead can remove a co-lead at any time. A co-lead can leave at any time.
- If the lead leaves, they must hand the lead role to a co-lead first.

## Statuses

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> PendingReviewerReview: Student submits
    PendingReviewerReview --> PendingAdminReview: Reviewer approves
    PendingReviewerReview --> ChangesRequested: Reviewer requests changes
    PendingReviewerReview --> Rejected: Reviewer rejects
    PendingAdminReview --> Approved: Admin approves
    PendingAdminReview --> ChangesRequested: Admin requests changes
    PendingAdminReview --> Rejected: Admin rejects
    ChangesRequested --> PendingReviewerReview: Student resubmits
    Approved --> RenewalDue: August 31 each year
    RenewalDue --> PendingReviewerReview: Lead confirms details
    Approved --> Archived: Lead archives
```

| Status | Meaning |
| --- | --- |
| `Draft` | Started but not submitted |
| `PendingReviewerReview` | Waiting for the Reviewer to approve, request changes, or reject |
| `PendingAdminReview` | The Reviewer approved it, and it's waiting for Admin to check it. This creates an Admin `Case` of type `InitiativeReview`. |
| `Approved` | Can request spaces |
| `ChangesRequested` | The Reviewer or Admin asked for edits |
| `Rejected` | Not approved. The student is told the reason. |
| `RenewalDue` | The yearly renewal is due. New space requests are paused until it's approved again. |
| `Archived` | No longer active |

## Rules

- The Reviewer has 7 days to respond. If they don't, the student is asked to name another Reviewer. For a `SchoolClub`, that's another advisor at the school.
- Admin should decide within 5 days of `PendingAdminReview`.
- Initiatives move to `RenewalDue` every year on August 31. The lead confirms the details, and the initiative goes through Reviewer and Admin review again.
- Editing the type, mission, or Reviewer sends the initiative back to `PendingReviewerReview`. Other edits don't.
- A student can lead or co-lead any number of initiatives.
