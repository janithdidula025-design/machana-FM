MACHANA FM PWA

GitHub Pages deployment:
1. Extract this ZIP.
2. Upload index.html, manifest.webmanifest, sw.js and the icons folder to the same GitHub Pages root/folder.
3. Commit and wait for GitHub Pages to publish.
4. Open the HTTPS GitHub Pages URL and use the Install button (or browser menu > Install app / Add to Home Screen).

Important:
- Service worker and PWA installation require HTTPS (GitHub Pages provides HTTPS).
- Offline mode caches the app interface only. Live radio audio requires internet.
- The station list starts with built-in entries, then tries the Radio Browser public directory. Directory availability and stream links can change.
- Some broadcasters block third-party playback or change stream URLs; those stations may still fail to play.

New update: On launch, the app queries the public Radio Browser directory and adds up to 50 additional stations marked Sinhala with HTTPS stream URLs. The number available depends on the directory at runtime; it will not invent stations or fake stream links.
