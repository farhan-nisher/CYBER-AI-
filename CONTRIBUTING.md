# Contributing to NEXORA Cyber AI

Thanks for helping build better defensive tooling!

## Ground rules

- **Defensive only.** No exploit code, credential harvesting, persistence, evasion or attack automation. Detection content (rules, parsers, analyzers) is welcome.
- **Evidence over opinion.** Detections must be deterministic and attach the evidence that triggered them. AI may explain or summarise, never decide.
- **Untrusted input everywhere.** Uploaded files, logs, emails, URLs and provider responses are hostile. Use `defusedxml`, bound sizes and loops, and never execute or fetch content from uploads.
- **No secrets in commits.** `.env` files, keys, real PCAPs/logs from your organisation and malware samples must never be committed. Test data must be synthetic and clearly labelled `SAMPLE`/`DEMO` (use RFC 5737 documentation IP ranges).
- **Honesty.** Never phrase output as “the system is secure”; absence of findings is not proof of safety.

## Development

```bash
scripts/setup.sh      # venv, npm install, .env with generated secrets, migrations
scripts/dev.sh        # backend :8000 + frontend :3000
scripts/test.sh       # ruff, pytest, eslint, tsc, vitest, next build
```

### Adding a detection rule
1. Python rules: add a function decorated with `@rule("NX-XXX-000", "Name")` in `backend/app/detection/rules.py`; return `Detection` objects with evidence, explanation, recommendations and MITRE IDs. Make thresholds configurable via `DEFAULTS`.
2. Sigma rules: drop a YAML file into `backend/app/detection/sigma_rules/` (see the supported subset in `docs/architecture.md`).
3. Add positive **and** negative tests in `tests/test_detection.py`.

### Adding a log parser
Extend `backend/app/analyzers/log_parsers.py` to produce normalised `Event` objects and add tests in `tests/test_log_parsing.py`.

## Pull requests
- Keep PRs focused; describe the security impact.
- CI must pass (lint, tests, typecheck, build, dependency audit, secret scan).
- By contributing you agree your work is licensed under the MIT License and you follow the [Code of Conduct](CODE_OF_CONDUCT.md).
