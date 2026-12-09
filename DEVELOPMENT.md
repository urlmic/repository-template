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

## M2 — Pilot adoption (2026-12-09)

Status: both pilot changes implemented on separate branches and submitted as open PRs; static acceptance checks passed. Adoption on main and live use remain unverified.

- [seal-datasheet PR #1](https://github.com/urlmic/seal-datasheet/pull/1), source `e89c37b1f6d792bf5cff3fb80765b173f924b235`, base `0087127a3b518a2b006acb244c4384749589f56e`: added project-specific AGENTS, CONTRIBUTING and PR template; linked from README. Existing DECISIONS, ROADMAP, source code, lockfile, pnpm scripts and CI unchanged. CONTRIBUTING exposes native pnpm check, test, build and test:e2e rather than adding mise wrappers. The actual workflow runs on main pushes and manual dispatch, not automatically on PRs. Existing decision log includes different statuses and partial supersession; forced ADR migration would add risk without solving a demonstrated problem.
- [knowledge-wiki PR #6](https://github.com/urlmic/knowledge-wiki/pull/6), source `466fc71f3bab484519fda15043ff6e3ea672e69e`, base `885c9237668cfb64cdba12488a375a97f94a7139`: added German CONTRIBUTING and PR template and linked from README and AGENTS. Original AGENTS content is unchanged apart from the new pointer. Existing concepts, decisions and source directories retain their authority; no redundant glossary or ADR directory, no build or runtime requirements.

### Observed static acceptance

- Both compare results contain only the four intended Markdown paths. No application, test, CI, toolchain or wiki content changes.
- Checked all 25 relative Markdown link occurrences in README, AGENTS and CONTRIBUTING for each pilot against its proposed Git tree: all 50 target paths exist. This is path validation, not anchor or semantic validation.
- Confirmed the four documented pnpm script definitions against package.json. Commands were not executed; no current application test result claimed for this documentation change.
- Confirmed exact preservation of the old wiki AGENTS body after subtracting the new CONTRIBUTING pointer.
- Manual discoverability walkthrough: review can follow local constraints and actual evidence sources; commit can find scope and applicable checks; PR can find local template, verification and integration expectations. This is author inspection, not an observed prompt or agent run.

### Friction and candidate improvements for M3

1. Standardize responsibility rather than exact names. Wiki already has concept and decision directories; datasheet has a decision log with meaningful status history. Retain these rather than create parallel authorities. Individual ADRs remain the preferred default for new projects.
2. Native commands are sufficient. A generic task facade is optional and should not be introduced solely for naming consistency.
3. Distinguish the applicable change checks from full application checks and actual CI triggers; the word CI does not establish a PR gate.
4. README and AGENTS should link to CONTRIBUTING; a short project-specific AGENTS is useful even without global instructions. Existing rules need not be relocated wholesale.
5. The template's editor and ignore defaults are initial-project conveniences, not retroactive mandatory changes. Neither was imposed in these pilots.
6. Existing project documentation language is part of local convention. Localize the core where appropriate rather than force English on the German wiki.

Remaining M2 evidence: merge/review decisions by the owner; observe actual review/commit/pr use against the adopted files with revision-specific traces. Do not equate static compatibility with proven improvement. No branch protection audit or live Pi evaluation performed. Main branches and template scaffold remain unchanged by this pilot. No additional framework, generator or automatic sync needed on the available evidence.

## M3 — Evidence-based consolidation (planned)

Review observed pilot problems. Change only conventions with demonstrated benefit; keep technology-specific rules local. No automatic synchronization or new generator unless repeated maintenance costs justify it. Stop when both pilots can use the core with no material duplication or irrelevant requirements.
