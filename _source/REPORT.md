# Aditya OS: fix report
## Bugs found and fixed
1. Background music started as off until the Music icon was tapped. Now on by default, starts on first tap; off is remembered.
2. Music icon showed "off" at load regardless of state. Now matches.
3. Wallpaper cards showed photos only. Cards now play videos, muted and looping, photo as fallback.
4. .gitattributes stored videos in Git LFS (GitHub Pages serves only the pointer file). Exempted.
5. Phone unlock: icons enter from corners, sides and bottom. Web view keeps blur/fade with dock rising.
## Tested (Chromium, local server, real media)
Desktop + mobile size: music play/pause/resume; 3 gallery videos; cinematic mode, all 5 videos, back to normal; no page errors or missing requests. Desktop: 5 cards and background video play.
## Not tested / known issues
Real iPhone, Safari, Firefox, live hosting. YouTube section and Spotify section not exercised. Not every button clicked. CV, map and "cinematic mode/index.html" pages not audited. No code minification.
Six videos play at once on web view; heavy on weak machines. wallaper/ and cinematic mode/ hold duplicate videos (kept).
