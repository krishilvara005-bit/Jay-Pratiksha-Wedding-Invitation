# Jay & Pratiksha – Wedding Invitation

A mobile-first animated wedding invitation (plain HTML, CSS and JavaScript – no build step).

## Structure
```
index.html          page markup
css/style.css       all styles
js/script.js        all behaviour (door intro, countdown, effects, RSVP, music)
assets/images/      photos and artwork
assets/audio/       background-song.mp3 (starts when the seal is tapped, loops)
```

## Run it
Open `index.html` in a browser, or serve the folder:
```
python3 -m http.server 8000
```
then visit http://localhost:8000

## Publish
Upload the whole folder (keep the structure) to any static host
(Netlify, GitHub Pages, Vercel, etc.). Google Fonts load from the internet.

## Change things
- Music: replace `assets/audio/background-song.mp3` (same file name).
- Photos: replace files in `assets/images/` (same names) or edit the `src` in `index.html`.
- Text, dates, venues: edit `index.html`.
