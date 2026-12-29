# Cloudflare Architecture Lab

A small drag-and-drop designer for Cloudflare architectures. It runs in your browser as one HTML file, with no install, no server and no account.

You can use it in 2 ways:

- **Building mode:** an empty canvas for drawing Cloudflare diagrams, like a solutions architect would.
- **Learning mode:** load a scenarios file, pick a case, build your answer, then press **Check** to compare it with the reference design.

## Getting started

1. Download `index.html`.
2. Open it in a modern browser (Chrome, Edge, Firefox or Safari).
3. Drag products from the left tray onto the canvas and connect them.

Your work is saved in the browser's local storage, so it is still there when you open the file again.

## Building mode

- Drag products onto the canvas and connect blocks by dragging from one dot to another.
- Pick a link type: traffic, tunnel, identity, logs, or "feature of" (for features that run inside another product, such as rate limiting inside WAF).
- Set options on a block, such as the SSL/TLS mode or WAF features.
- **Export** saves the diagram as a JSON file; **Import** loads it back.

## Learning mode

1. Open **Library** and load a scenarios file (for example, `cases.json`).
2. Use the scenario picker to search, filter by level and hide solved cases.
3. Read the brief, build your design, and press **Check**.

Check shows:

- correct, missing and wrong products and links, with missing ones drawn as dashed lines;
- which settings you got right;
- a score, with bonus points above 100% for optional products and settings;
- an explanation for each part of the reference design.

Your best score for each case is saved, so you can track your progress.

## Scenario files

Scenarios are plain JSON (`cf-lab/library-1` format). Each case has:

- `id`, `title`, `level` (Easy, Medium, Hard or Expert) and `areas`;
- `brief`: the customer story;
- `assets`: customer-side blocks that are already on the canvas;
- `solution`: the reference nodes and edges, the expected settings, optional items and products to avoid.

The included `cases.json` has 4 sample cases, from an Easy bakery website to a Hard logistics company with Magic Transit, Zero Trust and data localization.

## Other features

- Light, dark and system themes
- Undo
- Resizable product tray and side panel
- **Library → Erase all saved data** resets the Lab

## Disclaimer

This is a personal learning tool. It is not made by, endorsed by, or connected to Cloudflare, Inc. Cloudflare and its product names are trademarks of Cloudflare, Inc. Always check the [Cloudflare documentation](https://developers.cloudflare.com/) for current product behaviour.
