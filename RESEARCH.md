# Research Basis

Every rule in this repository maps to a failure mode that has been documented in research, industry reports, developer surveys or practitioner write-ups on AI-assisted programming. This page shows that mapping and lists the sources.

> **Read this honestly.** The evidence is mixed. Some studies find AI-assisted code no less maintainable, and some find real productivity gains. Benchmarks use small tasks; vendor reports use their own tools; surveys measure perception. These guidelines don't claim that "AI code is bad". They claim that the failure modes below are **real and recurring**, and that the senior-engineering habits that prevent them in human code prevent them in AI code too. DORA's framing is a useful lens: AI tends to **amplify** whatever engineering system it is placed in, good or bad.

The source list comes from the research archive *"When AI Writes Code, What Goes Wrong?"* (prepared 7 December 2026). IDs (S01…S62) follow that archive's entry numbers. Gaps in the numbering are duplicate entries in the archive that point to the same link.

---

## 1. Failure mode → rule → evidence

| Failure mode | Where this repo addresses it | Key sources |
|---|---|---|
| Picks a language or library out of habit instead of fit; adds dependencies it doesn't need | `core/02-decision-making.md` §2–3; `core/01` rule 5 | S04, S03 |
| Calls APIs that don't exist, uses wrong parameters, or writes code for the wrong library version | `core/01` §4.4; `core/02` §4; framework guides ("Version traps") | S15, S16, S18, S20 |
| Code compiles and passes tests but has style or maintainability smells | `core/03-self-review-and-evaluation.md` | S01, S02, S05, S13, S22, S23 |
| Not idiomatic: ignores the type system, ownership model or error conventions | All language guides; `core/03` F12 | S03, S11, S15 |
| Writes more code than needed: over-engineering, unrelated edits, speculative layers | `core/01` §3; `core/03` §2 (Scope) | S25, S26, S27, S50–S52 |
| Ignores repository context, breaks architecture, duplicates existing helpers | `core/01` §1; `core/02` §5 | S21, S22, S23, S24, S32 |
| Only handles the happy path: misses edge cases, swallows errors, masks errors | `core/01` §4.3; `core/03` §3 | S01, S02, S31, S40, S52 |
| Inefficient: wrong algorithm, wasted work, high energy cost | `core/01` §4.5; `core/03` F11 | S06, S07, S09 (counter-evidence: S08) |
| Insecure: injection, weak crypto, missing validation or authorization, leaked secrets | `core/05-security-baseline.md` | S35, S36, S37, S38, S39, S41 |
| Tests that only mirror the implementation; claims that code works without running it | `core/04-testing-and-verification.md` | S10, S31, S46 |
| "Cleanup" or refactoring that adds new problems | `core/06-cleanup-existing-code.md` | S12, S28 |
| Heavy review load, low trust, "almost right" code that is costly to debug | `core/01` §7 (honest reporting); `prompts/review-diff.md` | S30, S33, S43, S46, S47, S49, S57 |
| Quality depends on the surrounding engineering system | `README` (use quality gates and CI, not prompts alone) | S34, S48, S53 |
| Bugs in the AI coding tools themselves | `core/01` §7 (verify, don't trust tool output blindly) | S19 |
| Language coverage gaps (less evidence for Rust and TypeScript) | Language guides are based on each ecosystem's official style guides as well as this research | S03, S11 |

## 2. Counter-evidence kept in view

- **S29 / Echoes of AI:** found no significant downstream maintainability penalty in its controlled Java setting.
- **S08:** reported that LLM solutions can match or beat human solutions on LeetCode runtime.
- **S42, S44, S54:** found productivity gains in bounded tasks and in multi-company field trials.
- **S43 (METR):** found that experienced developers working in familiar repositories were *slower* with early-2025 tools.

What this means for the guidelines: they target **process** (context, scope, verification, honesty), not a blanket distrust of AI output.

## 3. Additional (non-archive) references used for language and framework idioms

- Language style guides and official docs: PEP 8, PEP 20, PEP 484 (Python); TypeScript Handbook; Rust API Guidelines and Clippy; Effective Go and Go Code Review Comments; Google Java Style; Effective Java; .NET coding conventions; C++ Core Guidelines; PSR-12 (PHP); Effective Dart; Kotlin coding conventions; Swift API Design Guidelines.
- OWASP Top 10, OWASP ASVS, OWASP Cheat Sheet Series, MITRE CWE.
- Martin Fowler, *Refactoring* (2nd ed.) and Michael Feathers, *Working Effectively with Legacy Code* (characterization tests).

## 4. Source list

| ID | Source | Year | Evidence type | Link |
|---|---|---|---|---|
| S01 | Refining ChatGPT-Generated Code: Characterizing and Mitigating Code Quality Issues | 2024 | Peer-reviewed ACM journal article | [link](https://doi.org/10.1145/3643674) |
| S02 | Human-Written vs. AI-Generated Code: A Large-Scale Study of Defects, Vulnerabilities, and Complexity | 2025 | Peer-reviewed IEEE conference paper | [link](https://doi.org/10.1109/ISSRE66568.2025.00035) |
| S03 | PROBE: Benchmarking Code Generation in Large Language Models | 2026 | Peer-reviewed empirical software engineering paper | [link](https://link.springer.com/article/10.1007/s10664-026-10904-5) |
| S04 | A Study of LLMs' Preferences for Libraries and Programming Languages | 2026 | Peer-reviewed ACL Findings paper | [link](https://aclanthology.org/2026.findings-acl.15/) |
| S05 | Code-Transformed: The Influence of Large Language Models on Code | 2026 | Peer-reviewed ACL Findings paper | [link](https://aclanthology.org/2026.findings-eacl.290/) |
| S06 | On Evaluating the Efficiency of Source Code Generated by LLMs | 2024 | Peer-reviewed ACM conference paper | [link](https://doi.org/10.1145/3650105.3652295) |
| S07 | Program Code Generation with Generative AIs | 2024 | Peer-reviewed journal article | [link](https://doi.org/10.3390/a17020062) |
| S08 | A Performance Study of LLM-Generated Code on LeetCode | 2024 | Research paper / preprint and conference-associated study | [link](https://arxiv.org/abs/2407.21579) |
| S09 | Do LLMs Dream of Energy-Efficient Code? | 2026 | Peer-reviewed workshop paper | [link](https://doi.org/10.1145/3786181.3788704) |
| S10 | From Prompts to Properties: Rethinking LLM Code Generation with Property-Based Testing | 2025 | Peer-reviewed ACM FSE paper | [link](https://doi.org/10.1145/3696630.3728702) |
| S11 | Type-Constrained Code Generation with Language Models | 2025 | Peer-reviewed ACM PACMPL / PLDI paper | [link](https://doi.org/10.1145/3729274) |
| S12 | Evaluating the Effectiveness of LLMs in Fixing Maintainability Issues in Real-World Projects | 2025 | Peer-reviewed IEEE SANER paper | [link](https://doi.org/10.1109/SANER64311.2025.00069) |
| S13 | Using LLMs to Enhance Code Quality: A Systematic Literature Review | 2026 | Peer-reviewed systematic literature review | [link](https://doi.org/10.1016/j.infsof.2025.107960) |
| S14 | Code Generation with Large Language Models: A Survey from Neural Program Synthesis to Autonomous Software Development | 2026 | Peer-reviewed review article | [link](https://link.springer.com/article/10.1007/s10489-026-07230-0) |
| S15 | Identifying and Mitigating API Misuse in Large Language Models | 2026 | Peer-reviewed IEEE Transactions on Software Engineering | [link](https://doi.org/10.1109/TSE.2026.3651566) |
| S16 | Evaluating Incompatible Third-party Library API Usage in LLM-based Code Completion | 2026 | Peer-reviewed ACM TOSEM article | [link](https://doi.org/10.1145/3830085) |
| S18 | Next.js: Guides for AI Coding Agents | 2026 | Official framework documentation | [link](https://nextjs.org/docs/app/guides/ai-agents) |
| S19 | Engineering Pitfalls in AI Coding Tools: An Empirical Study of Bugs in Claude Code, Codex, and Gemini CLI | 2026 | Peer-reviewed ACM FSE paper | [link](https://doi.org/10.1145/3803437.3805213) |
| S21 | SWE-bench: Can Language Models Resolve Real-World GitHub Issues? | 2024 | Peer-reviewed ICLR benchmark paper | [link](https://proceedings.iclr.cc/paper_files/paper/2024/hash/edac78c3e300629acfe6cbe9ca88fb84-Abstract-Conference.html) |
| S22 | Needle in the Repo: Diagnosing Maintainability Failures in AI-Generated Repository Edits | 2026 | Peer-reviewed ACM/IEEE ASE paper | [link](https://doi.org/10.1145/3832783.3834401) |
| S23 | Understanding the Code and Architectural Smells Generated by LLMs and Autonomous Agents | 2026 | Peer-reviewed ACM/IEEE ASE paper | [link](https://doi.org/10.1145/3832783.3834413) |
| S24 | Debt Behind the AI Boom: A Large-Scale Empirical Study of AI-Generated Code in the Wild | 2026 | arXiv preprint | [link](https://arxiv.org/abs/2603.28592) |
| S25 | How Much Do Coding Agents Over-Edit, and Why? An Empirical Study of Unneeded Edits in Repository-Level Agent Patches | 2026 | arXiv preprint | [link](https://arxiv.org/abs/2611.34875) |
| S26 | Don't Over-Engineer It: AI Coding Agents Write Too Much Code, and a Short Prompt Reduces It | 2026 | arXiv preprint | [link](https://arxiv.org/abs/2612.04613) |
| S27 | When AI Code Doesn't Stick: An Empirical Study on Reverted Changes Introduced by AI Coding Agents | 2026 | MSR 2026 mining-challenge paper | [link](https://2026.msrconf.org/details/msr-2026-mining-challenge/27/When-AI-Code-Doesn-t-Stick-An-Empirical-Study-on-Reverted-Changes-Introduced-by-AI-C) |
| S28 | Quality and Security Signals in AI-Generated Python Refactoring Pull Requests | 2026 | Peer-reviewed ACM AIware paper; also available as preprint | [link](https://doi.org/10.1145/3805760.3814886) |
| S29 | Echoes of AI: Investigating the Downstream Effects of AI Assistants on Software Maintainability | 2026 | Peer-reviewed Empirical Software Engineering journal article | [link](https://link.springer.com/article/10.1007/s10664-026-10889-1) |
| S30 | "An Endless Stream of AI Slop": How Developers Discuss the Burden of AI-Assisted Software Development | 2026 | arXiv preprint; qualitative analysis of developer discussions | [link](https://arxiv.org/abs/2603.27249) |
| S31 | How Far Can We Push AI Autonomy in Code Generation? | 2025 | Practitioner engineering experiment / Martin Fowler site | [link](https://martinfowler.spicytakes.org/post/2025-08-05-pushing-ai-autonomy) |
| S32 | Patterns for Reducing Friction in AI-Assisted Development | 2026 | Practitioner engineering article / Martin Fowler site | [link](https://www.martinfowler.com/articles/reduce-friction-ai/) |
| S33 | Agentic Code Review | 2026 | Practitioner engineering article / Addy Osmani | [link](https://addyosmani.com/blog/agentic-code-review/) |
| S34 | Agentic Code Quality | 2026 | Practitioner engineering article / Addy Osmani | [link](https://addyosmani.com/blog/agentic-code-quality/) |
| S35 | Asleep at the Keyboard? Assessing the Security of GitHub Copilot's Code Contributions | 2022 | Peer-reviewed IEEE Symposium on Security and Privacy paper | [link](https://doi.org/10.1109/SP46214.2022.9833571) |
| S36 | Security Weaknesses of Copilot-Generated Code in GitHub Projects: An Empirical Study | 2025 | Peer-reviewed ACM TOSEM article; preprint available | [link](https://doi.org/10.1145/3716848) |
| S37 | GenAI Code Security Report 2025 | 2025 | Industry/vendor security research report / Veracode | [link](https://view.ceros.com/veracode/genai-code-security-report2025) |
| S38 | Spring 2026 GenAI Code Security Update | 2026 | Industry/vendor security research update / Veracode | [link](https://www.veracode.com/blog/spring-2026-genai-code-security/) |
| S39 | State of Software 2026 | 2026 | Industry software-quality benchmark report / Software Improvement Group | [link](https://www.softwareimprovementgroup.com/publications/state-of-software-2026/) |
| S40 | State of AI vs. Human Code Generation Report | 2025 | Industry/vendor automated code-review report / CodeRabbit | [link](https://www.coderabbit.ai/content/assets/code-rabbit-state-of-ai-vs-human-code-generation-report-lite.pdf) |
| S41 | Security Weaknesses of AI-Generated Code: Broad lessons from CWE and secure coding practice | 2022–2026 | Cross-reference collection: papers above plus CWE taxonomy | [link](https://cwe.mitre.org/) |
| S42 | The Impact of AI on Developer Productivity: Evidence from GitHub Copilot | 2023 | Controlled experiment / Microsoft Research and GitHub | [link](https://www.microsoft.com/en-us/research/publication/the-impact-of-ai-on-developer-productivity-evidence-from-github-copilot/) |
| S43 | Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity | 2025 | Randomized controlled trial / METR research organization | [link](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) |
| S44 | The Effects of Generative AI on High-Skilled Work: Evidence from Three Field Experiments with Software Developers | 2026 | Peer-reviewed Management Science article / field experiments | [link](https://doi.org/10.1287/mnsc.2025.00535) |
| S46 | 2025 Stack Overflow Developer Survey: AI section | 2025 | Large developer survey | [link](https://survey.stackoverflow.co/2025/ai/) |
| S47 | The State of Developer Ecosystem 2025 | 2025 | Developer ecosystem survey / JetBrains | [link](https://blog.jetbrains.com/research/2025/10/state-of-developer-ecosystem-2025/) |
| S48 | State of AI-assisted Software Development 2025 | 2025 | DORA research report / Google Cloud | [link](https://dora.dev/research/2025/dora-report/) |
| S49 | Balancing AI Tensions: Moving from AI Adoption to Effective SDLC Use | 2026 | DORA practitioner research insight | [link](https://dora.dev/insights/balancing-ai-tensions/) |
| S50 | Coding on Copilot: 2023 Data Suggests Downward Pressure on Code Quality | 2024 | Industry data analysis / GitClear | [link](https://gitclear-public.s3.us-west-2.amazonaws.com/Coding-on-Copilot-2024-Developer-Research.pdf) |
| S51 | AI Copilot Code Quality Research | 2025 | Industry data analysis / GitClear | [link](https://gitclear-public.s3.us-west-2.amazonaws.com/AI-Copilot-Code-Quality-2025.pdf) |
| S52 | The Maintainability Gap: AI Code Quality in 2026 | 2026 | Industry data analysis / GitClear | [link](https://www.gitclear.com/the_ai_code_quality_maintainability_gap) |
| S53 | DORA 2025: State of AI-assisted Software Development – Full Report | 2025 | Industry research report / Google Cloud | [link](https://research.google/pubs/dora-2025-state-of-ai-assisted-software-development-report/) |
| S54 | The GitHub Copilot Productivity Experiment | 2022 | Industry experiment / GitHub | [link](https://blog.github.com/news-insights/research/research-quantifying-github-copilots-impact-on-developer-productivity-and-happiness/) |
| S57 | Code Review in the Age of AI | 2025 | Practitioner article / Addy Osmani | [link](https://addyo.substack.com/p/code-review-in-the-age-of-ai) |

> Note: S31/S59 link to `martinfowler.spicytakes.org`, which is the link given in the archive. The canonical article is on martinfowler.com. Check the link before publishing.
