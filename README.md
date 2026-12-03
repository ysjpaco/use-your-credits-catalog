# Use Your Credits — card catalog

`cards.json` is the list of credit cards and their recurring statement credits used by the
**Use Your Credits** iPhone app. The app downloads this file every time it opens.

## Updating benefits

1. Open `cards.json` on GitHub and click the pencil (Edit) icon.
2. Change what you need. Keep each credit's `id` the same — the app uses it to match credits.
   - Add a credit: add a new entry with a new unique `id`.
   - Remove a credit: delete its entry (the app flags it "No longer offered"; it never deletes it for you).
3. **Increase `version` by 1** and set `lastUpdated` to today's date.
4. Click **Commit changes**. The app picks it up next time it opens (GitHub can take ~5 minutes to serve the new file).

## Format

```json
{
  "version": 1,
  "lastUpdated": "2026-11-30",
  "cards": [
    {
      "id": "amex-platinum",
      "name": "Platinum Card",
      "issuer": "American Express",
      "annualFee": 895,
      "color": "#A7A9AC",
      "credits": [
        {
          "id": "amex-platinum-uber-cash",
          "name": "Uber Cash",
          "amount": 15,
          "cadence": "monthly",
          "note": "Extra $20 in December.",
          "requiresEnrollment": false
        }
      ]
    }
  ]
}
```

`cadence` is one of `monthly`, `quarterly`, `semiannual`, `annual`, `every4years`. Periods are
calendar-based; `every4years` runs in 4-year blocks starting Jan 1 (2024–2027, 2028–2031, ...).
Older app versions that don't know a cadence ignore the whole update and keep their saved copy.

`usesPerPeriod` is optional (default `1`). Use it for credits you can claim more than once per
period, e.g. two $10 DoorDash promos a month: `"amount": 10, "usesPerPeriod": 2`. `amount` is
always the value of one use.

`color` is optional: the card's real color as a hex code (e.g. `"#C8A24A"` for gold). The app
shows it as a small card swatch. Cards without one show gray.

Benefit details were gathered from public sources in November 2026 and may be out of date —
always check your card's official terms.
