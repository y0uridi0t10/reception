# Fahad & Ayisha — Reception Invitation

A standalone responsive invitation website. No build tools or npm installation are required.

## Run locally (Windows)
1. Extract the folder.
2. Open the folder in File Explorer.
3. Click the address bar, type `cmd`, and press Enter.
4. Run `python -m http.server 8000`
5. Visit http://localhost:8000

You can also open `index.html` directly, but the local server is recommended.

## Add your music
Copy your MP3 into `assets/music/` and name it exactly:
`reception.mp3`
Then reload the page and tap PLAY MUSIC. Browsers require a user tap before music can start.

## Add your couple photo / WhatsApp preview
Replace `assets/images/og-image.jpg` with your photo/crop (1200x630 recommended).
After deploying, change the `og:image` and `twitter:image` meta tags in `index.html` to the full public URL, e.g. `https://your-domain.com/assets/images/og-image.jpg`.
Social platforms need a publicly reachable absolute image URL; local files will not appear in link previews. Preview caches may take time to refresh.

## Event details currently set
- Sunday, 31 January 2027
- 6:30 PM – 10:00 PM (India Standard Time)
- Reem Convention Centre, Aluva - Perumbavoor KSRTC Road, Mudickal, Kerala 683547, India
- Parents: V M Muhammed & Hazeena Muhammed; Siyad P H & Shainy Siyad

Edit these directly in `index.html` if needed.
