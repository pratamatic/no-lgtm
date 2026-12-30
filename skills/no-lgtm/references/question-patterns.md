# Question, Learning Scaffold & Challenge Patterns

Reference for Step 3 of [`no-lgtm`](../SKILL.md).

## Slice Question Classes

Ask **1–2 single-sentence, neutral questions max** per slice (avoid multi-part compound questions), anchored to `file:line`, symbol, or intent bullet, without telegraphing the AI's conclusion.

| Class | Neutral Pattern |
| :--- | :--- |
| **Missing implementation** | "Intent needs [X]. Where does this handle [case Y], or is it missing?" |
| **Caller breakage** | "`symbol()` changed [param/return/default]; feeds [Caller A, B]. Which callers shift or break?" |
| **Refactor side-effect** | "L[M–N] looks like a refactor, except [branch/fallback] changed. Intentional or regression?" |
| **Domain & data invariant** | "Existing records / in-flight requests when [field/state] is [null / legacy / retried] — what happens?" |
| **Comprehension & friction** *(dense/smelly)* | "In 1 sentence, what does L[M–N] do — and honestly, how many reads did it take?" |
| **Ownership hotseat** *(Axis 2)* | "Case N+1 lands next sprint or this pages at 2am — merge as-is, or what needs refactoring?" |
| **Adjacent / pre-existing** *(untouched file)* | "Pre-existing `symbol()` at L[M–N] (exercised by this PR's test/caller) handles [case] via [behavior] — risk here, and if so, block this PR or track in a follow-up?" |

Use comprehension/friction probes only on dense, convoluted, or smelly code.

## Teach-then-Decide (Unfamiliar Mechanics)

Unfamiliarity is a learning opportunity, distinct from rubber-stamping:

- **Slice 1 ask-back cue** *(once per session, omitted on Slices 2+)*:
  *"Reply with your take (or shorthand: `clean`/`blocking`/`follow-up: <why>`), or ask back anytime (`explain`, `show code`, `trace callers`)."*
- **Proactive invite** (1-line footer on non-obvious mechanics like concurrency, DB locking, auth/crypto, legacy hooks):
  *"Need a quick breakdown of how `[mechanism]` works and what to check here before judging?"*
- **When asked (or on a conceptual gap)**:
  1. Explain how `[mechanism]` works in this stack and **2–4 key considerations** in clear plain English (without spoiling the verdict or writing the comment). Contrast an idiomatic alternative outside the repo only when a material trade-off applies on this slice (e.g., serialization, safety, ergonomics), weighed against repo consistency rather than dogma.
  2. Hand judgment back: *"With that context, what stands out on L[M–N] — anything missing or fragile?"*

## Answer Challenges & Pushback (Max 1 Follow-up per Slice)

- **Misread**: *"L[N] actually does [Y], not [X]. Tripped you up in review — clear enough to merge, or simplify?"* (If it hides a `Serious` defect, skip this challenge and handle in **Safety Floor** below.)
- **Admitted friction** ("took 2–3 reads", "messy, probably fine"): *"Multiple passes on 25 lines while focused. What should the author simplify before approval?"*
- **Rubber-stamp / skip** (bare "lgtm", "looks good", "clean", "skip" with no rationale — accept terse shorthand with a concrete reason like `clean: <why>`, `blocking: <why>`, or `follow-up: <why>` directly):
  - *"Before skipping: 1 sentence on L[M–N] (or trace L[N] for [edge input])."*
  - *"Quick check before skipping: `[CallerName]` expects [old contract]. Still compatible?"*

After one follow-up, accept immediately and log any skipped/unresolved risk under **Unreviewed Risks**.

## Safety Floor (Post-Answer Serious Defects)

Prevent reviewer unfamiliarity from silently dropping P0 bugs without turning them into a proxy:

1. Reveal missed `Serious` findings on this slice via a **3-step failure trace** (input/state → L[N] behavior → broken outcome). If triggered by a misread, fold the exact line correction into step 2 of the trace instead of spending a separate challenge turn.
2. Ask for a quick disposition: *"Does that failure path make sense — **Blocking**, **Question**, **Follow-up**, or **Skip (Unreviewed Risk)**?"*
3. Mark *Blocking* only once confirmed; route unconfirmed, deferred, or skipped items to *Questions for Author*, *Follow-ups*, or *Unreviewed Risks*. Once answered, accept immediately and advance without further pushback.

## Existing PR Threads & Author Callouts

When Step 1 read the PR description or existing comments:

- **Blind-first**: keep the slice prompt neutral — a header tag like `(open PR thread)` or `(PR desc)` is fine, while holding the other reviewer's verdict or author rationale until the human responds.
- **Post-answer disclosure**: after the human answers, briefly name the matching PR topic (`PR description` callout or `human`/`bot` thread, `open` vs `resolved`, and whether `HEAD` actually fixes it) so they pick the disposition: **already covered (omit)**, **reinforce / add new angle**, **push back on stated trade-off**, or **reopen (still repros in `HEAD`)**.
