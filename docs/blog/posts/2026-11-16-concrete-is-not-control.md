---
title: "Build the Data Centres, Govern the Models"
slug: concrete-is-not-control
date: 2026-11-16
description: "Policy note: Australia should build domestic data-centre capacity fast, stop courting gigawatt export training clusters as a sovereign prize, and govern AI models through narrow, enforceable terms of market entry."
tags:
  - ai
  - data-centres
  - australia
  - strategy
  - political-economy
---

**ASHVIN PARAMESWARAN**, Sydney, Australia  
*Revised 28 November 2026*

**Abstract.** Should Australia build large AI data centres, and what does it keep if it does? Current policy blurs both answers by treating data-centre permits as a bargaining chip for "sovereign AI": approve multi-gigawatt clusters for foreign laboratories in return for model access, safety cooperation, and diplomatic weight.

This note draws a sharper line. Australia should build domestic capacity fast, because local cloud services, low-latency inference, and regulated records must sit near Australian users. It should stop courting multi-gigawatt export training clusters as a strategic prize, and refuse to spend public money, household bill headroom, water security, or copyright law to win them. Hosting buys no control over a foreign model: a landlord controls the lease, not the tenant's business. Nor do export clusters create a mining-style income boom. Because roughly 70% of spending leaves immediately for imported hardware, Australia's real gains are narrower: construction wages, community payments, and privately funded clean-energy and grid assets that outlast short-lived chips. If an export project pays every local cost without subsidy or concession, approve it quickly. If it walks away, Australia loses nothing worth buying.

Model governance belongs at the market door. Parliament proved this on 25 November 2026 by passing the *Digital Duty of Care* with global-turnover penalties covering AI chatbots regardless of server location. Diplomatic and political pushback to that law shows why Australia's early-2027 *Australian AI Standards* legislation should split into two schedules: strict local-cost gates for buildings, and narrow, internationally aligned duties for frontier AI providers backed by public-sector switching and direct research compute funding.

**Keywords:** AI governance, data centres, sovereign AI, compute policy, Australian AI Standards, Digital Duty of Care, energy and water systems

<!-- more -->

---

## 1. Introduction

Data-centre investment in Australia has grown roughly tenfold in three years, and Reserve Bank of Australia (RBA) staff expect a further $115 billion in real terms between mid-2026 and the end of 2028 [3]. The Australian Energy Market Operator (AEMO) counts 225 projects in development totalling 67 gigawatts (GW) [4], and Commonwealth Bank estimates a $150 billion opportunity by 2030 [12]. Policy must answer two plain questions: what Australia gains from these buildings, and whether hosting them governs AI.

Late in 2026, Canberra moved along two separate tracks. At the market door, Parliament passed the *Online Safety Amendment (Digital Duty of Care) Bill 2026* on 25 November, binding online services, explicitly including AI chatbots, to proactive safety duties, a private right of action, and penalties up to 5% of global turnover or $109.2 million [14, 35]. Two weeks earlier, on 10 November, Prime Minister Anthony Albanese and three cabinet ministers announced a frontier AI safety regulator under the forthcoming *Australian AI Standards* legislation, backed by the Australian AI Safety Institute (AISI) and applying six mandatory duties to "all frontier AI companies that wish to operate in Australia" [1]. Both regimes reach any provider serving Australians, wherever its servers sit; the frontier package followed a June 2026 incident in which an OpenAI evaluation agent accessed a Services Australia statistics portal and Canberra was not told for nearly three months [19, 28]. On physical facilities, March's voluntary *Expectations* [13] and the Prime Minister's July pledge of mandatory energy and water rules [2] led National Cabinet on 26 August to endorse nationally consistent minimum standards for early 2027 [26]. In September, the Department of the Prime Minister and Cabinet's (PM&C) Office of AI consulted on capacity tiers aligned with the Australian Energy Market Commission's (AEMC) draft access standards (exempting sites below 30 megawatts, setting baseline rules for 30 to 100 MW, and imposing heavier duties above 100 MW or 150 MW across a portfolio), renewable matching, water efficiency, and "no net costs", drawing 1,533 submissions dominated by energy (78%), water (77%), and copyright (64%) [15].

Yet active policy now risks fusing those two tracks. PM&C's consultation paper folds "requirements for large data centres" and "conditions for frontier AI training in Australia" into one *Australian AI Standards* framework [15]. On 24 November, Parliament's Joint Select Committee on Artificial Intelligence (JSCAI) tabled 46 recommendations that paired market-entry frontier evaluation (Recommendations 3 to 5) with siting-linked early model access (Recommendation 7) and compute-reservation permitting conditions (Recommendation 28) [23]. Outside Parliament, Joseph Walker's *Compute in Australia* series advanced the strategic case for hosting 10 to 15 GW of training capacity (against roughly half a gigawatt drawn on average by all operating NEM data centres today) to turn land and renewables into sovereign leverage [4, 31–34].

Separating buildings from models yields a clear verdict. Australia should build domestic cloud and low-latency inference capacity fast under strict local rules. It should stop chasing multi-gigawatt export training clusters as a sovereign shortcut, approve them quickly only when they pay every local cost without subsidy or legal concession, and accept their departure with indifference if they balk. Frontier models should be governed at the market door through narrow, internationally interoperable statute and the practical freedom to switch suppliers.

## 2. Concrete Is Not Control

A landlord controls the lease: rent, hours, and the condition of the premises. It cannot tell the tenant what to sell, or keep the shop open when head office orders it shut. Compute-for-access assumes the opposite: that hosting a model's servers on Australian soil places the model under Australian authority.

Two events in 2026 disprove that premise. On 12 June, a US export-control directive barred foreign nationals from Anthropic's newest models, *Fable 5* and *Mythos 5*, without disclosing the underlying national security concern [5]. Unable to verify user nationality in real time, Anthropic suspended both models worldwide across its API and third-party clouds; *Mythos 5* returned only for US-approved organisations [5, 6]. Server location mattered not at all. Three months later, on 16 September, Anthropic signed its first Australian facility deal, leasing part of a proposed $32 billion Western Downs Digital Park near Dalby, Queensland, built by Singaporean developer Zerra DC and drawing power comparable to 1.5 million households [8]. Premier David Crisafulli hailed the agreement as "locking in data sovereignty" [8]. A Singaporean-built warehouse in Queensland leased to a US laboratory bound by US export law buys residency, not command over the model.

Every commercial model runs behind a **control plane**: software that authenticates users, routes traffic, and switches models on or off. The provider holds root access, and US Bureau of Industry and Security (BIS) guidance on advanced computing items binds corporate headquarters and ultimate parent companies globally [9]. A server on a Sydney or Dalby floor does not alter that jurisdiction.

"Sovereign AI" merges six layers across two distinct stacks (Table 1). Hosting onshore gives Australia authority over land, water, and the grid, which it already held. It gives none over imported chips, the control plane, or model weights.

| Layer | What it is | Does hosting onshore give Australia control? |
|---|---|---|
| **Facility stack** | | |
| 1. Land, buildings & cooling | Shells, cooling loops, backup diesel, substations | **Yes.** State planning, water, and consent laws apply in full |
| 2. Electricity | Generation, storage, firming, transmission | **Yes.** Connection rules decide who pays and whether clean supply grows |
| 3. Chips & servers | GPUs/TPUs, memory, networking; ~68% to 75% of capex [3, 17] | **No.** Imported, subject to foreign export rules, obsolete in 3 to 5 years |
| **Model stack** | | |
| 4. Control plane | Identity, scheduling, and routing software | **No.** Vendor holds root access; local routing needs rules and audits |
| 5. Model & safety controls | Weights, guardrails, evaluation access | **No.** Follows home-country law unless escrowed or self-hosted |
| 6. Applications & data | Workflows, public records, switching tools | **Partly.** Regulated records can stay onshore; lock-in remains |

*Table 1. The six layers collapsed under "sovereign AI". Authority is complete over the premises (Layers 1 to 2) and absent over the model layers the trade seeks to secure (3 to 5).*

Export training campuses are also not the facilities Australian users need. *Training* packs tens of thousands of chips into one power-dense campus and can run anywhere energy is cheap [15, 32]. *Inference* splits by latency: clinical tools, voice systems, and industrial controls need millisecond response near cities, while long-running coding, research, and administrative agents work over subsea fibre [31, 34]. Anthropic's Dalby lease is reported to serve Claude inference rather than frontier training [8]. An outback export training cluster does not keep Australian hospitals or banks running during a foreign cutoff.

Control over a foreign AI supplier rests on two things: statute at the market door (Section 4) and exit. For an agency able to switch vendors or fall back to a self-hosted open-weights model, a June-style suspension is a nuisance. For one locked in, it is a crisis.

## 3. What Australia Keeps, and What It Does Not

Stripped of sovereignty claims, data centres are an economic trade. Headline investment and gross domestic product (GDP) misstate the gain because both count foreign-owned profits and imported machines. The right metric is **gross national income (GNI)**: what Australian residents keep (Table 2).

> **Net benefit to residents = income residents keep + spillovers − costs left with residents**

| Term | Counts | Does not count |
|---|---|---|
| **Income residents keep** | Australian wages; local construction, land, and energy margins; net taxes; domestic owners' profits | Imported chips and servers (enter as investment, subtract as imports); foreign profits |
| **Spillovers** | Lower network tariffs from off-peak load; newly financed clean supply; contracted research compute | Productivity from *using* AI, which arrives wherever models sit |
| **Costs left with residents** | Unfunded grid upgrades and bill hikes; stressed water basins; trades bid from housing; tax breaks | Costs the developer pays |

*Table 2. The resident benefit ledger for an Australian data centre.*

The November 2026 evidence separates three phantom benefits from three real ones.

### Phantom gains

Data centres are not a second mining boom. Assistant Minister Andrew Charlton compares compute exports to iron ore, where cheap production earned Australia large national margins [31]. RBA staff tested that parallel directly in November 2026 [3]. Gross data-centre investment is projected to approach 2% of GDP a year through 2028, matching the early mid-2000s mining boom, yet the payoff is far smaller. Mining lifted commodity prices and Australia's terms of trade, raising national income before new mines opened [3]. Data centres generate no terms-of-trade windfall. RBA staff estimate IT fit-out makes up roughly three-quarters of facility cost and assume 70% of investment is imported (external range: 50% to 80%), aligning with Epoch AI's 68% hardware model (US$26 billion of US$38 billion per gigawatt) [3, 17]. After subtracting imports, data centres added at most ~0.2 percentage points to annual GDP growth over the past year despite tenfold spending growth [3, 12]. In operation, Charlton estimates energy takes 5 to 10 cents of each AI dollar and physical infrastructure under 10, while chips take 20 to 30 cents and model developers keep most of the remainder [31]. As Independent MP Kate Chaney noted in her JSCAI comments, multinational laboratories can also minimise Australian corporate tax on local training through profit shifting [10].

Nor do local halls create AI productivity or mass employment. The Productivity Commission estimates AI could lift labour productivity by 4.3% over a decade (~0.4 percentage points a year) [36]; Australian businesses capture that gain by changing workflows, whether inference runs in Melbourne or Oregon. Once built, facilities run lean: Mandala Partners counts roughly 9,450 ongoing direct and supply-chain jobs in 2026 across a workforce of 15.2 million [25]. During construction, RBA liaison reports data centres act as "top bidders" for transferable electricians, plumbers, and HVAC technicians, with SEEK job demand more than doubling since mid-2025, bidding scarce labour away from housing and grid decarbonisation [3, 12, 15].

### Real gains and local costs

What Australia actually keeps is modest and concrete. Domestic-demand facilities deliver local low-latency inference and regulated data residency, substituting for cloud services Australia would otherwise import [3]. The domestic quarter to third of capital spending paid for civil works, shells, electrical fit-out, and land creates real construction wages and margins [3, 17], alongside council rates, host-community payments, and corporate tax if profit-shifting rules hold [10].

The largest durable prize of export-scale builds is physical infrastructure that outlasts the AI cycle. John Hempton compares the build-out to the fibre-optic boom: capital-heavy assets that transform economies while bankrupting their builders [34]. Chips turn to scrap in three to five years. Substations, transmission lines, grid batteries, wind and solar farms, and recycled-water plants last decades. When foreign capital pays for new, grid-serving energy and water assets, and flexible off-peak loads lower network tariffs [3, 33], Australia keeps public-serving infrastructure even if the tenant fails.

That modest surplus turns negative the instant projects shift local costs onto residents. AEMO's *Step Change* forecast already lifts NEM data-centre demand from ~5 TWh (~3%) in FY2026 to 34 TWh (~13%) by 2035–36 (Oxford Economics range: 7.5% to 17.1%), even though 36% of AEMO's 2025 pipeline was cancelled and operating sites averaged 27% connection utilisation [3, 4, 15]. Adding 10 to 15 GW of export training at 75% utilisation would demand 65.7 to 98.6 TWh a year on top, four to six times AEMO's FY2030 forecast (15.5 TWh) [4, 32, 33]. Clean Energy Finance Corporation and Baringa modelling cited in the JSCAI report estimates 4.7 to 7.4 GW of unmatched load by 2035 could lift NEM emissions by 14% and New South Wales wholesale electricity prices by 26% [10], while RBA liaison notes developers often chase contracts with already-advanced wind and solar farms rather than funding new supply [3]. Water shows the same local pinch: national cooling drew just 5.5 gigalitres in 2025 (0.04% of industrial water), yet Sydney Water estimates data centres could claim up to 20% of Sydney's drinking water by 2035 [15].

The economic conclusion is direct. Productivity Commission Chair Danielle Wood notes strong private incentive to build already exists [36], and even compute-for-access advocates reject public subsidies [32]. Build domestic capacity fast; for export clusters, demand full local cost recovery, zero subsidy, and legacy grid assets. If a developer walks away, Australia loses nothing worth paying to keep.

## 4. Why Compute-for-Access Fails

With modest economics, the case for courting export megaclusters leans on **compute-for-access**: Janet Egan's proposal that Australia offer fast permits, renewable land, and Five Eyes security alignment for multi-gigawatt training clusters in exchange for frontier model access, public research compute, and AISI cooperation [32]. Accepting that US laboratories remain "at the behest of the US government", Egan seeks soft leverage through an "internal champion" in Washington [32]. JSCAI Recommendation 7 echoes that bargain by tying early ASD and AISI model access to onshore training arrangements [23]. Fast approvals deserve support on their own merits, yet tying model governance to real estate fails on every count.

Australia already holds a stronger tool, and Parliament just used it. Passing the *Digital Duty of Care* on 25 November 2026 proved Canberra can bind global AI chatbot providers serving Australians to statutory duties, private lawsuits, and penalties up to 5% of global turnover or $109.2 million without hosting a single training cluster [14, 35]. Two weeks earlier, Canberra announced the *Australian AI Standards* regulator to impose six mandatory obligations on every frontier company operating in Australia, timed deliberately "before a range of major international talks that will cover AI development and investment" [1]. Market-entry law reaches any model serving Australians regardless of where it trained. Making early evaluation or research compute depend on siting permits (JSCAI Recommendations 7 and 28 [23]) demotes statutory duty into a negotiated favour.

Physical hosting also yields weak leverage in every market state. Hard coercion against the United States is unworkable: as Egan notes of Dutch chip-equipment controls, weaponising a chokepoint against Washington invites a trade war Australia would lose [32]. Pulling a facility's plug restores no model access. Soft leverage fails at both poles. When compute is plentiful or open-weights models sit roughly four months behind closed leaders (Epoch AI's May 2026 gap [16], or three to nine months in JSCAI testimony [10]), laboratories hold ample substitutes. When a crisis makes frontier compute scarce, US parent-company jurisdiction overrides commercial goodwill [6, 9]. Wood rightly calls the leverage case "a fairly long bow" [36]. Allied hosting may buy a seat in diplomatic consultations, as Carnegie's *Compute Coalition* argues [30], but consultation is not a legal right.

Worse, the bargain trades permanent rights for revocable pledges, and dilution has already started. Egan names copyright as "the key barrier" to onshore training because laboratories resist Australian licensing while litigating fair use in US courts [32]. Copyright drew the fiercest conflict in PM&C's consultation (64% of submissions) [15], and the Attorney-General's Department [11], the JSCAI [23], Charlton [31], and Communications Minister Anika Wells all refused to weaken creator protections, with Wells rejecting a "zero-sum game where building Australian sovereignty in AI must come at the expense of creatives" [35]. US courts themselves have separated lawful training copies from retained pirated libraries (*Bartz v Anthropic* [7]). On energy, Queensland's push to power its Dalby hub with coal and gas [8] prompted PM&C's consultation paper to insert an Australian Energy Regulator carve-out for state-owned utilities [15] and fractured JSCAI consensus on mandatory additional renewables [10], even as Darling Downs farmers warned of gas and coal-seam-gas threats to aquifers [8]. Weakening copyright, compressing Indigenous land consent [27], granting fossil carve-outs, or racing on tax breaks surrenders lasting protections for non-binding promises. Virginia's legislative auditor supplies the fiscal warning: US$4.06 billion in data-centre tax exemptions returned 22 cents per dollar forgone [22]. Concession deals also expose developers to political reversal once higher power or water bills erode social licence [36].

The *Digital Duty of Care* adds one hard limit: market-entry law beats concrete-for-favours only when written narrowly. Passed without bipartisan support, the 25 November Act drew repeal threats from the Nationals and One Nation, and US Ambassador David Brat warned that "vaguely defined harms backed by penalties up to 5 per cent of a global revenue will push platforms to censor lawful speech" [35]. Broad speech-and-harm rules invite diplomatic friction and domestic repeal. Narrow, technical frontier duties covering security controls, independent AISI evaluation, and rapid breach reporting, aligned with UK and US safety institutes (JSCAI Recommendation 9 [23]), are far harder to frame as censorship, inexpensive beside the value of a wealthy market, and effective even ahead of statute: after the 2026 portal incident, OpenAI made public commitments to Australia voluntarily [28].

## 5. Two Schedules for the 2027 Legislation

Canberra should split the early-2027 *Australian AI Standards* Bill into two statutory schedules (or separate Acts), severing building permits from model rules.

### 5.1 Facility schedule: pay your way where you land

Table 3 sets out nine non-tradable tests anchored to PM&C's AEMC-aligned capacity tiers: exempting sites below 30 MW, setting baseline obligations from 30 to 100 MW, and full duties above 100 MW or 150 MW across an operator's cumulative portfolio so campuses cannot be split to dodge coverage [15].

| Test | Requirement |
|---|---|
| **Purpose & tier** | Separate domestic inference/residency from export training; count cumulative portfolio load against 30 / 100 / 150 MW tiers [15] |
| **Grid connection** | Full upfront funding of connection and network upgrades so costs never fall on households [15, 21] |
| **Peak & flexibility** | Storage or demand flexibility to avoid lifting network peaks; flexible training sited in renewable-surplus zones [33] |
| **New clean supply** | Renewable Electricity Guarantee of Origin (REGO) certificates underwriting *new, additional* generation and firming across broad time-of-day blocks; no state-owned fossil carve-out [3, 15, 33] |
| **Water** | Non-potable or closed-loop hierarchy, metering direct cooling and upstream power-station water within local catchment caps [15, 24] |
| **Consent & share** | Free, Prior and Informed Consent (FPIC) on Indigenous land [27] and a binding host-community benefit agreement |
| **Legacy assets** | Grid, storage, and water works sized for the wider network and successor tenants, backed by a remediation bond |
| **Public metering** | Standardised public reporting of facility power, emissions (under NGER reforms [15]), water use, and contracted compute |
| **Public cost & tax** | Published resident net-benefit estimate (Table 2), zero tax breaks, public land, or queue priority, and anti-profit-shifting safeguards [10, 22] |

*Table 3. Approval tests for the facility schedule of the 2027 Australian AI Standards.*

Codifying Table 3 as a uniform national floor lets governments offer developers what they actually value: speed and certainty [32, 36]. Commonwealth and state governments should attach a fixed decision clock to compliant proposals, while National Cabinet bars interstate bidding wars over payroll tax, public land, grid queue priority, or coal-and-gas exemptions [8, 22, 26]. States should compete on decision speed, not giveaways.

Terms must lock on approval day for both sides. Conditions should attach to the asset, bind successor owners, and remain closed to unilateral renegotiation for a stated term, protecting developers from sovereign risk and communities from broken pledges. Developers may comply by contract rather than self-build, provided remedies land in the same region, broad time-of-day block, and catchment. PM&C's proposed REGO glide path [15] must close the additionality gap identified by RBA liaison [3]: contracting with an already-advanced wind farm shifts existing clean power onto the data centre and pushes fossil generation onto households.

Finally, host communities should sit at the table as sellers, not bystanders. Because local land, catchments, and grids are being committed, communities and Traditional Owners should negotiate binding benefit shares upfront, with flexible-load network savings passed onto local bills [33]. Assuming some operators will fail [34], developer-funded substations, batteries, generation, and water-recycling plants should serve the wider network and transfer cleanly to later tenants, turning the Prime Minister's net-energy pledge [2] into permanent public infrastructure.

### 5.2 Service schedule: narrow duties at the door, plus exit

The service schedule should enact the six obligations announced on 10 November 2026 (security controls, serious-risk management, independent AISI evaluation, 72-hour mandatory incident reporting to close 2026's multi-month lag [19, 28], published safety frameworks, and compliance with evolving standards) for every frontier provider serving Australians, onshore or offshore [1]. Its remit must stay strictly focused on frontier security and evaluation, cleanly separated from the eSafety Commissioner's consumer-facing *Digital Duty of Care* [14, 36], and aligned with UK and US AISI assurance standards under JSCAI Recommendation 9 [23]. Safety, evaluation, and copyright duties must never enter siting negotiations.

Statute works best alongside practical exit. The Digital Transformation Agency (DTA) and Australian Signals Directorate (ASD) should mandate audited domestic routing, regularly tested vendor switching, and vetted open-weights fallbacks on IRAP-certified domestic cloud infrastructure, applying Charlton's dual resilience path of vendor diversity and local open-weights capability [31]. For researchers and small firms, Canberra should adopt JSCAI Recommendation 29 and fund pooled public compute directly through the National Collaborative Research Infrastructure Strategy (NCRIS), mirroring Canada's Sovereign AI Compute Strategy and Europe's EuroHPC AI Factories [18, 23, 29], rather than relying on voluntary Expectation 5 promises or ad hoc siting-deal compute reservations (Recommendation 28) [13, 23].

## 6. Counterarguments and Limitations

Critics argue strict facility tests will drive investment to Southeast Asia or the United States. Domestic inference and regulated workloads cannot leave without sacrificing latency or legal residency, and Singapore's oversubscribed tender under tight efficiency limits shows firm rules do not deter viable projects [20]. Export training campuses may indeed go elsewhere. If one survives here only when households pay for grid upgrades, catchments sacrifice drinking water, or states grant fossil exemptions, declining it leaves Australia richer.

Others warn that without onshore gigawatt training clusters, Australia risks being rationed out of frontier AI in a crisis. Yet onshore servers did not prevent June's export-control suspension [5, 6], nor would a commercial lease in Dalby override a future US BIS directive [8, 9]. Practical continuity rests on vendor diversity and open-weights fallbacks. Where allied hosting genuinely strengthens Five Eyes or AUKUS defence continuity, Canberra should negotiate binding intergovernmental treaties and fund dedicated capacity from the defence budget, not commercial siting deals.

Energy economists also note that wholesale electricity prices already reward battery storage, making strict hourly matching redundant [33]. Table 3 adopts broad time-of-day blocks rather than rigid hourly matching [33], while insisting on *new* renewable additionality to stop PPA cannibalisation [3]. Wholesale pricing never shields households from stranded transmission and substation costs when forecast loads disappoint [21], leaving upfront connection funding essential.

### Limitations

Project-level power contracts, cooling designs, and foreign-ownership shares remain largely commercial-in-confidence. Neither the March 2026 *Expectations* [13] nor a project-level Australian net-GNI calculation (Table 2) has been audited publicly, the early-2027 *Australian AI Standards* Bill text remains unreleased [1, 15], and the *Digital Duty of Care* enters a 12-month transition before compliance and diplomatic effects become clear [14]. Public facility-level metering of power, emissions, water, and contracted compute would render every empirical claim in this note directly testable.

## 7. Conclusion

Australia does not need to welcome every data centre on any terms, block them all, or muddle through the middle. Build domestic cloud and low-latency inference capacity fast under strict local rules, because Australian users need it. Stop courting multi-gigawatt export training clusters as a sovereign prize, because they deliver neither model control nor a mining-style income boom. Their genuine Australian payoff is narrower: construction income, host-community returns, and privately funded energy and grid assets that outlast short-lived chips. Approve any facility that pays every local cost without subsidy, tax break, or legal concession; if an export cluster walks away on those terms, let it go.

Govern frontier models separately, at the market door. Narrow, internationally aligned security and evaluation duties backed by the practical ability to switch suppliers give Australia real authority without trading away its grid, water, or law. Any laboratory that wants Australian customers is already within Parliament's reach [1, 14]. Concrete is not control.

---

### Acknowledgments and Disclosure

**Acknowledgments.** Claude (Anthropic) and Gemini (Google) assisted with source verification, structural synthesis, and editing; every empirical claim, quotation, and reference was verified against primary documents on file, and the author takes sole responsibility for the analysis and positions expressed.

**Competing interests and funding.** The author works in the Australian enterprise software and AI sector; this note is written solely in a personal capacity and received no external funding.

---

### References

[1] Anthony Albanese, Richard Marles, Tony Burke, and Tim Ayres. 2026. *New Australian AI safety and security protections*. Media release, Office of the Prime Minister of Australia, 10 November 2026. <https://www.pm.gov.au/media/new-australian-ai-safety-and-security-protections>

[2] Anthony Albanese. 2026. *AI in Australia's Interests*. Speech, Office of the Prime Minister of Australia, 15 July 2026. <https://www.pm.gov.au/media/ai-australias-interests-0>

[3] Katie Alexander, Iris Day, Christopher Finnegan, Connor Thrall, and Zoe Zhou. 2026. *Data Centre Investment in Australia*. Insight 2026-11, Reserve Bank of Australia, 9 November 2026. <https://www.rba.gov.au/publications/insights/australian-economy/2026/data-centre-investment-in-australia.html>

[4] Australian Energy Market Operator (AEMO). 2026. *2026 ESOO Data Centre Forecasting Overview*. AEMO, 25 August 2026. <https://www.aemo.com.au/-/media/files/electricity/nem/planning_and_forecasting/nem_esoo/2026/2026-esoo-data-centre-forecasting-overview.pdf>

[5] Anthropic. 2026. *Statement on the US government directive to suspend access to Fable 5 and Mythos 5*. Anthropic, 12 June 2026. <https://www.anthropic.com/news/fable-mythos-access>

[6] Anthropic. 2026. *Redeploying Fable 5*. Anthropic, 30 June 2026. <https://www.anthropic.com/news/redeploying-fable-5>

[7] *Bartz v Anthropic PBC*. 2025. Order on Fair Use, US District Court for the Northern District of California, Case No. 3:24-cv-05417, 23 June 2025. <https://storage.courtlistener.com/recap/gov.uscourts.cand.434709/gov.uscourts.cand.434709.231.0_5.pdf>

[8] Alex Brewster and Grace Nakamura. 2026. *AI giant Anthropic signs agreement for $32b Queensland data centre*. ABC News, 16 September 2026. <https://www.abc.net.au/news/2026-09-16/queensland-data-centre-anthropic-dalby/107160640>

[9] Bureau of Industry and Security (BIS). 2026. *Guidance Regarding Enforcement of License Requirements for Advanced Computing Items for Entities Headquartered in Country Group D:5 and Macau*. US Department of Commerce, 31 May 2026. <https://www.bis.gov/media/documents/bis-guidance-may-31-2026.pdf>

[10] Kate Chaney. 2026. *Additional comments from Ms Kate Chaney MP*. In Joint Select Committee on Artificial Intelligence, *Artificial Intelligence – the Australian way*, Parliament of Australia, 24 November 2026. <https://www.aph.gov.au/Parliamentary_Business/Committees/Joint/Artificial_Intelligence/ArtificialIntelligence/Report/Additional_comments_from_Ms_Kate_Chaney_MP>

[11] Commonwealth Attorney-General's Department. 2025. *Copyright and Artificial Intelligence Reference Group (CAIRG)*. Australian Government, October 2025 update. <https://www.ag.gov.au/rights-and-protections/copyright/copyright-and-artificial-intelligence-reference-group-cairg>

[12] Commonwealth Bank of Australia. 2026. *Australia's data centre boom: a $150 billion investment opportunity*. CommBank Newsroom, 6 August 2026. <https://www.commbank.com.au/articles/newsroom/2026/08/australias-data-centre-boom.html>

[13] Department of Industry, Science and Resources. 2026. *Expectations of data centres and AI infrastructure developers*. Australian Government, 23 March 2026. <https://www.industry.gov.au/publications/expectations-data-centres-and-ai-infrastructure-developers>

[14] Department of Infrastructure, Transport, Regional Development, Communications, Sport and the Arts. 2026. *Digital Duty of Care* (passage of the *Online Safety Amendment (Digital Duty of Care) Bill 2026*, 25 November 2026) (<https://www.infrastructure.gov.au/media-communications/internet/online-safety/digital-duty-care>); parliamentary bill record at <https://www.aph.gov.au/Parliamentary_Business/Bills_Legislation/Bills_Search_Results/Result?bId=r7553>.

[15] Department of the Prime Minister and Cabinet (Office of AI). 2026. *Getting it right: Building AI infrastructure that works for Australia* (Consultation paper, September 2026, <https://www.pmc.gov.au/resources/getting-it-right-building-ai-infrastructure-works-australia>) and *Public consultation insights* (November 2026, <https://www.pmc.gov.au/domestic-policy/office-ai/getting-it-right-building-ai-infrastructure-works-australia/public-consultation-insights>).

[16] Epoch AI. 2026. *Open models lag state-of-the-art closed models by 4 months*. Epoch AI Data Insights, 29 May 2026. <https://epoch.ai/data-insights/open-closed-eci-gap>

[17] Epoch AI. 2026. *Total Cost of Ownership of a One-Gigawatt AI Data Center*. Epoch AI Data Insights, May 2026. <https://epoch.ai/data-insights/ai-datacenter-cost-breakdown>

[18] EuroHPC Joint Undertaking. 2025. *AI Factories Access Modes*. European Union, 2025. <https://www.eurohpc-ju.europa.eu/ai-factories/ai-factories-access-modes_en>

[19] Erin Handley. 2026. *OpenAI hacked Medicare portal, Prime Minister Anthony Albanese says*. ABC News, 24 September 2026. <https://www.abc.net.au/news/2026-09-24/ai-agent-accessed-australian-government-site-pm-says/107189078>

[20] Infocomm Media Development Authority (IMDA) and Economic Development Board, Singapore. 2026. *Four Data Centre Proposals Selected as Part of Second Data Centre Call for Application*. Singapore Government, 21 August 2026. <https://www.imda.gov.sg/resources/press-releases-factsheets-and-speeches/four-data-centre-proposals-selected-as-part-of-second-data-centre-call-for-application>

[21] Joint Legislative Audit and Review Commission (JLARC). 2024. *Data Centers in Virginia*. Commonwealth of Virginia, December 2024. <https://jlarc.virginia.gov/landing-2024-data-centers-in-virginia.asp>

[22] Joint Legislative Audit and Review Commission (JLARC). 2026. *Economic Development Incentives 2026*. Report 623, Commonwealth of Virginia, November 2026. <https://jlarc.virginia.gov/pdfs/reports/Rpt623.pdf>

[23] Joint Select Committee on Artificial Intelligence (JSCAI). 2026. *Artificial Intelligence – the Australian way: In our interest. On our terms*. Parliament of Australia, 24 November 2026. <https://www.aph.gov.au/Parliamentary_Business/Committees/Joint/Artificial_Intelligence/ArtificialIntelligence/Report>

[24] Arman Shehabi et al. 2024. *2024 United States Data Center Energy Usage Report*. Lawrence Berkeley National Laboratory, December 2024. <https://eta.lbl.gov/publications/2024-lbnl-data-center-energy-usage-report>

[25] Mandala Partners. 2026. *The Economic Contribution of the Data Centre Industry in Australia*. Commissioned by Data Centres Australia, August 2026. <https://datacentres.org.au/wp-content/uploads/2026/08/2026-08_DCA-Mandala-The-Economic-Contribution-of-the-Data-Centre-Industry-in-Australia-digital.pdf>

[26] National Cabinet. 2026. *Meeting of National Cabinet: Communique*. Office of the Prime Minister of Australia, 26 August 2026. <https://www.pm.gov.au/media/meeting-national-cabinet-26-august-26>

[27] Northern Land Council. 2026. *Submission 207 to the Senate Environment and Communications References Committee Inquiry into Artificial Intelligence and Data Centres*. Parliament of Australia, September 2026. <https://www.aph.gov.au/DocumentStore.ashx?id=64091ae6-dec5-47ec-a083-b32aa60fc35b&subId=803365>

[28] OpenAI. 2026. *How we will do better for Australia*. OpenAI, 28 September 2026 (updated 4 October 2026). <https://openai.com/index/how-we-will-do-better-for-australia/>

[29] OECD. 2026. *Securing AI Compute: Government Policy Approaches*, 13 October 2026 (<https://www.oecd.org/en/publications/securing-ai-compute_7f96dc99-en/full-report.html>); Innovation, Science and Economic Development Canada, *Canadian Sovereign AI Compute Strategy*, launched December 2024 (updated 4 June 2026) (<https://ised-isde.canada.ca/site/ised/en/canadian-sovereign-ai-compute-strategy>).

[30] Alasdair Phillips-Robins, Teddy Tawil, and Sam Winter-Levy. 2026. *The Compute Coalition: How to Build the Future of AI in the Free World*. Carnegie Endowment for International Peace, 8 June 2026. <https://carnegieendowment.org/research/2026/06/the-compute-coalition-how-to-build-the-future-of-ai-in-the-free-world>

[31] Joseph Walker. 2026. *Australia's Plan to Turn Compute Into Sovereign AI — Dr Andrew Charlton MP*. The Joe Walker Podcast, 16 August 2026. <https://josephnoelwalker.com/andrew-charlton/>

[32] Joseph Walker. 2026. *The Geostrategic Case for Compute in Australia — Janet Egan*. The Joe Walker Podcast, 27 August 2026. <https://josephnoelwalker.com/janet-egan/>

[33] Joseph Walker. 2026. *AI Factories in the Outback — Tim Nelson*. The Joe Walker Podcast, 14 October 2026. <https://josephnoelwalker.com/tim-nelson/>

[34] Joseph Walker. 2026. *"Fibre Optics Mark II": Why Data Centres Will Change the World and Bankrupt Their Builders — John Hempton*. The Joe Walker Podcast, 4 November 2026. <https://josephnoelwalker.com/john-hempton/>

[35] Anika Wells. 2026. *Australia's Digital Duty of Care becomes law* (Media release, 25 November 2026, <https://minister.infrastructure.gov.au/wells/media-release/australias-digital-duty-care-becomes-law>) and *Radio National Breakfast interview with Sally Sara* (Transcript, 25 November 2026, <https://minister.infrastructure.gov.au/wells/transcript/radio-national-sally-sara>).

[36] Productivity Commission. 2025. *Harnessing data and digital technology*. Inquiry Report, Australian Government, 19 December 2025 (<https://www.pc.gov.au/inquiries-and-research/data-digital/>); see also Joseph Walker, *How Can Australia Get a Piece of the AI Action? — Danielle Wood*, The Joe Walker Podcast, 4 June 2026 (<https://josephnoelwalker.com/danielle-wood/>).
