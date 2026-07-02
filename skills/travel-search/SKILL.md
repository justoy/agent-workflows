---
name: travel-search
description: Search travel providers and compare hotel or car-rental availability, cash rates, points rates, room types, vehicle classes, and booking options. Use when Codex needs to find hotels, travel lodging, or rental cars, especially provider-specific searches such as Hilton, Marriott, Avis, or other chains added later.
---

# Travel Search

## Overview

Use this skill as the shared entry point for travel searches, including hotels and rental cars. Keep provider-specific behavior in one-level reference files so new providers can be added without bloating this main workflow.

## Provider Routing

- For Hilton-family hotel searches, read `references/hilton.md`.
- For Marriott-family hotel searches, read `references/marriott.md`.
- For Hyatt-family hotel searches, read `references/hyatt.md`.
- For IHG-family hotel searches, read `references/ihg.md`.
- For Avis car-rental searches, read `references/avis.md`.
- For National car-rental searches, read `references/national.md`.
- For Hertz car-rental searches, read `references/hertz.md`.

## Standard Inputs

Gather or infer:

- Destination, property name, pick-up location, or drop-off location.
- Check-in/check-out dates for hotels, or pick-up/drop-off dates and times for cars.
- Rooms, adults, and children for hotels.
- Driver age, residency, one-way rental preference, and vehicle class for cars.
- Cash, points, awards, or both.
- Loyalty program constraints, status, certificates, free-night awards, corporate/rate codes, or flexible-date preference.
- Ranking preference such as lowest cash price, lowest points price, best location, best redemption value, preferred brand, lowest total car-rental cost, or preferred vehicle class.

Use concrete dates in outputs. If the user uses relative dates such as today or tomorrow, resolve them before searching.

## Execution Rules

1. Prefer provider-specific URLs and semantic browser automation over coordinate replay.
2. Use the user's existing Chrome session when login state, loyalty account data, points balance, member-only rates, or saved payment/traveler details may affect results.
3. Avoid exposing private account details unless the user explicitly asks for them.
4. Capture enough evidence for each recommendation: provider, name or vehicle class, location, dates/times, price, taxes/fees caveat, points rate when relevant, room type or vehicle model, capacity, sold-out state, and direct URL.
5. Distinguish visible nightly rates from total trip cost. If only nightly rates are visible, say so.
6. Treat availability and prices as time-sensitive. Include the search timestamp when reporting results.

## Output Format

Return a compact comparison table first. Use columns that fit the task:

- Provider or chain.
- Hotel/property or vehicle class.
- Area or distance.
- Cash rate and currency.
- Points rate.
- Room type or vehicle model.
- Key caveats.
- Direct link.

Then add a short recommendation explaining the tradeoff. For points comparisons, compute approximate cents per point only when both cash and points prices are visible, and label it approximate.
