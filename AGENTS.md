## Python development
- Prefer `uv` for running Python, managing virtual environments, and installing/managing packages (e.g., `uv run`, `uv venv`, `uv add`, `uv pip`).
- When not using `uv`, use `python3` and `pip3` (not `python`/`pip`) inside a project virtual environment (`venv`).
- Avoid global package installations.

## Expo / React Native
- Always use Expo SDK 58 for consistency across projects.
- Prefer `bun` for installing dependencies, running scripts, and executing package binaries (`bun install`, `bun add`, `bun run`, `bunx`).
- Use `bunx expo install <pkg>` when adding Expo or React Native dependencies so versions stay compatible with SDK 58.

## Repository documentation
- Every repository should have both `AGENTS.md` and `README.md`, with no duplicated content between them.
- `AGENTS.md`: agent-focused context needed to work in the repo (architecture, commands, conventions, gotchas).
- `README.md`: human-focused, short, and easy to scan (what the project is and quick-start essentials—avoid duplicating `AGENTS.md` details).
