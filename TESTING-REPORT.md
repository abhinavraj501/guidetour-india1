# Phase 3 Testing Report: Restaurants and Hotels

Date of build: 12 December 2026

## How it was tested
The page's JavaScript was run in an automated browser simulator (jsdom) with **mock** OpenStreetMap responses. **No live Overpass server was contacted**, and nothing was tested on a real phone or browser. Live results depend on OpenStreetMap coverage and server availability.

## Automated results (all passed)

| Test | Result |
|---|---|
| Script syntax check | Passed |
| Food tab: cards built from mock data | 3 cards from 4 records (unnamed record skipped) |
| Stay tab: cards built from mock data | 3 cards (hotel, guest house, resort) |
| Nearest-first sorting | Passed |
| Cuisine filter (Indian) | 1 result |
| Vegetarian filter | 2 results |
| Accommodation type filter (Resort) | 1 result |
| Name search | Passed, and "No results match" message shown for no match |
| Distance change (radius) | Triggers one new request |
| Detail view | Address, cuisine, phone link, website link, opening hours, amenity tags shown |
| Missing information | Shown as "Not available", never invented |
| Rating, reviews, price, availability | Always shown as not available from this data source |
| Unsafe website value (`javascript:`) | Blocked |
| Script injection in a place name | Shown as plain text, not run |
| Network failure | Clear message with a Try again button |
| Server error (HTTP 429) | Same message |
| Empty result | Clear message with suggestions |
| All 32 destinations x Food and Stay | No errors |
| Existing features (overview, map, search, home map) | Still working |

## One bug found and fixed during testing
A privacy sentence with an apostrophe broke the page script. It was fixed and re-tested before this release.

## What you must test yourself after hosting

1. Open **Hyderabad**, tap **Food**. A list of real restaurants should appear within a few seconds. Change **Within** to 5 km and 10 km.
2. Tap a cuisine chip, the vegetarian chip, and type part of a name in the search box.
3. Tap **Details** on a restaurant. Check the address and phone against Google Maps.
4. Tap **Directions**. The plane plays and Google Maps opens.
5. Open **Stay** for Hyderabad, Jaipur and **Araku Valley**. Small towns may show few or no results. That reflects OpenStreetMap coverage, not a fault.
6. Try **Goa**. The map point is an area centre, so results may look off-centre. A note says so.
7. Turn off your internet and open Food. You should see the error message and Try again.
8. Tap **Save** inside a detail view, then check Saved Places.

## Known limits
- **No ratings or reviews anywhere.** OpenStreetMap does not contain them.
- **No prices or availability, and no reservations.** The site says so on screen.
- **Photos are rare.** Only places whose OpenStreetMap entry has a photo show one.
- **Distances** are straight-line from the destination's map point, not road distances.
- **Overpass servers are free public services.** They can be busy or rate-limited. The site tries a second server, then shows an error.
- At most 200 places are fetched per search.
