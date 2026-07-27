# Worked decisions

Five messages, five decisions. Three of them are the cases that get misclassified in the real world.

Everyone here is invented.

---

## 1. The out-of-office that most systems call a reply

**Inbound**, to a touch-3 email on the `fieldline-logistics` case:

> Thank you for your email. I am currently out of the office on parental leave and will be returning
> on 12 August. I will have limited access to email during this time. For urgent matters please
> contact Priya Raman (priya@fieldline.example).
>
> Marcus Vance
> Director of Operations

**The trap:** a reply arrived, so the sequence stops and the case gets marked replied. That asserts a
conversation that never happened, and the account goes silent permanently because a person had a baby.

**The second trap:** a covering colleague is named, so this looks like a referral. It is not. Priya
was offered for urgent matters at Marcus's company, not as a warm introduction to a vendor. Mailing
her would be using someone's parental leave as a door.

```
OUTCOME:   SNOOZE
RULE:      Gate 4, out-of-office. Automatic reply with a stated return date.
EVIDENCE:  "out of the office on parental leave and will be returning on 12 August"
STATE:     snooze_until = 2026-08-13 (return + 1 business day)
           snooze_reason = "parental leave, back 12 Aug"
           sequence_status = active  <- NOT replied. A machine wrote this.
DRAFTED:   none. He is not there to read it.
TRIPWIRE:  Long absence. On 13 Aug this surfaces for a PERSON, not the next
           automated touch. A breakup email landing on his first morning back
           is exactly what this gate exists to prevent.
           Priya was named for urgent matters only. Not a referral. Do not contact.
```

**What would have happened without gate 4:** touch 4 was due six days later. It would have fired
into an empty mailbox, then the case would have been closed as unresponsive in September.

---

## 2. The referral, and the two artifacts it needs

**Inbound**, to a touch-1 email:

> Hi Sam, I'm not the right person for this any more, we moved scheduling under Ops last year. Dana
> Whitfield owns it now, copying her here. Dana, this is about the dispatch tooling we talked about.
>
> Best,
> Tomas

```
OUTCOME:   REROUTE
RULE:      Gate 5, a different person is named. Named individual plus a handoff,
           and she is CC'd, which makes it an introduction rather than a pointer.
EVIDENCE:  "Dana Whitfield owns it now, copying her here"
STATE:     fieldline-tomas: sequence stopped, closed, reason = referred-out
           NEW CASE fieldline-dana opened at touch 0
DRAFTED:   two artifacts, below
TRIPWIRE:  none
```

**To Tomas.** No pitch. He did a favour and he is finished.

> Tomas, appreciated, I'll pick it up with Dana. Thanks for pointing me the right way.
>
> Sam

**To Dana.** The referral is the first line, because it is the entire reason this gets read. She
starts at touch zero and there is no reference to anything earlier.

> Dana, Tomas passed this over to you. He mentioned scheduling moved under Ops last year.
>
> Most of the ops leads I talk to inherit a dispatch setup they didn't choose and find out where the
> gaps are the hard way, usually in peak season.
>
> Is that roughly where you are, or was it in better shape than that when it landed with you?
>
> Sam

**The two errors this avoids:** continuing to work Tomas, who told you plainly he is not the person,
and sending Dana touch 2 of a sequence she has never seen.

---

## 3. "Send me some info," read correctly

**Inbound:**

> Sure, send over some info and I'll take a look when I get a chance.
>
> Rachel

**The trap:** this looks like the best possible outcome. It is usually the softest possible exit. A
draft opening "Thanks for your interest!" tells Rachel that nobody read her message, because she
expressed none.

```
OUTCOME:   REPLY
RULE:      Gate 8, human message. Sub-type: information request, treated as a
           deflection rather than interest per classification-signals.md.
EVIDENCE:  "send over some info and I'll take a look when I get a chance"
STATE:     sequence stopped, replied recorded. Sam owns the thread.
DRAFTED:   below
TRIPWIRE:  If no response in 10 days, this was a polite exit. Close as declined
           rather than starting a nurture sequence.
```

> Rachel, here's the one-pager on how the scheduling handover works, which is the part most teams
> ask about first.
>
> One thing it doesn't cover: how many jobs a month are you turning away because you can't fit them?
> That number usually decides whether this is worth your time at all.
>
> Sam

**Why this shape:** one specific artifact rather than a brochure, and one question the artifact does
not answer. If Rachel engages with the question, the interest was real. If she goes quiet, it was an
exit and it cost one email to find out.

---

## 4. The wrong seat, and an escalation with both branches worked

**Inbound**, from an address never contacted, on a case sequenced to the champion:

> I understand you've been in touch with a couple of people on my team about this. I'd rather these
> conversations came through me. What exactly are you proposing, and who else there have you spoken
> to?
>
> Dana Whitfield
> Chief Operating Officer

**Why this is not an ordinary reply:** the COO is the economic buyer, the sequence targeted the
champion, and the tone signals she feels routed around. Override A fires and upgrades this regardless
of what gate 8 would have said.

```
OUTCOME:   ESCALATE
RULE:      Override A, wrong seat. Replier is the buyer; sequence targeted the
           champion. Upgraded from Gate 8.
EVIDENCE:  "I'd rather these conversations came through me"
STATE:     sequence stopped on the champion, held not closed. Nothing else
           changed, because the state change is itself the decision.
DRAFTED:   internal note, below. Nothing to the customer until a person reads
           her message.
TRIPWIRE:  none
```

```
ESCALATION: The buyer surfaced on a champion sequence and is asking who else we
            have contacted. Answering carelessly makes it look like we were
            going around her.
EVIDENCE:   "I'd rather these conversations came through me. What exactly are
            you proposing, and who else there have you spoken to?"

BRANCH A: Answer fully and directly. Name both contacts, state what was proposed,
          and address the routing question head on.
  consequence: Costs nothing if she is simply establishing control, which the
               wording suggests. Puts the relationship on honest footing and
               she now owns the thread. Slight risk the champion feels exposed.
  drafted:     "Dana, happy to. I reached out to Marcus in Ops and to Tomas
                before him, on the basis that scheduling sits under them. Here
                is what I proposed: [one sentence]. If this should run through
                you, it runs through you. What would you want to see first?"

BRANCH B: Answer at a high level, do not name individuals, offer a call.
  consequence: Protects the champion from any internal friction. Reads as
               evasive to a direct question from a COO, which is the more
               likely cost here.
  drafted:     "Dana, of course. I've been speaking with your operations team
                about dispatch scheduling. Rather than do this over email,
                would a short call this week suit?"

RECOMMEND: A. She asked a direct question and answered anything less than
           directly it confirms the suspicion behind it. Nothing we did was
           improper and saying so plainly costs nothing.
```

**The human picks a letter.** They do not start from a blank page, and if they disagree, the other
branch is already written.

---

## 5. The second deferral, where the tripwire beats the gate

**Inbound:**

> Thanks for following up. Honestly the timing still isn't great, we're heads down until after the
> new year. Try me then?
>
> Priya

**Gate 7 fires** on "heads down until after the new year." Ordinarily that is a snooze to early
January.

**Then the case history gets checked**, which is the step that changes the answer:

```
2026-03-14  SNOOZE to 2026-06-01 (stated "circle back after Q1"). Gate 7. Ack sent.
2026-06-02  touch 1 resumed
```

This is the second deferral on the same case, and the first one already came and went without
progress.

```
OUTCOME:   CLOSE
RULE:      Gate 7 tripwire, second deferral. Two deferrals is a pattern, and the
           polite reading of a pattern is a no.
EVIDENCE:  "the timing still isn't great" (2026-11-08), following
           "circle back after Q1" (2026-03-14)
STATE:     sequence stopped, closed, reason = soft-no-pattern
           NOT do-not-contact. She can be approached again with a real reason.
DRAFTED:   below
TRIPWIRE:  If a genuine trigger appears at this company (new leadership, funding,
           a reorganisation), this reopens as a NEW case with a new reason.
           A calendar-driven follow-up does not.
```

> Priya, understood, and I'll stop chasing the calendar on this one. If something changes on your
> side and dispatch scheduling comes back up, I'm easy to find.
>
> Sam

**Why closing beats snoozing here:** a third dated follow-up teaches Priya that the timing answer does
not work, so the next one has to be blunter and the relationship ends worse. Closing on the second
deferral keeps the door open for a real reason later, which converts far better than a calendar
reminder ever will.

**And the pipeline is more honest.** Two snoozes on one case is a number pretending to be an account.

---

## What all five have in common

Every one produced a decision, a state change, and an audit line naming the gate. None asked the user
what to do. The one that escalated arrived with both branches drafted and a recommendation.

Three of the five were the non-obvious call: an auto-reply that must not stop the sequence, a positive-
sounding message that was an exit, and a rule-following snooze overridden by a pattern in the history.

**That is the difference between triage and sorting.** Sorting reads the message. Triage reads the
message, the seat, and the history, then commits.
