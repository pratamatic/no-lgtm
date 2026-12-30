# GitHub PR Review Posting

Reference for Step 4 optional PR posting of [`no-lgtm`](../SKILL.md). Enforces `SKILL.md` **Boundaries**: require explicit user confirmation of `owner/repo` and numeric PR ID, use only the user's already-configured GitHub CLI/MCP integration, keep credentials/tokens untouched, and never `APPROVE` or merge.

## Review Mode

- Default to a **pending review** (draft visible only to the reviewer so they can inspect the summary box and inline pins and pick Comment / Request changes / Approve in GitHub).
- Submit as a **comment-only review** (`event: "COMMENT"`) only when the user explicitly requests it.
- If the configured CLI/MCP tool accepts a review `body` only at submit time (not while pending), post all inline comments on the pending review and emit the exact ready-to-paste summary body in chat for GitHub's Finish Review box.

## Inline Anchoring (Pin Every Finding to the Diff)

Post every confirmed **PR Review Comment** inline on a valid PR diff hunk. Verify each target `path` and `line`/`start_line` against the PR's actual diff hunks before posting.

- **Direct diff finding**: pin to the exact changed line or multi-line range inside its diff hunk.
- **Indirect / out-of-diff finding**: pin to the closest related diff hunk using this mapping:

| Finding location | Anchor to |
| :--- | :--- |
| `adjacent` (untouched file) | PR diff line calling, wiring, or testing that untouched symbol |
| `Missing from Intent` / missing test | PR diff hunk implementing or wiring that flow (or closest changed test hunk) |
| Unchanged line outside any hunk in a modified file | Nearest related diff hunk in that same file |
| Cross-file / architectural concern | Primary entry point or most representative changed hunk in the PR |

- **Name the actual target on indirect pins**: lead with the real location or missing surface so the author immediately sees why it sits there (e.g., *"Pinned to PR caller — actual issue is at `src/auth/legacy.ts:88`: ..."* or *"Missing from intent (not yet implemented): ..."*).
- **API rejection recovery**: if GitHub rejects a line as outside the diff hunk, snap to the nearest valid diff line in that related hunk (or a file-level comment with `subject_type: "file"` on that changed file if supported) so every finding stays inline instead of spilling into the top review box.
- **Inline comment format**: start with the Step 4 category label (e.g., `**Blocking** — ...`, `**Refactor / Clarity [High-Impact]** — ...`, `**Follow-ups [Ticket]** — ...`) followed by the confirmed 1–2 crisp plain-English sentences.
- **Thread deduplication** *(when PR description/comments were read)*: post standalone inline comments for **net-new** findings, pushbacks on PR-description trade-offs, and falsely-resolved threads (explicitly noting the issue still repros in `HEAD`). When a confirmed finding matches an **open** thread on the same lines, avoid a duplicate standalone comment: omit it if already covered; if adding a new angle, failure trace, or reinforcement, reply in-thread only when immediate posting is explicitly confirmed (GitHub thread replies publish live and cannot be drafted inside a pending review) — otherwise emit the ready-to-paste reply in chat.

## Top Review Body (Priority Highlights + Attribution)

Reserve the top review `body` (GitHub's Finish Review box) strictly for a scannable priority summary and attribution, leaving detailed writeups in the inline threads:

- **Priority highlights**: list `Blocking`, `Missing from Intent`, and `[High-Impact]` items as 1-line bullets pointing to their inline threads, followed by one compact count line for remaining inline comments.
- **No high-priority items**: highlight the top 1–3 open questions or follow-ups, or state that no blocking issues surfaced in the reviewed slices. Keep **No blanket approval** intact (never write `"LGTM"` or `"safe to merge"`).
- **AI–human review duo attribution**: close with a concise 1-line footer acknowledging the review duo. Use the coordinator's human-readable model name (e.g., `assisted by Claude Opus 4.6`) **only when explicitly stated in the runtime/session context** (never guess or emit internal codenames); otherwise keep `assisted by AI`.

```markdown
### Priority Highlights
- **Blocking** — <short summary> (`<file:line>`)
- **Refactor / Clarity [High-Impact]** — <short summary> (`<file:line>`)

Also left <N> question(s) and <M> follow-up(s) inline.

---
*Human-led review assisted by <Model or AI> — AI helped triage & trace callers; I reviewed and confirmed each finding.*
```
