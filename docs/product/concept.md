# Concept

*Output of Phase 0, Week 4 — written once the interviews are in. Problem, users, flows, fields, in one place.*

> **Read this carefully:** everything below marked _HYPOTHESIS_ is what we believed **before** talking to anyone. Phase 0 exists to confirm, sharpen, or kill each one. Do not treat these as settled. The whole point of the plan is that the interviews get to overrule this page. Update it in Week 4 from the [synthesis](../research/interviews.md#synthesis-week-3); the detailed pre-discovery docs are preserved in [`docs/parked/`](../parked/).

---

## The problem

The places exist — **finding them is the problem.** Google Maps has no field, tag, or filter for dog-friendly, so an owner can't filter the map the way they filter dog-friendly stays on Booking. The piece nobody handles is **house rules**: size limits, terrace-only, dogs off the furniture, water provided. A directory that doesn't carry those still leaves the owner making a phone call.

_HYPOTHESIS — confirm the problem is felt this way, and that house rules are really the deciding piece. See [`parked/problem.md`](../parked/problem.md)._

## Who it's for

_HYPOTHESIS — the interviews replace this with 3–4 owner types defined by behaviour, not age brackets._

- **Starting hypothesis:** the city dog owner, pain concentrated in **owners of medium and large dogs** (size limits turn them away most and are hardest to discover in advance).
- **Sharper segments to test:** new owners, people who walk far from home, café-workers, tourists.

**Fill from [synthesis](../research/interviews.md#synthesis-week-3):**
1. _Owner type — defining behaviour_
2. _…_
3. _…_

## Jobs to be done

_In their words, from the interviews._

- "When I ___, I want ___, so I can ___."

## The flows (Phase 1 builds exactly two)

1. **Find a place I can go to right now.** Location → the filters that survived the interviews → map/list → venue detail.
2. **Decide whether I believe what this screen tells me.** The trust flow — house rules + a "last verified" signal. This is the interesting one, and almost nobody prototypes it.

_Everything else (accounts, reviews, photos, venue side, claim-a-page) is out of Phase 1 by design._

## The fields that decide the visit

_HYPOTHESIS — the interviews produce the real ranked list. Do not build filters for fields nobody ranks highly._

Assumed, to be reordered / trimmed / added to:

- Dog size accepted
- Indoor vs terrace only
- Dogs on furniture
- Water provided

**Ranked list from interviews (Week 3):**
1. _…_
2. _…_
3. _…_

## Freshness

Keep it as an **interview question** (would stale data stop you coming back?) and a **fake element** in the prototype. Ask whether it matters; build nothing behind it yet. The real freshness system is [parked](../parked/data-model.md).

---

## The five sentences (the Phase 0 gate)

Concept isn't done until these are written and true:

- The person who has this problem is ___, and here's the behaviour that proves it.
- What decides where they go is ___, in this order.
- Today they solve it by ___, and it fails because ___.
- The prototype has to show ___ and let them do ___.
- I'll know the prototype worked if ___.
