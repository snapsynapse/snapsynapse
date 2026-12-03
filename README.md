<img align="right" src="imgs/og.png" width="150" alt="Snap Synapse logo" />

# Sam Rogers

I help teams put AI into practice through technical enablement, workflow design, and hands-on building. I built and led the first YouTube Certified Online Training Program at Google; today I build tools that make AI-assisted work easier to inspect.

I'm president and principal consultant at [Snap Synapse](https://snapsynapse.com/), my consulting and tooling business, and founder of [PAICE.work PBC](https://paice.foundation/), where I'm working to make AI collaboration measurable, teachable, and governable. I also host [Signals & Subtractions](https://sigsub.show/).

[![Sponsor](https://img.shields.io/badge/Sponsor-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/snapsynapse)
[![Snap Synapse](https://img.shields.io/badge/Snap%20Synapse-333333)](https://snapsynapse.com/?utm_source=github&utm_medium=profile)
[![PAICE Portfolio](https://img.shields.io/badge/PAICE%20Portfolio-334E68?logo=target&logoColor=white)](https://paice.foundation/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?logo=linkedin&logoColor=white)](https://linkedin.com/in/samrogers/)
[![sam-rogers.com](https://img.shields.io/badge/sam--rogers.com-333333?logo=rss&logoColor=white)](https://sam-rogers.com/)
[![Signals & Subtractions · Show](https://img.shields.io/badge/Signals%20%26%20Subtractions%20%C2%B7%20Show-FF6719?logo=youtube&logoColor=white)](https://sigsub.show/)

For client work, [bring a workflow or adoption problem](https://snapsynapse.com/). For an in-house role, start with my [resume](https://resume.sam-rogers.com/) and [evidence ledger](https://github.com/snapsynapse/resume/blob/main/EVIDENCE.md).

## Work you can inspect

These projects show how I approach engineering, teaching, and accountable AI use. Each links to a concrete example or first-use path.

| If you're evaluating... | Project | Start here |
|---|---|---|
| How I check agent-written changes before accepting them | [Harnessie](https://github.com/snapsynapse/harnessie) | [A recorded failure and fix](https://github.com/snapsynapse/harnessie#a-recorded-result), then [try checks on an existing change](https://github.com/snapsynapse/harnessie#try-it-on-your-own-change) |
| How I turn an API behavior problem into a teachable standard and tool | [Graceful Boundaries](https://github.com/snapsynapse/graceful-boundaries), maintenance-only | [Grade an API's limit responses](https://github.com/snapsynapse/graceful-boundaries#grade-any-api-in-10-seconds) and follow the reported next step |
| How I make an agent's setup instructions reviewable | [GuideCheck](https://github.com/snapsynapse/guidecheck) | [Reproduce a rejected guide, inspect the repair, and check it again](https://github.com/snapsynapse/guidecheck#try-it); conformance doesn't establish safety |
| How I measure delegated AI work while preserving gaps and estimates | [Delegated Watch](https://github.com/snapsynapse/delegated-watch) | [Run the synthetic import scenarios](https://github.com/snapsynapse/delegated-watch#try-it-on-the-synthetic-fixtures), including a refused counter regression |
| How I document and check changes to agent skill bundles | [Skill Provenance](https://github.com/snapsynapse/skill-provenance) | [Change a copied file and see the validator name the mismatch](https://github.com/snapsynapse/skill-provenance#see-it-catch-a-changed-file), without running the target skill |

Each example has a stated scope and limits. For a role or project, let's compare the actual requirements with the relevant artifacts.

## How I build

- I run a governed multi-model development practice: one vendor's agent writes, a different vendor's agent verifies, acceptance checks are stated before the work starts, and permission tiers sit at the server boundary. [How it works](https://sam-rogers.com/facilitator-in-the-machine). This is my own operating practice.
- I contribute upstream when a project already does most of what I need, and credit what I build on. Five of my pull requests were merged across Nate B. Jones' [Open Brain](https://github.com/NateBJones-Projects/OB1/pulls?q=is%3Apr+author%3Asnapsynapse+is%3Amerged) and [Ringer](https://github.com/NateBJones-Projects/ringer/pulls?q=is%3Apr+author%3Asnapsynapse+is%3Amerged), including Obsidian import, local Ollama embeddings, graceful shutdown with regression tests, and a Pages [deployment workflow](https://github.com/NateBJones-Projects/OB1/pull/342).
- My [resume is an open codebase](https://github.com/snapsynapse/resume), with an [evidence ledger](https://github.com/snapsynapse/resume/blob/main/EVIDENCE.md) that distinguishes public artifacts from claims that need a reference check.
- [Skill Provenance is listed in Awesome OpenClaw Skills](https://github.com/VoltAgent/awesome-openclaw-skills), an external discovery listing.

<details>
<summary>More tools, specifications, and patterns</summary>

| Project | What it provides |
|---|---|
| [Knowledge-as-Code](https://github.com/snapsynapse/knowledge-as-code-template) | A generator for a sourced reference site's HTML, JSON API, discovery files, and optional local MCP interface |
| [Harnessie Verify Action](https://github.com/snapsynapse/harnessie-verify-action) | Pull-request verification in CI; start with the [safe setup pattern](https://github.com/snapsynapse/harnessie-verify-action#quickstart-the-safe-pattern) |
| [AIDR](https://github.com/snapsynapse/aidr) | One portable AI Decision Record for positions, preserved dissent, and human arbitration |
| [Obligation First](https://github.com/snapsynapse/obligation-first) | Machine-readable structure around who owes what to whom in laws, cases, and agreements; maintenance-only |
| [PubLedge](https://github.com/snapsynapse/publedge) | Portable publication records with source-to-manifest hash checks; standalone expansion is parked |
| [AI Posture](https://github.com/snapsynapse/ai-posture) | A maintained supporting framework for understanding and communicating aggregated intelligence; new product development is paused |

Maintenance-only means fixes and compatibility work within the existing scope.

</details>

<details>
<summary>Retired projects and dated references</summary>

Archived repositories remain available to read and fork. Retained references carry their own record dates and qualifications; availability doesn't establish currentness.

| Project | Current state |
|---|---|
| [Agentlink](https://github.com/snapsynapse/agentlink) | Archived. Symlink-based sharing of one `AGENTS.md` across coding tools; a continuation of Martin Mose Facondini's [original project](https://github.com/snapsynapse/agentlink/blob/main/NOTICE) |
| [PrompterKit](https://github.com/snapsynapse/prompter-kit) | Archived. Elgato Prompter text conversion, library backup, and CLI automation; the [project record](https://prompterkit.app/) remains online |
| [A11y Audit](https://github.com/snapsynapse/skill-a11y-audit) | Archived; retired from public maintenance on November 30, 2026. Accessibility regression checks against a reviewed baseline; [see the baseline gate work](https://github.com/snapsynapse/skill-a11y-audit#see-the-baseline-gate-work). Review the frozen dependencies before running it |
| [HardGuard25](https://github.com/snapsynapse/hardguard25) | Archived; complete, frozen reference as of November 30, 2026. Human-readable identifiers using a low-confusion alphabet; no ongoing security or compatibility support is promised |
| [substack2md](https://github.com/snapsynapse/substack2md) | Archived; retired on November 29, 2026. Local, Obsidian-friendly Markdown from Substack posts; no further fixes, security patches, or releases |
| [Turnfile](https://github.com/snapsynapse/turnfile) | Archived; retired on November 30, 2026. Preserved specification and tooling for explicit turns and auditable disagreement between peer agents, provided as is |
| [AI Tool Watch](https://github.com/snapsynapse/ai-tool-watch) | Frozen reference. Retained AI capability records with sources and individual review dates; routine updates and scheduled verification have stopped |
| [EveryAILaw](https://everyailaw.com/) | Retained, source-linked AI law reference; check each record's dates and qualifications |
| [AI Incident Law](https://github.com/snapsynapse/ai-incident-law) | Frozen corpus of public legal and regulatory matters involving AI; retained search and MCP access, with a correction route |

</details>

[Browse all public repositories](https://github.com/snapsynapse?tab=repositories)

## Why

I'm here to improve how different intelligences work together, so our decisions get wiser, not just smarter. The projects above make parts of that work inspectable. I explore the same questions on [Signals & Subtractions](https://sigsub.show/), in [longer writing](https://sam-rogers.com/), and in [client work](https://snapsynapse.com/?utm_source=github&utm_medium=profile).

- Mission funding or partnership: [PAICE.work PBC](https://paice.foundation/#support).
- Open-source sponsorship supports specifications, tests, and public tooling. Client engagements run through Snap Synapse; sponsor the open work through [GitHub Sponsors](https://github.com/sponsors/snapsynapse).
