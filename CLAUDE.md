# Hakai

Hakai (Hardened Adversarial Kritik Agent Interrogator) is a standalone adversarial review plugin. No external dependencies.

## Running Locally

```bash
cd hakai
claude --plugin-dir .
```

## Usage

Invoke with `@hakai` followed by target URLs and an output path:

```
@hakai review https://gitlab.com/org/repo and compare against https://example.com/process-doc.md — write report to ./reports/review.md
```

The agent requires:
1. At least one target (URL or file path)
2. An output path for the report

## Structure

- `agents/hakai.md` — Main adversarial review agent
- `skills/inversion-engine/` — Three-pass methodology and inversion thinking framework
- `skills/ingestion/` — Web-first input classification and fetching
- `skills/report-schema/` — Report structure, severity taxonomy, output rules
