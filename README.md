# Dear 2027 · Vision Scrapbook

A responsive, installable scrapbook-style vision board.

## Run it
- Open `index.html` directly for the core experience.
- For installability/offline caching, serve this folder over HTTPS or localhost. For example, from this folder run `python -m http.server 8000`, then open `http://localhost:8000`.
- On Android Chrome, use the browser menu → **Install app** / **Add to Home screen**. On iPhone Safari, use **Share → Add to Home Screen**.

## Included
- Five chapters with the supplied inspiration images
- Responsive layout for desktop and phone
- Drag-and-drop photo rearrangement on desktop
- Add your own photos from device storage
- Edit captions, remove any photo (including built-in inspiration cards), and view images full-screen
- Restore the original chapter photos and card order with Reset layout
- Includes the supplied ContriTrack project banner and Gumroad inspiration screenshot, both shown fully without cropping
- Includes a 3:2-style scrapbook cover image at `assets/cover-2027.png` for Handshake submission
- Saves custom photos, captions and card order in this browser's local storage
- PWA manifest and service worker for install/offline shell

## Important
- User-added photos are stored locally in the browser on that device. Exported scrapbook details do not contain the actual photo files.
- This is an installable web app (PWA), not a native app-store package. It can be installed on supported phones from the browser; a native iOS/Android store binary is not included.
