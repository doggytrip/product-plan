# Contributing to Doggy Trip

Doggy Trip only works if the data is **true**. A directory that's often wrong is worse than none — one bad tip (an owner shows up, the dog is refused) loses that person for good. So the most valuable thing you can contribute isn't code. It's **accurate, fresh house rules**.

## The best way to help: keep the directory true

- **Spotted something wrong?** [Report a correction](../../issues/new?template=report-a-correction.yml) — a rule changed, a place closed, dogs are no longer welcome. Corrections bump an entry up the re-check queue.
- **Know a place that's missing?** [Suggest a venue](../../issues/new?template=suggest-a-venue.yml). Even just a name and "they allow dogs" helps.

You don't need a GitHub account or any technical knowledge to do either — the forms ask plain questions.

### What makes a good report

Doggy Trip carries the rules that actually decide whether you can go, so the more specific you are, the better:

- **Indoor policy** — inside allowed, terrace only, or outdoor only?
- **Max dog size** — small, medium, large, or any?
- **Dogs on furniture** — allowed or not?
- **Water provided / leash required** — nice to know.
- **When you confirmed it** — this feeds the "last verified" date every venue shows.

## For contributors who write code

Doggy Trip is early — planning and prototype stage — so the codebase and its conventions are still taking shape. Until they settle:

1. Open an issue describing what you'd like to change before starting significant work, so we don't duplicate effort.
2. Keep changes focused and scoped to the current [build spec](docs/product/build-spec.md) — two flows, 30 places, a flat file. The project is in a deliberately small [validate-first plan](docs/research/plan.md) right now.
3. The "not in v1" list is a feature, not an oversight — please respect it.

## A note on licensing

Doggy Trip is source-available but **proprietary** (see [`LICENSE`](LICENSE)) — it's built with the intent to become a business. That doesn't change how you help: corrections, venue suggestions, and code contributions are all welcome. It does mean that by submitting a contribution, you agree it's licensed to the project owner to use in the product, including any future commercial version.

## The bigger picture

If you want the context behind any of this — why freshness is treated as the core product, who Doggy Trip is for, and where it's headed — the full plan lives in [`docs/`](docs/). Start with the [README](README.md).

Thank you for helping dog owners in Bucharest find where they can go. 🐕
