# Actor index: Google Maps Directions API

The primary Actor for this skill, plus the mapping Actors worth chaining when a task needs more than a route. The agent reads this after `SKILL.md` to pick the right Actor for a specific user intent.

| Platform | User intent | Actor ID | Tier | Notes |
|----------|-------------|----------|------|-------|
| Google Maps | Get route options, distance, ETA, and turn-by-turn steps between two points | `johnvc/google-maps-directions-api` | community | Pay per route lookup plus a per-run setup fee. Inputs: `start_addr` / `start_coords` / `start_data_id` plus the matching end fields, `travel_mode`, `distance_unit`, `avoid_tolls`, `avoid_highways`, `avoid_ferries`, `transit_prefer`, `transit_routing`, `time_type`, `time_value`, `hl`, `gl`. One row per origin and destination pair. |

## Chain with other mapping Actors

| User intent | Actor ID | Notes |
|-------------|----------|-------|
| Find and geocode the places to route between | `johnvc/google-maps-places-api` | Returns place IDs and coordinates you can feed into `start_data_id` / `end_data_id` or `start_coords` / `end_coords`. |
| Pull local business results for a metro, then route to them | `johnvc/google-local-api` | Local Pack and business search. Feed the resulting addresses into a route lookup. |
| A reviewer's full Google Maps contribution history | `johnvc/google-maps-contributor-reviews-api` | Reviewer-side data, not routing. |
| Map where a Google Maps reviewer leaves reviews | `johnvc/google-maps-reviewer-geo-profile-api` | Geographic profile of a local guide. |

Routing rule: this Actor answers "how do I get from A to B". It does not find A or B. Any request that starts with "find the nearest" or "list the stores in" belongs to the places or local Actor first, then this one.

## How to extend

1. Search candidates: `apify actors search "google maps directions" --json --limit 20 --user-agent apify-awesome-skills/apify-google-maps-directions-api 2>/dev/null`
2. Fetch the input schema: `apify actors info "johnvc/google-maps-directions-api" --input --json --user-agent apify-awesome-skills/apify-google-maps-directions-api 2>/dev/null`
3. Add a row above with the user intent that should trigger it.

Note: `Tier` here is `community` because these are third-party Actors published by John Cole on the Apify Store, not Apify-maintained Actors.
