# Blueprint Output Template

Use these headings in this order. Keep each section tight; the user should be able to read the whole blueprint in one sitting.

## 1. Your Snapshot
- What you do / goal this month / skills / hours per week / first job to offload
- Assumptions used: [list, or "none"]

## 2. Use Case
| Use case | Hours saved this month | Risk | Data ready | Fit | Verdict |
|---|---|---|---|---|---|
Pick: **[use case]** — [one sentence why].
Why the others can wait: [2 lines].

## 3. The Team
| Agent | Owns | Never does | Receives | Produces | Hands to |
|---|---|---|---|---|---|
Team Lead marked ★. The user only talks to the Team Lead.

## 4. Agent Design
Per agent: Role · Purpose · Decision rules · Input format · Output format · Done well.
Then a **lane check** table: task → owning agent (every task appears once).

## 5. Agent Prompts
One code block per agent using `agent-prompt-template.md`. Team Lead first.

## 6. Workflow
1. You → Team Lead: [request]
2. Team Lead → [Agent]: [task]
3. ... review points marked 🔍, approval points marked ✋
N. Team Lead → You: final answer
Fix loop: [what loops back, max 2 times, then escalate].

## 7. Tool Stack
| Need | Tool | Why it earns its place | Cost |
|---|---|---|---|
| AI model | Claude | ... | ... |
| Docs / knowledge base | ... | ... | ... |
| Spreadsheet / database | ... | ... | ... |
| Task manager | ... | ... | ... |
| Communication | ... | ... | ... |
| Light automation | ... | ... | optional |
Don't state prices you haven't verified; write "check current pricing".

## 8. QA Plan
- Checkpoints
- 5 ways it could break (break · warning sign · fix)
- Hand tests before launch
- The one number: [metric] — baseline in week one

## 9. 7-Day Launch Plan
| Day | Set up | Test | Fix | Switch on |
|---|---|---|---|---|
Day 1 = Team Lead + knowledge doc. Add one agent at a time. Day 7 = full run + measure the number.

## 10. START HERE
One action, under 30 minutes, starting today: [specific action].
