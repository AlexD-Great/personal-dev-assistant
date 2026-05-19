# Personal AI Dev Assistant

An automated daily development workflow powered by Claude — from morning email to end-of-day video script.

## How it works

```
Morning email → You reply with goal → PC or remote? → Code with Claude → Signal end of day → Video script
```

### Workflow steps

1. **Morning email** — Claude scans your GitHub repos and sends a daily briefing
2. **You reply** — Tell Claude what you want to work on (`"Work on project X today"`)
3. **Location check** — Claude asks if you're at your PC or working remotely
4. **Coding session**
   - **PC path** — Open local VS Code and work normally with Claude in the loop
   - **Remote path** — Claude clones the repo, you prompt via phone, Claude executes and pushes
5. **End of day** — Send `"That's a wrap"` via email or chat
6. **Video script** — Claude delivers a summary of the day's build formatted for social media

## Setup

> Full setup guide coming soon.

### Prerequisites

- [Claude Code CLI](https://claude.ai/code)
- GitHub account + personal access token
- (Optional) Email integration for morning trigger

## Project structure

```
personal-dev-assistant/
├── scripts/          # Automation scripts (morning email, end-of-day)
├── prompts/          # Claude prompt templates
├── config/           # Configuration files
└── docs/             # Additional documentation
```

## Roadmap

- [ ] Morning email trigger via cron + Claude
- [ ] GitHub repo scanner
- [ ] Remote session handler (phone → Claude → GitHub)
- [ ] End-of-day signal parser
- [ ] Video script generator for socials
