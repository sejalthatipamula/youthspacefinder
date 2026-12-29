# Reviewer Registration

[Reviewer Workflow](reviewer-workflow.md) · [Reviewer Data Models](reviewer-data-models.md) · [Initiative Registration](initiative-registration.md)

A Reviewer is the trusted adult responsible for an initiative. Every initiative needs one before it can request spaces. Reviewers are the platform's main safety check for minors, so registration verifies who they are, confirms they're 18 or older, and checks for conflicts of interest before they take on an initiative.

Registration has three parts:
1. **Account:** create the reviewer's account
2. **Verification:** Admin confirms the reviewer's affiliation
3. **Accept the review request:** the reviewer agrees to be the Reviewer for a specific initiative

## Who can be a Reviewer

| Initiative type | Reviewer |
| --- | --- |
| `SchoolClub` | **The club advisor.** The student enters the advisor's name and email at registration, and the advisor is invited automatically. |
| `StudentNonprofit` | An adult board member or director, an adult mentor, or a teacher who advises the nonprofit |
| `IndependentInitiative` | A trusted adult with a role that can be checked, such as a teacher, coach, librarian, youth pastor, scout leader, community center staff member, or mentor |
| `Other` | A trusted adult connected to the group, such as its leader or coordinator |

**Who can't be a Reviewer:**
- Anyone under 18
- The lead student or any member of the initiative
- The lead student's own parent or guardian

> **Open for team decision:** whether a co-lead's parent can be the Reviewer for an `IndependentInitiative` or `Other` initiative.

## How a reviewer is invited

A student names the reviewer when registering an initiative. For a `SchoolClub`, that's the club advisor. For every other type, it's the Reviewer's email. The reviewer gets an email with the initiative's name, type, mission, and the lead student's first name, plus a link to accept or decline.

```mermaid
flowchart TD
    A["Student registers an initiative and names the reviewer"]
    B["Reviewer gets an invite email"]
    C{"Has a verified account?"}
    D["Sign in (returning reviewer)"]
    E["Create account (new reviewer)"]
    F["Admin verifies"]
    G["Accept the review request"]

    A --> B --> C
    C -->|Yes| D --> G
    C -->|No| E --> F --> G
```

Adults can also sign up as reviewers before any student invites them, such as a teacher who expects to advise several clubs. They go through account creation and verification the same way. When a student later names their email, they only need to accept the request.

## Part 1: Account

Reviewers sign in with Google, Microsoft, or an email magic link, the same as students. The platform doesn't store passwords.

| Field | Required | Validation |
| --- | --- | --- |
| Full name | Yes | 2–80 characters |
| Email | Yes | Verified at sign-in. A work email, such as a school or organization domain, speeds up verification. |
| Phone | Yes | Valid US phone number. Used for on-site contact. |
| Role | Yes | `ClubAdvisor`, `Teacher`, `SchoolStaff`, `Coach`, `Librarian`, `FaithLeader`, `NonprofitBoardMember`, `CommunityStaff`, `Mentor`, `Other` |
| Affiliation | Yes | Name of the school or organization |
| Affiliation website | No | Valid URL |
| Age confirmation | Yes | Must confirm they're 18 or older |
| Code of conduct and youth-safety policy | Yes | Accepted, with a timestamp |

The profile starts as `PendingVerification`.

## Part 2: Verification

Admin verifies the reviewer once per account. The method depends on the evidence the reviewer provides.

| Method | Evidence | Result |
| --- | --- | --- |
| `SchoolEmailDomain` | Verified email at a known school domain | Automatic `Verified`, no Admin step |
| `OrgEmailDomain` | Verified email at the nonprofit's or organization's domain | Admin confirms the domain belongs to the organization |
| `PublicListing` | A link to a staff page, board list, or team roster that shows their name | Admin checks the page |
| `Reference` | Name and email of a reference at the affiliation | Admin emails the reference to confirm |
| `Letter` | An uploaded letter on the organization's letterhead | Admin reviews it |

- Admin should decide within 5 days. Each verification creates an Admin `Case` of type `ReviewerVerification`.
- If the affiliation requires a background check, as many schools and youth programs do, the reviewer confirms they've passed it. The platform doesn't run background checks.
- Verification lasts 2 years. After that, the profile moves to `ReverificationDue`.

## Part 3: Accept the review request

```mermaid
flowchart TD
    A["Reviewer opens the invite"]
    B["Sees the initiative details"]
    C["Confirms no conflict of interest"]
    D{"System conflict check"}
    E{"Accept?"}
    F["Accepted: reviews the initiative"]
    G["Declined: student is notified"]
    H["Blocked: student is asked to choose another reviewer"]

    A --> B --> C --> D
    D -->|Pass| E
    D -->|Fail| H
    E -->|Yes| F
    E -->|No| G
```

1. The reviewer confirms they're not a member of the initiative and not the lead student's parent or guardian.
2. The system checks that the reviewer's email doesn't match any guardian email in the lead student's `GuardianConsent`, and doesn't belong to any student on the initiative. If it matches, the request is blocked.
3. The reviewer accepts or declines. Accepting moves straight into reviewing the initiative, as described in the [Reviewer Workflow](reviewer-workflow.md).

## Reviewer profile status

```mermaid
stateDiagram-v2
    [*] --> PendingVerification: Account created
    PendingVerification --> Verified: Admin approves or school domain matches
    PendingVerification --> WaitingForInfo: Admin asks for more evidence
    WaitingForInfo --> PendingVerification: Reviewer responds
    PendingVerification --> Rejected: Admin rejects
    Rejected --> PendingVerification: Reviewer resubmits with new evidence
    Verified --> ReverificationDue: 2 years after verification
    ReverificationDue --> Verified: Reviewer re-confirms and Admin approves
    Verified --> Inactive: Reviewer deactivates or no activity for 12 months
    Inactive --> Verified: Reviewer reactivates
    Verified --> Suspended: Admin action
    Suspended --> Verified: Admin reinstates
```

| Status | Meaning | Can accept review requests? | Can approve initiatives or space requests? |
| --- | --- | --- | --- |
| `PendingVerification` | Account created. Waiting for Admin to verify the affiliation. | Can open and see requests, but can't accept yet | No |
| `WaitingForInfo` | Admin asked for more evidence | No | No |
| `Verified` | Verified and active | Yes | Yes |
| `Rejected` | Verification failed. The reviewer is told the reason and can resubmit with new evidence. | No | No |
| `ReverificationDue` | 2 years have passed since verification. The reviewer must re-confirm their affiliation. | No new requests | Can finish items already in their queue for 30 days |
| `Inactive` | The reviewer turned off their profile, or it's had no activity for 12 months. Their initiatives are asked to name another reviewer. | No | No |
| `Suspended` | Admin suspended the profile, for example after a safety report. Their initiatives are paused until a new reviewer is named. | No | No |

## Timeouts

| Situation | Limit | What happens |
| --- | --- | --- |
| Invite not opened or answered | 7 days | One reminder on day 3. On day 7 the invite expires and the student is asked to name another reviewer. |
| New reviewer waiting for verification | 5 days | Admin queue alert. The student sees "Waiting for reviewer verification". |
| Reviewer already responsible for 10 active initiatives | Not applicable | The invite can't be accepted. Admin can raise the limit. |

## Invite statuses

`ReviewerInvite`: `Sent` → `Accepted` | `Declined` | `Expired` | `Blocked`

Data models are in [reviewer-data-models.md](reviewer-data-models.md).
