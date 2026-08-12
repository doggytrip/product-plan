# Build spec

*What Claude Code builds in Phase 1 (Weeks 5–6). Written in Phase 0, Week 4, from what survived the interviews. A spec, not a wish list.*

> **The sticky note:** two flows, 30 places, flat file. If a Claude Code session starts pulling toward data pipelines, auth, or a re-verification queue — close it and come back here.

---

## Scope — hard boundaries

**In:**
- **Two flows only.**
  1. Find a place I can go to right now.
  2. Decide whether I believe what this screen tells me (the trust flow).
- **30 places**, hand-picked from the 175, in a flat **JSON or CSV** file.
- The **freshness signal** ("last verified") and the **correction affordance** — shown but non-functional. We're testing whether people notice and trust them, not whether they work.
- **Web, mobile viewport.**

**Out (do not build):**
- No scraper, no Places API, no database.
- No accounts, no login.
- No reviews, no photos.
- No venue side, no admin, no claim-a-page.
- No re-verification queue, no confidence scoring (that's [parked](../parked/data-model.md)).
- No native app — the native question doesn't exist yet.

## Data — the 30-place seed file

Flat file. Fields come from what the interviews ranked as decisive (see [`concept.md`](concept.md)). Placeholder shape until Week 4 finalises the field list:

```json
{
  "id": "",
  "name": "",
  "area": "",
  "lat": 0,
  "lng": 0,
  "rules": {
    "dog_size": "",          // ranked field — confirm in interviews
    "indoor_or_terrace": "", // ranked field — confirm in interviews
    "on_furniture": "",      // ranked field — confirm in interviews
    "water_provided": false  // keep only if it survives the interviews
  },
  "last_verified": "YYYY-MM-DD",  // shown to the user; correction is faked
  "hours": "",
  "maps_url": ""
}
```

Trim or reorder these to match the ranked list. Don't carry a field nobody said they use.

## Flow 1 — Find a place now

Location (or pick an area) → filter on the decisive fields → map + list → tap a venue for detail + directions.

## Flow 2 — Decide whether to trust it (the interesting one)

Venue detail shows the house rules and a **"last verified" date**. A **"something's wrong / report a correction"** affordance is visible. Neither does anything behind the scenes — the test is whether people *read* the rules, *notice* the freshness, and *reach for* the correction.

## Deploy

Somewhere you can send a link to. Static hosting is enough — it's a flat file and two screens.

---

*Out for Phase 1, Weeks 5–6: working prototype, deployed, link ready for the Week 7 test sessions ([Appendix C](../research/interviews.md#appendix-c--prototype-test-tasks)).*
