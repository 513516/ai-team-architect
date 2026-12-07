# AI Team Architect — Claude Plugin

Design and launch your **first real team of AI agents** in one conversation. Claude asks you up to 5 quick questions, then gives you a complete blueprint:

- The best first use case for *you* (and why the others can wait)
- A lean team of 3–5 agents with one Team Lead, the only agent you talk to
- A ready-to-paste prompt for every agent, with built-in approval stops
- A simple workflow, a lean tool stack, and a QA plan
- A 7-day launch plan, one task per day
- **START HERE**: the one thing to do today

## Install

### Claude Code
```
/plugin marketplace add 513516/ai-team-architect
/plugin install ai-team-architect@voex-ai
```
Then ask: *"Help me build my first AI team"*, or run `/ai-team-architect:build-ai-team`.

### Claude app (claude.ai / desktop)
1. Download `plugins/ai-team-architect/skills/build-ai-team` as a folder and zip it (the zip should contain `build-ai-team/SKILL.md`).
2. Go to **Settings → Capabilities → Skills** and upload the zip (where your plan allows it).
3. Ask: *"Help me build my first AI team."*

## What's inside
```
.claude-plugin/marketplace.json        # lets people add this repo as a marketplace
plugins/ai-team-architect/
  .claude-plugin/plugin.json
  skills/build-ai-team/
    SKILL.md                           # the workflow Claude follows
    references/
      use-cases.md                     # how the first use case is chosen
      agent-prompt-template.md         # structure of every agent prompt
      qa-checklist.md                  # failure modes, hand tests, the one number
      output-template.md               # blueprint layout
```

## Safety built in
Every agent prompt it writes stops for your approval before sending, publishing, deleting, or spending money. It never invents facts or numbers and never asks for passwords or API keys in chat.

## License
MIT. Built by Voex-AI Consulting.
