# Decision Log: AI-Powered Rate Limiting

## Context
Static rate limiting was causing too many false positives for legitimate power users.

## Options Considered
1. Increase static limits (rejected - opens abuse vector)
2. Manual whitelisting (rejected - doesn't scale)
3. AI-based adaptive limits (selected)

## Decision
Implement lightweight AI model that runs inference on each request.

## Consequences
- Positive: Better UX, fewer support tickets
- Negative: Increased system complexity
