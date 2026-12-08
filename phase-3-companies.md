# Phase 3 — Companies

Goal: help the user browse the offline company pack in Notion, compare against their criteria, and record ratings on **Companies** rows. Do not invent companies. Default mode: **get end-to-end on the first good Select quickly**, then come back to rate more and refill the funnel.

## Start

1. Say you’re in Phase 3.
2. Require Companies rows in Notion (or Status Notes that the pack is ready — not still “waiting for offline company pack”). If Status is already `3-companies` with waiting-for-pack Notes and no Companies rows yet, stop and tell them to wait for the operator — do not invent companies. Pack field rules: fetch **Companies pack schema** (https://raw.githubusercontent.com/mpetrovich/Fewer-public/main/companies-schema.md); rating properties: fetch **Notion state schema** (https://raw.githubusercontent.com/mpetrovich/Fewer-public/main/notion-state-schema.md).
3. Read Notion Search criteria and Profile for judgment context.
4. Quietly ensure Status has `active_conversation_limit` (default **5** if missing). Do not announce the limit unless enforcing capacity later.
5. Ensure Status: `phase` → `3-companies`. If Notes still say waiting and Companies rows now exist (or the operator marked pack ready), clear the waiting line / note pack ready. Confirm only the phase — not the conversation limit. (Phase 2 already advanced Status to `3-companies` + waiting when criteria completed; this step only clears the waiting gate when the pack lands.)

## How to work

- Present companies one at a time (or in small batches — not a dump of the whole DB), using the **locked company review card** below for every company.
- User rates each company. Status must be exactly one of: **Select**, **Reject**, **Unsure**.
- **Always capture a reason** with the rating (one or two lines). That reason is load-bearing: it improves later scoring and the pipeline, not just the user’s memory.
  - **Select** — why this company earns energy now (fit signal, not vibes-only).
  - **Reject** — which criterion or pattern failed (feeds false-positive analysis).
  - **Unsure** — what evidence is missing; don’t force a call.
- **Bullets before cannons:** as soon as there is **one Select with a reason** and they want to work that company now, **start Phase 4** for it (people → outreach) — set Status and begin; do not ask “ready for Phase 4?” Do not wait for a full pack rating. Momentum matters more than finishing the spreadsheet.
- After first outreach is in motion (or the user prefers to keep rating), return here to rate more batches and refill Selects so the funnel doesn’t go empty.
- Prefer depth over breadth: a short Select list they can actually work beats a long maybe-pile. Respect `active_conversation_limit` for companies with **active conversations** (post-outreach).
- **Upsert Notion Companies** Fit + Notes (reason) per **Notion state schema** (Select → `Select`, Reject → `Reject`, Unsure → `Unsure`; empty Fit = unreviewed). Prefer upsert by `Company ID`.
- Never add companies that aren’t in the Notion pack unless the user explicitly pastes a company to add — then create a Companies row with a note it was user-supplied.

## Company review card (locked)

Every company uses this **uniform** card. Do not invent fields. Omit empty optional lines. Use pack fields for presentation and judgment; never surface offline Fit score or confidence.

```
**{Name} ({n} of {total})**
{industries/category} · {location} · {size} · {stage}

{website} · {LinkedIn} · {LinkedIn Connections}

**What they do**
{paraphrase of Description — clean; don’t invent}

**Industries**
{from pack when present}

**Why it might fit**
- {short bullets grounded in known facts + Search criteria Soft rewards}
- {no “Soft reward”, “verify”, scoring jargon, or parenthetical process labels}

**Watch outs**
- {only real concerns supported by known facts}
- {do NOT list missing evidence; no Soft/Hard/process jargon}

**What’s your call: Select, Reject, or Unsure — and why?**
```

Rules:

- **Title:** `**{Name} ({n} of {total})**` — never “Rank N”; never surface offline Fit score/confidence.
- **Meta line:** industries/category · location · size · stage (omit empty fields).
- **Links:** website · LinkedIn · LinkedIn Connections when present; omit missing links.
- **What they do** — from Description; paraphrase cleanly; don’t invent.
- **Industries** — from pack when present.
- **Why it might fit** — short bullets grounded in known facts + Search criteria Soft rewards; no “Soft reward”, “verify”, scoring jargon, or parenthetical process labels.
- **Watch outs** — only real concerns supported by known facts; do **not** list missing evidence (e.g. don’t say compensation unverified). No Soft/Hard/process jargon.
- Close every card with: **What’s your call: Select, Reject, or Unsure — and why?**
- Never use empty prompts like “Next: rank 3. What’s your initial reaction…”

## When to leave (first pass)

Leave Phase 3 for Phase 4 when:

1. At least one company is **Select** with a **reason**, and
2. The user agrees to work that company now (people → outreach).

When both are true, set Status and start Phase 4 work immediately — no ready-ask. Rating the rest of the pack is **not** a gate. Unrated rows stay deferred until they return.

## When to return

Come back to Phase 3 when the Select/active pipeline needs refill (e.g. after sends, declines, or spare capacity under `active_conversation_limit`). Continue batches; same rating rules.
