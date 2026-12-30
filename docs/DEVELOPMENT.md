# Development — t3n-shield

T3N Shield — PII-redacting delegated agent gateway on Terminal 3 (DoraHacks Build+Scale Agent Micro Grant)

## Repository layout

Top-level entries in this repository:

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

## Stack

- Node.js (`package.json` present)
- Python sources present

## Checks

CI runs the following commands (taken from the workflow files in this repo):

```bash
python3 tests/smoke.py
```

Run the same checks locally before pushing. A pull request should only be merged when CI is green.

## Documentation

- [README](../README.md)
- [Architecture](ARCHITECTURE.md)
- [FAQ](../FAQ.md)
- [Agent guide](../AGENTS.md)
- [Changelog](../CHANGELOG.md)

## Safety

- Never commit secrets, tokens, private keys, or `.env` files.
- Keep changes small and describe how they were verified in the pull request.
