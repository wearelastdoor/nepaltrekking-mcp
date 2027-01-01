# Security Policy

`nepaltrekking.ai` and its public remote MCP server (`https://nepaltrekking.ai/mcp`) are built and operated by [LastDoor](https://lastdoorsolutions.com/).

## Reporting a security issue

Please report any security vulnerability, data issue, or takedown request directly to:

- **Email:** `support@lastdoorsolutions.com`
- **Typical response & verified removal SLA:** 24 to 72 hours

## Architecture guarantees

- Strictly read-only, stateless MCP Streamable HTTP endpoint (zero database writes, zero user authentication, zero API keys).
- Rejects `Authorization` / Basic credentials (`HTTP 403`) and non-JSON `POST` payloads (`HTTP 415`).
- Enforces `32 KB` request body cap, batch cap `<= 5`, and `60 req/min` per-IP rate limiting.
- Zero personal data, private agency contacts, drafted agencies, or unpublished future articles are ever exposed.
