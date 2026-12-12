# Host Registration

[Host Workflow](host-workflow.md) · [Host Space Listing](Host-space-listing.md) · [Host Data Models](host-data-models.md) · [Address Validation](address-validation.md) · [Admin Workflow](admin-workflow.md) · [All Data Models](data-models.md)

Host Registration is how a venue (library, church, community center, parks department, or private hall) joins Youth Space Finder so it can list spaces for student initiatives. It supports the goal of connecting students with space providers.

**Out of scope:** registration does not collect payment details, donations, or fundraising information.

## 1. Host types

| Host type | Who they are | Result |
| --- | --- | --- |
| New Host | Someone registering a venue that is not yet on the platform | Creates a `HostOrganization` and a `HostMember` with role `Owner` |
| Returning Host | A person who already has a host account | Logs in, reconfirms the profile, and goes to the dashboard |
| Joining Member | A new staff member of a venue that is already on the platform | Creates a `JoinRequest` to the organization's Owner |

## 2. Entry point

The host registration page asks one question: **"Is your venue already on Youth Space Finder?"**

| Choice | Goes to |
| --- | --- |
| "No, I'm registering a new venue" | New Host workflow |
| "Yes, I have an account" | Returning Host workflow |
| "Yes, my venue is listed but I don't have an account" | Joining Member workflow |

Redirect rules:
- If a new host enters an email that already has an account, redirect them to log in (Returning Host).
- If a new host enters an organization name and address that match an existing organization, show "This venue may already be registered" and offer the Joining Member option. Admin reviews duplicates that the host insists are separate.

## 3. Combined registration process

```mermaid
flowchart TD
    A["Host registration page"] --> B{"Is the venue already on the platform?"}
    B -->|No, new venue| C["New Host workflow"]
    B -->|Yes, has an account| D["Returning Host workflow"]
    B -->|Yes, no account| E["Joining Member workflow"]

    C --> C1["Create account and verify email"]
    C1 --> C2["Enter organization details and contact person"]
    C2 --> C3["Enter address, validated"]
    C3 --> C4["Provide proof of managing the venue"]
    C4 --> C5["Accept terms and submit"]
    C5 --> C6["Organization is PendingVerification"]
    C6 --> C7{"Admin verifies"}
    C7 -->|Approved| H["Host dashboard"]
    C7 -->|Needs info| C8["Host provides more details"]
    C8 --> C7
    C7 -->|Rejected| X["Host notified with reason"]

    D --> D1["Log in or reset password"]
    D1 --> D2["Review saved profile"]
    D2 --> D3{"Details changed?"}
    D3 -->|Yes| D4["Update details, address re-validated"]
    D3 -->|No| D5["Confirm details"]
    D4 --> D6["Review existing spaces"]
    D5 --> D6
    D6 --> H

    E --> E1["Create account and verify email"]
    E1 --> E2["Find the organization and send a JoinRequest"]
    E2 --> E3{"Owner responds"}
    E3 -->|Approved| E4["Member added with the assigned role"]
    E3 -->|Declined| X2["Requester notified"]
    E3 -->|No response in 7 days| E5["Escalated to Admin"]
    E5 --> E3
    E4 --> H
```

## 4. New Host workflow

1. **Create account.** The host enters their name, email, phone, and password.
2. **Verify email.** The host clicks the link sent by email. The account cannot continue until `emailVerified` is true.
3. **Organization details.** Organization name, organization type, public description, and optional website and logo.
4. **Contact person.** Name, role, email, and phone. This can be the account holder.
5. **Address.** The venue address is entered and validated. Parks can use a map pin (`PinOnly`). See [Address Validation](address-validation.md).
6. **Proof of managing the venue.** The host provides one of: an email address on the organization's domain, an organization website that lists them, or a staff contact Admin can call or email.
7. **Accept terms.** The host accepts the terms of use and confirms they understand that the platform only connects students with spaces and does not handle payments.
8. **Submit.** The `HostOrganization` is saved as `PendingVerification`, the host becomes its `Owner`, and the app creates an Admin case (`HostVerification`).
9. **Admin review.** Admin verifies the organization, asks for more information (`WaitingForInfo`), or rejects it with a reason. See [Admin Workflow](admin-workflow.md).
10. **Verified.** The host receives an email and lands on the host dashboard. They can now create their first space. See [Host Space Listing](Host-space-listing.md).

While `PendingVerification`, the host can edit their profile and create `Draft` spaces, but cannot submit spaces for approval or have them shown to students.

## 5. Returning Host workflow

1. **Log in.** Email and password, or password reset by email link.
2. **Check organization status.** The app checks the status of every organization the member belongs to.
   - `Verified`: continue.
   - `PendingVerification`: show the verification status and a link to add anything Admin has requested.
   - `Paused` or `Suspended`: show the reason and a way to contact Admin. The host cannot create or edit spaces.
3. **Review saved profile.** The host sees their organization details, contact person, address, and phone.
4. **Confirm or update.** The host confirms the details are still correct, or edits them. A changed address is re-validated. A changed organization name or type goes to Admin for review.
5. **Reconfirm terms if needed.** If the terms version has changed since `termsAcceptedAt`, the host accepts the new version.
6. **Review existing spaces.** The host sees each space with its status (`Draft`, `PendingApproval`, `Live`, `Hidden`) and any spaces that need an update.
7. **Dashboard.** The host goes to the dashboard to manage spaces, availability, and booking requests.

If a member belongs to more than one organization, the host chooses which organization to work in after login.

## 6. Joining Member workflow

1. **Create account and verify email.** Same as steps 1 and 2 of the New Host workflow.
2. **Find the organization.** The member searches by organization name and city. Only `Verified` organizations appear.
3. **Send a `JoinRequest`.** The member adds their name, role at the venue, and a short message. They may request a role (Manager or Viewer). They cannot request Owner.
4. **Owner responds.** The organization's Owner approves with a role, or declines. The Owner is notified by email.
5. **Escalation.** If no Owner responds in 7 days, the app creates an Admin case (`JoinRequestEscalation`). Admin may approve, decline, or contact the Owner.
6. **Result.** If approved, a `HostMember` is created with the assigned role and the member lands on the dashboard. If declined, the requester is notified.

### Roles

| Role | Can do |
| --- | --- |
| Owner | Everything a Manager can do, plus approve join requests, change member roles, remove members, and edit organization details |
| Manager | Create, edit, hide, and delete spaces, set availability, approve or decline booking requests |
| Viewer | View spaces and requests, read-only |

## 7. Required information and validation rules

### By host type

| Field | New Host (Owner) | Returning Host | Joining Member |
| --- | --- | --- | --- |
| Name | Required | Confirm only | Required |
| Email | Required, verified | Login | Required, verified |
| Password | Required | Login | Required |
| Phone | Required | Confirm only | Required |
| Organization name | Required | Confirm only | Selected from the list |
| Organization type | Required | Confirm only | Not needed |
| Public description | Required | Confirm only | Not needed |
| Contact person | Required | Confirm only | Not needed |
| Address | Required, validated | Confirm only | Not needed |
| Proof of managing the venue | Required | Not needed | Not needed |
| Role at the venue | Not needed | Not needed | Required |
| Message to Owner | Not needed | Not needed | Optional |
| Terms accepted | Required | Only if terms changed | Required |

### Validation rules

| Field | Rule |
| --- | --- |
| Name | 2 to 80 characters |
| Email | Valid format. Unique per account. Must be verified by link before continuing |
| Password | Minimum 8 characters. Must not match the email address |
| Phone | Valid phone number. Stored in international format, e.g. `+1-425-555-0123` |
| Organization name | 2 to 100 characters. Checked for duplicates with the same address |
| Organization type | One of `Library`, `Church`, `CommunityCenter`, `ParksDept`, `PrivateHall`, `Other` |
| Public description | 20 to 500 characters |
| Contact person | Name required, plus at least one of email or phone |
| Address | Must pass [Address Validation](address-validation.md) |
| Proof of managing the venue | At least one proof method provided. Reviewed by Admin |
| Website | Optional. Must start with `http://` or `https://` |
| Join request message | Optional, maximum 300 characters |
| Terms | Must be checked. `termsVersion` and `termsAcceptedAt` are saved |

### Error handling

| Situation | What the system does |
| --- | --- |
| Required field missing or invalid | Blocks submit, highlights the field, shows a plain message |
| Email already registered | Redirects to login, with a password reset option |
| Verification link expired (24 hours) | Offers to resend |
| Address invalid or incomplete | Follows the rules in [Address Validation](address-validation.md) |
| Verification rejected by Admin | Shows the reason and allows the host to resubmit with new proof |
| Join request declined | Notifies the requester. They may send one new request after 30 days |

## 8. Data models used

### HostOrganization (registration fields)

```json
{
  "id": "org_001",
  "name": "Maple Community Center",
  "type": "CommunityCenter",
  "publicProfile": {
    "description": "Maple Community Center serves families in Mill Creek.",
    "logoUrl": "",
    "website": "https://maplecc.org"
  },
  "contactPerson": { "name": "Jordan Lee", "role": "Facilities Manager", "email": "jordan@maplecc.org", "phone": "+1-425-555-0123" },
  "addressId": "addr_001",
  "verificationProof": { "type": "OrgEmailDomain", "value": "maplecc.org" },
  "status": "Verified",
  "createdAt": "2026-11-26T15:00:00Z",
  "verifiedAt": "2026-11-27T10:00:00Z"
}
```

- `type`: `Library` | `Church` | `CommunityCenter` | `ParksDept` | `PrivateHall` | `Other`
- `verificationProof.type`: `OrgEmailDomain` | `Website` | `StaffContact`
- `status`: `PendingVerification` | `Verified` | `Paused` | `Suspended`

### HostMember

```json
{
  "id": "mem_001",
  "hostOrgId": "org_001",
  "name": "Jordan Lee",
  "email": "jordan@maplecc.org",
  "emailVerified": true,
  "phone": "+1-425-555-0123",
  "role": "Owner",
  "termsVersion": "1.0",
  "termsAcceptedAt": "2026-11-26T15:00:00Z",
  "lastConfirmedAt": "2026-11-26T15:00:00Z",
  "status": "Active"
}
```

- `role`: `Owner` | `Manager` | `Viewer`
- `status`: `Active` | `Removed`
- Passwords are handled by the sign-in provider and are not stored in this object.

### JoinRequest

```json
{
  "id": "jr_001",
  "hostOrgId": "org_001",
  "requesterName": "Sam Rivera",
  "requesterEmail": "sam@maplecc.org",
  "roleAtVenue": "Front desk coordinator",
  "requestedRole": "Manager",
  "message": "I schedule rooms for the center.",
  "status": "Pending",
  "createdAt": "2026-11-26T15:00:00Z",
  "respondedAt": null,
  "respondedBy": null
}
```

- `status`: `Pending` | `Approved` | `Declined` | `Escalated`

## 9. Data used at each step

| Step | Data read | Data saved or updated |
| --- | --- | --- |
| Choose host type | Entered email, organization name, and address | None |
| Create account | Name, email, phone, password | Create `HostMember` (`emailVerified` false) |
| Verify email | Verification link token | Set `emailVerified` true |
| Enter organization details | Organization name, type, description, contact person | Create `HostOrganization` with status `PendingVerification` |
| Enter address | Address fields | Save `Address` with validation status |
| Provide proof | Proof type and value | Save `verificationProof` |
| Accept terms | Current terms version | Save `termsVersion` and `termsAcceptedAt` |
| Submit | Completed organization and member | Make the member `Owner` and create an Admin case (`HostVerification`) |
| Admin decision | Case, proof, organization | Set organization status to `Verified` or reject it, and save an `AuditEntry` |
| Returning login | Email, password, member and organization status | None |
| Confirm or update profile | Saved profile, edited fields | Update the profile and set `lastConfirmedAt` |
| Find organization | Organization name and city, `Verified` organizations only | None |
| Send join request | Member ID, organization ID, requested role, message | Create `JoinRequest` with status `Pending` |
| Owner responds | `JoinRequest`, Owner role | Set `JoinRequest` status and create a `HostMember` if approved |
| Escalate | `JoinRequest` pending over 7 days | Set status `Escalated` and create an Admin case (`JoinRequestEscalation`) |

## 10. Relationships

- One `HostOrganization` has many `HostMember` records. At least one must be an `Owner`.
- One `HostOrganization` has one `Address` and many `Space` records.
- One `JoinRequest` belongs to one `HostOrganization` and, once approved, creates one `HostMember`.
- One `HostOrganization` verification creates one Admin `Case` (`HostVerification`).

## 11. Open items for the team

1. Confirm what happens when the last Owner leaves (proposed: another member must be made Owner first, otherwise Admin steps in).
2. Confirm whether returning hosts must reconfirm details periodically (proposed: yearly).
3. Confirm the join request escalation time (proposed: 7 days) and the reapply wait (proposed: 30 days).
4. Confirm whether the platform is US-only at launch, since this affects phone and address rules.
5. Confirm which proof of managing a venue Admin accepts.
