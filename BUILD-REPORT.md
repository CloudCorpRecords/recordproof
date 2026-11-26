# BUILD REPORT — recordproof

Clean-room rebuild of `com.eformogi/records-vault` v1.1.0
(remote-only MCP server at `https://eformogi.com/api/mcp`),
built 2026-10-28 as a forwarding client. Package:
`@reneturcios/recordproof` 0.1.0, registry name
`io.github.CloudCorpRecords/recordproof`.

## Surface built

Full surface: **3 of 3 captured tools built**, none omitted.

| Tool | Required fields as served |
|------|---------------------------|
| `verify_record` | `id` |
| `how_eformogi_works` | (none — no `required` key; empty `properties` object) |
| `read_spec` | (none — no `required` key) |

Every served tool carries exactly the keys `name`, `title`,
`description`, `inputSchema`, exactly as captured, including the
`title` keys. `how_eformogi_works` serves an empty `properties`
object and no `required` key, verbatim. The tool literals were
generated programmatically from
`harness/fixtures/eformogi-tools.json` by the script at
`/tmp/b51-recordproof-scratch/gen.py` (parse + re-serialise; the
generator's round-trip assertion confirmed the emitted literal
parses back to the fixture's tool objects) — never retyped — and
the registration-integrity test suite plus the parity harness
confirmed the served literals deep-equal the fixture's tool
objects. Tools are registered via the MCP SDK low-level Server
API (`ListToolsRequestSchema` / `CallToolRequestSchema`
handlers), not McpServer+zod.

## Fixture conflicts

**None.** The spec and the fixture agree on the tool names,
titles, descriptions, required fields and property shapes,
including `how_eformogi_works` carrying an empty `properties`
object with no `required` key and `read_spec` carrying no
`required` key.

## verify_record re-triage flag (from the spec)

**FLAGGED FOR RE-TRIAGE BEFORE ANY PUBLISH WAVE.**
Per the spec's coordinator judgment: `verify_record` is a keyed
lookup by receipt id (an opaque id of the form
tr_/cr_/ws_/att_/wn_/wl_/kb_ + 12 hex characters) into the
vendor's public verification register — the same check the
public /verify page performs, needing no login and no API key,
returning the record kind, title/course fields, issued date and
the signers' names and identity levels, and never an email, a
user id, or a person id. The caller supplies a document receipt
identifier, not a person's name; nothing is screened and no
verdict about a person is rendered — the published-register
keyed lookup shape (freezeledger pattern, Batch 49 gap 418).
It is KEPT under that distinction, and flagged for re-triage
before any publish wave because the register's rows name the
records' signers.

## Labelled reconstructions (from the spec's Wire section)

- Upstream endpoint pinned: `https://eformogi.com/api/mcp`.
- Env override `RECORDPROOF_MCP_URL` — labelled reconstruction.
- The registry record declares NO headers on the remote: no auth
  header is ever sent. Tests assert that no `Authorization`
  header is sent under any environment — including with key-like
  env vars (`RECORDPROOF_API_KEY`, `API_KEY`, `AUTHORIZATION`)
  set — and that no `X-API-Key` header is ever sent; upstream
  requests carry only `Content-Type`, `Accept` and, when issued,
  `Mcp-Session-Id`.
- Error rendering `recordproof error:` text for upstream
  failures — labelled reconstruction.
- Upstream results pass through verbatim, including
  `structuredContent`, `isError` and extra fields. tools/call is
  forwarded as streamable-HTTP JSON-RPC: initialize
  (protocolVersion `2025-03-26`) → notifications/initialized →
  tools/call, honouring `Mcp-Session-Id` when issued; plain-JSON
  and SSE replies are both parsed. The forwarding core takes an
  injectable fetch; tests stub the upstream — no live network
  calls in tests.

## Deviations

**None.**

## Lockfile

- Route: **Route 3 (offline)** — `npm install
  --package-lock-only --ignore-scripts --offline`, generated
  clean in the build dir with no `node_modules` present.
- Parses as JSON; `name` == `@reneturcios/recordproof`.
- Package entries: **128**.
- sha256: `12cfc7cbbda47569c653ebd4c5c770932513c0ef72f982bd3761a7d423bc4cc1`
  (re-verified unchanged after the subsequent full `npm install`).

## server.json

- Description exactly: "Verify an Eformogi record by receipt id; read the open record standard and how it works." —
  **88 characters** (measured from the file, verified programmatically).
- npm package entry carries `"version": "0.1.0"`; the OCI entry
  (`ghcr.io/cloudcorprecords/recordproof:0.1.0`) carries **no**
  `version` field. Both entries carry packageArguments
  `[{type: positional, value: mcp}]` and transport stdio.
  Dockerfile (node:20-alpine, both stages) carries the label
  `io.modelcontextprotocol.server.name="io.github.CloudCorpRecords/recordproof"`.
  Container workflow `IMAGE` is `ghcr.io/cloudcorprecords/recordproof`
  and its smoke test asserts the server name `recordproof`.

## Verification (all run 2026-10-28)

1. `tsc --noEmit` (direct binary) → exit 0.
2. `tsc` build → exit 0; real `dist/` produced (cli, forward,
   index, mcp, types — .js, .d.ts, .js.map each).
3. `node dist/cli.js --version` → `0.1.0`.
4. Tests (`tsx --test test/forward.test.ts`, fake-fetch only) →
   **59 tests, 59 pass, 0 fail** (registration-integrity suite
   deep-equals the served tools/list against the fixture's
   tools, including required-key exactness, the empty-properties /
   no-required-key shape of `how_eformogi_works`, and the
   `title` keys, plus session handling/reuse, env override, the
   no-Authorization / no-X-API-Key assertions under any
   environment, verbatim argument forwarding and result
   pass-through including structuredContent and upstream
   isError, SSE parsing, error rendering for both the
   JSON-RPC-error and transport-failure paths, MCP-layer
   validation, and CLI behaviour including working subcommands
   for all 3 tools against a local stub server).
5. Parity: `python3 /home/hatch/workspace/mcp-rebuild-100/harness/parity.py --original /home/hatch/workspace/mcp-rebuild-100/harness/fixtures/eformogi-tools.json --rebuild "stdio:node /home/hatch/workspace/mcp-rebuild-100/builds/recordproof/dist/cli.js mcp" --out /home/hatch/workspace/mcp-rebuild-100/builds/recordproof/parity-out` → **verdict PASS, parity 100.0**
   (3/3 identical, 0 missing, 0 extra, no schema diffs). Output in
   `parity-out/`.
