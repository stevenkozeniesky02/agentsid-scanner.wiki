# FAQ

### Why does my server score F?

Check what severity your findings are. Under v2 scoring, only CRITICALs and HIGHs can take you to F. If you're scoring F, you have real issues — not just accumulated LOWs.

Before v2 (April 2026), the scoring was cumulative without normalization, so large servers could score F from many low-severity findings. If you're referencing an old score, rescan with `npx @agentsid/scanner@latest`.

### Why does a server with 50 tools score differently than one with 5?

MEDIUM and LOW deductions are normalized by `sqrt(toolCount)`. This means a per-tool issue (like missing `maxLength` on every input) doesn't compound linearly. A 50-tool server with 50 LOWs and a 5-tool server with 5 LOWs will score similarly.

CRITICALs and HIGHs are NOT normalized — real vulnerabilities hurt regardless of server size.

See [[Grading Methodology]] for the full algorithm.

### What does the scanner actually do to my server?

It connects via stdio or HTTP, calls `tools/list` to get the tool definitions, then disconnects. It reads tool names, descriptions, and input schemas. It does NOT execute any tools or send any data to your server beyond the MCP handshake.

### Can I scan a server without installing it?

Yes — use the registry at [agentsid.dev/registry](https://agentsid.dev/registry) to look up pre-scanned results for 15,982 servers.

### How is this different from npm audit?

`npm audit` checks for known CVEs in your dependency tree. The scanner checks your MCP tool interface — the descriptions your tools expose to the LLM, the input schemas, the tool names, and whether the tool surface implies security patterns that are missing.

They solve different problems. A server can pass `npm audit` with zero CVEs and still score F on the scanner because its tool descriptions contain prompt injection patterns.

### Can I use this in CI?

Yes. The scanner includes a GitHub Action:

```yaml
- uses: stevenkozeniesky02/agentsid-scanner/action@master
  with:
    command: "npx @your/mcp-server"
    threshold: 60
```

It will fail the build if the score drops below the threshold.

### How do I improve my score?

1. Fix CRITICALs first — these are real injection or exposure risks
2. Add `maxLength` to string parameters in your input schemas
3. Make tool descriptions specific — avoid vague words like "manage", "handle"
4. Add authentication indicators if your server handles credentials
5. Review tool descriptions for language an LLM might interpret as instructions

### Is the scanner itself secure?

The scanner scores A (100/100) on its own registry. It's the only MCP server in the registry that does. See the [self-scan report](https://agentsid.dev/registry/agentsid-mcp-scanner).
