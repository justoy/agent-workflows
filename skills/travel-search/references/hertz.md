# Hertz Car Rental Search

Use this reference for Hertz, Gold Plus Rewards, and hertz.com car-rental searches. It is based on a Record & Replay capture from July 2, 2026 using the user's logged-in Chrome session.

## Discount Codes

The user's observed Hertz CDP code:

```text
1982822
```

Use `1982822` when reproducing the recorded/default Hertz search.

Do not expose the user's account name or private profile details in results unless the user explicitly asks.

## Search Page Signals

Start from:

```text
https://www.hertz.com/us/en
```

Observed home/search controls:

- Pickup location:
  - Label/static text: `Pickup & Drop-Off Location`
  - Combobox title: `Pickup & Drop-Off Location`
  - Suggestions include entries such as `San Francisco - San Francisco International Airport (SFO) San Francisco, CA Open 24 hours`
- Different drop-off:
  - Text/control: `Same Drop-Off Location`
  - Combobox title: `Drop-Off Location`
  - Suggestions include entries such as `Los Angeles - Los Angeles International Airport (LAX) Los Angeles, CA Open 24 hours`
- Submit:
  - Button title: `View vehicles`

The recording also interacted with a modal close icon on page load. If a modal blocks the form, close it before searching.

## Vehicle URL

Observed Hertz vehicle-list URL shape:

```text
https://www.hertz.com/us/en/book/vehicles?pid=SFOT15&pdate=2026-08-05T09%3A30%3A00&did=LAXT15&ddate=2026-08-09T17%3A00%3A00&CDP=1982822&travelType=LEISURE&pCountryCode=US&ownershipType=CORPORATE&age=25
```

Equivalent recorded/default URL with explicit time parameters:

```text
https://www.hertz.com/us/en/book/vehicles?CDP=1982822&age=25&ddate=2026-08-09T17%3A00%3A00&did=LAXT15&dtime=17%3A00&ownershipType=CORPORATE&pCountryCode=US&pdate=2026-08-05T09%3A30%3A00&pid=SFOT15&ptime=09%3A30&travelType=LEISURE
```

Important parameters:

- `pid`: pick-up station code, such as `SFOT15`.
- `did`: drop-off station code, such as `LAXT15`.
- `pdate`: pick-up date/time in ISO-like format.
- `ddate`: drop-off date/time in ISO-like format.
- `ptime` / `dtime`: pick-up/drop-off time when present.
- `CDP`: active Hertz CDP code.
- `travelType`: observed as `LEISURE`.
- `ownershipType`: observed as `CORPORATE`.
- `pCountryCode`: observed as `US`.
- `age`: driver age.
- `sippCode` and `rateQuoteIds`: may appear after selecting or focusing a vehicle; preserve them when continuing an existing selection, but do not invent them for new searches.

## Discount Workflow

Observed discount controls on the vehicle page:

- Button title: `1 Discounts applied Edit`
- Modal heading: `Apply Discount`
- CDP combobox label: `Corporate Discount Program (CDP)`
- Saved option: `MICROSOFT LEISURE`
- Option: `Use a new CDP`
- New-CDP input: `Discount / CDP / Club code`
- Separate input: `Promotional coupon (PC)`
- Buttons: `Apply`, `Clear`, and a close button

Important: do not enter CDP codes in `Promotional coupon (PC)`. The recording showed this error when a CDP was put in the PC field:

```text
We're sorry, but this code does not exist. Please try again.
```

To apply a CDP:

1. Open `1 Discounts applied Edit`.
2. Open `Corporate Discount Program (CDP)`.
3. Choose `Use a new CDP` if changing away from a saved CDP.
4. Enter the code in `Discount / CDP / Club code`.
5. Click `Apply` or close/update the search once the URL reflects the intended `CDP=...`.
6. Verify the resulting vehicle URL contains the intended `CDP` parameter before extracting rates.

## Results Page Signals

Observed route summary:

```text
San Francisco - San Francisco International Airport (SFO) Aug 05 | 9:30 AM
Los Angeles - Los Angeles International Airport (LAX) Aug 09 | 5:00 PM
```

Observed result-card fields:

- Vehicle class, such as `Vehicle determined upon pick-up`, `Small SUV 2WD`, `Standard 2/4 Door`, `Economy 2/4 Door`, `Midsize SUV AWD`, `Minivan`, or `Large Luxury Sedan`.
- Example model, such as `Managers Special or similar`, `Chevrolet Trax or similar`, `Kia K5 or similar`, or `Ford Focus or similar`.
- Passenger and luggage counts as compact numbers, such as `5 2`.
- Drivetrain such as `2WD` or `AWD`.
- MPG when shown.
- Rate condition such as `Pay later with free cancellation` or `Pay now and save`.
- Daily rate and comparison/strikethrough-like amount when shown.
- Estimated total, labeled `est. total`.
- Savings text such as `Save 15%` or `Save 5%`.

## Extraction Targets

For each Hertz result, capture:

- Provider: Hertz.
- Pick-up and drop-off locations.
- Pick-up and drop-off dates/times.
- CDP code used and whether it came from a saved CDP or `Use a new CDP`.
- Vehicle class and example make/model.
- Passenger, luggage, drivetrain, MPG, and EV/hybrid hints when visible.
- Rate condition.
- Daily rate, estimated total, and savings label.
- Direct URL preserving the search parameters.

Compare by estimated total first unless the user asks for daily-rate ranking. Verify that a visible discount error is not still active before relying on rates.
