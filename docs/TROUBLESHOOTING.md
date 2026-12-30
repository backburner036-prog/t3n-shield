# Troubleshooting — t3n-shield

T3N Shield — PII-redacting delegated agent gateway on Terminal 3 (DoraHacks Build+Scale Agent Micro Grant)

## First checks

- Confirm you are on the default branch (`main`) and have the latest changes.
- Read the README setup section end to end before changing code; most failures are a skipped setup step.
- Never paste secrets, tokens, private keys, or `.env` contents into an issue, log, or chat. Redact them first.

## Stack notes

- Node.js — check `package.json` scripts and the lockfile before reinstalling dependencies.
- Python — use a fresh virtual environment and the Python version named in CI/README.

## Reproduce CI locally

CI in this repository runs:

```bash
python3 tests/smoke.py
```

If a check fails locally and in CI with the same output, fix that first. If it only fails in CI, compare versions (runtime, OS, dependency lockfile) between your machine and the workflow file under `.github/workflows/`.

## Repository layout

- `.github`
- `.gitignore`
- `AGENTS.md`
- `CHANGELOG.md`
- `CODE_OF_CONDUCT.md`
- `CONTRIBUTING.md`
- `FAQ.md`
- `PLAN.md`
- `README.md`
- `SECURITY.md`
- `VERIFIKASI.md`
- `contracts`
- `docs`
- `package-lock.json`
- `package.json`
- `src`
- `tests`
- `traction`
- `tsconfig.json`

## Still stuck?

Open an issue with: what you ran, what you expected, the exact error output (secrets redacted), and your OS/runtime versions. Small, reproducible reports get fixed fastest.

## Documentation

- [README](../README.md)
- [Development](DEVELOPMENT.md)
- [Architecture](ARCHITECTURE.md)
- [FAQ](../FAQ.md)
- [Agent guide](../AGENTS.md)
- [Changelog](../CHANGELOG.md)
