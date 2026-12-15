SPADES - installable web app for Netlify

Put it online (easiest way, from a laptop):
1. Unzip this file. You get a folder called "spades-pwa".
2. Go to https://app.netlify.com/drop and sign in (a free account works).
3. Drag the whole "spades-pwa" folder onto that page.
4. Netlify gives you a web address like https://something.netlify.app

Put it on your phone's home screen (Android, Chrome):
1. Open that netlify.app address in Chrome on your phone.
2. Tap the three dots at the top right, then "Install app" or "Add to home screen".
   Chrome may also pop up an "Install" banner on its own.
3. The Spades icon appears on your home screen and opens full screen like an app.
   After the first visit it also works with no internet.

iPhone: open the address in Safari, tap Share, then "Add to Home Screen".

Updating the game later:
- Replace index.html with the new version.
- In sw.js, change VERSION = 'spades-v1' to 'spades-v2' (then v3, and so on).
- Drag the folder onto your site's "Deploys" page in Netlify again.
