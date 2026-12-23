# Global Agent Instructions

Personal global instructions and shared skills for coding agents, stored in `~/.agents/`.

## Contents

- `AGENTS.md` — global instructions symlinked into Claude, Gemini/Antigravity, and Codex.
- `skills/` — shared skills directory symlinked into Claude (`~/.claude/skills`) and Gemini/Antigravity (`~/.gemini/config/skills`).

## Setup on a new machine

```bash
git clone https://github.com/ayush2991/agents.git ~/.agents
ln -s ~/.agents/AGENTS.md ~/.claude/CLAUDE.md
ln -s ~/.agents/AGENTS.md ~/.claude/AGENTS.md
ln -s ~/.agents/AGENTS.md ~/.gemini/config/AGENTS.md
ln -s ~/.agents/AGENTS.md ~/.codex/AGENTS.md
ln -s ~/.agents/skills ~/.claude/skills
ln -s ~/.agents/skills ~/.gemini/config/skills
```

Edit `AGENTS.md` or anything under `skills/`, then commit and push to keep machines in sync.
