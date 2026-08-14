# Ingestion — Web-First Input Classification and Fetching

## Required User Inputs

Before any review begins, collect:

1. **Target(s)** — At least one. Can be any combination of:
   - Repository URL (GitLab or GitHub)
   - Merge request / pull request URL
   - Document URL (markdown, HTML, plaintext, PDF)
   - CI pipeline or artifact URL
   - Multiple targets trigger **cross-reference mode**

2. **Output path** — Where to write the report. Must be a valid file path ending in `.md`. If the parent directory doesn't exist, create it.

3. **Focus areas** (optional) — Specific aspects to prioritize (e.g., "CI pipeline alignment", "migration completeness", "security posture").

If the user hasn't provided these, ask. Do not guess.

---

## Authentication

Authenticated access to GitHub, GitLab, and other platforms uses tokens loaded from environment variables. Hakai expects a `.env` file in the working directory (or env vars already set in the shell).

### Expected Environment Variables

| Variable | Platform | Purpose |
|----------|----------|---------|
| `GITHUB_TOKEN` | GitHub | Personal access token or fine-grained token for GitHub API access |
| `GITLAB_TOKEN` | GitLab | Personal access token for GitLab API access |
| `GITLAB_URL` | GitLab | Base URL for self-hosted GitLab instances (defaults to `https://gitlab.com`) |

### Auth Protocol

1. **Before fetching any authenticated URL**, check whether the relevant token env var is set
2. If set, use `curl` with the appropriate Authorization header:
   - GitHub: `curl -H "Authorization: Bearer $GITHUB_TOKEN" https://api.github.com/...`
   - GitLab: `curl -H "PRIVATE-TOKEN: $GITLAB_TOKEN" $GITLAB_URL/api/v4/...`
3. If not set and the URL returns 401/403, tell the user which env var to set and stop. Do not retry without auth.
4. Never echo, log, or write tokens to the report or conversation. Tokens are used in curl commands only.

### Loading .env

If a `.env` file exists in the current working directory, source it before making authenticated requests:
```bash
set -a && source .env && set +a
```

### Multi-Platform Reviews

When a review spans both GitHub and GitLab (or multiple GitLab instances), each platform uses its own token independently. A missing token for one platform does not block ingestion of the other — fetch what you can, report what you can't in the ingestion log.

### .env Template

Users should create a `.env` file with the tokens they need:

```bash
# GitHub
GITHUB_TOKEN=ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

# GitLab (gitlab.com or self-hosted)
GITLAB_TOKEN=glpat-xxxxxxxxxxxxxxxxxxxx
GITLAB_URL=https://gitlab.com
```

---

## Input Classification

Parse each user-provided input and classify it:

| Pattern | Type | Ingestion Strategy |
|---------|------|-------------------|
| `gitlab.com/...` or custom GitLab domain | GitLab repo | Fetch repo tree via web, then key files |
| `*/merge_requests/<N>` or `*/-/merge_requests/<N>` | GitLab MR | Fetch MR diff, description, pipeline status |
| `github.com/<owner>/<repo>` | GitHub repo | Fetch repo tree via web, then key files |
| `*/pull/<N>` | GitHub PR | Fetch PR diff, description, review comments |
| `*/pipelines/<N>` or `*/jobs/<N>` | CI pipeline/job | Fetch pipeline config, job logs, artifacts |
| URL ending in `.md`, `.txt`, `.html`, `.pdf` | Document | Fetch and parse content |
| Any other URL | Generic web content | Fetch and extract text |
| Local file path | Local file | Read directly from filesystem |

---

## Ingestion Protocol

For public content, use WebFetch. For authenticated content, use `curl` with the appropriate token from env vars.

### GitLab Repositories

Extract the project path from the URL. URL-encode the path (replace `/` with `%2F`) for API calls.

1. Fetch the repository tree:
   ```bash
   curl -s -H "PRIVATE-TOKEN: $GITLAB_TOKEN" "$GITLAB_URL/api/v4/projects/<encoded-path>/repository/tree?recursive=true&per_page=100"
   ```
2. From the tree, identify and fetch critical files:
   ```bash
   curl -s -H "PRIVATE-TOKEN: $GITLAB_TOKEN" "$GITLAB_URL/api/v4/projects/<encoded-path>/repository/files/<encoded-file-path>/raw?ref=main"
   ```
3. Priority files: `.gitlab-ci.yml`, include references, `README.md`, process docs, specs, tests, migrations
4. Build an internal map: file → purpose → content summary

### GitLab Merge Requests

Extract the project path and MR IID from the URL.

1. Fetch MR metadata:
   ```bash
   curl -s -H "PRIVATE-TOKEN: $GITLAB_TOKEN" "$GITLAB_URL/api/v4/projects/<encoded-path>/merge_requests/<iid>"
   ```
2. Fetch MR changes (diff):
   ```bash
   curl -s -H "PRIVATE-TOKEN: $GITLAB_TOKEN" "$GITLAB_URL/api/v4/projects/<encoded-path>/merge_requests/<iid>/changes"
   ```
3. Fetch MR notes/discussion:
   ```bash
   curl -s -H "PRIVATE-TOKEN: $GITLAB_TOKEN" "$GITLAB_URL/api/v4/projects/<encoded-path>/merge_requests/<iid>/notes"
   ```
4. Fetch full file content for changed files when diff context is insufficient

### GitLab CI Pipelines and Artifacts

1. Fetch pipeline jobs:
   ```bash
   curl -s -H "PRIVATE-TOKEN: $GITLAB_TOKEN" "$GITLAB_URL/api/v4/projects/<encoded-path>/pipelines/<pipeline-id>/jobs"
   ```
2. Fetch job logs:
   ```bash
   curl -s -H "PRIVATE-TOKEN: $GITLAB_TOKEN" "$GITLAB_URL/api/v4/projects/<encoded-path>/jobs/<job-id>/trace"
   ```
3. Download job artifacts:
   ```bash
   curl -s -H "PRIVATE-TOKEN: $GITLAB_TOKEN" "$GITLAB_URL/api/v4/projects/<encoded-path>/jobs/<job-id>/artifacts" -o /tmp/artifacts.zip && unzip -o /tmp/artifacts.zip -d /tmp/artifacts/
   ```
4. Compare artifact content against expectations from specs/docs

### GitHub Repositories

Extract owner and repo from the URL.

1. Fetch the repository tree:
   ```bash
   curl -s -H "Authorization: Bearer $GITHUB_TOKEN" "https://api.github.com/repos/<owner>/<repo>/git/trees/main?recursive=1"
   ```
2. Fetch individual file content:
   ```bash
   curl -s -H "Authorization: Bearer $GITHUB_TOKEN" -H "Accept: application/vnd.github.raw+json" "https://api.github.com/repos/<owner>/<repo>/contents/<path>"
   ```
3. Same priority files and map-building as GitLab

### GitHub Pull Requests

Extract owner, repo, and PR number from the URL.

1. Fetch PR metadata:
   ```bash
   curl -s -H "Authorization: Bearer $GITHUB_TOKEN" "https://api.github.com/repos/<owner>/<repo>/pulls/<number>"
   ```
2. Fetch PR diff:
   ```bash
   curl -s -H "Authorization: Bearer $GITHUB_TOKEN" -H "Accept: application/vnd.github.diff" "https://api.github.com/repos/<owner>/<repo>/pulls/<number>"
   ```
3. Fetch PR review comments:
   ```bash
   curl -s -H "Authorization: Bearer $GITHUB_TOKEN" "https://api.github.com/repos/<owner>/<repo>/pulls/<number>/comments"
   ```

### Documents (unauthenticated)

1. Fetch the URL via WebFetch
2. For HTML: extract main content, strip navigation/chrome
3. For markdown: use as-is
4. For PDF: extract text content
5. For CI artifacts: identify artifact type and extract relevant content

---

## Cross-Reference Mode

Activated when the user provides multiple targets that should align with each other. Common cross-reference scenarios:

### Process Document ↔ Repository
- Map each process requirement to its implementation in the repo
- Flag requirements with no implementation (MISSING)
- Flag implementations with no corresponding requirement (ORPHANED)
- Flag implementations that diverge from the requirement (DIVERGENT)

### Migration Document ↔ Test Specs
- Map each migration step to its test coverage
- Flag migration steps with no test (UNTESTED)
- Flag tests that don't trace to a migration step (ORPHANED)
- Flag tests that exist but verify the wrong property (PHANTOM)

### Test Specs ↔ CI Artifacts
- Map each test spec to its artifact output
- Flag specs that produced no artifact (UNEXECUTED)
- Flag artifacts that don't correspond to a spec (UNEXPECTED)
- Flag artifacts that show different results than the spec expects (DIVERGENT)

### Three-Way: Migration Doc ↔ Test Specs ↔ CI Artifacts
- Full traceability chain: requirement → test → result
- Every break in the chain is a finding

---

## Selective Fetching for Large Targets

When a repository is large, do not attempt to fetch everything. Prioritize:

1. **CI/CD configuration** — `.gitlab-ci.yml`, `.github/workflows/`, `Jenkinsfile`, pipeline includes
2. **Process/spec documents** — anything in `docs/`, `specs/`, `process/`, or referenced in README
3. **Test files** — anything in `tests/`, `test/`, `__tests__/`, `e2e/`, `spec/`
4. **Configuration files** — `*.config.*`, `*.yaml`, `*.yml`, `*.json` at root level
5. **Entry points** — `main.*`, `index.*`, `app.*`, `server.*`
6. **Migration files** — anything in `migrations/`, `db/`, or with `migration` in the name

Fetch the tree/directory listing first. Then fetch files by priority. Stop when you have enough context to run the three passes. If you need more, fetch more. Do not pre-fetch everything.

---

## Error Handling During Ingestion

- **404**: Report to the user immediately, do not substitute or guess
- **401/403 with token set**: Token may lack required scopes. Report the exact API error and which scopes are needed
- **401/403 without token**: Tell the user which env var to set (`GITHUB_TOKEN` or `GITLAB_TOKEN`) and stop ingestion for that target. Continue with other targets if available.
- **Rate limited (429)**: Wait and retry once. If still limited, report to user with remaining quota info
- **Content too large**: Fetch selectively, document what was skipped in the ingestion log
- **Unrecognized format**: Fetch raw text, note the limitation
- **Token security**: Never echo, print, or write any token value to the report, conversation, or any file. If a curl command fails, show the command structure with the token replaced by `$VARIABLE_NAME`
- Never fabricate content. If you can't access something, say so and log it.
