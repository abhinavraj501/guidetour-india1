# GuideTour India

Explore India. Plan Better. Travel Smarter.

A static travel-guide website: 32 Indian destinations with an interactive OpenStreetMap map, search, travel-cost estimates, trip planner, language options and voice search.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole website (HTML, CSS, JavaScript and your logo in one file). |
| `data/COORDINATES.md` | Coordinates of all 32 destinations and their verification status. |
| `data/destinations-coordinates.csv` | Same data for Excel or Google Sheets. |
| `robots.txt` | Lets search engines read the site. |
| `DEPLOY-GITHUB-PAGES.md` | Step-by-step hosting guide. |
| `TESTING-REPORT.md` | What was tested in Phase 3, and what you should test. |

## What it connects to (all free, no keys)

| Service | Used for | Notes |
|---|---|---|
| Leaflet 1.9.4 from cdnjs.cloudflare.com | Map library | If blocked, the map shows a message and the rest of the site works. |
| OpenStreetMap tiles | Map pictures | Light use only; heavy traffic needs another tile provider. |
| Nominatim | Typing a start place or an unlisted place | Only runs when the user clicks. 1 request per second limit. |
| OSRM demo server | Real road distance | Only runs when the user clicks. No uptime guarantee. |
| Wikipedia REST API | Destination photo and summary | Photo credit link is shown. |
| Overpass API (OpenStreetMap) | Nearby restaurants, hotels and stays (Food and Stay tabs) | Runs only when a Food or Stay tab is opened or the distance changes. Two public servers are tried in turn. Fair-use limits apply. |
| Wikimedia Commons | Photo of a place, only if its OpenStreetMap entry has one | Hidden if it fails to load. |
| Google Maps links | Directions and place search | Plain links only, no API key. |

Every request has an error message. If a service is down or blocked, the site keeps working with estimates.

## Data honesty

- Costs and times are **estimates** from distance formulas, not live fares.
- Restaurants and hotels come from OpenStreetMap volunteers. Coverage in India is incomplete. There are **no** ratings, reviews, prices, room availability or reservations.
- There is **no** live ticket data.
- Saved places and profile are stored only in the visitor's own browser.
- Payments are **not** connected.

## Known notes

- The file contains a few unused duplicate functions left from earlier edits. They are harmless.
- Browser location needs HTTPS. GitHub Pages provides it.
