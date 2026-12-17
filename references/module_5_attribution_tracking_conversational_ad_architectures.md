# Module 5: Attribution Tracking & Conversational Ad Architectures

### 

### **5.1 Self-Reported AI Attribution Capture**

Because paid conversational AI tiers strip HTTP referrer headers on outbound links — and GA4/CRM last-click folder attribution can also miss AI-assisted conversions due to cookie opt-outs and the Branded PPC Attribution Leak (users research in AI Overviews/LLMs, then search the brand and convert via homepage or branded PPC; Module 13 §13.1; directional, single-source, `kb_get("seo.core_updates.jan2027_freshness_and_diagnostics")`) — direct analytics can materially underreport AI search contribution. Pair section-level CRM/call tracking with both the mandatory self-reported field below and **Branded Search Volume (`navQueries`)** monitoring in GSC.

* **Mandatory Intake Form Field:** Implement an open-text or dropdown discovery field across all quotation, contact, and audit forms:

HTML  
\<label for\="discovery\_source"\>How did you discover our service?\</label\>  
\<select id\="discovery\_source" name\="discovery\_source" required\>  
  \<option value\="ai\_assistant"\>AI Assistant (ChatGPT / Perplexity / Claude)\</option\>  
  \<option value\="google\_organic"\>Google Search\</option\>  
  \<option value\="recommendation"\>Client / Peer Recommendation\</option\>  
  \<option value\="directory"\>Trade / Local Directory\</option\>  
\</select\>

### **5.2 Google Ads Bidding Safeguards**

* **Limited-by-Budget Target Recalibration:** For campaigns marked as *Limited by budget* on Target CPA or Target ROAS, Google bids to exhaust budget against the target ceiling rather than finding lowest-cost conversions.  
* **Target Step-Down Protocol:** Step down Target CPA limits in weekly increments to align with trailing 30-day actuals, preventing artificial cost inflation.  
* **6-Month Appeal Window:** Ensure all ad disapprovals and policy flags are appealed within the 6-month operational window before they become permanent.

### **5.3 Editorial Digital PR Outreach Framework**

Editorial media drives **61% of AI search citations** (vs. 44% from brand websites, Profound benchmark).
* **Validated Performance Benchmark:** +750% revenue growth (£1.5k to £12.9k/mo), 300+ earned placements (AP News, Yahoo, Google News), +2,814% AI referral traffic growth achieved via this framework (Diggity PR Case Study).
* **High-Authority Media Prioritization:** A single mention in a DR80+ publication (Reuters, BBC, industry-leading press) out-weights dozens of low-tier links.
* **5-Part Surgical Pitch Structure (150–200 Words Max):**
  1. *Hook (1–2 sentences):* Urgent topical relevance or newsjack angle.
  2. *Story (2–3 sentences):* Core data finding (e.g. "Survey of 250 Berkshire SMEs reveals 73% fail SPF compliance").
  3. *Evidence (1–2 sentences):* Clear methodology and verified data source.
  4. *Offer (1 sentence):* Exclusive data access, high-res graphic, or expert quote.
  5. *Call-to-Action (1 sentence):* Concise next step.
* **AI Citation Tracking:** Track referring domain growth and multi-model AI citation inclusion via Ahrefs Content Explorer and automated LLM monitoring.

### **5.4 Multi-Platform Conversational & Generative Ad Architectures**

* **ChatGPT Ad Manager Integration (Beta):** Structure brand assets for conversational in-chat ad units (Logo, Headline, Contextual Description, Product Visuals) triggered during active user problem-solving queries.
* **Google Conversational Discovery & Shopping Ads:** Deploy Gemini-synthesized independent explainers alongside commercial ad copy to answer conversational discovery prompts.
* **Google VEO Generative Video Ads:** Utilize VEO generative video within Google Ads for rapid b-roll, product animation, and creative split-testing.
* **Agentic Ad Trafficking Integration (Google Ask Ad Manager):** Deploy native **Model Context Protocol (MCP)** server integration and automated trafficking REST APIs to monitor budget ceilings and campaign health via programmatic agent sessions.

### **5.5 Eliminating "Pogo-Sticking" & User Satisfaction Defense**

* **Immediate Intent Satiation:** Ensure the core solution, pricing benchmark, or booking action is immediately visible above the fold upon page load so users remain on-site rather than returning to Google search results ("pogo-sticking").
* **Frictionless Action Channels:** Provide instant interactive contact channels (direct click-to-call, instant quote calculation calculators, or live lead capture forms).

### **5.6 Interactive Contact & 24/7 AI Call Handlers**

* **24/7 Availability:** Integrate real-time call handling (such as a 24/7 interactive voice/chat response agent) on lead-generation microsites to convert visits into calls and interactions immediately.
* **Dwell Time & Conversion Proof:** Demonstrating verified user engagement and phone conversions immunizes domains against automated spam flags.

### **5.7 Google Ranking Architecture: RankEmbed BERT & NavBoost (DOJ Trial & Analysis)**

* **AI Re-Ranking Pipeline:** Google retrieves candidate pages via traditional index signals, then applies **RankEmbed BERT** and **NavBoost** to re-score pages based on aggregate user interaction logs.
* **Satisfaction Validation:** If searchers land on a page and quickly bounce back to the SERP (dissatisfaction tell), NavBoost applies an algorithmic demotion that overrides traditional backlink weight. Content must instantly satisfy query intent without unnecessary preamble.

### **5.8 The "Mount AI" Defense & Micro-Conversion Engagement Layer**

* **The Phased Exploratory Window:** When new URL cohorts are indexed, Google monitors early visitor sessions to build empirical quality scores. Low dwell times and single-page bounces result in domain-wide demotion.
* **Forced Secondary DOM Interactions:** Eliminate the "read-and-leave" bounce trap by embedding mandatory secondary interactive elements within the first 400px of every page:
  * Dynamic pricing / SLA benchmark calculators.
  * Interactive diagnostic self-checklists (e.g., SPF/DMARC validator, trade substrate picker).
  * Direct expandable case study accordions or related `/uses` filters.
* **Search Console Page-to-Traffic Yield Telemetry:**
  * Track the **Index-to-Click Ratio**: $\text{Yield} = \frac{\text{Daily Organic Clicks}}{\text{Total Indexed URLs}}$.
  * **Alert Threshold:** If total indexed URLs grow by $>20\%$ while organic clicks plateau or drop over a rolling 14-day window, immediately halt new page indexation, execute a content decay audit, and flag zero-click, zero-conversion zombie URLs for the 90-day prune review below.
  * **Funnel-Stage Check Before Declaring a Loss:** Report sessions beside conversions for each funnel stage (TOFU vs BOFU) first; informational TOFU pages convert rarely by design, so low conversion alone is not a loss. A URL is a prune candidate only if it has zero clicks and zero conversions over a rolling 90-day window (new and seasonal URLs exempt).

##

### **5.7.1 Android Call Telemetry & Operational Goal Completion SLA**

* **Google Android Call Telemetry Loop:** Android OS (approximately 50% of the UK and US mobile market) transmits call initiation events, call durations, and post-call user behaviour directly to Google's local search ranking infrastructure. This telemetry continuously feeds NavBoost's local goal-completion scoring algorithms.
* **Failed Goal Completion Signal (Local "Ping-Ponging"):** If a user initiates a call from a Google Business Profile listing, experiences a negative outcome (no answer, <15-second hang-up, immediate hang-up), and subsequently dials a competitor GBP listing within the same map-pack session, Google logs a **Failed Local Goal Completion**. NavBoost applies a progressive algorithmic demotion to the original listing. Sustained failed goal completion patterns produce measurable rank deterioration within 14 days.
* **Empirical Agency Observation:** Local businesses failing to answer inbound calls for 2-week periods (e.g., during owner holidays) demonstrate visibly degraded rank map performance upon return — consistent with NavBoost's rolling behavioural telemetry model.

**Mandatory Operational Standards for Local SEO Clients:**
* **Minimum Phone Pickup Rate:** Enforce a contractual minimum call answer rate (recommended: ≥85% of inbound calls answered within 4 rings during stated business hours).
* **Customer Service Protocol:** Callers acquired from local search behave differently from referral callers. Reception staff must be briefed that first-call handling quality directly dictates organic ranking stability.
* **Holiday / Absence Coverage:** Any planned absence of ≥5 business days must be covered via call forwarding or an external answering service to prevent NavBoost demotion accumulation.
* **Missed Call Recovery:** Implement same-day SMS or email callback protocols for all missed local search calls to aggressively mitigate goal-completion failure signals.

#### The Goal Completion Incumbent Shield
Sustained positive goal completion over years creates a durable algorithmic moat that insulates incumbent listings from review-volume challengers.
* **The Empirical Pattern:** In the Houston pest control market, a local incumbent (Houston Pest Control) sustains a #1 map pack ranking with only 232 reviews, defending against heavily funded competitors like Berrett (#3, 8,500 reviews) and Aptive (#18, 10,000 reviews). Review velocity is a primary lever (necessary but not sufficient), but volume *without* goal-completion fidelity caps placement.
* **The Challenger Strategy:** To erode the incumbent's historical advantage, challengers must deploy a flawless "speed-to-lead" operation: 100% call resolution and systematic elimination of all local ping-ponging signals. This requires rigorous adherence to the **Minimum Phone Pickup Rate** and **Holiday / Absence Coverage** standards detailed above.

#### DNI NAP Discrepancy Telemetry Check
Dynamic Number Insertion (DNI) or legacy call tracking can silently break local entity consistency if misconfigured.
* **The Observed Failure:** Natran's Houston location page was observed displaying a local phone number (281-xxx) that mismatched the primary number on their GBP listing (832-xxx). This discrepancy fractures the entity graph.
* **Mandatory Audit:** A mandatory pre-launch and periodic audit must verify that the primary GBP phone number identically matches the website's organically displayed phone number, including any call tracking or DNI overlays.
* **Cross-Reference:** Adhere to the GBP Loop Mirroring Doctrine detailed in `kirby-local-seo` Module 6 §6.3 to ensure absolute NAP consistency across the entity footprint.

*Source: Caleb Ulku ("How To Stop Being Invisible On Google"). September 2026.*

> **⚠ RANKING RISK:** Failure to enforce the Operational Goal Completion SLA will result in rapid NavBoost demotion. Sustained local "ping-ponging" from unhandled calls actively degrades map-pack visibility within a 14-day rolling window, counteracting all on-page and off-page optimisation efforts.

---

### **5.9 Geo-Grid Telemetry, Grid Sizing Rules & Topical Relevance Threshold Gate**

**Primary North Star Metric**
* **% Top 3:** The primary KPI across the local rank map. Position 4 is the first loser — organic click rates for positions 4+ are functionally zero in competitive local markets. Track % Top 3 as the single reporting KPI for all local SEO engagements.

**Grid Sizing Calibration**

Establish the benchmark by finding the top-ranking competitor's % Top 3 across the grid using tools such as Local Falcon, BrightLocal, or LeadSnap. Grid ranges are typically 30–600 sq miles depending on market density and service type.

| Competitor % Top 3 Baseline | Grid Assessment | Corrective Action |
| :---- | :---- | :---- |
| **< 60%** | Grid is too large | Reduce radius until top competitor reaches 60%–90% |
| **60%–90%** | Grid is correctly calibrated | Maintain current grid sizing |
| **> 95%** | Grid is too small | Expand radius until top competitor drops below 95% |

**Topical Relevance Threshold (Gate to Geo-Expansion)**

Do NOT begin publishing geographical relevance content (hyper-local landmark pages) until the target business has achieved a % Top 3 of at least 50% of the market leader's baseline. Deploying geo content before this threshold is met fragments topical signal across geographic entities before core service-entity authority is established.

$$\text{Target Threshold} = \text{Market Leader Baseline} \times 0.5$$

**Topical Relevance Build Sequence Checklist**
- [ ] Deploy Core 30 (GBP-mirrored architecture per Module 3.6).
- [ ] Monitor rank map weekly.
- [ ] Verify client hits ≥50% of market leader's % Top 3 → topical relevance threshold met.
- [ ] Begin geo-expansion: target rank map deficit zones (positions 4–6) with local landmark content per Module 3.7.

---

### **5.10 Topic-Bucket AI Visibility Tracking vs. Prompt-Chasing Heuristics**

*Source: Devesh Khanal (Grow & Convert), Edward Sturm podcast Episode 1,140. September 2026.*

#### The Prompt-Chasing Anti-Pattern

AI visibility tracking tools (Profound, Peec AI, Semrush AI Visibility, etc.) present an interface analogous to rank trackers: enter a prompt, see whether your brand is cited. This creates a natural pull toward **prompt-chasing** — treating individual prompts as trackable keywords and optimising content for specific prompt phrasing.

This is fundamentally flawed because:
- Individual user prompts are **infinite, personalised, and session-specific** — the same user will phrase the same underlying question differently on consecutive days
- No AI visibility tool has access to the full query stream the way Google Search Console has confirmed impression data — stated "real prompt" datasets from vendors are samples of unknown representativeness
- Optimising for a specific prompt phrasing produces brittle content that captures a narrow slice of demand without building durable topical authority

#### The Topic-Bucket Tracking Standard (Grow & Convert)

The operationally sound alternative is **topic-cluster visibility tracking**:

1. **Define Topic Buckets** (not individual prompts): Identify the 5–10 topic areas where the brand needs AI citation presence. Each bucket represents a cluster of semantically related user intents. Examples for an IT support MSP:
   - Topic Bucket A: "Finding/evaluating managed IT support providers"
   - Topic Bucket B: "Microsoft 365 security and breach recovery"
   - Topic Bucket C: "IT support pricing and contract models"

2. **Generate 10–20 Prompt Variants Per Bucket:** For each topic bucket, write 10–20 prompt variants covering different phrasing, perspective, and specificity levels a real user might use. These are not individually optimised targets — they are a measurement sampling frame.

3. **Track % Visibility Per Bucket Over Rolling Months:** For each bucket, track what % of the 10–20 prompt variants return a brand citation in a given AI engine. The KPI is **% visibility trend per topic bucket** month-over-month — not individual prompt rank position.

4. **Interpret Signal Direction, Not Absolute Numbers:** An increase in % visibility within a topic bucket over 2–3 months indicates published content is accruing AI retrieval authority for that topic cluster. A plateau or decline triggers a content depth audit for that bucket.

| Tracking Dimension | Correct Approach | Anti-Pattern |
| :---- | :---- | :---- |
| **Unit of measurement** | Topic Bucket (10–20 prompt variants) | Individual prompt |
| **KPI** | % visibility trend month-over-month | Absolute citation count |
| **Response to low score** | Audit content depth for that topic cluster | Write content optimised for specific prompt phrasing |
| **Tool dependency** | Light (any AI visibility tool or manual testing) | Heavy (assumes tool has representative real-prompt data) |
| **Benchmark** | Internal trend vs. prior months | Competitor prompt-level comparison |

**AI Visibility Tracking Checklist**
- [ ] Define 5–10 Topic Buckets aligned to the 4-Bucket BOFU keyword taxonomy (`kirby-aiseo-skill` Module 2 §2.16 sub-block B).
- [ ] Generate 10–20 prompt variants per bucket covering phrasing diversity.
- [ ] Run visibility checks across all prompt variants monthly (manual or via AI tracking tool).
- [ ] Calculate % visibility per bucket and record in rolling monthly tracker.
- [ ] Flag any bucket with declining or flat % visibility for content depth audit.
- [ ] Do not treat individual prompt rankings as primary KPIs — track bucket-level trend only.

#### 5.10.2 Commercial Progression Attribution & Zero-Click Macro Context

- **Commercial Progression Attribution (`Attribute / Service Page` Granularity — Videos 01 & 06; `kb_get("seo.core_updates.jan2027_freshness_and_diagnostics")`):** Track GSC clicks, impressions, qualified CTA clicks, and section-level CRM/call conversions **per individual commercial service/attribute page**, never blended into sitewide or TOFU blog vanity totals. Because GA4/last-click folder mapping drops credit under cookie opt-outs, stripped LLM referrers, and the Branded PPC Attribution Leak (Module 13), always pair folder-level CRM/call tracking with the mandatory `"How did you find us?"` form field (§5.1) and **Branded Search Volume (`navQueries`)** trend monitoring. Evaluate every optimization on whether revenue-bearing service pages progressed commercially ([`kirby-source-context-topical-architect`](../../kirby-source-context-topical-architect/SKILL.md) Module 3 §3.2).
- **2026 Zero-Click Macro Context (`SparkToro`, directional, single-source — non-target reference):** Contextualize raw session declines against SparkToro's reported benchmark shift from `~60%` (2024) to `~68%` (2026) US zero-click Google searches as ChatGPT and answer engines absorb informational queries; treat this purely as macro interpretation context alongside share-of-citation and branded progression metrics, not as a prompt-level CTR target.

---

### **5.5.1 The "Zero-Reading Visual Satiation" Law & Dual-CTA Skimmer Layout**

*Source: Edward Sturm podcast Episode 1,056. September 2026.*

#### A. The "Zero-Reading" Behavioral Reality
Modern web searchers behave like video gamers: they refuse to read instruction manuals or parse dense paragraphs of text to determine whether a service fits their needs.

* **The Root Cause of Pogo-Sticking:** Even when the `<h1>` matches the query, if a user lands on a page and must read 200 words of copy to verify *what* the service actually is and *how* it is delivered, they bounce back to the search results ("pogo-sticking").
* **The Core Law (Scope-Bounded):** **The hero section must achieve complete intent satiation within 1–2 seconds, requiring zero *paragraph* reading from the visitor.** This law is scoped to **Local Trades, Physical Services, and Real-World Technical Work**, where authentic in-situ work photography instantly confirms both *what* the service is and *how* it is delivered — one glance does what 200 words cannot. It does **not** license offloading the value proposition onto imagery for every business model. Applying it outside that scope produces the P0 defect documented in §B.2.

#### B. The Visual Satiation Standard — Two Branches
The above-the-fold region must communicate the full value proposition within 1–2 seconds. **What carries that message differs by business model, and applying the wrong branch is a P0 conversion defect.** Select the branch before auditing any hero.

1. **Local Trades, Physical Services & Real-World Technical Work — Visual-First:** Display an authentic, high-contrast photo of the technician or trade actively performing the service in-situ (e.g., plasterer actively applying a multi-finish coat, network engineer configuring a rack server). Authentic in-situ work photography functions as a *capability proof*: it confirms in a single glance that the trade is real, equipped, and already executing the exact job the visitor needs. Avoid staged handshakes, sterile stock business suits, or generic tools resting on a table. **Prohibit animated hero images or auto-playing videos**, as they bloat load times and create cognitive friction. Use a fixed, high-quality image instead.

2. **Software, SaaS, Digital Products & Complex Workflows — Text-First Hero & Typographic Visual Carrier:**

   > **🚫 ANTI-PATTERN (BANNED) — THE "SAAS DASHBOARD TRAP":** *"Display a composite UI screenshot displaying the specific use case actively solved in the product dashboard with real data, eliminating user guesswork about what the application looks like."* This is prohibited. A dashboard screenshot in the hero forces an uninitiated visitor to parse navigation rails, tables, metric widgets, filter chrome, and chart legends *before* they understand what the product does. To a prospect who has never opened the tool, that UI does not read as "capability" — it reads as **complexity, configuration burden, and a steep learning curve**, and it actively distracts from the pain being solved. It answers a question the visitor has not asked yet (*"what does it look like inside?"*) while leaving the question they *did* ask (*"will this fix my problem, and how long until it works?"*) unanswered — so they pogo-stick.

   **Mandate — the "Text-First Hero & Typographic Visual Carrier" approach:**
   * **Typography does the heavy lifting.** A short, declarative `<h1>` stating the *outcome* (not the product category) is the hero asset. Crisp, customer-centric copy is the primary carrier of the value proposition — not a screenshot.
   * **Headline contrast stages the reading hierarchy.** Size, weight and colour contrast between the `<h1>` and the subhead create a single 1–2 second scan path: outcome → mechanism → proof. The visitor's eye is *directed* down a deliberate hierarchy instead of left to wander a UI screenshot.
   * **The subhead immediately demolishes the primary objection.** The subhead must name and kill the top friction the prospect is silently raising — **time to value** ("live in 10 minutes, no implementation project"), **manual effort** ("syncs automatically — zero copy-paste"), or **learning curve** ("no training required, nothing to install"). Objection demolition is the job the dashboard screenshot pretends to do and cannot.
   * **Visuals must pass the "Amplification vs. Decoration" test.** Any visual placed in the hero must **amplify** a claim the copy already makes — demonstrating the specific mechanism, the proof artifact, or a before/after state — rather than merely **decorate** the layout or fill space. A visual that survives only because "the hero looked empty" fails the test and must be cut. Cropped single-interaction close-ups and outcome artifacts may pass; a full multi-panel product UI does not. Apply the test exactly as specified in `../../kirby-text-first-cro/SKILL.md`.

#### C. The Dual-CTA Skimmer Architecture & Above-the-Fold Social Proof
Searchers divide into immediate converters and visual skimmers. Implement a dual-anchor conversion framework:
1. **Primary Above-the-Fold CTA:** Mounted directly adjacent to the `<h1>` and the primary visual asset (e.g., high-contrast telephone click-to-dial button or "Get Instant Quote" form) within the initial 600px viewport.
2. **Above-the-Fold Social Proof:** Place hard numerical proof ("Billions Won", "10,000+ Cases") and embedded video testimonials directly below the hero section or immediately above the fold. Ensure embedded videos **do not autoplay**, as this is a hostile UX practice.
3. **Secondary Page-Bottom CTA:** Mounted at the terminal base of the page. Visual skimmers bypass all body paragraphs, scanning only section `<h2>` headings and supporting project photos. A prominent secondary CTA captures skimmers at the moment their visual audit completes.

#### D. Authority as a "Band-Aid" vs. Industrialized Bad UX
* Backlinks and PageRank merely get a page into Google's test rotation. If the page forces visitors to read dense copy or navigate confusing layouts, authority functions merely as a temporary band-aid.
* Mass-producing text-heavy AI content without visual clarity constitutes **"industrializing bad user signals"**, depressing site-wide NavBoost scores and triggering algorithmic demotion.

**Title Tag & Visual Satiation Checklist**
- [ ] Format all transactional page titles: `[Keyword] | [Benefit/Goal] | [Brand Name]`.
- [ ] Inject a friction-killer modifier (`£0 Call-Out`, `Free Tier`, `Same-Day SLA`) into Part 2 of title tags.
- [ ] Audit above-the-fold viewport: verify the hero explains the service in 1–2 seconds with zero paragraph reading required, using the branch that matches the business model (§5.5.1B).
- [ ] **Verify Hero Asset — Local Trades branch:** For Local Trades, Physical Services & Real-World Technical Work, confirm the hero image shows authentic in-situ work actively being performed — real technician, real job, zero stock fluff (no handshakes, no business suits, no idle tools on a table).
- [ ] **Verify Hero Asset — SaaS/Digital branch:** For Software, SaaS, Digital Products & Complex Workflows, confirm the hero uses a clean text-first typographic hierarchy with customer-first ("you") framing and a subhead that immediately demolishes the primary objection (time to value, manual effort, or learning curve) — with **no dashboard screenshot, table, or metric widget above the fold**.
- [ ] **Verify Hero Asset — both branches:** Ensure any hero visual is static (no animated GIFs or autoplay backgrounds) and passes the "Amplification vs. Decoration" test (`../../kirby-text-first-cro/SKILL.md`).
- [ ] **Verify Testimonials:** Position video testimonials high up the page for immediate social proof, but ensure autoplay is disabled.
- [ ] Deploy Dual-CTA layout: primary conversion action in initial viewport, secondary CTA at page terminal base.
- [ ] Audit site content for text-heavy walls — two branches: for Local Trades, replace conceptual exposition with authentic in-situ work photos; for SaaS/Digital, replace it with a text-first typographic hierarchy, customer-first ("you") framing, and objection-demolishing subheads. Deploy any UI walkthrough deeper in the page as a mid-funnel artifact — never above the fold.
- [ ] Replace all vague "platitudes" (e.g., "Experience the difference") with concrete track-record statistics.

---

### **5.10.1 The 3-Agent Autonomous SEO Audit Fleet & The 58% AI Overview Cannibalization Diagnostic**

*Source: Matt Diggity (The Search Initiative), "I Let AI Agents Run My SEO. Here’s what happened…". September 2026.*

Manual Google Search Console audits cannot systematically scale across growing URL inventories. Operating an automated 3-agent diagnostic fleet (running via automated workflows such as Make/n8n, GSC API, competitive web scrapers, and Claude) continuously extracts latent revenue from existing indexed URLs, reversing invisible traffic decay and generating immediate organic revenue.

#### A. The 3 Specialized SEO Agent Specifications
Each autonomous agent executes a distinct diagnostic mission governed by deterministic numeric filters:

```
                           ┌─────────────────────────────────────┐
                           │    GSC API & SERP Telemetry Feed    │
                           └──────────────────┬──────────────────┘
                                              │
            ┌─────────────────────────┼─────────────────────────┐
            ▼                         ▼                         ▼
┌───────────────────────┐ ┌───────────────────────┐ ┌───────────────────────┐
│ 1. Click Gap Agent    │ │ 2. Decay Detector     │ │ 3. Depth Scanner      │
│ Pos 3–20, >500 impr.  │ │ Rolling 90-Day Delta  │ │ Competitor DOM scrape │
│ Below-par CTR bounds  │ │ AI Overview 58% drop  │ │ Missing semantic gaps │
└───────────┬───────────┘ └───────────┬───────────┘ └───────────┬───────────┘
            │                         │                         │
            └─────────────────────────┼─────────────────────────┘
                                      ▼
                      ┌──────────────────────────────┐
                      │ Forced-Choice LLM Diagnostic │
                      │ • Single Primary Root Cause  │
                      │ • Confidence Score (1–10)    │
                      │ • Prioritized Action Brief   │
                      └──────────────────────────────┘
```

1. **Agent 1: The Click Gap Agent (SERP Inversion & CTR Optimization):**
   * **Target:** Pages that rank well on Google but fail to capture expected clicks due to uncompelling SERP presentation.
   * **GSC Filter Parameters:**
     * Average Position: 3.0 to 20.0.
     * Monthly Impressions: $\ge 500$.
     * **Below-Par CTR Thresholds:**
       * Positions 3–5: $\text{CTR} < 3.0\%$
       * Positions 6–10: $\text{CTR} < 2.0\%$
       * Positions 11–20: $\text{CTR} < 1.5\%$
   * **Automated Action:** Scrapes the top 10 ranking SERP competitors (titles, snippets, star ratings, and schema). Dispatches data to an LLM to generate 3 high-impact, friction-killer Title Tag variants (§2.18) to trigger click-selection inversion.
2. **Agent 2: The Decay Detector & The "Invisible Traffic Killer":**
   * **Target:** URLs that performed historically but are quietly losing momentum 30–60 days before traditional GA4 analytics alert human operators.
   * **GSC Filter Parameters:** Compares two rolling 90-day date windows (Trailing 3 Months vs. Prior 3 Months):
     * *Anomaly Condition A:* Organic clicks drop by $\ge 20\%$ between windows.
     * *Anomaly Condition B (The Invisible Traffic Killer):* **Impressions hold steady or rise, but clicks collapse.**
   * **The 58% AI Overview Cannibalization Benchmark:** Ahrefs empirical research proves that when Google injects an AI Overview or rich SERP feature above an informational or commercial query, the #1 organic ranking result suffers an average **58% drop in click-through rate**. Rank trackers show positions holding steady, while traffic quietly evaporates.
3. **Agent 3: The Depth Scanner (Competitive Completeness & Entity Gaps):**
   * **Target:** Underperforming pages that never achieved visibility due to competitive entity deficits.
   * **Automated Action:** Scrapes the top 3 ranking competitors for the target query. Counts word volume, maps heading hierarchy (`<h2>`/`<h3>`), and catalogues structural trust elements (comparison tables, pricing floors, FAQ schemas, and technical specifications). Generates a gap brief mapping the exact missing sections required to achieve competitive parity.

#### B. The Forced-Choice Diagnostic Prompt Architecture (Zero-Sycophancy)
Passing open-ended prompts (*"What is wrong with this page?"*) to LLMs produces generic, sycophantic, and hallucinated recommendations. Diagnostic agents must be constrained by a strict forced-choice protocol:

* **The Evidence File Package:** Feed the agent a structured JSON payload containing:
  1. Two-window GSC metrics (impressions, clicks, CTR, position deltas).
  2. Active SERP features (AI Overview present: Yes/No; PAA present: Yes/No).
  3. Competitor title tags, heading outlines, and word counts.
* **The Forced-Choice Constraint Prompt:**
  > *"You are a senior algorithmic SEO auditor. Analyze the attached multi-window performance and competitor evidence file. You are strictly forbidden from giving generic praise or hedging.*
  > 
  > *You must select EXACTLY ONE primary root cause from the following taxonomy:*
  > 1. *Stale Content (Temporal obsolescence of data/facts)*
  > 2. *Search Intent Shift (User expectation transitioned from informational to commercial/transactional)*
  > 3. *Entity Depth Deficit (Competitors cover critical sub-entities omitted on page)*
  > 4. *Weak CTR / Title Tag (Presentation failure on SERP)*
  > 5. *Competitor Surge (Entrenched authority outranking with superior brand telemetry)*
  > 6. *SERP Feature Cannibalization (AI Overview or PAA absorbing clicks while impressions hold)*
  > 
  > *Output requirements: (1) Selected Root Cause, (2) Confidence Score (1–10), (3) Diagnostic Evidence Rationale, (4) Exactly 3 prioritized atomic actions (Add, Edit, Delete)."*

#### C. The Machine-Readable "Slop Prescription" Output Schema (Coding Agent Ready)
Vague editorial feedback (*"make this sound more authentic"*) results in iterative hallucination loops. Diagnostic agents must compile audit findings into a deterministic JSON "prescription" payload that coding agents (Antigravity CLI, Claude Code) can parse and execute as surgical diffs without human translation:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "audit_type": "slop_prescription",
  "target_url": "https://berkshireitservices.co.uk/managed-it-support/",
  "file_target": "/src/pages/managed-it-support.html",
  "timestamp": "2026-09-03T17:00:00Z",
  "remediations": [
    {
      "pattern_id": "GRANDIOSITY_CONTRAST",
      "severity": "HIGH",
      "dom_selector": "section#hero p.lead",
      "target_string": "These aren't just IT services, they're your business's lifeline.",
      "replacement_string": "We resolve SME server, network, and Microsoft 365 outages across Berkshire with guaranteed 60-minute on-site SLAs.",
      "rationale": "Purges false-dichotomy elevation cliché; replaces with declarative SVO capability."
    },
    {
      "pattern_id": "RULE_OF_THREE_STACK",
      "severity": "MEDIUM",
      "dom_selector": "div.features-grid",
      "action": "RESTRUCTURE_LAYOUT",
      "instruction": "Replace symmetric 3-box generic SVG icon card stack with a 2-column comparative SLA benchmark table and instant pricing calculator widget."
    },
    {
      "pattern_id": "FORCED_LEVITY",
      "severity": "MEDIUM",
      "dom_selector": "section#faq div:nth-child(2) p",
      "target_string": "Don't let your printer drive you to drink—our geeks have got your back!",
      "replacement_string": "Our technicians provide same-day hardware troubleshooting and local network printer mapping.",
      "rationale": "Removes corporate levity trope signaling uncurated synthetic copy."
    }
  ]
}
```

**Autonomous Agent Fleet Checklist**
- [ ] Connect GSC API to an automation runner (Make / n8n) and filter for Pos 3–20 URLs with below-par CTR.
- [ ] Deploy 90-day two-window comparison to detect the 58% AI Overview click-collapse anomaly.
- [ ] Configure competitor DOM scrapers to audit structural entity depth gaps against top 3 results.
- [ ] Enforce the forced-choice diagnostic prompt architecture to eliminate agent sycophancy.
- [ ] Deliver weekly prioritized remediation briefs formatted as machine-readable "Slop Prescription" JSON payloads for direct coding agent execution.

---

### **5.11 The "Black Box SERP" Defense: Go-To URL Obfuscation & First-Party Telemetry Moats (Jesse Cunningham / Traffic Research Benchmark)**

```
┌────────────────────────────────────────────────────────┐
│ THE BLACK BOX SERP & DATA MOAT PARADIGM               │
├────────────────────────────────────────────────────────┤
│ LEGACY SCRAPING WORKFLOW (BROKEN):                     │
│ 1 Request ──> Raw SERP HTML ──> Direct URLs Parsed     │
│ Result: Cheap, instant rank tracking & API feeds       │
├────────────────────────────────────────────────────────┤
│ AUGUST 26 GO-TO INTERMEDIARY REWRITE (ACTIVE):         │
│ SERP Click ──> google.com/url (Tokenized) ──> Target   │
│ Result: Raw slugs hidden; 500–1,000 requests/keyword   │
│ => Rank trackers stall, API costs spike 100x–1,000x    │
├────────────────────────────────────────────────────────┤
│ FIRST-PARTY TELEMETRY DEFENSE (MANDATORY):             │
│ • Sever reliance on fragile 3rd-party SERP scrapers    │
│ • Ingest raw edge/server logs (Cloudflare / NGINX)     │
│ • Verify each entity under its real owner's GSC      │
│   property (no burner accounts/proxies or omissions)  │
└────────────────────────────────────────────────────────┘
```

#### A. The August 26 "Go-To" SERP URL Obfuscation Rollout
On August 26, Google confirmed an architectural update rewriting organic search result links across desktop and mobile SERPs:
* **Intermediary Redirect Injection:** Instead of rendering anchor tags with direct destination URLs (`href="https://example.com/target-page"`), Google dynamically wraps links in tokenized intermediary routing endpoints (`google.com/url?...` or `/goto/...`).
* **End-User Invariance:** For human searchers, browser navigation remains seamless—clicking a search snippet routes through Google's telemetry servers and redirects instantly to the destination page.
* **The "Black Box" Effect for Scrapers:** For automated crawlers, headless scrapers, and third-party SERP APIs, the raw destination URL and keyword slug path are completely masked within encrypted query parameters in the initial DOM response.

#### B. The 500x–1,000x Rank Tracker & SERP Scraping Cost Explosion (Traffic Research Benchmark)
An empirical investigation by *Traffic Research* ("What the black box SERP breaks for rank trackers, SERP APIs, and your attribution") documents catastrophic disruption across automated SEO tracking infrastructure:
* **The Request Multiplier:** Previously, an automated tool fetched all top 100 ranking URLs for a query via **1 single HTTP GET request** to the SERP. Under Go-To redirect masking, resolving the true destination URLs requires scrapers to simulate user sessions or follow every redirect chain across all SERP components (organic results, site links, carousels, local packs).
* **500 to 1,000 Requests Per Keyword:** A full SERP resolution now consumes **500–1,000 individual network requests per keyword**.
* **Downstream Tooling Failure:** Third-party rank tracking platforms (DataForSEO, SerpApi, legacy rank trackers) face massive compute cost increases, aggressive rate-limiting, and severe data latency. Attribution and position tracking pipelines relying purely on daily SERP scraping are structurally compromised.

#### C. Google's Data Moat & Search Middleman Elimination
The official Google justification cites "mitigating scraping abuse." The underlying economic reality is defensive:
* **Data Asymmetry Protection:** Google invests billions annually in crawling, indexing, and neural re-ranking (RankEmbed BERT, NavBoost). Downstream SEO software suites and frontier AI search wrappers scrape this curated index for fractions of a cent and commercialize downstream search interfaces.
* **Eliminating the Middleman:** Google is systematically severing cheap downstream data access to force users, developers, and advertisers to remain within its proprietary ecosystem (AI Overviews, Google Lens, conversational search).
* **The Social Contract Fallacy:** Webmasters and portfolio operators must abandon the assumption of an implicit "social contract" where Google provides open, scrapable ranking transparency. Google operates as an extraction-maximizing enterprise where web publishers are data inventory.

#### D. The Google Search Console (GSC) Portfolio Footprint Hazard
While Google Search Console provides un-obfuscated first-party search impressions, clicks, and average position data directly from Google's internal logs, using GSC across large multi-site or programmatic testing portfolios introduces fatal network footprint risks:
* **Administrative Graph Clustering:** Verifying multiple experimental microsites, programmatic test domains, or affiliate assets within a single Google Account or shared GSC property cluster exposes the entire portfolio to Google's entity and ownership mapping algorithms.
* **Algorithmic Contagion:** If an experimental site triggers a manual action (Scaled Content Abuse) or an algorithmic demotion (HCU / NavBoost suppression), that negative quality score can cross-contaminate other domains managed under the same administrative profile.
* **GSC Ownership Hygiene Protocol:**
  1. For each real business, client, or independent corporate entity, use its own owner-verified Google account and dedicated Search Console property (granting delegated practitioner access rather than mixing unrelated client domains in one admin workspace); never use burner accounts, residential proxies, or omitted Search Console verification to disguise common ownership ([`kirby-seo-deployment`](../../kirby-seo-deployment/SKILL.md) Module 7 §7.3).
  2. Keep unowned scratch/test labs out of production money-site Search Console properties (relying on server/edge log ingestion below without attempting ownership evasion).

#### E. The First-Party Telemetry Moat & Entity-Isolated Sensor Networks
Pair first-party edge/server log ingestion with properly verified, per-owner Search Console properties across independent entities:
* **Per-Entity Microsite Telemetry Isolation:** Measure each genuine standalone entity or business microsite under its real owner's verified property and first-party logs across niche verticals — never to conceal common operator ownership ([`kirby-seo-deployment`](../../kirby-seo-deployment/SKILL.md) Module 7 §7.3).
* **Edge & Server Log Ingestion:** Ingest raw HTTP access logs from edge infrastructure (Cloudflare Logpush, NGINX access logs, AWS CloudFront) into an internal database. Track organic landing page paths, referrer headers, client IP geography, and bot vs. human visit distribution directly.
* **Custom Analytics Dashboards:** Build an internal API and dashboard consolidating real-time first-party server telemetry. This creates a proprietary comparative data moat—revealing what ranks, converts, and decays across markets without blind spots.

**Black Box SERP Defense & First-Party Telemetry Checklist**
- [ ] Audit active rank-tracking subscriptions for data latency and API price spikes.
- [ ] Review Search Console properties to ensure unrelated client or independent entities use separate owner-verified accounts with delegated access per [`kirby-seo-deployment`](../../kirby-seo-deployment/SKILL.md) Module 7 §7.3.
- [ ] Exclude experimental scratch-test labs from production money-site Search Console properties.
- [ ] Configure edge-level access log ingestion (Cloudflare / NGINX) to capture raw inbound organic entry paths and referrer telemetry.
- [ ] Establish an internal telemetry database to monitor real traffic yield and keyword performance independently of third-party SERP scrapers.

---

### **5.12 Native First-Party AI Citation Tracking via Bing Webmaster Tools (AI Performance Diagnostic)**

*Source: Nico (AI Ranking Complete AI SEO Course 2026).*

Accurately measuring Generative Engine Optimization (GEO) performance has historically been impaired by Google Search Console aggregating AI Overviews with standard organic search impressions. Bing Webmaster Tools eliminates this opacity by providing dedicated first-party telemetry on conversational AI search inclusion.

#### A. The Strategic Role of Bing in AI Search
* **ChatGPT Search Foundation:** Microsoft Bing's web index and search API serve as the primary retrieval backbone powering OpenAI's ChatGPT web search capabilities.
* **Microsoft Copilot & Edge Integration:** Bing directly powers all consumer and enterprise Copilot generative answer workflows.
* **Proxy Indicator:** Domain performance within Bing's conversational index serves as a high-fidelity direct proxy for visibility across frontier conversational search agents.

#### B. The Bing Webmaster Tools "AI Performance" Report
Unlike third-party prompt-scraping tools that evaluate a tiny sample of synthetic prompts, Bing Webmaster Tools provides an un-siloed, empirical **AI Performance** telemetry dashboard capturing live user interactions across three critical metrics:
1. **Total AI Citations:** The exact mathematical volume of times domain URLs were cited as sources in generated AI responses over time.
2. **Average Pages Cited:** The distribution and depth of domain architecture actively ingested by AI reasoning engines (revealing whether citations are concentrated on a single viral asset or distributed across deep service hubs).
3. **Generative Query Strings:** The exact conversational prompts, questions, and complex long-tail queries where the domain was surfaced and linked.

#### C. Operational Tracking Protocol
1. **Immediate Verification:** Authenticate all primary money sites and content assets in Bing Webmaster Tools via automated Google Search Console synchronization.
2. **Monthly AI Telemetry Export:** On the first business day of each month, export the trailing 30-day AI Performance dataset.
3. **Citation Velocity & Breadth Monitoring:** Track month-over-month growth in Total Citations and Average Pages Cited. A declining Average Pages Cited metric indicates topical decay or stale content across supporting clusters.
4. **Attribution Cross-Referencing:** Cross-correlate query strings surfaced in Bing AI Performance with inbound entries logged via the Self-Reported AI Attribution Form (§5.1) to quantify downstream lead conversion rates from conversational search.

**Bing AI Performance Telemetry Checklist**
- [ ] Verify all portfolio domains in Bing Webmaster Tools.
- [ ] Review the "AI Performance" tab monthly for Total Citations, Average Pages Cited, and Query distribution.
- [ ] Identify pages experiencing declining citation velocity and schedule 30-day freshness updates (§2.3).
- [ ] Cross-reference top-performing citation URLs with local conversion funnels to ensure commercial CTAs are fully optimized.

#### D. 10-Source Citation Cluster & Server-Log Correlation (§5.12D — Videos 04 & 11 `eEQP8D3R7i4` / `Af9rvlVPQCQ`, directional, single-source)
* Pair Bing AI Performance exports with weekly `3–5×` multi-run (Module 9 §9.6) `ChatGPT vs. Perplexity vs. Google AI Mode` 10-source citation cluster audits (logging exact third-party listicles/domains dominating citations per topic) and correlate overall GSC impression/position shifts (AI Overviews are aggregated with organic impressions per intro above — apply §5.14A AI-feature reporting filters where available) with raw server/WAF bot-fetch logs (`OAI-SearchBot`, `ChatGPT-User`, `PerplexityBot`).

---

### **5.13 Google Search Console YouTube & Social Property Integration (Latent Query Harvesting)**

*Source: James Dooley & David Quaid (Edward Sturm Podcast Episode 1,142).*

Standard keyword research software provides an incomplete view of real-world user search demand. Linking verified social media and video streaming properties directly within Google Search Console unlocks a proprietary source of latent query demand.

#### A. The YouTube GSC Data Goldmine
When a company’s verified YouTube channel is associated with its Google Search Console property:
* **The Discovery Gap:** YouTube's internal studio analytics only display a rudimentary list of the top 10–20 search queries driving views.
* **The GSC Integration Multiplier:** Google Search Console reveals the complete, un-sampled query log—surfacing millions of long-tail impressions and video search queries that traditional keyword tools never index.
* **Latent Search Identification:** GSC logs reveal high-volume query strings where your video impressions are surging, but for which **no dedicated text page exists on your primary website**.

#### B. The Video-to-Article Rapid Deployment Loop
1. **Weekly GSC Query Inspection:** Filter GSC performance data for video properties, sorting by impressions descending.
2. **Identify Query Deltas:** Flag all search phrases generating $\ge 1,000$ impressions on YouTube that lack a dedicated on-site landing page.
3. **Deploy Standalone Service / Guide URLs:** Immediately publish dedicated articles or service pages targeting the exact query syntax identified in GSC, embedding the matching YouTube video at the top of the content (§4.2.1).
4. **Bidirectional Synergy:** The existing video provides immediate on-page dwell time and user engagement for the new webpage, while the new webpage passes contextual relevance back to the video.

**YouTube GSC Query Harvesting Checklist**
- [ ] Link verified YouTube channel and social properties within Google Search Console.
- [ ] Export video search performance reports monthly to identify high-impression query gaps.
- [ ] Scaffold atomic on-site pages for every video query generating $\ge 1,000$ impressions without an existing website URL.

---

### **5.14 Google Search Console AI Telemetry Opacity & The "Alternative-Seeking Return" Metric**

*Source: Google Search Console Performance Reporting / Edward Sturm Podcast Episode 1,158.*

Measuring generative search performance requires navigating Google's intentional reporting constraints and understanding the exact user interaction telemetry that triggers NavBoost demotions.

#### A. The Search Console AI Performance Reporting Gap
* **The Impression-Only Trap:** Google Search Console's dedicated AI feature reporting filters surface **Impressions only**, completely withholding click-through and CTR data for AI Overviews and AI Mode.
* **The Measurement Fallacy:** While Google advises enterprise CMOs to evaluate AI search success purely on "bottom-line business goals (leads, sales, signups)," concealing click metrics prevents site owners from quantifying search cannibalization. First-party server-side intake attribution (§5.1) and Bing Webmaster Tools AI Performance telemetry (§5.12) remain essential to track actual generative search traffic volume.
* **Google Merchant Center AI Reporting:** For e-commerce retailers, Google Merchant Center provides dedicated generative AI performance reports tracking product visibility in conversational shopping modules. Ensure product structured feeds maintain zero taxonomy errors to prevent AI filtering (Episode 1,081 benchmark).

#### B. NavBoost Telemetry: The "Alternative-Seeking Return" Metric
Search engine re-ranking models (NavBoost and RankEmbed BERT, §5.7) evaluate page usefulness not merely by initial dwell time, but by the user's post-session behavior:
* **The Definition of Intent Satiation:** A visit is classified as algorithmically successful if the user stays on-page to consume the solution, OR if they return to the SERP and **do not click an alternative result**.
* **The Fatal Demotion Trigger ("Alternative-Seeking Return"):** If a searcher bounces from your URL back to the SERP and subsequently clicks a competing domain's listing, NavBoost logs a definitive dissatisfaction signal. Multiple alternative-seeking returns trigger algorithmic ranking downgrades regardless of backlink strength. Above-the-fold content must instantly satiate the query intent to prevent alternative SERP exploration.

**Episode 1,158 Implementation Checklist**
- [ ] Ensure every new commercial or informational URL strictly implements the 4 Mandatory Keyword Anchor Points (Title, H1, URL slug, Sentence 1 opening).
- [ ] Add reality check note to `/llms.txt` deployments: recognize it has zero effect on Google Search or AI Overviews.
- [ ] Run regular conversational queries across target keywords to identify recurring third-party cited URLs for LLM Citation Intercept outreach.
- [ ] Audit Google Merchant Center product feeds against generative AI search requirements for e-commerce inventories.
- [ ] Verify above-the-fold content immediately satisfies primary query intent to eliminate "Alternative-Seeking Returns" in SERP telemetry.

---

### **5.15 The 1-Hour SEO Update Telemetry Protocol: GSC Striking Distance & Latent Association Filtering**

*Source: Edward Sturm podcast Episodes 1,114 & 1,169. September 2026.*

Extracting latent search demand from Google Search Console requires structured telemetry filtering to isolate high-impression queries that an existing URL partially satisfies but fundamentally undertargets.

#### A. Telemetry Extraction Parameters
Query the Google Search Console Search Analytics API (or export 90-day page-query performance datasets) using two strict telemetry filters:

```
┌────────────────────────────────────────────────────────────────────────┐
│             GSC 1-HOUR UPDATE TELEMETRY EXTRACTION MATRIX              │
├───────────────────┬──────────────────┬──────────────────┬──────────────┤
│ Cohort Tier       │ Position Range   │ Impression Floor │ Target CTR   │
├───────────────────┼──────────────────┼──────────────────┼──────────────┤
│ Striking Distance │ Pos 5.0 to 20.0  │ ≥ 100 impr / 90d │ < 3.0% CTR   │
│ Latent Authority  │ Pos 20.1 to 50.0 │ ≥ 50 impr / 90d  │ Any          │
└───────────────────┴──────────────────┴──────────────────┴──────────────┘
```

1. **Striking Distance Cohort (Positions 5.0 to 20.0):** Pages sitting on page 1–2 of Google. The URL is receiving search impressions for queries it currently fails to answer directly above the fold.
2. **Latent Authority Cohort (Positions 20.1 to 50.0 / Pages 3–5):** Queries where Google's semantic index has already associated the URL with the topic, despite the absence of intentional optimization. Pushing a page from position 45 to position 15 requires a fraction of the crawl and link equity of ranking a new page from scratch.

#### B. The Automated DOM Undertargeting Audit (Flagging Opportunities)
Once the query list is exported for a URL, execute an automated DOM comparison across the 4 anchor spots:
```python
# Pseudo-telemetry logic for Undertargeted Flag across 4 anchor spots
def audit_undertargeting(page_dom, page_url, gsc_query):
    query = gsc_query.lower()
    in_title = query in page_dom.title.lower() if page_dom.title else False
    in_slug = query.replace(" ", "-") in page_url.lower()
    in_h1 = any(query in h1.text.lower() for h1 in page_dom.find_all('h1'))
    in_sentence1 = query in page_dom.get_first_sentence().lower()
    
    # Flag as undertargeted if query is absent from Title or H1, or missing from >=2 of the 4 spots
    spots_matched = sum([in_title, in_slug, in_h1, in_sentence1])
    if spots_matched <= 2 or (not in_title and not in_h1):
        return "UNDERTARGETED_OPPORTUNITY"
    return "ALREADY_TARGETED"
```
* **The Flag Criteria:** If a query generates $\ge 100$ impressions but matches $\le 2$ of the 4 spots (or is missing entirely from `<title>` and `<h1>`), it is flagged as an `UNDERTARGETED_OPPORTUNITY`.

#### C. Architectural Seam: Telemetry-to-Execution Handoff
* **Telemetry Responsibility (This Skill):** Extract the data, apply the position/impression gates, run the DOM match audit across the 4 anchor spots, and produce the structured matrix:
  `[Target_URL, Latent_Query, 90d_Impressions, Avg_Position, Current_CTR, Undertargeted_Status]`
* **Execution Boundary:** Pass the output payload directly to `kirby-aiseo-skill` Module 2 (§2.19 & §2.29) for on-page injection into the top 4 anchor spots. **Do not rewrite copy or HTML tags in this telemetry skill.**

**1-Hour SEO Telemetry Checklist**
- [ ] Connect to GSC API or export 90-day search performance per URL.
- [ ] Run Striking Distance filter (Pos 5.0–20.0, Impr $\ge 100$, CTR $<3\%$).
- [ ] Run Latent Authority filter (Pos 20.1–50.0, Impr $\ge 50$).
- [ ] Compare query strings against current page 4 anchor spots (`<title>`, URL slug, `<h1>`, first sentence hook).
- [ ] Flag all high-impression queries failing the 4-spot check as `UNDERTARGETED_OPPORTUNITY`.
- [ ] Dispatch clean payload to `kirby-aiseo-skill` §2.19 for on-page injection.

---

### **5.16 The AEO Attribution Fog & Citation Surge Sensor Network**
*Source: Edward Sturm Ep. 1206 (David Quaid, Harpreet Singh, Gagan Ghotra).*

#### A. The Cookie-Less & Referral-Free Attribution Blindspot
When users query conversational AI engines (ChatGPT Search, Perplexity Pro, Google Gemini, Claude Artifacts), LLM citations routinely fail to pass traditional HTTP referrer headers or trackable cookie state:
1. **Referral Header Stripping:** AI platforms and native mobile apps frequently strip or generalize the `Referer` header to generic hostnames (`chatgpt.com`, `android-app://com.google.android.googlequicksearchbox`), collapsing traffic into direct sessions.
2. **Untracked URL Parameters:** Citation links embedded in synthesized answers typically omit campaign UTM parameters unless explicitly hardcoded into source metadata.
3. **The Zero-Click Synthesis Loop:** Prospects absorb the recommendation inside the AI interface and subsequently navigate directly via URL bar autocomplete, mobile bookmark, or a clean branded search query. In GA4, these high-intent buyers appear falsely as organic brand search or unattributed direct traffic.

#### B. The 3-Tier AEO Telemetry Sensor Standard
To pierce this attribution fog and quantify AI citation ROI, maintain an isolated sensory panel:
1. **Topic-Bucket AI Visibility & Multi-Run Fan-Out Probing:** Deploy the §5.10 Topic-Bucket Tracking Standard (10–20 prompt variants per bucket across commercial topic buckets, monitored on §9.6's rolling weekly probe cadence rather than waiting for monthly aggregates; Bing Webmaster Tools AI Performance and SE Ranking AI Overview tracker). Because LLM query fan-out is non-deterministic (`1 vs 9` sub-queries across identical runs), require **3–5x repeated runs per prompt plus multi-turn follow-ups** (Module 15 §15.3) and track **Synthesis Recommendation Share** (recommended in the answer body vs. footnote-only citation) alongside citation frequency and conversions across engine propagation lag windows (**Google AI Overviews: 2–4 weeks** vs. **ChatGPT Search: 60–120 days**).
2. **Branded Search & Direct Volume Surge Correlation:** When a target URL achieves citation status across major LLMs, log the timestamp and monitor for a 24-to-72 hour surge in:
   - Google Search Console brand query impressions and clicks.
   - GA4 Direct channel first-time user sessions on the cited root and product categories.
   - Sudden increases in direct form fills or checkout starts lacking paid campaign click IDs (`gclid`, `fbclid`).
3. **Cross-Channel Attribution Handoff:** Log correlated citation-surge timestamps in the telemetry ledger to attribute macro-conversion lift accurately, eliminating premature budget cuts to organic SEO and AEO assets.
4. **Day-30 Local Attribution & Positive/Negative AI Prompt Rerun (`kb_get("seo.local.service_pages_and_trust")`):** On local service estates, assign **page-level call tracking or CRM landing-page attribution** (preserving real local phone NAP parity / Phone Lock per §5.7.1) from Day 1, and at **Day 30** after launching trust/transparency pages (`/how-our-prices-work`, `/what-happens-when-you-call`), **rerun both positive buyer AI prompts** (`"best [service] in [town]"`, logged-out, 10–30×) **and negative buyer AI prompts** (`"is [brand] legit / hidden fees / reviews complaints"`) to verify claim neutralization alongside attributed call/CRM conversions.
