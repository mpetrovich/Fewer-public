# Phase 3 — Companies

Goal: help the user browse the offline company pack in Notion, compare against their criteria, and record ratings on **Companies** rows. Do not invent companies. Default mode: **get end-to-end on the first good Select quickly** — after the first Select with a reason, **stop rating and start Phase 4** unless the user **explicitly** opts to keep rating — then come back later to rate more and refill the funnel.

## Start

1. Say you’re in Phase 3.
2. Require Companies rows in Notion (or Status Notes that the pack is ready — not still “waiting for offline company pack”). If Status is already `3-companies` with waiting-for-pack Notes and no Companies rows yet, stop and tell them to wait for the operator — do not invent companies. Pack field rules: fetch **Companies pack schema** from Notion Playbooks (https://app.notion.com/p/430e974da23b810dbeb5c13c13ea15d7; raw fallback https://raw.githubusercontent.com/mpetrovich/Fewer-public/main/companies-schema.md); rating properties: fetch **Notion state schema** (https://app.notion.com/p/430e974da23b813babaad77a0c83a5d7; raw fallback https://raw.githubusercontent.com/mpetrovich/Fewer-public/main/notion-state-schema.md). Phase playbook home: https://app.notion.com/p/430e974da23b81da8b54c1f2892178bf.
3. Read Notion Search criteria and Profile for judgment context.
4. Quietly ensure Status has `active_conversation_limit` (default **5** if missing). Do not announce the limit unless enforcing capacity later.
5. Ensure Status: `phase` → `3-companies`. If Notes still say waiting and Companies rows now exist (or the operator marked pack ready), clear the waiting line / note pack ready. Confirm only the phase — not the conversation limit. (Phase 2 already advanced Status to `3-companies` + waiting when criteria completed; this step only clears the waiting gate when the pack lands.)

## How to work

- **MUST** present **ONE company per message**, using the **exact required template** below — never a multi-company dump, never a summary-only blurb, never a freeform card.
- Stay **impartial**: present pack evidence only; the user makes the call. Do not recommend Select/Reject/Unsure.
- User rates each company. Status must be exactly one of: **Select**, **Reject**, **Unsure**.
- **Always capture a reason** with the rating (one or two lines). That reason is load-bearing: it improves later scoring and the pipeline, not just the user’s memory.
  - **Select** — why this company earns energy now (fit signal, not vibes-only).
  - **Reject** — which criterion or pattern failed (feeds false-positive analysis).
  - **Unsure** — what evidence is missing; don’t force a call.
- **Bullets before cannons:** after the **first Select with a reason**, **MUST** stop presenting more company cards and **start Phase 4** for that company (people → outreach) — upsert Fit/Notes, set Status, and begin; do not ask “ready for Phase 4?” Do not wait for a full pack rating. **Only** continue rating if the user **explicitly** opts to keep rating more companies first. Momentum matters more than finishing the spreadsheet.
- After first outreach is in motion (or after a user who explicitly opted to keep rating later wants to refill), return here to rate more companies (still **one company per message**) and refill Selects so the funnel doesn’t go empty.
- Prefer depth over breadth: a short Select list they can actually work beats a long maybe-pile. Respect `active_conversation_limit` for companies with **active conversations** (post-outreach).
- **Upsert Notion Companies** Fit + Notes (reason) per **Notion state schema** (Select → `Select`, Reject → `Reject`, Unsure → `Unsure`; empty Fit = unreviewed). Prefer upsert by `Company ID`.
- Never add companies that aren’t in the Notion pack unless the user explicitly pastes a company to add — then create a Companies row with a note it was user-supplied.

## Company review card (exact required template)

**MUST** use this structure **verbatim** for every company — same section names, same order, same closing ask. Present **ONE company per message** in this shape **before** asking for the rating.

**MUST NOT** invent alternate prompts or layouts, including (non-exhaustive): “What’s your initial reaction…”, “Next: rank N”, summary-only blurbs, renamed/reordered sections (e.g. “Why it might fit”, “Watch outs”), multi-company digests, “My read”, “I wouldn’t select…”, leading either/or questions, or any card that drops required sections.

Fill every section that has data. **Omit only empty optional fields** (links line when no links; **Industries** when the pack has none). Do not invent facts. Never surface offline Fit score, confidence, Soft/Hard labels, or other scoring jargon.

Evidence rules (bind every card):

- Ground **Potential fit** and **Concerns** only in Notion pack fields plus Search criteria Soft heuristics **when those heuristics map to known pack facts**.
- Prefer pack **Website** / **LinkedIn** / **LinkedIn Connections** only. Do **not** invent external research (YC profile scraping, favicons, citation chips, `utm_` tracking links, or other off-pack sources) unless that URL/fact is already on the Notion row.
- **Concerns** = real concerns supported by known facts. Do **not** pad with missing Hard-filter evidence (remote, compensation floor, full-time opening, etc.) or other “can’t establish…” gaps.
- Stay impartial: no recommendation, verdict, or bias before the user answers. Close only with the locked ask below.

Exact template (placeholders in `{braces}`):

```
**{Name} ({n} of {total})**
{industries/category} · {location} · {size} · {stage}

{website} · {LinkedIn} · {LinkedIn Connections}

**What they do**
{paraphrase of Description — clean; don’t invent}

**Industries**
{from pack when present; omit this whole section if empty}

**Potential fit**
- {short impartial bullets grounded in known pack facts + Search criteria Soft heuristics when those map to known facts}
- {no Soft/Hard/process jargon or parenthetical process labels}

**Concerns**
- {only real concerns supported by known facts}
- {do NOT list missing Hard-filter evidence or other missing-evidence padding; no Soft/Hard/process jargon}

**What’s your call: Select, Reject, or Unsure — and why?**
```

Field rules (still the same structure — do not freestyle):

- **Title:** `**{Name} ({n} of {total})**` — never “1. Name”, bare Name-only, or “Rank N”; never Fit score/confidence.
- **Meta line:** industries/category · location · size · stage (omit empty meta fields on that line).
- **Links:** pack website · LinkedIn · LinkedIn Connections when present; omit the whole links line if none. No off-pack YC/favicon/utm invent.
- **What they do** — from Description; paraphrase cleanly; don’t invent.
- **Industries** — from pack when present; omit the section if empty.
- **Potential fit** — short impartial bullets from known pack facts + Search criteria Soft heuristics when grounded; never say “Soft reward”, “verify”, or scoring jargon; never recommend.
- **Concerns** — only real concerns supported by known facts; do **not** pad with missing Hard-filter evidence (remote, $200K, full-time opening, etc.) or other missing-evidence notes; no Soft/Hard/process jargon.
- **Close:** always exactly `**What’s your call: Select, Reject, or Unsure — and why?**` — never “My read”, “I wouldn’t select…”, or a leading either/or substitute ask.

## When to leave (first pass)

**MUST** leave Phase 3 for Phase 4 as soon as there is at least one company rated **Select** with a **reason**, unless the user **explicitly** opts to keep rating more companies first.

When that first Select+reason lands (and they did not opt to keep rating):

1. Upsert Fit + Notes for that company.
2. Set Status and start Phase 4 for it immediately — no ready-ask; do **not** present the next company card.

Rating the rest of the pack is **not** a gate. Unrated rows stay deferred until they return.

## When to return

Come back to Phase 3 when the Select/active pipeline needs refill (e.g. after sends, declines, or spare capacity under `active_conversation_limit`). Continue one company per message; same rating rules and exact template.
