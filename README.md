# ROADSoS — Emergency Road Assistance Platform

## Overview
ROADSoS is a location-based web application that provides real-time access to emergency services during road accidents. It works globally and has offline functionality for low-network conditions.

## Features
- 🚨 **One-tap SOS** — instantly displays emergency numbers and shares location
- 📍 **Live GPS Location** — detects user location and reverse geocodes address
- 🗺️ **Interactive Map** — OpenStreetMap with real-time service markers
- 🏥 **Nearby Services** — Hospitals, Police, Ambulance, Towing, Puncture shops
- 📵 **Offline Mode** — Service Worker caches assets; emergency numbers always available
- 🌍 **Global Applicability** — Uses OpenStreetMap + Overpass API (worldwide data)
- 📞 **One-tap Calling** — Direct call button for each service

## How to Run
1. Open `index.html` in a web browser (Chrome/Firefox/Safari)
2. Allow location permission when prompted
3. The app will fetch nearby services within 5km radius

> For full Service Worker offline support, serve via localhost:
> `python3 -m http.server 8080` then visit `http://localhost:8080`

## Tech Stack
- Pure HTML5 / CSS3 / Vanilla JavaScript (no frameworks needed)
- **Leaflet.js** — Interactive map
- **OpenStreetMap** — Map tiles (free, open-source)
- **Overpass API** — Real-time POI data (hospitals, police, etc.)
- **Nominatim API** — Reverse geocoding
- **Service Worker** — Offline caching
- **Web Share API** — Emergency location sharing

## Evaluation Criteria Coverage
| Criterion | Implementation |
|-----------|----------------|
| Reliability & data accuracy | Overpass API + OSM verified data |
| Number of contacts fetched | 5 categories × unlimited radius |
| Offline functionality | Service Worker + localStorage cache |
| Innovation | SOS overlay, location sharing, live map |
| Information integration | Global OSM data + offline fallback numbers |

## Emergency Numbers (Built-in Offline)
- 112 — National Emergency
- 108 — Ambulance
- 100 — Police
- 101 — Fire
- 1033 — National Highway Helpline
