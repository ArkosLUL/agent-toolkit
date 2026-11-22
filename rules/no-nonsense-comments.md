---
name: no-nonsense-comments
description: Code comments default to none. Durable knowledge goes to the project's docs; the only comment left is a one-line hazard warning, with no narration, self-reference or AI-sounding voice.
---

Default to no comment, template and markup comments included: nothing checks a comment against the
code, so it rots. Durable knowledge (facts, rationale, decisions, traps, open gaps) goes into the
project's docs, or the tracker or PR description in a project without docs (never create a docs
tree just for it). Never into a comment, nor as a pointer to the doc.

Allowed only:
- **A hazard warning**, one line, at the exact line where an edit silently breaks something neither
  the code nor common practice shows: an order that must match an external enum, a call that must
  come first for a reason invisible here, a workaround for an upstream bug. It states the fact
  itself; a ticket or spec is cited only alongside it, never in its place.
- License headers and tool directives (lint suppressions, formatter switches).

Banned, however true or useful:
- **Descriptions** of a field, enum value, constant, function or type; data annotations (what an id
  does, where a number came from); section banners; design rationale; commented-out code.
- **Process / change narration** — "see plan", "as discussed", "now also handles X", "switched from
  Y", "step N", "mirrors/ported from X" (provenance of copied logic), etc
- **Self-reference** — "I added", "Claude generated", "AI-suggested".
- **Restating the code** — `// increment counter` above `counter++`; "X has no option Y, so we
  override it here" above the override.
- **Dead context** — references to removed code or earlier iterations.
- **Future-work pointers & bug write-ups** — follow-up tickets/PBIs, "will be handled in X",
  roadmap notes, descriptions of a known bug or shortcoming: the tracker owns those.

A hazard must make sense to someone who checked out this branch with zero knowledge of our session,
and sound like a colleague typed it, not an AI: actually invoke the `use-conversational-language`
skill and follow its conventions — reciting them from memory does not count. Not installed: write
plain prose instead, no dashes and no AI tells.

Bad: `// Overrides default per plan; previously returned null`

Bad: `// Returns empty array for unauthenticated users (see TICKET-1234)`

Good: `// keep in DATA_* order, the core indexes this list by it`

Test before writing any comment: without this line, would the next editor silently break something,
and would a colleague with zero knowledge of our session have written it? Otherwise, no comment.
