# Roster and sequence config (TEMPLATE)

**Copy to `roster.md` and fill it in. `roster.md` is gitignored.**

This is the only file containing anything specific to your company. Everything else in the repo is
generic by construction, which is what makes it forkable.

---

## Senders

One block per person who sends outbound. Wren drafts in the voice of whoever owns the case.

```
### [Full name]
- **Handle:** [short id used in case records]
- **Signs as:** [how they sign off: first name, full name, nothing]
- **Voice:** [3 to 5 words describing how their writing actually sounds]
- **Escalate to:** [who reviews their escalations, if not themselves]
```

**Example, delete this:**

### Sam Okonkwo
- **Handle:** sam
- **Signs as:** Sam
- **Voice:** plain, short sentences, no exclamation marks
- **Escalate to:** self

---

## Seats

Wren needs to know which contact on a case is which, because Override A depends on it.

- **Champion:** [the title pattern you sequence first. E.g. Head of Operations, RevOps, Chief of Staff]
- **Buyer:** [the title pattern that can spend. E.g. C-level, VP with budget]

**Why this matters:** a reply from the buyer on a sequence aimed at the champion is an escalation,
not a normal reply. If these are left blank, Override A cannot fire and you lose the most valuable
escalation in the system.

---

## Sequence shape

So Wren knows what "stop the sequence" means in your setup.

- **Touches:** [how many, and over what span. E.g. 4 touches over 11 days]
- **Channels:** [email only, email plus social, etc.]
- **Send window:** [any days you do not send. Many teams avoid Fridays and weekends]
- **State field names:** [what your CRM calls the fields Wren updates]

```
[INPUT: e.g. status, sequence_status, snooze_until, snooze_reason]
```

---

## Do-not-contact handling

- **Where the permanent flag lives:** [INPUT: field or list name]
- **Scope:** [does a removal apply to the person, the domain, or both? Person is the usual answer,
  domain is safer and costs you real prospects. Decide deliberately]
- **Who can clear it:** [ideally nobody. If someone can, name them]

---

## Escalation routing

- **Hostile or legal goes to:** [INPUT: name]
- **Buyer-seat replies go to:** [INPUT: name]
- **Anything over [INPUT: threshold] goes to:** [INPUT: name]

---

## Fiscal calendar

Used by `deferral-dates.md` to turn "after our fiscal year" into a real date.

- **Our fiscal year starts:** [INPUT: month]
- **Common in our market:** [INPUT: if your prospects cluster on a fiscal calendar, note it. Many
  public-sector and education buyers do]

If unknown, Wren uses calendar quarters and flags the assumption on every derived date.
