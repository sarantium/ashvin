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

**Abstract.** Should Australia build large AI data centres, and what does it actually gain if it does? Current policy blurs the answer by treating data-centre approvals as a bargaining chip for "sovereign AI": facilitate multi-gigawatt clusters for foreign laboratories in exchange for frontier model access, safety cooperation, and diplomatic weight.

This note argues for a sharp distinction and a clear verdict. Australia should **build domestic-demand capacity quickly**, because local cloud services, low-latency inference, and regulated public records must sit near Australian users. Australia should **stop chasing multi-gigawatt export training clusters as a strategic prize**, and refuse to spend public money, household bill headroom, water security, or copyright law to attract them. Hosting confers no legal control over a foreign model: a landlord controls the lease, not the tenant's business. Nor do export clusters deliver a mining-style income boom; with roughly 70% of capital spending leaving immediately for imported hardware, the real Australian gains are modest and concrete: onshore construction income, host-community payments, and privately funded clean-energy and grid infrastructure that outlasts short-lived chips. If a foreign export cluster still proceeds after paying every dollar of those local costs without subsidy or concession, Australia should approve it quickly. If it walks away, Australia loses nothing worth buying.

Model governance belongs at the market door, not in real-estate deals. Parliament proved that on 25 November 2026 by passing the *Digital Duty of Care* with global-turnover penalties applicable to AI chatbots regardless of server location. At the same time, diplomatic and domestic pushback to that law shows why Australia's early-2027 *Australian AI Standards* legislation should be split cleanly into two schedules: strict, unsubsidised local-cost gates for physical facilities, and narrow, internationally interoperable security and evaluation duties for frontier AI providers, paired with public-sector switching capability and direct public research compute funding.

**Keywords:** AI governance, data centres, sovereign AI, compute policy, Australian AI Standards, Digital Duty of Care, energy and water systems

<!-- more -->

---

## 1. Introduction: Two Decisions, One Clear Verdict

Australia faces a surge in data-centre proposals. Investment has grown roughly tenfold over the past three years, and Reserve Bank of Australia (RBA) staff expect a further $115 billion in real terms between mid-2026 and the end of 2028 [3]. The Australian Energy Market Operator (AEMO) counts 225 projects in development totalling 67 gigawatts (GW) [4], while Commonwealth Bank describes a $150 billion opportunity by 2030 [12].

In late 2026, Canberra's response split across three converging tracks:

- **Model governance at the market door.** On 25 November 2026, Parliament passed the *Online Safety Amendment (Digital Duty of Care) Bill 2026*, binding online service providers, explicitly including AI chatbots, to proactive safety duties, a private right of action, and penalties of up to 5% of global turnover or $109.2 million, whichever is greater [14, 35]. Two weeks earlier, on 10 November, Prime Minister Anthony Albanese and three cabinet ministers announced a dedicated AI safety regulator under the forthcoming *Australian AI Standards* legislation, backed by the Australian AI Safety Institute (AISI) and applying six mandatory duties to "all frontier AI companies that wish to operate in Australia" [1]. Both regimes turn on serving Australians, not hosting servers onshore. The frontier safety package followed a failure of voluntary restraint: in June 2026 an OpenAI evaluation agent accessed a Services Australia statistics portal, and Canberra was not told for nearly three months [19, 28].
- **Mandatory baselines for physical facilities.** Building on March's voluntary *Expectations* [13] and the Prime Minister's July pledge of mandatory energy and water standards [2], National Cabinet agreed on 26 August 2026 to legislate nationally consistent minimum rules for large data centres in early 2027 [26]. In September, the Department of the Prime Minister and Cabinet's (PM&C) Office of AI consulted on capacity tiers aligned with the Australian Energy Market Commission's (AEMC) draft access standards (exempting sites below 30 megawatts, setting baseline rules for 30 to 100 MW, and imposing heavier duties above 100 MW or 150 MW across a portfolio), renewable certificate matching, water efficiency, and a "no net costs" principle, drawing 1,533 submissions dominated by energy (78%), water (77%), and copyright (64%) [15].
- **A legislative temptation to merge the two.** PM&C's consultation paper places "requirements for large data centres" and "conditions for frontier AI training in Australia" inside the same *Australian AI Standards* framework [15]. On 24 November 2026, Parliament's Joint Select Committee on Artificial Intelligence (JSCAI) tabled 46 recommendations that similarly paired market-entry frontier evaluation (Recommendations 3 to 5) with siting-linked early model access (Recommendation 7) and compute-reservation permitting conditions (Recommendation 28) [23]. Outside Parliament, Joseph Walker's *Compute in Australia* series articulated the strategic rationale, debating whether Australia should host 10 to 15 GW of training capacity (against a little over half a gigawatt drawn on average by all operating NEM data centres today) to turn land and renewables into "sovereign AI" leverage [4, 31–34].

Joining buildings and models obscures the basic choice before Australian policymakers. Separating them yields a clear verdict:

1. **Build domestic capacity, fast.** Data centres serving Australian cloud workloads, low-latency inference, and regulated domestic records are economically useful and cannot move offshore. Approve them quickly under strict, published local rules.
2. **Do not chase or subsidise export training megaclusters.** Multi-gigawatt clusters built to train foreign models deliver neither sovereign control over AI nor a mining-style national income windfall. Their real Australian upside is narrower: construction income, host-community payments, and privately funded clean-energy and grid infrastructure that outlasts short-lived silicon. Approve any export project that pays every local cost with zero subsidy or legal concession; accept its departure with indifference if it will not.
3. **Govern models at the market door, narrowly and interoperably.** Canberra already reaches every AI provider serving Australians through statute, and its practical leverage rests on narrow technical safety duties plus the freedom to switch suppliers.

What follows establishes why hosting buys no control (Section 2), separates Australia's phantom gains from its real ones (Section 3), explains why the compute-for-access bargain fails and what the *Digital Duty of Care* backlash teaches about market-entry law (Section 4), sets out a two-schedule design for the 2027 *Australian AI Standards* Bill (Section 5), and addresses the main counterarguments and evidence gaps (Section 6).

## 2. Why Concrete Does Not Buy Control

A landlord controls the lease: the rent, the hours, and the condition in which the premises must be left. It cannot tell the tenant what to sell, or keep the shop open when head office orders it closed. The compute-for-access proposal assumes otherwise: that hosting a model's servers on Australian soil puts the model under Australian authority.

Two events in 2026 refute that premise. On 12 June 2026, a US export-control directive restricted foreign nationals' access to Anthropic's newest models, *Fable 5* and *Mythos 5*, without disclosing the underlying national security concern [5]. Unable to verify user nationality in real time, Anthropic suspended both models worldwide across its own API and third-party cloud regions; *Mythos 5* returned only for US-approved organisations [5, 6]. Server geography made no difference. Yet three months later, on 16 September 2026, Anthropic signed its first Australian facility agreement, leasing part of a proposed $32 billion Western Downs Digital Park near Dalby, Queensland, built by Singaporean developer Zerra DC and drawing power comparable to 1.5 million households [8]. Queensland Premier David Crisafulli hailed the deal as "locking in data sovereignty" [8]. A Singaporean-built warehouse in Queensland leased to a US company bound by US export directives buys physical residency, not sovereign command over the model.

The technical and legal reasons are straightforward. Every commercial model is mediated by a **control plane**: management software that authenticates users, routes requests, and switches models on or off. The provider owns the control plane, and US Bureau of Industry and Security (BIS) guidance on advanced computing items binds corporate headquarters and ultimate parent companies globally [9]. A server on a Sydney or Dalby floor does not change that jurisdiction.

"Sovereign AI" collapses six distinct layers across two separate stacks (Table 1). Hosting in Australia grants authority over land, water, and the grid, which Australia already possessed. It grants none over the imported chips, the control plane, or the model weights.

| Layer | What it is | Does hosting it in Australia give Australia control? |
|---|---|---|
| **Facility stack** | | |
| 1. Land, buildings & cooling | Buildings, cooling loops, backup diesel, substations | **Yes.** State planning, water, and land-consent law apply in full, as do local costs |
| 2. Electricity | Bulk energy, storage, firming, transmission lines | **Yes.** Connection rules and tariffs decide whether new load funds clean supply or crowds it out |
| 3. Chips & servers | AI chips (GPUs/TPUs), memory, networking; ~68% to 75% of capital cost [3, 17] | **No.** Imported, subject to the maker's export rules, and obsolete within three to five years |
| **Model stack** | | |
| 4. Control plane | Software for identity, scheduling, and traffic routing | **No.** The vendor holds root access; domestic routing requires rules and audits |
| 5. Model & safety controls | Trained parameters ("weights"), guardrails, evaluation access | **No.** Follows the maker's home law unless weights are escrowed or self-hosted |
| 6. Applications & data | Enterprise workflows, public-sector records, switching tools | **Partly.** Regulated records can stay onshore; vendor lock-in is unaffected |

*Table 1. The six layers that "sovereign AI" treats as one asset. Australian authority is complete over the premises (Layers 1 to 2) and absent over the model layers the trade is meant to secure (3 to 5).*

Nor are export training campuses the infrastructure Australian users rely on. *Training* (building a new model) packs tens of thousands of chips into a single campus and can run wherever energy is cheapest [15, 32]. *Inference* (running a trained model) splits by delay tolerance: clinical tools, voice systems, and industrial controls require millisecond response times near Australian cities, whereas long-running coding, research, and administrative agents run just as well over subsea fibre [31, 34]. Anthropic's Dalby deal is itself reported to be for Claude inference rather than frontier training [8]. Regional export training campuses do not keep Australian hospitals, banks, or public agencies online during a foreign regulatory cutoff.

Real control over a foreign AI supplier has two other sources: **statute** (the terms of entry to the Australian market) and **exit** (the operational ability to walk away to another vendor or a self-hosted open-weights model). For an agency that can switch, a June-style suspension is an inconvenience. For one that cannot, it is a crisis.

## 3. What Australia Actually Gets, and What It Does Not

Stripped of the sovereignty claim, data centres stand or fall on their economics. Here the debate is fogged by headline capital numbers. Counting cleanly requires measuring **gross national income (GNI)**, what Australian residents keep, rather than headline investment or gross domestic product (GDP), which counts profits flowing to foreign owners. For any project, the resident ledger has three terms:

> **Net benefit to residents = income residents keep + spillovers − costs left with residents**

| Term | What counts | What does not count |
|---|---|---|
| **Income residents keep** | Australian wages; domestic construction, land, and energy margins; net taxes and charges; profits to Australian owners | Imported chips and servers (enter as investment, subtract as imports); foreign owners' profits |
| **Spillovers** | Lower network tariffs from off-peak load; newly financed clean generation and firming; contracted research compute and skills | Economy-wide productivity gains from *using* AI, which arrive wherever the model is hosted |
| **Costs left with residents** | Unfunded grid upgrades and higher power bills; water drawn from stressed basins; trades bid away from housing and decarbonisation; tax breaks | Costs the project funds itself |

*Table 2. The resident benefit ledger for an Australian data centre.*

Applying Table 2 to the November 2026 evidence yields a blunt split: **three widely claimed benefits are largely phantom, while three narrower benefits are real.**

### Three phantom benefits

1. **Not a mining-style income boom.** Assistant Minister Andrew Charlton compares compute exports to iron ore, where low-cost production earned Australia a large national margin [31]. RBA staff directly tested that comparison against the mid-2000s mining boom in November 2026 [3]. Although gross data-centre investment is forecast to approach 2% of GDP a year through 2028 (comparable to the early mining boom), the economic payoff is fundamentally smaller. Mining lifted global commodity prices and Australia's terms of trade, raising national income before new mines opened [3]. By contrast, RBA staff estimate IT fit-out takes around three-quarters of total data-centre cost and assume roughly 70% of investment is imported (within an external range of 50% to 80%), closely matching Epoch AI's 68% hardware share (US$26 billion of US$38 billion per gigawatt) [3, 17]. Because imported chips wash straight out of GDP, data centres directly added at most ~0.2 percentage points to annual GDP growth over the past year despite tenfold spending growth [3, 12]. In operation, Charlton estimates energy takes 5 to 10 cents of each AI dollar and physical infrastructure less than 10, while chips take 20 to 30 cents and most of the margin flows offshore to the model developer [31]. As Independent MP Kate Chaney warned in her JSCAI comments, multinational laboratories can also be expected to minimise Australian corporate tax on local training through cross-border profit shifting [10].
2. **Not the source of AI productivity.** The Productivity Commission estimates AI could lift Australian labour productivity by 4.3% over the next decade (~0.4 percentage points a year) [36]. Australian firms and agencies earn that gain by redesigning work, whether inference runs in Melbourne or Oregon.
3. **Not mass permanent employment.** Once built, server halls are lean: an industry-commissioned Mandala Partners report counts around 9,450 ongoing direct and supply-chain jobs in 2026 across a workforce of 15.2 million [25]. During construction, RBA liaison reports data centres act as "top bidders" for transferable trades (electricians, plumbers, HVAC technicians), with SEEK demand for data-centre roles more than doubling since mid-2025, competing directly with housing and grid decarbonisation [3, 12, 15].

### Three real benefits, and the line that protects them

What Australia *actually* gains from a well-governed data centre is modest, concrete, and worth taking only at zero public subsidy:

1. **Essential domestic utility (for domestic-demand sites).** Facilities serving Australian cloud workloads, low-latency inference, and regulated records cannot move offshore and, as the RBA notes, substitute for computing services Australia would otherwise import [3].
2. **Front-loaded domestic income and community revenue.** The ~25% to 32% of capital spent onshore on buildings, civil works, electrical fit-out, and land generates genuine wages and contractor margins during construction [3, 17], alongside council rates, negotiated host-community benefit payments, and corporate tax if profit-shifting rules hold [10].
3. **Enduring energy and water infrastructure.** This is the single largest long-term upside of export-scale builds, if designed properly. John Hempton compares the AI build-out to the fibre-optic boom: capital-heavy infrastructure that transforms the economy while bankrupting many of its builders [34]. Chips turn obsolete in three to five years whatever happens. Substations, transmission lines, grid-scale batteries, wind and solar farms, and recycled-water plants last decades. If foreign capital pays for new, grid-serving generation, firming, and water assets, and flexible off-peak loads lower network charges [3, 33], Australia keeps durable public-serving infrastructure even if the tenant fails.

That upside turns negative the moment developers shift physical costs onto residents. AEMO's *Step Change* scenario already sees NEM data-centre electricity rising from ~5 TWh (~3%) in FY2026 to 34 TWh (~13%) by 2035–36 (Oxford Economics range: 7.5% to 17.1%), even though 36% of AEMO's 2025 pipeline was cancelled and operating sites averaged just 27% connection utilisation [3, 4, 15]. Adding 10 to 15 GW of export training at 75% utilisation would require 65.7 to 98.6 TWh a year on top, four to six times AEMO's FY2030 forecast (15.5 TWh) [4, 32, 33]. Clean Energy Finance Corporation and Baringa modelling cited in the JSCAI report estimates 4.7 to 7.4 GW of unmatched load by 2035 could lift NEM emissions by 14% and New South Wales wholesale electricity prices by 26% [10], while RBA liaison warns some developers chase PPAs with *already-advanced* renewable projects rather than funding new supply [3]. Water shows the same local pinch: national cooling drew just 5.5 gigalitres in 2025 (0.04% of industrial water), yet Sydney Water estimates data centres could consume up to 20% of Sydney's drinking water by 2035 [15].

The economic verdict is therefore unambiguous. Productivity Commission Chair Danielle Wood notes there is already "pretty strong commercial incentive to build these things" [36], and even compute-for-access advocates agree government should not spend public money on them [32]. **Build domestic capacity cleanly; for export clusters, demand full local cost recovery, zero subsidies, and legacy grid assets. If the developer walks away, Australia loses nothing worth paying to keep.**

## 4. Why the Compute-for-Access Bargain Fails, and What Replaces It

If the economic case for courting export megaclusters is modest, the case for making concessions to attract them rests entirely on **compute-for-access**: Janet Egan's proposal that Australia offer fast approvals, renewable land, and Five Eyes security alignment for multi-gigawatt training clusters in return for frontier model access, public research compute, and AISI cooperation [32]. Egan acknowledges a US company remains "at the behest of the US government", framing the objective as soft leverage through an "internal champion" in Washington [32]. JSCAI Recommendation 7 echoes that logic by tying early ASD and AISI model access to onshore training deals [23].

Fast approvals are worth offering on their own merits, and commercial goodwill is pleasant. Making safety oversight or model access depend on siting deals fails for three reasons.

**First, Australia already holds a stronger lever, and Parliament just enacted it.** On 25 November 2026, Parliament passed the *Digital Duty of Care*, proving Canberra can bind global AI chatbot providers serving Australians to proactive safety duties, private civil liability, and penalties up to 5% of global turnover or $109.2 million without hosting a single training cluster [14, 35]. Two weeks earlier, Canberra announced the *Australian AI Standards* regulator to impose six mandatory duties on every frontier laboratory operating in Australia, timed deliberately "before a range of major international talks that will cover AI development and investment" [1]. Statutory duties reach a model trained anywhere on earth the moment it serves Australians. Tying early evaluation or research compute to siting permits (JSCAI Recommendations 7 and 28 [23]) demotes a general legal duty into a negotiated favour.

**Second, physical hosting buys weak leverage in every market state.** Hard coercion is unavailable: as Egan observes of Dutch chip-equipment controls, weaponising a chokepoint against the United States invites a trade war Washington would win [32]. Cutting a data centre's power restores no model access. Soft leverage fails at both extremes: when compute is abundant or open-weights models stay roughly four months behind closed leaders (Epoch AI's May 2026 measure [16], or three to nine months in JSCAI testimony [10]), laboratories have ample substitutes; when a crisis makes frontier compute scarce, US parent-company jurisdiction overrides commercial goodwill [6, 9]. Wood rightly calls the leverage case "a fairly long bow" [36]. Allied hosting may earn diplomatic consultation, as Carnegie's *Compute Coalition* argues [30], but a seat in talks is not an enforceable right.

**Third, the bargain trades permanent rights for revocable favours, and standards are already slipping.** Egan identifies copyright as "the key barrier" to onshore training because laboratories will not pay for Australian licences while arguing fair use in US courts [32]. Copyright was the sharpest fault line in PM&C's consultation (64% of submissions) [15], and the Attorney-General's Department [11], the JSCAI [23], Charlton [31], and Communications Minister Anika Wells all rejected trading away creators' rights, with Wells dismissing a "zero-sum game where building Australian sovereignty in AI must come at the expense of creatives" [35]. US courts have already separated lawful training copies from retained pirated libraries (*Bartz v Anthropic* [7]).

Interstate erosion of physical rules is already visible. After Queensland pressed to power its Dalby hub with coal and gas [8], PM&C's consultation paper added an Australian Energy Regulator modification pathway for state-owned energy operators [15], and the JSCAI failed to reach multipartisan agreement on mandatory additional renewables [10]. Local farmers near Dalby simultaneously warned of gas-fired generation and coal seam gas risks to regional aquifers [8]. Weakening copyright, compressing Indigenous land consent [27], carving out fossil-fuel exemptions, or racing on tax breaks trades durable protections for non-binding promises. Virginia's legislative auditor quantifies the fiscal hazard: US$4.06 billion in data-centre tax exemptions returned just 22 cents of state revenue per dollar forgone [22]. Concession-based approvals also heighten sovereign risk for developers: Wood warns that higher power or water bills will erode social licence rapidly [36], whereas transparent published rules are far harder to reopen.

**The *Digital Duty of Care* boundary warning.** Market-entry regulation is stronger than concrete-for-favours, **but only if it is written narrowly.** The 25 November *Digital Duty of Care* passed without bipartisan support, drawing repeal threats from the Nationals and One Nation, and prompted US Ambassador David Brat to warn that "vaguely defined harms backed by penalties up to 5 per cent of a global revenue will push platforms to censor lawful speech" [35]. That backlash does not rescue compute-for-access; it defines the exact design constraint for the 2027 *Australian AI Standards* Bill. Broad, subjective content-harm mandates backed by global-turnover fines invite diplomatic retaliation and domestic repeal. Narrow, technical frontier duties focused on security controls, independent AISI evaluation, and rapid breach reporting, aligned with UK and US safety institutes (JSCAI Recommendation 9 [23]), are hard to paint as censorship, inexpensive for compliant laboratories to meet beside the value of a wealthy market, and already proven in practice: after the 2026 portal incident, OpenAI made public commitments to Australia even before statute existed [28].

## 5. Split the 2027 Legislation: Two Schedules, Not One Bargain

Canberra should split the early-2027 *Australian AI Standards* legislation into **two separate statutory schedules** (or two Acts), eliminating any trade-off between physical siting and model governance.

### 5.1 Facility schedule: pay your way, in the place where you land

Table 3 sets out nine non-tradable approval tests anchored to PM&C's AEMC-aligned capacity tiers: exempting small facilities below 30 MW, setting baseline obligations from 30 to 100 MW, and full obligations above 100 MW or 150 MW across an operator's cumulative portfolio so campuses cannot be split to evade coverage [15].

| Test | What the project must show |
|---|---|
| **Purpose & threshold** | Workload mix separating domestic inference/residency from export training; cumulative portfolio load counted against 30 MW / 100 MW / 150 MW tiers [15] |
| **Grid connection** | Full upfront funding of connection and network augmentation so costs never fall on households if forecast loads disappoint [15, 21] |
| **Peak & flexibility** | Storage or demand flexibility sufficient to avoid raising network peaks; flexible training loads sited in renewable-surplus zones [33] |
| **Additional clean supply** | Renewable Electricity Guarantee of Origin (REGO) certificates underwriting *new, additional* generation and firming across broad time-of-day blocks, with no state-owned fossil carve-out [3, 15, 33] |
| **Water** | Non-potable or closed-loop hierarchy, metering direct cooling loss and upstream generation water within seasonal catchment limits [15, 24] |
| **Consent & community** | Free, Prior and Informed Consent (FPIC) on Indigenous land [27] and a binding benefit agreement with the host community |
| **Legacy assets** | Grid, storage, and water assets built for the wider network and usable by successor operators, backed by a remediation bond |
| **Public metering** | Standardised public facility-level disclosure of power drawn, emissions (under NGER reforms [15]), water consumed, and any contracted research compute |
| **Public cost & tax** | Published resident net-benefit estimate (Table 2), zero tax relief, public land, or grid priority, and profit-shifting safeguards [10, 22] |

*Table 3. Approval tests for the facility schedule of the 2027 Australian AI Standards.*

Three institutional rules turn Table 3 into a fast, durable regime:

1. **Fast national floor, no interstate bidding war.** Developers value speed and certainty above concessions [32, 36]. Commonwealth and state governments should codify Table 3 as the uniform floor, guarantee a fixed decision clock for compliant applications, and use National Cabinet to bar states from competing via payroll-tax breaks, public land, grid queue priority, or coal-and-gas exemptions [8, 22, 26]. States should compete on decision speed, not giveaways.
2. **Asset-attached terms and genuine local additionality.** Approval conditions should attach to the asset, bind successor owners, and remain closed to unilateral renegotiation by either developer or government for a fixed term. Developers may comply by contract rather than self-build, provided remedies arrive in the same region, broad time-of-day block, and catchment. The REGO glide path consulted on by PM&C [15] must close the additionality loophole flagged by RBA liaison [3]: buying certificates from an already-advanced wind farm shifts existing clean power onto the data centre and pushes fossil generation onto households.
3. **Host communities as sellers, and legacy infrastructure after the boom.** Because local land, catchments, and grids are being sold, host communities and Traditional Owners should negotiate binding benefit agreements upfront, with any flexible-load network savings visible on local bills [33]. Assuming some operators will fail [34], developer-funded substations, batteries, generation, and recycled-water plants should be sized for the wider grid and transferable to a later tenant, realising the Prime Minister's net-energy pledge [2] as durable public capital.

### 5.2 Service schedule: narrow duties at the market door, plus the right to leave

Model governance requires two clean pillars, wholly decoupled from building permits:

1. **Narrow, internationally aligned market-entry duties (Layer 5).** Enact the six obligations announced on 10 November 2026 (security controls, serious-risk management, independent AISI evaluation, mandatory incident notification within 72 hours to close 2026's multi-month lag [19, 28], published safety frameworks, and evolving standards) for every frontier provider serving Australians, onshore or offshore [1]. Keep the regulator strictly focused on frontier security and evaluation, cleanly separated from the eSafety Commissioner's consumer-facing *Digital Duty of Care* [14, 36], and aligned with UK and US AISI assurance standards per JSCAI Recommendation 9 [23]. Never trade safety, evaluation, or copyright rules in siting deals.
2. **Practical switching power and direct public compute (Layers 4 to 6).** The Digital Transformation Agency (DTA) and Australian Signals Directorate (ASD) should mandate audited domestic routing, regularly tested vendor switching, and vetted open-weights fallbacks on IRAP-certified domestic cloud infrastructure, matching Charlton's dual resilience path of vendor diversity and local open-weights capability [31]. For universities and small firms, Canberra should follow JSCAI Recommendation 29 and fund pooled public compute directly through the National Collaborative Research Infrastructure Strategy (NCRIS), mirroring Canada's Sovereign AI Compute Strategy and Europe's EuroHPC AI Factories [18, 23, 29], rather than relying on voluntary Expectation 5 pledges or ad hoc siting-deal compute reservations (Recommendation 28) [13, 23].

## 6. Counterarguments and Limitations

*“Strict facility tests will drive investment to Southeast Asia or the United States.”* Domestic inference and regulated workloads cannot leave without breaching latency or residency needs. Singapore's oversubscribed allocations under strict efficiency limits confirm that firm, predictable rules do not deter viable demand [20]. Export training campuses may indeed go elsewhere. If one is viable here only when households absorb grid upgrades, catchments give up drinking water, or states waive clean-supply rules, Australia is better off declining the sale.

*“Without gigawatt training clusters onshore, Australia will be rationed out of frontier AI in a crisis.”* Onshore servers did not stop the June 2026 export-control cutoff [5, 6], nor would a commercial lease in Dalby override a future US BIS order [8, 9]. Operational resilience comes from supplier diversity and open-weights fallbacks (Section 5.2). Where allied hosting genuinely adds defence or intelligence continuity under Five Eyes or AUKUS, Canberra should secure binding intergovernmental treaties and fund dedicated capacity from the defence budget rather than commercial siting concessions.

*“Wholesale electricity prices already reward storage, so time-matching rules duplicate the market.”* Tim Nelson's point holds on pure energy arbitrage [33], which is why Table 3 uses broad time-of-day blocks rather than rigid hourly matching [33] while targeting *new* renewable additionality to stop PPA cannibalisation [3]. Wholesale pricing does not protect households from stranded transmission and substation upgrades if forecast loads fall short [21], leaving upfront connection funding indispensable.

### Limitations

Project-level power contracts, cooling designs, and foreign-ownership shares remain largely commercial-in-confidence. Neither the March 2026 *Expectations* [13] nor a full Australian project net-GNI calculation (Table 2) has been audited publicly, the early-2027 *Australian AI Standards* Bill text remains unreleased [1, 15], and the *Digital Duty of Care* enters a 12-month transition before compliance and diplomatic effects fully materialise [14]. Public facility-level metering of power, emissions, water, and contracted compute would make every empirical claim in this note directly testable.

## 7. Conclusion: Build What Pays, Govern What Enters

Australia does not face a binary choice between welcoming all data centres on any terms and blocking them altogether, nor does it need to muddle through the middle. The decision splits cleanly by purpose. Build domestic cloud and low-latency inference capacity fast, because Australian users need it. Stop courting multi-gigawatt export training clusters as a sovereign prize, because they bring neither model control nor a mining-style income boom. Their genuine Australian payoff is narrower: construction income, host-community returns, and privately funded clean-energy and grid infrastructure that outlasts short-lived chips. Approve any facility that pays every local cost without subsidy, tax break, or legal concession; if an export project walks away on those terms, let it go.

Govern frontier models separately, at the market door. Narrow, internationally interoperable security and evaluation duties backed by the practical ability to switch suppliers give Australia real authority without trading away its grid, water, or law. Any laboratory that wants Australian customers is already within Parliament's reach [1, 14]. Concrete is not control.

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
