MOTORLOG — version 2.1

GITHUB PAGES / IPHONE
1. Create a new GitHub repository (do not upload any private backup files).
2. Extract this ZIP and upload the contents of the motorlog folder directly into the repository root, including index.html, manifest.json, sw.js and the PNGs.
3. In repository Settings > Pages, select Deploy from a branch, main, /(root), then Save. Open the published HTTPS URL in Safari.
4. Tap Share > Add to Home Screen. Open the app online initially to cache its files for offline use.

DESKTOP: open index.html directly to try the interface. Local storage on file:// varies by browser. Use the hosted HTTPS version for normal use. Data does not move automatically between devices, between the file and website or between different browser storage contexts. Export a JSON backup and import on the other device. Keep backup files private; they contain vehicle identifiers.

SETUP: Garage > Edit profile. A Renault Duster 2016 profile is pre-created, with unknown identifiers/variant left blank. Company allowance defaults to 150 litres per month, resetting on day 1. Change both to match your company policy. Log prior chip refills for the current cycle to get a correct balance. Each vehicle has its own allowance settings. This is not linked to ADNOC/company systems.

FUEL: Log every refill, including personal fuel. Enter actual litres, date and odometer. Mark full tanks only when filled to full. Mileage uses full-to-full intervals and includes intervening partial fills. Estimated litres are shown in allowance, excluded from measured mileage. Rewards points can be entered manually; estimates require effective points/AED and fuel price or receipt total and fuel price. No fixed conversion assumed.

RENEWALS: In-app countdowns only (no background notifications). Generic SUV illustration, not an exact 3D model.

BACKUP: Settings > Export JSON backup regularly. Fuel CSV is also available. Import replaces current data. Never publish backups to GitHub.


UPGRADING FROM V1: Export a JSON backup first. Replace the files in your existing GitHub Pages repository, at the same website address; do not erase website data. The app retains the original localStorage key and adds journey/analysis arrays to older records. V1 backups can also be imported. Open online and refresh to load the new service worker.

JOURNEYS: Quick visits need only a date and destination. Detailed journeys can include departure/arrival, optional odometers or distance, stops, costs and map links. Start a journey and finish later. Distances with both odometers take precedence. Missing fields are not zero. Journey fuel uses independently known litres if entered, otherwise distance divided by the saved mileage estimate. It never deducts chip allowance.

INSIGHTS: Search past destinations, optionally by origin. Averages use known values only. Next-trip fuel is estimated using the current measured mileage. Forecast is a linear extrapolation of logged chip refills, not a guarantee.

AI EXPORT: Select date range, destination, sections and question; generate, review, copy and paste into ChatGPT. Private identifiers are omitted; review destination names and free-text service descriptions before sharing. The app does not send anything automatically. Paste replies into the Insights Library to save them as text.

No live GPS tracking, photo attachments or embedded AI API are included. Browser storage is local and does not sync across devices.

ARTWORK: Realistic model illustration for Duster profiles; colour and trim may differ. Other models show a neutral placeholder. The bundled WebP is cached for offline use.
