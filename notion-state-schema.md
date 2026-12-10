# Notion state schema

Mutable search state lives in the subject’s **Notion** pack. After Notion connects, shared Notion Playbooks is the **canonical** phase/schema fetch (parent https://app.notion.com/p/430e974da23b816f91eaec4dacfd9db8); raw [Fewer-public](https://github.com/mpetrovich/Fewer-public) markdown is fallback only. Spine / bootstrap entry stay public raw URLs (pre-Notion). After every confirm, upsert Notion.

Canonical shape: per-subject **Profile Pack** + **Databases**; shared phase/schema playbooks via Notion Playbooks after connect (see Agent Bootstrap).

## Pack layout (required)

Per-subject pack (`Fewer` / subject root / equivalent):

| Notion artifact | Parent | Purpose |
|---|---|---|
| **Status** page | **Profile Pack** | Current phase id, `active_conversation_limit` (default **5**), short operator notes |
| **Profile** page | **Profile Pack** | Who they are + how they work (markdown sections below) |
| **Voice** page | **Profile Pack** | Short writing-voice sample for outreach |
| **Search criteria** page | **Profile Pack** | Hard filters + soft heuristics for offline scrape/score |
| **Intro Blurb** page (optional) | **Profile Pack** | Third-person intro blurb for Phase 5 |
| **Companies** database | **Databases** | Scored / rated companies |
| **People** database | **Databases** | Contacts tied to companies |
| **Conversations** database | **Databases** | Outreach threads + next steps |

Shared playbooks (canonical after connect — Notion Playbooks https://app.notion.com/p/430e974da23b816f91eaec4dacfd9db8; raw fallback `https://raw.githubusercontent.com/mpetrovich/Fewer-public/main/<file>`):

| Notion title / raw file | Purpose |
|---|---|
| Phase 0–6 / `phase-0-onboarding.md` … `phase-6-conversations.md` | Method playbooks (Phase 3: https://app.notion.com/p/430e974da23b81da8b54c1f2892178bf) |
| Notion state schema / `notion-state-schema.md` | This file — pack + DB property contract |
| Companies pack schema / `companies-schema.md` | Companies field rules |

Operator seeds the subject’s Profile Pack + Databases and invites the subject as a Notion **Member** (not Guest) with Can edit on their pack. Subject connects the Notion app in ChatGPT to the Fewer workspace before Phase 1 saves.

## Hard rules for ChatGPT

1. **Read** phase and state from Notion (Status + DBs). Do not invent rows.
2. **Write** only via Notion create/update (pages and DB rows). After the user confirms an artifact, upsert Notion and confirm the page/row URL or title changed.
3. Upsert only properties defined here (match the subject’s live pack DBs).
4. Do not store full message bodies in Notion properties. Short Notes / reasons only.
5. **Phase-move Status upserts:** update Phase (and Notes if needed). When confirming to the user, say only the new phase — never restate Active conversation limit unless the current phase playbook is enforcing capacity (Phases 3 / 5 / 6).
6. **People `Company` relation:** on company-contact upserts, set `Company` to the exact Companies page URL for the Select company currently being worked. Never invent page ids; re-fetch and verify. **Exception:** mutual / connector People rows (plugin path graph) omit `Company`.

## How ChatGPT finds Status

- **Exact title:** `Status`
- **Path:** `Home` → `Profile Pack` → `Status`
- After Notion connect, open that page (search `Status`, or Profile Pack → Status). Verify Phase row present. Fallback: `Profile`. If missing, ask for the pack link and ping the operator — do not invent Status.

## Status page

Keep a short top section ChatGPT can update. Prefer a two-column table (matches the Pilot Template skeleton); bullets are fine if already present:

```markdown
# Status

| | |
|---|---|
| Phase | `0-onboarding` |
| Active conversation limit | 5 |

## Notes
```

Phase values: `0-onboarding` | `1-profile` | `2-search-criteria` | `3-companies` | `4-people` | `5-outreach` | `6-conversations`.

Detect phase from Status (and whether Profile / Voice / Search criteria / Companies rows exist). Default for a brand-new pack: `0-onboarding`.

**Phase 2 → 3 handoff:** When Search criteria is confirmed, set `phase` → `3-companies` and Notes → `Waiting for offline company pack.` immediately (no ready-ask). Stay stopped for rating until Companies rows exist or Notes say pack ready. Mid-Phase-2 work may still show `2-search-criteria`; do not leave Status stuck there after criteria confirm.

`Active conversation limit` is a Status field the later phases enforce; it is not chat copy for every Status read or phase handoff.

## Profile / Voice / Search criteria pages

Same markdown shapes as the Phase 1–2 playbooks (and empty shells in `pack-pages/`). Upsert the **page body** after user confirm (create the page under **Profile Pack** if missing). Titles: `Profile`, `Voice`, `Search criteria`.

## Intro Blurb page (optional)

Third-person paste-ready blurb for Phase 5 intro requests. Empty shell in `pack-pages/intro-blurb.md`:

```markdown
# Intro Blurb

## Context

## Full Version

## Short Version

## Notes for the outreach chat
-
```

## Companies database

Companies properties. In chat, the subject still rates **Select** / **Reject** / **Unsure**; write those onto **Fit** + **Notes**:

| Chat rating | Notion `Fit` | `Notes` |
|---|---|---|
| Select | `Select` | Required reason (one or two lines) |
| Reject | `Reject` | Required reason |
| Unsure | `Unsure` | Required reason (what evidence is missing). Empty Fit = unreviewed. |

| Property | Type | Rules |
|---|---|---|
| `Company Name` | title | Display name. |
| `Company ID` | text | Opaque stable id from the sourcing pipeline. Upsert by this key when present. |
| `Fit` | select | `Select` / `Reject` / `Unsure` (empty = unreviewed). |
| `Notes` | text | Required once the subject rates (reason). |
| `LinkedIn Connections` | url | 1st/2nd-degree LinkedIn People-search URL (`…/search/results/people/?currentCompany=%5B%22{id}%22%5D…`), or empty. **Never invent or rebuild this property.** Never substitute `https://www.linkedin.com/company/.../people/`. |
| `Contacts Captured` | checkbox | **Plugin-only.** Set by the LinkedIn capture extension when it finishes what it can see for this company (including legitimate **zero** contacts). ChatGPT reads it to skip re-asking empty companies; do not set/clear in chat. |
| `Description`, `Website`, `LinkedIn`, `Location`, `Company Size`, `Stage`, `Industries`, `Review Rank` | various | Operator / pack fields. ChatGPT may read for judgment; do not invent. |
| `Company Contacts` | relation → People | Optional; keep in sync when useful. |

Operator loads unscored / proposed companies into this DB after Phase 2. Status is already `3-companies` with waiting-for-pack Notes from Phase 2 confirm; when the pack lands, clear waiting / note pack ready. Phase 3 refuses to invent companies: require existing Companies rows (or an operator “pack ready” note on Status — not still waiting).

## People database

People properties.

| Property | Type | Rules |
|---|---|---|
| `Name` | title | Required. Prefer upsert by **`LinkedIn Profile URL`** when present (plugin + chat); else Name + Company. |
| `Company` | relation → Companies | **Required for company contacts.** Must be the exact Companies page URL for the Select company currently being worked (Fit = `Select`). Never invent page ids. **Exception:** mutuals / connectors captured by the plugin have **no `Company`** (path-only People rows). |
| `Role/Title` | text | `""` if unknown. |
| `LinkedIn Profile URL` | url | Or empty. Stable upsert key when set. |
| `Degree` | select | `1st` / `2nd` (from LinkedIn search badge). Plugin sets; chat may read for ranking. |
| `Notes` | text | **How you know them** (required for people chosen for outreach). Plugin never fills. |
| `Warmth` | select | `Cold` / `Lukewarm` / `Warm` when assessed; empty = unset. Plugin never fills. |
| `Is Hiring Manager` | checkbox | Optional. |
| `Connected To` / `Connected By` | relation → People | Path graph. Connectors `Connected To` company contacts; contacts `Connected By` mutuals. Additive only (grow, don’t replace). |
| `Conversations` | relation → Conversations | Keep linked when a thread exists. **Not** created at scrape. |

**Pursue** (chat “Select” for a person) = non-empty Notes (how you know them) + Warmth set when known. **Skip** = omit creating a row, or note skip in Notes without opening outreach.

## Conversations database

Conversations **Status** options exactly.

| Property | Type | Rules |
|---|---|---|
| `Title` | title | Prefer matching **`Auto Title`**. Direct: `{Recipient} at {company}`. Mutual (Recipient is a connector): `{Recipient} for {Company Contact} at {company}`. Company from nested walk `Recipient`/`Company Contact` → People.`Company` → Companies.`Company Name` (prefer Company Contact when set). |
| `Status` | status | Exactly one value from the list below. Default before send: `To outreach`. |
| `Recipient` | relation → People | The person messaged (upsert key with company via that person’s Company). |
| `Company Contact` | relation → People | Optional; target at the company when Recipient is a connector. |
| `Contact Method` | multi_select | `LinkedIn`, `Email`, and/or `SMS`. |
| `Next Step` | text | Short next action; clear when Complete. |
| `Next Step Date` | date | When a follow-up is dated; clear when Complete. |
| `Notes` | text | Freeform. When Complete, include outcome kind + one–two lines of what happened (see below). |
| `Last Updated` | last_edited_time | System-managed. |

**Operator UX (not ChatGPT write targets):** `Recipient Warmth` (rollup), **`Auto Title`** (formula — hidden; nested relation walk; feed for a Notion Set Title automation that copies into `Title`). No Conversations `Company` / company helper rollups.

One conversation per Recipient (person) for a given company path. Upsert the existing row; do not mint duplicates.

### Status groups

| Group | Statuses | Counts toward active limit? |
|---|---|---|
| To do | `To outreach` | No |
| In progress | `Outreach sent`, `First followup sent`, `Second followup sent`, `Outreach engaged`, `Meeting scheduled`, `Meeting held` | Yes (by company) |
| Complete | `Outreach declined`, `Outreach ignored`, `Outreach went cold`, `Not a good fit`, `Not hiring / No role`, `Introduced to another`, `Interview process started` | No |

### Outcome on Complete

Encode in **Notes** on Complete (the Conversations DB has no separate Outcome Kind property):

```text
outcome_kind: <kind>
reason: <one or two lines>
```

`outcome_kind` values: `loose_connection` | `timing` | `wont_intro` | `soft_no` | `no_reply` | `went_silent` | `not_a_fit` | `not_hiring` | `introduced_elsewhere` | `interview_started` | `other`

| Status | Typical `outcome_kind` |
|---|---|
| `Outreach declined` | `loose_connection`, `timing`, `wont_intro`, `soft_no`, or `other` |
| `Outreach ignored` | `no_reply` |
| `Outreach went cold` | `went_silent` |
| `Not a good fit` | `not_a_fit` |
| `Not hiring / No role` | `not_hiring` |
| `Introduced to another` | `introduced_elsewhere` |
| `Interview process started` | `interview_started` |

## Due board

Query Conversations where Status is In progress, ordered by Next Step Date ascending. Overdue = date before today; due today; missing date = needs a next step now.
