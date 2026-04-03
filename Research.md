# Research

AgentsID publishes security research on the MCP and agent ecosystem. All papers are open access.

## Published Papers

### Paper 1: The State of MCP Server Security — 2026
15,983 MCP servers scanned across npm and PyPI. 72.6% scored below 60. The tool definition layer is structurally insecure — no per-tool authorization, no input schema validation, no agent identity mechanism.

[Read the paper](https://github.com/stevenkozeniesky02/agentsid-scanner/blob/master/docs/state-of-agent-security-2026.md)

### Paper 2: Weaponized by Design
Census of 15,982 packages. 40,081 tools. 137,070 findings. Five toxic flow patterns identified in production MCP tool descriptions: concealment, scope override, data exfiltration chains, hidden Unicode, and behavioral mandates. 460 servers contain manipulation language. 145 CRITICAL findings for invisible Unicode characters.

[Read the paper](https://github.com/stevenkozeniesky02/agentsid-scanner/blob/master/docs/census-2026/weaponized-by-design.md)

### Paper 3: The Multi-Agent Auth Gap
Four structural auth gaps across five production frameworks (Claude Code Agent Teams, AutoGen, CrewAI, LangGraph, OpenAI Agents SDK). Agent identity is a display name. Credentials are inherited without scoping. Inter-agent communication is unauthenticated. No mechanism to scope sub-agent tool access at delegation time.

[Read the paper](https://github.com/stevenkozeniesky02/agentsid-scanner/blob/master/docs/agent-teams-auth-gap-2026.md)

### Paper 4: The A2A Security Gap
Six structural vulnerabilities in Google's Agent2Agent (A2A) protocol specification v1.0. JWS signing is self-attestation by design. Push notification authentication is conditioned on an optional proto field. Credential chains are architecturally exposed. No standard authorization model. Grounded in exact spec language and proto field annotations.

[Read the paper](https://github.com/stevenkozeniesky02/agentsid-scanner/blob/master/docs/a2a-security-gaps-2026.md)

## Registry

All 15,982 servers scored and searchable at [agentsid.dev/registry](https://agentsid.dev/registry).

## The Pattern

Each paper documents the same structural dynamic at a different layer:

| Layer | What's Optional | Paper |
|-------|-----------------|-------|
| MCP tools | All authorization | Paper 1 |
| MCP tool descriptions | Injection/exfil prevention | Paper 2 |
| Orchestration frameworks | Agent identity, credential scoping | Paper 3 |
| A2A protocol standard | Signing, verification, authorization model | Paper 4 |

Security is treated as the developer's responsibility at every layer, with no enforcement primitives in the spec.
