# Abuse Pattern Library

Design-level patterns, grouped by feature type. Use the sections that match the feature under review, then apply them to its specific triggers, caps and payout timing. Patterns are described so PMs can design against them — not as operating instructions.

## Contents
1. Signup / welcome bonuses
2. Referral programs
3. Cashback and transaction rewards
4. Coupons, promo codes, discounts
5. Loyalty points and tiers
6. Free trials and freemium limits
7. Merchant / seller / agent incentives
8. Credit, BNPL and pay-later
9. P2P transfers and wallets
10. Refunds, returns and reversals
11. Cross-cutting patterns

---

## 1. Signup / welcome bonuses
- **Multi-accounting** — one person creates many accounts. Cost per identity is what matters: if signup needs only a phone OTP, each new identity costs one cheap SIM (or a virtual number).
- **Emulator / device farms** — accounts created on emulators or racks of cheap phones; device reset to look new.
- **Bonus-then-abandon** — accounts that exist only to claim the bonus; zero retention. Shows up as a cohort with day-1 activity and nothing after.
- **KYC borrowing** — using family/friends' or purchased KYC documents to pass identity checks.

## 2. Referral programs
- **Self-referral** — referrer refers their own alternate accounts. Two-sided rewards double the payout per fake identity.
- **Referral rings** — groups refer each other in a circle so every member earns.
- **Referral code marketplaces** — codes posted on coupon/deal sites and Telegram groups; not fraud per se, but destroys the "trusted friend" premise and the CAC math.
- **Reward-on-signup instead of on-value** — paying when the referee merely signs up (cheap to fake) instead of after a meaningful, costly action (first real transaction above a threshold, retained 30 days).
- **Paid referrers** — people pay referees part of the bonus to sign up and churn.

## 3. Cashback and transaction rewards
- **Self-transacting / round-tripping** — paying yourself (own merchant QR, own second account, friend's account) and receiving the money back, earning cashback on each loop.
- **Split transactions** — splitting one payment into many small ones to hit "per transaction" rewards or stay under caps.
- **Minimum-amount gaming** — transacting exactly the minimum qualifying amount repeatedly.
- **Pay-then-refund** — earn cashback, then refund/cancel the underlying purchase; cashback not reversed.
- **Merchant collusion** — merchant runs fake transactions with customers and shares the cashback.
- **Cash-out conversion** — cashback credited to a bank account or a wallet that can be withdrawn = direct money loss per loop.

## 4. Coupons, promo codes, discounts
- **Code leakage** — targeted codes shared publicly; deal sites scrape and post them.
- **Brute-forcing / guessable codes** — sequential or short codes enumerated by bots.
- **Stacking** — combining multiple offers that were priced assuming exclusivity.
- **New-user offers claimed by old users** — via new accounts or by changing phone/email.
- **Reselling** — buying discounted goods in bulk to resell.

## 5. Loyalty points and tiers
- **Points farming** — low-cost actions that earn points (check-ins, reviews, small transactions) automated at scale.
- **Tier gaming** — artificially reaching a tier threshold just before measurement, then dropping off.
- **Account takeover for points** — points are less protected than money but redeemable; attackers target dormant balances.
- **Points transfer / pooling** — if transferable, points funnel to one account for cash-equivalent redemption.

## 6. Free trials and freemium limits
- **Serial trials** — new account / new card / new device for each trial.
- **Limit resets** — usage caps tied to something easily changed (cookie, email, device ID).
- **Shared accounts** — one paid account used by many.

## 7. Merchant / seller / agent incentives
- **Fake onboarding** — agents onboard non-existent or inactive merchants to hit acquisition targets and earn per-onboard incentives.
- **Activation farming** — agent or merchant runs the minimum "activation" transactions themselves.
- **Volume inflation** — merchants transact with themselves to reach volume slabs (higher incentive, better loan eligibility, lower MDR).
- **Collusion with customers** — fake purchases to earn per-transaction customer + merchant incentives.
- **Insider override** — staff with power to waive checks, approve payouts or reverse transactions.

## 8. Credit, BNPL and pay-later
- **First-party fraud / bust-out** — build good repayment history on small limits, then max out and disappear.
- **Synthetic identities** — real fragments (borrowed KYC, real phone) combined into a borrower who never intends to repay.
- **Cash-out via merchant** — using credit to "buy" from a colluding merchant who returns cash minus a cut.
- **Limit arbitrage** — using promotional limits or zero-interest periods across many accounts.
- **Promo-interest gaming** — repaying exactly at the edge of a 0% window to farm free float, then default on later.

## 9. P2P transfers and wallets
- **Mule accounts** — accounts used to receive and move proceeds of other frauds; incentives for "first transfer" attract them.
- **Transfer rewards farming** — sending money back and forth between owned accounts.
- **Social engineering exposure** — features like "request money" or collect requests used to trick users into approving payments.

## 10. Refunds, returns and reversals
- **Refund-after-reward** — reward credited on purchase, purchase refunded, reward kept.
- **False non-delivery claims** — "didn't receive" claims on delivered goods.
- **Chargeback abuse** — disputing genuine transactions with the bank after receiving goods/rewards.
- **Double recovery** — getting a refund both from the merchant and via a dispute/chargeback.

## 11. Cross-cutting patterns
- **Loot-deal virality** — any exploitable offer gets posted to deal channels within hours; abuse volume can jump 100× overnight. Plan the kill switch for this.
- **Boundary gaming** — anything with a threshold (amount, count, date) will see activity cluster just above it.
- **Time-window races** — payout before the verification/refund window closes.
- **Policy-gap claims** — exploiting T&Cs that don't explicitly allow clawback or exclusion.
- **Customer support as attack surface** — agents who can manually credit rewards or reverse transactions get socially engineered.
