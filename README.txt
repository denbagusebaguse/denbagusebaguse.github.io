KEEPWATCH: SPOT THE SCAM (v1)
Play now: open index.html in any phone or desktop browser (best when served over https).

Files: index.html (game), data.js (all scenarios, easy to edit/add), manifest.json + sw.js (installable app, works offline), icon-192.png, icon-512.png.

Make an Android app (no coding):
1. Upload this folder to any https host (Netlify Drop, GitHub Pages, Cloudflare Pages).
2. Go to pwabuilder.com, paste the https link, choose Android, download the package.
3. Sign it and upload the .aab to Google Play Console (one-time developer fee).
Alternative: open the folder in Android Studio as a WebView app, or wrap it with Capacitor.

Add levels: copy a level object in data.js, add cards ({kind, from, ..., scam:true/false, tell, why}).
