# claude-skill-google-maps-directions-api

A [Claude and agent skill](https://agentskills.io/specification) that returns Google Maps directions as structured JSON, powered by the [Google Maps Directions API](https://apify.com/johnvc/google-maps-directions-api?fpr=9n7kx3&fp_sid=skillrepo) on Apify. Installs in Claude Code, Cursor, and other skills-compatible agents.

## What it does

Give it a start and an end point, as an address, GPS coordinates, or a Google Maps place ID, and it returns every route option for that pair: distance, travel time, the roads or transit lines used, turn-by-turn steps, a per-mode travel-time summary, resolved coordinates for both endpoints, and a shareable Google Maps link. Driving, transit, walking, cycling, flight, and two-wheeler modes. No Google Cloud project or API key of your own.

## Install

```bash
npx skills add johnisanerd/claude-skill-google-maps-directions-api
```

The skill lives in the `apify-google-maps-directions-api/` folder. You can also copy that folder straight into your agent's skills directory.

## Powered by

- Actor: [Google Maps Directions API](https://apify.com/johnvc/google-maps-directions-api?fpr=9n7kx3&fp_sid=skillrepo) (pay per route lookup, MCP-ready)
- Companion skill: [claude-skill-logistics-and-delivery-routes](https://github.com/johnisanerd/claude-skill-logistics-and-delivery-routes)
