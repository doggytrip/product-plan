# Parked

Everything here is **deliberately deferred** until Phase 1 says the product might be needed. None of it changes what the next eleven weeks teach us, so none of it gets worked on now. The docs are kept **untouched** — they're the earlier five-phase thinking, preserved so nothing is lost, not current commitments.

See the two-phase [`plan.md`](../research/plan.md) for what's active.

## What's parked, and what unblocks it

| Doc | Topic | Unblocks when |
| --- | --- | --- |
| [`legal-and-compliance.md`](legal-and-compliance.md) | Legal, name, trademark, GDPR, Places API terms | You decide to run it publicly with real data |
| [`data-model.md`](data-model.md) | Data freshness system: re-verification queue, confidence scores | You have users whose trust you can lose |
| [`monetization.md`](monetization.md) | Monetization | Something exists that people use |
| [`go-to-market.md`](go-to-market.md) | Go to market, launch plan, growth engine | You decide to launch |
| [`open-decisions.md`](open-decisions.md) | Web vs native, co-founder, business vs passion | Retention data / findings exist |
| [`success-metrics.md`](success-metrics.md) | Launch/retention/trust targets | You decide to launch |

## Superseded pre-discovery docs

These held the earlier assumptions. Their essence now lives in [`product/concept.md`](../product/concept.md), clearly marked as hypotheses to test — kept here for reference:

- [`problem.md`](problem.md)
- [`vision-and-goals.md`](vision-and-goals.md)
- [`users-and-jobs.md`](users-and-jobs.md)
- [`user-flows.md`](user-flows.md)
- [`features-and-scope.md`](features-and-scope.md)
- [`risks.md`](risks.md) — the live version is the "What could go wrong" section of [`plan.md`](../research/plan.md)

> **Freshness note:** it's not fully parked. It stays as an *interview question* in Phase 0 and a *fake element* in the Phase 1 prototype. Ask whether stale data would stop people; build nothing behind it. The real system (this folder's `data-model.md`) waits until there are users whose trust you can lose.
