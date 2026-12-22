# ShelfSense AI

Photo in. Cash rescued. Expiry, stock and margin guard for small shops that
cannot afford silent losses.

Built by Collins Agbe for the A1Asset AI Studio Hackathon, track
#8 Open/Wildcard.

## Problem
Small retailers lose cash to expired goods, stockouts and slow movers hidden
in notebooks. The loss is rarely visible until the money is already gone.

## Solution
ShelfSense turns one shelf or invoice photo into:
- extracted inventory the owner reviews and confirms
- a live risk board: cash tied up, cash at expiry risk, shop health score
- a cash-rescue simulator: markdown and bundle levers estimate naira
  recovered this week, with a +7 day stress test
- WhatsApp-ready clearance and supplier reorder cards in English, Pidgin,
  Hausa, Yoruba or Igbo, with figures fact-locked across languages

## A1Asset AI Studio workflow
1. Capture a shelf photo, invoice or notebook page in AI Studio.
2. Studio vision extraction returns structured product, quantity, expiry and
   cost rows. Owner confirms before anything enters stock.
3. A deterministic risk engine ranks cash at risk. No model opinion in the
   money math.
4. Cash-rescue simulator estimates recovery from markdowns and bundles.
5. Studio language generation renders WhatsApp action cards with the exact
   engine figures in five languages.

Full node-by-node design, extraction JSON contract and demo honesty notes:
[`ai-studio/README.md`](ai-studio/README.md). The app also ships a live
pipeline inspector showing each Studio step and the current run payload.

## Demo honesty
The public demo has no API key, so extraction is simulated with seeded
presets and labeled in the UI. The review, edit and accept flow is real, and
all money math, rescoring, simulation and cards run live from the same
state. Demo data is fictional; no customer data leaves the browser.

## Run locally
Open `index.html` in any modern browser. No build step or API key required.

## Demo script (2 minutes)
See [`docs/demo-script.md`](docs/demo-script.md).

## Roadmap
- Live Studio vision extraction from shelf photos
- WhatsApp daily action alerts
- Supplier reorder messages with price history
- Multi-shop benchmarking for distributors
- Offline-first mobile capture for low-connectivity markets
