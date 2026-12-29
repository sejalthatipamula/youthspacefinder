# Address Validation

[Host Registration](host-registration.md) · [Host Space Listing](Host-space-listing.md) · [All Data Models](data-models.md)

Addresses are collected for Event Spaces (venues) and their spaces only. Students give a ZIP code, never a home address.

Validated addresses matter because they:
- Put the right pin on the map so students can find the space
- Power distance search
- Detect duplicate Event Spaces (same `placeId`)

## Address data model

```json
{
  "id": "addr_001",
  "line1": "15429 Bothell Everett Hwy",
  "line2": "Room B",
  "city": "Mill Creek",
  "state": "WA",
  "postalCode": "98012",
  "country": "US",
  "latitude": 47.8601,
  "longitude": -122.2043,
  "placeId": "ChIJ...",
  "formattedAddress": "15429 Bothell Everett Hwy, Mill Creek, WA 98012, USA",
  "locationType": "StreetAddress",
  "validationStatus": "Validated",
  "validationSource": "GoogleAddressValidation",
  "validatedAt": "2026-12-12T10:00:00Z",
  "userConfirmedSuggestion": false
}
```

| Field | Required | Rule |
| --- | --- | --- |
| `line1` | Yes, unless `locationType` is `PinOnly` | 3–100 characters |
| `line2` | No | Suite, room, or building, up to 50 characters |
| `city` | Yes | 2–50 characters |
| `state` | Yes | 2-letter US state code |
| `postalCode` | Yes | 5-digit ZIP or ZIP+4 |
| `country` | Yes | `US` only in version 1 |
| `latitude`, `longitude` | Yes | Set by validation or by the host dropping a pin |
| `placeId` | No | From Google, used for duplicate detection |
| `locationType` | Yes | `StreetAddress` or `PinOnly` (parks and outdoor spaces without a street address) |
| `validationStatus` | Yes | `Validated`, `CorrectedAccepted`, `PinOnly`, `NeedsReview`, `Invalid` |

## Recommendation: use Google APIs

| Option | Pros | Cons |
| --- | --- | --- |
| **Google Places Autocomplete + Address Validation API** (recommended) | Hosts pick from suggestions, so fewer typos. Validation returns standardized addresses, coordinates, and `placeId`. Works well with Google Maps for the map pin. | Usage is billed per request after a free monthly allowance. Needs an API key and a billing account. Check current pricing before launch. |
| USPS Address API | Free, authoritative for US mail delivery | Doesn't return coordinates. Weak for parks and outdoor spaces. |
| No validation (free text) | Simplest | Wrong pins, broken distance search, duplicate Event Spaces |

**Plan:** use Places Autocomplete on the address field so most addresses arrive already clean, and call Address Validation once when the host saves. Store the result so the same address isn't validated again. Keep the API key on the server side, and restrict it to these APIs and the app's domains.

## Validation flow

```mermaid
flowchart TD
    A["Host types address (autocomplete suggestions)"]
    B["Host saves"]
    C["Server calls Address Validation API"]
    D{"Result"}
    E["Validated: save"]
    F["Show suggested correction"]
    G{"Host accepts?"}
    H["CorrectedAccepted: save"]
    I["Ask host to fix missing parts"]
    J["Host drops a map pin instead"]
    K["NeedsReview: Admin checks"]
    L["Invalid: can't save"]

    A --> B --> C --> D
    D -->|Complete and confirmed| E
    D -->|Minor corrections| F --> G
    G -->|Yes| H
    G -->|No, keep mine| K
    D -->|Missing parts| I --> B
    D -->|Not found| J --> K
    I -->|After 3 tries| L
```

## Handling invalid or incomplete addresses

| Situation | What the host sees | Result |
| --- | --- | --- |
| Address is complete and confirmed | Nothing extra | `Validated`, saved |
| Small corrections, such as a ZIP fix or spelling | "Did you mean…?" with the suggested address | Accept → `CorrectedAccepted`. Keep original → `NeedsReview`. |
| Missing street number or city | The missing field is highlighted | Must fix before saving |
| Outdoor space with no street address (park shelter, field) | "Drop a pin on the map" option | `PinOnly`. Nearest address is stored for display. Goes to `NeedsReview` so Admin can check the pin. |
| Not found after 3 tries | "We couldn't find this address. Drop a pin or contact support." | `Invalid` can't be saved. A pin moves it to `NeedsReview`. |
| Outside the US | "Only US addresses are supported right now" | Not saved |
| Validation service is down | "We'll verify this address shortly" | Saved as `NeedsReview` and re-checked automatically within 24 hours |

`NeedsReview` addresses create an Admin `Case` of type `AddressReview`. A space with a `NeedsReview` address can be drafted but can't go `Live` until an Admin approves it.
