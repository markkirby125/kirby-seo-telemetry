# Module 9: Query Augmentation Telemetry & The Self-Optimizing Snippet Loop

*Source: Edward Sturm × James Dooley (Ep. 1,171, "Query Augmentation: How One Page Ranks for Thousands of Keywords"). September 2026.*

**Measurement only.** This module detects, gates, scores, and packages telemetry. It does not author copy, rewrite `<h2>`s, edit `<title>` tags, or publish. Execution seams: query write-back is `kirby-aiseo-skill` §2.36F; anchor-spot injection is `kirby-aiseo-skill` §2.19; snippet answer syntax is `kirby-aiseo-skill` §2.22B; title-tag click-pull is `kirby-aiseo-skill` §2.18C. Publishing velocity and staging law is `kirby-seo-deployment` Module 7 (§7.14).

---

## 9.1 The Unmentioned-Query Telemetry Detector

Google can rank a URL for queries whose exact tokens appear nowhere in its rendered copy (§2.36A / §2.36C neural matching). Those queries are invisible to any keyword-research export, because no tool can list a term you never targeted. They are only visible in **first-party GSC telemetry**.

### A. The Detection Predicate

Run this filter over a rolling 90-day GSC query × page export, per URL:

```
┌──────────────────────────────────────────────────────────────────────────┐
│            UNMENTIONED-QUERY (QUERY AUGMENTATION) DETECTOR               │
├──────────────────────────────────────────────────────────────────────────┤
│  Impressions            > 0        (query has live search demand)        │
│  Average Position       <= 50.0    (Google has already associated the    │
│                                     URL — not a cold, unranked term)     │
│  Token Presence in Body == 0       (zero lexical match in rendered copy) │
└──────────────────────────────────────────────────────────────────────────┘
```

**Token Presence == 0** means: after stopword stripping, the query's *meaningful* tokens appear in **none** of the page's rendered surfaces — `<title>`, `<h1>`–`<h4>`, body copy, image `alt`, or structured data. Test the rendered DOM, not the source HTML or the CMS draft.

**Position `<= 50.0`** is the association gate. Above position 50 you cannot tell an augmented relationship from a page that Google would return for any loosely related phrase; below 50 the URL is inside the observable radius.

**On the impression floor:** keep the raw detector at `> 0` so newly opened radius is caught the week it appears, then apply the site's impression noise floor (as in §5.15A) as a *prioritization tier*, not as the detection gate. Single-impression rows get queued, not actioned.

**Telemetry payload (hand this structure downstream, do not hand over prose):**

```
[Page_URL, Unmentioned_Query, 90d_Impressions, Avg_Position, Body_Token_Match(0), Current_CTR, Intent_Bucket, Handoff_Section]
```

### B. Architectural Seam: §5.15 (Known Keywords) vs. §9.1 (Unmentioned Queries)

These two detectors are not alternatives, and neither subsumes the other. Both are telemetry here; both execute in `kirby-aiseo-skill`.

| Dimension | Module 5 §5.15 — Known-Keyword Elevation | Module 9 §9.1 — Query Augmentation Detect |
| :---- | :---- | :---- |
| Question answered | "Which anchor spot is missing a term I already target?" | "Which queries has Google already decided this page answers?" |
| Query origin | Keyword export / target list (known) | GSC query × page data (unknown by construction) |
| Matching layer exercised | Lexical — BM25 exact/phrase match | Neural — embedding/query-semantic radius expansion |
| Token test | Where does the term sit across the 4 anchor spots? | Is the term present *anywhere* in rendered copy? |
| Position window | Striking distance 5.0–20.0; latent authority 20.1–50.0 | `<= 50.0`, no lower bound (radius can open at position 1) |
| Handoff | `kirby-aiseo-skill` §2.19 (anchor-spot injection) | `kirby-aiseo-skill` §2.36F (lexical write-back) |

* **There is no overlap by definition:** a query §5.15 flags is already a declared target; a query §9.1 flags has zero lexical presence and therefore cannot be a declared target. Run **§5.15 first**, then run §9.1 on the residue (the same sequencing rule stated in §2.36F).
* **Do not read §9.1 rows as "missing keywords."** They are evidence that the radius already exists. The failure mode is treating each augmented query as a mandate for a new URL — that produces content sprawl and cannibalization. Divergent intents route to `kirby-aiseo-skill` §2.37 (page split vs. `<h2>`), never to a new page built on telemetry alone.
* **Partial-match rows are excluded from §9.1.** If one meaningful token is present, the row belongs to the §5.15 elevation path, not here.

### C. Intent Buckets (Classification Is Telemetry, Not Copy)

Cluster the detector output into exactly two actioning buckets, plus one routing bucket:

| Bucket | Signature in the query string | Telemetry tell | Disposition |
| :---- | :---- | :---- | :---- |
| **A. Informational sub-questions** | Question stems (`how`, `what`, `why`, `does`, `can`, `is`), or full-sentence phrasing | Long token count, question punctuation restored by GSC, PAA-shaped; impressions spread thin across many variants of the same question | Direct-answer `<h2>` candidate → hand to §2.36F as same-intent |
| **B. Commercial modifier variations** | Price / quality / vendor modifiers (`cheap`, `best`, `cost`, `price`, `near me`, `vs`, `alternative`, `review`, `for [persona]`) wrapping an entity the page already satisfies | Modifier substitution around a stable head entity; high impressions concentrated on a few variants | Same-intent → §2.36F write-back. **Requires live-SERP equivalence verification first** (§2.36D Golden Law, §2.37A overlap test) |
| **C. Divergent intent** | Verbs or objects implying a different job to be done | Both A and B fail: the searcher wants an outcome the page does not provide | **Route out.** `kirby-aiseo-skill` §2.37, then §2.29F authority/volume gating. Do not force it onto this URL |

* **Bucket A is the highest-yield, lowest-risk class:** sub-questions are cheap to answer truthfully and give Google an extractable answer unit (§9.2).
* **Bucket B is where vertical-specific collapse bites.** `cheap` ≡ `best` in one vertical and not another. Never resolve this by reasoning — resolve it from the live SERP.
* **Bucket C is the anti-sprawl gate.** Any row whose answer the page would have to *become* is a new-page decision, not a telemetry write-back.

---

## 9.2 The Low-CTR Snippet Alignment Trigger

### A. Trigger Condition

| Gate | Threshold | Why it is the gate |
| :---- | :---- | :---- |
| Average Position | `<= 3.0` (or top 5, as the looser tier) | The rank fight is already won. Position is no longer the variable. |
| CTR | `< Benchmark` — Dooley heuristic: `< 0.5%–1.0%` where the position cohort's expected CTR is `3%+` | A top-3 listing converts impressions at a fraction of cohort norm. |
| Impressions | Volume-scaled (`>= 500` / 90d recommended) | Below that, the ratio is noise, not a diagnosis. |

**High impressions + top position + low CTR = Snippet Intent Failure.** This is a diagnosis, not a ranking problem. Rank-tracking dashboards show a healthy position and are therefore silent. Do not respond with more keyword placement in `<title>` — respond to the snippet.

**Scope seam:** this module detects the failure and specifies the alignment target. Title-tag click-pull (3-part formula, friction-killer tokens) is `kirby-aiseo-skill` §2.18B/§2.18C. Snippet sentence syntax is §2.22B. Both feed the same NavBoost CTR tie-breaker (§2.18A) — do not build two competing CTR theories.

### B. The SERP-Snippet Alignment Mechanism

* **The `<meta name="description">` tag is frequently not the snippet Google displays.** For an extractive snippet, Google lifts a passage from the **rendered on-page copy** — usually the paragraph directly under the matching `<h2>` — and presents it as the description. You do not author the snippet; you author the passage Google extracts.
* **The self-optimizing loop:** the lifted paragraph determines whether the searcher recognizes their answer in the snippet → that recognition determines CTR → CTR is a NavBoost input (§2.18A) → the behavioral signal hardens or erodes position → position changes the impression volume the loop runs on. Once the URL is in the top 3, the paragraph is the highest-leverage copy on the page.
* **The failure mode:** if the lifted passage opens with throat-clearing, a restated heading, a pronoun-only subject ("This allows..."), or a marketing claim with no fact, the prospect scans the snippet, fails to see relevance, and skips to a competitor. The page still satisfies the query on click — it just never earns the click.
* **Check which corpus is being displayed before proposing any edit.** Compare the live SERP snippet against (a) the canned meta description and (b) each candidate on-page paragraph. If the SERP text matches a body paragraph verbatim, that paragraph is the controllable artifact and the edit target.

### C. The Optimization Protocol (Proposal Handoff)

Telemetry produces a staging proposal; execution writes it. Sequence:

1. **Isolate the extracted passage.** Name the exact `<h2>` + lead paragraph the SERP is lifting, with a verbatim hash of the current text (drift guard, §9.4C).
2. **Package the rewrite brief** — not the rewrite — as a *dense semantic triple* requirement: Subject–Predicate–Object, subject front-loaded, no inverted clauses, one answer per sentence. Execution standard: `kirby-aiseo-skill` §2.22A (SVO front-loading) and §2.22B (Echo-Question Resolution formula).
3. **Require standalone renderability.** The passage must survive extraction with zero surrounding context: no "as mentioned above", no bare demonstratives, no dependency on the preceding paragraph. If it cannot be quoted alone, it cannot be snipped.
4. **Cap the mutation.** One `<h2>` and its lead paragraph per URL per cooldown window. The trigger is a single failing query cluster, not a licence to re-optimize the page.
5. **Schedule the read.** Record the edit date and read the result only after the QDF cooldown (§9.3A). Triggering *NavBoost positive feedback* requires the click to happen, dwell, and not bounce — the post-edit CTR delta is the only proof.

**NavBoost feedback note:** the payoff is not the snippet text itself, it is the compounded effect — higher CTR raises the interaction signal, which raises position on adjacent augmented queries, which raises the impression base. That compounding makes the 14–21 day cooldown (§9.3A) and the confounder controls (§9.3B) mandatory rather than optional.

### D. Effort Proxies

**Effort proxies.** Edit counts and scroll depth are unverified "effort" proxies: track them as engagement telemetry, not as a ranking factor (directional, unverified). Dwell and bounce behaviour is handled separately in Module 5 §5.7 and §5.8, and pogo-sticking in Module 6 §6.1.

---

## 9.3 Attribution Honesty & Confounder Controls

### A. Query-Defines-Freshness (QDF) Control

Fresh edits trigger a temporary algorithmic freshness spike, independent of quality. New or modified copy is re-evaluated and often re-ranked upward for a short window while the system tests it. Two consequences:

* **Do not book the spike as a win.** A gain recorded in the first days after an edit is `PROVISIONAL_FRESHNESS`, not evidence the rewrite worked. **Enforce a 14–21 day cooldown before recording any permanent ranking gain.** Second confirmation read at day 28–45.
* **Do not book the decay as a loss either.** When the freshness spike fades back toward the pre-edit baseline inside the cooldown window, that regression is the spike unwinding — not the rewrite failing. Recording it as a loss corrupts the next optimization cycle's baseline.
* **Cooldown also applies to impressions.** QDF churn moves impressions and position together; a CTR ratio computed inside the window has a moving denominator.

**Attribution verdict vocabulary (use one, per query):**

| Verdict | Recorded when |
| :---- | :---- |
| `ATTRIBUTABLE` | Post-day-21 delta versus control cohort (§9.3B), on a like-for-like query set, survives the second read |
| `PROVISIONAL_FRESHNESS` | Any measured delta inside the 14–21 day window |
| `CONFOUNDED` | A confounder in §9.3B moved in the same window and cannot be excluded |
| `NO_EFFECT` | Delta within noise after day 21 with confounders clean |

### B. The 4 Confounders

Snippet rewrites must be isolated from every other movement in the same window. Any one of these moving undetected converts a copy conclusion into a false attribution.

| # | Confounder | Telemetry tell | Control |
| :---- | :---- | :---- | :---- |
| **1** | **New inbound links** | Referring-domain count or linking-URL delta on the test URL or its cluster in the window | Freeze outreach on the test cluster during the window; if links land anyway, annotate and mark affected queries `CONFOUNDED` |
| **2** | **Internal link structure shifts** | Changes to internal inlinks, anchor text, or link placement pointing at the test URL | Freeze internal link edits to and from the test cluster for the window's duration — the topical-bridge PageRank pass-through (`kirby-aiseo-skill` §2.19 Phase 3) is a ranking input, not a neutral cleanup |
| **3** | **Domain-wide authority shifts** | Sitewide impression/position movement across the whole class or template | Carry an **untouched control cohort** (same template, same intent class) and compare delta-versus-control, never raw delta-versus-baseline |
| **4** | **Competitor churn** | SERP composition change; entrants, exits, or reordering in the top 10 for the test queries | Snapshot the top 10 for each tracked query at T0 and T1; log entrants and exits alongside the delta |

**Control cohort rule:** if there is no untouched comparison set, there is no attribution — only a hope. Section 9.2 edits must never be scheduled across an entire template in one window, or the control cohort disappears and the whole test becomes unreadable.

### C. Per-Query Rank Tracking Is Mandatory

**Do not rely solely on GSC aggregated averages.** The GSC property/page-level "Average position" is an impression-weighted mean across *every* query the URL ranks for. Because query augmentation keeps opening new radius, the query set is not stable between reads:

* Adding new low-position augmented queries drags the average **down** even when every previously tracked query improved.
* Losing a high-impression query the URL never mentioned drags the average **up** while the URL genuinely regressed.

**Requirement:** export query-level rows and compare a **fixed, like-for-like query set** — the same query IDs, ranked individually, for the same date range length, across T0/T1/T2. Track per query:

| Field | Purpose |
| :---- | :---- |
| `Query_ID` (stable) | Prevents query-set churn from masquerading as movement |
| `90d_Impressions` | Weighting; also reveals radius expansion as a separate signal |
| `Avg_Position` | Rank movement, read per query |
| `CTR` | The §9.2 trigger metric |
| `Verdict` (§9.3A) | Attribution honesty carried in the ledger, not in a slide |
| `Edit_Date` / `Cooldown_End` | Makes the QDF window auditable after the fact |

---

## 9.4 Agent Guardrails & Anti-Runaway Publishing Policy

### A. Hard Rule: PROPOSAL / STAGING MODE ONLY

**Telemetry scripts and AI agents operate strictly in PROPOSAL / STAGING MODE.** Autonomous agents are **strictly banned from auto-publishing copy mutations to production** without human verification.

This is not a preference about workflow quality. A self-optimizing loop with production write access is a runaway optimizer pointed at a proxy metric:

* **Recursive drift.** Each cycle rewrites the passage the previous cycle produced, scoring itself against the metric it just moved. Successive mutations flatten genuine intent coverage into CTR-shaped filler, and the page slowly stops satisfying the query it still ranks for.
* **Site-wide quality exposure.** The velocity and structure of autonomous mutations are exactly the signal set that triggers Scaled Content Abuse and behavioral demotion. Runaway publishing penalties are sitewide, so per-page gains are paid for by the whole domain — read `kirby-seo-deployment` Module 7 §7.14 (Runaway Publishing Penalty) at [`../../kirby-seo-deployment/SKILL.md`](../../kirby-seo-deployment/SKILL.md). Do not invent a second velocity policy here.
* **Credential scope.** GSC telemetry is a **read-only** input. Agents wired to SEO APIs must hold read-scoped credentials and must never hold CMS publish rights — audit that wiring against `kirby-agent-security` at [`../../kirby-agent-security/SKILL.md`](../../kirby-agent-security/SKILL.md) before any agent is connected to GSC, Ahrefs, or SEMrush data.

### B. Permission Matrix

| Action | Agent (telemetry) | Human editor |
| :---- | :---- | :---- |
| Read GSC Search Analytics API / exports | Allowed | Allowed |
| Compute detector rows, buckets, trigger flags | Allowed | Allowed |
| Emit proposal payload / staging diff | Allowed | Allowed |
| Write to staging or draft environment | Allowed (staging only) | Allowed |
| Publish copy to production | **BANNED** | Allowed (the human judgement gate) |
| Change URL slug, canonical, `noindex`, redirects | **BANNED** | Allowed |
| Batch-mutate a whole template family in one window | **BANNED** | Allowed, with a retained control cohort |

### C. Drift Guards (Required on Every Proposal)

* **Hash-pin the pre-edit passage** and ship it with the proposal as the rollback artifact.
* **One mutation per URL per cooldown window** (§9.3A). Re-triggering the detector is not permission to edit the passage again inside the window.
* **Respect a `FREEZE` entry.** A URL with a `FREEZE` entry in `seo_changelog.json` takes no detector-triggered mutation, even one per cooldown window, other than changes already filed there and defect fixes. Scope and hedges (directional, single-source) are in Module 15 §15.2 item 4.
* **Scope-limit the rewrite** to the named `<h2>` + lead paragraph. Flag any proposal that touches the `<title>`, slug, or page structure for human review as a separate decision (§2.18 / §2.37).
* **Log every proposal as a ledger row** with `Edit_Date`, `Cooldown_End`, `Verdict`, and the confounder snapshot (§9.3B) so a later reader can reconstruct why a change was made and whether it worked.

---

## 9.5 Diagnostic Checklist

**Detect (Module 9 §9.1)**
- [ ] Export a 90-day GSC query × page dataset for the target URL set.
- [ ] Apply the detector: `Impressions > 0` AND `Avg_Position <= 50.0` AND body token presence `== 0`.
- [ ] Test token presence against the **rendered** DOM (`<title>`, headings, body, `alt`, structured data) — never the CMS draft.
- [ ] Exclude partial-match rows (those belong to the §5.15 elevation path).
- [ ] Confirm the seam: is the row a §5.15 known-keyword row or a §9.1 unmentioned-query row? Never both.
- [ ] Cluster the residue into Intent Bucket A (informational sub-questions), B (commercial modifier variations), or C (divergent intent).
- [ ] Route Bucket C to `kirby-aiseo-skill` §2.37 / §2.29F. Do not force it onto this URL.
- [ ] Verify Bucket B modifier equivalence on the live SERP (§2.36D Golden Law, §2.37A overlap test) before proposing anything.
- [ ] Emit the payload: `[Page_URL, Unmentioned_Query, 90d_Impressions, Avg_Position, Body_Token_Match(0), Current_CTR, Intent_Bucket, Handoff_Section]`.

**Trigger (Module 9 §9.2)**
- [ ] Filter to `Avg_Position <= 3.0` (or top 5) AND `CTR < benchmark` AND impressions `>= 500` / 90d.
- [ ] Classify the row as Snippet Intent Failure before touching any ranking assumption.
- [ ] Identify whether the live SERP snippet is the canned meta description or an extracted on-page passage.
- [ ] If extracted, name the exact `<h2>` + lead paragraph and hash the current text.
- [ ] Package a rewrite brief requiring SVO semantic triples and standalone renderability (`kirby-aiseo-skill` §2.22A/§2.22B); do not author or publish the copy from this skill.
- [ ] Cap the proposal to one `<h2>` + lead paragraph per URL per window.

**Attribute (Module 9 §9.3)**
- [ ] Record `Edit_Date` and `Cooldown_End` (14–21 days) in the telemetry ledger.
- [ ] Refuse to book any gain inside the cooldown as permanent — mark it `PROVISIONAL_FRESHNESS`.
- [ ] Freeze new inbound links and internal link edits on the test cluster for the window.
- [ ] Maintain an untouched control cohort (same template / intent class) and read delta-versus-control.
- [ ] Snapshot the top 10 SERP composition for every tracked query at T0 and T1 (competitor churn).
- [ ] Track ranks **per query** on a fixed query set — never solely on GSC page-level average position.
- [ ] Assign a verdict (`ATTRIBUTABLE` / `PROVISIONAL_FRESHNESS` / `CONFOUNDED` / `NO_EFFECT`) with a second read at day 28–45.

**Guard (Module 9 §9.4)**
- [ ] Confirm the pipeline is PROPOSAL / STAGING MODE. Autonomous production publishing is banned.
- [ ] Confirm agents hold read-scoped telemetry credentials only — no CMS write rights (`../../kirby-agent-security/SKILL.md`).
- [ ] Hash-pin the pre-edit passage as the rollback artifact on every proposal.
- [ ] Confirm no template-wide batch mutation is scheduled in the measurement window (control cohort must survive).
- [ ] Cross-check velocity and staging law against `kirby-seo-deployment` Module 7 §7.14 before any batch deploys.

---

## 9.6 The Won-Bucket Reallocation Rule (>50%) — Extends Module 5 §5.10

*Source: LLM Mastery — "Advanced LLM Visibility Hacks" (Landwehr / Dash / Dooley), 2026. This section extends — does not replace — Module 5 §5.10's Topic-Bucket Tracking Standard: the unit of tracking remains the **topic bucket**, never the individual prompt (§5.10's prompt-chasing anti-pattern ruling stands).*

* **Bucket Definition:** A bucket = §5.10's topic bucket refined to **intent × persona × funnel stage**, using `kirby-aiseo-skill` Module 2 §2.16 sub-block B (the 4-Bucket BOFU Keyword Taxonomy) as the variant generator (per §5.10's anchor).
* **Probe Set (sampling frame — follows §5.10):** §5.10's standard frame is **10–20 query variants per bucket**; the LLM Mastery source operates a lighter ~5-probe frame. Reconciliation: **N=10–20 probes is the default**; N=5 is the sanctioned minimum for constrained budgets, with the coarser quantization stated below. Rationale (reported by LLM Mastery citing Rand Fishkin's 144-prompt experiment, secondary source, unverified): ~90% of distinct phrasings collapse to the same underlying intent, so representative probes measure the bucket without chasing infinite phrasings.
* **Measurement Procedure (declare per bucket, keep fixed):** engine scope (declare which — e.g., ChatGPT + Google AI Overviews); **3–5x multi-run fan-out probing plus multi-turn follow-ups** per probe session to smooth out single-run `1 vs 9` fan-out non-determinism (Kasra Dash V5; see Module 15 §15.3); fresh logged-out sessions; fixed geo/locale; track both **Source Citation Rate** (URL linked in footnotes/chips) and **Synthesis Recommendation Share** (the brand is actively named and recommended in the synthesized answer body) alongside assisted conversions (Module 5 §5.16). Cadence note: the daily/weekly rolling probe cadence is this section's addition for reallocation decisions; §5.10's own monthly bucket-audit cadence continues to govern its standard checks.
* **Quantized Verdicts & Engine Lag Windows (avoid fractional readings):** Bucket visibility = probes recommending/citing the brand / N across the 3–5x multi-run cluster, read only on the **7-day rolling** count. **Won bucket: >50% (i.e., ≥3/5 at N=5, ≥6/10 at N=10). Active bucket: ≤50%.** Never act on a single day's or single run's readings, and calibrate attribution gates to engine-specific propagation lag windows: **Google AI Overviews typically reflect on-page/off-page shifts in 2–4 weeks**, whereas **ChatGPT Search typically lags 60–120 days** (do not declare a ChatGPT optimization `NO_EFFECT` before the 60–120d window elapses).
* **The Reallocation Rule:** Once a bucket is won, retire it from *optimization* spend and reallocate to active buckets — the objective is lifting the brand's overall visibility floor, not polishing a won bucket to unanimity.
* **Ceded-Position Risk (documented trade-off):** Retired buckets stay on weekly monitoring (single probe pass) so competitor incursions are caught; no optimization budget is spent there.
* **Attribution Discipline:** Bucket-visibility shifts obey §9.3 — apply the freshness/QDF control and confounder checks before attributing any visibility change to optimization work; mark in-window gains `PROVISIONAL_FRESHNESS` per house rules.

---

## 9.7 Internal Voice-of-Customer Harvesting Pipeline

*Source: LLM Mastery — "Advanced LLM Visibility Hacks", 2026; Rob Hoffman BOFU Alternatives Blueprint (`OUEELIis-do`). Feeds §9.6 probe-set and bucket construction, plus BOFU Alternatives conversational FAQ generation (`../../kirby-aiseo-skill/SKILL.md` §2.50).*

* **The Doctrine (AI Extraction vs. AI Generation — Zero-Invention Rule; `kb_get("seo.ai_search.about_and_faq_architecture")`):** High-intent query phrasing lives inside the company, not keyword tools or generic *"Write 50 FAQs about my website"* prompts (which produce generic filler buyers never ask). Mine exact customer language from 30–120 days of:
  1. **Sales call recordings** (Gong.io / Fathom / Chorus transcripts & objection logs — confirming prior call-recording notice and lawful basis under **UK GDPR / PECR** before export) — pricing shock, contract lock-in objections, comparisons, and exact natural-language phrasing used at decision time *(reported local case study: 1,000+ calls → 10 to 3,500+ citations in 4 months; self-reported, unverified denominator)*.
  2. **Support tickets, live chat & contact forms** (Zendesk/Intercom/email) — pain vocabulary and failure-mode phrasing.
  3. **On-site search logs** — in-website query strings customers actually type.
  4. **20-Minute Owner / Phone-Rep Debrief Fallback (No Call Recordings):** When calls are not recorded, run a structured 20-minute debrief with whoever answers phones, quotes jobs, or handles tickets and transcribe it.
* **2-Stage Decoupled Extraction Pipeline (Prevents Quadratic Token Burn & Context Rot on 1,000+ Transcripts):**
  * **Never paste 30–120 days of raw transcripts into one LLM prompt.** Run a two-stage pipeline strictly over a **Zero-Data-Retention API endpoint or local model** (ban consumer chat interfaces with training enabled):
    - **Stage 1 (Per-Transcript Lightweight Extraction):** Loop a lightweight model over each locally PII-scrubbed transcript/thread to emit a JSON array of verbatim customer questions.
    - **Stage 2 (Frontier Clustering & Frequency Table):** Feed the deduplicated JSON question list into a frontier reasoning model with an **extraction-only prompt** (*"You are an extraction-only analyst. Do NOT invent, extrapolate, or add any questions that do not appear in the provided customer transcripts. Cluster verbatim customer questions by intent, count frequency, and tag each as `[Entity/Scope | Pricing/Spec | Process/Speed | Trust/Insurance | Objection]`. Output a Markdown table sorted by frequency descending: `| Canonical Question | Frequency | Category | Example Verbatim Phrasing |`."*).
  * **Downstream Handoff:** Attach verifiable numerical tie-breakers (leaving unknown figures blank for owner sign-off, mirrored across **5+ independent third-party domains** and clear of the **3× Review Complaint Threshold**), draft single-sentence brand-named BLUF answers in plain HTML, and route to `../../kirby-aiseo-skill/SKILL.md` §2.51 (Two-Tier master `/faq` + 4–8 money-page FAQs) or §2.50 (BOFU Alternatives).
* **The Jargon Disconnect (reported anecdote, unverified):** A pharmaceutical brand reportedly failed to rank by targeting "myocardial infarction" while customers asked about "heart attacks." Harvested phrasing replaces internal jargon in §9.6 probe sets and in `kirby-aiseo-skill` §2.19 elevation work.
* **BOFU Alternatives Page Conversational FAQ Generation (Gong / Fathom Objection-to-Prompt Pipeline):**
  * Connect anonymized sales call objection logs (Gong / Fathom) directly into the generation of the **5–8 conversational FAQ prompts** at the bottom of BOFU `[Competitor] Alternatives` pages (`../../kirby-aiseo-skill/SKILL.md` §2.50), ensuring every FAQ `<h3>` mirrors the exact long-tail conversational prompts buyers type into ChatGPT and Perplexity rather than generic SEO keyword stubs:
    - **Pricing & Hidden-Fee Prompts**: e.g., *"How much does [Competitor] actually cost in 2026?"* (capturing hidden platform fees, minimum monthly commitments, and annual contract floors raised on discovery calls).
    - **Volume & Turnaround Prompts**: e.g., *"What are the best [Competitor] alternatives for high-volume [service]?"* (disambiguating multi-sense buyer terms like "high volume" into throughput vs. resizing vs. parallel projects).
    - **Vertical & Persona Prompts**: e.g., *"What is the best [Competitor] alternative for [SaaS / Web Design / Video Production / Mid-Market] teams?"* (mapped directly from prospect industry tags and functional objections in Gong/Fathom).
  * **Handoff Seam:** Telemetry packages the anonymized top 5–8 buyer objection questions alongside the disambiguated sub-intents and hands them to `../../kirby-aiseo-skill/SKILL.md` §2.50 (which formats each answer with a 1-sentence disambiguation opener followed by 2–3 sentence paragraphs or 3–4 concise tool-mapping bullets).
* **⚠️ Mandatory UK GDPR / PECR & Local PII Pre-Redaction Stage (precedes every other step; not optional):** Sales calls and tickets contain personal and confidential customer data. Before any transcript or ticket text enters an LLM pipeline (bucketing, phrasing extraction, probe generation):
  1. Confirm prior call-recording notice and lawful basis under **UK GDPR / PECR**; run a **local regex/Python scrubber** (e.g., Microsoft Presidio or a local script) to strip customer names, emails, phone numbers, postcodes, and account numbers *before* any text leaves the local environment, and scan for indirect identifiers (roles in small companies, rare attributes, order numbers) — free text is pseudonymous until the quarterly audit proves otherwise.
  2. Transmit scrubbed text **only** to a **Zero-Data-Retention API or local LLM** (never paste raw or lightly scrubbed transcripts into consumer ChatGPT/Claude web UIs with model training enabled).
  3. Replace company names with sector labels unless the account has consented, and process aggregates (top phrasings), not verbatim dumps.
  4. **Special-category data** (health, financial, legal — likely given support-ticket domains) never enters the pipeline even anonymized; only frequency counts over such tickets are harvested.
  5. Honor DPAs — if the processing agreement does not cover LLM transmission, the data does not enter the pipeline.
  6. Verify: sample-audit pipeline outputs quarterly for residual identifiers; a leak reverts the source to counts-only.
* **Output Contract:** `Harvested_Phrasing → Source_Bucket (gong|fathom|zendesk|intercom|site_search) → Anonymized (bool, must be true) → Mapped_Topic_Bucket (§9.6) | BOFU_FAQ_Candidate (§2.50) → Confidence`.

---

## 9.8 72-Hour Dynamic PAA Injection Engine & Seasonal Shift Telemetry

*Source: Edward Sturm Ep. 1206 (David Quaid, Harpreet Singh, Gagan Ghotra); Rob Hoffman (`OUEELIis-do`).*

* **The Rapid SERP Intent Inversion:** During peak commercial events, competitor pricing hikes, and promotional cycles (Q4 Black Friday, Cyber Monday, annual SaaS pricing resets), search query intent shifts within hours from broad informational exploration to narrow transactional and switching terms (e.g., *"Is [Product] on sale for Black Friday?"*, *"Why did [Competitor] raise prices in 2026?"*, *"Best [Competitor] alternatives for mid-market teams"*). Google's People Also Ask (PAA) accordions and AI Overview citation panels update dynamically to reflect these shifts days before third-party rank trackers register changes.
* **The 72-Hour Telemetry Cadence & VoC Fusion:**
  1. **SERP PAA Scrape, GSC Overlay & Gong/Fathom Sync:** Run automated SERP PAA question harvesting across target product categories every 72 hours leading up to major promotional deadlines or following a competitor's pricing/contract change, and fuse with live Gong/Fathom sales-call objection spikes (§9.7).
  2. **Threshold Gate:** When a candidate PAA or VoC objection question accumulates $\ge 50$ impressions in GSC, appears across $\ge 3$ adjacent commercial queries in the category SERP, or recurs across $\ge 3$ qualified sales calls in a 14-day window, flag it as `ACTIVE_PAA_CANDIDATE` / `BOFU_FAQ_CANDIDATE`.
  3. **Attribution & Execution Seam:** Telemetry records the detected question string and target landing page URL. Pass the candidate payload directly to `../../kirby-aiseo-skill/SKILL.md` Module 2: deploy compact PAA question accordions per §2.46 (under §2.14 on-page standards and §2.32 FAQ Farm $\le 15$ question limits) or merge into the **5–8 conversational long-tail FAQ block** on BOFU alternatives pages per §2.50. Telemetry must never author or publish DOM copy directly.
* **Cross-Module & §9.9 Telemetry Seams (Outside the 72-Hour Cadence):**
  * **Engagement & Drop-Off Telemetry Seam:** Track click/behavioral satisfaction signals (`NavBoost` principles per Pandu Nayak DOJ testimony and 2024 Google document disclosures — directional only, exact weightings unverified; never fabricate numeric thresholds) via §9.9 below.
  * **Per-Owner Property Isolation Seam:** Keep unrelated client or independent microsite domains in separate owner-managed Search Console properties and access accounts per §9.9 below and [`kirby-seo-deployment`](../../kirby-seo-deployment/SKILL.md) Module 7 §7.3 (never frame property hygiene as evasion).

---

## 9.9 Telemetry Hardening: Behavioral Drop-Off Proxy & Per-Owner GSC Property Hygiene

* **Anchor Pogo-Sticking & Scroll-Depth-to-Booking / Form Telemetry (NavBoost Principles — Video 12):** Grounded in Pandu Nayak's 2023 DOJ testimony and the 2024 Google document disclosures (exact system weightings unverified — never fabricate numeric thresholds), instrument a measurable behavioral drop-off proxy (e.g., high scroll-depth followed by `pagehide` with no subsequent booking/conversion event, normalized against first-party landing sessions or GSC clicks per §5.14B metric definitions — keeping the exact weightings unverified caveat here) separately for **10-Point Service Pages** vs. **10-Point Blog Posts** ([`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) §21). Persistently elevated exit ratios on commercial URLs flag layout/offer mismatch for CRO review once any active rollout freeze clears.
* **PAA-Under-#1 Pogo-Sticking Diagnostic & 2-Minute 13-Month NavBoost Centerpiece Check (`kb_get("seo.onpage.geo_and_ctr")`):**
  - **PAA-Under-#1 Signal:** When Google surfaces a **People Also Ask (PAA) box directly underneath organic position #1**, treat it as a live **pogo-sticking diagnostic** showing users are bouncing back from #1 with unanswered questions. Log the omitted top-3 PAA questions and dispatch them to on-page execution to add crisp **2–3 sentence `H2`/`H3` answers** plus contextual spoke links.
  - **2-Minute Incognito Centerpiece Audit:** Run a 2-minute incognito check on target commercial queries — log the dominant **13-month NavBoost SERP centerpiece module** (`local` | `visual` | `demo` | `def` | `ecom`) and the top-3 ranking viewports, and flag pages whose above-fold hero and `<title>` fail to mirror that centerpiece and echo the above-fold proof ([`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) §1.9).
* **Per-Owner Search Console Property Hygiene (Microsite Portfolio Isolation):** When auditing or operating independent utility microsites built via [`kirby-linkable-microsite-factory`](../../kirby-linkable-microsite-factory/SKILL.md) or distinct client assets, grant access on a per-owner property basis (each real business or client owns its own dedicated Search Console property with delegated practitioner access, avoiding mixed multi-client admin workspaces, while assets owned by the same operator stay under that operator's own verified account), strictly compliant with [`kirby-seo-deployment`](../../kirby-seo-deployment/SKILL.md) Module 7 §7.3 anti-evasion guardrails.
