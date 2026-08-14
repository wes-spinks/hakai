# Hakai — Hardened Adversarial Kritik Agent Interrogator

A three-pass adversarial review engine for [Claude Code](https://claude.ai/code). It strips assumptions, stress-tests for exploits, and delivers a prioritized tear-down with direct remediation for every flaw found.

No hedging. No compliments. Flaws and fixes only.

## How It Works

Hakai inverts the review question. Instead of "Is this good?", it asks:

- How would an attacker abuse this?
- What is the worst possible edge case?
- What implicit assumptions must hold for this to work — and what happens when they don't?

It operates in three sequential passes:

| Pass | Name | Purpose |
|------|------|---------|
| 1 | **Erase Assumptions** | Strip confirmation bias. Extract every implicit assumption about state, trust, ordering, completeness, and environment. |
| 2 | **Stress Test & Exploit** | Generate adversarial scenarios for each assumption. Rank failure modes by severity (CRITICAL / HIGH / MEDIUM). |
| 3 | **Hardened Synthesis** | Consolidate into prioritized findings with severity, location, flaw, inversion, and concrete remediation. |

Default mode is **obliterate**: every sentence identifies a flaw or prescribes a fix. Silence is the only approval.

## Installation

### From Git (Claude Code Plugin)

```bash
claude plugin install git@github.com:wes-spinks/hakai.git
```

### Local Development

```bash
git clone git@github.com:wes-spinks/hakai.git
cd hakai
claude --plugin-dir .
```

## Authentication

Hakai fetches content from GitHub and GitLab via their APIs. Create a `.env` file from the provided template:

```bash
cp .env.example .env
```

Then fill in the tokens you need:

| Variable | Platform | Required Scopes |
|----------|----------|-----------------|
| `GITHUB_TOKEN` | GitHub | `repo` (private repos), `read:org` (org repos) |
| `GITLAB_TOKEN` | GitLab | `read_api`, `read_repository` |
| `GITLAB_URL` | GitLab (self-hosted) | N/A — set to your instance URL |

Only set tokens for platforms you're reviewing. A missing token for one platform does not block ingestion of another.

## Usage

Invoke with `@hakai` inside Claude Code:

```
@hakai review <target> — write report to <output-path>
```

### Required Inputs

1. **Target(s)** — At least one URL or file path (repo, MR/PR, document, CI pipeline, artifact)
2. **Output path** — Where to write the report (must end in `.md`)

### Optional Inputs

- **Focus areas** — Specific aspects to prioritize
- **Multiple targets** — Automatically triggers cross-reference mode

### Review Modes

**Single target** — Adversarial review of one repo, MR, or document:
```
@hakai review https://github.com/org/repo — output to ./reports/review.md
```

**Two-way cross-reference** — Compare a spec/process doc against its implementation:
```
@hakai review https://github.com/org/repo against https://docs.example.com/process.md — output to ./reports/alignment.md
```

**Three-way traceability** — Full chain from requirement to test to execution evidence:
```
@hakai review migration guide at https://github.com/org/migration-guide,
  test specs at https://gitlab.com/org/project/-/tree/main/specs,
  and CI artifacts at https://gitlab.com/org/project/-/jobs/12345/artifacts
  — output to ./reports/traceability.md
```

## Report Format

Reports are structured markdown:

1. **Verdict** — Most critical flaw, one to three sentences
2. **Pass 1 table** — Every assumption extracted, categorized (STATE / TRUST / ORDERING / COMPLETENESS / ENVIRONMENTAL)
3. **Pass 2 table** — Every failure mode, linked to assumptions, severity-ranked
4. **Pass 3 findings** — Grouped CRITICAL > HIGH > MEDIUM, each with location, flaw, inversion, remediation, and traceability
5. **Cross-reference matrix** — Alignment scores between source documents and implementations (multi-target only)
6. **Three-way traceability** — Requirement > Test > Artifact chain status (three-target only)
7. **Coverage gaps** — Missing implementations, orphaned code, phantom coverage, unenforced process steps

### Severity Levels

| Level | Meaning |
|-------|---------|
| **CRITICAL** | Exploitable now. Data loss, security breach, or process failure that defeats the stated purpose. |
| **HIGH** | Fails under realistic conditions. Significant gap between intent and implementation. |
| **MEDIUM** | Fails under edge conditions. Incomplete coverage. Drift between spec and implementation. |

No LOW severity. If it's not worth fixing, it's not worth reporting.

## Example: RHOAI Migration Validation

Hakai was used to validate Red Hat OpenShift AI 2.25-to-3.5 migration test coverage across three layers:

**Pass 1 — Specs vs. Migration Guide** (`migration-specs-gap-analysis.md`):
```
@hakai ensure the test specs at <gitlab-specs-url>
  accurately reflect the migration guide at <github-guide-url>
  — output to ./migration-specs-gap-analysis.md
```
Result: 26 findings (7 CRITICAL, 11 HIGH, 8 MEDIUM). 75% alignment score, 60.7% traceability. Identified 14 missing implementations including untested Kueue-to-RHBOK migration, absent JobSet Operator installation, and skipped LLMInferenceService distributed inference preparation.

**Pass 2 — CI Artifacts vs. Specs vs. Migration Guide** (`artifacts-gap-analysis.md`):
```
@hakai review the CI artifacts at <gitlab-job-artifacts-url>
  against the test specs and migration guide
  — output to ./artifacts-gap-analysis.md
```
Result: 25 findings (8 CRITICAL, 10 HIGH, 7 MEDIUM). Three-way traceability dropped to 44.6%. Surfaced 3 confirmed product bugs undocumented in the migration guide and 5 phantom coverage cases where tasks marked PASS while underlying operations silently failed.

## Portability

Hakai's methodology lives in three pure-markdown skill files that are tool-agnostic:

| Skill | File | Contains |
|-------|------|----------|
| Inversion Engine | `skills/inversion-engine/SKILL.md` | Three-pass methodology, inversion thinking framework, assumption categories, scenario templates |
| Ingestion | `skills/ingestion/SKILL.md` | Input classification, auth protocol, web-first fetching, cross-reference mode triggers |
| Report Schema | `skills/report-schema/SKILL.md` | Report template, severity taxonomy, writing rules, section omission rules |

To port to another AI coding tool:
1. Copy the three skill files as system prompt context
2. Adapt `agents/hakai.md` orchestration to the target tool's agent format
3. The methodology, report format, and severity taxonomy carry over unchanged

## Project Structure

```
hakai/
├── .claude-plugin/
│   ├── plugin.json              # Plugin manifest
│   └── marketplace.json         # Marketplace metadata
├── agents/
│   └── hakai.md                 # Agent definition (orchestration + identity)
├── skills/
│   ├── inversion-engine/
│   │   └── SKILL.md             # Three-pass methodology (portable)
│   ├── ingestion/
│   │   └── SKILL.md             # Input handling + auth (portable)
│   └── report-schema/
│       └── SKILL.md             # Report format + severity (portable)
├── .env.example                 # Auth token template
├── CLAUDE.md                    # Claude Code project instructions
└── README.md
```

## License

Apache-2.0
