# Reviewer Workflow

[Reviewer Data Models](reviewer-data-models.md) · [Reviewer Registration](reviewer-registration.md) · [All Data Models](data-models.md)

A `Reviewer` is a trusted adult sponsor verified by Admin, such as a faculty advisor, teacher, coach, librarian, nonprofit board member, or community mentor. Reviewers approve student initiatives and their space requests before hosts see them, and they're accountable for having an adult on site. A Reviewer can't be a member of the initiative or the lead student's own parent or guardian. This keeps hosts from having to judge requests from minors on their own.

```mermaid
flowchart TD
    A["Reviewer is invited by a student or signs up"]
    B["Admin verifies and reviewer accepts sponsorship"]
    C["Reviewer opens their queue"]
    D{"Initiative or space request?"}
    E{"Initiative OK?"}
    F["Approve initiative"]
    G["Request changes or reject"]
    H{"Space request OK?"}
    I["Approve and send to host"]
    J["Decline with a reason"]

    A --> B --> C --> D
    D -->|Initiative| E
    E -->|Yes| F
    E -->|No| G
    D -->|Space request| H
    H -->|Yes| I
    H -->|No| J
```

## 1. Onboarding

Full steps, validation rules, and timeouts are in [reviewer-registration.md](reviewer-registration.md).

1. **Way in:** a student invites the reviewer by email when registering an initiative, or the reviewer signs up on their own and later shares a sponsor code with students.
2. **Account:** a new reviewer gives their name, contact details, role, and affiliation, confirms they're 18 or older, and accepts the code of conduct and youth-safety policy.
3. **Verification:** Admin verifies the reviewer once, by school email domain, organization domain, public listing, reference, or letter. Returning reviewers who are already `Verified` skip this.
4. **Sponsorship:** the reviewer confirms they aren't a member of the initiative or the lead student's parent or guardian. The system checks this against guardian emails, then the reviewer accepts or declines.
5. **Review:** once they've accepted, the reviewer sees the initiative and its space requests in their queue.

## 2. Information the reviewer provides

| When | Information |
| --- | --- |
| Sign-up | Name, email, phone, role (such as faculty advisor, teacher, coach, librarian, nonprofit board member, or mentor), affiliation, and confirmation of being 18 or older |
| Verification | Work email, public listing link, reference contact, or letter; background-check confirmation if the affiliation requires it |
| Sponsorship | Confirmation of no conflict of interest, then accept or decline |
| Reviewing | Decision, reason or requested changes, and the adult on site if it isn't the reviewer |

## 3. Actions

- See a queue of initiatives and booking requests assigned to them
- Approve, request changes to, or reject an initiative registration. Check the initiative type's details: school and advisor for `SchoolClub`, legal name for `StudentNonprofit`. See [initiative-registration.md](initiative-registration.md).
- Re-approve initiatives at yearly renewal (`RenewalDue` → `Approved`)
- Approve or decline a space request, which sends it to the host or back to the student
- Assign another verified adult as the on-site adult for a session
- Set a recurring approval, such as "weekly Tuesday sessions at the same space through June", so repeat requests skip review
- Withdraw sponsorship from an initiative, which cancels its future bookings after notice
- Report a concern to Admin

## 4. Rules and permissions

- Only `Verified` reviewers can approve anything.
- A reviewer can act only on initiatives where they are the assigned reviewer.
- A reviewer can't approve a booking that conflicts with availability or exceeds capacity. The system blocks it.
- Reviewers must respond within 48 hours. Requests with no response go back to the student with a reminder to pick another reviewer.
- A reviewer can sponsor at most 10 active initiatives (Admin can raise this).
- Reviewers see student contact details only for their own initiatives.
- Every decision is logged with a timestamp and reason.
- Reviewers approve the initiative and its space requests only. They don't approve or manage fundraising or budgets, which are out of scope for the platform.

## 5. How actions move through the system

- **Initiative:** `PendingReview` → `Approved`, `ChangesRequested` (student edits and resubmits), or `Rejected`. Each year, `Approved` → `RenewalDue` → `Approved`.
- **Booking:** `PendingReview` → `PendingHost` (reviewer approves) or `Declined` (reviewer declines)
- Approving a booking notifies the host and the student. Declining notifies the student with the reason.
- Withdrawing sponsorship sets the initiative to `Archived` and its future bookings to `Cancelled`, and notifies hosts and students.

## 6. Data used at each step

| Step | Data used | Data saved or updated |
| --- | --- | --- |
| Sign up | Name, email, role, affiliation, age confirmation | Create `Reviewer` with status `PendingVerification` |
| Verification (Admin or automatic school domain) | Affiliation evidence | Set `Reviewer.status` to `Verified` and issue a `sponsorCode` |
| Accept sponsorship | `SponsorInvite`, conflict confirmation, guardian emails | Set `SponsorInvite.status` to `Accepted` or `Declined` (`Blocked` if the conflict check fails) |
| Review an initiative | `Initiative`, lead `Student` | Set `Initiative.status`; create `ReviewDecision` |
| Review a booking | `Booking`, `Space`, `Availability`, `Initiative` | Set `Booking.status` to `PendingHost` or `Declined`; create `ReviewDecision` |
| Recurring approval | Initiative ID, space ID, pattern, end date | Create `StandingApproval` |
| Withdraw sponsorship | Initiative ID and reason | Archive the initiative, cancel future bookings |
