# Companies pack schema

Offline scored companies live as rows in the subject’s Notion **Companies** database after Phase 2. ChatGPT **reads** those rows; it does not invent companies or construct opaque URL fields.

Do not duplicate this schema in phase files. Reference this page and fetch **Notion state schema**: https://raw.githubusercontent.com/mpetrovich/Fewer-public/main/notion-state-schema.md

## Row fields ChatGPT may rely on

| Notion property | Rules |
|---|---|
| `Company Name` | Display name (title). |
| `Company ID` | Opaque stable globally unique id from the company sourcing pipeline. Upsert ratings by this key when present. Do not assume how it is generated. |
| `LinkedIn Connections` | LinkedIn **People search** URL for the user’s **1st- and 2nd-degree** connections at this company (`…/search/results/people/?currentCompany=%5B%22{id}%22%5D…`), or empty if the pack could not supply one. Constructed offline by the company source pipeline — treat the property as opaque. **Never invent or rebuild this property in chat.** When present, give it to the user as a one-click link (especially in Phase 4). For any other company people lookup (including cold contact), use the same People-search `currentCompany` shape — **never** `https://www.linkedin.com/company/.../people/`. |
| `Contacts Captured` | Checkbox set **only** by the LinkedIn capture extension when it finishes visible results for that company (including zero). ChatGPT reads it; do not set in chat. |
| `Description`, `Website`, `LinkedIn`, `Location`, `Company Size`, `Stage`, `Industries`, `Review Rank` | Operator / pack context. ChatGPT may use them for presentation and judgment. |

Subject ratings (**Select** / **Reject** / **Unsure** + reason) are written on the same Companies rows as **Fit** + **Notes** per **Notion state schema**. Notion `Fit` options are `Select` / `Reject` / `Unsure` (empty = unreviewed).
