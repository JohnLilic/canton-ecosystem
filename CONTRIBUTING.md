# Contributing to Canton Ecosystem

## Adding a Tool

1. Fork this repository
2. Add your project to `ecosystem.json` following the schema below
3. Submit a pull request

## JSON Schema

Each entry in the `projects` array:

```json
{
  "name": "Your Tool Name",
  "description": "One-line description of what it does",
  "category": "DeFi",
  "url": "https://yourtool.com",
  "github": "https://github.com/org/repo",
  "status": "live",
  "openSource": true,
  "cantonFoundry": false,
  "stack": ["typescript", "daml"],
  "relatedTo": ["Other Tool Name"],
  "installCommand": null,
  "mcpConfig": null,
  "addedDate": "2026-02-16"
}
```

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| name | string | yes | Project name |
| description | string | yes | One-line description |
| category | string | yes | One of: DeFi, Wallets, DevTools, Analytics, Bridges, AI, Tokenization, NaaS, Infrastructure, Lending, DEX, Payments, Identity |
| url | string | yes | Project website |
| github | string | no | GitHub repo URL |
| status | string | yes | `live`, `beta`, or `coming-soon` |
| openSource | boolean | yes | Whether the project is open source |
| cantonFoundry | boolean | yes | Whether this is a Canton Foundry project (set to `false`) |
| stack | string[] | yes | Tech stack tags: `typescript`, `java`, `python`, `daml`, `grpc`, `json-api`, `canton-2x`, `canton-3x` |
| relatedTo | string[] | no | Names of related tools in the ecosystem |
| installCommand | string | no | CLI install command (e.g., `npx create-canton-app myapp`) |
| mcpConfig | string | no | MCP server config JSON snippet |
| addedDate | string | yes | Date added in `YYYY-MM-DD` format |

### Category Values

- **DeFi** — Decentralized finance protocols
- **Wallets** — Self-custody and wallet solutions
- **DevTools** — Developer tools, SDKs, and frameworks
- **Analytics** — Block explorers and data analytics
- **Bridges** — Cross-chain bridges and interoperability
- **AI** — AI-powered tools and agents
- **Tokenization** — Asset tokenization platforms
- **NaaS** — Node-as-a-Service providers
- **Infrastructure** — Core infrastructure and validators
- **Lending** — Lending and borrowing protocols
- **DEX** — Decentralized exchanges
- **Payments** — Payment and billing solutions
- **Identity** — Identity and verification

## Guidelines

- One entry per pull request
- Verify all URLs are valid
- Keep descriptions under 80 characters
- Set `cantonFoundry` to `false` unless you are Canton Foundry
