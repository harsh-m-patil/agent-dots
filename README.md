# agent-dots

Personal configuration for the [pi coding agent](https://www.npmjs.com/package/@mariozechner/pi-coding-agent).

This repository currently contains:

- custom pi extensions in `.pi/agent/extensions/`
- local reusable agent skills in `.agents/skills/`

## Included extensions

### `diff`
Adds a `/diff` command that:

- reads `git status --porcelain`
- shows changed files in a TUI picker
- opens the selected file in `nvimdiff`
- falls back to opening the file in `nvim` when needed

### `files`
Adds a `/files` command that:

- inspects the current session branch
- lists files that were `read`, `write`, or `edit`ed
- sorts them by most recent activity
- opens the selected file in VS Code

### `tps`
Shows a UI notification after an agent run with:

- output tokens/sec
- input/output token counts
- cache read/write counts
- total tokens and elapsed time

## Included skills

- `grill-me` — stress-test a plan or design through intensive questioning
- `tdd` — test-driven development workflow
- `to-issues` — break plans/specs into GitHub issues
- `to-prd` — turn conversation context into a PRD GitHub issue

## Structure

```text
.pi/agent/extensions/
  diff.ts
  files.ts
  tps.ts

.agents/skills/
  grill-me/
  tdd/
  to-issues/
  to-prd/
```

## Notes

This is a lightweight dotfiles-style repo for pi agent customization. Expand it with additional extensions, prompts, themes, or workflow helpers as needed.
