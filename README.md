# Tides v1.1.0
Seven-day tide forecasts for stations worldwide.
Static, non-commercial coastal outlook. Deploy the contents of this directory to a GitHub Pages branch root. No API keys or build steps. Enable Pages in Settings → Pages → Deploy from a branch → main → /(root).

Predictions from Open Waters; live observations from the Environment Agency; marine and weather forecasts from Open-Meteo. Actual gauge data is displayed separately from predictions. Data providers may be unavailable or return no suitable station. The app displays errors rather than invented data. Not for navigation. Check the official tide service for the area before going afloat. For the UK, see ADMIRALTY EasyTide.

Install from Safari's Add to Home Screen or Chrome's install menu. The service worker caches only the interface, never external data. Times follow the selected station’s time zone. Near me looks for prediction stations within 80 km using approximate coordinates. The station search remains available when location is denied or a nearby station is unavailable.
