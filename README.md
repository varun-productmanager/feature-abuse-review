# Feature Abuse Review

Red-team a feature design before launch. Finds how cashback, referral, rewards, signup bonuses, coupons, credit lines or merchant incentives get abused — by multi-accounting, fraud rings, colluding merchants or insiders — sizes the exposure, and proposes guardrails with their cost to genuine users.

Part of a small set of open-source AI agent skills for product managers building payments, lending and consumer products in India:
[feature-abuse-review](https://github.com/varun-productmanager/feature-abuse-review) ·
[india-payment-failure-matrix](https://github.com/varun-productmanager/india-payment-failure-matrix) ·
[regulation-to-backlog](https://github.com/varun-productmanager/regulation-to-backlog)

## What you get

- A one-line launch verdict and the biggest risk
- Value-flow map: every point where value leaves the company, and whether it can be turned into cash
- Abuse register ranked by likelihood × impact
- Illustrative exposure estimates with the arithmetic shown
- Guardrails with friction cost, effort and priority
- Launch checklist: 72-hour monitoring signals, kill switch, clawback terms, budget alerts

**See a full example:** [abuse review of a ₹2 crore QR cashback campaign](examples/abuse-review.md)

## Install

This follows the open [Agent Skills](https://agentskills.io) `SKILL.md` format.

**Claude Code**

```bash
git clone https://github.com/varun-productmanager/feature-abuse-review.git ~/.claude/skills/feature-abuse-review
```

**Claude.ai / Claude desktop** — download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

**Other agents** that support `SKILL.md` — point them at this folder per their docs.

## Try it

> Red-team this before launch: new users who sign up with phone OTP get ₹50 cashback to their bank account on each of their first 3 UPI payments of ₹100+ at our merchants. Merchants get ₹10 per new customer. Budget ₹2 crore.

## Repo layout

```
SKILL.md        instructions the agent follows
references/     knowledge the skill loads when needed
examples/       a full sample output
evals/          a test case with the checks a good answer must pass
```

## Important

- Design-level review for builders and risk teams — not an operational fraud guide.
- Examples are illustrative and contain no company's internal fraud data.

## Contributing

Spotted a stale rule, a missing case or a better approach? Open an issue or PR — with a source link for anything regulatory.

## License

MIT
