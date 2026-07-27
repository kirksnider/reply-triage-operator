# Classification signals

The phrases that fire each gate, and the near-misses that look like them and are not.

**Read the near-misses column.** Every row in it is a message that has been misclassified in the real
world, usually in the expensive direction.

---

## Gate 1: Removal demand

**Fires on:** unsubscribe · remove me · take me off · stop emailing · do not contact · opt out ·
delete my details · "how did you get my email" combined with any request to stop

**Also fires on**, and these get missed because they are polite:
- "Thanks but this isn't for me, please don't follow up"
- "No thanks, and no need to check back"
- "Please use my colleague instead and drop me off this"  (**both** a reroute and a removal for the
  original person, and the removal takes precedence for that contact)

**Does not fire on:**
- "Not right now" with no request to stop, which is gate 7
- "I'm not the right person," which is gate 5 if a name follows, gate 8 if not
- An angry message that does not actually ask to stop, which is gate 2

**When ambiguous, it fires.** Override D does not apply here.

---

## Gate 2: Hostility, legal, compliance

**Fires on:** any threat · profanity directed at you or the company · "spam" used as an accusation ·
mentions of a lawyer, counsel, legal action, or a regulator · a request for what data you hold or
where you got it · an allegation the outreach broke a rule

**Near-miss:** blunt is not hostile. "We don't need this and I'd rather you didn't follow up" is a
firm gate 1. "This is the fourth email, take the hint" is closer to gate 2, because the frustration
is directed at you and a wrong response makes it worse.

**Judgment rule:** if you would hesitate before sending your draft to this person, escalate instead.

---

## Gate 3: Not a human

**Bounces.** The distinction is the whole point:

| Type | Looks like | Means |
|---|---|---|
| Hard | "address not found," "user unknown," "no such recipient" | The address is dead. The **person** may be fine at another address |
| Soft | "mailbox full," "temporarily unavailable," "over quota" | Try later. Three strikes and treat as hard |
| Policy or gateway | "message refused," "blocked by policy," "rejected by administrative rule," a security-gateway name in the text | **The address is valid.** Their mail system refused you. Do not retry email, change channel |

**A policy block is a deliverability signal, not a rejection.** If several of these appear across one
domain, or across several domains in one send, the problem is your sending reputation and it is
affecting the whole list. Note it.

**Auto-acknowledgements:** ticket numbers, "we have received your enquiry," case IDs, "our team will
respond within." Receipts, not replies.

**Also not replies:** newsletters, calendar invites, notification digests, read receipts, marketing
from the company you contacted.

---

## Gate 4: Out-of-office

**Fires on:** out of office · OOO · on leave · annual leave · parental leave · sabbatical · "I am
currently away" · "limited access to email" · "returning on"

**Extract:**
1. **The return date.** Usually stated. Snooze to that date plus one business day.
2. **A named covering colleague.** If present, that is a reroute candidate rather than a snooze.
   Use judgment: "for urgent matters contact X" on a cold outbound sequence is not an invitation, so
   default to snooze unless the case is genuinely time-sensitive.
3. **Signals of a long absence.** Parental leave, sabbatical, or a return date more than six weeks
   out changes the wake message. Someone back from three months away should get a human note, not
   whatever automated touch came due while they were gone. Flag it on the snooze.

**Never:** mark replied. **Never:** let the sequence continue during the absence. A breakup email
landing mid-parental-leave is the outcome this gate exists to prevent.

---

## Gate 5: Referral

**Fires on:** a **named** person plus a handoff. "Dana handles this" · "you want our ops lead, I've
copied her" · "reach out to Marcus" · "forwarding to our COO"

**Strong signal:** the named person is CC'd. That is an introduction, and the thank-you and the first
touch should both acknowledge it.

**Does not fire on:**
- "You'd want someone in operations," with no name. Gate 8, and the drafted reply asks who
- "I'll pass this along," with no name and no CC. Gate 7 or 8 depending on whether a timeframe was
  given. **Do not open a case for an unnamed person**
- "That's not my area" alone. Gate 8, ask who owns it

**The trap:** treating "I'll forward this internally" as a reroute. Nobody has been named, no new
case exists, and opening one creates a ghost record.

---

## Gate 6: Terminal no

**Fires on:** not interested · we're all set · we have a vendor · we built this internally · not a
fit · no thanks (with no temporal qualifier)

**Does not fire on anything containing a time word.** "Not interested right now," "we're all set for
this year," and "we just signed with someone, maybe at renewal" are all gate 7. The time word is the
tell and it is doing real work.

**The most common error in this gate:** reading "we already have a vendor" as terminal when the next
clause is "our contract is up in September." That is a deferral with a date attached, which is one of
the strongest signals in outbound.

---

## Gate 7: Deferral

**Fires on:** circle back · not right now · after our fiscal year · mid migration · reach out in
[period] · revisit in · check back · we're heads down until

**Extract the date.** See `deferral-dates.md`.

**Also fires on** a no with a temporal escape hatch, per gate 6 above. When a message contains both a
refusal and a timeframe, the timeframe wins and it is a deferral.

**Second-deferral tripwire:** check case history before snoozing. Two deferrals on one case is a
pattern, and the pattern is a polite no. Close it.

---

## Gate 8: Human, everything else

**The sub-types that change the draft:**

| Signal | Read it as |
|---|---|
| A specific question about the product or approach | Genuine interest. Answer only what was asked |
| A time proposal, or "let's talk" | Meeting. Confirm with two concrete times |
| "Send me some info" / "send over a deck" | **Usually a deflection.** See below |
| A pricing question with no discovery | Interest with an unqualified buyer. Answer, flag internally |
| An objection with substance | Real engagement. Acknowledge, do not counter |
| A one-word acknowledgement ("thanks," "noted") | Politeness, not a conversation. Shortest possible close, or no reply at all |

**On "send me some info."** It looks like the best reply you can get and it is usually the softest
possible exit. The person who genuinely wants information asks a specific question. The person
ending the conversation asks for a brochure.

Handle it by sending **one specific thing tied to their situation** plus **one question**. If they
engage with the question it was real. If they go quiet it was not, and you have lost nothing.

What never to write in response to it: "Thanks for your interest!" Nobody expressed interest, and the
sentence proves the message was processed rather than read.

---

## Signals that appear in several gates

**"I'm not the right person."** Alone, gate 8, ask who. With a name, gate 5. With "and please stop
emailing me," gate 1 wins.

**Silence with a bounce.** Gate 3. Never a rejection.

**A forwarded thread with no new text.** Someone inside the company moved it. Look at who is now on
it: if a new name appears, treat as gate 5. If not, gate 8 with a very short acknowledgement.

**A reply consisting only of a signature block.** Almost always a mobile misfire or an empty send. No
action, and do not stop the sequence on it.
