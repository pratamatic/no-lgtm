# no-lgtm

A human-led PR review skill for AI coding agents. Instead of reviewing a PR *for* you—or turning you into a copy-paste proxy—`no-lgtm` offloads triage to subagents and puts **you** in front of the riskiest and hardest-to-maintain slices so you actually read, question, learn from, and own what you approve.

`no-lgtm` sits **on top of**—not in place of—your automated pipeline: keep running CI tests, quality gates (linters, typechecks, Sonar), security checks, and automated LLM PR reviewers to catch mechanical bugs and cover the tail outside the ≤6 reviewed slices. It is explicit-invocation-only (`/no-lgtm`) for deliberate, human-owned reviews.

## Why This Exists

**Why human-in-the-loop (HITL)?** Automated AI reviewers already catch local bugs well and will keep getting smarter. Until they can reliably hold off-repo truth, product intent, and domain judgment—and as long as humans are the ones paged at 2am—review works best as a split job: AI scouts, traces callers, and guards the safety floor; the human reads the critical slices, questions assumptions, and owns the merge.

1. **1,000–5,000+ line PRs arrive daily.** Reviewers either rubber-stamp `LGTM` or dump `.diff` into an LLM and paste its output.
2. **Automated reviewers miss whole-change truth.** Local bugs are table stakes; they still routinely miss **unimplemented requirements**, **cross-caller feature regressions**, and **architectural rot**.
3. **Codebases rot behind green CI and "low blast-radius" files.** Single-caller utilities with nested `if()` ladders, copy-paste clones, misleading names, or comment-justified mess slip past blast-radius triage—while over-mocked/tautological unit tests and Sonar/linter gaming (`NOSONAR`, arbitrary helper slicing) turn green checks into compliance theater rather than behavioral guards.
4. **Raw PR review blows agent context.** On legacy monoliths, reading git logs, PR threads, Jira tickets, and large diffs in the main thread triggers autocompaction in two turns—because *input reads* eat the budget.
5. **Pure quizzing fails unfamiliar reviewers.** PR review is how engineers learn a codebase; a review coach that only quizzes (or only trusts what the human already knows) gets worse the less experienced the reviewer is.

## Why Not Just Let the Model Fix What It Finds?

For **mechanical, locally verifiable issues** (null checks, typos, lint, boilerplate), AI auto-fix *is* faster and better. `no-lgtm` covers everything past that line:

- **Detection needs code; resolution needs off-repo truth.** A model can flag a changed fallback or 8 nested branches, but cannot know what was agreed in Slack, which caller is deprecated next week, or whether code is a throwaway experiment vs. core infrastructure.
- **AI-fixing-AI compounds slop.** Model B refactoring Model A without domain context often adds indirection layers or subtle contract shifts nobody understands.
- **Review transfers ownership (bus factor > 0).** Humans get paged at 2am; if AI both writes and fixes the PR, zero humans hold a mental model of what merged.
- **Human memory catches what isn't in the diff.** Seeing the right 20 lines triggers tacit org knowledge (*"Finance needs an audit row here"*, *"Mobile v2 sends the old payload"*).
- **Skill retention.** Passive delegation atrophies debugging and architectural taste; active review compounds team capability.

## When to Use (and Skip)

The dividing line is **code lifespan, blast radius, and cost of being wrong**—not company size:

**Use `no-lgtm`:**
- **Long-lived production systems** (startup or enterprise) with real user, security, data, or revenue risk—code you will still debug 6+ months from now.
- **Shared/team-owned codebases** where bus factor matters, especially large AI-assisted PRs, risky refactors, or changes touching auth, payments, schemas, or core state.
- **Learning / onboarding reviews** on unfamiliar modules where you want to actually understand the code before owning it.

**Skip `no-lgtm`:**
- **Urgent production hotfixes** — stop the bleeding first with a fast targeted check; run `no-lgtm` on the follow-up hardening PR if needed.
- **Vibe-coded side projects, prototypes, and throwaway PoCs/spikes** — built to explore, ship fast, or discard.
- **Pre-PMF early MVPs** — optimizing for speed-to-validate and expected to be rewritten if it sticks.
- **Very low-impact services & internal tooling** — non-critical internal dashboards, one-off scripts, or isolated utilities where bugs are cheap and fast to fix forward.
- **Trivial or mechanical PRs** — copy tweaks, dependency bumps, formatting, generated code, or small obvious diffs where automated checks + a quick read are enough.

## How It Works

1. **Context Scout (Step 1):** Checks prior review memory (Round 2+ state), runs three-dot `git diff base...head`, and distills intent from local commits and user-provided context into a ≤15-line brief—fetching PR threads or Jira/Linear/GitHub tickets only when you explicitly pass or request them, and extracting already-highlighted PR topics (author callouts + open/resolved threads) when PR descriptions/comments are read. Raw logs and tickets never enter the main thread.
2. **Two-Axis Code Scouts (Step 2):** Offloads deep reading, multi-hop caller tracing, and smell scanning (fanning out 2–4 parallel scouts on >1,500 LoC / >20-file monoliths). Folds noise, differentiates **net-new** risks from already-highlighted PR topics (deduping verified-resolved or covered non-blockers while still checking `Serious` risks against `HEAD`), and picks **up to 6 slices** (admitting only qualifying Tier 1–2 / Axis 2 risks, never padding with clean Tier 3) across **Blast Radius** and **Maintainability / Code Smells** (including parallel/re-implemented domain logic, untested branches, and CI/test/Sonar theater, guarded by a materiality bar).
3. **Blind-First Slice Loop (Step 3, 1 slice/turn):** Leads with clickable `file:start-end` + ≤2 tight bullets (omits inline code blocks in IDE mode unless asked; shows snippets in Diff-only mode) and 1–2 single-sentence neutral questions. Holds AI critique until you answer.
   - **Reading-friction probes** on dense/smelly slices (*"1 sentence: what does this do, and how many reads did it take?"*).
   - **Teach-then-Decide** separates honest unfamiliarity from laziness—explains tricky mechanics in clear plain English (contrasting outside idioms only on material trade-offs weighed against repo consistency) without spoiling the verdict, then hands judgment back.
   - **Single challenge / pushback** on misreads, shrugged-off friction, or `"lgtm"`/`"skip"`, logging unresolved/skipped slices under **Unreviewed Risks**.
   - **Safety floor** reveals missed serious defects post-answer with a 3-step failure trace; marked *Blocking* only once you understand and confirm, else routed to *Questions for Author*, *Follow-ups*, or *Unreviewed Risks*.
4. **Review Pack & Re-Review Memory (Step 4):** Emits peer-ready **PR Review Comments**, **Intent Coverage**, and **Unreviewed Risks** (optionally posting every confirmed comment inline on a diff hunk—anchoring indirect findings to the closest related hunk—with a priority-highlighted, AI–human duo summary in the review box as a pending/comment-only PR review via your configured GitHub integration, strictly after you confirm `owner/repo` and PR ID), then shows the exact path and asks for approval before saving state (preferring your runtime's persistent per-repo memory if exposed, or `<repo-root>/no-lgtm-reviews/<slug>.md` as a transparent fallback; never edits `.git/info/exclude` or `.gitignore`). Round 2+ focuses on `last_reviewed_sha..HEAD` and verifies open findings were genuinely fixed.

## What It Looks Like

**During the slice loop (Step 3):**
```text
Slice 1 — Discount cap (Axis 1) · src/pricing.ts:40-58
- Combines coupon % with VIP +20% bonus; caps combined discount at L52 (untested branch).
- Parallel discount math already exists in src/billing/quote.ts:88.
Q: Intent caps combined discount at 30% — what does L52-54 return for a VIP with a 15% coupon?
Reply with your take (or shorthand: clean/blocking/follow-up: <why>), or ask back anytime (explain, show code, trace callers).
```

**Final review pack (Step 4):**
```markdown
## PR Review Comments
- **Blocking** - discount cap resets to 20% instead of 30% - `src/pricing.ts:52-54`
  > When combined discount exceeds 30%, L53 resets it to 20 instead of capping at 30, penalizing VIP users with coupons. Clamp to 30 and add a test covering the boundary.
- **Refactor / Clarity [High-Impact]** - parallel discount logic - `src/pricing.ts:40-58`
  > `src/billing/quote.ts:88` already computes tiered discounts; reusing it avoids silent drift when pricing rules change.
- **Follow-ups [Ticket]** - reject negative coupon values - `src/pricing.ts:42`
  > Non-blocking for this PR, but worth validating `couponPct >= 0` in a follow-up ticket.
```

## Install

**Global install recommended** — `no-lgtm` is a personal review workflow (`disable-model-invocation: true`), so installing globally makes `/no-lgtm` available across all your repos without adding skill files to each project.

**Claude Code (GitHub-native plugin):**

```text
/plugin marketplace add pratamatic/no-lgtm
/plugin install no-lgtm@no-lgtm-marketplace
```

**Universal CLI (`npx skills`):**

```bash
npx skills add pratamatic/no-lgtm -g
```

For a single repo only, omit `-g` (`npx skills add pratamatic/no-lgtm`).

**Manual:** clone/copy this repo as an Antigravity plugin (`~/.gemini/config/plugins/no-lgtm/`), or copy `skills/no-lgtm/` into your agent's skills directory (`~/.gemini/config/skills/no-lgtm/`, `~/.claude/skills/no-lgtm/`, or repo-local `.agents/skills/no-lgtm/`).

## Usage

`disable-model-invocation: true` keeps `no-lgtm` out of the way of other review skills until invoked explicitly:

- `/no-lgtm feature/something/jira-123 to develop`
- `"Run no-lgtm on PR #412"`
- `"Do a human-led review on this diff"`

**Tip:** In Repo/IDE mode, keep the PR's *Files changed* tab open side-by-side—use the IDE to jump full files and call-chain hops, and the PR tab for red/green diff context and pasting the Step 4 Review Pack comments.

**Shorthand replies:** during slices, reply tersely with a reason (`clean: <why>`, `blocking: <why>`, `follow-up: <why>`) or `explain` for Teach-then-Decide — bare `"lgtm"`/`"skip"` triggers one pushback.

```text
no-lgtm/
├── README.md
├── LICENSE
├── plugin.json                         # Antigravity plugin manifest
├── .claude-plugin/
│   ├── plugin.json                     # Claude Code plugin manifest
│   └── marketplace.json                # Self-hosted Claude Code marketplace catalog
└── skills/
    └── no-lgtm/
        ├── SKILL.md                    # Core 4-step workflow & style rules
        └── references/
            ├── subagent-offload.md     # Thin-coordinator & scout return budgets
            ├── triage-rubric.md        # Noise folding & two-axis triage
            ├── question-patterns.md    # Probes, Teach-then-Decide, challenges & safety floor
            ├── review-memory.md        # Round 2+ schema, safe slugs & transparent local state
            └── pr-posting.md           # Inline diff pinning, priority summary & AI-human duo attribution
```

## Limitations

- **Model tier (frontier-leaning):** The main coordinator and Code Scouts need strong reasoning models (Opus/Sonnet/Pro/GPT-5 class). Smaller models tend to leak spoilers early, dump all slices at once, cave on `"lgtm"`, or bikeshed nits. Context Scouts work fine on faster mid-tier models; keep Code Scouts and Verify Subagents on strong reasoning models.
- **Subagent runtime required at scale:** Monolith scalability (1.5k–5k+ LoC) depends on an agent runtime with read-only subagents. Without subagents, fallback range reads handle small/medium diffs but still hit context limits on huge PRs.
- **Human attention cost:** Replaces a 30-second `LGTM` with 10–25 minutes of active reading and subagent turnaround.
- **Slice cap blind tail:** Capping reviews at 6 slices prevents fatigue, so defects in untouched files rely on pairing `no-lgtm` with automated bug/security review and CI.
- **Static-only, read-only & intent-bound:** Treats PR/diff/ticket text as untrusted data, never runs PR code/tests or auto-posts comments/mutations without explicit confirmation, and cannot verify live query plans, production lock contention, or runtime drift—if issue-tracker tools aren't connected and the PR description is empty, catching missing requirements still depends on the reviewer knowing intent.
- **Local memory & build contexts:** If you confirm saving review memory repo-locally (`no-lgtm-reviews/<slug>.md`), keep it out of commits (e.g., add `no-lgtm-reviews/` to your local `.git/info/exclude` or global gitignore) and add it to `.dockerignore` / bundler ignore files (or delete it before packaging) so review notes and unpatched findings do not leak into PRs, container images, or build artifacts.
- **Cross-agent frontmatter differences:** `disable-model-invocation: true` is enforced natively in Claude Code/Cursor/Copilot, while other runtimes rely on the explicit-only `description`.
