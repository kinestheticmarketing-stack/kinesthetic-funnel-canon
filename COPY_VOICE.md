# COPY_VOICE.md

The Phase 2.6 voice canon for Kinesthetic Marketing. Read this before
writing or editing any user-facing copy on this project.

---

## 1. Voice Identity

The register is **Sabri Suby** — declarative, builder-tone, industry-BS-calling, working-class.

This is not corporate SaaS voice. Not playful startup. Not academic.
Read the Sabri sales letters and Russell Brunson's "DotCom Secrets"
prospecting copy for the cadence. Short paragraphs. Hard stops. The
prose punches.

Acceptable adjacent voices for future expansion (see §16): Frank Kern,
Dan Kennedy, Gary Halbert. Each gets its own dictionary if/when used.

**Tone tells:**
- Sentences end with a period — not a flourish
- Authority comes from specificity, never from confidence
- The reader is a peer, not a subordinate
- We name the thing the customer is too polite to name
- We acknowledge the franchise, the lowball bidder, the
  shop down the street that markets but doesn't deliver
- We don't apologize, hedge, or "feel" — we say what's true

**Tone tells to AVOID:**
- "Imagine if..." — too soft
- "We're passionate about..." — disqualifying
- "Together we'll..." — too kumbaya
- Exclamation points — feels desperate
- Em-dash overuse where a period would do (see §3)

---

## 2. Banned Phrases

These phrases never ship in user-facing copy on this project:

- "no fluff"
- "no BS" / "no nonsense" (over-used by competitors)
- "world-class"
- "best-in-class"
- "synergy"
- "leverage" as a verb in marketing context
- "premier provider of"
- "industry-leading"
- "cutting-edge"
- "revolutionary"
- "game-changing"
- "We're so excited..." anything

If a sentence reads like LinkedIn, rewrite it.

**Meta-use exception:** Banned phrases may appear in user-facing copy
ONLY as explicit negative examples (quoted, attributed as
what-not-to-do, e.g., "not the 'premier provider of residential
solutions' version"). Direct claims using these phrases remain banned.

---

## 3. Em-Dash Policy

Em-dashes are a known AI tell. Anyone who's read this many AI-generated
emails recognizes the pattern. We use them anyway, deliberately:

- For asides and conversational interjections — like this — that
  break rhythm
- For the parenthetical-but-emphasized aside that a comma would soften
- For the "and here's the thing —" beat before a punch

Use sparingly. Roughly 2-4 per email body. More than that, the
text reads as either AI-generated or as written by someone who
doesn't know how punctuation works.

**Scope definition:** "Body" for em-dash counting means the main
argumentative prose of an email — the educational beats between the
H1/preheader and the signature. The following blocks have separate
em-dash budgets and do NOT count toward the main body limit:

- Signature line ("— ${founder_name}" or similar sign-off) — the
  em-dash here is structural formatting, not a stylistic choice
- P.S. block (everything from "P.S." onward) — has its own discrete
  rhythm budget per DR copywriting convention
- H2 headings that mark structural transitions (e.g., "Tomorrow —
  Part 2") — em-dashes in H2s serve a different rhythmic function
  than body em-dashes

Recommended limit per ancillary block: 0-1 em-dash, never more than
2. The main body remains the strict 2-4 zone where em-dash overuse
signals AI authorship.

Why this scoping: the "2-4 per email body" rule exists to prevent
em-dash-as-AI-tell in the main educational prose where readers
consciously evaluate writing quality. Signatures and P.S. blocks are
read with different expectations (structural / postscript), and
counting them toward the body budget penalizes conventional
formatting.

When in doubt, choose a period. Periods read decisive. Em-dashes
read aside.

---

## 4. Variable Inventory

All variables resolved by `backend/lib/variable-resolver.js`'s
`getVariables(lead, source_param)`. Templates use `${var_name}`.

**LEAD-LEVEL** (from lead record + diagnostic data):
- `business_name` — the lead's business
- `industry` — full industry string ("insulation contractors")
- `industry_singular` — singular ("insulation contractor")
- `city` — the lead's city
- `score` — the score_total (0-100)
- `user_email`
- `first_name` — extracted from email local-part; null if uncertain
- `meta_description_length` — pulled from crawler finding
- `domain_age_months` — raw integer
- `domain_age_formatted` — humanized ("less than a month old", "5 years old")
- `typical_customer_query` — derived per industry+city
- `typical_ai_question` — derived per industry+city
- `typical_service` — per industry
- `competitor_archetype` — alias for industry_villain

**CITY-LEVEL** (from `backend/config/city-culture.json`):
- `city_scene_archetype`
- `city_local_pride`
- `city_weather_pain`
- `city_local_complaint`
- `city_casual_food`
- `city_geographic_marker`

**INDUSTRY-LEVEL** (from `backend/config/industry-culture.json`):
- `industry_villain`
- `industry_common_complaint`
- `industry_typical_pain`
- `industry_trade_pride`
- `industry_shop_archetype`
- `industry_shoptalk`

**AGENCY-LEVEL** (from env vars — white-label hot-swappable):
- `agency_name` (env: `AGENCY_NAME`)
- `founder_name` (env: `FOUNDER_NAME`)
- `agency_url` (env: `AGENCY_URL`)
- `agency_metro` (env: `AGENCY_METRO`)
- `agency_phone` (env: `AGENCY_PHONE`, optional)

**SOURCE-LEVEL** (from URL param):
- `footer_source` — resolved label per `SOURCE_LABELS` map

**RANDOMIZED** (per render, deterministic-by-lead):
- `random_local_industry` — used for "imagine being a plumber/electrician/etc."

---

## 5. City Culture Dictionary

File: `backend/config/city-culture.json`

Populated:
- **Denver** (full)
- **Phoenix** (full, populated for future market expansion)

Stubbed (TODOs):
- Austin
- Tampa

Default fallback row exists for any city not in the dictionary.

When a new market opens (e.g., Salt Lake City), add a key with all
6 fields to this JSON. No code change required.

---

## 6. Industry Culture Dictionary

File: `backend/config/industry-culture.json`

Populated:
- `insulation_contractor`
- `plumber`
- `hvac_contractor`
- `roofing_contractor`
- `auto_repair`

Stubbed (TODOs — fill before targeting these verticals):
- `dentist`
- `restaurant`
- `cleaning_service`
- `landscaping`

Default fallback row exists.

Industry key normalization: `normalizeIndustryKey()` in the resolver
lowercases + underscore-ifies + strips plurals. "Insulation Contractors"
→ `insulation_contractor`. "auto repair shop" → `auto_repair_shop` →
falls back to `auto_repair` via progressive token-stripping.

---

## 7. Agency-Level Config Variables

Set in `backend/.env` (and `frontend/.env` for frontend-side equivalents
prefixed `VITE_`).

When this codebase becomes a portable license (see §16's productization
path), white-label tenants get their own `.env` files with their own
agency identity. Zero code changes required.

**Backend env vars:**
```
AGENCY_NAME=Kinesthetic Marketing
FOUNDER_NAME=Omar
AGENCY_URL=kinestheticmarketing.com
AGENCY_METRO=Denver
AGENCY_PHONE=
```

**Frontend env vars (Vite-inlined at build):**
```
VITE_AGENCY_NAME=Kinesthetic Marketing
VITE_FOUNDER_NAME=Omar
VITE_AGENCY_URL=kinestheticmarketing.com
VITE_AGENCY_METRO=Denver
```

Frontend reads these via `frontend/src/lib/agency.ts`.

---

## 8. Industry Example Discipline

In any single email or landing page, ROTATE which industry archetype
you reach for. Don't lean on insulation contractors three times in
the same email. Don't lean on plumbers in every PLF email.

Pull from the `industry-culture.json` dictionary. Use the
`industry_shop_archetype` and `industry_villain` fields. Cycle.

If a piece of copy is industry-agnostic, use `random_local_industry`
to vary which trade gets named in any given example sentence.

---

## 9. Cultural Color Discipline

Maximum **1-2 cultural references** per surface. References include:
- Local food ("green chile")
- Geographic markers ("the front range")
- Weather ("snow that hits sideways in March")
- Local complaints ("Texas plates clogging I-25")

More than 2 in a single email = the prose starts to feel forced. The
tells get loud. Pick the one or two that earn their place by serving
a specific point in that exact piece.

---

## 10. Loss Framing Rules

When framing what's at stake, use:

- **Possessive language.** "YOUR customers" not "the customers." 
  "YOUR phone" not "the phone." Make ownership visible.
- **Present tense.** "Your competitor's name comes up" — happening 
  right now, not someday. Not "could come up." Comes up.
- **Named consequence.** "The phone rings. You don't get the call. 
  You don't even know the call happened." Specific. Visible. The 
  reader can see it.

Bad loss framing: "You might be missing out on potential customers."
Good loss framing: "Right now, somewhere in Denver, a customer is asking ChatGPT to recommend a plumber. The AI gave them two names. Yours wasn't one. The customer is calling someone else right now."

---

## 11. Compound Loss Framing

The total cost-of-inaction lives across MULTIPLE stabs throughout an
email or landing page — never ALL in the closer.

Pattern:
- Hero: name the cost in one line ("AI mentions one. Maybe two.")
- Mid-body: name the failure mode ("the lead never reached you")
- Pre-CTA: name the comparison cost ("everyone NOT on the list 
  doesn't exist")

Each stab is a single sentence. They compound by repetition, not by
volume. If you stack the loss into one paragraph, the reader skims it
and discounts it. Spread it.

---

## 12. Email Readability Rules

- Paragraphs are 1-2 sentences MAX.
- 3-sentence paragraphs are a sign you're explaining instead of asserting.
- Email body width matches mobile-first reading patterns 
  (max-width 600px, body text 16px).
- Headers are short. "What changes when you fix this" beats 
  "Understanding the transformation that occurs when you address 
  these issues."
- Lists for sequential moves. Prose for explaining the WHY.
- Always include a P.S. if the email is over 200 words. The P.S. 
  is the second-most-read element of any email after the subject.

---

## 13. PLF Cadence Rules

The post-opt-in nurture sequence:

1. **Welcome email** — fires T+30s after opt-in. NO time-of-day 
   windowing. NO Saturday skip. Always sends.
2. **PLF #1** — first content email. Subject to time-of-day window 
   (7-9 AM or 5-7 PM in lead timezone). Skipped on Saturday — 
   pushed to Sunday same time.
3. **PLF #2-4** — daily cadence after #1. Same windowing rules. 
   Saturday-skipped. Minimum 24h between consecutive emails.
4. **REASSESS_90** — fires 90 days after diagnostic for 
   well-built-new-domain leads. Tue/Wed/Thu only window.

Engaged leads (replied with STOP, FIX IT, BOOK, REASSESS, etc.) get
PLF #1-4 halted immediately. Welcome and REASSESS_90 are exempt 
(they're transactional, not nurture).

---

## 14. CTA Hierarchy

The funnel value ladder:

1. **Diagnostic** (free, instant) — top of funnel, captures email
2. **War Room Report** (free, 15 minutes after diagnostic) — has 
   ONE CTA: GET THE PLAYBOOK. (Phase 2.5 removed the FIX IT card.)
3. **Welcome email** (T+30s after opt-in) — confirms, primes, no CTA
4. **PLF #1-3** — educational, no CTAs (PLF #3 has a soft 
   QUESTIONS reply invite)
5. **PLF #4** — the 90-Day Sprint pitch. BOOK reply trigger.
6. **/sprint** sales letter (future, dedicated session) — the 
   high-ticket conversion surface. Not yet built.

Each step assumes the customer is one step further along in trust
than the previous. Don't pitch in the report. Don't pitch in #1-3.
The pitch lives in #4 and on /sprint.

---

## 15. Crawl Rules

| Route | meta robots | robots.txt |
|---|---|---|
| `/` (homepage) | `index, follow` | Allow |
| `/scan` (funnel) | `index, follow` | Allow |
| `/tools` (index) | `index, follow` | Allow |
| `/tools/*` (any subtool) | `index, follow` | Allow |
| `/playbook` (opt-in form) | `noindex, follow` | Disallow |
| `/playbook/*` | `noindex, follow` | Disallow |

The diagnostic engine ([POST /api/diagnostic]) and the inbound 
webhook are not user-navigable surfaces — they're not in the sitemap.

Per-page meta robots tag set via `frontend/src/lib/useRouteMeta.ts`
hook in `App.tsx`.

`frontend/public/robots.txt` and `frontend/public/sitemap.xml` 
ship with the static frontend bundle.

---

## 16. Future Voice Profile Roster

Phase 2.6 ships ONE voice profile: Sabri.

The system is architected for additional profiles. When a new voice
is added (e.g. for a content piece, a different tenant, an alt-tone
campaign):

1. Create `backend/config/voice-{name}.json` with the same shape as
   the city/industry dictionaries — banned phrases, allowed phrases,
   tone tells, example openings/closings
2. Add the profile to a `VOICE_PROFILES` map in the resolver
3. Templates that need a non-Sabri voice get a `voice_profile` 
   parameter

**Roster of profiles to build (in priority order):**
- Sabri Suby — DONE (Phase 2.6)
- Frank Kern — folksy founder voice, conversational asides
- Dan Kennedy — direct response classic, urgency + scarcity
- Gary Halbert — pure copywriter, narrative-driven

Each profile lives in its own JSON. Templates pick which one applies.

---

## 17. Locked Phrases

Note on locked phrase variants: Most locked phrases have a single
canonical form. Some have multiple approved variants keyed by surface
type (e.g., compressed form for CTA cards, full form for email
bodies). Variant-keyed entries are explicitly labeled below.

Variant entries require explicit Director approval and are not the
default for new locked phrases. The single-canonical pattern remains
the default. A new locked phrase becomes a variant-keyed entry only
when the Director explicitly approves multiple forms (typically when
surfaces with different rhythmic demands require different framings
of the same concept).

Phrases that ship in production copy and should NOT be casually
edited without a copy session decision:

**Headlines:**
- "AI is choosing winners." (homepage + funnel hero)
- "Let's see if it picked you." (funnel hero subhead)
- "You're in." (welcome email H1)
- "1.2%." (PLF #1 H1)

**CTA copy:**
- "RUN DIAGNOSTIC →" (funnel hero)
- "RUN THE FREE 90-SECOND DIAGNOSTIC →" (homepage)
- "GET THE PLAYBOOK →" (War Room Report)
- "USE THIS EMAIL →" (Q5 confirmation pattern)
- "START THE PLAYBOOK →" (playbook landing — placeholder, 
  may shift in copy session)

**Friction killers:**
- "Free, no email gate at the front door, no salesman behind it."
- Friction-killer (full form, for PLF email bodies and long-form
  educational surfaces): "Reply STOP at any time and the sequence
  halts. No drama."
- Friction-killer (compressed form, for CTA cards and short
  callouts): "Reply STOP and you're out. No drama."

**Stats anchors (verify against current research before each campaign):**
- "1.2%." — out of 100 local businesses, AI mentions one (SOCi)
- "6% → 45%" — AI search adoption growth (BrightLocal)

**Friction-killer comma-prefix descriptor form:**

For soft CTAs in P.S. blocks and post-submit sub-copy:
"<short-descriptor>, no email gate at the front door, no 
salesman behind it."

The canonical phrase "no email gate at the front door, no 
salesman behind it" must be preserved verbatim. The 
comma-prefix descriptor varies by surface — typical 
descriptors are free-or-cost framings ("Free,") or 
time-required framings ("Takes 90 seconds,") or both 
stacked ("Free, takes 90 seconds,").

Used in:
- Builder post-submit sub-copy
- PLF #2 P.S.
- PLF #3 P.S.

Surfaces that use this pattern stack friction-removal beats 
before the canonical phrase. Pattern is a §17 canonical 
construction (no longer a one-off).

**Adaptive per-step badge labels (for surfaces using score-band framing):**

When customer-facing surfaces use STARTING/URGENT/MAINTENANCE 
score-band framing, per-step badges follow this vocabulary:

- STARTING: "START HERE"
- URGENT (priority steps): "DO THIS NOW"
- URGENT (follow-up steps): "DO THIS NEXT"
- MAINTENANCE: "HARDEN THIS"

Surfaces using band-specific badges should make the 
priority-step vs follow-up-step split explicit in the 
URGENT band's opening or via a transitional cue between 
priority and follow-up steps. (See PLF #3 implementation for 
the URGENT-band transitional cue pattern.)

**Score band thresholds (canonical):**

Score band classification across the funnel matches 
existing canonical thresholds:

- STARTING: score 0-39 (wake-up moment, starting from zero)
- URGENT: score 40-69 (real business, real gaps, 
  fixable in days)
- MAINTENANCE: score 70+ (already on shortlist, 
  harden-and-extend)

Thresholds match email-sender.js buildSubjectLine() and 
worker.js pitch routing (40 and 70 are canonical 
boundary values).

Fallback when score_total is null/undefined: defaults to 
URGENT (mid-band, neutral framing). Visitor pathway 
arriving without a populated score is rare; URGENT 
framing is the safest neutral default.

**"best ${v.industry_singular} in ${v.city}" — canonical shortlist-query construction:**

Canonical phrasing for what a customer asks ChatGPT when 
querying for a local service provider. Used as the 
hypothetical query the AI engine answers when describing 
the shortlist effect.

Used in:
- PLF #2 (multiple instances)
- PLF #3 MAINTENANCE-band closing

Pattern: "best ${v.industry_singular} in ${v.city}" — 
wrapped in quotes when standing alone as the example query, 
unwrapped when used inline. The construction relies on 
the variable resolver to render natural phrasing across 
all populated industry dictionary keys.

When this phrasing appears in customer-facing copy, the 
resolver must guarantee that ${v.industry_singular} 
renders a noun that reads natural in the "best X in [city]" 
construction (e.g., "best plumber in Denver" ✓, 
"best auto repair in Denver" — flag for resolver attention).

**Locked PLF email titles + period-terminated short-form pattern:**

Period-terminated short-form pattern locked across the 
four-email PLF sequence:

- PLF #1: "1.2%."
- PLF #2: "The shortlist."
- PLF #3: "Five steps."
- PLF #4: "The pitch."

Pattern: short declarative noun phrase or stat, ending 
with period. Visual title-case treatment, but 
linguistically declarative. Two-to-four-word minimum. 
Anchors each email's structural thesis.

The title is preceded by the standard PLF email header 
convention: "AI VISIBILITY PLAYBOOK · PART N OF 4" with 
middle-dot separator (·, not em-dash —).

Future PLF surfaces (if a new sequence is added later) 
follow this period-terminated short-form declarative 
pattern.

**Pitch P.S. structure (alternative to comma-prefix friction-killer):**

The §17 comma-prefix friction-killer pattern is scoped to 
soft-CTA P.S. contexts and post-submit sub-copy. Pitch P.S. 
contexts use a different structure: hard-stop bridge 
sentences preceding the canonical phrase.

Pattern: 
"<short Sabri declarative>. <permission-to-defer 
expansion>. <canonical phrase>."

Example (PLF #4 P.S.):
"Reply to this email anytime — six months from now, two 
years from now, whenever the timing fits. The thread stays 
open. No email gate at the front door, no salesman behind 
it."

The canonical phrase "no email gate at the front door, no 
salesman behind it" remains preserved verbatim. The 
preceding structure varies by surface register:
- Soft-CTA P.S.: comma-prefix descriptor form
- Pitch P.S.: hard-stop bridge sentences

Both forms terminate in the canonical phrase. Either 
form is canonical depending on surface register.

When a phrase here changes, update this section AND the relevant 
template in the same commit.

---

## 18. AI Fear Reframe Insight

**Core reframe:** AI didn't replace your business. AI replaced the
search results page that your business was buried on.

This is the cognitive shift the funnel is engineering. The reader
arrives thinking "AI is going to disrupt my business." We replace
that with "AI is going to choose winners and losers in your category,
and right now, you don't exist in its world."

The reframe converts because:
- It's true (AI rec engines are picking from a curated list now)
- It removes the existential threat ("AI will replace me")
- It reinstates agency ("I can be on the list")
- It surfaces a concrete next step (the diagnostic + playbook)

Don't break this reframe. Don't slip into "AI is dangerous and you
need protection." That's the wrong frame for this audience.

---

## 19. Fact-Checking Discipline

Every stat that ships in user-facing copy needs a citation in this
document, AND must be re-verified against current research before
each campaign launch.

Sources are not allowed to age more than 6 months without re-verification.

**Why this matters:**
- AI search adoption numbers move quarterly
- Local business marketing stats vary by source — some are vendor 
  marketing, some are real research
- A wrong stat in a Sabri-voice email is more damaging than no stat 
  at all (the reader can fact-check; the damage compounds with the 
  voice register)

---

## 20. Stats Catalog

Current stats with citations and last-verified dates:

| Stat | Source | Last verified | Use cases |
|---|---|---|---|
| 1.2% — AI mentions 1 in 100 local businesses | SOCi 2026 Local Visibility Index (see detail entry below) | 2026-05-10 | PLF #1 hero |
| 6% → 45% — AI search adoption growth (consumer side) | BrightLocal Local Consumer Review Survey 2026 (see detail entry below) | 2026-05-10 | Homepage, PLF #1 |
| 3.7 businesses examined per ChatGPT session | Sagapixel ChatGPT Local Services Study (January 2026) | 2026-05-12 | PLF #2 opening hook |
| 7% conversion drop per second of page load | Akamai / Google web.dev archived data | TODO Phase 2.6 | Performance leak card |
| 30-second response on AI search | Anecdotal — observed across our audits | n/a (claim, not stat) | Hero |

Re-verify all of the above before the launch press release. Add new
rows as new stats enter the canon.

### Verified-stat detail entries

Detailed entries for the two stats re-verified in the Phase 2.6
remediation kickoff (2026-05-10). These records satisfy the §19
fact-checking discipline: source URL, access state, last-verified
date, methodology, and material-change notes.

**STAT — 1.2% of local businesses recommended by ChatGPT**

- Stat value: 1.2% (unchanged from prior SOCi figure)
- Source name: SOCi 2026 Local Visibility Index (LVI)
- Source URL: https://www.soci.ai/insights/lvi/
- Access state: gated download page (registration required for full
  report PDF)
- Public corroborating summary (SOCi-hosted blog, no gate):
  https://www.soci.ai/blog/ai-for-local-seo-how-agents-improve-rankings-for-multi-location-brands/
- Last verified: 2026-05-10
- Methodology: 350,000+ locations across 2,751 multi-location brands
  analyzed via SOCi's "% Recommended" framework (frequency a brand
  appears in AI-generated local recommendations across customer
  queries). Methodology unchanged from prior LVI release.
- Related figures from the same SOCi 2026 LVI study:
    - Gemini: 11% of locations recommended
    - Perplexity: 7.4% of locations recommended
    - Google local 3-pack: 35.9% of locations
  PLF #1 uses the ChatGPT-specific 1.2% figure because it represents
  the worst-case visibility ceiling — the most dramatic framing of
  the AI-visibility gap. Other-engine figures from the same SOCi
  study are provided for context when future copy references AI
  visibility more broadly (PLF #2/#3/#4, /sprint sales letter,
  homepage, etc.).
- Material-change notes: NONE. 2026 headline figure (1.2%) matches
  prior figure (1.2%); methodology and sample-size framing unchanged.
  PLF #1 prose ("They analyzed 350,000+ local business locations")
  remains accurate.

**STAT — 6% → 45% AI search adoption growth (year-over-year)**

- Stat value: 6% (2025) → 45% (2026)
- Source name: BrightLocal Local Consumer Review Survey 2026 (LCRS)
- Source URL: https://www.brightlocal.com/research/local-consumer-review-survey/
- Access state: public summary page (full report rendered inline; no
  paywall, no registration, no download gate)
- Last verified: 2026-05-10
- Methodology: Annual Local Consumer Review Survey instrument; AI-
  usage question worded comparably year-over-year ("Use of ChatGPT
  and other generative AI tools for local recommendations").
  Methodology unchanged from prior LCRS release.
- Material-change notes: NONE. Verbatim LCRS phrasing matches our
  copy: "rising from 6% last year to 45%." PLF #1 prose ("45% of
  consumers used AI for local search in the last 12 months. That
  number was 6% the year before.") remains accurate.

**STAT — Sagapixel ChatGPT Local Services Study (January 2026)**

- Status: ACTIVE — used in PLF #2
- Primary source URL: https://sagapixel.com/seo/chatgpt-local-services/
- Title: "Study: How Users Find & Choose Local Services 
  Using ChatGPT"
- Author: Frank Olivo (Founder of Sagapixel, study's 
  principal investigator)
- Publisher: Sagapixel (12khz LLC, Cherry Hill, NJ)
- Published: 2026-01-07; Last modified: 2026-03-30
- Access state: Public, indexed, freely accessible
- Source designation rationale: Publisher-hosted canonical 
  URL per source-preference-order discipline (option 'a' — 
  original research report hosted by publishing 
  organization). Verified live and fully accessible 
  2026-05-12.

Secondary sources (coverage by study author + third-party):
- Search Engine Land (Olivo-authored): 
  https://searchengineland.com/chatgpt-users-keywords-for-local-services-data-467715 
  (2026-01-21) — links directly to primary canonical
- National Law Review press release: 
  https://natlawreview.com/press-releases/new-study-75-chatgpt-users-rely-traditional-keyword-search-find-local 
  (2026-02-03)
- ALM Corp blog: 
  https://almcorp.com/blog/chatgpt-local-search-keyword-behavior-study-2026/
- marketingcode.com: 
  https://www.marketingcode.com/chatgpt-keyword-myth-contractor-ai-search-may-2026/

Methodology:
- 54 participants across United States and Canada
- 177 sessions observed
- 24-hour observational study
- Method: Sat down with participants and tasked them with 
  finding local healthcare services using ChatGPT as 
  starting point; participants free to behave naturally
- Task scenarios: dentist, botox, dermatologist, hair 
  transplant, chiropractor, plastic surgeon (facelift)
- Age breakdown: <30: 25 / 30-50: 22 / 50-65: 5 / 65+: 2
- Vertical scope: Healthcare and aesthetic services 
  specifically. NOT cross-vertical.

Key findings:
1. Average user examines 3.7 businesses per session before 
   deciding [vertical-agnostic]
2. Only 27% of users look at just one business; 73% examine 
   multiple [vertical-agnostic]
3. 75% of users type keyword-style queries [needs hedge for 
   non-healthcare verticals]
4. 45% of sessions are a single prompt [vertical-agnostic; 
   hedge for emergency-services]
5. Average 2.1 prompts per session [healthcare-specific 
   per-task numbers; cross-vertical use should cite average 
   only]
   - Dentist: 2.41 / Chiropractor: 2.33 / Facelift: 2.00 / 
     Botox: 1.96 / Dermatologist: 1.71 / Hair transplant: 1.33
6. 34% of follow-up prompts simply ask for "more results" 
   [vertical-agnostic]
7. 41.5% of users visit business website from ChatGPT 
   [primary-source main text; press-release variant cites 
   39.2%; main-text wins] [vertical-agnostic] — companion 
   stat: 40% felt "ready to call and make an appointment" 
   based solely on ChatGPT's response
8. 20.5% switch to Google to verify; 17.6% click through to 
   business website from subsequent Google search 
   [vertical-agnostic] — "attribution nightmare" angle for 
   /sprint sales letter

Primary-source language bank (directly quotable):
- "consideration set"
- "top 3-5 results"
- "you just need to be part of the consideration set"
- "attribution nightmare"
- "the credit may belong to ChatGPT, but you won't know 
  unless you ask"
- "your organic traffic reports may start claiming credit 
  for leads that actually originated in an LLM"

Deployment ledger:
- DEPLOYED:
  - Finding #1 (3.7 businesses): PLF #2 opening hook
  - "Consideration set" + "top-three / top-five" framing: 
    PLF #2 opening hook (directly sourced)
- RESERVED:
  - Finding #2: candidate for PLF #3, /sprint, homepage
  - Finding #3: hedge required for non-healthcare verticals
  - Finding #4: candidate for War Room Report
  - Finding #5: reserve (per-task numbers are 
    healthcare-specific)
  - Finding #6: candidate for War Room Report or /sprint
  - Finding #7: candidate for War Room Report or /sprint
  - Finding #8: candidate for /sprint ("your tracker is 
    lying" angle)

Deployment ledger update protocol: When deploying a 
reserved finding to a customer-facing surface, update this 
ledger in the same commit as the copy change. Move finding 
from RESERVED to DEPLOYED with surface name.

Freshness:
- Last verified: 2026-05-12
- 6-month freshness rule applies (§19)
- Next re-verification: 2026-11-12
- Earlier-re-verification triggers:
  * Newer Sagapixel or competing study published
  * Funnel deployment to non-healthcare verticals 
    requiring scope re-validation

Voice register guidance for citation:

Primary form (first introduction in a surface):
"Sagapixel watched 177 real ChatGPT sessions to see how 
customers pick local services. The average customer looked 
at 3.7 businesses before deciding."

Short form (same-surface reuse after primary cited):
"the 3.7 businesses average" / "the shortlist effect"

Standalone short use (no prior citation, source attribution 
needed inline):
"A 177-session study found the average ChatGPT customer 
examines 3.7 businesses before deciding."

---

## 22. The Educate-to-Empower Philosophy

Omar's core sales DNA across every business he's run (massage therapy, insulation, marketing): the reader/buyer converts when they understand WHY something matters, not just WHAT to do.

This applies to the entire funnel:

- Every step in PLF #3 includes a 1-2 line "why this matters" context, not just instructions
- Insider terms used sparingly (1-2 per step) so reader feels they're learning vocabulary, not being talked down to
- Reader empowerment is the conversion mechanism — when they understand the system, they trust the operator who understands it deeper
- Sprint pitch in PLF #4 lands harder because by then the reader has been educated; they value the work because they understand it

**Supporting tactic: ONGOING-MONITORING NARRATIVE**

- "Come back in 30/60/90 days and re-scan" framing builds recurring relationship from the free playbook
- Threads through PLF #3, PLF #4 P.S., the report's REASSESS card, and the welcome email's tools mention
- Sets up the natural transition to a future paid retainer ($297-$497/mo ongoing optimization) without pitching it in this funnel — the seed is planted

**PLF #3 specific implementation:**

- All 5 steps always included (brand promise: "5-step playbook")
- Each step gets URGENT / MAINTENANCE / STANDARD framing based on lead's diagnostic data
- Each step includes 50-word "why it matters in plain English" context
- Email is title-card version, hub page is deep dive
- Re-scan narrative threaded through PLF #3 closer + PLF #4 P.S.

---

## 23. The Four Simultaneous Sales Mechanisms

The Kinesthetic Marketing funnel runs four sales mechanisms in parallel, not just one:

1. **EXPLICIT** — diagnostic → playbook → Sprint pitch sequence
2. **EDUCATIONAL** — educate-to-empower philosophy that builds expert positioning
3. **CONTINUITY** — re-scan narrative that builds repeat contact and progressive trust
4. **AESTHETIC** — funnel-as-portfolio that pre-sells craft capability for upsells

Most agency funnels run mechanism 1 alone and wonder why conversion is hard. Yours runs all four at once, with #2-#4 doing quiet work that compounds over months.

Aggregate effect: by the time someone enters PLF #4 for the first time, they've been:

- Educated (so they trust your expertise)
- Empowered (so they don't feel manipulated)
- Re-engaged (so they feel relationship, not transaction)
- Aesthetically primed (so they trust your craft)

**Strategic implication:** when designing any new surface or feature, test it against all four mechanisms. Does it serve at least 2-3 of them? If yes, it earns its place. If only 1, reconsider.

The four-mechanism architecture is the moat. The funnel is not just a sales tool; it's the brand operating in compressed form.

---

## 24. Calibrated Design (Aesthetic Positioning)

Working name for Omar's design philosophy: **Calibrated Design**.

This is the visual/aesthetic discipline of using AI tools extensively (for execution velocity) while keeping every aesthetic decision human-made (for taste).

**Core principles:**

1. Restraint as confidence — leaving space is louder than filling it
2. Animation earns its presence — never decorative, always purposeful
3. Texture without noise — depth at low opacity, not chrome or gloss
4. Single accent color, used sparingly (Safety Orange #FF6B00 in this case)
5. Mono type as functional UI, not decoration
6. Generative/3D elements as anchors, not background filler
7. Cursor-responsive interactivity that responds without performing
8. Confidence to not fill every pixel
9. Aesthetic competence as silent credibility signal

**Explicitly NOT:**

- AI startup template aesthetic (gradients, particles, mesh blobs)
- Tai Lopez shout-marketing visuals
- Sterile corporate consultancy
- Awwwards portfolio bait
- Web 3.0 / blockchain visuals (term has too much baggage)
- Minimalism-by-default

**POSITIONING METAPHOR — THE TWO FILMMAKERS:**

Two filmmakers walk onto a set in 2026.

The first generates an entire short film with one AI prompt. The output is fluent, rapid, indistinguishable from a thousand others generated the same day. It functions. Sometimes it sells. Mostly it disappears.

The second uses AI extensively too — for storyboarding, for VFX cleanup, for generating background plate alternates, for color reference. But the camera angles are her decisions. The pacing is her instinct. The script is her draft. The film is hers in the way that matters: the taste is human, the leverage is machine.

The first filmmaker is making AI slop. The second is making cinema with new tools.

Web design is going through the same split right now. Calibrated Design is the second filmmaker's position.

**THREE-TIER MODEL:**

- **Tier 1:** Pure hand-craft (artisanal, slow, expensive — respected)
- **Tier 2:** Calibrated Design (taste + leverage — the position we claim)
- **Tier 3:** AI slop (fast, cheap, indistinguishable — serves a market we don't argue with)

We claim Tier 2. We name it. We build the portfolio that proves it works.

**Strategic move (Phase 4+):**

- Write a manifesto, publish under Kinesthetic or dedicated domain
- Build 3-5 portfolio artifacts exemplifying the philosophy
- Position Omar as industry-leader for this aesthetic direction

---

## 25. Calibrated AI (Behavioral Positioning)

The behavioral counterpart to Calibrated Design.

**Definition:** AI applied with judgment, in context, to compress the distance between a user's situation and the action that helps them.

**Three tests for any AI feature in the system:**

1. **PERSON NOT METRIC** — Does it serve THE PERSON in their actual context, or does it serve the engagement metric?

   - Wrong: "Chatbot popup that interrupts to suggest related products."
   - Right: "Voice agent that surfaces missed-call context when plumber asks under the sink."

2. **DISAPPEARS WHEN NOT NEEDED** — Does it disappear when not needed, or does it perform its own presence?

   - Wrong: "Pulsing notification banner reminding user the AI is here to help."
   - Right: "Re-scan results that quietly weave previous-scan comparison into the report when relevant, silently when not."

3. **COMPRESSES EFFORT** — Does it compress effort, or does it merely demonstrate capability?

   - Wrong: "Generative chat that tells you what to do in 500 words."
   - Right: "One-tap action surfaced after AI did the context work in the background."

The discipline: AI as a humble layer that does the unglamorous work of memory, context, and surfacing — handing the user back the simplest possible thing they can act on.

**Already aligned (shipping in this funnel):**

- localStorage prefill (skips Q4 for repeat scanners — quiet, helpful, no announcement)
- Email confirmation pattern (USE THIS EMAIL vs USE A DIFFERENT EMAIL — context-aware, low-friction)
- Adaptive PLF #3 framing (URGENT/MAINTENANCE/STANDARD per-lead based on diagnostic data)
- Saturday-skip cadence (no announcement, just behaves correctly)
- The icosahedron orb (presence as ambient anchor, not interruption)
- Variable-driven copy (city culture + industry culture for resonance)

**CALIBRATED AI ROADMAP (Phase 4+):**

- Multi-scan history dashboard (score progression visualization)
- Voice-query agent for the operator (in-context lead intelligence — "Porter for service businesses" pattern)
- Email-keyed memory across scans (already half-built)
- Change-detection notifications (silent unless something material happened)
- Returning-visitor adaptive copy (4th-time scanner ≠ 1st-time)

Each future feature must pass all three Calibrated AI tests before shipping.

**THE THREE-PILLAR BRAND PHILOSOPHY:**

1. **Calibrated Voice** (Sabri register + judgment about when to stab, when to teach, when to soften) — locked in this Phase 2.6
2. **Calibrated Design** (visual judgment + AI as tool) — Section 24
3. **Calibrated AI** (behavioral judgment + AI as quiet helper) — Section 25

All three pillars share: taste + leverage, restraint + intelligence.

---

## 26. The Funnel-as-Portfolio Principle

Every visual decision in the funnel is a tacit demonstration of capability.

The website itself silently demonstrates craft capability, pre-selling future website-rebuild upsells ($4,997-$9,997 territory) without ever pitching them.

**The icosahedron orb does triple duty:**

1. Functional (entertainment during 15-min wait)
2. Brand signal ("this guy ships interactive 3D")
3. Capability demonstration (subtle proof for website-rebuild upsell)

The dot grid + film grain texture: same effect, smaller scale.
Smooth animation timing throughout: same effect.
Restraint where most marketers go loud: same effect.

This compounds especially for the Custom Website Rebuild upsell. Buyers who spent 10 minutes in the funnel are pre-sold on aesthetic capability before they even ask.

**Phase 4 implication:** when building the homepage, /sprint sales letter, and any future Kinesthetic-branded surface, stay restrained. Don't over-design. Let the work speak.

The unconscious credibility judgment a visitor makes about your craft in the first 10 seconds is one of the cheapest signals to fake-positive but hardest to actually fake. Aesthetic competence shipped consistently across surfaces is a moat.

---

## Cross-references

- **Variable resolver:** `backend/lib/variable-resolver.js` (Patch 1)
- **City dict:** `backend/config/city-culture.json` (Patch 2)
- **Industry dict:** `backend/config/industry-culture.json` (Patch 3)
- **Welcome template:** `backend/email-templates/welcome.js` (Patch 12)
- **PLF #1:** `backend/email-templates/plf-1.js` (Patch 13)
- **War Room Report:** `backend/report-builder.js` (Patch 14)
- **Idle hero:** `frontend/src/components/funnel/IdleScreen.tsx` (Patch 8)
- **Calibration questions:** `frontend/src/components/funnel/QuestionsScreen.tsx` (Patch 9)
- **Reveal:** `frontend/src/components/funnel/RevealScreen.tsx` (Patch 10)
- **Confirmed:** `frontend/src/components/funnel/ConfirmedScreen.tsx` (Patch 11)
- **Routing:** `frontend/src/App.tsx` (Patch 6)
- **Crawl rules:** `frontend/public/robots.txt`, `frontend/src/lib/useRouteMeta.ts` (Patch 7)
- **State of project:** `STATE_OF_PROJECT.md`

**Strategic frameworks added in Phase 2.6 prose-drift fix:**

- §22 Educate-to-Empower Philosophy
- §23 Four Simultaneous Sales Mechanisms
- §24 Calibrated Design (aesthetic positioning + Two Filmmakers metaphor)
- §25 Calibrated AI (behavioral positioning + 3-pillar brand philosophy)
- §26 Funnel-as-Portfolio Principle

This document is the source of truth for voice and structure.
When in doubt, read it.
