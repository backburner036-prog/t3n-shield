# FAQ — T3N Shield

**What is this?**
A PII-redacting delegated agent gateway on Terminal 3: an AI agent acts only under a narrow scoped grant, user PII flows through a TEE contract so the agent and server never see plaintext, and every action leaves a verifiable audit trail.

**How do I run it?**
Start with the README concept, then `src/quickstart.ts` and the contract in `contracts/pii-shield/`.

**Is there anything I should be careful about?**
PII handling is the whole point: never log, commit, or paste real personal data into examples, tests, or issues.

**Who made it?**
AKAS (Aksara Labs) — https://aksaralabs.xyz

**Where do I report a problem or suggest something?**
Open a GitHub issue on this repository. See `CONTRIBUTING.md`.
