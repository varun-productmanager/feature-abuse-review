# Guardrail Menu

For each guardrail: what it stops, and what it costs genuine users. Always state the cost in the review — the PM is trading abuse loss against conversion.

## 1. Design changes (cheapest, most effective — try first)
| Guardrail | Stops | Cost to genuine users |
|---|---|---|
| Reward a costly action, not a cheap one (first real transaction ≥ ₹X, or retained 30 days, instead of signup) | Multi-accounting, referral farming | Lower headline appeal; slower gratification |
| Delay payout past refund/return/chargeback window | Pay-then-refund, refund-after-reward | Reward feels slower; explain clearly in UI |
| Pay in non-cashable form (in-app credit, scratch card for next purchase) | Cash-out loops, round-tripping | Less attractive than cash |
| Cap total reward per campaign and per identity | Unbounded loss from any exploit | Late users miss out; communicate "while budget lasts" |
| Reward the receiver only after their own meaningful activity (referrals) | Self-referral, paid referrers | Referrer waits longer |
| Randomised / variable rewards instead of fixed | Makes exact-loop math unprofitable | Perceived as less fair by some |
| Exclude transactions between linked parties (same device, same bank account, same KYC) | Self-transacting, merchant collusion | Small false positives in families sharing devices |

## 2. Identity, caps and limits
| Guardrail | Stops | Cost |
|---|---|---|
| One reward per KYC'd identity (PAN/Aadhaar-verified), not per phone | Multi-accounting | KYC friction before reward |
| One reward per device (fingerprint, not just device ID) | Device-reset farming | Shared family phones lose out |
| One reward per bank account / UPI-linked account | Mule-account farming | Joint accounts affected |
| Velocity limits (N rewards per day/week per identity, per merchant) | Scripted farming | Power users occasionally capped |
| Minimum account age before reward eligibility | Fresh fake accounts | Delays new-user offers |
| Rate limits and non-guessable codes (long, random, single-use) | Coupon brute-forcing | None meaningful |

## 3. Detection (needs data, rules engine and ops capacity)
| Guardrail | Stops | Cost |
|---|---|---|
| Emulator/root/device-farm detection | Farms | Some false positives on custom ROMs |
| Graph/link analysis (shared devices, IPs, bank accounts, referral chains) | Rings, self-referral | Data/infra effort |
| Anomaly alerts (reward claims vs forecast, cohort retention, threshold clustering) | Viral loot-deal abuse | Ops on-call |
| Merchant risk scoring (self-transactions, ticket-size patterns, new-merchant spikes) | Merchant collusion | Possible friction for genuine small merchants |

## 4. Process and policy
| Guardrail | Stops | Cost |
|---|---|---|
| Clawback clause in T&Cs (before launch) | Lets you reverse abusive rewards | None; legal review time |
| Kill switch with named owner and <30 min pause time | Limits viral blowouts | Eng effort to build config-driven offers |
| Campaign budget alerts at 50/80/100% | Budget overrun | None |
| Maker-checker for manual reward credits / reversals | Insider abuse, social engineering of support | Slower support resolution |
| Manual review queue for high-value payouts | Large single losses | Ops cost; delays for genuine high-value users |
| Agent incentive clawback if onboarded merchant inactive at day 30/60 | Fake onboarding | Agents paid later |

## Choosing
- Fix the design first; detection is a backstop, not a strategy.
- Match strength to exposure: a ₹10 reward doesn't justify KYC friction; a ₹500 cashable reward probably does.
- Say what you'd monitor instead when you recommend *not* adding friction.
