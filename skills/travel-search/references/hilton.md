# Hilton Search

Use this reference for Hilton, Hilton Honors, and Hilton-family property searches. It is based on a Record & Replay capture from July 2, 2026.

## Search URL

Prefer opening a parameterized Hilton search URL.

```text
https://www.hilton.com/en/search/?query={DESTINATION}&arrivalDate={YYYY-MM-DD}&departureDate={YYYY-MM-DD}&flexibleDates=false&numRooms={ROOMS}&numAdults={ADULTS}&numChildren={CHILDREN}&corporateCode={CORPORATE_ID}
```

Useful parameters:

- `query`: destination text.
- `arrivalDate`: check-in date, `YYYY-MM-DD`.
- `departureDate`: check-out date, `YYYY-MM-DD`.
- `flexibleDates`: usually `false`.
- `numRooms`: number of rooms.
- `numAdults`: total adults.
- `numChildren`: total children.
- `room1ChildAges`: optional child ages, often blank when no children.
- `room1AdultAges`: optional adult ages, often blank.
- `corporateCode`: Hilton corporate ID.
- `sessionToken`: optional Hilton-generated search session token. Preserve it
  when continuing from a user-provided Hilton URL, but do not invent one.
- `specialRateTokens`: optional Hilton rate filters when exposed by the site.

If a direct URL lands on the `Find a Hotel` form instead of visible result cards,
submit the search or use the current browser URL after Hilton generates
`/en/search/`. Do not report Hilton rates until the result cards or room/rate
page visibly confirm the requested dates, occupancy, and special-rate context.

## Special Rates

The user's Hilton employee/corporate rate code:

```text
Corporate ID: 1040268
```

When searching Hilton for the user, apply this code through `corporateCode` in
the search URL or through `Modify/Change Special Rates` / the Hilton
corporate/special-rate field when available. Verify that the results page
indicates the corporate or special rate was accepted before relying on the shown
prices. A search form showing `Special rates ... 1 rate selected` is evidence
that the rate was entered, but it is not enough to report hotel prices unless
result cards or room/rate pages are visible.

## Search Page Signals

Observed accessible labels:

- `Find a Hotel`
- `Where to? (Required)`
- `Where to?. Begin typing to filter results.`
- Hilton account menu such as `Hi, {first name}` when signed in.

Collect search result cards with:

- Property name and brand.
- Area, address, or distance.
- Cash rate and currency.
- Points rate if shown.
- Availability, sold-out, or flexible date hints.
- Direct result URL.

## Room and Rate Pages

Observed room URL shape:

```text
https://www.hilton.com/en/book/reservation/rooms/?ctyhocn={PROPERTY_CODE}&arrivalDate={YYYY-MM-DD}&departureDate={YYYY-MM-DD}&room1NumAdults={ADULTS}
```

Adding `redeemPts=true` switches to points shopping when supported:

```text
https://www.hilton.com/en/book/reservation/rooms/?ctyhocn={PROPERTY_CODE}&arrivalDate={YYYY-MM-DD}&departureDate={YYYY-MM-DD}&redeemPts=true&room1NumAdults={ADULTS}
```

Use accessible controls by label:

- `Use Points & Money` for points shopping.
- `Modify/Change Special Rates` for rate filters.
- `Select currency` for currency changes.
- `More Rates` or `More Prices Available` for detailed rates.
- `Hide sold out rooms` when sold-out inventory is noisy.
- `Connecting Rooms` if the user needs adjacent rooms.
- `Compare 2 rooms` if comparing room types.

Observed text patterns:

- `Standard Room Reward ... Points For First Night`
- `Premium Room Reward ... Points For First Night`
- `Prices include fees in {currency}`
- `Price includes ... mandatory charge per stay, but excludes taxes and government charges`

## Extraction Targets

For each Hilton hotel or room, capture:

- Hotel or room name.
- Cash rate and currency.
- Points rate and whether it is standard or premium.
- Occupancy notes such as `Sleeps 2` or `Sleeps 4`.
- Notable room features such as workspace, microwave, kitchen, view, or accessible.
- Sold-out state.
- Direct URL.

When both cash and points are visible, compute approximate redemption value:

```text
(cash rate before taxes and fees / points required) * 100
```

Label it approximate because Hilton may exclude taxes, government charges, and mandatory fees from visible prices.
