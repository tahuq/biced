# rirec design notes

These design notes explain why rirec keeps its vary watch report sorted, small and free of runtime dependencies.

Goals: vary watch for HTTP exchanges, nothing else.

- Deterministic output: findings are sorted before printing.
- No network access and no dependencies.
- A CORS preflight is only sent for non-simple methods or headers, so the parser treats that case explicitly.
