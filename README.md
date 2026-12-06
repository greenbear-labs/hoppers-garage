# Hopper's Garage

A cheerful cartoon car-fixing game for little kids, built to be played on a tablet as an installable web app (PWA). Hopper the grasshopper mechanic and Bolts, a floaty robot helper, run a garage with three bays.

- **Title screen**: tap the big green button.
- **The garage**: three numbered bays, each with a car and three job bubbles above it. Tap a bay and Hopper hops over to it, then you zoom into that bay.
- **A bay**: the car sits on the lift with its three jobs as big bubbles. Each bubble has a dotted line to the part of the car that needs fixing (mud, rust, dents, leaves in the grille, a flat or bald tire, stuff on the seats, or a smoking engine). Tap a bubble to start that job. Tap the car to honk it.
- **Jobs** (short "task" minigames, about 10 to 30 seconds each):
  - Wash: scrub the mud off with a sponge.
  - Rust: sand the rust off, then spray fresh paint over the grey spots.
  - Dents: bonk each dent three times with a rubber mallet.
  - Radiator: vacuum leaves, a sock, a feather and other stuff out of the grille.
  - Seats: vacuum crumbs, fries, popcorn and toys off the seats.
  - Tire swap: tap off four nuts, drag the old tire away, drag the new one on, tap the nuts back.
  - Pump: tap the pump to blow up a flat tire.
  - Parts: drag the broken battery, filter and spark plug to the bin, then drag new ones into their matching outlines.
  - Scrub: drag greasy parts into the bubble tub and swish them until they shine.
  - Wires: plug each wire into the socket with the same color and shape.
  - Oil: twist off the cap, press and hold to pour oil to the star, put the cap back.
- **Car rotation**: eight cars take turns (Bubbles the mini, Chug the pickup, Dash the racer, Pip the taxi, Mossy the jeep, Scoop the van, Hook the tow truck, Lulu the camper). When all three jobs on a car are done it bounces, confetti flies, you earn a star, and the car drives out while the next one rolls in with new jobs.
- **No losing**: nothing can fail. Wrong moves just bounce back with a soft boop. If a child stops for 3 seconds, a glove shows the move to make.
- Progress (stars, cars in each bay, finished jobs) is saved on the device in localStorage (`hg-save-v1`); the speaker button's setting is `hg-muted`.

Everything is drawn in code on a single canvas (flat CalArts-style cartoon shapes with thick outlines), with synthesized sound effects, so there are no image or audio files apart from the app icons.

## Hosting

It is a plain static site with no build step: serve the repository root as-is. Every path is relative, so it works at a subdomain root or under any subpath (for example `arcade.greenbearlabs.com/games/hoppers-garage/`). HTTPS is required for offline support.

To install on an iPad: open the URL in Safari, tap Share, then **Add to Home Screen**. It then launches full screen and works offline. It works in landscape and portrait.

## Updating

`sw.js` caches every file for offline play. When you change any file, bump `VERSION` in `sw.js` so installed copies fetch the new version, and add any new files to its `FILES` list.

## Running locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```
