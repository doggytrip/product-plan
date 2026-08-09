# 🐕 Doggy Trip

**A public, filterable directory of dog-friendly cafés and restaurants in Romania — with the house rules that decide whether you can actually bring your dog.**

Starting in Bucharest, seeded from a hand-collected list of **175 places** that is already more complete than anything public today.

> **Status:** 🟡 Planning · prototype in progress
> **Owner:** Sasha Luca · **Version:** 1.0 · **Scope:** Bucharest first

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

- Map and list of dog-friendly places, seeded from the 175-place Bucharest list.
- Filters: dog size accepted, indoor / terrace only, dogs on furniture, water provided.
- Venue detail page: rules, location, hours, and a "last verified" date.
- One-tap "report a correction" on every venue page.
- "Near me" to find something close, right now.

Reservations, accounts, reviews, photos, and additional cities are deliberately **out of scope for v1**. One city that works beats five that half-work.

## The hard part: freshness

A scrape fills the directory once — it doesn't keep it true. A dog-friendly directory that is often wrong is worse than none, because one bad tip (owner shows up, dog is refused) loses that user for good. **Freshness is the product, not a feature.** See [`docs/product/data-model.md`](./docs/product/data-model.md).

## Current status

Doggy Trip is in the **planning and prototype** stage. There is no application code in this repository yet — it currently holds the product plan and supporting documentation. Application code will land as the prototype takes shape.

## Documentation

The full product plan lives under [`docs/`](./docs), organized into four areas:

### 🎯 Strategy
| Doc | What's inside |
|---|---|
| [Vision & goals](./docs/strategy/vision-and-goals.md) | The vision, first-year goals, and explicit non-goals |
| [The problem](./docs/strategy/problem.md) | Why finding dog-friendly places is broken today, and the evidence of demand |
| [Roadmap](./docs/strategy/roadmap.md) | The phased plan and the gate that ends each phase |
| [Open decisions](./docs/strategy/open-decisions.md) | Web vs. native, business vs. passion project, kill criteria, co-founder |

### 📦 Product
| Doc | What's inside |
|---|---|
| [Users & jobs to be done](./docs/product/users-and-jobs.md) | Who it's for and the jobs they hire it to do |
| [Features & scope](./docs/product/features-and-scope.md) | What Doggy Trip is, v1 features, and what's deliberately deferred |
| [Data model & freshness](./docs/product/data-model.md) | Venue fields and the strategy that keeps the data true over time |
| [User flows](./docs/product/user-flows.md) | The core flows, from "find a place now" to "claim a venue" |

### 📣 Market
| Doc | What's inside |
|---|---|
| [Competitive landscape](./docs/market/competitive-landscape.md) | How the alternatives stack up, and how to read the gap |
| [Go-to-market & community](./docs/market/go-to-market.md) | The Facebook-group-first launch and community strategy |
| [Monetization](./docs/market/monetization.md) | Why it's the weakest part, and the paths worth testing later |

### ⚙️ Operations
| Doc | What's inside |
|---|---|
| [Success metrics](./docs/operations/success-metrics.md) | The numbers to commit to before launch |
| [Risks & mitigations](./docs/operations/risks.md) | What could kill it, and how each risk is handled |
| [Legal & compliance](./docs/operations/legal-and-compliance.md) | Data source, GDPR, content ownership, and the name |

## Repository structure

```
doggy-trip/
├── README.md                  ← you are here
└── docs/
    ├── strategy/
    │   ├── vision-and-goals.md
    │   ├── problem.md
    │   ├── roadmap.md
    │   └── open-decisions.md
    ├── product/
    │   ├── users-and-jobs.md
    │   ├── features-and-scope.md
    │   ├── data-model.md
    │   └── user-flows.md
    ├── market/
    │   ├── competitive-landscape.md
    │   ├── go-to-market.md
    │   └── monetization.md
    └── operations/
        ├── success-metrics.md
        ├── risks.md
        └── legal-and-compliance.md
```

## License

Doggy Trip is **source-available but proprietary** — © 2026 Sasha Luca, all rights reserved. The repository is public so the community can follow along and help keep the data true, but the code and data are not open source and may not be reused commercially without permission. See [`LICENSE`](./LICENSE).

---

_Built for dog owners in Bucharest, and the places that welcome them._
