# VaxMap PWA prototype

## Files
- `index.html`: application UI and client-side logic
- `manifest.webmanifest`: installable PWA metadata
- `sw.js`: app-shell and Leaflet library caching
- `icons/`: install icons

## Deploy to Vercel
1. Put these files in the repository root.
2. Import the repository into Vercel and deploy as a static site.
3. Ensure the site is served over HTTPS.
4. Open the deployed URL in a supported browser.
5. Load the app once while online, then use the browser's Install App option.

## Testing
- Online: test clinic cards, search, map, filter, location permission, voice search, and booking.
- Offline: after loading once online, enable airplane mode and reopen the installed app. The app shell and sample clinic list should load. External map tiles, geocoding, live booking, and remote availability require internet.
- Voice search uses the browser SpeechRecognition API where available and may require microphone permission and an internet connection.

## Important limitations
- Login is a visual/demo bypass only; it is not authentication.
- Clinic records are sample hardcoded data.
- Cal.com availability is simulated while `CONFIG.PROXY_URL` is empty.
- The `server.js` backend is not included in this static PWA package. Deploy it separately and configure `CONFIG.PROXY_URL`.
- Browser support for voice input varies.
