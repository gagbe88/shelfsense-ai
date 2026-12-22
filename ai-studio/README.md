# ShelfSense in A1Asset AI Studio

ShelfSense is designed as an AI Studio workflow. The public demo runs the
deterministic risk engine and cash-rescue simulator locally and labels its
extraction step as simulated, because a public page cannot hold a Studio API
key. In production the same pipeline runs inside A1Asset AI Studio.

## Workflow nodes

1. **Capture** — owner sends a shelf photo, supplier invoice photo, notebook
   page, or stock list into the Studio workflow.
2. **Vision extraction (Studio model)** — reads product name, quantity,
   expiry date and unit cost per line. Output is structured JSON, never free
   text, so figures cannot drift between steps.
3. **Validation + owner confirmation** — duplicate products merge, low
   confidence rows are flagged, and nothing enters stock until the owner
   accepts the extracted rows. This human checkpoint is deliberate: a wrong
   expiry date costs real money.
4. **Deterministic risk engine** — ranks cash at risk from days to expiry,
   stock cover (quantity / daily sales) and sales velocity. No model opinion
   in the money math; same input, same score, auditable by the owner.
5. **Cash-rescue simulator** — markdown and bundle levers estimate naira
   recovered this week versus letting stock expire, with a +7 day stress test.
6. **Fact-locked language alerts** — WhatsApp-ready clearance and supplier
   reorder cards in English, Pidgin, Hausa, Yoruba and Igbo. The naira
   figures are injected from the risk engine payload and are identical in
   every language; the language model only renders the words around them.

## Extraction prompt contract

The Studio vision node is instructed to return only JSON matching:

```json
{
  "rows": [
    {
      "name": "string",
      "qty": 0,
      "days_to_expiry": 0,
      "unit_cost_ngn": 0,
      "confidence": 0.0
    }
  ],
  "unreadable": ["string"]
}
```

Rules: never invent a product that is not visible; put anything uncertain in
`unreadable`; confidence below 0.85 must be confirmed by the owner.

## Why AI Studio is load-bearing

Remove Studio and ShelfSense loses its input: small shops do not keep clean
spreadsheets, they keep shelves, invoices and notebooks. Vision extraction is
the bridge from that reality to structured inventory. The risk engine then
turns inventory into one decision list, and Studio language generation turns
the decision into a WhatsApp card the trader, staff or supplier can act on the
same day, in their own language, with figures that cannot be mistranslated.

## Demo honesty

- Public demo extraction is simulated with seeded presets and labeled in the
  UI. Uploading a photo shows the same review-and-confirm flow.
- All money math in the demo is real and runs live: change a quantity, drag
  the markdown lever, or turn on the +7 day stress test and every figure,
  card and pipeline payload updates from the same state.
- Demo stock data is fictional. No customer data leaves the browser.
