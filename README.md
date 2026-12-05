# Your Detailed AI Travel Guide

Tagline: Every journey. Every detail. Every destination.

A premium, mobile-friendly starting point for a global AI travel companion focused on complete door-to-door journeys.

## Current release

This repository currently contains a front-end prototype:
- Responsive landing page and journey request form
- Optional browser geolocation permission
- Origin, exact destination, traveller count, date and journey preference fields
- Clear disclosure that live transport data and bookings are not yet connected

## Important limitations

This is not yet a live route planner. It does not currently retrieve schedules, fares, seat availability, visa/entry rules, disruptions or booking inventory. It does not book or pay for travel. Do not treat the form's brief as a confirmed itinerary.

## Planned architecture

1. Geocoding and address resolution
2. Country-aware transport provider adapters (rail, coach, flight, metro, ferry, taxi and walking)
3. Multimodal itinerary comparison and connection buffers
4. Source timestamps, confidence labels and estimated-vs-live data separation
5. Official country entry and transit guidance
6. User-authorized live journey assistant and disruption monitoring
7. Provider-authorized booking links or APIs

## Deployment

The site is a static HTML prototype. It can be published with GitHub Pages from the repository's main branch using the repository Pages settings (Deploy from a branch, root folder). A production backend and provider credentials will be required for live travel services.

## Privacy

The current prototype does not send journey form data to a server. Browser location is requested only after the visitor taps Use my location.
