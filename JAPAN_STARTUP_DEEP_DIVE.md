# Find a Billion-Dollar Startup We Can Actually Build
## A first-principles search across the Japanese economy — research, destruction, selection, and an investment-grade deep dive

**Prepared for:** two technical founders (AI/full-stack engineer + Japan-based technical co-founder, Mato-san)
**Date:** August 2026
**Method:** four commissioned live-research passes (macro, regulatory, and two adversarial competitive sweeps) → 34+ ideas generated → each destroyed with a 16-question gauntlet → survivors scored on a 14-criterion weighted matrix → one winner, one documented runner-up
**Stance:** optimized for truth, not excitement. Twenty-nine of thirty-four ideas are killed in writing, including several the founders probably liked.

---

## Table of Contents

1. **Phase 1 — Structural research** (labor collapse, demographics, sector snapshots, AI adoption gap, subsidy machinery, the immigration structural break, ecosystem lessons)
2. **Phase 2 — 34 ideas + 3 global controls**
3. **Phase 3 — Destruction** (22 killed, 7 merged, survivors named)
4. **Phase 3b — Final adversarial pass** (construction AI, subsidy AI, hotel AI killed; mid-market legacy confirmed GREEN)
5. **Phase 4 — Weighted scoring matrix**
6. **Phase 5 — Selection: Tsugite (継手)**
7. **Deep Dive** — Executive summary · Problem · Customer · Market (TAM/SAM/SOM) · Competitors · Why Now · Product vision · MVP week-by-week · Claude Code build plan · Technical architecture · Customer journey · Market map · Feature prioritization · Moat · GTM · Revenue model · 24 risks + risk matrix · SWOT · Brutal criticism (YC rejection + fixes) · Probability of success · Final verdict · 60-day launch checklist
8. **Appendix A** — Runner-up (foreign-worker support OS, 7.20)
9. **Appendix B** — Source basis & verification notes

**TL;DR:** Build **Tsugite (継手)** — an AI-native company that rescues Japan's mid-market from dying core systems (IBM i/AS400, オフコン, VB6-era) with a three-stage ladder: a ¥1.5–3M AI-generated system "Anatomy" (the sales wedge), fixed-price verified migration at roughly a third of SIer quotes (the revenue engine), and permanent hosted operation at ¥300–600K/month (the compounding ARR that makes it a venture-scale company rather than a dev shop). Demand is scheduled by published end-of-life dates (Hitachi 2027/2034, Fujitsu 2030/2035) and by the retirement arithmetic of the engineers who maintain these systems; the incumbent industry is priced and staffed such that it cannot follow; and adversarial research found no funded AI-native competitor in the tier. Weighted score 8.10/10 vs 7.20 for the runner-up. Estimated odds: 90% to $100K ARR, 70% to $1M, 30–35% to $10M, 3–5% to unicorn — with an unusually cheap kill-switch: the core market assumption is testable for under ¥2M in eight weeks.

---

# PHASE 1 — Structural Research: The Ground Truth

Before generating a single idea, here is the factual terrain as of mid-2026. Every number below is sourced (publication, year). This section matters because the winning idea must sit on top of an *irreversible structural force*, not a trend.

## 1.1 The labor market is not "tight" — it is structurally collapsing

- Recruit Works Institute ("Future Predictions 2040," 2023) projects a labor supply shortfall of **~3.41M workers by 2030 and 11M+ by 2040**. Every prefecture except Tokyo will be in severe shortage by 2040. Worst sectors: transport, construction, medical/care.
- Labor-shortage bankruptcies (人手不足倒産) hit a record **342 in 2024 (+82% YoY) and 427 in 2025** — a record for the third consecutive year (Teikoku Databank). 77% of the 2025 failures were companies with fewer than 10 employees. Construction alone: 113 failures.
- **51.6% of all Japanese firms report being short of full-time staff** (TDB survey, Oct 2025). Construction, information services, and hospitality exceed 60%.
- Total corporate bankruptcies exceeded 10,000 in 2024 for the first time in 11 years (Tokyo Shoko Research).

The critical interpretation: *companies in Japan are now dying from lack of people, not lack of customers.* Any product that substitutes or multiplies labor is a painkiller with a body count attached.

## 1.2 Demographics: the projections were too optimistic

- Births 2024: **720,988** (9th consecutive record low). Births 2025: **671,236**, the lowest since records began in 1899. TFR 1.14; Tokyo below 1.0 (MHLW, 2025–2026).
- The national IPSS projection did not expect births below 670K until ~2040. **Reality arrived 15 years early.**
- 29.4% of the population is 65+ (36.19M people, world's highest share; MIC 2025). Working-age population: 73.5M, down 16% from the 1995 peak, projected −31% by 2060 (OECD 2025).

Two consequences dominate everything else in this report:

1. **Domestic labor supply cannot recover within any startup's lifetime.** The workers who would enter the workforce in 2045 were already (not) born.
2. **Japan has quietly made a historic policy reversal: importing workers at scale.** This is the single largest under-priced structural change in the Japanese economy (detailed in §1.5).

## 1.3 Sector snapshots

**Logistics & construction ("2024 problem").** Overtime caps (960h/yr trucking, 720h/yr construction) took effect April 2024. NX Research Institute projects a **14.2% transport capacity shortfall in 2024, rising to 34.1% by 2030**. The revised Logistics Efficiency Law (April 2025) added documentation obligations. Construction labor-shortage bankruptcies broke 100/year for the first time in 2025.

**Caregiving.** MHLW needs **~2.40M care workers by FY2026 and ~2.72M by FY2040** — a ~570K shortfall at current trajectory. The 2024 care-fee revision (+1.59%) added a productivity-improvement bonus (生産性向上推進体制加算) and relaxed staffing ratios (3:1 → 3:0.9) for facilities adopting ICT. But operators are financially broken: special nursing homes posted an aggregate **−1.0% margin** (first-ever red, MHLW survey), and care-operator bankruptcies hit a record **176 in 2025** with 653 closures/dissolutions (TSR). Demand is mandated; money is not there.

**Hospitality/inbound.** Record **36.87M visitors in 2024 (¥8.1T spend); 42.68M in 2025** — first year above 40M (JNTO). 72.2% of surveyed accommodation facilities are understaffed (Kyodo survey, 2026); hotels leave rooms unsold for lack of staff. Japan is projected to be the most tourism-labor-short major market in the world (WTTC via Japan Times, 2025).

**Manufacturing & SMEs.** 3.36M SMEs = 99.7% of firms and ~70% of employment. The succession cliff: by 2025 **~2.45M SME owners are over 70 and roughly half (~1.27M firms — a third of all Japanese companies) have no successor**; METI projects ~6.5M jobs and ~¥22T of GDP at risk (METI/SME Agency; WEF 2025).

**Legacy IT ("2025 digital cliff").** METI's DX Report: up to **¥12T/year in economic losses from 2025** if legacy systems aren't modernized; ~80% of enterprises run legacy systems; IT engineer shortfall up to **~790K by 2030** (METI 2019). METI stood up a Legacy Modernization Committee (report May 2025). Important nuance from our competitive research: in 2025 the *tooling* layer of AI modernization was commoditized from above — AWS Transform (GA 2025, Toyota North America converted 40M+ lines of COBOL), IBM watsonx Code Assistant for Z, GitHub Copilot app modernization (GA Sept 2025), Fujitsu's Kozuchi-powered service (2026). Value is accruing to hyperscalers and SIers who own delivery risk, not to tool startups (bloop.ai, with $7.4M raised, illustrates the ceiling).

## 1.4 AI adoption: the gap IS the opportunity

- Individual generative-AI usage: **Japan 26.7% vs US 68.8%, China 81.2%** (総務省 White Paper 2025).
- Enterprise generative-AI usage: **Japan 55.2% vs US 90.6%, China 95.8%.** Large firms ~56% have policies vs ~34% of SMEs.
- Policy is maximally permissive: the **AI推進法 (AI Promotion Act)** — Japan's first AI law — came fully into force **Sept 1, 2025** with *no penalties*, an innovation-first stance explicitly opposite the EU AI Act. The AI Basic Plan (Dec 2025) declares the goal of being "the most AI-friendly country in the world." Copyright Article 30-4 still permits training on copyrighted works ("machine-learning paradise"), reaffirmed by the 2024 Agency for Cultural Affairs guidance.
- Distribution subsidy machinery exists and is under-exploited by startups: **IT導入補助金** (renamed デジタル化・AI導入補助金 for 2026) pays 1/2–2/3 of SaaS costs (cap ¥4.5M) *and requires SMEs to buy through registered vendors with pre-registered tools* — i.e., the government runs a lead-generation channel for SaaS vendors. The 省力化投資補助金 (~¥500B program scale) works the same way via a product catalog. Prefectural care-technology subsidies cover 1/2–3/4 of care software costs.

Interpretation: Japan is 3–5 years behind the US in AI adoption *with a government actively paying companies to close the gap*. For a startup, this is the rare case where being in a "lagging" market is an advantage: you can import proven playbooks ahead of local incumbents, and the state subsidizes your customer acquisition.

## 1.5 The under-priced structural break: labor immigration at scale

(Verified in detail in Phase 1b below — this became the foundation of the winning idea, so the evidence is presented separately and adversarially.)

## 1.6 Startup ecosystem context

- Japan startup funding: ~¥779B (2024), ¥761B (2025) — flat, concentrating into fewer, larger rounds (Speeda/INITIAL). The government's Five-Year Plan targets ¥10T/year by 2027 — still ~10x away, meaning capital supply will keep growing policy-driven.
- Reference points: Sakana AI ($135M Series B at ~$2.65B, Nov 2025 — Japan's most valuable startup), LayerX (¥15B Series B led by TCV, Sept 2025; 15,000+ customers for AI spend management), IVRy (¥10.6B cumulative; 40K+ accounts for AI phone answering), CADDi ($470M valuation, pivoted from marketplace to enterprise drawing-data SaaS), LegalOn ($50M Series E led by Goldman, US/UK revenue 4x YoY — proof a Japan-origin vertical AI company can go global).
- Lesson from the winners: every recent Japanese breakout is a **vertical workflow product with AI inside, sold to a labor-starved industry** — not a horizontal AI tool.

## 1.7 What Phase 1 rules IN and rules OUT

Ruled in (structural tailwinds a 2-person team can ride):
- Products that substitute scarce labor in specific workflows (not "assistants" — systems of record that do the work).
- Products whose demand is *created by regulation* (compliance = non-discretionary spend).
- Products sold to intermediary businesses that profit per-transaction from a growing flow (so we tax a growing river, not a shrinking lake).
- SME distribution via government subsidy channels.

Ruled out:
- Selling software to industries that are themselves insolvent (home care operators: record bankruptcies, −1.0% margins) unless subsidy fully pays.
- Tool-layer plays under hyperscaler platforms (legacy-migration tooling).
- Horizontal SME back-office AI (freee and MoneyForward are absorbing it with agent strategies; LayerX owns spend).
- Anything where the moat is "we called the API first."

## 1.8 Phase 1b — Deep verification: the foreign-labor structural break

Because this force underpins several candidate ideas, we verified it adversarially rather than taking the bull case on faith.

**The bull facts (all verified):**

- Foreign workers in Japan: **2,571,037 as of Oct 2025** — all-time high, growing ~12%/yr (MHLW, Jan 2026). Foreign residents crossed **4M for the first time** at end-2025 (+9.5% YoY; Immigration Services Agency, Mar 2026).
- 特定技能 (Specified Skilled Worker, SSW) visa holders: **390,296 at end-2025, +37% YoY**, sixth consecutive record. SSW-2 (indefinitely renewable) grew ~9.5x in one year to 7,955 (Nikkei/Jiji, Mar 2026).
- Government caps keep ratcheting up: the March 2024 cabinet decision set an SSW ceiling of 820,000 for FY2024–28 (2.3x the prior cap); the January 2026 decision set a combined cap of **1.23M through FY2028** (805,700 SSW across 19 fields + 426,200 under the new 育成就労 program across 17 fields).
- The **育成就労 (Employment for Skill Development) law** — passed June 2024, effective **April 1, 2027** — replaces the technical-intern program, legalizes job-changing after 1–2 years, mandates Japanese-language milestones (A1 at entry, A2 target), and replaces every 監理団体 with stricter, re-licensed 監理支援機関. This forces a system-wide re-tooling of the entire intermediary layer by 2027.
- The support layer is a statutory, recurring, paid workflow: **10,559 Registered Support Organizations (登録支援機関/RSOs)** must perform 10 mandated support duties per worker (pre-arrival guidance, housing setup, life orientation, quarterly interviews with worker and supervisor, complaint handling, etc.), charging an average of **¥28,386/worker/month** (Immigration Services Agency survey).

**The bear facts (equally verified — these killed the naive version of the idea in Phase 3):**

- The flagship compliance pain *shrank*: quarterly filings to immigration bureaus became **annual from April 1, 2025**. Quarterly interviews remain, but interview logging alone is thin software.
- The software shelf is crowded and cheap: 16+ products (ITreview, 2026) — dekisugi (¥29,800–39,800/month/org), Linkus (absorbed into LY Corp via the BEENOS take-private, May 2025), SMILEVISA, ビザマネ (from ¥9,300/month), noborder (~¥18,000/month). No large VC round in the category, ever. The best-funded attempt (one visa, ~¥450M raised 2019) effectively failed and was handed off.
- Government platform risk is real: MLIT already runs a *free, mandatory* worker-management system for construction SSW; the immigration e-filing system got a major free upgrade in January 2026 and online filings are now ¥500 cheaper than paper. Korea shows the end state: its EPS system nationalized the entire intake workflow, leaving no room for private SaaS.
- Political risk: the Takaichi government's January 2026 package tightens rules (permanent-residency income thresholds, arrears enforcement) and reframed caps as hard ceilings; the 2025 electoral rise of anti-immigration politics makes expansion politically fragile.
- An AI entrant already moved: Linc's "Global Hub Talent" (launching Jan 2026, per Nikkei) auto-generates immigration documents and targets 40–50K companies.

**Net read:** the *flow of workers* is one of the most durable growth curves in Japan (the demographic arithmetic gives no alternative), but the *compliance-form-filling software* layer around it is a commodity trap. Any winning idea here must capture the **service fee (¥28K/worker/month), not the software fee (¥1–3K)** — or must own a workflow the government will never nationalize. This distinction drives the Phase 3 verdicts.

# PHASE 2 — Idea Generation: 34 Candidates

Rules followed: no idea rejected at this stage; each idea states the buyer, the wedge, and the structural force it rides. Ideas marked ⚡ ride a regulatory forcing function; 👥 ride demographics; 🔓 ride an AI capability unlock.

| # | Idea | Buyer | One-line wedge | Force |
|---|------|-------|----------------|-------|
| 1 | Foreign-workforce compliance SaaS (SSW/育成就労 lifecycle: docs, filings, deadlines, multilingual worker app) | Registered Support Organizations (RSOs), employers | Automate the 10 statutory support duties + immigration filings | ⚡👥 |
| 2 | AI-native foreign-worker support company (services-as-software: BE the RSO, AI does 80% of the work) | Employers of SSW workers | Capture the ¥28K/worker/month support fee at software margins | ⚡👥🔓 |
| 3 | AI care-record system (voice → 介護記録 → LIFE submission → care-plan draft) | Care facility operators | Kill 2h/day of documentation per care worker | ⚡👥🔓 |
| 4 | AI-native legacy modernization factory for mid-market (VB6/Access/オフコン/IBM i → modern stack, fixed price, subscription after) | 100–1,000-employee firms with dying systems | 1/5 the SIer quote, AI does 80%, we host the result | ⚡🔓 |
| 5 | Enterprise legacy-migration *tooling* sold to SIers (COBOL analyzer/test-gen platform) | SIers | Multiply scarce SIer engineers | 🔓 |
| 6 | Drawing intelligence for SME job shops (図面 → similar-part search → quote) | 町工場 (small factories) | Quoting from drawings in minutes, not days | 🔓👥 |
| 7 | Construction estimation AI (blueprint PDF → quantity takeoff → 積算) | GCs and subcontractors | Automate the most hated pre-sales workflow in construction | 🔓👥 |
| 8 | AI phone agent for SMEs (Japanese phone culture) | Restaurants, clinics, SMEs | Never miss a call with 1.5 staff at the front | 👥🔓 |
| 9 | AI copilot for accounting firms (税理士事務所): journal automation across client books | Accounting firms (not SMEs) | One staffer handles 3x the clients | 👥🔓 |
| 10 | Medical billing (レセプト) audit AI for clinics | Clinics | Stop leaving reimbursement money on the table | 🔓 |
| 11 | Japanese medical scribe AI (電子カルテ layer) | Hospitals/clinics | Doctors face patients, not keyboards | 🔓 |
| 12 | Pharmacy 薬歴 AI | Pharmacies | Automate mandatory medication-history records | ⚡🔓 |
| 13 | SME succession micro-M&A platform with AI due diligence | Buyers/sellers of ¥50M–500M businesses | Make tiny acquisitions economically viable | 👥🔓 |
| 14 | Compliance/ops platform for 監理団体→監理支援機関 transition (2027 re-licensing) | 監理団体 (~3,000 orgs) | Everyone must re-tool by April 2027; be the new default | ⚡ |
| 15 | Hotel/ryokan back-office AI (multilingual guest ops, shift, OTA sync) | Mid-size hotels/ryokan | Run a 40-room property with 60% of the staff | 👥🔓 |
| 16 | Restaurant back-office AI (shifts, inventory, supplier orders by fax/LINE) | Restaurant chains 5–50 stores | The missing ops brain between POS and accounting | 👥🔓 |
| 17 | Logistics dispatch AI for charter trucking SMEs (2024-problem capacity optimizer) | 運送会社 (trucking SMEs) | Squeeze 15% more capacity from capped driver-hours | ⚡👥 |
| 18 | AI QA-documentation for manufacturing (検査成績書, ISO/IATF audit packs) | Manufacturing SMEs | Automate the paperwork that ships with every part | 🔓 |
| 19 | Tribal-knowledge capture for retiring engineers (interview AI → SOPs/manuals) | Manufacturers losing veterans | Bottle 40 years of 暗黙知 before March retirement | 👥🔓 |
| 20 | Municipal government document AI (自治体 DX) | Local governments | Drowning administrations, shrinking staff | 👥 |
| 21 | Subsidy application copilot (補助金 discovery → business plan → application) | SMEs + consultants (診断士/行政書士) | Tap the multi-trillion-yen subsidy machine without consultants' 15% cut | 🔓 |
| 22 | Immigration-paperwork automation for 行政書士 (immigration lawyers) | 行政書士 offices | 10x case throughput per licensed professional | ⚡🔓 |
| 23 | Excel-to-app generator for Japanese enterprises (generative UI over Excel hell) | Mid-market IT departments | Replace macro-Excel with real apps, no SIer | 🔓 |
| 24 | Japanese contract review AI | Legal departments | (LegalOn's territory) | 🔓 |
| 25 | Property-management AI (賃貸管理: tenant comms, renewals, 重説 prep) | Property management companies | One manager per 500 units instead of 200 | 👥🔓 |
| 26 | Elder guardianship (成年後見) administration platform | Professional guardians, family courts adjacents | Mandatory reporting for a doubling population | 👥⚡ |
| 27 | AI Japanese-language coach for foreign workers (JFT/JLPT + workplace Japanese) | Employers/RSOs (B2B2C) | 育成就労 mandates A1→A2 progression from 2027 | ⚡👥🔓 |
| 28 | Defense/OSINT document intelligence for Japan's security agencies | Government | Defense budget doubling, zero modern software vendors | ⚡ |
| 29 | Semiconductor supply-chain compliance AI (Kumamoto/Rapidus vendor onboarding) | Fab suppliers | New fabs, imported compliance regimes | ⚡ |
| 30 | Food-factory HACCP + traceability records AI | Food manufacturers | Mandatory HACCP since 2021, still on paper | ⚡🔓 |
| 31 | Insurance sales-compliance AI (FSA crackdown on mis-selling) | Insurance agencies | Record every pitch, flag violations before the regulator does | ⚡🔓 |
| 32 | Teacher administrative AI (成績所見, 保護者連絡, 部活 admin) | Schools/boards of education | Teachers work 60-hour weeks, half on paperwork | 👥 |
| 33 | AI for 社労士 (labor/social-insurance specialists): procedure automation across clients | 社労士 offices | The e-Gov filing layer for 2.5M foreign + 60M domestic workers | ⚡🔓 |
| 34 | Cross-border EC export copilot for Japanese SME brands (listings, compliance, logistics docs) | SME brands | Weak yen + Japan brand premium, zero export staff | 🔓 |

Plus three deliberately-global ideas generated to test whether Japan is even the right starting point:

| # | Idea | Note |
|---|------|------|
| G1 | Global AI test-harness generator for legacy codebases (dev tool) | Distribution from Japan is a handicap; hyperscalers loom |
| G2 | Deel-for-Asian-blue-collar-migration (Vietnam/Indonesia/Philippines → Japan/Korea/Taiwan rails) | Enormous, but origin-country recruiting is a regulatory and ethical minefield |
| G3 | Agentic back-office for aging-society SMBs, built in Japan, sold to Korea/Taiwan/Germany next | This is a *sequencing strategy*, not a single product — noted for Phase 5 |

# PHASE 3 — Destruction

Every idea gets attacked with the same weapons: Why will this fail? Why has nobody won? Why now? Which incumbent kills it? Is AI necessary or is this a feature? Can two people build the MVP in under two months? Is there willingness to pay (WTP)? Can a hyperscaler or a YC batch kill it? What hidden complexity is lurking?

Verdicts: ☠️ KILLED (fatal flaw) / 🩸 WOUNDED (survives only in a modified form) / ✅ SURVIVES (goes to Phase 4).

**#1 Foreign-workforce compliance SaaS — ☠️ KILLED (as pure SaaS).** The market already delivered its verdict: 16+ products, price ceiling ~¥40K/month per organization, zero large funding rounds ever, and the best-funded attempt (one visa, ¥450M) failed. The core pain shrank 75% when quarterly immigration filings went annual (April 2025). Government platforms (MLIT's free construction system, the upgraded free e-filing system) cap the upside; Korea's EPS shows the state can nationalize the whole workflow. Buyers (10,500 RSOs averaging ~37 workers each) are tiny, fragmented, and many will die in the 2027 re-licensing. Form-filling AI is being commoditized this year (Linc, Jan 2026). Selling shovels here means selling ¥18,000/month shovels to insolvent miners. The *flow* is golden; this way of taxing it is not.

**#2 AI-native foreign-worker support company (services-as-software) — ✅ SURVIVES.** Same river, different tax point: capture the ¥28,386/worker/month service fee, not the ¥1–3K software fee. Nobody has won because every RSO is a services shop with services economics — no one has rebuilt the support operation itself around AI (multilingual agent handles 90% of consultations; humans do the four physical duties). Attack it: Is this a startup or an agency? The 2027 transition forces 3,000 監理団体 to re-license — a once-in-a-generation redistribution of ~450,000 workers' support contracts. Political risk is real but cuts intake *growth*, not the installed base of 2.57M workers. Hidden complexity: physical duties (airport pickup, housing) require local presence — solvable via subcontractor network, but that's operational drag. Hyperscalers will never do this (regulated, licensed, Japanese, physical). YC can't copy it (needs the license, the language, the presence). Biggest wound: scaling requires hiring support staff ahead of revenue, and the business is valued like tech-enabled services unless AI genuinely holds 80%+ gross margin. Survives to Phase 4 with that question mark attached.

**#3 AI care-record system — ☠️ KILLED.** Our adversarial research was unambiguous. The system-of-record layer (billing/請求 + LIFE certification) is an oligopoly — Kaipoke (56,900 facilities), ほのぼのNEXT (~71,900), Wiseman, カナミック — and they are shipping the AI wedge themselves (Wiseman voice-record option, March 2026; CareKarte acquired exaWizards' Hanasuto; Kaipoke partnered with Welmo claiming 95% record-work reduction). The buyers are collapsing: record 176 care-operator bankruptcies in 2025, aggregate margins near zero, purchases driven by lumpy prefectural subsidies. Voice-to-record is a feature of the billing system, and the billing system is taken. A two-person startup here sells a feature to a bankrupt customer against an incumbent with the lock-in. Dead.

**#4 AI-native legacy modernization factory for the mid-market — verdict deferred to Phase 3b (final research pass), preliminarily ✅.** The enterprise tier is commoditized from above (AWS Transform, watsonx, Copilot modernization GA 2025, Fujitsu Kozuchi 2026) and owned by SIers at the delivery layer. But our research found **no funded AI-native player in the sub-enterprise tier** (VB6/Access/オフコン/IBM i at 100–1,000-employee firms) — a tier SIers increasingly *decline* because their engineers are scarce and the projects are "too small." The forcing functions are hard-dated (Fujitsu mainframe exit, OS end-of-life dates, retiring RPG/COBOL engineers). Key destruction questions — real WTP at this tier? typical project pricing? failure rates? — answered in Phase 3b below.

**#5 Legacy-migration tooling for SIers — ☠️ KILLED.** bloop.ai ($7.4M, stalled) is the control experiment. Tooling without delivery risk gets squeezed between hyperscaler platforms (free-ish, improving monthly) and SIers who want services margin, not your license fee. Japanese SIers build their own (Fujitsu Kozuchi) or buy IBM's. A two-person startup selling a COBOL analyzer to NTT Data is a rounding error in their procurement system. Value accrues to whoever owns delivery risk or the account; a tool startup owns neither.

**#6 Drawing intelligence for job shops — 🩸 WOUNDED → merged into #4/#18 thinking.** CADDi already proved the enterprise version (Drawer, $470M valuation) and — crucially — *abandoned the small-factory segment* (terminated CADDi Manufacturing, July 2024) because 町工場 can't pay SaaS prices. That exit is the market telling you the segment's WTP: near zero for tools, however painful the quoting workflow. Survives only as a *feature* of something that touches the money (quoting → order intake), which is a marketplace business with brutal cold-start economics that CADDi itself retreated from. Killed as a standalone; the underlying capability (drawing understanding) resurfaces inside idea #18.

**#7 Construction estimation AI — verdict deferred to Phase 3b.** Construction has the most labor-shortage bankruptcies (113 in 2025), >60% understaffed firms, and 積算 is skilled, hated, pre-sales work. The question is the competitive shelf — answered below.

**#8 AI phone agent — ☠️ KILLED.** IVRy: ¥10.6B raised, 40,000+ accounts, ¥2,980/month entry price, 96 of 99 industry categories, T2D3+ growth, moving upmarket with a Series D war chest. 94 Japanese voice-AI startups mapped in 2025. Two founders entering this in 2026 are late to a won category. The only openings are deep verticals (clinics, care), which IVRy's coverage claim says they already touch. Dead on distribution math.

**#9 Accounting-firm copilot — 🩸 WOUNDED, then killed on channel math.** The pain is real (average 税理士 age ~60, staff shortage) and the incumbent channel software (TKC, JDL, MJS) is ancient. But freee and MoneyForward both run accountant-channel programs and are racing to agentic bookkeeping ("この月の経理をまとめて処理," MF 2026); the AI journal-entry startups that existed (e.g., in the receipt-OCR wave) were absorbed or squeezed. The accounting firm's system of record is the tax-filing software — regulated, certified, and owned by incumbents with 40-year relationships. You'd be a plugin to TKC or a feature of freee. Killed: the wedge doesn't own the workflow's spine.

**#10 レセプト audit AI — ☠️ KILLED.** The レセコン (billing terminal) vendors own the data and the desk; the audit-rules knowledge is real but incumbents (and the payer side) are deploying AI checks; selling to 100,000 clinics one at a time at ¥20–30K/month is a decade of grind against vendors with installed hardware. AI is necessary but the distribution is impossible for two people.

**#11 Japanese medical scribe — ☠️ KILLED.** Crowded (Ubie plus a wave of scribe startups), gatekept by電子カルテ vendors with closed APIs, hospital sales cycles of 12–24 months, and the transcription layer is being commoditized by frontier models. A feature of the EMR, and the EMR is taken.

**#12 Pharmacy 薬歴 AI — ☠️ KILLED.** Kakehashi's Musubi won this exact wedge years ago and has expanded across pharmacy ops. Nothing left for a newcomer but crumbs.

**#13 Succession micro-M&A platform — ☠️ KILLED.** The pain is real (1.27M successor-less firms) but this is a services/marketplace business wearing a software costume: deals need trust, banks, and licensed intermediaries; M&A総研 and Batonz already industrialized the mid and small tiers respectively; AI due diligence is a feature they bolt on. Two technical founders have no unfair advantage in a relationship brokerage.

**#14 監理団体→監理支援機関 transition platform — 🩸 WOUNDED → absorbed into #2.** The April 2027 re-licensing is a genuine once-per-generation window: every one of ~3,000 監理団体 must re-tool under stricter audit rules, and the operational guidelines are still being finalized — incumbentless terrain. But as pure software it inherits idea #1's disease (tiny fragmented buyers, government-platform risk, form-filling commoditization). Its correct form is as the *wedge and timing* for idea #2: enter exactly when the old intermediary layer is forcibly demolished. Merged.

**#15 Hotel/ryokan ops AI — verdict deferred to Phase 3b.** Demand-side facts are spectacular (42.68M visitors, 72.2% of properties understaffed, rooms going unsold for lack of staff). Question is the shelf: tripla, Kotozna, PMS incumbents. Answered below.

**#16 Restaurant back-office AI — ☠️ KILLED.** Lowest-margin, highest-churn SMB segment in the economy; Infomart/クロスマート own supplier ordering; POS vendors (USEN, Square, スマレジ) own the counter and are bolting on AI; freee/MF own the books. Death by a thousand incumbents, each with distribution.

**#17 Trucking dispatch AI — ☠️ KILLED.** Real pain (34.1% capacity shortfall projected by 2030) but the buyer is a 20-truck company with 2% margins whose dispatcher IS the owner's brother-in-law; Hacobu, ascend, モノフル and telematics incumbents crowd the segment; data integration with 30-year-old 運行管理 systems is a swamp. WTP incompatible with the integration cost.

**#18 Manufacturing QA-documentation AI (検査成績書, ISO/IATF audit packs) — 🩸 WOUNDED.** Genuinely overlooked: every shipped lot needs inspection certificates; ISO/IATF audits consume weeks; the documents are structured, bilingual (export), and drawn from measurement devices + drawings — a perfect LLM+vision workload no one owns. But: fragmented buyers (the same low-WTP 町工場 from #6), MVP needs measurement-device integrations (Mitutoyo ecosystems), and quality managers are conservative. Survives to Phase 4 as a dark horse, scored honestly.

**#19 Tribal-knowledge capture — ☠️ KILLED.** Beautiful story, no repeatable buyer or trigger. "Knowledge management" is where enterprise software goes to die: the value shows up years later, the champion retires (literally), and the deliverable is unverifiable. Consulting firms already sell this as engagements. No wedge, no urgency, no metric.

**#20 Municipal document AI — ☠️ KILLED.** Right pain, wrong procurement. Fiscal-year budgets, RFPs written for incumbents (NEC/Fujitsu/Hitachi run 1,700 municipal systems), the government's own standardization program (自治体システム標準化) freezes discretionary spend. Two founders would spend 18 months winning one ¥3M pilot. LGWAN network isolation adds hosting complexity. Dead for a small team.

**#21 Subsidy application copilot — verdict deferred to Phase 3b.** The subsidy machine is enormous and structurally permanent (it's how Japan does industrial policy), consultants extract 10–20% success fees, and jGrants gives digital rails. Question: who's already there and does the 行政書士法 restrict unlicensed application support? Answered below.

**#22 Immigration-paperwork automation for 行政書士 — 🩸 WOUNDED → absorbed into #2.** Real niche (immigration filings are a licensed monopoly of ~50,000 行政書士, of whom a few thousand specialize in immigration; caseloads are exploding with 4M+ foreign residents), and the buyers profit per case. But it's a ¥20–50K/month tool sold to solo practitioners — a nice ¥300M-revenue business, not a venture outcome, and Linc's AI launch (Jan 2026) targets exactly this. Its real value: 行政書士 partnerships become a *channel* inside idea #2. Merged.

**#23 Excel-to-app generator — ☠️ KILLED.** Category-defining incumbents already at scale (kintone/Cybozu domestically; Retool, Glide, plus every frontier lab's app-generation features globally). A horizontal capability race directly in the blast radius of OpenAI/Anthropic/Google releases. Exactly the "hyperscaler kills it in one release" pattern the destruction test exists to catch.

**#24 Contract review AI — ☠️ KILLED.** LegalOn raised $200M+, has the market, and is expanding globally with OpenAI as a partner. Done.

**#25 Property-management AI — 🩸 WOUNDED, then killed on incumbents.** 賃貸管理 software (いい生活, ITANDI (GA technologies), リクルートの業者間サイト) owns the workflows and data; ITANDI is already AI-forward. Tenant-comms AI is a feature. The interesting sub-wedge (multilingual tenant support for foreign residents — 4M and growing, most landlords won't rent to them) is real but is a marketplace/guarantor business (services + underwriting), not a two-founder software play. Killed with a note: the foreign-resident housing pain resurfaces as a *module* inside idea #2 (housing support is one of the 10 statutory duties).

**#26 Guardianship administration — ☠️ KILLED.** The market is administered by family courts and bar associations moving at geological speed; guardians are mostly solo professionals paid ~¥2万/month per ward by court schedule; no budget holder can pay venture-scale prices. Social value high, venture value nil.

**#27 AI Japanese-language coach for foreign workers — 🩸 WOUNDED → absorbed into #2 as a module.** The 2027 law creates *mandatory* language milestones (A1 entry, A2 target) for ~426,000 育成就労 workers — a regulation-created education market where the *employer* pays (they must fund the training). Standalone, it fights Duolingo-class consumer alternatives and race-to-the-bottom eLearning vendors; as the language-compliance module of the #2 platform (progress tracking doubles as visa-compliance evidence), it's a wedge with a moat. Merged.

**#28 Defense/OSINT — ☠️ KILLED (for these founders, now).** Budget is doubling, vendor vacuum is real, and Japan lacks an Anduril/Palantir analog. But: security clearances, procurement cycles measured in years, the 経済安全保障 framework still forming, and a foreign co-founder is a real handicap in classified work. Right space, wrong team configuration, wrong stage of life for a 2-week-MVP strategy. Revisit at Series B scale.

**#29 Semiconductor supply-chain compliance — ☠️ KILLED.** Niche of a niche; buyers are either giant (TSMC — unsellable-to by a startup) or tiny suppliers who'll use whatever the fab mandates. Consulting revenue at best.

**#30 Food-factory HACCP AI — ☠️ KILLED.** Mandatory since 2021, yes — but enforcement is light (guidance-based), the fine for noncompliance is negligible, and food factories run on 2% margins with the least software-ready workforce in manufacturing. Compliance without enforcement teeth generates no WTP. (Contrast: immigration compliance, where violations cost you your license and your workforce.)

**#31 Insurance sales-compliance AI — 🩸 WOUNDED, then killed on market structure.** FSA pressure is real post-Bigmotor/損保 scandals, and recording+flagging sales conversations is a strong LLM workload. But the buyers who matter are a handful of mega-agencies and insurers with in-house IT and NRI/NTT Data relationships; the long tail of 90,000 small agencies is consolidating away. Enterprise sales against SIers with two people: no.

**#32 Teacher admin AI — ☠️ KILLED.** The most sympathetic pain on the list and the worst procurement in the economy (boards of education, fiscal-year budgets, MEXT pilot dependence, zero teacher purchasing authority). Every education startup in Japan for 20 years has hit this wall.

**#33 社労士 copilot — 🩸 WOUNDED.** Attractive on paper: every foreign worker multiplies social-insurance paperwork; 社労士 have licensed-monopoly filing rights, profit per client, and e-Gov APIs exist; SmartHR sits adjacent but serves employers, not 社労士 offices. Killed as the *primary* bet: the offices are tiny (average <5 staff), price-anchored by ancient incumbent software (Cells, オフィスステーション), and the wedge overlaps with what SmartHR/freee人事労務 are absorbing from the employer side. Noted as a future channel for #2 (社労士 refer foreign-worker employer clients). 

**#34 Cross-border EC export copilot — ☠️ KILLED.** BEENOS/Buyee built exactly this infrastructure for 20 years (and LY Corp just bought it for ¥53.8B); Shopify + agent plugins are commoditizing listing translation/compliance. A features business between two platform layers.

**G1 Global test-harness dev tool — ☠️ KILLED.** Direct blast radius of every frontier lab's coding-agent roadmap; distribution from Japan into US dev-tool market with zero network: the worst possible arena for these founders.

**G2 Deel-for-Asian-migration — 🩸 WOUNDED → long-term vision for #2, not the start.** The full rails (origin-country recruiting, testing, remittances, credentialing) touch broker regimes in Vietnam/Indonesia/Philippines that are corrupt, regulated, and physically operational. As an *end state* after owning the Japan-side receiving infrastructure, it's the billion-dollar shape of idea #2. As a starting point, it's a way to burn three years and $5M learning why Deel started with contractor payroll for software companies, not manual laborers.

**G3 "Build in Japan, sell to aging Asia/Europe" sequencing — not an idea; adopted as strategy filter for Phase 4.** Korea's workforce crosses the same demographic cliff ~8 years behind Japan; Taiwan ~5; Germany is already importing 200K workers/year. Whatever wins must have this expansion path.

## Destruction scoreboard

- ☠️ Killed outright: 22 (ideas 1, 3, 5, 8, 9, 10, 11, 12, 13, 16, 17, 19, 20, 23, 24, 26, 28, 29, 30, 32, 34, G1)
- 🩸 Wounded/merged into survivors: 7 (6→18, 14→2, 22→2, 25→2, 27→2, 31, 33→2-channel, G2→2-vision)
- ✅ Through to Phase 4: **#2 (AI-native foreign-worker support company)**, **#18 (manufacturing QA-doc AI, dark horse)**, plus the three Phase 3b deferrals: **#4 (mid-market legacy modernization)**, **#7 (construction estimation AI)**, **#15 (hotel ops AI)**, **#21 (subsidy copilot)**.

# PHASE 3b — Closing the deferred verdicts (final research pass)

**#7 Construction estimation AI — ☠️ KILLED.** The exact wedge (PDF blueprint → symbol recognition → quantity takeoff → estimate) is already served from below and above. Below: incumbent takeoff software at **¥3,800/month** (アークシステム ヒロイくんIII), ナカシマ「拾いの匠AI」(41→15 min takeoffs), Panasonic's AI takeoff (2024). Above: **H2Corporation's AI積算** — the identical product, 99%-accuracy claims, ¥310M raised then a pre-Series A extension **led by NEA (Dec 2025)**, distributed by 大塚商会, now scaling into the US; 燈 (Akari), the construction-specialist LLM company, took ¥5B from Mitsubishi Electric at a **¥105.1B valuation**; KKG claimed the interior-fitout vertical (2025); CraftBank raised ¥3.8B with ¥400B of quotes on-platform. Two founders arriving in 2026 are the fourth-funded team into a wedge with a ¥3,800/month price anchor. Dead.

**#21 Subsidy application copilot — ☠️ KILLED, by law.** The revised 行政書士法 (effective **January 1, 2026**) codifies that preparing subsidy applications for compensation is exclusive licensed work — up to 1 year imprisonment or ¥1M fine — explicitly capturing consultants and 診断士. The dominant monetization (10–20% success fees) is now criminal for unlicensed players. Meanwhile the Digital Agency published a **free jGrants REST API and an official open-source MCP server**, making "subsidy search AI" a weekend project, and category leader Stayway owns the 50-bank distribution channel — yet has only raised ~¥350M total, which tells you the prize size. A regulatory door slammed shut and the data layer got commoditized in the same 15 months. Dead.

**#15 Hotel/ryokan ops AI — ☠️ KILLED.** The space consolidated: tripla (TSE 5136) is profitable and compounding (FY10/2025 revenue ¥2.77B, +48%; 3,369 facilities; rolling up Southeast Asia via acquisitions), the PMS layer is an oligopoly (TAP 1,700 facilities; Oracle OPERA; HOTEL SMART 4,500 facilities), and the graveyard is instructive — Bebot pivoted to government, MagicPrice/空 pivoted beyond hotels, aiPass stalled at seed. Every prior attempt discovered the same ceiling: hotel-software ACVs of ¥500–800K/year cannot carry a venture. The demand-side pain (72.2% understaffed) is real; the budget isn't. Dead.

**#4 AI-native mid-market legacy modernization — ✅ SURVIVES, upgraded to front-runner.** The final pass confirmed the GREEN verdict with hard evidence:
- **Forced deadlines, verified:** Fujitsu ends mainframe manufacturing FY2030 and support FY2035 (the "2035 cliff" — committed publicly); Hitachi VOS3 sales end November 2027, support end December 2034; NEC exited office computers. These dates cannot be lobbied away — the vendors themselves are leaving.
- **A quantified, aging captive market:** 5,000–10,000 Japanese companies still run IBM i (AS/400); **46.2% of their IT staff are in their 50s and another 15.7% are 60+** — over 60% within a decade of retirement; 72.3% of these firms already report system-staff shortage (エイジレス survey, 2025).
- **Broken incumbent supply:** typical mid-market core-system rebuilds run ¥20–80M with a **47.2% failure rate** (Nikkei Computer survey — dated 2018, but the canonical figure); SIers are capacity-starved (790K engineer shortfall by 2030) and prioritize enterprise accounts, structurally declining the sub-¥100M tier.
- **Nobody funded is here:** the only AI-native entrant found is エイジレス (free RPG-analysis PoC with Liaro, May 2025, no disclosed funding). NTT Data (tsuzumi for COBOL), TIS (Xenlon), Fujitsu (Kozuchi) all aim at enterprise. The regional-bank channel (DX subsidiaries with SME trust and no migration delivery capability) exists and is **unexploited**.

**#18 Manufacturing QA-doc AI — ✅ survives to scoring** as the dark horse, with its known wounds (fragmented low-WTP buyers, device-integration MVP drag).

**#2 AI-native foreign-worker support company — ✅ survives to scoring** with its known wounds (ops-heavy, political tail risk, founder-fit gap on the multilingual operations side).

---

# PHASE 4 — Scoring the survivors

Three survivors. Weights reflect what actually kills or compounds a two-person, capital-light company (weights sum to 100).

| Criterion | Wt | #4 Legacy Factory | #2 Worker Support OS | #18 QA-Doc AI |
|---|----|----|----|----|
| Market size | 10 | 8 | 9 | 6 |
| Urgency of pain | 10 | 9 | 8 | 5 |
| Founder-market fit | 10 | **10** | 6 | 8 |
| Speed to MVP/revenue | 8 | 8 | 5 | 8 |
| Technical defensibility | 7 | 7 | 6 | 6 |
| AI leverage | 8 | **10** | 8 | 8 |
| Distribution | 7 | 6 | 7 | 4 |
| Virality | 3 | 2 | 3 | 2 |
| Willingness to pay | 9 | **9** | 8 | 5 |
| Expansion potential | 6 | 8 | 9 | 6 |
| Long-term moat | 7 | 7 | 8 | 5 |
| Competition (10 = least) | 6 | 8 | 7 | 7 |
| Capital efficiency | 5 | 9 | 6 | 8 |
| Global potential | 4 | 7 | 8 | 6 |
| **Weighted total (/10)** | | **8.10** | **7.20** | **6.16** |

Scoring notes (the three decisive gaps):

1. **Founder-market fit (10 vs 6).** Idea #4's product *is* Founder 1's stated superpower — using frontier coding agents to read, test, and rewrite systems at unreasonable speed — multiplied by Mato-san selling trust to Japanese mid-market executives in Japanese. Idea #2 requires building a multilingual (Vietnamese/Indonesian/Tagalog) human-operations company under an immigration license; neither founder brings that DNA. This is the single biggest gap and it is structural.
2. **Speed to revenue (8 vs 5).** #4's first dollar is a ¥1.5–3M assessment engagement closeable in weeks from a warm intro. #2's first dollar requires RSO registration (months), staff, and per-worker fees of ~¥25K/month — hundreds of workers before the revenue is even visible.
3. **Willingness to pay (9 vs 8, but different quality).** #4's buyer faces a dated existential deadline with a ¥80–200M SIer alternative (or a "we can't take the project" rejection); paying ¥30–60M to escape is the *cheap* option. #2's payers are cost-sensitive intermediaries — real money, but fought for ¥1,000 at a time.

Idea #2 wins on market romance (the demographic river) and #18 never overcomes its distribution problem. The gap between 8.10 and 7.20 is not "nearly tied."

---

# PHASE 5 — Selection

**Winner: Idea #4 — an AI-native legacy-modernization company for Japan's mid-market. Working name: 継手 / Tsugite** (the carpentry joint that splices old timber to new — the technique that lets thousand-year-old temples keep standing).

**One-sentence thesis:** Japan's mid-market runs on systems whose vendors have announced their departure and whose maintainers are retiring on a schedule you can read off a census table, the incumbent service industry is structurally unable to serve them (no capacity, wrong cost structure, 47% failure rate), and frontier coding agents just collapsed the cost of the *one* input that was scarce — which means two people can now sell what twenty-person SIer teams used to sell, at a third of the price, with software margins, and convert every rescue into permanent recurring revenue by running the modernized system afterwards.

**The business model in one line:** *Assess for ¥2M → migrate fixed-price for ¥30–60M → host and evolve for ¥300–600K/month forever.* The projects are the customer-acquisition channel; the hosted platform is the company. Ten years out, Tsugite is not a dev shop — it is the operator of record for hundreds of Japanese mid-market core systems, compounding ARR like a vertical Constellation Software where AI, not acquisition capital, is the accumulation engine.

**Runner-up (documented, not tied):** Idea #2, the AI-native foreign-worker support company. It rides the single most inevitable force in the Japanese economy and its April 2027 regulatory demolition window is real. For a founding team that included a Vietnamese- or Indonesian-speaking operator, it would likely *win*. It is written up in Appendix A so it can be revisited if the founders' circumstances change.

---

# DEEP DIVE: TSUGITE (継手) — The AI-Native Modernization Company

---

## Executive Summary

**Company:** Tsugite (working name) — an AI-native firm that rescues Japanese mid-market companies (50–1,000 employees) from dying core systems: IBM i (AS/400) RPG, office computers (オフコン), VB6/Access, and aging client-server 基幹システム.

**The problem:** 5,000–10,000 Japanese companies run their order management, inventory, billing, and production planning on IBM i alone; hundreds of thousands more run VB6/Access-era systems. The people who understand these systems are retiring now (60%+ of IBM i staff are over 50), the platform vendors have posted departure dates (Fujitsu: mainframe manufacturing ends FY2030, support FY2035; Hitachi VOS3: sales end 2027, support 2034), and METI has warned of up to ¥12T/year in economic losses. The traditional escape route — a SIer rebuild at ¥80–200M — fails 47% of the time, and increasingly the SIer simply declines the project because its engineers are consumed by enterprise accounts (the 790K-engineer shortfall). The mid-market is trapped between a dated cliff and an industry that cannot serve it.

**The product:** a three-stage ladder. (1) **Anatomy** (解体新書): a ¥1.5–3M, two-week AI-generated forensic reconstruction of the customer's system — every program, table, screen, batch job, and business rule, in Japanese, with a migration risk map. No one else can produce this artifact at this price; it converts an unquantifiable fear into a scoped plan, and it is the sales wedge. (2) **Migration**: fixed-price (¥30–60M typical), module-by-module strangler migration onto a modern stack, verified by an auto-generated behavioral test harness that replays years of the legacy system's actual input/output behavior — the moat is *verification*, not code conversion. (3) **Run**: the modernized system is hosted and operated by Tsugite for ¥300–600K/month, with change requests that used to be impossible now delivered weekly. Stage 3 converts every project into permanent ARR — the company compounds like a vertical Constellation Software, with AI instead of acquisition capital as the accumulation engine.

**Why now (compressed):** (a) frontier coding agents crossed the capability threshold in 2024–2026 — reading a 500K-line RPG codebase, generating equivalence tests, and rewriting it module-by-module is now a supervised-AI workload, not a 20-person-year human one; (b) the EOL clock started ticking publicly in 2022–2025; (c) the maintainer retirement wave is arithmetic, not forecast; (d) the incumbent industry's unit economics (人月 pricing) prevent it from following a fixed-price attacker down-market without destroying its own P&L — a textbook innovator's dilemma; (e) our adversarial research found **zero funded AI-native competitors** in this tier in Japan.

**Why these two founders:** the product is literally "use Claude-Code-class agents to comprehend and rebuild systems faster than anyone believes possible" (Founder 1's stated superpower) sold on trust, in Japanese, to conservative regional executives (Mato-san's home turf). Capital required to first revenue: near zero — the first Anatomy engagement is closeable within 8 weeks of starting.

**Honest expected outcome:** ~90% probability of a real business (¥100M+/yr), ~30–35% probability of a ¥1.5B+ ($10M ARR) company, ~3–5% probability of unicorn scale. The unicorn path requires the Run platform to become the dominant operator of mid-market core systems in Japan and then in the global IBM i base (~100K companies worldwide). The downside case is a profitable, boring, high-margin services firm — a soft landing most startup ideas do not offer.

---

## Problem

### What it feels like from inside the customer

Take a composite drawn from the verified statistics: a 240-employee industrial-parts wholesaler in Gifu, ¥9B revenue. Order entry, inventory, invoicing, and rebate calculations run on an AS/400 installed in 2003, running RPG programs written between 1995 and 2012 by four people. Two have retired; one is 61; one left for a SIer. The 61-year-old, Tanaka-san, is the only human who knows why the rebate program treats March differently (a 2009 tax change, handled with a hardcoded date). The company president knows three facts: (1) if Tanaka-san is hospitalized, the company cannot change *anything* — new sales tax rule, new bank format, new customer's EDI requirement — ever again; (2) the local SIer quoted a rebuild at ¥120M over 24 months, with the fine print making schedule slips the customer's problem — and the *regional* SIer that installed the machine stopped taking rebuild work entirely in 2023; (3) a peer company attempted exactly this rebuild and abandoned it after ¥60M — consistent with the canonical 47.2% failure statistic.

So he does what most of his 5,000–10,000 peers are doing: nothing. Each year of nothing raises the eventual cost and lowers the number of people alive who can help. This is not a "digital transformation" aspiration — it's an unexploded bomb with a countdown that matches the Japanese census.

### How customers "solve" this today, and why each path fails

| Today's option | Why it fails |
|---|---|
| **Keep maintaining** (pay ¥2–6M/yr hardware+support, beg retirees to consult) | Maintainer supply is arithmetic: >60% of IBM i staff over 50; retirees die, forget, or charge ¥150K/day. Every year the option narrows. |
| **SIer full rebuild** (¥80–200M, 18–36 months) | 47% failure rate; SIers decline mid-market work (capacity crisis); requirements-definition-first waterfall re-specifies from human memory — the memory that is retiring. |
| **Package/ERP replacement** (SAP/OBIC/大塚商会 SMILE etc.) | "Fit to standard" breaks the custom workflows that ARE the company's edge (rebate logic, industry EDI quirks); mid-market lacks staff to run an ERP program; famous failure mode. |
| **Automated conversion tools** ("リホスト/リライト" — RPG→Java transliteration) | Produces "Java that only the machine loves": unreadable transliterated code that preserves the maintenance crisis in a new language. Solves the platform EOL, not the people EOL. |
| **Do nothing until the event** | The event arrives as a hardware failure, a retirement, or a mandated format change (e.g., bank protocol sunset) — then the migration happens anyway, in crisis mode, at maximum price. |

### Why existing products fail structurally

The industry's unit of sale is the **person-month**, and its scarce input is the **bilingual engineer** (one who reads both RPG and modern stacks). AI collapses the cost of exactly that input, but incumbents cannot pass the collapse on: their revenue *is* the person-month. A SIer that migrates a customer 5x faster bills 5x less. This is why Fujitsu's Kozuchi tooling and NTT Data's tsuzumi-for-COBOL are aimed at *enterprise* accounts (where the absolute project sizes stay huge) and why nobody has repriced the mid-market. The mid-market can only be served by a company whose economics were born AI-native — where a 5x speedup is margin, not cannibalization.

---

## Customer

**Who signs the check:** the president (社長) or managing director (専務) of a 50–1,000-employee company — often the founder's son or grandson, aged 45–65, non-technical, personally anxious about the Tanaka-san problem. Note: *not* the IT department — most of these companies have 0–3 IT staff, and the IT person is often Tanaka-san himself, who may perceive the project as his obsolescence (objection to be managed: we position him as the indispensable oracle and hire his knowledge into the Anatomy).

**Beachhead (first 50 customers):** IBM i (AS/400) users in wholesale/distribution (卸売) and discrete manufacturing in central Japan (Aichi/Gifu/Shizuoka/Osaka–Kansai belt) — the densest concentration of both offcon installs and Mato-san-reachable regional business networks. Wholesale first because: schema-heavy, algorithmically boring (orders/inventory/pricing — ideal for AI equivalence testing), low regulatory surface, and acute EDI-driven change pressure.

**Early-adopter profile (the "desperate and dated"):** (1) named RPG maintainer is 60+, or already gone; (2) received and choked on at least one SIer quote; (3) faces a dated external trigger — hardware lease end, vendor support letter, bank/EDI format sunset, or the Fujitsu/Hitachi EOL letters now landing in mailboxes; (4) owner-operated so the decision cycle is one dinner, not a committee.

**Expansion markets, in order:** (2nd) VB6/Access/Delphi departmental systems — enormous long tail, lower ACV, near-zero marginal cost once the factory runs; (3rd) Fujitsu/NEC offcon and small-mainframe refugees as the 2027–2035 letters land; (4th) SIers themselves, white-labeling the factory for the projects they currently decline (they become channel, not competitor); (5th) global IBM i base — ~100K companies worldwide, with dense pockets in the US Midwest, Germany, and Italy whose mid-markets have the *same* demographic problem and where "the Japanese company that fixed 300 of these" is a credible brand.

---

## Market

All yen figures annualized; sources per Phase 1/3b research.

- **TAM — Japan legacy modernization services:** ¥751.5B (FY2023) growing to ~¥1.06T (FY2025E) per ITR-cited industry tracking; METI frames the do-nothing cost at up to ¥12T/yr. Add the run/maintenance layer (what companies already pay: ¥2–6M/yr × hundreds of thousands of legacy estates) and lifetime TAM this decade comfortably exceeds **¥5T cumulative**.
- **SAM — the abandoned tier:** 5,000–10,000 IBM i companies × ¥30–60M migration = **¥150–600B one-time**, plus the VB6/Access long tail (conservatively 30,000+ meaningful departmental systems × ¥5–15M = ¥150–450B), plus Run hosting at ¥3.6–7.2M/yr per rescued system — a **¥20–70B/yr recurring layer** if the tier converts over 10–15 years. Call SAM ≈ ¥40–80B/yr through 2035.
- **SOM — 5-year honest case:** 6 migrations in year 1–2 (founder-led), scaling via the factory to ~40/yr by year 5 → ~100 cumulative migrations ≈ **¥3.5–5B cumulative project revenue + ¥400–700M ARR in Run** exiting year 5. That's a ¥1.5–2B/yr revenue company at year 5 with 60–75% blended gross margin — before any global expansion.
- **Timing curve:** demand is not smooth — it arrives in waves keyed to announced dates: Hitachi VOS3 sales end (Nov 2027), Fujitsu mainframe manufacturing end (FY2030), support ends (2034/2035), plus continuous retirement events. Each letter from a vendor is a marketing campaign we don't pay for. The market's *peak* is 2028–2034; entering 2026 means building the factory and reference base exactly one wave early — the correct surfboard position.

---

## Competitors

| Competitor | What they are | Where they win | Where they lose to Tsugite |
|---|---|---|---|
| **NTT Data / TIS / Fujitsu / Hitachi SIers** (Xenlon, Kozuchi, tsuzumi-for-COBOL) | Enterprise modernization factories | ¥500M+ mainframe programs, government, banks; delivery armies; balance-sheet trust | Structurally cannot serve ¥30–60M deals (人月 economics, capacity crisis); their AI tooling protects their own margin, doesn't reprice the market |
| **Regional SIers / 専業 migration shops** (システムズ, ミガロ, NCS&A…) | Labor-based migration services | Local relationships, platform niche expertise | Same scarce-engineer cost base; transliteration-quality output ("Java only a machine loves"); no hosting/Run model; aging workforce themselves |
| **AWS Transform / IBM watsonx Code Assistant for Z / GitHub Copilot modernization** | Hyperscaler agentic tooling (2025 GA wave) | Global enterprise, AWS/IBM-committed accounts, huge R&D | Tools, not outcomes: require a sophisticated buyer with engineers to drive them. Nobody in Gifu can consume them. They may become OUR suppliers (we can use any of them inside the factory) |
| **エイジレス × Liaro** (RPG-analysis AI PoC, 2025) | Only Japanese AI-native signal found | First-mover noise in IBM i analysis | Unfunded, staffing-company DNA, assessment-only (no delivery risk, no Run); validates the wedge more than it contests it |
| **Package ERP** (OBIC7, SMILE, GRANDIT, SAP B1) | Replace-don't-migrate | Standardizable businesses; vendor ecosystems | Fit-to-standard kills the custom logic that IS the mid-market firm's edge; implementation still needs the scarce engineers |
| **Do-nothing + retiree consultants** | The real market leader (~80% share) | Zero upfront cost, zero perceived risk | Loses automatically, on a schedule — every retirement and EOL letter transfers share to whoever is positioned |
| **Hidden competitor #1: the customer's nephew with ChatGPT** | DIY AI modernization | Free | Catastrophic on 基幹システム (no test harness, no EBCDIC/gaiji handling, no liability); their failures will *create* rescue demand |
| **Hidden competitor #2: a funded copycat, 2027+** | Fast follower after our references exist | Could outraise us | Must climb the same trust ladder reference-by-reference; our pattern library and Run lock-in compound with a 2-year head start |

**Honest competitive risk ranking:** the dangerous one is not on this table yet — it's a LayerX-class domestic team noticing the same GREEN space with ¥5B behind them. Speed to 10 references is the entire game (see GTM).

---

## Why Now

1. **The capability unlock is 2024–2026 vintage.** Reading a whole legacy codebase (million-token context), autonomously tracing data lineage, generating behavioral test suites, and sustaining multi-hour agentic rewrite sessions became commercially reliable only with the current model generation. In 2021 this business was impossible at any price. The cost of the scarce input (bilingual system comprehension) fell ~50x and is still falling — and *every* frontier-lab release widens our margin while leaving our moat (trust, delivery risk, verification corpus) untouched.
2. **The deadlines were published in 2022–2025.** Fujitsu (2030/2035), Hitachi (2027/2034), NEC offcon exit. Japanese mid-market executives respond to vendor letters, not visions; the letters are now arriving on their own schedule, for free, forever.
3. **The demographic forcing function is now, not projected.** The engineers who wrote 1990s RPG are 55–70 today. Each year ~5–8% of the remaining knowledge base retires. 2026 is early enough that most systems still have a living oracle to interview (Anatomy quality is higher NOW than it will ever be again) — a subtle but real first-mover asymmetry.
4. **The incumbents' hands are tied by their own P&L.** 人月 pricing cannot chase fixed-price AI delivery down-market without self-destruction, and the enterprise backlog (¥12T cliff + 790K engineer shortfall) guarantees they stay busy elsewhere through the 2020s.
5. **Government tailwind without government dependence.** METI's cliff campaign and the 2025 Legacy Modernization Committee legitimize the purchase conversation; the AI推進法 (Sept 2025) removes regulatory drag on AI-delivered services. But unlike subsidy-driven markets (see the killed care-records idea), no budget line needs to exist for our customer to buy — their motive is survival.
6. **Why didn't this already happen?** Because the three required ingredients never coexisted: (a) engineers who could wield frontier coding agents at expert level (a 2024+ species), (b) willingness to take fixed-price delivery risk on unglamorous 基幹システム (VC-backed talent historically chased consumer/SaaS), (c) Japanese-language mid-market sales DNA. This founding team is the coincidence.

## Product Vision

### The three-stage ladder

```
 STAGE 1: ANATOMY (解体新書)        STAGE 2: MIGRATION (架け替え)        STAGE 3: RUN (運用)
 ¥1.5–3M · 2 weeks                 ¥30–60M fixed · 4–10 months          ¥300–600K/month · forever
┌──────────────────────┐          ┌──────────────────────────┐        ┌─────────────────────────┐
│ Ingest: RPG/COBOL/   │          │ Strangler migration,     │        │ Tsugite hosts, monitors, │
│ VB6 source, DDS/DDL, │  ─────▶  │ module by module:        │ ─────▶ │ patches, and EVOLVES     │
│ CL jobs, screen maps,│          │ · behavior harness first │        │ the system:              │
│ DB snapshots, job    │          │ · rewrite (not trans-    │        │ · change requests in     │
│ logs, ops interviews │          │   literate) into clean   │        │   days, not "impossible" │
│                      │          │   TS/Postgres services   │        │ · compliance updates     │
│ Output: living spec —│          │ · dual-run old vs new    │        │   (tax, bank formats)    │
│ every program, table,│          │   until byte-equivalent  │        │   shipped proactively    │
│ rule, dependency, in │          │ · cut over per module    │        │ · quarterly business     │
│ Japanese, + risk map │          │                          │        │   review with president  │
│ + fixed-price quote  │          │ Old system retires with  │        │                          │
│                      │          │ a party, not a funeral   │        │ ← THE COMPANY LIVES HERE │
└──────────────────────┘          └──────────────────────────┘        └─────────────────────────┘
   Sales wedge & data              Revenue engine & references           Compounding ARR & moat
```

### Magic moments (what makes customers evangelize)

1. **The Anatomy reveal.** Two weeks after handing over source tapes, the president sees his own company's nervous system on one screen — including the three programs nobody knew existed and the rebate rule only Tanaka-san remembered, now written down in Japanese. Every prior vendor started by asking *him* what the system does. We *tell him*, with receipts. This moment closes migrations.
2. **The dual-run dashboard.** During migration, a screen shows yesterday's real transactions flowing through both systems with a green "100.00% equivalent" badge (and every divergence explained). Fear of the 47%-failure statistic dies here.
3. **The first "impossible" change request.** Three weeks after cutover, the president asks for something he's wanted for nine years (customer-specific pricing on the web portal). It ships in six days. That story travels the 商工会議所 dinner circuit faster than any advertisement.

### UX philosophy

The customer-facing product is deliberately boring: their familiar workflows, faithfully preserved (screens can even mimic 5250 keyboard flows for the veteran clerks — F-keys and all), progressively enhanced. The radical technology is entirely backstage. In this market, *boring is the feature*; surprise is the enemy. Internally, the factory tooling optimizes for auditability: every AI-generated artifact (spec claim, test, code module) carries provenance links back to legacy source lines, because "show me why" is what sells to engineers-of-record and what protects us in disputes.

---

## MVP — What to build first

**Scope discipline: the MVP is the Anatomy product for IBM i only,** plus the harness generator skeleton. Not the migration platform, not multi-stack. One artifact, sellable in 8 weeks.

### Week-by-week (weeks 1–8)

| Week | Build (Founder 1 + Claude Code) | Market (Mato-san) |
|---|---|---|
| 1 | RPG/DDS/CL parsers → typed IR (use tree-sitter grammars where they exist; LLM-assisted parsing for dialects); repo layout; eval corpus from public RPG code | List 100 target companies (IBM i job postings, 大塚商会/ベル・データ user-community rosters, prefectural 工業会 directories); draft the "Tanaka-san letter" |
| 2 | Static analysis: call graphs, file/field lineage, dead-code detection; DB2/400 schema ingester | 20 discovery calls; recruit 2 design partners (free Anatomy in exchange for reference + testimonial rights) |
| 3 | LLM comprehension pipeline: per-program summaries → subsystem narratives → business-rule extraction w/ source-line provenance; Japanese output templates | Visit design partner 1; collect source + schema + 3 months of job logs (NDA + security checklist ready) |
| 4 | Anatomy report generator v1 (HTML + PDF): system map, module inventory, rule catalog, risk/effort scoring; human-review workflow for every AI claim | Run partner-1 oracle interviews (structured, recorded, feeding pipeline) |
| 5 | Deliver Anatomy #1; measure: % of rules confirmed correct by the oracle (target >90%); fix the misses — this metric IS the product | Partner 1 walkthrough with president; capture reaction; iterate pitch |
| 6 | Harness-generator skeleton: replay DB2 journal entries + screen-flow recordings → golden test cases against a shadow copy | Deliver Anatomy #2 (partner 2); ask both for paid-migration LOIs |
| 7 | Anatomy v2 from both post-mortems; effort-estimation model calibrated on real modules; pricing sheet for migration quotes | First 3 *paid* Anatomy proposals (¥1.5M launch price) to warm pipeline |
| 8 | Security/ops hardening: air-gapped ingestion option (many shops forbid cloud upload — process on a sealed mini-PC on-site), audit logging | Close ≥1 paid Anatomy. **Go/no-go gate:** ≥1 paid + ≥1 migration LOI = proceed to migration build (months 3–9); zero interest = revisit thesis honestly |

### Months 3–9 (migration #1, run alongside continued Anatomy sales)

Deliberately pick a *small* first migration (one module, e.g., invoicing, ¥8–15M) at a design partner. Build the strangler infrastructure around it: data-sync bridge (DB2↔Postgres CDC), dual-run comparator, cutover runbooks. Target: first module live by month 6, full first system by month 9–12, second and third migrations overlapping from month 7. Everything the factory learns becomes prompts, patterns, and tests in the library — the compounding asset.

---

## Claude Code Build Plan

How two people actually build this, with Claude Code as the third-through-tenth engineer.

**Architecture principle:** the company's real codebase is the *factory* (pipelines that comprehend, test, and transform customer systems), not any single customer deliverable. Customer systems are *data* flowing through the factory. Build the factory as a monorepo of composable CLI tools + a thin web console — the shape Claude Code is best at extending.

- **Monorepo:** TypeScript end-to-end (one language = maximal agent leverage). pnpm workspaces: `packages/ir` (typed intermediate representation of legacy code), `packages/parsers` (RPG, DDS, CL, VB6 later), `packages/analysis` (graphs, lineage), `packages/comprehend` (LLM pipelines), `packages/harness` (test generation, dual-run comparator), `packages/report` (Anatomy generator), `apps/console` (Next.js internal + customer portal), `apps/cli`.
- **AI models:** Claude (claude-fable-5 / opus tier) for comprehension, rule extraction, and code generation — long-context ingestion of whole subsystems; a cheaper tier (sonnet/haiku) for bulk per-program summarization passes; everything behind an internal `packages/llm` gateway with caching, eval logging, and per-customer cost metering. Fine-tuning unnecessary at MVP; the moat is the harness + pattern library, not custom weights. All customer code processing under zero-data-retention API terms; on-site sealed-appliance mode for the cloud-forbidden segment.
- **Pipelines as code:** every Anatomy/migration step is a reproducible, resumable pipeline (simple queue + state in Postgres; Temporal only if genuinely needed later). Human-in-the-loop review gates are first-class pipeline steps — reviewer approves/edits AI claims in the console, edits feed the eval set.
- **Frontend:** Next.js + Tailwind; customer portal shows Anatomy deliverables, dual-run dashboards, change-request tracker. Japanese-first UI, PDF export everywhere (this market prints things).
- **Backend/infra:** Postgres (Supabase or RDS) as the only database; S3-compatible object storage for source archives (encrypted per customer, KMS keys); Fly.io or AWS for the console; customer Run workloads on isolated per-customer AWS accounts (an org-level landing-zone template — build once with Claude Code, stamp per customer). IaC in Terraform/CDK from day one — the Run business *is* ops, so ops must be code.
- **Auth/security:** SSO for internal (Google Workspace), per-customer portal auth via email-link + optional IP allowlist (mid-market reality); SOC2-style controls from month 1 (access logs, least privilege, secrets in a vault) because security questionnaires arrive with customer #3, and 情報セキュリティ is the #1 stated objection to cloud in this segment. ISMS (ISO 27001) certification target: month 12 — it's a checkbox that closes deals in Japan.
- **Payments/contracts:** invoicing via freee or MoneyForward (Japanese B2B is bank-transfer + 請求書; Stripe only for the later SaaS layer); e-contract via CloudSign. Milestone-based project billing with 30–40% upfront (cash-flow armor for a services-heavy year 1).
- **Analytics/monitoring:** PostHog (product), Sentry + OpenTelemetry + Grafana Cloud (systems), plus the factory's own north-star metrics dashboard: rule-extraction accuracy, harness coverage, % modules auto-migrated without human edit, gross margin per project. These four numbers ARE the investor story.
- **Testing/CI/CD:** GitHub Actions; the factory's own test suite plus *meta-evals* (regression suites of legacy-code fixtures with known-correct extractions — every customer engagement donates anonymized fixtures, so the factory gets measurably smarter per project; this corpus is the crown-jewel IP). Claude Code runs in CI for automated triage of eval regressions.
- **Scaling strategy:** the factory scales by *pattern reuse*, not headcount: wholesale-industry rebate patterns, bank-format libraries (全銀 formats), EDI dialects, 5250 screen-flow archetypes. Target ratio: each delivery engineer (human + agent fleet) runs 2 concurrent migrations by year 2, 4 by year 4. Headcount at ¥1B revenue: ~15 people. That number is the whole thesis — a 100-person SIer's output at 15 people, with the delta as margin and price advantage.

### Technical architecture (system view)

```
                                TSUGITE FACTORY (multi-tenant, internal)
  CUSTOMER SITE                ┌────────────────────────────────────────────────┐
 ┌─────────────┐   sealed      │  Ingest ─▶ IR store ─▶ Analysis ─▶ Comprehend  │
 │ IBM i (prod)│──appliance──▶ │  (parsers)  (typed,     (graphs,    (LLM        │
 │  RPG · DDS  │   or S3       │             versioned)  lineage)    pipelines+  │
 │  DB2 · logs │               │                              │      human gates)│
 └──────┬──────┘               │                              ▼                  │
        │ CDC bridge           │   Harness Gen ◀── Pattern Library ──▶ Anatomy   │
        │ (journal replay)     │   (golden tests,   (rules, formats,   Reports   │
        ▼                      │    dual-run)        screen archetypes)          │
 ┌─────────────┐               └───────────┬────────────────────────────────────┘
 │ NEW SYSTEM  │  per-customer AWS account │ generates & verifies
 │ TS services │◀──────────────────────────┘
 │ + Postgres  │   Run layer: monitoring, patching, change-request pipeline,
 │ + web UI    │   compliance updates — Tsugite-operated, ¥300–600K/mo
 └─────────────┘
```

## Customer Journey

```
 TRIGGER            DISCOVER            TRUST               COMMIT              DEPEND              EVANGELIZE
 (month 0)          (0–1)               (1–2)               (2–4)               (4–14)              (14+)
┌────────────┐    ┌────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐    ┌─────────────┐
│ RPG job ad │    │ Tanaka-san │     │ Seminar or  │     │ ANATOMY     │     │ MIGRATION   │    │ RUN +       │
│ unanswered │    │ letter /   │     │ bank intro; │     │ ¥1.5–3M     │     │ fixed-price │    │ first       │
│ · EOL      │───▶│ EOL search │────▶│ peer refer- │────▶│ 2 weeks     │────▶│ dual-run    │───▶│ "impossible"│
│ letter     │    │ content    │     │ ence call;  │     │ president   │     │ dashboard;  │    │ change ships│
│ · lease end│    │ found      │     │ Anatomy     │     │ sees his    │     │ module      │    │ in 6 days;  │
│ · Tanaka-  │    │            │     │ sample      │     │ system      │     │ cutovers;   │    │ president   │
│   san's    │    │            │     │ deck        │     │ X-rayed     │     │ 100.00%     │    │ tells the   │
│   hospital │    │            │     │             │     │ (magic #1)  │     │ equivalent  │    │ 商工会議所   │
│   scare    │    │            │     │             │     │             │     │ (magic #2)  │    │ (magic #3)  │
└────────────┘    └────────────┘     └─────────────┘     └─────────────┘     └─────────────┘    └─────────────┘
 Emotion: dread → curiosity → cautious hope → evidence-based confidence → relief → pride/ownership
 Our cost:  ¥0 (scraper) · ¥200/letter · 1 seminar/mo · gross-margin-positive from first yen paid
```

## Market Map — where Tsugite sits

```
                         ACV per customer
                               ▲
   ¥500M+  │  NTT Data · Fujitsu · TIS · Hitachi        ← enterprise mainframe programs
           │  (+ AWS Transform / watsonx / Copilot      (crowded, capital-armed,
           │     as their tooling layer)                 capacity-constrained)
           │
   ¥30–100M│         ██ TSUGITE ██                      ← 50–1,000-employee firms:
           │   (AI-native fixed-price migration          IBM i · オフコン · VB6 · Notes
           │    + Run ARR; verified: no funded           — SIers decline, tools can't
           │    competitor in the tier)                  reach, retirees can't stay
           │
   ¥5–15M  │  専業 migration shops (システムズ…)          ← departmental systems;
           │  regional SIers (declining deals)            our year-3 downmarket motion
           │
   <¥1M    │  ERP packages · kintone · DIY-with-AI      ← replace-don't-migrate world
           └────────────────────────────────────────▶
              standardizable ← workflow custom-ness → deeply bespoke (=our home)
```

## Feature Prioritization (build order, ruthlessly)

| Priority | Capability | Why this order |
|---|---|---|
| P0 (wk 1–8) | RPG/DDS/CL → IR; comprehension pipeline; Anatomy report; provenance links; on-site sealed-appliance mode | The sellable wedge; nothing else matters until a president pays for this |
| P1 (mo 3–6) | Harness generator (journal replay → golden tests); dual-run comparator; DB2↔Postgres CDC bridge | Converts Anatomy credibility into migration contracts; the moat artifact |
| P2 (mo 6–12) | Migration codegen patterns (screens→web, batch→jobs); cutover runbooks; customer portal + Run monitoring | Only needed once migration #1 is signed; built against a real system, never speculatively |
| P3 (yr 2) | Pattern library productization; second stack (VB6/Access); change-request pipeline; ISMS controls automation | Scales the factory beyond founder throughput |
| P4 (yr 3+) | Semi-self-serve Anatomy (downmarket); SIer white-label console; English-language factory (global IBM i) | Expansion engines; premature before ~20 references |
| Never | Generic AI chat UI; marketplace features; consumer anything; migration tooling sold as standalone SaaS | Phase 3 graveyard documents why (bloop.ai, $7.4M, stalled) |

## Moat — why this compounds instead of commoditizing

Ranked by real-world strength, strongest first:

1. **Run lock-in (switching costs).** After migration, Tsugite operates the customer's core system. Switching means another migration — the exact trauma they just escaped. Churn on Run should approach mainframe-era churn: ~zero for a decade. This converts a services business into an infrastructure business one customer at a time.
2. **The verification corpus (data moat).** Every engagement adds anonymized legacy-code fixtures, extraction evals, golden tests, 全銀/EDI format handlers, and industry workflow patterns. Competitor #1's first wholesale migration starts from zero; our 40th starts from 39 systems' worth of patterns. Frontier models are a shared tide; the eval/pattern corpus is privately owned and is what turns the tide into margin.
3. **Reference trust (brand, the Japanese kind).** Mid-market Japan buys what peer presidents vouch for at the 商工会議所 dinner. References compound geographically and by industry; they cannot be raised in a funding round. A 2-year reference head start is worth more here than any patent.
4. **Risk absorption (business-model moat).** Fixed-price + dual-run guarantee is only rational for whoever has the best private estimate of migration difficulty — which the corpus provides. Incumbents can't follow without breaking 人月 economics; newcomers can't price the risk without the data. The moat is *underwriting*, the same shape as insurance.
5. **Learning-curve asymmetry on the dirty details.** EBCDIC CCSID 5035, DBCS field handling, 外字 (custom glyphs), 和暦 date logic, 5250 keyboard idioms, March-fiscal-year edge cases. None are individually hard; collectively they are two years of scar tissue that generic AI tooling and foreign entrants will bleed on.

What is *not* a moat, said honestly: the AI conversion capability itself (hyperscalers commoditize it — good: they're our suppliers), and network effects (there are none at product level; the compounding is corpus + brand + lock-in).

---

## Go-To-Market

**Positioning (one line, in Japanese):** 「作り直すのではなく、継ぎ直す。」 — *We don't rebuild your system; we re-joint it* — fixed price, proven equivalent, then run forever.

- **Lead source #1 — the retirement signal (free, proprietary):** scrape job boards for companies posting RPG/COBOL/AS400 maintenance openings (a public distress flare: their Tanaka-san just left). ~Hundreds of active signals at any time. Founder 1 builds the scraper in a day; Mato-san works the list with the "Tanaka-san letter" — a physical letter, because this segment reads paper.
- **Lead source #2 — EOL wave-riding:** every Fujitsu/Hitachi/NEC EOL announcement and hardware-lease expiry is a trigger event; publish plain-Japanese explainers ("2027年VOS3販売終了、御社への影響") that own the search results for each announcement (SEO in this niche is uncontested — the incumbents don't do content).
- **Lead source #3 — channel partners with trust but no capability:** regional banks' DX subsidiaries (verified: they have SME digitization mandates and *no* migration delivery arm), 税理士 and 中小企業診断士 networks, 商工会議所 seminars ("attend a 45-minute talk: what the 2035 mainframe cliff means for your company"). Banks especially: their loan officers already know which clients run dying systems, and a modernization often accompanies financing. Offer a referral fee; better, co-brand the Anatomy.
- **Lead source #4 — the IBM i ecosystem itself:** i Magazine, user groups, and hardware resellers (ベル・データ, 大塚商会) whose customers face the cliff; resellers fear the revenue cliff too — a "migrate with us, keep the customer relationship" partnership converts a blocker into a channel.
- **Content/community:** publish the anonymized Anatomy of a donated legacy system as a showpiece; a "Legacy Census of Japan" annual report (data journalism from our scraper) earns Nikkei xTECH coverage cheaply.
- **Sales motion:** Anatomy-first, always. ¥1.5–3M is under most presidents' sole discretion (no board), delivers standalone value, and converts at high rate because the migration quote arrives with evidence instead of promises. Target funnel: 100 letters → 20 meetings → 6 Anatomies → 2–3 migrations per quarter-cycle by year 2.
- **First 100 customers:** years 1–3, of which ~60 Anatomy-only, ~40 migrations, ~35 on Run. **First 1,000:** requires the VB6/Access downmarket product (semi-self-serve Anatomy at ¥300–500K) + SIer white-label channel, years 4–6.
- **Virality/PLG:** essentially none — this is trust-and-references land. Score it honestly (we did: 2/10) and don't fake it.

---

## Revenue Model

| Stream | Price | Gross margin | Notes |
|---|---|---|---|
| Anatomy | ¥1.5–3M fixed, 2 weeks | 70–85% | AI cost ~¥50–150K/engagement; margin rises with pattern reuse |
| Migration | ¥30–60M fixed (¥8–15M/module) | 55–70% → 75%+ by year 3 | Margin = f(corpus); milestone billing, 30–40% upfront |
| Run | ¥300–600K/month/system | 75–85% | Includes hosting COGS + support; change requests above quota billed extra |
| (Year 3+) Evolve add-ons | ¥100–300K/month | 85%+ | Web portals, BI, EDI onboarding, API layer for customers' customers |

**The compounding math that makes this venture-scale rather than dev-shop-scale:** each migration deposits ~¥5M/yr of near-permanent ARR into Run. 40 migrations/yr at steady state = +¥200M *new* ARR/yr on top of ~¥1.6B project revenue, with ARR share of revenue rising every year. At 300 systems under management (≈3–6% of the Japanese IBM i base alone): **~¥1.5–2B pure ARR at 80% margin** plus the project engine — a business that can be valued on its recurring layer. Global expansion multiplies the ceiling ~10x.

Expansion revenue: existing Run customers buy Evolve modules (observed pattern: once change requests become possible, demand is elastic); enterprise upgrade path: SIer white-label licensing of the factory (year 4+ option, software-license economics).

---

## Risks (24, with severity × likelihood)

| # | Risk | Sev | Lik | Mitigation |
|---|---|---|---|---|
| 1 | First migration fails publicly (data corruption at cutover) | 5 | 2 | Dual-run until byte-equivalence; module-scale first projects; rollback runbooks |
| 2 | Fixed-price mispricing on early deals burns cash | 4 | 4 | Anatomy-first quoting; contingency buffers; module-wise contracts, re-price gates |
| 3 | 瑕疵担保/liability lawsuit from a defect | 5 | 2 | Liability caps in contract (standard in JP IT), E&O insurance, equivalence evidence trail |
| 4 | Sales cycle longer than cash (services trough year 1) | 4 | 3 | Anatomy revenue bridges; 30–40% upfront milestones; founders' burn discipline |
| 5 | A funded domestic copycat (LayerX-class team) enters 2027 | 4 | 3 | Speed to 10 references; corpus compounding; channel exclusivities with resellers/banks |
| 6 | Hyperscalers reach down-market with packaged migration | 3 | 2 | They sell tools to engineers; our buyer has none. If it happens, we adopt their tool inside our delivery |
| 7 | SIers counter with fixed-price AI offers | 3 | 2 | Innovator's-dilemma protection; capacity crisis; if forced, they'd rather white-label us |
| 8 | Model-provider dependency (pricing, ToS, capability regression) | 3 | 2 | Multi-model gateway; margins survive 3x token-price swings; on-prem OSS fallback for sensitive sites |
| 9 | Cloud-refusal segment larger than expected | 3 | 3 | Sealed-appliance on-site processing mode; per-customer VPC; ISMS cert |
| 10 | EBCDIC/gaiji/和暦 edge cases corrupt conversions | 4 | 3 | It's a corpus problem — exactly what the harness catches; budget weeks 1–8 for encoding infrastructure |
| 11 | Customer's lone IT person (Tanaka-san) blocks the deal | 3 | 4 | Position him as oracle-in-residence; pay for his interviews; make him the hero of the Anatomy |
| 12 | Hiring delivery engineers who can wield agents | 4 | 3 | The factory IS the training program; hire smart generalists + 1 IBM i graybeard advisor per region |
| 13 | Founder burnout on services treadmill | 4 | 3 | Ruthless productization metrics; decline bespoke work outside factory patterns |
| 14 | Key-person risk: Mato-san is the only seller | 4 | 3 | Codify the sales playbook by deal 10; hire seller #2 at ~15 customers |
| 15 | Concentration: one customer >30% of revenue in year 1–2 | 3 | 4 | Cap project size early; parallel Anatomy pipeline |
| 16 | Fujitsu/Hitachi extend support deadlines, deflating urgency | 2 | 2 | Retirement clock is the deeper driver and cannot be extended |
| 17 | Recession defers discretionary IT spend | 2 | 3 | This spend is survival, not discretionary; downturns kill maintainer availability faster |
| 18 | Security breach of customer source/data | 5 | 2 | Per-customer encryption/isolation, access audit, ISMS, no-retention AI terms, pen tests |
| 19 | AI-generated code quality plateaus below promise | 3 | 2 | Human review gates priced in; capability trend is our friend; harness catches what review misses |
| 20 | Run ops scale badly (pager duty crushes 2 founders) | 3 | 3 | SRE automation from customer #1; error budgets; ops hire at 10 Run customers |
| 21 | Price war from 専業 migration shops | 2 | 3 | They can cut price but not add Run or the harness; compete on guarantee, not rate card |
| 22 | Global expansion misfires (US/EU sales culture differs) | 2 | 3 | Delay until Japan playbook is mechanical; enter via IBM i ecosystem partners, not direct |
| 23 | Valuation risk: markets price us as services (2–3x) not SaaS | 3 | 3 | Report Run ARR separately from year 2; raise on the recurring layer or don't raise |
| 24 | The thesis is wrong: mid-market simply won't buy (fear beats deadline) | 5 | 2 | The week-8 go/no-go gate exists precisely for this; cost of learning = 2 months, not 2 years |

**Risk matrix (position = severity × likelihood):**

```
 Sev 5 │        #1 #3 #18   #24
 Sev 4 │        #6*… #2 #10 #12 #13 #14 → cluster: execution risks, all mitigable
 Sev 3 │  #8 #19   #5 #9 #20 #23   #11 #15
 Sev 2 │  #16      #17 #21 #22
       └───────────────────────────────
         Lik 1–2      Lik 3      Lik 4–5
 Top-right (kill-zone) is EMPTY: the fatal risks are all low-likelihood,
 the likely risks are all survivable. This shape is why the idea won.
```

---

## SWOT

| | Helpful | Harmful |
|---|---|---|
| **Internal** | **S:** perfect founder-workload fit; near-zero capital to revenue; fixed-price underwriting enabled by AI; Run converts services→ARR; uncontested-by-funded-players niche | **W:** two people vs delivery-scale expectations; no IBM i scar tissue yet (must buy/hire it); services optics for fundraising; zero virality; sales throughput bottlenecked on one person |
| **External** | **O:** dated EOL waves 2027–2035; retirement arithmetic; SIer capacity crisis; regional-bank channels unexploited; global IBM i base 10x Japan; hyperscaler tools as free supply-side subsidy | **T:** funded fast-follower; hyperscaler down-market packaging; liability tail; model-provider dependence; macro deflation of IT budgets (weak); reputational fragility of a trust business |

---

## Brutal Criticism — the YC rejection letter

*"Thanks for applying. We're passing. Here's why.*

*You're a dev shop with a deck. Everything you call 'factory' is what every consultancy calls 'methodology,' and every consultancy since Accenture has promised productized services and delivered billable hours. Your ARR story requires customers to hand their core system to a two-person company — the same customers you describe as too conservative to buy cloud software. Your wedge product proves comprehension, not delivery; the 47% failure rate you quote will include you until proven otherwise, and your first failure in a trust-based market is fatal. Your TAM arithmetic multiplies a company count by a price you haven't validated with a single closed deal. Mato-san hasn't sold anything yet; you haven't named a single signed design partner; and 'AI makes us faster' is 2026's 'we have a mobile app.' Also: if this niche is as good as you say, why is the only company in it an unfunded staffing firm's PoC? Sometimes an empty room is empty because the oxygen is."*

**Fixing every weakness, point by point:**

1. *"Dev shop with a deck"* → The rebuttal must be arithmetic, reported monthly: % of migration modules shipped with zero human edits, gross margin per project by cohort, harness reuse rate, Run ARR as % of total revenue. If these don't trend up across the first 10 projects, YC is right — and the week-8/project-3 gates force us to face it.
2. *"Customers won't trust two people with core systems"* → Correct as stated; that's why the ladder exists. Anatomy asks for read-only source access (low trust), not production keys. Trust is climbed in three purchases, not requested in one. Plus: E&O insurance, liability caps, the dual-run evidence trail, an ISMS cert, and a graybeard IBM i advisor's face on the brochure.
3. *"First failure is fatal"* → Choose first migrations for *failure-impossibility*: single module, read-heavy, dual-run for a full business cycle including a fiscal-year close before cutover. Speed is negotiable on deals 1–3; the reference is not.
4. *"TAM unvalidated"* → The only honest answer: the week-8 gate. Two months and <¥2M of burn buys the answer. Compare: most startups spend 18 months learning their TAM was fictional.
5. *"Why is the room empty?"* → Addressed head-on: the room was *impossible* until 2024 (capability), *invisible* to VC-pattern founders (unglamorous), and *unprofitable* for incumbents (人月 cannibalization). Two of those three reasons expired recently; the third is structural and is exactly our opening. But we hold the alternative hypothesis — that mid-market fear beats deadlines — as live until the gate data kills it.
6. *"Mato-san hasn't sold"* → True and unfixable except by selling. The Anatomy's price point (presidential discretion, no committee) minimizes the skill bar for early deals; the letter-plus-seminar motion is learnable; and the 100-company signal list means he practices on real distress, not cold apathy.

---

## Probability of Success (calibrated, with reasoning)

| Milestone | Probability | Reasoning |
|---|---|---|
| ¥15M revenue (~$100K) | **90%** | = 5–8 Anatomies or 1 small migration. The pain is verified, the price is discretionary, the founders can build the product. Failure here means execution failure, not market failure. |
| ¥150M revenue (~$1M) | **70%** | = 2–3 migrations + Anatomy flow. Requires first migration delivered safely and referenced. The 47% industry failure rate is the honest discount here — we think the harness halves it for us, but deal 1 carries irreducible risk. |
| ¥1.5B revenue (~$10M) | **30–35%** | Requires the factory thesis to be true (margin expanding with volume, delivery engineers leverageable 2–4x, references converting at scale) AND no funded copycat outrunning us. Most services firms plateau at ¥300–500M when founders saturate; passing that wall is the real test. |
| Unicorn (¥150B+) | **3–5%** | Requires Run to reach ~1,000+ systems including global expansion, ARR >¥5B at software multiples, category-defining brand ("the company that runs Japan's mid-market"). Possible — the ingredients exist — but demands flawless decade-long execution and at least one successful capital-scaling decision we can't yet see. |
| IPO-scale (TSE Growth, ¥50B+) | **5–8%** | Lower bar than unicorn in Japan (tripla IPO'd at ~¥3B revenue). A ¥3–5B revenue, 25%-margin Tsugite is IPO-viable domestically — this is the *most likely* large outcome shape, and notably it does not require venture capital at all. |

For calibration: base rates for a competent funded team are roughly 60% / 40% / 15% / 1–2% / 2–3%. We're claiming above-base-rate odds because demand is deadline-forced, competition is verified-absent, and the cost structure is genuinely new — and below-fantasy odds because it's still services execution in a conservative market, twice-translated through trust.

---

## Final Verdict

**Would I personally spend ten years building this?**

**Yes — with one condition and one confession.**

The condition: the week-8 gate is sacred. This plan's greatest virtue is that its central uncertainty — *will a deadline-squeezed Japanese president pay a two-person company to X-ray his core system?* — is purchasable for two months and pocket change. If three design-partner conversations produce polite tea and no yen, the thesis dies cheap, and the runner-up (Appendix A) inherits the research.

The confession: this is not the most romantic idea in the report. It will never demo well at a conference. But examine what it actually is: a business where demand is *scheduled* (EOL dates, retirements — you can literally calendar the market), where the strongest competitor is "do nothing" (an opponent that concedes a percentage of the board every year), where the founders' precise, rare skills are the entire cost advantage, where every completed sale makes the next one cheaper (corpus) and the company more valuable (ARR), and where the worst realistic outcome is a profitable firm that owns unbreakable decade-long customer relationships. Ten years of compounding trust, patterns, and recurring revenue in a market whose growth is guaranteed by demography and announced by the incumbents themselves — versus ten years of fighting funded look-alikes in whatever category is fashionable.

The billion-dollar version exists: Japan's mid-market core systems → SIer white-label → the global IBM i installed base → "the operating company for the world's forgotten software." Whether it's reached depends on execution luck no analysis can promise. But of every idea surveyed, destroyed, and scored in this report, this is the one where obsessive engineering plus obsessive Japanese-market trust-building — exactly and only what these two founders have — is the winning hand.

**Build it. Start with the letter to the first hundred companies whose RPG job postings are going unanswered.**

---

## Launch Checklist (first 60 days)

- [ ] Incorporate (合同会社 → 株式会社 at first funding or ¥30M revenue); founder vesting agreement signed
- [ ] E&O/cyber insurance quotes; standard NDA + security-handling checklist (Japanese, one page)
- [ ] Week 1–8 build plan above; eval corpus assembled from public RPG/COBOL code
- [ ] 100-company signal list (RPG/AS400 job-posting scraper live)
- [ ] The Tanaka-san letter drafted, tested on 5 friendly executives, mailed in batches of 20
- [ ] 2 design partners signed (free Anatomy ⇄ reference rights)
- [ ] 商工会議所 seminar booked in Aichi or Gifu ("2035年の崖" talk)
- [ ] 1 regional-bank DX subsidiary conversation opened
- [ ] 1 IBM i graybeard advisor retained (revenue share or hourly)
- [ ] Anatomy #1 delivered; rule-accuracy metric ≥90% or iterate
- [ ] Pricing sheet + migration contract template (liability cap, milestone billing) reviewed by IT-specialized lawyer
- [ ] **Day 60: go/no-go review against the gate: ≥1 paid Anatomy + ≥1 migration LOI**

---

## Appendix A — Runner-up: the AI-Native Foreign-Worker Support Company (scored 7.20)

Preserved because it rides the economy's most inevitable force and its window is dated. One-page summary: Japan's foreign workforce (2.57M, +12%/yr; SSW +37%/yr) is supported by a legally mandated, ¥28,386/worker/month human-services layer (10 statutory duties) delivered by 10,500 fragmented, Excel-run organizations — and the April 2027 育成就労 law forcibly re-licenses the entire intermediary layer, redistributing ~450K workers' support contracts. The play: become the AI-native support organization (multilingual AI handles consultations, document generation, interview logging; humans do the four physical duties), capturing service-fee economics at software margins, then expand along the migration corridor (Korea/Taiwan/Germany face the same decade). Why it lost here: neither founder brings multilingual ops/immigration DNA; revenue ramps per-worker (slow); political tail risk (2025–26 tightening); and the ops company competes for the founders' scarcest resource — engineering attention. It becomes the *right* answer if the team adds a third founder who has run Vietnamese/Indonesian workforce operations. The 2027 window forgives an 18-month delay; it does not forgive entering without that person.

---

## Appendix B — Source Basis & Verification Notes

Compiled August 2026 from four commissioned research passes (Japan macro/labor/AI policy; foreign-worker regulatory ecosystem; competitive landscapes across care/legacy/voice; competitive landscapes across construction/subsidy/legacy-midmarket/hotel). All load-bearing claims carry named sources and years in-line. Items our research flagged UNVERIFIED and which were therefore *excluded from load-bearing use*: exact COBOL-engineer retirement counts (no official figure exists); IVRy's precise ARR/valuation; IBM i Japan installed base (5K vs 10K conflict — we used the range); Notes/Domino Japan installed base; the 47.2% failure rate is a 2018 survey (canonical but dated — treated as directional). Key facts were verified across independent sources where possible (e.g., Fujitsu 2030/2035 dates: Nikkei xTECH + Fujitsu's own commitment page). Fact-freshness caveat: SSW policy and AI-market facts move quarterly; re-verify caps, competitor funding, and EOL dates before fundraising use.

