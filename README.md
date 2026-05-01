# Agent Reputation Mesh

Portable reputation and behavior receipts for agent-to-agent ecosystems.

> Version: 1.0.0 | License: MIT | Status: production-oriented v1 foundation

## Problem

As agents transact and delegate, they need more than API keys: they need auditable identity, behavior history, and scoped trust signals.

## What this project solves

A reputation receipt validator for agent identity, capabilities, successful tasks, disputes, revocations, and trust expiration.

Agent Reputation Mesh ships as a small, dependency-free CLI and library. It validates a domain-specific JSON packet, emits actionable findings, and gives contributors a concrete surface for adding adapters, richer checks, schemas, and integrations.

## Who it is for

Multi-agent platform builders, marketplace operators, protocol designers.

## Quick start

```bash
npm test
npm start -- sample
```

Analyze your own packet:

```bash
agent-reputation-mesh ./packet.json
```

Or pipe JSON:

```bash
cat packet.json | node src/cli.js
```

## Example packet

```json
{
  "agent": {
    "did": "did:example:agent123",
    "operator": "lab.example"
  },
  "reputation": {
    "successfulTasks": 41,
    "disputes": 1,
    "expiresAt": "2026-12-31"
  },
  "capabilities": [
    "research",
    "invoice_review"
  ]
}
```

## Library usage

```js
const { analyze } = require("./src/index.js");

const report = analyze({
  "agent": {
    "did": "did:example:agent123",
    "operator": "lab.example"
  },
  "reputation": {
    "successfulTasks": 41,
    "disputes": 1,
    "expiresAt": "2026-12-31"
  },
  "capabilities": [
    "research",
    "invoice_review"
  ]
});
console.log(report.summary);
```

## v1 behavior

- Validates required fields for the domain packet.
- Scores readiness from 0 to 100.
- Reports missing or weak governance evidence.
- Suggests next actions and contributor extension points.
- Runs fully offline with no API keys and no network access.

## Contribution map

Good first contributions:

- Add DID methods.
- Add signed task receipts.
- Add marketplace APIs.
- Add trust decay algorithms.

Larger contributions:

- Add a JSON Schema and compatibility tests.
- Build import/export adapters for popular AI frameworks.
- Add real-world fixtures from public, non-sensitive examples.
- Improve scoring with transparent, documented heuristics.

## Project principles

- Human agency over blind automation.
- Open standards over vendor lock-in.
- Auditable decisions over hidden magic.
- Privacy and safety as design constraints, not release notes.

## GitHub Pages

The marketing site lives in `site/index.html`. Enable GitHub Pages from the `site` folder or use the included Pages workflow after publishing.

## Security

This project does not process secrets by default. If you build adapters that touch production systems, keep least privilege, explicit consent, and auditable logs in the design.
