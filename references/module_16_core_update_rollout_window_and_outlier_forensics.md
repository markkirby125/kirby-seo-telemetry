# Module 16: Core Update Rollout Window & Mid-Rollout Competitor Outlier Forensics

*Source: Kasra Dash breakdown of the Nov 10, 2026 Google Core Update, relayed second-hand (unverified). Window, tool paths and steps below are a working method, not tested fact. Google's own guidance is to wait for the rollout to finish.*

### **16.1 Rollout Window & Core vs. Spam**
*   **Window:** Nov 10 – ~Nov 24, 2026 (global, all languages). Confirm start/end on status.search.google.com. Do not compare before/after GSC baselines until the rollout is marked complete **plus ≥7 full days** (~Dec 1, 2026).
*   Use the 14-day export method in Module 11 §11.2 Phase 1. Anchor the "after" window to the completion date + 7 days, not the start date.

| | Spam update (Module 11) | Core update (this module) |
|---|---|---|
| Mechanism | Binary policy enforcement (SAFE) | Holistic reassessment of relevance, satisfaction (NavBoost, see Module 5 §5.7), IR crawl cost |
| Typical casualty | Programmatic folder | Whole-site or topic-level |
| Recovery | Fix, then re-request | Usually waits for the next core update (`../../kirby-seo-timing-benchmarks/SKILL.md` Reference 01 row 9) |

### **16.2 Mid-Rollout Freeze Rule**
While the rollout is active: **log, do not remediate.**
1.  Capture dated snapshots per URL folder: clicks, impressions, avg position, and **zero-impression URL share** (URLs with 0 impressions over 28 days ÷ indexed URLs; use 90-day exports with `<90d` new/seasonal exemption before any post-freeze pruning per `../../kirby-local-seo/SKILL.md` Module 7 §7.10). Save to the telemetry sheet with the date.
2.  Log each volatility day (date, folder, direction). Do not infer a cause.
3.  Do **not** rewrite, prune, 301, or restructure pages. Record candidate actions in `seo_changelog.json` with `intervention_type: "OTHER"`, description starting `FREEZE-QUEUE`, to execute after settling (Module 15 §15.2).
4.  Allowed anytime: defect fixes (broken pages, factual/legal errors, security), logged as their own entries. Additive promo/nav links for a dated campaign (`../../kirby-seo-timing-benchmarks/SKILL.md` Reference 05 §5.5) are allowed; structural overhauls are not.
5.  After completion + 7 days: re-run Module 11 Phases 1–5 on the folder split, then release the queue one variable at a time (Module 15 §15.2).

### **16.2A Post-Settlement Nov 10 Core Update Forensic Baseline & 5 Failure Diagnostic Tags**
* **Nov 10 Core Update Forensic Baseline & 5 Failure Diagnostic Tags (Directional, Single-Source — Videos 07 & 10, `I26NAT6T6Gs` / `-KXTD5XEN34`):** Post-rollout diagnostic baseline (apply only after the §16.2 freeze + 7-day settle window closes and you hold ≥2 dated post-settlement snapshots, with Dec 1, 2026 as the earliest valid baseline). In a single-source audit (Kasra Dash, Nov 2026), `~86 of 172` tracked domains (`~50%`) were observed losing visibility during that period, attributed in that analysis primarily to off-topic informational drift (`"What is SEO?"` / `"Best cake recipe?"` examples — Kasra Dash). Independently of that single observation, classify impacted commercial client sites across five diagnostic failure tags (read-only labeling; never auto-remediate mid-rollout):
  1. **`MASS_LOCATION`:** Thin city/service swaps lacking unique local proof ([`kirby-local-seo`](../../kirby-local-seo/SKILL.md) Module 7).
  2. **`RANK_AND_RENT`:** Generic lead-gen shells without verifiable operating entity identity ([`kirby-source-context-topical-architect`](../../kirby-source-context-topical-architect/SKILL.md) Module 1 §1.2; [`kirby-seo-deployment`](../../kirby-seo-deployment/SKILL.md) Module 17 §17.6).
  3. **`MULTI_SITE_FOOTPRINT`:** Shared kits, reverse-image stock clones, or overlapping admin/Search Console ownership ([`kirby-seo-deployment`](../../kirby-seo-deployment/SKILL.md) §7.3).
  4. **`OFF_TOPIC_DILUTION`:** Unrelated informational blog bloat diluting core commercial focus ([`kirby-aiseo-skill`](../../kirby-aiseo-skill/SKILL.md) Module 20 §20.5).
  5. **`NO_VISUAL_SEMANTICS`:** For local trades and physical-service pages (per Module 5 §5.5.1B; SaaS/digital heroes remain text-first per §5.5.1B P0), stock-only/abstract hero slots lacking authentic in-situ proof ([`kirby-text-first-cro`](../../kirby-text-first-cro/SKILL.md) §7.1 / §21).

### **16.3 Mid-Rollout Competitor Outlier Forensics (Ahrefs)**
Purpose: understand what a surging competitor changed. Read-only; produces hypotheses, not actions.
1.  **Outlier detection (excluding directories/aggregators).** Ahrefs Keywords Explorer → *Position History* for the commercial target terms. Isolate genuine SMB/direct-competitor URLs that rose right after Nov 10 while the rest of the SERP stayed flat, **explicitly excluding third-party directories and aggregators (e.g., Yelp, Angi, HomeAdvisor, Trustpilot, Reddit)** whose domain-level authority swings during core updates distort page-level SMB comparisons (preserve this exclusion and track multi-aggregator SERP takeovers separately under **Aggregator SERP Displacement** — defined as category SERPs where directories/aggregators displace direct-service SMB results rather than SMB-vs-SMB shifts — so they never contaminate direct-competitor outlier baselines).
2.  **Historical DOM diff (Pre-Rollout Baseline vs. Surge Snapshot).** Ahrefs Site Explorer → *Page Inspect* on the surging direct-competitor URL → **Compare with** the pre-rollout baseline using this fallback order: `most recent pre-Nov-10 crawl → July → April vs. October`. Record added copy blocks, changed headings, reordered sections, net indexed/crawled URL count delta (Ahrefs Pages report or sitemap URL count), new internal links, or `<h1>`/title rewrites; log Paid Ads / Meta Ads Library activity separately under **Commercial Vitality Context** (causal-exclusion rule: Paid Ads activity is non-causal commercial context only and must never be conflated with direct-competitor DOM changes, per §16.4 below).
3.  **Link-velocity check (only if Step 2 shows zero DOM delta).** Site Explorer → *Referring Domains* sorted by **First Seen** to inspect domains acquired in the last 3–4 months (verify date-filter availability in your Ahrefs plan). Pair with `../../kirby-off-page-seo/SKILL.md` Module 25 filtration rules, **only if** Step 2 shows zero DOM delta AND `Organic traffic/positions` in *Page Inspect* show an unexplained initial drop (avoiding false-positive link witch-hunts).

### **16.4 Methodological Caveats (mandatory in any forensic output)**
*   **Tracker desynchronization.** Third-party rank trackers (Ahrefs/Semrush) are subject to late-2026 SERP scraper rate-limiting/obfuscation. A single-day jump mid-rollout may be transient turbulence. Require the move to persist across ≥2 snapshots, or confirm in the client's own GSC, before trusting it.
*   **Single-variable rigor.** A competitor's links seen months earlier do not prove they caused a core-update jump. Do not claim a cause without corroborating GSC or on-page evidence, and treat Paid Ads / Meta Ads Library activity strictly as non-causal Commercial Vitality Context (never a ranking/core-update cause). Label every forensic finding "Operational Hypothesis (Tier 3)" per [`kirby-agentic-marketing-fleet`](../../kirby-agentic-marketing-fleet/SKILL.md) Module 2. Test it with one isolated change (Module 15).
*   Ahrefs paths above are credit-metered. Follow the credit-gate in [`kirby-grounded-seo-auditor`](../../kirby-grounded-seo-auditor/SKILL.md) (`01_tool_stack_and_grounding.md` §4).
