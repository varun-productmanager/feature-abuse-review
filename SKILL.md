---
name: feature-abuse-review
description: Pre-launch abuse and fraud review ("red-team") of a product feature design — finds how users, fraud rings, merchants, agents or insiders could exploit cashback, referral, rewards, signup bonuses, coupons, free trials, credit lines, P2P transfers, loyalty points or any feature that gives away value, and proposes guardrails with their cost to genuine users. Use this whenever a PM shares a PRD, feature spec, offer/campaign design or growth experiment and asks "how could this be abused", "red-team this", "fraud review", "what could go wrong", "is this gameable", or is about to launch any incentive, reward or money-moving feature — even if they don't say "fraud" explicitly.
---

# Feature Abuse Review

Every feature that gives away value — money, credit, points, free usage, status — becomes a target the day it launches. Most PMs learn the abuse patterns by losing money. This skill moves that lesson before launch: read the design the way a motivated abuser would, size the exposure, and propose guardrails that stop abuse without wrecking the experience for genuine users.

The output is for the PM and their team (risk, eng, growth). It's a design review, not an investigation tool: describe abuse at the level of "what the design allows and how it scales", never as step-by-step operational instructions for committing fraud.

## Inputs

Work from whatever the user gives — PRD, campaign brief, screenshots, a two-line description. If key facts are missing, don't stall: state your assumptions in a short "Assumptions" list at the top and proceed. The facts that matter most (ask only if the user seems happy to answer, otherwise assume):

- What value is given, to whom, and when (on signup? first transaction? after N days?)
- What identity/KYC is required before value is received or withdrawn
- Caps: per user, per device, per day, total campaign budget
- Whether the value can be withdrawn, transferred or converted to cash
- Who else is in the flow: merchants, agents, partners, sellers, delivery partners

## Process

### 1. Map the value flows
List every point where value leaves the company, and for each: the trigger, the recipient, the conditions, and how fast it's paid out. Abuse lives where value is released on a condition the abuser can manufacture cheaply. Also note where value can be **converted to cash** — cash-out paths turn a nuisance into a loss.

### 2. Identify the actors
Consider each, because they attack differently:
- **Opportunistic genuine users** — stacking, repeat sign-ups, family accounts. High volume, low sophistication. Often a policy question, not fraud.
- **Organised rings** — many identities (cheap SIMs, emulators, device farms, mule/rented bank accounts), scripts, Telegram/WhatsApp groups sharing "loot" deals.
- **Colluding counterparties** — merchants, sellers or agents who transact with themselves or fake customers to earn incentives (e.g. a merchant paying their own QR to farm cashback).
- **Insiders and partners** — field agents, support staff, channel partners with override powers or targets to hit.
- **Bots** — automated sign-up, coupon brute-forcing, scraping offers.

### 3. Generate abuse scenarios
Read `references/abuse-patterns.md` and pick the sections matching this feature type. Don't just copy the library — apply it to this specific design: what does *this* spec's trigger, cap and payout timing allow? Also think beyond the library: what does this design uniquely reward? Good reviews usually find 6–12 meaningful scenarios; pad nothing.

For each scenario capture:
- **How it works** — one or two sentences at design level
- **Actor**
- **Why the design allows it** — the specific gap (no device cap, payout before cooling-off, etc.)
- **Scalability** — does it scale linearly with cheap identities? This is what separates a ₹10k problem from a ₹1 crore problem
- **Likelihood** (High/Med/Low) and **Impact** (High/Med/Low)

### 4. Size the exposure
For the top scenarios, give a rough worst-case estimate with the arithmetic shown, e.g. "₹100 reward × ~5,000 farmed accounts per ring-week ≈ ₹5 lakh/week until detected". Rough is fine — the point is to show which scenarios can blow the budget. Say clearly that these are illustrative estimates.

### 5. Propose guardrails
Read `references/guardrails.md`. For each High/Medium scenario propose one or more guardrails, and for each guardrail state the **cost to genuine users** (friction, delayed reward, false positives, eng effort). A guardrail that kills conversion is not a free win — the PM needs the trade-off to decide. Prefer, in order:
1. **Design changes** that remove the incentive (reward a behaviour that is expensive to fake, delay payout past the refund/chargeback window, pay in non-cashable form)
2. **Caps and limits** (per device, per KYC'd identity, per bank account, per day, campaign budget kill-switch)
3. **Detection** (velocity rules, graph/link analysis, device fingerprinting) — needs data and ops capacity, so flag that
4. **Ops/manual review** — expensive, use for high-value only

### 6. Launch readiness
List monitoring signals for the first 72 hours, the kill switch (who can pause the offer, how fast), and a clawback policy (written in T&Cs before launch — you can't claw back what the terms don't allow).

## Output format

Use this structure. Keep it scannable — the reader is a busy PM deciding what to change before launch.

```markdown
# Abuse Review: <feature name>

**Verdict:** <one line — e.g. "Launchable with 3 changes" / "Not launchable as designed: cash-out loop">
**Biggest risk:** <one line>

## Assumptions
- ...

## Value flows
| # | Value released | Trigger | Recipient | Cash-convertible? |

## Abuse register
| # | Scenario | Actor | Design gap | Scales? | Likelihood | Impact |
(sorted by Likelihood × Impact, highest first)

## Exposure estimate (top risks)
- <scenario>: <arithmetic> — illustrative

## Recommended guardrails
| # | Guardrail | Fixes scenarios | Cost to genuine users | Effort | Priority (Must before launch / Should / Monitor) |

## Launch checklist
- [ ] Monitoring signals for first 72h: ...
- [ ] Kill switch: owner, mechanism, time-to-pause
- [ ] Clawback clause in T&Cs
- [ ] Budget cap and alert threshold

## Open questions
- Questions for risk/legal/eng that change the verdict
```

## Judgment notes

- **Separate abuse from fraud from policy.** A user using their spouse's phone to get a second signup bonus is a policy decision; a ring of 10,000 emulator accounts is fraud. Different responses, different tone in the doc.
- **Don't recommend friction reflexively.** Every guardrail has a conversion cost. If a risk is low-impact, "Monitor" is a valid recommendation.
- **The cash-out path is usually the real problem.** Points that can only be spent in-app are far less attractive than anything that reaches a bank account. Call cash-out loops out explicitly.
- **Check every incentive's qualifying condition separately.** Reviews often scrutinise the headline reward and miss a secondary one (e.g. a merchant bonus with no minimum payment amount, so ₹1 payments farm it). Each payout in the value-flow table needs its own minimum, cap and cooling-off check.
- **Flag side effects for risk/legal**, briefly: tax on incentives paid to businesses, consent needed for device fingerprinting or data used in detection, T&C changes. Don't analyse them in depth — just make sure they're on someone's list.
- **Payout timing beats detection.** Paying after the refund/chargeback/return window closes removes whole classes of abuse for free.
- **India context matters when relevant**: cheap prepaid SIMs and OTP-only signups make identities nearly free; UPI handles and bank accounts can be rented (mule accounts); merchant self-transactions on QR are a common incentive-farming pattern; "loot deal" channels spread exploits within hours. If the product is elsewhere, adapt.
- **Stay defensive.** If the user asks for operational detail on executing an exploit against a real third-party system, decline that part and keep to design-level review.
