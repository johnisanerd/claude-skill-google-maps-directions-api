# Gotchas: Google Maps Directions API (johnvc/google-maps-directions-api)

Cost guardrails, error recovery, and input quirks. The agent reads this on demand when building inputs or when a run fails.

## Cost guardrails

Pricing model: pay per event. Four events fire, and two of them dominate:

| Event | Price at the time of writing | When it fires |
|---|---|---|
| Setup | $0.01 | Once per run, at startup |
| Directions lookup | $0.015 on the free tier, about $0.0149 with volume discounts | Once per origin and destination pair |
| Actor start | $0.00005 | Once per run (per GB of memory, this Actor runs at 128 MB) |
| Result | $0.00001 | Per dataset row |

So a single route lookup costs roughly $0.025 all in. Confirm live prices with `apify actors info "johnvc/google-maps-directions-api" --json --user-agent apify-awesome-skills/apify-google-maps-directions-api 2>/dev/null` and read `pricingInfo`.

The cost driver is the number of origin and destination pairs, not the number of route options returned. Leaving `travel_mode` at `best` gives you driving, transit, walking, and cycling in one paid lookup, which is cheaper than four mode-specific runs.

Batch math, since one run covers one pair:

- 10 lanes: about $0.25.
- 100 lanes: about $2.50.
- 1,000 lanes: about $25.
- 50 lanes refreshed daily for a month: about 1,500 lookups, roughly $37.

Suggested confirmation thresholds:

- Rough estimate over $5: warn the user.
- Rough estimate over $20: get explicit confirmation before running.
- Always present cost as "around $X", not a guarantee.

Before a loop, count the pairs and multiply. Deduplicate identical pairs and cache results that do not need to be fresh, since a static distance rarely changes between runs.

## Common errors

| Error | Cause | Fix |
|-------|-------|-----|
| `result_type` of `error`, `error_type` `MissingRequiredParameter` | No origin or no destination given | Supply at least one of `start_addr` / `start_coords` / `start_data_id`, and the same for the end. |
| `directions_found` false plus a `note` | Points resolved, but that mode has no route between them | Switch `travel_mode` to `best`, or pick a mode that exists for the region. |
| Route resolved to the wrong city | Ambiguous address string | Add state or country to the address, or pass `start_coords` and `end_coords`. |
| Flight or two-wheeler returns nothing | Mode is region and route limited | Fall back to `best` and read `durations` for what is actually available. |
| Toll or highway still in the route | Avoidance flags are preferences | Expected. Google returns a toll route when there is no alternative. |
| Transit preferences had no effect | `transit_prefer` and `transit_routing` only apply in transit mode | Set `travel_mode` to `transit`. |

## Actor-specific notes

- No field is strictly required by the schema, but a run needs one origin field and one destination field to produce a route. The schema prefills a New York to Boston example.
- Precedence for each endpoint: coordinates beat place ID, place ID beats address.
- One pair per run. There is no waypoints input and no multi-stop optimization. Batches are loops of runs.
- `durations` is the cheapest way to compare modes. It is a flat per-mode summary of the same trip on one row.
- `best_duration` and `best_distance` mirror the first entry in `directions`, which is the recommended option.
- `distance` and `duration` are numeric (meters and seconds) and are the right fields for math. The `formatted_` variants are display strings shaped by `distance_unit`.
- Transit rows can carry `cost` and `currency` (the fare), `start_time`, `end_time`, named `stops`, and `service_run_by` for the operator. Treat all of these as present only when the option has them.
- `elevation_profile` shows up on some options, useful for cycling and walking legs. Do not promise it.
- `places_info` returns the resolved `data_id` and `gps_coordinates` for both endpoints. Reuse those IDs on later runs to skip ambiguity.
- `google_maps_directions_url` opens the same route in a browser, which is the easiest thing to hand a human for verification.
- `fetched_at` is an ISO 8601 timestamp. Use it to age out cached routes.
- For recurring corridors, save one Apify task per route and attach a schedule, instead of rebuilding the input each time.
