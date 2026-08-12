# 🐕 Doggy Trip

**A public, filterable directory of dog-friendly cafés and restaurants in Romania — with the house rules that decide whether you can actually bring your dog.**

Starting in Bucharest, seeded from a hand-collected list of **175 places** that is already more complete than anything public today.

> **Status:** 🟡 Phase 0 · validating and discovering (before any build)
> **Owner:** Sasha Luca · **Plan:** two-phase, validate-first · **Scope:** Bucharest first

---

## Why Doggy Trip

Dog owners in Romanian cities can't easily find places that welcome their dog — or know the rules before they arrive. Google Maps has no dog-friendly filter, so owners keep private Google Maps lists and share them by hand. The same question loops through Romanian dog-owner Facebook groups week after week.

Doggy Trip turns that workaround into a public, filterable, up-to-date directory that carries each venue's **actual house rules** — so going out with your dog is a ten-second decision, not a research project.

## What makes it different

- **Filters that match reality** — dog size, indoor vs. terrace, dogs on furniture. The exact things that decide whether you can go, which no current option lets you filter on.
- **House rules per venue** — not just "dog-friendly," but the specific conditions, so there are no surprises at the door.
- **Visible freshness** — a "last verified" date and one-tap corrections, so trust is earned and kept rather than assumed.

## Who it's for

- **City dog owners** (primary) — especially owners of medium and large dogs, who get turned away most often by size limits and can't discover them in advance.
- **Venues** (secondary) — cafés, bars, and restaurants that welcome dogs and want the right customers to find them, without repeating the rules.

## Version 1 scope

> This is the **hypothesis** for what v1 could be — the interviews in Phase 0 get to reorder, trim, or overrule it before anything is built. The Phase 1 prototype is deliberately smaller still: two flows, 30 hand-picked places, a flat file. See the [build spec](./docs/product/build-spec.md).

- Map and list of dog-friendly places, seeded from the 175-place Bucharest list.
- Filters: dog size accepted, indoor / terrace only, dogs on furniture, water provided.
- Venue detail page: rules, location, hours, and a "last verified" date.
- One-tap "report a correction" on every venue page.
- "Near me" to find something close, right now.

Reservations, accounts, reviews, photos, and additional cities are deliberately **out of scope for v1**. One city that works beats five that half-work.

## The hard part: freshness

A scrape fills the directory once — it doesn't keep it true. A dog-friendly directory that is often wrong is worse than none, because one bad tip (owner shows up, dog is refused) loses that user for good. **Freshness is the product, not a feature.** In Phase 0 it's an interview question; in the Phase 1 prototype it's a *fake* element you test for trust — the real system is [parked](./docs/parked/data-model.md) until there are users whose trust you can lose.

## Current status

Doggy Trip is in **Phase 0 — validate and discover.** The plan is now a **two-phase, validate-first** one: three weeks of talking to owners before any code, then a deliberately tiny prototype, then a Continue / Stop / Park decision. The old five-phase roadmap has been retired; its earlier work is preserved under [`docs/parked/`](./docs/parked). There is no application code in this repository yet.

## Documentation

The plan lives under [`docs/`](./docs), in three areas: **research** (the plan and the discovery work), **product** (what gets built), and **parked** (deferred until Phase 1 says it's needed).

### 🔬 Research
| Doc | What's inside |
|---|---|
| [The plan](./docs/research/plan.md) | The two-phase, validate-first plan and the gate that ends each phase |
| [Competitive teardown](./docs/research/competitive.md) | The alternatives and the non-product substitutes that are the real competition |
| [Interviews](./docs/research/interviews.md) | Screener, interview guide, prototype test tasks, and synthesis |
| [Findings](./docs/research/findings.md) | The Phase 1 test write-up and the final decision |

### 📦 Product
| Doc | What's inside |
|---|---|
| [Concept](./docs/product/concept.md) | Problem, users, flows, and the fields that decide the visit (hypotheses to test in Phase 0) |
| [Build spec](./docs/product/build-spec.md) | Exactly what Claude Code builds in Phase 1 — two flows, 30 places, flat file |

### 📦 Parked
| Doc | What's inside |
|---|---|
| [`docs/parked/`](./docs/parked) | Legal, monetization, go-to-market, the freshness system, web-vs-native, and the superseded pre-discovery docs — each with a note on what unblocks it |

## Repository structure

```
doggy-trip/
├── README.md                  ← you are here
└── docs/
    ├── research/
    │   ├── plan.md            ← the two-phase plan
    │   ├── competitive.md
    │   ├── interviews.md      ← screener, guide, synthesis
    │   └── findings.md
    ├── product/
    │   ├── concept.md         ← problem, users, flows, fields
    │   └── build-spec.md      ← what Claude Code builds
    ├── parked/                ← everything deferred until Phase 1 needs it
    └── roadmap/
        └── index.html         ← the visual timeline
```

## License

Doggy Trip is **source-available but proprietary** — © 2026 Sasha Luca, all rights reserved. The repository is public so the community can follow along and help keep the data true, but the code and data are not open source and may not be reused commercially without permission. See [`LICENSE`](./LICENSE).

---

_Built for dog owners in Bucharest, and the places that welcome them._
