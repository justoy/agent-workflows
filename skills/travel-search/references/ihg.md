# IHG Search

Use this reference for IHG, IHG One Rewards, and IHG-family property searches. It is based on inspection of the user's logged-in IHG page and a Record & Replay capture on July 2, 2026.

## Corporate Code

The user's IHG corporate ID:

```text
100857558
```

Apply this through IHG's rate preferences by choosing `Corporate ID`, entering `100857558`, and submitting the search. Verify the results page URL contains `qCpid=100857558` before relying on prices.

## Search Page Signals

Observed controls:

- Destination:
  - Input id/name: `dest-input`
  - Placeholder: `City, Airport, Attraction or Address`
  - Role: `combobox`
  - Label: `DESTINATION`
- Dates:
  - Check-in id/name: `checkInDate` / `check-in-input`
  - Check-out id/name: `checkOutDate` / `check-out-input`
  - Placeholder: `mm/dd/yyyy`
  - Calendar day buttons expose `MM/DD/YYYY` accessible names.
- Flexible dates:
  - Switch accessible label: `My dates are flexible`
- Rooms and guests:
  - Input id: `room-and-guest`
  - Display: `1 Room, 1 Guest`
  - Room input name: `rooms`
- Rate preferences:
  - Button id: `rates-preferences`
  - Visible selected text: `Corporate Special Rate`
  - Recorded menu label: `RATE PREFERENCE`
  - Recorded corporate option label: `Corporate ID`
  - Rate checkboxes observed:
    - `rate-input-6CBARC`: standard/best available-like rate
    - `rate-input-IDAAA`: AAA
    - `rate-input-GOV01`: government
    - `rate-input-SEN01`: senior
    - `rate-input-RWD01`: rewards
  - Corporate ID input name: `corp-id`
  - Group code input name: `groupCode`
- Submit:
  - Button id: `submit-button`
  - Text: `SEARCH`

## Results Page Signals

Observed IHG hotel-search URL after applying the corporate ID:

```text
https://www.ihg.com/hotels/us/en/find-hotels/hotel-search?...&qCpid=100857558&qAAR=6CBARC&qRtP=6CBARC...
```

Important parameters:

- `qDest`: destination.
- `qCiD`: check-in day.
- `qCiMy`: check-in month/year encoded by IHG.
- `qCoD`: check-out day.
- `qCoMy`: check-out month/year encoded by IHG.
- `qRms`: rooms.
- `qAdlt`: adults.
- `qChld`: children.
- `qCpid`: corporate ID. Must equal `100857558`.
- `qAAR` / `qRtP`: active rate preference. In the recording, both were `6CBARC`.
- `qPm`: selected property code, added after selecting a hotel.

Observed room/rate URL after selecting a hotel:

```text
https://www.ihg.com/hotels/us/en/find-hotels/select-roomrate?...&qCpid=100857558&qPt=CASH&qSlH={HOTEL_CODE}...
```

Use `qPt=CASH` as cash mode confirmation. When points mode is selected, verify the page shows point pricing or a points-specific query/filter instead of assuming cash results are points results.

## Workflow

1. Use the user's existing Chrome session when IHG One Rewards login state or corporate rates matter.
2. Set destination, check-in, check-out, rooms, and guests.
3. Open `RATE PREFERENCE` / `rates-preferences`.
4. Select `Corporate ID`.
5. Enter corporate ID `100857558` in `corp-id`.
6. Leave `groupCode` blank unless the user provides a group code.
7. Submit with `SEARCH`.
8. Verify that the results page reflects the requested dates, occupancy, and `qCpid=100857558`.
9. If selecting a specific hotel, verify the room/rate URL keeps `qCpid=100857558` and includes `qSlH={HOTEL_CODE}`.
10. Use the `Points` control only when requested and verify point pricing appears before reporting point rates.

## Extraction Targets

For each IHG result, capture:

- Hotel name and brand.
- Area, address, or distance.
- Cash rate and currency.
- Points rate if rewards pricing is requested.
- Rate label and whether it is corporate, member, reward, refundable, or non-refundable.
- Taxes/fees caveat and whether the price is nightly or total.
- Direct URL.
