# PRD 04 — Marketing minds (n8n)

**Status:** shipped  
**UI:** `#/automation` (title **Marketing minds**)  
**API:** `/api/n8n/automate`, `/api/n8n/install`, `/api/n8n/wire`, `/api/ecosystem`  
**Code:** `tools/n8n-templates.mjs`, `tools/n8n-bridge.mjs`

## Problem

n8n already had Supreme Roofing workflows, but the operator could not see a **team**, did not know which mind does what, and had no button to create and wire them.

## Team (8)

| Mind | Does | Does not |
|---|---|---|
| Floor chief | Brief → interpret → dossier → produce → 14D → review | Publish |
| Prompt architect | 14 fields, PNG/MP4, human gate | Skip approve |
| Function engine | 13 AI functions + retry | Store the book |
| Week desk | Monday 07:00 CT: builds the week | Post |
| Publisher | IG / TT / YT | LinkedIn/FB/TG |
| Morning brief | 08:00 CT daily brief | Invent metrics |
| Sales handoff | SDR note onto the spine | SMS |
| Network reviewer | Craft score, issues, low-view flag | Invent view counts; recut is Polar’s button |

All carry tag `supreme-roofing`. The bridge rejects anything else.

## Automate

`POST /api/n8n/automate`:

1. Installs missing templates (does not overwrite existing ones unless `replace: true`).
2. Wires webhooks into `.env` (`PUBLISH_WEBHOOK_URL`, …, `WEEK_WEBHOOK_URL`).
3. If the queue is empty, lines up approved pieces (does not turn the timer on).
4. Returns the ecosystem snapshot.

UI: **Automate** button on Marketing, Queue, and Automation.

## How they talk

Studio → n8n: REST `X-N8N-API-KEY` (list/install) + POST to production webhooks.  
n8n → Studio: HTTP to `STUDIO_PUBLIC_URL` (in Docker: `http://host.docker.internal:9920`).

There is no MCP bus between Studio and the minds. MCP is an optional n8n socket for Cursor.

## Canvas

Automation opens `/n8n-live/workflow/:id?embed=1` for the selected mind. Right rail: does / talks / thinks, memory, `data/db.json` counts, MCP URL, last thoughts, executions.

**Run floor chief** fires `/api/n8n/orchestrate`.

## Acceptance

- [x] Eight cards. Missing vs Live vs Off.
- [x] Week desk exists and is tagged.
- [x] Automate does not publish.
- [x] Isolation by tag.
