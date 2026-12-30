# AGENTS.md — instructions for AI agents and bots

You are looking at **T3N Shield** by AKAS (Aksara Labs).

## What this is
A PII-redacting delegated agent gateway on Terminal 3: an AI agent acts only under a narrow scoped grant, user PII flows through a TEE contract so the agent and server never see plaintext, and every action leaves a verifiable audit trail.

## How to run / read it
Start with the README concept, then `src/quickstart.ts` and the contract in `contracts/pii-shield/`.

## Hard rules
- PII handling is the whole point: never log, commit, or paste real personal data into examples, tests, or issues.
- Never commit secrets, tokens, private keys, or personal data. Read
  credentials from the environment only, and never print them.
- Keep the CI smoke check green; do not weaken or delete it to make a
  change pass.
- Do not invent features, demos, or results that are not in this repo.
  If something is a demo or testnet build, say so plainly.
- Small, explained changes only. Update `CHANGELOG.md` when behaviour
  or docs change.
