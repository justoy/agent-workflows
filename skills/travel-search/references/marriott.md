# Marriott Search

Use this reference for Marriott, Marriott Bonvoy, and Marriott-family property searches. It is based on inspection of the user's logged-in Marriott page and a Record & Replay capture on July 2, 2026.

## Corporate Code

The user's Marriott corporate code:

```text
MCO
```

Apply this through Marriott's `Special Rates` control by choosing `Corp/Promo Code`, entering `MCO`, and clicking `Done`. Verify the results page URL contains both `clusterCode=corp` and `corporateCode=MCO` before relying on prices.

## Search Page Signals

Observed controls:

- Destination combobox:
  - Input name: `input-text-Destination`
  - Placeholder: `Where can we take you?`
  - Accessible text: `DESTINATION`
- Date picker:
  - Input name like `input-text-1 night`
  - Placeholder: `Add dates`
  - Accessible label: `date-picker`
- Rooms and guests:
  - Button text: `1 Room, 1 Guest`
- Rates:
  - Button id/name: `Special Rates`
  - Default visible text: `Lowest Regular Rate`
  - In the rate menu, choose `Corp/Promo Code`.
  - Code input label/placeholder observed as `ENTER CODE`.
  - After applying, the collapsed control reads `Corp/Promo Code - MCO`.
- Points:
  - Checkbox id: `usepoints-checkbox`
  - Name: `Use Points/Awards`
- Submit:
  - Button text: `Find Hotels`

## Results Page Signals

Observed Marriott search URL after applying the code:

```text
https://www.marriott.com/search/findHotels.mi?...&clusterCode=corp&corporateCode=MCO&useRewardsPoints=false...
```

On the results page search panel, the special rate control showed:

```text
SPECIAL RATES
Corp/Promo Code - MCO
```

On a hotel room/rate page opened from the results, the room cards showed:

```text
SPECIAL RATE AVAILABLE
```

The room/rate page URL may shorten to `/reservation/rateListMenu.mi`, so rely on visible `SPECIAL RATES Corp/Promo Code - MCO` and `SPECIAL RATE AVAILABLE` as confirmation there.

## Workflow

1. Use the user's existing Chrome session when Marriott Bonvoy login state or member/corporate rates matter.
2. Set destination, dates, rooms, and guests using the visible search form.
3. Open `Special Rates` / `Lowest Regular Rate`.
4. Select `Corp/Promo Code`.
5. Click or focus `ENTER CODE`, enter `MCO`, press Enter if needed, then click `Done`.
6. Confirm the collapsed rate control reads `Corp/Promo Code - MCO`.
7. Use `Use Points/Awards` only when the user asks for points or award availability.
8. Submit with `Find Hotels`.
9. On the results page, verify the requested destination/dates and confirm `clusterCode=corp&corporateCode=MCO` in the URL or `Corp/Promo Code - MCO` in the active search panel.
10. When opening a property's `View Rates`, verify room cards show `SPECIAL RATE AVAILABLE` before reporting corporate-rate prices.

## Extraction Targets

For each Marriott result, capture:

- Hotel/property name and brand.
- Area, address, or distance.
- Cash rate and currency.
- Points rate if award search is enabled.
- Rate label, especially corporate, member, prepaid, flexible, or non-refundable.
- Taxes/fees caveat and whether the price is nightly or total.
- Direct URL.
