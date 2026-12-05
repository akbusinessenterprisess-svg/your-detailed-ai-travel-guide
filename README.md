# Your Detailed AI Travel Guide

**Tagline:** Every journey. Every detail. Every destination.

A mobile-friendly travel planning prototype focused on door-to-door journeys.

## What works in the current release

- Responsive journey form with origin, destination hierarchy, traveller count, travel preference and date.
- Browser geolocation for the starting point (only after the traveller taps the location button).
- Country-aware destination search using OpenStreetMap Nominatim.
- Interactive Leaflet map with selectable destination pin and reverse address lookup.
- Origin and destination geocoding when a journey is submitted.
- Estimated road distance and driving duration using the public OSRM routing demo service.
- Road route geometry displayed on the map.
- Quick links to Google Maps driving/transit directions, Rome2Rio and Google Flights search.

## Important limitations

This is an early functional release, not yet a complete AI travel platform.

- The road route and duration are estimates from a public routing service; traffic, road closures, tolls and local restrictions may not be reflected.
- Public OpenStreetMap geocoding and routing services have usage limits and no uptime guarantee. They are not suitable as an unrestricted production backend.
- Public transport, trains, buses, flights, ferries, fares, seat availability, schedules, live disruption alerts and ticket booking are not directly integrated. Links open external services.
- Visa and border guidance is not yet generated or verified by this website. Travellers must confirm requirements with official government and airline sources.
- There is no connected AI model/backend or live journey chat yet. Do not describe this release as an AI-generated itinerary.
- The form does not submit personal journey data to a server.

## Next development milestones

1. Add a secure backend and connect an AI model using a server-side secret (never expose API keys in browser code).
2. Integrate reliable transport providers for India, with source timestamps and live-vs-estimate labels.
3. Add official-source country entry/transit guidance and clear date/passport caveats.
4. Add international transport provider adapters, disruption monitoring and user-authorized booking hand-offs.
5. Replace public demo geocoding/routing endpoints with services suitable for production traffic.

## Deployment

The site is deployed with GitHub Pages through the GitHub Actions workflow in `.github/workflows/pages.yml`.

## Privacy

The current prototype keeps the journey form in the browser. Browser location is requested only after the visitor taps **Use my location**. The site contacts public OpenStreetMap geocoding and OSRM routing services to resolve locations and calculate a road route when the traveller submits a journey.
