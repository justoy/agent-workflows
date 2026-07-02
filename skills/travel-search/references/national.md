# National Car Rental Search

Use this reference for National, Emerald Club, and nationalcar.com car-rental searches. It is based on a Record & Replay capture from July 2, 2026 using the user's logged-in Chrome session.

## Account Codes

The user's observed National leisure account codes:

```text
xz45a20
XZ45345
```

Use these only when the user asks for the recorded National leisure/corporate-style search or asks to compare account codes. Do not expose the user's Emerald Club name or private profile details in results unless the user explicitly asks.

## Search Page Signals

Start from:

```text
https://www.nationalcar.com/en/members.html
```

Observed logged-in member page controls:

- Pick-up location:
  - Combobox title: `LOCATION*`
  - Suggestions include airport entries such as `San Francisco International Airport (SFO) San Francisco, CA 94128, US EMERALD AISLE`
- Dates:
  - Toggle/button descriptions: `Pick Up Date` and `Return Date`
  - Calendar table title such as `August 2026`
  - Day cells expose month/day descriptions such as `August 5` and `August 8`
- Times:
  - Menu items expose values such as `9:30 AM`, `12:30 PM`, and `5:00 PM`
- Account/coupon panel:
  - Button title: `ACCOUNT NUMBER ... / COUPONS`
  - Text field title: `ACCOUNT NUMBER`
  - Button title: `ADD COUPON +`
- One-way rental:
  - Button title: `DIFFERENT RETURN`
  - Return-location combobox title: `LOCATION (RETURN)*`
  - Return suggestions include entries such as `Los Angeles International Airport (LAX) Los Angeles, CA 90045, US EMERALD AISLE`
- Submit:
  - Button title: `CHECK AVAILABILITY`

## Workflow

1. Use the user's existing Chrome session when Emerald Club login state, stored account numbers, or Emerald Aisle access matters.
2. Open `https://www.nationalcar.com/en/members.html`.
3. Set the pick-up location through `LOCATION*`; choose the matching airport/city suggestion.
4. Select pick-up and return dates through `Pick Up Date` and `Return Date`.
5. Set pick-up and return times from the time menus. The recording used 9:30 AM pick-up and 5:00 PM return.
6. Open `ACCOUNT NUMBER ... / COUPONS` when account-code changes are needed. Enter an account code in `ACCOUNT NUMBER`; add coupon fields only when the user provides coupon codes.
7. For one-way rentals, choose `DIFFERENT RETURN`, set `LOCATION (RETURN)*`, and choose the matching return suggestion.
8. Click `CHECK AVAILABILITY`.
9. Verify the select-vehicle page reflects the requested route, dates, times, and account context before extracting rates.

## Results Page Signals

Observed result URL shape:

```text
https://www.nationalcar.com/en/reserve.html#/car_select
```

Observed result-page signals:

- Header route/date summary such as `SFO Aug 5 at 9:30 AM` and `LAX Aug 8 at 5:00 PM`.
- Account summary button showing `ACCOUNT NAME`, the applied account label, and `Estimated Total`.
- Heading: `Select Vehicle`.
- Filters:
  - `ALL FILTERS`
  - `VEHICLE TYPE`
  - `PASSENGERS`
- Sort/count text such as `11 Results sorted by Price Low to High`.
- Policy access through `KEY FACTS & POLICIES`.

Observed National vehicle-card fields:

- Emerald Aisle card:
  - `EMERALD CLUB EXCLUSIVE BENEFIT`
  - `Emerald Aisle`
  - `Includes Midsize or larger vehicles`
  - Daily rate and estimated total, such as `$129.31 / day` and `$695.40 Est. Total`
- Standard vehicle cards:
  - Vehicle class, such as `Economy`, `Compact SUV`, `Midsize`, or `Full Size`
  - Example model, such as `Mitsubishi Mirage or similar`, `Hyundai Kona or similar`, `Toyota Corolla or similar`
  - `FEATURES & PRICING`
  - Transmission such as `AUTOMATIC`
  - `Number of People`
  - `Luggage Quantity`
  - Daily rate and estimated total
  - Rate flags such as `Custom Rate` and `Unlimited Miles`
  - `SELECT` button

## Extraction Targets

For each National result, capture:

- Provider: National.
- Pick-up and return locations.
- Pick-up and return dates/times.
- Account-code label or code used, if relevant to the comparison.
- Vehicle class and example make/model.
- Emerald Aisle availability and benefit text when shown.
- Passenger, luggage, and transmission details.
- Daily rate and estimated total.
- Mileage/rate labels such as `Unlimited Miles` and `Custom Rate`.
- Direct URL or note that National uses the `reserve.html#/car_select` in-session route.

Compare by estimated total first unless the user asks for daily-rate ranking. Treat National prices as session-sensitive because the hash URL may not fully preserve all search state.
