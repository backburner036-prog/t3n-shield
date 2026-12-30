# Architecture — t3n-shield

**Docs:** [FAQ](FAQ.md) · [AGENTS.md](AGENTS.md) · [CHANGELOG](CHANGELOG.md)

## Layout

Top-level entries: `.github`, `.gitignore`, `AGENTS.md`, `CHANGELOG.md`, `CODE_OF_CONDUCT.md`, `CONTRIBUTING.md`, `FAQ.md`, `PLAN.md`, `README.md`, `SECURITY.md`, `VERIFIKASI.md`, `contracts`, `package-lock.json`, `package.json`, `src`, `traction`, `tsconfig.json`.

Key files:

- `AGENTS.md`
- `CHANGELOG.md`
- `CODE_OF_CONDUCT.md`
- `CONTRIBUTING.md`
- `FAQ.md`
- `PLAN.md`
- `README.md`
- `SECURITY.md`
- `VERIFIKASI.md`
- `contracts/pii-shield/README.md`
- `contracts/pii-shield/examples/customer.json`
- `contracts/pii-shield/examples/rules.json`
- `package-lock.json`
- `package.json`
- `src/audit.ts`
- `src/dashboard.ts`
- `src/demo-live.ts`
- `src/demo-local.ts`
- `src/deploy.ts`
- `src/gateway.ts`
- `src/quickstart.ts`
- `traction/dashboard.md`
- `tsconfig.json`

## Notes for contributors

- Keep changes small and covered by the existing CI smoke/test workflow.
- Never commit secrets, tokens, or personal data; use environment variables.
- Update `CHANGELOG.md` and the README Docs links when behaviour or layout changes.
- See `AGENTS.md` for agent-specific guardrails and `FAQ.md` for common questions.
