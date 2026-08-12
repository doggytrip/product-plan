# Data Model & Freshness Strategy

This is the core of the whole product, and the part most likely to make or break it. A scrape fills the directory once. **It does not keep it true.** A dog-friendly directory that is often wrong is worse than none, because one bad tip (owner shows up, dog is refused) loses that user for good.

**Freshness is the product, not a feature.**

---

## Venue fields

| Field | Values | Why it matters |
|---|---|---|
| Name, address, location | Text, geo point | Find and map the place |
| Venue type | Cafe, restaurant, bar, bakery | Context and future filters |
| Indoor policy | Inside allowed / terrace only / outdoor only | Decides winter and weather use |
| Max dog size | Small / medium / large / any | The rule that most often blocks owners |
| Dogs on furniture | Allowed / not allowed | Common surprise at the door |
| Water provided | Yes / no | Nice-to-have that owners value |
| Leash required | Yes / no | Sets expectations |
| House notes | Free text | Anything the fixed fields miss |
| Source | Owner list / community / venue | Judge how much to trust it |
| Last verified | Date | Shown to users, drives re-checks |
| Confidence | Count of confirmations vs reports | Flags entries that need a look |

---

## How rules get in, and stay true

- **Seed:** import the 175 places as the starting set.
- **Capture rules community-first.** You and owners fill the rules. Do not depend on venues to do it. Venues correct their page later, once traffic makes it worth their while.
- **Show freshness.** Every page carries a "last verified" date so users self-adjust their trust.
- **Make correcting trivial.** A one-tap report on every page, which bumps the entry up the re-check queue.
- **Re-verify on a schedule.** Oldest and most-reported entries get checked first. This is a routine, not a one-off.

---

> **Gate before scaling:** a written, repeatable answer to "how does this data stay correct six months from now." No answer, no growth.
