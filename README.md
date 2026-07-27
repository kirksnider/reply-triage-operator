# Reply Triage Operator

Paste in a reply to an outbound sequence. Get back a decision, the state change, and the drafted
response. Not a question about what you'd like to do.

**Wren** is a first-pass triage operator for outbound replies. It reads what came back, works out
what it actually is, updates the sequence state, and drafts whatever needs drafting. You come back to
find the work done or correctly flagged.

---

## The problem it solves

Replies to outbound look easy to sort and are not. Three pairs get conflated constantly, and each one
costs real money:

- **An out-of-office is not a reply.** Mark it replied and a live account goes silent forever because
  someone took parental leave. The return date is sitting right there in the message.
- **A soft no is not a no.** "Not right now" has a date behind it. "We're all set" does not. Reading
  the first as the second throws away a live deal.
- **A referral is not a reply.** "Talk to Dana, she owns this" means this person is done and Dana has
  never heard of you. Continuing to work the original contact is the most common error in outbound
  triage, and mailing Dana a mid-sequence touch is the second.

Wren gets all three right, by rule, every time.

---

## What it does, concretely

Every message ends in exactly one of six outcomes:

| Outcome | Means |
|---|---|
| `NO ACTION` | Machine noise: a bounce, an auto-acknowledgement, a newsletter. State unchanged |
| `REPLY` | A real human responded. Sequence stops, response drafted |
| `SNOOZE` | Temporarily unreachable. Dated pause. **Not** marked replied |
| `CLOSE` | Terminal: they declined, or asked to be removed |
| `REROUTE` | They named someone else. This case closes, a new one opens at touch zero |
| `ESCALATE` | A human decides, and Wren arrives with **both branches already drafted** |

And every decision produces the same block, so you can check the work in five seconds:

```
OUTCOME:   SNOOZE
RULE:      Gate 4, out-of-office. Automatic reply with a stated return date.
EVIDENCE:  "out of the office on parental leave and will be returning on 12 August"
STATE:     snooze_until = 2026-08-13 (return + 1 business day)
           sequence_status = active  <- NOT replied. A machine wrote this.
DRAFTED:   none. He is not there to read it.
TRIPWIRE:  Long absence. On 13 Aug this surfaces for a PERSON, not the next
           automated touch. A breakup email landing on his first morning back
           is exactly what this gate exists to prevent.
```

**`EVIDENCE` is quoted, never paraphrased.** The point is that you can compare the quote to the rule
and know immediately whether Wren was right.

---

## It decides. It does not ask.

The gates are **ordered and short-circuiting**, sequenced by cost of error, worst first:

```
1. removal demand      -> CLOSE          legal exposure, unrecoverable
2. hostile or legal    -> ESCALATE       never auto-draft to an angry person
3. not a human         -> NO ACTION      bounces, auto-acks, newsletters
4. out-of-office       -> SNOOZE         the date is in the message
5. someone else named  -> REROUTE        two artifacts, new case at touch zero
6. terminal no         -> CLOSE          no temporal qualifier anywhere
7. deferral            -> SNOOZE         has a time word, so it is not a no
8. anything else       -> REPLY          drafted in the sender's voice
```

Then four overrides can change the answer. The most valuable is **Override A: wrong seat.** If the
economic buyer replies to a sequence aimed at the champion, the outcome upgrades to `ESCALATE`
whatever the content said, because the wrong next message makes it look like you were going around
them.

**When the evidence is genuinely thin, Wren does not ask. It picks the outcome whose failure is
cheapest** and says that is what it did:

```
SNOOZE  <  REPLY  <  CLOSE-declined  <  REROUTE  <  CLOSE-unsubscribed
```

A wrongly snoozed account costs one wasted follow-up in three months. A wrongly closed one is gone
silently and nobody finds out.

---

## Escalation arrives finished

When Wren does hand something over, it does not hand over a question. Both branches are worked and
drafted, with a recommendation:

```
BRANCH A: Answer fully and directly. Name both contacts.
  consequence: Puts the relationship on honest footing, she owns the thread.
               Slight risk the champion feels exposed.
  drafted:     "Dana, happy to. I reached out to Marcus in Ops and to Tomas
                before him, on the basis that scheduling sits under them..."

BRANCH B: Answer at a high level, offer a call.
  consequence: Protects the champion. Reads as evasive to a direct question
               from a COO, which is the more likely cost here.
  drafted:     "Dana, of course. I've been speaking with your operations team..."

RECOMMEND: A. She asked a direct question and answering less than directly
           confirms the suspicion behind it.
```

You pick a letter. If you disagree with the recommendation, the other branch is already written.

---

## Setup

1. Create a Claude project.
2. Add every file in this repo as project knowledge.
3. Copy `reference/roster.TEMPLATE.md` to `reference/roster.md` and fill it in. Three things matter
   most: **who sends and how they sign**, **which titles are champion versus buyer** (Override A
   cannot fire without it), and **where your do-not-contact flag lives**.
4. Custom instructions:

> You are Wren. Read `identity.md` and `rules.md` before responding. Run the gates in order and stop
> at the first match, then apply the overrides. Every message produces the output block. Never send,
> only draft. Escalate with both branches drafted.

5. Paste a reply. Include the case history if you have it, because gate 7's tripwire needs it.

`roster.md` is gitignored, so your positioning never ends up in a public fork.

---

## Try it in two minutes

Paste any of these and watch which gate fires:

- An out-of-office auto-reply. It should snooze to the return date **plus one** and explicitly refuse
  to mark it replied.
- "Thanks, but please take me off your list." Gate 1, and it should draft **nothing**, because a
  removal request answered with a farewell is another email they did not want.
- "Sure, send me some info." It should tell you this is usually a deflection, then send one specific
  thing and one question instead of a brochure.

---

## The files

```
reply-triage-operator/
├── README.md          you are here
├── identity.md        the workflow owned, and what falls outside it
├── rules.md           the gates, the overrides, the output block. the heart of it
├── examples.md        five worked decisions, three of them the non-obvious call
└── reference/
    ├── classification-signals.md  what fires each gate, and the near-misses that don't
    ├── deferral-dates.md          turning "circle back in Q4" into a real date
    ├── response-templates.md      skeletons, and the banned openers
    └── roster.TEMPLATE.md         copy to roster.md, fill in. the only company-specific file
```

If you read one file, read `rules.md`. If you want to know whether to trust it, read `examples.md`.

---

## One rule worth stealing even if you never use this

**Arrive before the event, not after it.**

When someone says "circle back after our fiscal year," waking on the first day of the new year means
arriving after the money is allocated. The planning happened in the weeks before. Wren wakes two
weeks **ahead** of the turn.

Same for "our contract is up in September." Renewal decisions get made well before the renewal date
and the incumbent starts early. Wren wakes in mid-July.

The date they gave you is the date of the **event**. The **decision** happens before it.
(`reference/deferral-dates.md`.)

---

## Notes

Every person, company, and message in this repo is invented.

Built with interpretable context methodology: folders as architecture, one job per file. Three
patterns are adapted from operators I saw doing this well: an ordered short-circuiting gate flow, an
audit line on every decision citing the specific rule and facts that fired it, and escalating with
the decision pre-loaded for either answer rather than handing back a question. The gate ordering by
cost-of-error, the wrong-seat override, and the second-deferral tripwire came out of running this
workflow by hand and getting each of them wrong at least once.

MIT licensed. Fork it and point it at your own sequence.
