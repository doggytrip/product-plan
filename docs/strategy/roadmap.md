# Phased Roadmap

Each phase has a **gate**. Do not start the next phase until the current gate is passed. This is what keeps a solo build from drifting into the fun work while the hard work waits.

The live, trackable version of this roadmap is the set of **phase epics** in [Issues](https://github.com/sashatanase/Doggy-Trip/issues) — [#1 Phase 0](https://github.com/sashatanase/Doggy-Trip/issues/1), [#2 Phase 1](https://github.com/sashatanase/Doggy-Trip/issues/2), [#3 Phase 2](https://github.com/sashatanase/Doggy-Trip/issues/3), [#4 Phase 3](https://github.com/sashatanase/Doggy-Trip/issues/4), [#5 Phase 4](https://github.com/sashatanase/Doggy-Trip/issues/5) — each with its deliverables as sub-issues.

---

## Timeline view

> ⚠️ **Dates are rough placeholders.** This plan is deliberately **gate-based, not date-based** — a phase ends when its gate is met, not on a calendar date. The dates below exist only so the timeline can draw; replace them with your own once Phase 0 sets real targets. `◆` marks each phase gate.

```mermaid
gantt
    title Doggy Trip — Roadmap (rough estimates; gate-based)
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    todayMarker off

    section Phase 0 · Sharpen the bet
    Thesis + target user            :p0a, 2026-08-11, 10d
    Metrics + kill criteria         :p0b, after p0a, 7d
    Competitive analysis + position :p0c, 2026-08-11, 14d
    Name / domain / trademark       :p0d, 2026-08-18, 7d
    Gate — the bet is sharp         :milestone, m0, after p0b, 0d

    section Phase 1 · Prototype + demand test
    Google Maps scraper (seed 175)  :p1a, after m0, 14d
    User flows + design system      :p1b, after m0, 21d
    Build the MVP                    :p1c, after p1b, 35d
    Owner + venue interviews        :p1d, after p1a, 28d
    Embed in / build community      :p1e, after m0, 60d
    Ship as demand test             :p1f, after p1c, 14d
    Gate — real pull                :milestone, m1, after p1f, 0d

    section Phase 2 · Data freshness
    Re-verification queue           :p2a, after m1, 21d
    Correction flow + confidence    :p2b, after m1, 21d
    Settle legal footing            :p2c, after m1, 21d
    Gate — freshness is a process   :milestone, m2, after p2b, 0d

    section Phase 3 · Harden & launch
    Tighten MVP; fix findings       :p3a, after m2, 28d
    Decide web vs native            :p3b, after m2, 14d
    Marketing + launch plan         :p3c, after p3a, 14d
    Public launch                   :p3d, after p3c, 7d
    Gate — used without prompting   :milestone, m3, after p3d, 0d

    section Phase 4 · Grow & monetize
    Growth engine                   :p4a, after m3, 90d
    Test monetization               :p4b, after m3, 90d
    Integrations + co-founder       :p4c, after m3, 90d
    Expansion / second city         :p4d, after p4a, 60d
    Gate — growth + revenue signal  :milestone, m4, after p4b, 0d
```

---

## Phase 0 — Sharpen the bet
[Epic #1](https://github.com/sashatanase/Doggy-Trip/issues/1)

Thesis in one line. Narrow the target owner and occasion. Set the success numbers (see [success metrics](../operations/success-metrics.md)). Check name, domain, and trademark. Write the kill criteria:

> "I stop if, by **[date]**, I cannot get **[number]** owners to **[action]**."

**Gate:** thesis, target user, success metric, and kill criteria stated in five sentences.

---

## Phase 1 — Prototype + demand test, in parallel
[Epic #2](https://github.com/sashatanase/Doggy-Trip/issues/2)

Build the working prototype (you are doing this anyway, and it doubles as the demand test). Ship it into the Facebook groups. Run **8–12 owner interviews** and **5–8 venue interviews** alongside. Bake in "last verified" and one-tap corrections from day one, and track which filters people actually tap.

**Gate:** real pull. Owners use it, return, and share it unprompted, measured against the Phase 0 targets.

---

## Phase 2 — Data freshness system
[Epic #3](https://github.com/sashatanase/Doggy-Trip/issues/3)

Turn freshness from a good intention into a running process: the re-verification queue, the correction flow, the confidence signal. Decide the legal footing (Places API terms and cost, GDPR, content ownership).

**Gate:** a repeatable, written answer to how the data stays correct over time.

---

## Phase 3 — Harden and launch for real
[Epic #4](https://github.com/sashatanase/Doggy-Trip/issues/4)

Tighten the MVP scope, fix what the prototype exposed, and do a proper launch to the community. Web-first or PWA is enough here; go native only if retention justifies the extra cost.

**Gate:** a group of real owners use it without you prompting them.

---

## Phase 4 — Grow and test monetization
[Epic #5](https://github.com/sashatanase/Doggy-Trip/issues/5)

Grow through the groups and word of mouth. Only now test paid features. Expand to a second city only after Bucharest works.

**Gate:** steady growth and at least one monetization signal before investing in scale.

---

## Want the interactive GitHub Roadmap too?

GitHub's **Projects → Roadmap** view is a drag-the-dates timeline linked to the live issues above. It can only be created in the web UI (it's GraphQL-only, and not scriptable from this repo's automation). To set it up: **Projects tab → New project → Roadmap template → add issues #1–#32 → set Start/Target dates on the epics → group by the `phase-*` labels.** Because the deliverables are sub-issues, each epic's progress bar fills in automatically as you check items off.
