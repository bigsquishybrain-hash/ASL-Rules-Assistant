# ASL Rules Assistant

Offline-capable web app (PWA): ASL Sequence of Play tracker, IFT / Morale / Rally / Close Combat engine, and a searchable rulebook digest with chart tables.

## Rules in play
- **Game picker** (top bar): core ASL or any of 23 HASL and Chapter Z modules. A module's own rules sit above the core rules.
- **Rules in Play tab**: switch optional chapters E, F, G, H, J, K, W and the published HASL errata on or off, and type in your own house rules and scenario SSRs (with the rule numbers they change and, optionally, the phase they belong to). These are saved on the device.
- Precedence: your rules > errata > module > optional chapters > core A-D. Wherever a higher layer names a rule (Turn Phases, Rules Library, the rule drawer), it is flagged and shown next to the base rule.
- **Ask tab**: ask a rules question in plain English. Answers use only the rules in play and cite both the base rule and whatever changes it. Inside the Claude app it uses Claude directly; on GitHub Pages it needs your own Anthropic API key (Ask tab > Claude API key), which stays on the device and is sent only to api.anthropic.com. Ask needs a connection; everything else works offline.

## Files
- `index.html` : the entire app (rule data embedded, about 3 MB)
- `manifest.webmanifest`, `icon-*.png`, `apple-touch-icon.png` : install metadata
- `sw.js` : service worker for offline use

## Publish with GitHub Pages
1. Put all files in the root of a repo (or a `/docs` folder).
2. Repo Settings > Pages > Deploy from a branch > pick the branch and folder > Save.
3. Open `https://<your-user>.github.io/<repo>/` once while online.

## Install
- **iPad / iPhone (Safari):** Share > Add to Home Screen.
- **Android (Chrome):** menu > Install app (or Add to Home screen).

After the first load it runs offline. Sequence of Play state is saved on the device.

## Updating
Replace `index.html`, then change `VERSION` in `sw.js` (for example `asl-rules-v2`) and commit. Devices pick up the new copy the next time they open the app online.

## Solo desks (fan rules)
- `solo/` : ASL Solo Rules Desk. The full ASL Rules Assistant plus a switch between two fan solo systems, PBS (Play Both Sides v32) and SASL MGP / SASL++.
- `solo-opfor/` : ASL Solo Opfor Desk. The combined opfor desk plus the same switch.

PBS and SASL MGP / SASL++ are by Andrea Fantozzi and are not official MMP rules. SASL MGP / SASL++ also need the official SASL rules (chapter S), which are not included.
