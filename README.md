# Violet

## Run
Upload this folder to any static HTTPS host (GitHub Pages, Cloudflare Pages, Netlify), or run `python3 -m http.server` here and open http://localhost:8000.

## Add tracks without rebuilding
1. Put `catalog.json` in a public GitHub repo (or any CDN that allows CORS).
2. In the app: My Playlist > Cloud catalog, paste its HTTPS URL (for GitHub, the raw.githubusercontent.com link) and tap Load.
3. Edit the JSON and reload the app. CDN caching can delay changes by a few minutes.

To set it for every visitor, change `manifest:''` in index.html to your URL once.

Required fields: id, title, url. Optional: artist, cover, colors (two hex), mood, genre, bpm, trending, lyrics (LRC) or lyricsUrl. List newest tracks last. Only publish audio and lyrics you have the right to distribute.

## Commercial APIs
- Spotify: needs OAuth. Keep any client secret on your own backend, never in this file. Full playback uses the Web Playback SDK with Premium. Development Mode requires the app owner to have Premium and allows 5 users, so it isn't a route to a public app. Spotify audio can't be used as a plain `url` here.
- Anghami: I know of no public developer API. Plan on a partnership agreement and a backend proxy.
- Audius (used for online search): open catalog. Check its current API terms and key requirements before launch.
