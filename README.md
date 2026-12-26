# fc-mobile-tracker
FC Mobile Career Tracker — H2H Edition
A lightweight installable web app (PWA) designed for Android. It tracks H2H matches you enter and calculates lifetime stats locally in your browser.
Included
Manual H2H match logging (date, score, opponent, season, notes)
Lifetime W/D/L, win rate, goals for/against, goal difference
Recent form, current/best winning streak, clean sheets, average goals
Season breakdown and searchable-by-result match history
Screenshot OCR helper (Tesseract.js CDN; verify every suggested score)
JSON backup/restore and CSV export
Offline app shell after first successful load (OCR needs internet)
Install on Android
Host this folder on an HTTPS static host (GitHub Pages is one free option).
Open the hosted URL in Chrome on Android.
Open Chrome menu (⋮) → Add to Home screen or Install app.
Launch FC Tracker from your home screen.
A PWA cannot be installed reliably from a local file:// URL. It needs HTTPS (or localhost for development).
Data and privacy
Match records are stored in this browser's localStorage. They are not synced to an FC Mobile account or cloud. Clearing browser data or uninstalling/resetting the browser can erase records. Export JSON backups regularly and keep a copy somewhere safe. Importing a backup merges matches by ID.
Important limitations
This app does not connect to EA/FC Mobile servers and cannot automatically retrieve historical lifetime match records.
Screenshot OCR is experimental. It only suggests a score; the user must verify it and save the match.
This is a first version focused on H2H. Other game modes are not included.