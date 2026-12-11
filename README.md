# Trailblaze Transport website demo

A responsive, dependency-free single-page website for the Trailblaze Transport concept. The site uses the official crimson, asphalt black, chrome-silver, and white palette; its full logo is displayed at its 220-pixel minimum screen width with a fine white outline on dark headers.

## Run locally

Open `index.html` in a browser, or serve this directory with any static file server. For example:

```sh
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Demo interactions

- **Estimate a rate:** choose a sample vehicle and distance band. The rates are illustrative and are not live Trailblaze Transport prices.
- **Track a shipment:** use `RL-2026-1048` or `RL-2026-2037` to view sample status updates. No GPS or dispatch data is connected.
- **Preview a booking request:** fill in the contact form to see a local demo confirmation. The form does not transmit or persist submitted details and does not create a real booking.
- **Contact us:** open the official Facebook page to message the team or visit the Instagram profile.
- **City suggestions:** start typing in a pickup or drop-off field to see Metro Manila and Luzon city suggestions. Street addresses and other free-text locations are also accepted. The list follows the [PSA PSGC 2Q 2026 release](https://github.com/Tenasia/ph-psgc) (30 June 2026).
- **Leadership and About:** introduces the seven founding partners and their operational roles. SLA and insurance terms are flagged for verification before launch.

This front-end prototype has no backend, database, or external API. It bundles Barlow Condensed ExtraBold Italic for headlines and the Inter variable font for body text; both are SIL Open Font Licensed, with license texts in `assets/fonts/`.
