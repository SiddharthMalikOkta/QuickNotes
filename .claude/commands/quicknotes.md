---
description: Pull Gong call data for one or more accounts and create formatted meeting notes in Google Drive
---

**Usage patterns:**
- `/quicknotes Acme Corp` — today's note for one account
- `/quicknotes Acme Corp, Beta Inc` — today's notes for multiple accounts
- `/quicknotes 2026-07-15 Acme Corp` — note for a specific date
- `/quicknotes 2026-07-15 Acme Corp, Beta Inc` — specific date, multiple accounts

**Input:** $ARGUMENTS

---

**Step 1 — Parse the input**

From `$ARGUMENTS`, extract:
- **Date**: If a date is provided (YYYY-MM-DD, or natural language like "yesterday", "last Monday"), use it. If no date is given, default to today. Convert to `fromDateTime` (start of day UTC) and `toDateTime` (end of day UTC).
- **Accounts**: One or more comma-separated account names. Strip the date prefix if present.

**Step 2 — Pull Gong data for each account**

For each account, call `gong-ask_account` with:
- `crmAccount`: the account name
- `fromDateTime` / `toDateTime`: the parsed date range
- `question`: "What was the name of the most recent call during this period? What was discussed or demoed? What was the customer's reaction? Were there open questions, stated requirements, or timeline mentions? Use the customer's exact words for any timeline, requirement, or concern."

If the account is not found or no calls exist in the date range, tell the user and skip that account.

**Step 3 — Format the note**

Using the Gong data, produce the note below. Output only the note — no intro, no commentary, no metadata.

---

// Sid MM/DD/YYYY //

[Meeting Invite Name]

[One paragraph, 150-200 words. Focus on: what was discussed or demoed, what pain points were addressed, and the customer's feedback or reaction. Write in your own words — do not quote the customer in this paragraph. If no clear date exists in the transcript, use [DATE]. Only if the customer explicitly states that Okta meets all of their requirements, end the paragraph with: "This is a technical fit."]

Customer Timeline:
[Customer's exact words about their timeline. Omit this section entirely if no timeline was mentioned.]

Follow Up:
[Next steps and relevant insights. Use the customer's exact words for any dates or deadlines.]

---

**Voice rules — strictly enforced:**
- First person. Write like a Slack message from a senior SE — not an email, not a report.
- Do not narrate chronologically; lead with what mattered most.
- Never open with "I joined the call" or any variation of that.
- No filler, no hedging.
- Banned words: delve, leverage, robust, overall, importantly, it's worth noting, key takeaway, in conclusion.
- Use the customer's exact words for any timeline, requirement, or concern. Do not paraphrase, soften, or infer. If something is ambiguous, leave it out.

**Step 4 — Create a Google Doc**

1. Authenticate with Google if not already done (use the Google MCP tool).
2. Find or create a folder named `QuickNotes` in Google Drive (search for it first; only create if it doesn't exist). Use the folder's ID for the next step.
3. Create a single Google Doc titled: `QN-YYYY/MM/DD` (e.g. `QN-2026/07/27`), placed inside the `QuickNotes` folder.
4. If multiple accounts were requested, concatenate all formatted notes into the same document, separated by a horizontal rule (`---`).
5. Return the document link to the user.
