# Kinesthetic Marketing Funnel — Lessons & Frameworks 
# (Handoff to Project Porter Coordinator)

## Purpose

This document captures the discipline, philosophy, and architectural 
patterns developed in the Kinesthetic Marketing funnel project 
(kinestheticmarketing.com — AI Visibility Diagnostic + lead-gen 
funnel for local businesses, distributed via QR flyer at Don's 
Garage).

The intent: Project Porter's coordinator chat should review this 
document and decide:

  1. Which workflow rules are worth absorbing into Porter's own workflow
  2. Which voice/philosophy frameworks are universal and should inform 
     Porter's positioning
  3. Which architectural patterns are reusable when Porter's architecture 
     grows
  4. What state-of-project documentation Porter should adopt to mirror 
     this discipline

This document is NOT a directive — Porter has its own scope and 
priorities. This is a lessons-from-a-sister-project briefing.

---

## Section 1: Workflow Discipline

### 1.1 Architect/Executor split
Architect chat (chat session): brainstorming, planning, drafting 
kickoffs, NEVER writes code. Claude Code (separate session): executes 
kickoffs. Hand-off via single fenced markdown blocks containing 
complete, self-contained kickoffs.

### 1.2 Single fenced markdown block per kickoff
Entire kickoff in ONE block, copy-pasteable in one click. Sections 
demarcated with ═══ dividers or ## headers INSIDE the block.

### 1.3 Verification-by-default
Every kickoff has a Final Report section listing what Claude Code must 
prove back. Specific verification: rendered output excerpts, MD5 hashes, 
route audits, test pass/fail.

### 1.4 Two-step closeouts for risky changes
Tactical hygiene first (Step 1), architectural refactor second (Step 2). 
Verify Step 1 clean before shipping Step 2. Risk attribution.

### 1.5 Documentation as forcing function
Required per project: STATE_OF_PROJECT.md, COPY_VOICE.md, 
PROJECT_LESSONS.md, WEBSITE_ARCHITECTURE.md (if applicable), 
PHASE_3_DEPLOY_CHECKLIST.md.

### 1.6 Phase boundaries
Phase 1 = backend / data. Phase 2 = frontend / UI. Phase 2.5/2.6 = 
polish / voice. Phase 3 = deploy. Phase 4+ = scale.

### 1.7 Bold terminal labels before EVERY command
**Mac terminal:** / **VPS terminal:** / **Claude Code:** before EVERY 
command, every time, even when redundant.

### 1.8 Fix mistakes completely on first response
No partial fixes, no permission-asking, no multi-turn refinement.

### 1.9 No suggested stopping points or break language
Never use time-of-day language. User runs the schedule.

### 1.10 One clarifying question max
Pick the most important. Others can wait.

### 1.11 Don't ask permission for routine work
Routine = do it. Non-routine = ask.

### 1.12 Git from commit zero
git init before writing any code. Push to GitHub from day one.

### 1.13 Test infrastructure from Phase 1
tests/ directory in initial scaffolding. Node:test or Vitest. Smoke 
tests per critical surface.

### 1.14 Verify working directory before any kickoff commands
For multi-project setups, kickoffs that touch a specific project must 
verify cwd or relaunch from correct directory before any commands run.

### 1.15 No "placeholder" copy ever ships to code
Routes either redirect, return 404, or have real content. Never ship 
filler.

### 1.16 Branch only when branching solves a real problem
Solo developers on private repos: commit to main. Feature branches only 
when multiple developers coordinate or a refactor needs atomic 
revertability.

### 1.17 Backend status check after every backend kickoff
Tests run against freshly-loaded modules, not the running process. 
Verify backend is still up after kickoffs that touch backend files. 
Use nodemon in dev to avoid stale-process bugs.

### 1.18 Superpowers TDD selectively
USE for patches that introduce new behavior in critical paths 
(email/worker logic, diagnostic engine, variable resolver, anything 
affecting production lead data). SKIP for pure refactors, wiring 
patches, config changes, documentation, file deletions.

---

## Section 2: Voice & Identity Philosophy

### 2.1 The Three-Pillar Brand Philosophy
All future Omar projects converge on: Calibrated Voice + Calibrated 
Design + Calibrated AI. Shared core: taste + leverage, restraint + 
intelligence.

### 2.2 The Two Filmmakers Metaphor
Tier 1: hand-craft. Tier 2: Calibrated Design (taste + leverage). 
Tier 3: AI slop. Claim Tier 2.

### 2.3 The Educate-to-Empower Philosophy
Buyer converts when they understand WHY. Every educational element 
includes 1-2 line "why this matters." Reader empowerment IS the 
conversion mechanism.

### 2.4 The Four Simultaneous Sales Mechanisms
Explicit / Educational / Continuity / Aesthetic. Most funnels run 
mechanism 1 alone. Better funnels run all four. Test new features 
against all four.

### 2.5 Funnel-as-Portfolio Principle
Every visual decision silently demonstrates capability. Restraint as 
confidence. Pre-sells aesthetic upsells without pitching.

### 2.6 Voice profile roster (future productization)
Profile A — "Builder" (Sabri Suby). Profile B — "Surfer" (Frank Kern). 
Profile C — "Strategist" (Dan Kennedy). Profile D — "Storyteller" 
(Gary Halbert). Each = different copy template set.

---

## Section 3: Architectural Patterns

### 3.1 Variable resolver pattern
Variables organized: Lead-level / City-level / Industry-level / 
Agency-level / Source-level. City and industry culture in JSON 
dictionaries with "default" fallback. Single resolver returns flat 
variable map.

### 3.2 City + industry culture dictionaries
Lightweight JSON. 5-10 cultural fields per entry. Used sparingly in 
copy. Stubs for future markets/industries.

### 3.3 Agency-config single source of truth
All "tenant identity" in env vars. Backend reads from env, frontend 
fetches via /api/agency-config. White-labeling = swap .env.

### 3.4 Multi-tenant architecture from day one
If project might be cloned/licensed/productized, build with this in 
mind from initial scaffolding.

### 3.5 Generator-first deterministic builds
For sites with many similar pages: deterministic generators, single 
source of truth, MD5-hash verification.

### 3.6 Architect/executor split as architecture
Two AI instances with different context windows = check-and-balance. 
Kickoff documents are architectural artifacts, not just communication.

---

## Section 4: Open Questions / Still in Flux

- Voice profile productization timing
- Stat re-verification cadence
- Productization flavor (white-label / DFY / SaaS)
- Domain naming (kinestheticmarketing.com long-term)
- Calibrated AI roadmap features

---

## Section 5: Recommended Actions for Porter Coordinator

1. Workflow rules (Section 1) — review each, adopt what fits Porter's 
   scope. Universal.
2. Voice & identity (Section 2) — evaluate fit. The three-pillar 
   philosophy spans all Omar projects.
3. Architectural patterns (Section 3) — adopt selectively.
4. State-of-project documents — recommend Porter adopt the same 
   documentation discipline.
5. Cross-project learning — Porter and future projects should produce 
   similar handoff documents back.

---

## Architect-discipline canon reference

The four-role Calibrated Stack operating model used on the
Kinesthetic project (Director / Architect / Executor / Auditor) is
documented at:

- `calibrated-design-canon/METHODS/AUDITOR_PROTOCOL.md` — Auditor
  role spec
- `calibrated-design-canon/METHODS/AUDITOR_PRIMING_TEMPLATE.md` —
  priming procedure for fresh Auditor chats
- `calibrated-design-canon/METHODS/ARCHITECT_DISCIPLINE.md` —
  Architect-side workflow discipline rules (Patterns 1-5 derived
  from Phase 2.6 retro)

Future cross-project coordinators reading this file should
familiarize themselves with the operating model before spinning up
new Architect sessions on the Kinesthetic project or related
projects (B2B blower door, new construction insulation, etc.). The
model is project-portable; the canon docs apply across all projects
using the Calibrated Stack methodology.

Phase 2.6 retro (worked example of full methodology deployment):
`calibrated-design-canon/RETROSPECTIVES/phase-2.6-kinesthetic.md`.

---

## END OF HANDOFF

Generated: 2026-05-10
Source project: kinesthetic-funnel
For: Project Porter Coordinator chat
