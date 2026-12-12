# Reviewer Registration

[Reviewer Workflow](reviewer-workflow.md) · [Reviewer Data Models](reviewer-data-models.md) · [Initiative Registration](initiative-registration.md)

A Reviewer is the adult sponsor that every initiative needs before it can request spaces. Reviewers are the platform's main safety check for minors, so registration verifies who they are, confirms they're 18 or older, and checks for conflicts of interest before they sponsor an initiative.

Registration has three parts:
1. **Account:** create the reviewer's account
2. **Verification:** Admin confirms the reviewer's affiliation
3. **Sponsorship:** the reviewer agrees to sponsor a specific initiative

## Who can be a Reviewer

| Initiative type | Expected Reviewer |
| --- | --- |
| `SchoolClub` | The club's faculty advisor, or another teacher or staff member at that school |
| `StudentNonprofit` | An adult board member or director, an adult mentor, or a teacher who advises the nonprofit |
| `IndependentInitiative` | A trusted adult with a role that can be checked, such as a teacher, coach, librarian, youth pastor, scout leader, community center staff member, or mentor |

**Who can't be a Reviewer:**
- Anyone under 18
- The lead student or any member of the initiative
- The lead student's own parent or guardian

> **Open for team decision:** whether a co-lead's parent can be the Reviewer for an `IndependentInitiative`.

## Ways to start

```mermaid
flowchart TD
    A{"How did the reviewer arrive?"}
    B["Student invites by email"]
    C["Reviewer signs up on their own"]
    D{"Has a verified account?"}
    E["Sign in (returning reviewer)"]
    F["Create account (new reviewer)"]
    G["Admin verifies"]
    H["Accept sponsorship"]
    I["Gets a sponsor code to share with students"]
    J["Student enters the code when registering an initiative"]

    A -->|Invited| B --> D
    A -->|Self sign-up| C --> F
    D -->|Yes| E --> H
    D -->|No| F --> G
    G -->|Invited| H
    G -->|Self sign-up| I --> J --> H
```

**Invited path:** a student registers an initiative and enters the reviewer's email. The reviewer gets an email with the initiative's name, type, mission, and lead student's first name, plus a link to accept or decline.

**Self sign-up path:** for example, a teacher who wants to support several clubs. After verification, they get a **sponsor code**, such as `RAO-4821`, to share with students. A student who enters the code at registration skips the email invite, but the reviewer still accepts each sponsorship.

**Returning reviewer:** already `Verified`, so no new verification is needed. They sign in and go straight to accepting the sponsorship.

## Part 1: Account

| Field | Required | Validation |
| --- | --- | --- |
| Full name | Yes | 2–80 characters |
| Email | Yes | Verified by link. A work email, such as a school or organization domain, speeds up verification. |
| Phone | Yes | Valid US phone number. Used for on-site contact. |
| Role | Yes | `FacultyAdvisor`, `Teacher`, `SchoolStaff`, `Coach`, `Librarian`, `FaithLeader`, `NonprofitBoardMember`, `CommunityStaff`, `Mentor`, `Other` |
| Affiliation | Yes | Name of the school or organization |
| Affiliation website | No | Valid URL |
| Age confirmation | Yes | Must confirm they're 18 or older |
| Code of conduct and youth-safety policy | Yes | Accepted, with a timestamp |

The account starts as `PendingVerification`.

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
- Verification lasts 2 years. After that, the reviewer re-confirms their affiliation at the next initiative renewal.

## Part 3: Sponsorship acceptance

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
2. The system also checks that the reviewer's email doesn't match any guardian email in the lead student's `GuardianConsent`, and doesn't belong to any student on the initiative. If it matches, the request is blocked.
3. The reviewer accepts or declines. Accepting moves straight into reviewing the initiative, as described in the [Reviewer Workflow](reviewer-workflow.md).

## Timeouts

| Situation | Limit | What happens |
| --- | --- | --- |
| Invite not opened or answered | 7 days | One reminder on day 3. On day 7 the invite expires and the student is asked to name another reviewer. |
| New reviewer waiting for verification | 5 days | Admin queue alert. The student sees "Waiting for reviewer verification". |
| Reviewer already sponsoring 10 active initiatives | Not applicable | The invite can't be accepted. Admin can raise the limit. |

## Statuses

- `Reviewer`: `PendingVerification` → `Verified` | `Rejected`; `Verified` → `ReverificationDue` → `Verified`; any → `Suspended`
- `SponsorInvite`: `Sent` → `Accepted` | `Declined` | `Expired` | `Blocked`

Data models are in [reviewer-data-models.md](reviewer-data-models.md).
