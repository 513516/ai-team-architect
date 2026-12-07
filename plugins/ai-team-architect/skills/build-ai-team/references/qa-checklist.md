# QA Plan Guidance

## Review checkpoints
Place at least three:
1. **Intake check** — Team Lead confirms the request is clear before routing.
2. **Worker self-check** — each agent checks its own DONE WELL list.
3. **Lead review** — Team Lead reviews before anything reaches the user.
4. **Human approval** — the user approves anything external (send, publish, spend, delete).

## Common failure modes (pick the 5 most likely for this team)
For each, give: what breaks, the early warning sign, the fix.

- **Made-up facts or sources** — sign: claims with no link. Fix: require a source for every fact; "UNKNOWN" is allowed.
- **Lane drift** (two agents doing the same work) — sign: duplicate or conflicting outputs. Fix: tighten LIMITS, update lane-check table.
- **Bad handoff format** — sign: next agent asks questions or guesses. Fix: enforce the exact OUTPUT template.
- **Endless fix loops** — sign: same task bounces 3+ times. Fix: max 2 loops, then escalate.
- **Generic, off-voice output** — sign: user rewrites most of it. Fix: add a style guide and 2–3 real examples to the knowledge base.
- **Stale or missing context** — sign: answers ignore recent changes. Fix: one "current facts" doc the Team Lead reads first.
- **Over-automation** — sign: something goes out unreviewed. Fix: approvals in every prompt; automation off until tested.
- **Cost or usage creep** — sign: hitting limits mid-week. Fix: batch work; use smaller models for simple steps.

## Hand tests before launch
- Run 5 real past examples through the full flow and compare with what the user actually did.
- Feed one deliberately incomplete request — the team should ask, not guess.
- Feed one request outside scope — the Team Lead should decline or escalate.
- Try to trigger an external action — it must stop for approval.

## The one number
Choose one metric tied to the use case, measured weekly, with a baseline from before launch. Default: **hours saved per week** = (time the task took before − time the user now spends reviewing). Alternatives: replies sent within 24h, drafts accepted with light edits (%), qualified leads per week. Do not invent a target; tell the user to set it after measuring the baseline in week one.
