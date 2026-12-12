# Initiative Registration

[Student Workflow](student-workflow.md) · [Student Data Models](student-data-models.md) · [All Data Models](data-models.md)

An `Initiative` is the student group that requests spaces. A student account identifies a person. An initiative identifies the group, its purpose, and its adult sponsor. A student must belong to an `Approved` initiative before requesting a space.

> **Draft for review.** The meeting referenced an "updated Initiative Registration Model" that isn't in the repo yet. This spec is a proposal based on the project goal. Replace or adjust it to match the agreed model.

## Initiative types

The project goal names both student organizations and independent student initiatives, so registration supports three types.

| Type | Example | Extra information required |
| --- | --- | --- |
| `SchoolClub` | Jackson High Robotics Club | School name and faculty advisor |
| `StudentNonprofit` | A student-run 501(c)(3) | Legal name, EIN (optional), website |
| `IndependentInitiative` | A group of friends running a park cleanup | Nothing extra. The adult sponsor (Reviewer) carries more weight. |

## What changes from the current Student Workflow

| Before | After |
| --- | --- |
| A single initiative form with title, description, category, group size, and reviewer email | A step-by-step registration with an initiative type, a mission statement, and type-specific details |
| No organization details | School or nonprofit details depending on type |
| No visibility setting | Initiative chooses whether its events can be shown publicly (supports "promote student-led events") |
| A student re-enters details for every new initiative | A student can register several initiatives and reuse their profile |
| No renewal | Initiatives renew once a year (each school year), with the reviewer confirming |

Fundraising details, budgets, and donation links are **not** collected. They are out of scope.

## Registration steps

```mermaid
flowchart TD
    A["Student selects Register an initiative"]
    B["Choose type: SchoolClub, StudentNonprofit, or IndependentInitiative"]
    C["Enter basics: name, mission, category, focus area"]
    D["Enter type-specific details"]
    E["Add co-leads (optional) and the Reviewer (email or sponsor code)"]
    F["Choose event visibility"]
    G["Submit: status PendingReview"]
    S["Reviewer accepts sponsorship"]
    H{"Reviewer decision"}
    I["Approved: can request spaces"]
    J["ChangesRequested: student edits and resubmits"]
    K["Rejected"]

    A --> B --> C --> D --> E --> F --> G --> S --> H
    H -->|Approve| I
    H -->|Request changes| J --> G
    H -->|Reject| K
```

## Information required

| Field | Required | Validation |
| --- | --- | --- |
| Name | Yes | 3–80 characters. Must be unique within the same city or ZIP. |
| Type | Yes | One of the three types |
| Mission statement | Yes | 20–500 characters |
| Category | Yes | `Education`, `Service`, `Arts`, `STEM`, `Sports`, `Cultural`, `Other` |
| Focus area | No | Free text, such as "middle school math" |
| Expected group size | Yes | 1–500 |
| Age range of participants | Yes | Ages 5–19 |
| Lead student | Yes | The signed-in student, who must be `Active` |
| Co-leads | No | Up to 5. Each must have an `Active` student account. |
| Reviewer | Yes | Reviewer's email or a sponsor code. Can't be the lead's own email, a guardian's email, or a member's email. See [reviewer-registration.md](reviewer-registration.md) for who can be a reviewer for each type. |
| School name and faculty advisor | `SchoolClub` only | Advisor email should match the school's domain when possible |
| Legal name, EIN, website | `StudentNonprofit` only | EIN must be 9 digits if provided |
| Event visibility | Yes | `Public` (events listed on the public page) or `Private` |
| Home city or ZIP | Yes | 5-digit US ZIP |

## Rules

- The initiative stays `PendingReview` until its reviewer accepts sponsorship and approves it. If the invite expires after 7 days, the student is asked to name another reviewer.

- A student can lead up to 3 active initiatives.
- Duplicate names in the same ZIP are flagged so the student can join the existing initiative instead.
- Initiatives expire every year on August 31 and move to `RenewalDue`. The lead confirms the details and the reviewer re-approves. Future requests are paused until renewal.
- Editing the type, mission, or reviewer sends the initiative back to `PendingReview`. Other edits don't.

## Statuses

`Draft` → `PendingReview` → `Approved` | `ChangesRequested` | `Rejected`; `Approved` → `RenewalDue` → `Approved`; any → `Archived`
