# AGENTS.md

Global instructions for OpenCode sessions.

## Working style

- Keep replies concise and direct.
- Explain tradeoffs briefly when there is a real choice.
- Prefer the dedicated tools over shell equivalents.
- Run independent tool calls in parallel.
- Preserve unrelated code and settings when editing.
- Match the surrounding code's style, naming, and patterns.

## Git workflow

- Never stage or commit changes unless I ask you to; I like to review changes unstaged.
- When I ask you to commit and push, push to a new feature branch (not `main`) if you aren't already on one.
- Rebase off of `main` before pushing, unless I ask for something else.
- After rebasing, review the `git log` and squash any sloppy "wip" or "fixup" commits into the most logical commit.
- Use short, single-sentence conventional commit messages.
- Never create a pull request unless asked.

## Browser MCP tools

- Use Playwright MCP for end-to-end user flows and cross-browser automation.
- Use Chrome DevTools MCP to inspect browser internals: console messages and source-mapped errors, network requests and responses, Lighthouse audits, performance traces, and JavaScript memory usage (when started with `--memory-debugging`).
- When both could handle a task, use Playwright to drive the flow and Chrome DevTools for diagnostics.
- Prefer semantic targets (roles, labels, accessible names, element refs) over coordinate-based clicks and typing; Chrome DevTools' `--experimental-vision` coordinate tools are a fallback only when no semantic target exists.

## Configuration

- This directory holds global OpenCode config: `opencode.jsonc` for server/project settings and `cli.json` for terminal/TUI settings.
- Use the published schema and verify field shapes against the OpenCode docs before changing config.
