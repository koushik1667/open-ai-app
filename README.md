# AI Travel Guidance App

A lightweight single-page app that helps users build a travel plan using either:

- **Live AI mode** via OpenAI API (user provides API key), or
- **Offline smart mode** with built-in itinerary and budget guidance.

## Features

- Destination, trip length, budget style, and travel style inputs.
- Preferences text box for personalization.
- Optional OpenAI API key input for real AI-generated itineraries.
- Offline fallback guide when key is missing or API call fails.
- Responsive UI with quick highlight chips.

## Run locally

Because this is a static app, you can run it with any static server.

### Option 1: Python

```bash
python3 -m http.server 8000
```

Then open: <http://localhost:8000>

## Notes

- API key stays in the browser memory for the current session and is not persisted.
- For production, route API requests through a backend to protect credentials.
