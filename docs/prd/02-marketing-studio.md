# PRD 02 — Marketing studio

**Status:** shipped  
**UI:** `#/marketing` · `#/marketing/:assetId`  
**API:** `/api/desk/run`, `/api/assets/:id/prompt`, `/api/assets/:id/render`, `/api/assets/:id/approve`, `/api/assets/:id/recut`

## Problem

Polar needs commercial-roof pieces (TPO drainage, seams, freeze-thaw) that are **planned** before spending a render, and that a human approves before n8n publishes them.

## Modes

| Mode | Button | What it does |
|---|---|---|
| **Plan** | Run plan / Save plan | 14 direction fields. No PNG/MP4. |
| **Build** | Build piece | Composes art from those fields. |

The operator chooses Plan | Build **before** running. Plan does not ask “do you want to build?” in a modal: the toggle is the contract.

## 14 fields (English in UI)

**Photography:** Subject, Setting, Roofing detail, Composition, Camera, Lighting, Colour & mood, Realism, Space for type, Exclusions.  
**Layout:** Headline on the art, Call to action, Kicker.  
**Reel voice:** Voiceover script.

`promptSpec` drives the image engine. It is **not** part of the approved copy. Changing a photo field does not invalidate the caption hash.

## Live channels

Instagram, TikTok, YouTube. Caption per channel in the dock.

## Art

- PNG still: built-in SR architectural compositor.
- MP4 reel: FFmpeg + voice (ElevenLabs if a key exists, otherwise studio TTS).
- Extra APIs: **Connectors** (OpenAI, xAI, Anthropic, Higgsfield, Runway, custom/local).

Jobsite reference: optional real photo.

## Approval

- **Approve** — hash of the content. Ready for the queue or publish now.
- **Discard** — does not post; leaves the line; memory `rejected`.
- If copy changes afterward, it must be approved again.

## Recut from reviewer

Reporting → **Rebuild with these notes** (when the Network reviewer left issues or low views). `POST /api/assets/:id/recut` copies reviewer notes onto the 14 fields and brief, sets status `recut`, drops the piece from the queue, and opens Marketing in **Build**. It does **not** run FFmpeg by itself. Approve again before the queue.

## Week

An empty composer shows **This week** (Mon–Sun Chicago) from `GET /api/ecosystem`. This is the posting board, not setter scripts and not a Google calendar.

## Pills

n8n · DeepSeek · Publish router · Memory · Database · MCP. Teal = connected.

## Piece-queue buttons

New piece · Posting queue · Install minds.

## Governance

`site/js/governance.js`. Typical blocks: asking an image model for logos/text, unverified job claims, invented reviews. A block does not prevent Plan; it can flag the piece. Publish Router re-validates the license.

## Acceptance

- [x] Plan does not render.
- [x] Build uses 14D + the chosen provider.
- [x] English UI.
- [x] Approve / Discard / Add to posting queue visible in the dock when art exists.
- [x] Week and pills visible without opening n8n.
