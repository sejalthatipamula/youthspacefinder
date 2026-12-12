# Host Space Listing

[Host Workflow](host-workflow.md) · [Host Data Models](host-data-models.md) · [Address Validation](address-validation.md)

A verified host organization lists one or more spaces. Each space appears in the student directory with its availability and pricing type.

## Listing flow

```mermaid
flowchart TD
    A["Host selects Add a space"]
    B["Basics: name, type, description"]
    C["Location: use org address or enter a new one"]
    D["Capacity, amenities, accessibility"]
    E["Pricing type and house rules"]
    F["Photos"]
    G["Availability and booking settings"]
    H{"Host's first listing?"}
    I["PendingApproval: Admin review"]
    J["Live in the directory"]

    A --> B --> C --> D --> E --> F --> G --> H
    H -->|Yes| I --> J
    H -->|No| J
```

## Information required

| Section | Field | Required | Validation |
| --- | --- | --- | --- |
| Basics | Space name | Yes | 3–80 characters, unique within the organization |
| Basics | Space type | Yes | `MeetingRoom`, `Hall`, `Classroom`, `Auditorium`, `OutdoorShelter`, `Field`, `Gym`, `Kitchen`, `Other` |
| Basics | Description | Yes | 30–1,000 characters |
| Location | Address | Yes | Defaults to the organization address. A different address must pass [address validation](address-validation.md). |
| Location | Directions or entry notes | No | Such as "Use side entrance on 2nd St" |
| Capacity | Maximum people | Yes | 1–2,000 |
| Capacity | Layout options | No | Theater, classroom, round tables, open |
| Amenities | Amenities | No | From a list: Wi-Fi, projector, whiteboard, tables and chairs, kitchen, restrooms, parking, AV system, outdoor power |
| Accessibility | Accessibility features | Yes | Wheelchair accessible yes or no, plus optional notes |
| Pricing | Pricing type | Yes | `Free`, `Discounted`, `Sponsored`, or `Paid` |
| Pricing | Price note | Required unless `Free` | Text, such as "$25/hour, 50% off for students". No payment is taken on the platform. |
| Pricing | Sponsor name | `Sponsored` only | Such as "Sponsored by Rotary Club" |
| Rules | House rules | Yes | Such as food, noise, cleanup, and adult supervision. 0–1,000 characters. |
| Rules | Insurance required | Yes | Yes or no. If yes, explain what's needed. |
| Photos | Photos | Yes | 1–10 images, JPG or PNG, max 5 MB each. At least one interior or main-area photo. |
| Availability | Open hours | Yes | Recurring weekly hours, blocked dates |
| Settings | Minimum notice | Yes | 24–720 hours. Default 72. |
| Settings | Maximum request length | Yes | 1–12 hours |
| Settings | Auto-approve | Yes | On or off. On means reviewer-approved requests are confirmed without host action. |

## How the space appears to students

**Search result card**

- First photo, space name, organization name
- Distance and city, not the full street address
- Capacity and space type
- Pricing badge: **Free**, **Discounted**, **Sponsored**, or **Paid**
- Next open slot

**Space detail page**

- All photos, description, capacity, layout, and amenities
- Full address and a map pin (only for signed-in students)
- Accessibility details and house rules
- Pricing type and price note, plus the sponsor name if sponsored
- Availability calendar showing open slots. Confirmed bookings show as "Unavailable" with no initiative names.
- **Request this space** button (only for students in an `Approved` initiative)

**Not shown to students:** host members' personal phone numbers or emails (messages go through the platform), proof-of-authority documents, and internal host notes.

## Search filters

Location and radius, date and time, capacity, space type, pricing type (Free and Sponsored ranked first by default), amenities, and wheelchair accessibility.

## Listing statuses

`Draft` → `PendingApproval` (first listing only) → `Live`; `Live` ↔ `Paused` (host temporarily hides it); any → `Hidden` (Admin action)
