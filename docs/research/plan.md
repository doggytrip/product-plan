# Doggy Trip: two-phase plan

**Two phases. Everything else is parked until Phase 1 says the product might be needed.**

Phase 0 runs **12 August to 11 September 2026**. Vacation **12 to 29 September**. Phase 1 runs **30 September to 30 October**.

This replaces the five-phase roadmap that ran to February 2027. The parked work — legal, monetization, go-to-market, the freshness system, and the rest — lives in [`docs/parked/`](../parked/), untouched until it's needed.

---

## Phase 0: validate and discover

**Question:** do dog owners in Bucharest change where they go based on venue rules, and will they trust a list somebody else maintains?

Three sub-questions:

1. **Who has this badly enough to act?** Large-dog owners are your hypothesis. Test it. There may be a sharper segment: new owners, people who walk far from home, people who work from cafés, tourists.
2. **What actually decides where they go?** You assume size limit, indoor vs terrace, dogs on furniture. Find out the real order and what you're missing.
3. **What fills the gap today, and why isn't it enough?** Facebook groups, private Maps lists, calling ahead, going to the same three places forever. The habit is your competitor, not another app.

### Week 1 (12 to 18 August): competitive teardown and recruiting

**Teardown.** Google Maps, the Facebook groups themselves, BringFido, DogFriendly, TripAdvisor filters, Yelp, and whatever Romanian pet apps exist. For each: can you filter on the thing that matters, how fresh is the data, who maintains it, why it fails here. Second section on non-product substitutes, because that's the honest competition.

**Recruiting.** Post in the dog groups you already read. Screen for behaviour, not enthusiasm. Screener in [Appendix A](interviews.md#appendix-a--screener).

*Out:* teardown sheet, screener, 8 owners booked.

### Week 2 (19 to 25 August): owner interviews

Eight interviews, 40 minutes, remote is fine. Retrospective only. "Tell me about the last time you wanted to go somewhere with your dog" beats "would you use an app that." Guide in [Appendix B](interviews.md#appendix-b--interview-guide).

*Out:* 8 interviews, raw notes.

### Week 3 (26 August to 1 September): synthesis and venue conversations

Synthesise the eight. Three or four owner types defined by behaviour, not age brackets. Job statements in their words. A ranked list of the fields that actually drive the decision.

Three short conversations with venue owners from your list. Not a sales pitch. How do they handle dogs now, do they turn people away, would they bother keeping rules updated anywhere.

*Out:* synthesis doc, a short "what I got wrong" note, 3 venue conversations.

### Week 4 (2 to 11 September): scope the build

Turn findings into a build spec Claude Code can work from. Two flows maximum, the field list that survived the interviews, and the 30 places you'll hand-pick from your 175. Write it as a spec, not a wish list.

*Out:* [concept doc](../product/concept.md), [build spec](../product/build-spec.md), 30-place seed file.

### Gate

Do not open Claude Code until you can write these five sentences:

- The person who has this problem is ___, and here's the behaviour that proves it.
- What decides where they go is ___, in this order.
- Today they solve it by ___, and it fails because ___.
- The prototype has to show ___ and let them do ___.
- I'll know the prototype worked if ___.

If the interviews say the Facebook group already answers this in ten minutes for free, that's a real finding. Write it up and stop. Better to know in September than next February.

---

## Phase 1: build the prototype and test it

Build in Claude Code, informed by Phase 0. Test with real people.

### Weeks 5 and 6 (30 September to 12 October): build

Scope discipline is the whole game here:

- Two flows only: find a place I can go to right now, and decide whether I believe what this screen tells me. The second one is the interesting one and almost nobody prototypes it.
- 30 places, hand-picked, in a flat JSON or CSV file. No scraper, no Places API, no database.
- No accounts, no reviews, no photos, no venue side, no admin.
- Show the freshness signal and the correction affordance even though nothing behind them works. You're testing whether people notice and trust them, not whether they function.
- Web, mobile viewport. The native question doesn't exist yet.

If a session with Claude Code starts pulling you toward data pipelines, auth, or a re-verification queue, close it and go back to the spec.

*Out:* working prototype, deployed somewhere you can send a link to.

### Week 7 (13 to 19 October): test

Six moderated sessions. Mix of Phase 0 participants and fresh recruits. Tasks in [Appendix C](interviews.md#appendix-c--prototype-test-tasks). Think-aloud. Watch for: do they read the rules or skip them, do they notice the last-verified date, what makes them bail, what they expected that isn't there.

*Out:* 6 sessions, findings notes.

### Week 8 (20 to 30 October): fix, write up, decide

Fix what the sessions exposed, then write the [findings](findings.md) properly. Then a one-page decision with three named options:

- **Continue,** with a scoped v1 based on what you now know.
- **Stop** and publish it as a portfolio case study.
- **Park it.**

All three are fine. Two of them still leave you with a case study in a domain outside web3, and the third one costs you eleven weeks.

---

## Parked until Phase 1 answers

Write these when you need them, not before. None of them change what you learn in the next eleven weeks. The docs already written for each live in [`docs/parked/`](../parked/).

| Parked | Unblocks when |
| --- | --- |
| Legal, name, trademark, GDPR, Places API terms | You decide to run it publicly with real data |
| Data freshness system: re-verification queue, confidence scores | You have users whose trust you can lose |
| Monetization | Something exists that people use |
| Go to market, launch plan, growth engine | You decide to launch |
| Second city | Bucharest works |
| Co-founder | You have findings worth pitching |
| Web vs native | Retention data exists |
| Venue-side product | Owners want it and venues will maintain it |

On the issue tracker: the Phase 2, 3 and 4 epics and everything under legal, monetization and go-to-market are closed. Two epics stay open, one per phase — [Phase 0](https://github.com/doggytrip/product-plan/issues/1) and [Phase 1](https://github.com/doggytrip/product-plan/issues/2).

Freshness is worth a note: keep it as an interview question in Phase 0 and a fake element in the Phase 1 prototype. Ask whether stale data would stop people. Build nothing.

---

## Repo structure

```
docs/
├── research/
│   ├── plan.md            ← this file
│   ├── competitive.md
│   ├── interviews.md      ← screener, guide, synthesis
│   └── findings.md
├── product/
│   ├── concept.md         ← problem, users, flows, fields
│   └── build-spec.md      ← what Claude Code builds
└── parked/                ← everything from the table above, untouched
```

---

## What could go wrong

- **You interview your friends.** They are dog owners and they like you. Recruit strangers from the groups.
- **Everyone says the idea is nice.** They always do. That's why every question is about the last time, not the next time.
- **Phase 0 gets compressed because building is more fun.** The gate exists for this. Three weeks of talking to people is the cheapest part of the whole plan.
- **The build eats Phase 1.** Claude Code makes it very easy to keep adding. Two flows, 30 places, flat file. Write it on a sticky note.
- **You test the prototype instead of the concept.** Usability findings are easy to collect and tell you almost nothing about whether anyone needs this. Task 2 and Task 3 are the ones that matter.
