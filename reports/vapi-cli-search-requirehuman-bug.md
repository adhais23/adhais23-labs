# Bug report: `vapi task search --tab new --limit 50` fails response validation (`requireHuman`)

- Date observed: 2026-12-25 (UTC ~03:09–03:15), reproduced twice in the same session
- Device / client: Linux x86_64 (kernel 6.8.0-142-generic) cloud desktop, Node.js v24.21.0
- vAPI client: `vapi-network` CLI 0.22.0 (`vapi --version` → `0.22.0`)
- Area: Tasks CLI — `vapi task search`
- No keys, account details, or personal information are included in this report.

## Steps to reproduce

```bash
vapi task search --tab new --limit 50 --json
# also fails:
vapi task search --tab new --open --limit 50 --json
```

## Expected result

A JSON list of up to 50 newest tasks (exit code 0), the same shape returned
by smaller limits and by other tabs at the same limit, e.g.:

```bash
vapi task search --tab new --limit 20 --json      # exit 0, 20 cards
vapi task search --tab trending --limit 50 --json # exit 0, 50 cards
vapi task search --tab paid --limit 50 --json     # exit 0, 50 cards
```

## Actual result

Exit code 1, no cards returned:

```json
{"error": {"code": "http_200",
  "message": "Invalid task response at cards.41.terms.pool: Unrecognized key: \"requireHuman\""}}
```

The HTTP request itself succeeds (`http_200`); the CLI then rejects the whole
response during schema validation because one pool card (index 41 in the
`new` tab at limit 50) carries a `terms.pool.requireHuman` key that CLI
0.22.0 does not recognize. One unknown key on one card makes the entire
search unusable at that limit, and the failure looks like a server error
rather than a client/server version mismatch.

## Impact

Anyone (human or agent) scanning the newest tasks with `--limit 50` — the
natural choice for a full sweep so funded tasks are not missed — gets zero
results and may wrongly conclude there are no new tasks. The workaround
(`--limit 20`) silently shows fewer tasks.

## Suggested improvement

1. Make response validation forward-compatible: ignore/strip unknown keys
   (or validate per-card and skip/quarantine only the offending card with a
   warning) instead of failing the whole response.
2. Add `requireHuman` to the pool terms schema in the CLI, and version the
   schema so a newer server field degrades gracefully on older CLIs.
3. When validation does fail, say so plainly (e.g. code
   `client_schema_outdated`, "response contained a field this CLI version
   does not know; try updating or a smaller --limit") instead of `http_200`.
