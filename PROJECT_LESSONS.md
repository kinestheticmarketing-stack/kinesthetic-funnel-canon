## Lessons learned during Kinesthetic Marketing Funnel build

## Phase 2.6 lessons (pre-2026-05-12)

### Lesson: "Placeholder" copy in consolidation kickoffs is a trap

When a consolidation kickoff says "build a stub page at /X" or
"minimal placeholder copy", that copy WILL ship to production
unless explicitly scheduled for follow-up redraft.

Calling something a "placeholder" doesn't change the fact that
it lives in production code. The label is a promise to come
back, but the work to come back isn't on any backlog by default.

Rule: any "placeholder" surface in a kickoff must produce a
backlog entry in STATE_OF_PROJECT.md immediately, with priority
relative to deploy. If it's going to ship, it's not a
placeholder, it's a low-quality version of a real surface.

Fix forward: when drafting kickoffs, distinguish:
  - "Stub for routing only — not user-facing" (acceptable to
    leave bland forever, e.g., a 404 page, or /tools before
    any tools exist)
  - "Real surface that needs Sabri voice — drafting later"
    (must be scheduled in backlog, must be done before deploy)
  - "Real surface, drafting now" (full iteration treatment)

Never use "placeholder" without specifying which category it
falls into.

### Lesson: Import production-thinking only when in production

When making decisions about a feature, separate "what does
this need to do in production" from "what does this need to
do for local dev." A blank route in production has SEO
implications. A blank route in local dev has no implications.

Don't add features to a local-dev codebase based on
production-context reasoning. If the feature is only needed
for production, build it when production is the next phase.

### Lesson: Audit before fire, audit again after fix

After a remediation kickoff modifies audited surfaces, the
modified surfaces go BACK through the Auditor for re-verification
before Phase 3 deploy. Audit-fix-audit, not audit-fix-trust.

A new public-facing surface that did not exist when the original
audit ran cannot be added to a remediation kickoff without
separate pre-audit. New > modified, audit-wise — new surfaces
have never been verified at all.

### Lesson: The four-role architecture optimizes for total cost, not chat cost

Architect + Auditor chat cycles are cheap (~$5-15 each). Claude
Code sessions are expensive (~$200-500 each), and retries
multiply the cost.

A FAIL verdict from the Auditor that prevents one Claude Code
retry cycle pays for itself ~80-300x over.

The protocol's audit-before-fire requirement is not ceremony.
It's cost optimization. The chat-level iteration is the cheap
calibration layer that prevents expensive execution-layer errors.

Implication: when the Architect is uncertain whether to flag
Auditor review, default to flagging. The cost of an unnecessary
audit is $5. The cost of a missed audit on a high-stakes kickoff
is $200-1500 plus hours of recovery.

### Lesson: Paste-targets must be self-contained

When the Architect tells the Director "paste this into [Auditor /
Claude Code / etc.]," the message containing that instruction must
include the COMPLETE pasteable artifact within itself. No
instructions to "use the copy from above" or "fill in [PLACEHOLDER]
with content from a prior message." Single-fenced-block discipline
applies to every paste-target, not just kickoffs to Claude Code.

Failure mode: Director scroll-stitches content from multiple parts
of a message, or worse, hunts across messages. Friction the
workflow is supposed to eliminate.

Rule: if the Architect says "paste X to Y," the immediately
following content must be the complete, self-contained X.

### Lesson: Architect-discipline patterns canonized

Phase 2.6 surfaced five recurring Architect-execution failure modes
that warranted explicit workflow discipline rules rather than relying
on Architect self-discipline alone. These are now canonized at
`calibrated-design-canon/METHODS/ARCHITECT_DISCIPLINE.md`:

1. **Paste-target self-containment** — when the Architect instructs
   the Director to paste an artifact into another role's chat, the
   message must include the complete pasteable artifact within
   itself. No scroll-stitching, no placeholder references.

2. **Multi-step chain re-issuance** — when the Architect issues
   multiple steps and step N returns a result requiring resolution,
   the response resolving step N must explicitly re-issue step N+1.
   The Director never carries the bookkeeping burden.

3. **Procedural verification asks** — any Director verification
   request must include numbered steps, exact things to look for,
   success/failure recognition criteria, and the format for reporting
   back. "Verify X" or "spot-check Y" alone is a hand-wave.

4. **Explicit parallel queue** — when the Architect queues parallel
   actions, the response queuing them must include an explicit list
   of what's pending. When any result comes back, the Architect
   restates the queue. Lost queue items are recovered by re-reading
   conversation, not by asking the Director.

5. **Phase-active canon check** — before submitting any new prose
   for review, the Architect explicitly checks the draft against
   canon rules locked WITHIN THE SAME PHASE or session. Phase-active
   rules are exactly where Architect re-violations cluster
   empirically.

Future Kinesthetic Architect sessions should treat these as
operating rules, not aspirational guidance. The canon doc is the
source of truth; this lesson is the pointer.

## Phase 2.6 → Phase 2.7 transition (2026-05-12)

Observations from the PLF #2 "The shortlist." build wave 
(commits 156a5f6 → 37286f4). Captured in the spirit of 
adapt-locally-before-folding-into-canon discipline.

### Lesson: npm test runs from backend/, not repo root

`package.json` lives at `backend/package.json`, not at the 
repo root. Running `npm test` from `~/code/kinesthetic-funnel/` 
returns ENOENT. The correct invocation is:

```
cd ~/code/kinesthetic-funnel/backend && npm test
```

Future kickoffs that include test smoke commands must use 
the correct cwd. Future kickoffs that bundle multiple 
operations (test + git + scp) must `cd` into the right 
directory at the right step.

This is a one-line fix in any kickoff template that 
specifies test commands.

### Lesson: pre-flight before writing kickoffs that touch 
unfamiliar repo state

The PLF #2 build wave burned a full Claude Code execution 
round on a mismatch report because the Architect drafted v1 
of the kickoff against assumed repo state instead of 
verified repo state. Eight mismatches surfaced (file 
existence, test structure, fixture organization, §20 
heading conventions, STATE_OF_PROJECT section names, 
calendar date facts, header-separator divergence, 
non-existent "Locked Decisions" section reference).

For multi-file kickoffs — especially ones touching test 
infrastructure, canon docs, or shared modules — the 
correct sequencing is:

1. Architect drafts a tiny pre-flight kickoff that 
   inventories actual repo state (file listings, section 
   headers, fixture organization, resolver structure)
2. Claude Code executes pre-flight, returns structured 
   mismatch/state report
3. Architect drafts the real kickoff with verified repo 
   state baked in
4. Claude Code executes the real kickoff against known 
   conditions

For single-file kickoffs touching well-known files (e.g., 
adding a new email template alongside existing ones with 
identical patterns), pre-flight is over-engineering.

Litmus test: if the kickoff touches >2 files OR touches 
canon docs OR touches test infrastructure OR uses shared 
modules' API surface in non-trivial ways → pre-flight 
first. Otherwise → direct execution.

### Lesson: canon entry format inconsistencies should be 
flagged but not blocked

When a kickoff specifies a verbatim block for a canon doc 
(COPY_VOICE.md entry, STATE_OF_PROJECT section, etc.) and 
the block's format doesn't perfectly match existing 
convention, locked-copy priority wins. The execution does 
not get blocked on cosmetic format alignment.

In the PLF #2 wave, the new §20 Sagapixel detail entry 
used `Status:` / `Primary source URL:` line-bullets where 
existing entries use `- Stat value:` / `- Source name:` / 
`- Source URL:`. Claude Code preserved the kickoff text 
verbatim and surfaced the format divergence as a flag in 
the Final Report. That was the right call.

Convention drift accumulates as flags for future canon-tidy 
commits. The canon-tidy commit's job is harmonizing 
accumulated format divergences across §20 entries (or 
equivalent). The feature commit's job is shipping the new 
information without blocking on stylistic alignment.

This applies symmetrically to STATE_OF_PROJECT.md and any 
other canon doc where multiple entries follow loosely-shared 
conventions.

### Lesson: belt-and-suspenders patterns for resolver 
dependencies

When a template depends on a new resolver key, include an 
inline fallback that produces correct behavior even if the 
resolver doesn't ship the key.

Example from PLF #2:

```js
const salutation = v.salutation || (v.first_name ? `${v.first_name},` : 'Hey there,');
```

This pattern:
- Decouples template-ship from resolver-ship (template can 
  land before or after resolver update without breakage)
- Allows tests to run in isolation (mocked variables don't 
  need to ship the new key)
- Prevents brittleness across deploy boundaries (legacy 
  callers bypassing the resolver still get correct behavior)
- Makes template logic explicit at the consumption site 
  (reader sees the fallback rule without grepping the 
  resolver)

Pattern is appropriate for templates consuming computed 
keys (salutation, formatted dates, derived strings). Not 
appropriate for raw data keys (city, first_name, score) — 
those should fail-loud if missing, not silently fallback.

Litmus test: if the resolver-computed value has a sensible 
default that doesn't lie to the reader → fallback is 
appropriate. If the absence of the value signals a real 
data problem → no fallback, let it fail visibly.

### Lesson: Kickoff template case-alignment discipline

When a kickoff specifies both LOCKED CONTENT (verbatim copy 
to be shipped) AND TEST ASSERTIONS for that content, the 
assertion strings must be case-aligned with the actual 
locked content. The PLF #4 build surfaced two cases where 
the Architect's kickoff specified test assertions with 
different capitalization than the locked copy:

- Test assertion: "Half on start, half on Day 45" 
  (capital H)
  Actual locked copy: "Payment structure is half on start, 
  half on Day 45" (lowercase h — mid-sentence)
- Test assertion: "no email gate at the front door, no 
  salesman behind it" (lowercase n)
  Actual locked copy: "No email gate at the front door, 
  no salesman behind it" (capital N — P.S. is structured 
  with hard-stop bridge "The thread stays open." preceding 
  the canonical phrase, which makes the phrase sentence-
  initial)

Both were caught by Claude Code, which adapted assertions 
to case-insensitive regex and flagged the divergence per 
lesson #3 (flag, don't block). The kickoff-side fix: when 
specifying test assertions in a build kickoff, the 
Architect must verify that the assertion string matches 
the LOCKED CONTENT's actual capitalization (which depends 
on sentence position in the rendered copy).

Litmus test: before submitting a build kickoff that has 
test-assertion strings tied to locked content, mentally 
render the locked content's surrounding sentence structure 
to confirm the assertion string capitalization matches.

### Lesson: Auditor cycle compresses ship time — 3 data points confirmed

Working hypothesis confirmed across the three Auditor-
mediated PLF builds (PLF #2, PLF #3, PLF #4):

- PLF #2: v1 PASS-WITH-FLAGS → v2 PASS. 2 Director 
  adjudications applied.
- PLF #3: v1 PASS-WITH-FLAGS → v2 PASS. 7 Director 
  adjudications applied. K4 adaptive framing wiring 
  introduced.
- PLF #4: v1 PASS-WITH-FLAGS → v1.1 (Architect self-fix) 
  → v1.2 PASS. 4 Director adjudications + 1 Architect 
  self-applied em-dash fix.

All three surfaces shipped clean through Auditor cycle 
with no production rework cycles downstream. Build kickoffs 
all landed in single waves (no second-cycle build fixes 
needed).

The pattern: Auditor adds 1-2 turns per surface but 
eliminates 0-3 production rework cycles downstream. Net 
cycle compression is real on copy-heavy customer-facing 
surfaces where falsifiability concerns concentrate.

Application: for ALL future customer-facing copy surfaces 
(homepage, sales letter, additional PLF sequences, lead 
magnets), route the copy through Auditor cycle before 
locking. The cost is bounded (1-2 turns of Auditor 
adjudication); the benefit is compounding (caught 
falsifiability concentration points stay caught, 
voice register drift gets corrected before production).

Surfaces this lesson applies to:
- Customer-facing email copy
- Sales letters
- Homepage / landing page copy
- Anything with falsifiability concentration (specific 
  numbers, guarantee claims, time predictions, refund 
  conditions)
- Anything with adaptive framing (multiple band variants)

Surfaces this lesson does NOT apply to:
- Internal documentation (README, AGENT_ARCHITECTURE.md, 
  PROJECT_LESSONS.md itself, etc.)
- Code-only changes (test fixtures, resolver wiring, schema 
  changes)
- One-line copy edits within already-audited surfaces
