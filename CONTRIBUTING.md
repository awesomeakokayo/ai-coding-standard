# Contributing

Thanks for helping AI write better code.

## What's welcome
- **Corrections**: outdated framework APIs, wrong version notes, inaccurate claims.
- **New language or framework guides**: Elixir/Phoenix, Ruby/Rails, Scala, Svelte/SvelteKit, Angular, Remix, Symfony, Unity/C#, Solidity, Terraform/IaC, SQL, and more.
- **"Common AI mistakes" rows** you've seen in real projects, with the better alternative.
- **Research links** for `RESEARCH.md`, with the evidence type labelled honestly (peer-reviewed, preprint, vendor report, survey, practitioner article).

## Style rules for guide files
1. **Write instructions to the AI** in the imperative ("Use…", "Never…"), and keep them short.
2. **Every rule must be actionable and checkable.** Avoid vague advice like "write clean code".
3. Use this structure for language and framework files: *Before writing (versions and tooling) → Idioms → Types → Errors → Async/concurrency → Structure → Security → Testing → Common AI mistakes table → Quality gate commands.*
4. **Flag version-specific advice** ("Next 15+", "Pydantic v2", "Spring Boot 3"). Frameworks change fast, and stale advice is part of the problem we're solving.
5. Keep files reasonably small. Agents load them into limited context windows, so prefer tables and bullets over prose.
6. Don't promote a vendor's product unless it's the de facto standard for that ecosystem, and say when alternatives are fine.
7. Project conventions always win over these guides. Write rules that defer to the existing codebase.

## Process
1. Open an issue describing the change (or just send a PR for small fixes).
2. One topic per PR.
3. If you add a language folder, include a `README.md` index and link it from the root `README.md` and `AGENTS.md`.
