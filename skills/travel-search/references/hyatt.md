# Hyatt Search

Use this reference for Hyatt, World of Hyatt, and Hyatt-family property searches. It is based on inspection of the user's logged-in Hyatt page and a Record & Replay capture on July 2, 2026.

## Corporate Code

The user's Hyatt corporate/group code:

```text
61059
```

Apply this through Hyatt's `Special Rates` control by selecting the corporate/group code option, then entering `61059` in `Enter Corporate or Group Code`. Verify the results page URL contains `corp_id=61059` and the search panel shows `SPECIAL RATE APPLIED: 61059` before relying on prices.

## Search Page Signals

Observed controls:

- Destination:
  - Button text: `City, Address, Landmark, Airport, Hotel`
  - Input id/name: `search-term`
  - Placeholder: `Try "Extended-stay hotel in NYC with free breakfast"`
  - Role: `combobox`
- Dates:
  - Buttons like `Check-in Date Thursday, July 2, 2026`
  - Buttons like `Checkout Date Friday, July 3, 2026`
- Rooms and guests:
  - Button accessible label: `Rooms & Guests 1 Room, 1 Guest`
  - Inputs: `num-rooms`, `num-adults`
  - Optional checkbox: `accessible-room`
- Special rates:
  - Button accessible label: `Special Rates Select Rate`
  - Recorded input label: `Enter Corporate or Group Code`
  - Radio values observed:
    - `standard`: None
    - `government`: Government/Military Business
    - `veteran`: Military/Veteran Leisure
    - `aaa`: AAA / CAA Member
    - `senior`: Senior
    - `special-offer`: Special Offer Code
    - `corporate-group`: Corporate or Group Code
- Points:
  - Checkbox name: `use-points`
- Submit:
  - Button text: `FIND HOTELS` or `Find Hotels`

## Results Page Signals

Observed Hyatt search URL after applying the corporate/group code:

```text
https://www.hyatt.com/search/hotels/en-US/{DESTINATION}?checkinDate=YYYY-MM-DD&checkoutDate=YYYY-MM-DD&rooms=1&adults=1&kids=0&corp_id=61059&accessibilityCheck=false
```

On the results page, the active search panel showed:

```text
SPECIAL RATE APPLIED:
61059
```

Observed result cards included `VIEW RATES` links preserving `corp_id=61059`:

```text
https://www.hyatt.com/shop/rooms/{PROPERTY_CODE}?checkinDate=YYYY-MM-DD&checkoutDate=YYYY-MM-DD&rooms=1&adults=1&kids=0&corp_id=61059&accessibilityCheck=false
```

When the `Points` switch is enabled, the URL gains:

```text
rateFilter=woh
```

The page also shows `Points Rates Filter Applied` and result cards show both points and cash signals, for example:

```text
25,000 Points/Night
CA$472 Avg/Night
Includes fees before taxes
```

## Workflow

1. Use the user's existing Chrome session when World of Hyatt login state, member pricing, or points availability matters.
2. Set destination, check-in date, checkout date, rooms, and guests.
3. Open `Special Rates Select Rate`.
4. Select `Corporate or Group Code`.
5. Enter `61059` in `Enter Corporate or Group Code`, press Enter if needed, and close/apply the selector.
6. Enable `Use Points` only when requested.
7. Submit with `Find Hotels`.
8. Verify that the results page reflects the requested dates, occupancy, `corp_id=61059`, and `SPECIAL RATE APPLIED: 61059`.
9. If opening `VIEW RATES`, verify the room URL still contains `corp_id=61059`.
10. If using points, verify `rateFilter=woh` and `Points Rates Filter Applied` before reporting point rates.

## Extraction Targets

For each Hyatt result, capture:

- Hotel name and brand.
- Area, address, or distance.
- Cash rate and currency.
- Points rate if `Use Points` is enabled.
- Rate label and whether it is corporate/group, member, standard, prepaid, or flexible.
- Taxes/fees caveat and whether the price is nightly or total.
- Direct URL.
