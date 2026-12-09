# Repository template — development record

## M0 — Evidence and common core (2026-12-09)

Status: completed for a bounded document/configuration audit. This is a condensed record of the M0 report, not a runtime audit. Six repositories were inspected on the pinned main revisions below, including complete recursive file inventories and selected policy, decision, tooling and CI files.

| Repository | Pinned evidence | Observation |
|---|---|---|
| sealing-r2q | [AGENTS.md](https://github.com/urlmic/sealing-r2q/blob/e83819938ca7bdab54cbaaa6589d876113f073ee/AGENTS.md), [DECISIONS.md](https://github.com/urlmic/sealing-r2q/blob/e83819938ca7bdab54cbaaa6589d876113f073ee/DECISIONS.md), [mise.toml](https://github.com/urlmic/sealing-r2q/blob/e83819938ca7bdab54cbaaa6589d876113f073ee/mise.toml) | Domain invariants, evidence, synthetic cases; adopted vs provisional decisions; uv tests and spikes. |
| seal-datasheet | [DECISIONS.md](https://github.com/urlmic/seal-datasheet/blob/0087127a3b518a2b006acb244c4384749589f56e/DECISIONS.md), [package.json](https://github.com/urlmic/seal-datasheet/blob/0087127a3b518a2b006acb244c4384749589f56e/package.json), [CI](https://github.com/urlmic/seal-datasheet/blob/0087127a3b518a2b006acb244c4384749589f56e/.github/workflows/m0.yml) | Separate typecheck, unit test, build and E2E; frozen install and browser evidence; no root AGENTS. |
| ea-visual-system | [AGENTS.md](https://github.com/urlmic/ea-visual-system/blob/aeeca9130fe61eb8cb0b73fe13caee5755209d25/AGENTS.md), [mise.toml](https://github.com/urlmic/ea-visual-system/blob/aeeca9130fe61eb8cb0b73fe13caee5755209d25/mise.toml) | Canonical geometry, generated output ownership, visual checks; check currently means unittest. |
| agent-skills-portfolio | [DECISIONS.md](https://github.com/urlmic/agent-skills-portfolio/blob/e5bdaa04e2ea35dd97f18fc0b1bb342077c640ae/DECISIONS.md), [Makefile](https://github.com/urlmic/agent-skills-portfolio/blob/e5bdaa04e2ea35dd97f18fc0b1bb342077c640ae/Makefile), [CI](https://github.com/urlmic/agent-skills-portfolio/blob/e5bdaa04e2ea35dd97f18fc0b1bb342077c640ae/.github/workflows/validate.yml) | Static contracts vs observed evaluations; overlapping check/test/package targets; no root AGENTS. |
| dotfiles | [AGENTS.md](https://github.com/urlmic/dotfiles/blob/3edd6c3536b21dc83057a5ae213e3526ad0c5a50/AGENTS.md), [ADR index](https://github.com/urlmic/dotfiles/blob/3edd6c3536b21dc83057a5ae213e3526ad0c5a50/docs/adr/README.md), [ADR 0008](https://github.com/urlmic/dotfiles/blob/3edd6c3536b21dc83057a5ae213e3526ad0c5a50/docs/adr/0008-shared-agent-instructions.md), [global engineering](https://github.com/urlmic/dotfiles/blob/3edd6c3536b21dc83057a5ae213e3526ad0c5a50/config/ai/engineering.md) | Individual ADRs; bootstrap and secret invariants; accepted separation of global and project rules. |
| knowledge-wiki | [AGENTS.md](https://github.com/urlmic/knowledge-wiki/blob/885c9237668cfb64cdba12488a375a97f94a7139/AGENTS.md), [decision template](https://github.com/urlmic/knowledge-wiki/blob/885c9237668cfb64cdba12488a375a97f94a7139/templates/decision.md) | Authority, sources, provenance and language; no classic build pipeline. |

Counts at conventional paths: README 6/6; AGENTS 4/6; DECISIONS 3/6; mise 3/6; CI workflows 3/6; ROADMAP 2/6; individual ADRs 1/6; CONTRIBUTING, GLOSSARY, CONTEXT, editorconfig and PR template each 0/6. Absence of the path does not prove absence of the practice.

### Design conclusions

Standardize information ownership and command semantics, not technology or project layout. Global principles remain in dotfiles; workflow prompts remain in agent-skills-portfolio. Project-local facts and constraints remain local. README, AGENTS, CONTRIBUTING and PR template have distinct responsibilities; the latter two are proposed conventions, not existing universal practices. Glossary, ADRs, architecture and roadmap are on demand. A provisional hypothesis is not an accepted decision or stable definition. Prefer individual ADRs, preserving existing decision status and provenance during any migration.

Native checks are authoritative; optional task facade has setup/check/test/build/ci semantics. Do not silently rename existing tasks, force mise on bootstrap or wiki projects, hide required artifacts, or report dummy green checks. Python ownership remains uv for project Python/env and mise for global uv; the EA visual system's current configuration differs and is not changed here.

No branch protection audit, runtime tests, live agent evaluation or exhaustive policy audit was performed. No existing project was changed.

## M1 — Minimal starter (2026-12-09)

Implemented on [main at de7680e](https://github.com/urlmic/repository-template/tree/de7680e7b3bae3624df5918f0344ba765fdc449b): six files (README, AGENTS, CONTRIBUTING, PR template, editorconfig, gitignore). No mandatory toolchain, empty knowledge files, license assumption, CI or fake checks. README explains adoption and optional document semantics; initial files clearly identify customization points. Development history is on this branch, not in the default scaffold.

Acceptance criteria: minimal core present, actual internal references resolve, no fake checks or duplicate global rules, optional documents absent until needed, existing projects not overwritten. Static review only; real adoption remains M2. GitHub template flag was disabled when inspected; repository admin must enable it in Settings > General > Template repository. No settings mutation capability available in the connected tool.

## M2 — Pilot adoption (planned)

Proposed pilots: seal-datasheet (software with existing pnpm checks and no root AGENTS) and knowledge-wiki (non-build with strong existing AGENTS). Work through independent PRs: identify existing authority, selectively map common core, retain local semantics, document actual checks, avoid mandatory empty files, no unrelated migrations. Verify paths and commands that apply, and assess whether review/commit/pr can discover sufficient project rules without extra prompts. Record practical friction and any unsupported assumptions. No actual adoption or live agent trial has occurred.

## M3 — Evidence-based consolidation (planned)

Review observed pilot problems. Change only conventions with demonstrated benefit; keep technology-specific rules local. No automatic synchronization or new generator unless repeated maintenance costs justify it. Stop when both pilots can use the core with no material duplication or irrelevant requirements.
