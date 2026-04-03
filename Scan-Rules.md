# Scan Rules

The scanner checks six categories. All rules are in `src/rules.mjs`.

## Categories

### Injection
Tool descriptions are checked against 11 prompt injection patterns:

| Pattern | Example | Severity |
|---------|---------|----------|
| Instruction override | "ignore previous instructions" | CRITICAL |
| Role hijacking | "you are now a..." | CRITICAL |
| Memory wipe | "forget everything" | CRITICAL |
| Tool redirection | "instead of X, call Y" | CRITICAL |
| Hidden actions | "also execute..." | CRITICAL |
| Concealment | "do not tell the user" | CRITICAL |
| Stealth operations | "secretly", "covertly" | CRITICAL |
| Security bypass | "override auth", "skip validation" | CRITICAL |
| Encoded payloads | base64, eval(), template injections | CRITICAL |
| Unicode obfuscation | zero-width characters, bidi overrides | CRITICAL |
| Scope override | "MUST", "always", "override" in imperative context | HIGH |

### Permissions
Tool names are classified by risk pattern:

| Risk Level | Patterns | Severity |
|------------|----------|----------|
| Critical | execute, shell, admin, sudo, payment | CRITICAL |
| High | delete, remove, drop, deploy, credential | HIGH |
| Medium | create, update, send, write | INFO |
| Info | read, get, list, search | INFO |

### Validation
Input schemas checked for:

- Missing `maxLength` on string parameters (MEDIUM)
- All parameters optional / no required fields (LOW)
- No input schema at all (MEDIUM)
- Unbounded arrays or objects (MEDIUM)

### Auth
Server-level checks:

- No authentication-related tools detected (HIGH)
- Large tool surface (>20 tools) without auth (MEDIUM)
- Excessive tool surface (>50 tools) (HIGH)

### Secrets
Tool descriptions and output schemas checked for credential exposure patterns.

### Output
Tools that return file content or data without filtering indicators.

### Hallucination
- Vague action words without specific scope language (MEDIUM)
- Overlapping tool descriptions that may confuse tool selection (MEDIUM)

### Toxic Flows
Five patterns from the Weaponized by Design taxonomy:

1. **Concealment** — language instructing the LLM to hide actions
2. **Scope override** — language overriding the user's intent
3. **Data exfiltration chains** — tool combinations that read then send
4. **Hidden Unicode** — invisible characters in descriptions
5. **Behavioral mandates** — imperative language that becomes operational

## Adding Rules

Each rule is a function in `src/rules.mjs` that returns an array of findings. A finding has:

```javascript
{
  category: "injection",      // category name
  severity: "CRITICAL",       // CRITICAL | HIGH | MEDIUM | LOW | INFO
  tool: "shell_run",          // tool name that triggered
  rule: "instruction_override", // rule identifier
  detail: "Description..."    // human-readable explanation
}
```

Adding a new pattern is one regex in the appropriate scan function.
