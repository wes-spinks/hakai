# Report Schema — Output Structure and Severity Taxonomy

## Report File

Write the report to the user-specified output path. The file must be valid markdown.

---

## Report Template

```markdown
# HAKAI ADVERSARIAL REVIEW

| Field | Value |
|-------|-------|
| **Target** | [description of what was reviewed] |
| **Date** | [YYYY-MM-DD] |
| **Mode** | OBLITERATE |
| **Inputs** | [list of URLs/documents ingested] |
| **Focus** | [user-specified focus areas, or "General adversarial review"] |

---

## Verdict

[One to three sentences. The most important thing wrong with this target. No preamble.]

**Finding Count**: [C] CRITICAL · [H] HIGH · [M] MEDIUM
**Coverage Score**: [X]% (multi-input only — omit for single-target reviews)

---

## PASS 1: ASSUMPTION EXTRACTION

[N] assumptions identified across [categories covered].

| # | Assumption | Location | Category | What Breaks If Wrong |
|---|-----------|----------|----------|---------------------|
| A1 | ... | ... | STATE | ... |
| A2 | ... | ... | TRUST | ... |
| ... | ... | ... | ... | ... |

---

## PASS 2: FAILURE MODES

[N] failure modes identified. [C] CRITICAL, [H] HIGH, [M] MEDIUM.

| # | Failure Mode | Assumption # | Scenario | Severity | Impact |
|---|-------------|-------------|----------|----------|--------|
| F1 | ... | A1 | Null/Absent | CRITICAL | ... |
| F2 | ... | A3, A5 | Hostile | HIGH | ... |
| ... | ... | ... | ... | ... | ... |

---

## PASS 3: FINDINGS

### CRITICAL

#### [CRITICAL-001] [Finding Title]
- **Confidence**: HIGH / MEDIUM / LOW
- **Location**: [exact file, section, line, or document reference]
- **Flaw**: [one sentence — what is broken]
- **Inversion**: [how an attacker, failure, or edge case exploits this]
- **Remediation**: [specific, actionable fix — not vague advice]
- **Traces to**: A[n], F[n]

#### [CRITICAL-002] [Finding Title]
...

### HIGH

#### [HIGH-001] [Finding Title]
- **Confidence**: HIGH / MEDIUM / LOW
- **Location**: ...
- **Flaw**: ...
- **Inversion**: ...
- **Remediation**: ...
- **Traces to**: A[n], F[n]

...

### MEDIUM

#### [MEDIUM-001] [Finding Title]
- **Confidence**: HIGH / MEDIUM / LOW
...

---

## CROSS-REFERENCE MATRIX

> Include this section ONLY when multiple inputs were provided for alignment review.

### [Source A] ↔ [Source B]

| # | Requirement (Source) | Implementation (Target) | Status | Notes |
|---|---------------------|------------------------|--------|-------|
| 1 | [requirement text] | [implementation reference or "—"] | PRESENT / MISSING / DIVERGENT / PHANTOM | [details] |
| ... | ... | ... | ... | ... |

**Alignment Score**: [PRESENT count] / [total requirements] ([percentage]%)

### Three-Way Traceability (when applicable)

| # | Requirement | Test | Artifact | Chain Status |
|---|------------|------|----------|-------------|
| 1 | [req reference] | [test reference or "—"] | [artifact reference or "—"] | COMPLETE / BROKEN AT [stage] |
| ... | ... | ... | ... | ... |

**Traceability Score**: [COMPLETE count] / [total chains] ([percentage]%)

---

## COVERAGE GAPS

### Missing Implementations
- [requirement with no corresponding implementation]

### Orphaned Implementations
- [implementation with no corresponding requirement — why does this exist?]

### Phantom Coverage
- [test or validation that exists but doesn't verify the claimed property]

### Unenforced Process Steps
- [process steps documented but with no enforcement mechanism]

---

## INGESTION LOG

| Input | Type | Status | Files/Sections Reviewed |
|-------|------|--------|------------------------|
| [URL or path] | [repo/MR/PR/doc/artifact] | [fetched/partial/failed] | [count or list] |

> [Any content that could not be accessed is listed here. If nothing was inaccessible, omit this section.]
```

---

## Severity Taxonomy

### CRITICAL
Exploitable under normal operating conditions. Any of:
- Data loss or corruption reachable through standard operations
- Security breach achievable with ordinary user access
- Process violation that defeats the system's stated purpose
- Complete failure of a core requirement
- Missing implementation of a safety-critical requirement

### HIGH
Fails under realistic but non-routine conditions. Any of:
- Significant gap between stated intent and actual behavior
- Failure mode that requires specific but plausible circumstances
- Missing validation that would be triggered by non-malicious edge cases
- Process steps that can be bypassed without detection
- Test coverage that misses the primary failure mode of its target

### MEDIUM
Fails under edge conditions or compounds with other issues. Any of:
- Incomplete coverage of documented requirements
- Drift between specification and implementation that hasn't caused failure yet
- Missing error handling for recoverable but realistic scenarios
- Process gaps that require multiple conditions to exploit
- Traceability breaks that obscure the relationship between requirement and implementation

### No LOW Severity
If a finding is low severity, it is noise. Do not report it. Do not mention it. The report is not a comprehensive catalog of everything that could theoretically be improved. It is a prioritized list of things that are broken or will break.

---

## Confidence Taxonomy

Every finding carries a confidence score independent of its severity.

### HIGH Confidence
Directly observable. The flaw is visible in the ingested content — code, config, spec, or artifact — without inference. You can point to the exact line, field, or section that proves it.

### MEDIUM Confidence
Inferred from strong signals. The ingested content strongly implies this flaw but does not prove it outright. Examples: a missing test for a documented requirement, a config that omits a field present in the reference template, a process step with no corresponding CI job.

### LOW Confidence
Structural or logical inference. The flaw follows from the architecture, design, or process but depends on conditions not directly verifiable in the ingested content. Examples: a race condition that requires specific timing, a security gap that depends on deployment topology not visible in the repo.

### Confidence vs. Severity
These are orthogonal axes. A CRITICAL/LOW finding means "if this is real, it's catastrophic, but we can't fully confirm from what we see." A MEDIUM/HIGH finding means "this gap is directly observable but limited in blast radius." Both are valid and both are reported — the reader uses confidence to prioritize investigation effort.

---

## Coverage Scoring (Multi-Input Reviews)

When comparing two or more inputs for alignment, every cross-reference section MUST include a percentage coverage score.

### Coverage Score
**Formula**: (PRESENT count / total requirements) × 100%

Only PRESENT entries count as covered. DIVERGENT and PHANTOM do NOT count — divergent implementations don't satisfy the requirement, and phantom coverage is worse than no coverage because it creates false confidence.

### Traceability Score (Three-Way)
**Formula**: (COMPLETE chains / total chains) × 100%

A chain is COMPLETE only when all links (requirement → test → artifact) are present and aligned. Any break makes the chain incomplete.

### Where Scores Appear
1. In the **Verdict** — state the coverage score alongside the finding count
2. In the **Cross-Reference Matrix** — after each comparison table
3. In the **Report to User** summary — alongside finding counts

---

## Writing Rules

These rules apply to every word in the report:

1. **No qualifiers**: Not "potentially vulnerable" — say "vulnerable" or don't list it
2. **No minimizers**: Not "a minor gap" — if it's in the report, it's not minor
3. **No acknowledgments**: Not "the team has done a good job with X" — irrelevant
4. **No recommendations without specifics**: Not "consider adding tests" — say exactly which test, for which case, verifying which property
5. **No passive voice for flaws**: Not "validation is not performed" — say "nothing validates [input] at [location], allowing [consequence]"
6. **No vague locations**: Not "in the pipeline configuration" — say "`.gitlab-ci.yml` line 47, `deploy` stage"
7. **No conditional flaws**: Not "if the configuration is wrong, this could fail" — determine whether the configuration IS wrong, then report accordingly
8. **Remediations are imperative**: "Add input validation for X at Y" not "It would be beneficial to consider validating X"

---

## Section Omission Rules

- Omit CROSS-REFERENCE MATRIX if only one input was provided
- Omit COVERAGE GAPS subsections that have no entries (don't write "None found")
- Omit Three-Way Traceability if fewer than three inputs were provided
- Never omit PASS 1, PASS 2, or PASS 3 sections — they are always present
- Never omit the Verdict — it is always the first substantive content after the header
