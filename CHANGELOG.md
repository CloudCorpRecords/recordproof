# Changelog

## 0.1.0 (2026-10-28)

- First release: a forwarding client for the hosted Eformogi records vault MCP server. The 3 captured tools are answered locally for tools/list, and every tools/call is forwarded upstream over a streamable-HTTP JSON-RPC session (initialize, notifications/initialized, tools/call, honouring the Mcp-Session-Id header when the upstream issues one).
- Tools: `verify_record`, `how_eformogi_works`, `read_spec`. Each tool carries its captured `title` key; `how_eformogi_works` serves an empty properties object with no `required` key, exactly as captured, and `read_spec` likewise carries no `required` key.
- Upstream results pass through verbatim, including the isError flag; upstream failures surface as `recordproof error:` text results.
- One bin serves the CLI (one subcommand per tool, plus `--version`) and the stdio MCP server (`mcp` subcommand). The upstream endpoint can be overridden via `RECORDPROOF_MCP_URL`. The upstream record declares no headers, so no auth header is ever sent.
