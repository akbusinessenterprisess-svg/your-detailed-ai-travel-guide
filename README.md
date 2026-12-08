# Your Detailed AI Travel Guide

**Tagline:** Every journey. Every detail. Every destination.

A mobile-friendly travel planning prototype focused on door-to-door journeys.

## What works in the current release

- Responsive journey form with origin, destination hierarchy, traveller count, travel preference and date.
- Browser geolocation for the starting point (only after the traveller taps the location button), with GPS coordinates reverse-geocoded into a readable place.
- Country-aware destination search using OpenStreetMap Nominatim.
- Interactive Leaflet map with selectable destination pin and reverse address lookup.
- Origin and destination geocoding when a journey is submitted; a selected destination map pin is used as the exact routing coordinate.
- Estimated road distance and driving duration using the public OSRM routing demo service.
- Road route geometry displayed on the map.
- Current destination weather and a daily forecast when the selected travel date falls within the provider's 16-day forecast window.
- Quick links to Google Maps driving/transit directions, Rome2Rio and Google Flights search.

## Important limitations

This is an early functional release, not yet a complete AI travel platform.

- The road route and duration are estimates from a public routing service; traffic, road closures, tolls and local restrictions may not be reflected.
- Public OpenStreetMap geocoding and routing services have usage limits and no uptime guarantee. They are not suitable as an unrestricted production backend.
- Public transport, trains, buses, flights, ferries, fares, seat availability, schedules, live disruption alerts and ticket booking are not directly integrated. Links open external services.
- Visa and border guidance is not yet generated or verified by this website. Travellers must confirm requirements with official government and airline sources.
- The conversational chat panel is present, but Gemini replies are not live: `AI_CHAT_API_URL` is currently blank. A dedicated Cloudflare Worker must be deployed, its `GEMINI_API_KEY` secret configured, and its URL added before chat can answer.
- The AI assistant is not connected yet. The website does not directly verify live fares, public-transport schedules, seat availability, visa rules, bookings or disruption alerts.
- Weather is provided by Open-Meteo: current conditions are shown, and date-specific forecasts are available only within the returned forecast window.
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

The journey form is kept in the browser. Browser location is requested only after the visitor taps **Use my location**. The site contacts public OpenStreetMap geocoding and OSRM routing services to resolve locations and calculate a road route when the traveller submits a journey. When Gemini chat is enabled, the visitor's chat messages and the relevant journey-form fields are sent to the Cloudflare Worker and Google Gemini to generate a response.
