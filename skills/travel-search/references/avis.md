# Avis Car Rental Search

Use this reference for Avis, Avis Preferred, and avis.com car-rental searches. It is based on a Record & Replay capture from July 2, 2026 using the user's logged-in Chrome session.

## Discount Codes

The user's observed Avis AWD codes:

```text
B771090
B579600
```

Prefer the AWD code the user explicitly requests. Use `B771090` when the user refers to the recorded Avis AWD workflow, because the user confirmed this is the intended Avis AWD code. Use another AWD only when the user asks for it or when comparing discount codes.

If the user mentions a code in prose that differs from the `awd_number` value they provide, treat the URL parameter as authoritative unless they clarify otherwise. Report the ambiguity briefly in the final result.

Do not expose the user's account name, points balance, or other profile details in results unless the user explicitly asks.

## Search Page Signals

Start from:

```text
https://www.avis.com/en/home
```

Observed logged-in home page controls:

- Pick-up location:
  - Label text: `PICK-UP LOCATION`
  - Combobox accessible description: `Enter pick-up location or delivery address`
  - Airport suggestions include entries such as `San Francisco Intl Airport (SFO) San Francisco, United States`
- Different return location:
  - Checkbox next to `Return to different location`
  - Drop-off combobox accessible description: `Select drop-off location`
- Pick-up date/time:
  - Date input placeholder: `Select dates`
  - Calendar day buttons expose full accessible dates such as `Wednesday, August 5th, 2026`
  - Time combobox values such as `09:30 AM`
- Drop-off date/time:
  - Date input placeholder: `Select dates`
  - Time combobox values such as `05:00 PM`
- Driver/residency:
  - Driver age may be disabled and displayed as `Driver's Age: 25+`
  - Residency may be disabled and displayed as `Residency : US`
- Discount:
  - Button text: `Discount Applied`
  - Discount dialog includes a `Coupon Code` text field and a close button
  - Some AWD entries may require selecting a `Purpose of travel` value such as `Leisure` before the dialog can close/apply.
- Submit:
  - Button text: `Show cars`

## Workflow

1. Use the user's existing Chrome session when Avis Preferred login state, saved discount codes, or member rates matter.
2. Open `https://www.avis.com/en/home`.
3. Enter the pick-up airport/city code or location in `Enter pick-up location or delivery address`; choose the matching suggestion.
4. Select the pick-up date and drop-off date from the calendar. If the user gives relative dates, resolve them to concrete dates before interacting with the calendar.
5. Set pick-up and drop-off times. The recording used 9:30 AM pick-up and 5:00 PM drop-off.
6. For one-way rentals, select `Return to different location`, enter the drop-off airport/city code or location in `Select drop-off location`, and choose the matching suggestion.
7. Open `Discount Applied`, clear the existing field only if changing codes, enter the desired AWD/coupon value, and close/apply the dialog. Verify the search URL or resulting availability URL carries the expected `awd_number`.
8. Click `Show cars`.
9. Verify the vehicle availability URL reflects requested locations, dates, times, age, residency, brand, and AWD before extracting prices.

## Availability URL

Observed successful availability URL shape:

```text
https://www.avis.com/en/reservation/vehicle-availability?dropoff_suggestion_type_code=AIRPORT&pickup_hour=09&pickup_location_region=NAM&pickup_minute=30&pickup_am_pm=AM&pickup_day=05&pickup_month=08&pickup_suggestion_type_code=AIRPORT&pickup_year=2026&residency_value=US&return_hour=05&return_minute=00&return_am_pm=PM&return_day=08&return_month=08&return_year=2026&pickup_location_code=SFO&return_location_code=LAX&age=25&country=us&locale=en-US&brand=avis&awd_number=B771090
```

Confirmed `B771090` SFO-to-LAX example:

```text
https://www.avis.com/en/reservation/vehicle-availability?dropoff_suggestion_type_code=AIRPORT&pickup_hour=09&pickup_location_region=NAM&pickup_minute=30&pickup_am_pm=AM&pickup_day=05&pickup_month=08&pickup_suggestion_type_code=AIRPORT&pickup_year=2026&residency_value=US&return_hour=05&return_minute=00&return_am_pm=PM&return_day=08&return_month=08&return_year=2026&pickup_location_code=SFO&return_location_code=LAX&age=25&country=us&locale=en-US&brand=avis&awd_number=B771090
```

Important parameters:

- `pickup_location_code`: pick-up airport or station code, such as `SFO`.
- `return_location_code`: drop-off airport or station code, such as `LAX`.
- `pickup_day`, `pickup_month`, `pickup_year`: pick-up date.
- `return_day`, `return_month`, `return_year`: drop-off date.
- `pickup_hour`, `pickup_minute`, `pickup_am_pm`: pick-up time.
- `return_hour`, `return_minute`, `return_am_pm`: drop-off time.
- `age`: driver age bucket or age value.
- `residency_value`: residency country, such as `US`.
- `brand`: `avis`.
- `awd_number`: active Avis AWD code. Verify this matches the intended code.

## Results Page Signals

Observed result page text:

- `AVAILABLE VEHICLES`
- Vehicle count such as `( 15 )`
- Filters:
  - `Vehicle Type`
  - `Transmission`
  - Sort menu default: `Recommended`
- Tax caveat:
  - `Additional charges, taxes and fees may apply if optional goods and services are later selected`
  - `Total Price includes all taxes and fees.`
- Discount confirmation:
  - `Your savings are reflected below.`

Observed vehicle-card fields:

- Vehicle class heading, such as `Economy`, `Compact`, `Intermediate`, `Full-Size`, `Standard SUV`, `Minivan`, or `Midsize Electric`.
- Example model text, such as `CHEVROLET SPARK OR SIMILAR`, `KIA SOUL OR SIMILAR`, or `TOYOTA COROLLA OR SIMILAR`.
- Fuel type when shown, such as `Gasoline`.
- Passenger, door, and bag icons/text.
- Rate label such as `Discounted Rate`.
- Daily rate, such as `$34.00 /day`.
- Total price, such as `$208.49 total incl taxes and fees`.
- `Select` button.

Observed `B771090` results from the July 2, 2026 recording for SFO pick-up August 5, 2026 9:30 AM and LAX return August 8, 2026 5:00 PM:

- `Full-Size`, `TOYOTA CAMRY OR SIMILAR`, `Discounted Rate`, `$36.00 /day`, `$221.93 total incl taxes and fees`.
- `Intermediate`, `TOYOTA COROLLA OR SIMILAR`, `Discounted Rate`, `$34.00 /day`, `$208.94 total incl taxes and fees`.
- `Compact`, `KIA SOUL OR SIMILAR`, `Discounted Rate`, `$34.00 /day`, `$208.49 total incl taxes and fees`.
- `Economy`, `CHEVROLET SPARK OR SIMILAR`, `Discounted Rate`, `$34.00 /day`, `$208.49 total incl taxes and fees`.

Opening `Select` can reveal rate choices such as:

- `Best for Flexibility`
- `Best Price`

Capture these only when the user wants booking-condition details or asks you to choose a rate type.

## Extraction Targets

For each Avis result, capture:

- Provider: Avis.
- Pick-up and drop-off locations.
- Pick-up and drop-off dates/times.
- AWD code used, if relevant to the comparison.
- Vehicle class.
- Example make/model.
- Passenger, door, and luggage capacity when visible.
- Fuel or EV indication when visible.
- Rate label, daily rate, and total price including taxes/fees.
- Cancellation/prepay condition if a rate option is opened.
- Direct URL preserving the search parameters.

Compare by total trip cost first unless the user asks for daily-rate ranking. Call out when two vehicle classes share the same daily rate but differ in total cost.
