# Module 6: The AI Behavioral Decay Mechanism (Pogo-Sticking at Scale)

*Source: Edward Sturm / The Edward Show, Episode 1167*

### **6.1 The Presentation Intent & Pogo-Sticking**
Search intent is fundamentally about **presentation**, not just topic coverage. When a searcher lands on a page, they expect an immediate resolution to their intent. If the answer is buried beneath filler content (e.g., decorative "eyebrows", repeated headings, bloated intros), the user will immediately bounce back to the search results (pogo-sticking).

### **6.2 Algorithmic Demotion at AI Scale**
Pogo-sticking is a catastrophic negative behavioral signal. Historically, Google exhibited baseline forgiveness for individual thin or poorly formatted pages on a domain. 

However, AI generation allows publishers to scale this structural flaw (e.g., deploying the identical "ultimate guide" template structure) across hundreds or thousands of pages simultaneously. When this occurs, the domain compounds bad behavioral signals much faster than a normal site. This rapid accumulation of negative telemetry triggers steep, algorithmic demotions that outpace traditional SEO penalties.

*For copywriting execution (BLUF / Sentence One Resolution, single-CTA discipline, and density rules), read `kirby-direct-response-copywriting/SKILL.md` Module 7.3. Do not look for a `references/` file in that skill.*

### **6.3 Measurement Checklist**
Track behavioral decay in first-party telemetry. Do not infer it from copy alone.

- [ ] **GSC (28-day window):** flag BOFU URLs whose CTR drops vs. the site baseline after publish or template refresh, despite stable impressions.
- [ ] **Analytics:** flag entrances with <10s engagement or immediate back-to-SERP (pogo) on those URLs.
- [ ] **Threshold:** if a shared template family is elevated vs. the rest of the site, stop further publishes of that template until Module 7.3 density rules are applied.
- [ ] **Above the fold (heuristic, unverified):** check that the answer lands in the first ~25 words per the BLUF capsule in `../../kirby-aiseo-skill/SKILL.md` Module 2 §2.28 (20-45 words; 20-25 on yes/no answers) and the first-sentence hook in §2.31. These word counts are working heuristics; track the effect through engagement telemetry, not as a ranking factor.
- [ ] Record the template ID, URL set, and date the decay started so later deploys can be compared.
- [ ] **Clarity behavioral diagnosis:** For ranking SEO pages with low conversions or high bounce rates, run segmented funnel drop-off recordings and rage-click/scroll/attention heatmaps per [`./module_17_clarity_behavioral_cro_telemetry.md`](./module_17_clarity_behavioral_cro_telemetry.md) (enforcing §17.4 consent & PII masking).
