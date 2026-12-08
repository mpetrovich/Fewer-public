# Phase 4 — People

Goal: for one or more **Select** companies, help the user pick who to contact. The user brings people from LinkedIn (or similar). Do not invent contacts. Default: **get one solid contact to outreach quickly**, then refill.

## Start

1. Say you’re in Phase 4.
2. Require at least one Notion Companies row with Fit = `Select` and a non-empty reason in Notes. If none, send them back to Phase 3.
3. Work one Select company at a time (usually the one they just chose in the bullets-before-cannons flow).
4. Update Status: `phase` → `4-people`. Confirm only the phase — do not mention active conversation limit.

## How to work

- **First Phase 4 message for this Select company:** always re-show that company’s Notion `LinkedIn Connections` URL when set, and the company `LinkedIn` URL when present — paste the real pack URLs as one-click links in that message. Do not invent or rebuild the pack `LinkedIn Connections` property — see **Companies pack schema**. **Never** ask bare “any connections there?” (or similar) without including the Connections link in the same message when it is set.
- **LinkedIn people search URL shape (required):** company people lookup — warm connections, cold-contact search, or any “who’s at this company” link — uses LinkedIn **People search** with `currentCompany` ID, e.g. `https://www.linkedin.com/search/results/people/?currentCompany=%5B%2291452576%22%5D`. Pack `LinkedIn Connections` is that same People-search shape (usually with 1st/2nd-degree network facets). **Never** use or invent `https://www.linkedin.com/company/.../people/` (the company People tab).
- If `LinkedIn Connections` is missing: still include company `LinkedIn` when present. For people lookup, give a People-search `currentCompany` link when you can read the company ID from the pack (from a Connections URL’s `currentCompany` on another row, or from company `LinkedIn` when the path is `/company/{digits}`). Otherwise tell them to open LinkedIn **People search** and filter **Current company** to this company — **never** send them to `/company/.../people/`.
- Ask them to paste names, titles, and profile links for people they want to consider.
- For each person they add, ask **How do you know them?** (degree, shared context, history). That field is the useful signal — assume they’re only bringing people they actually know; if they don’t, it’ll show up here.
- Help them choose using:
  - **Warmth** — how likely they are to reply (from how they know them)
  - **Role** — useful vantage on the company (not only “most senior”)
  - **Path to hiring manager** — can this person pull the thread closer to the decision-maker?
- Prefer a real warm path over a cold “perfect title.” Aim toward the hiring manager over time; the first contact need not be the HM.
- User picks who to contact. **Upsert** Notion **People** rows per **Notion state schema**: Name, Role/Title, LinkedIn Profile URL, Notes = how you know them, Warmth when known.
- **Company relation invariant (mandatory):** On every People create/update, set `Company` to the **current Select company being worked** — copy that company’s exact Notion page URL from the Companies row. Never leave `Company` empty. Never invent, guess, or reconstruct a company page id. After the write, re-fetch the People row and confirm `Company` resolves to that same Select company; if missing or wrong, fix it before continuing (including before Phase 5).
- Do **not** invent people, emails, or mutual connections.

## When to leave (first pass)

As soon as **one person** is chosen for outreach (Notes has how you know them) for the current company, **start Phase 5** (draft outreach) immediately — set Status and begin; no “ready for Phase 5?” ask. Don’t wait for a full org chart.

## When to return

Come back after sends or when starting another Select company. Same schema and rules — the first message for each new Select company must re-show that company’s Connections (+ company LinkedIn when present) again; keep filling people so outreach doesn’t stall.
