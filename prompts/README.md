# Ready-to-Paste Prompts

Copy-paste starters for common jobs. Each prompt tells the AI which guideline files to follow. Replace the `<…>` placeholders.

| Prompt | Use when |
|---|---|
| [`start-new-project.md`](start-new-project.md) | Starting a new app or service from scratch |
| [`implement-feature.md`](implement-feature.md) | Adding a feature to an existing codebase |
| [`fix-bug.md`](fix-bug.md) | Fixing a bug |
| [`cleanup-codebase.md`](cleanup-codebase.md) | Cleaning or refactoring existing (often AI-written) code without breaking it |
| [`review-diff.md`](review-diff.md) | Asking an AI to review a change or PR |

**Tip:** if your tool can read files in the repository (Claude Code, Cursor, Codex, Copilot agent, Aider and others), point it at the files by path. If it can't, paste the contents of `AGENTS.md` plus the relevant language file into the chat first.
