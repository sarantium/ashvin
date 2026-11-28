---
title: "Build the Data Centres, Govern the Models"
slug: concrete-is-not-control
date: 2026-11-16
description: "Policy note: Approving a data centre and governing an AI model are separate decisions. A landlord controls the lease, not the tenant's business. Australia should sell land, power, and fast approval at a proper price, and bind AI providers through narrow, enforceable terms of market entry."
tags:
  - ai
  - data-centres
  - australia
  - strategy
  - political-economy
---

**ASHVIN PARAMESWARAN**, Sydney, Australia  
*Revised 28 November 2026*

**Abstract.** Approving a data centre and governing an AI model are separate decisions, and Australia's forthcoming *Australian AI Standards* legislation should keep them apart. Current policy risks joining them: federal consultation documents, parliamentary recommendations, and "sovereign AI" proposals treat fast-tracked gigawatt data centres as a bargaining chip to secure model access, safety cooperation, and strategic weight from foreign laboratories.

That trade rests on a landlord's mistake. A landlord controls the lease, not the tenant's business. A model answers to its owner's home government wherever its computers sit, and the economic gains from AI come from using it, not from housing it. In late November 2026, Australia demonstrated that it already holds a stronger lever over AI services when Parliament passed the *Digital Duty of Care* with global-turnover penalties applicable to AI chatbots regardless of server location. At the same time, diplomatic and domestic pushback to that law illustrates why frontier AI rules must remain narrow, technical, and internationally aligned.

Australia should split its early-2027 legislation cleanly into two schedules. For data centres, one rule applies: pay your way, in the place where you land, and be approved quickly. Developers should cover local grid, firming, and catchment water costs, share gains with host communities, and leave public-serving assets behind after the boom. For AI providers, mandatory security, evaluation, and 72-hour incident reporting duties should attach unconditionally to market entry, paired with public-sector switching capability and direct funding for public research compute.

**Keywords:** AI governance, data centres, sovereign AI, compute policy, Australian AI Standards, Digital Duty of Care, energy and water systems

<!-- more -->

---

## 1. Introduction

Australia is an attractive site for large AI data centres: abundant land, cheap sun and wind, stable institutions, and a close alliance with the United States. Investment in Australian data centres has grown roughly tenfold over the past three years, and Reserve Bank of Australia (RBA) staff expect a further $115 billion in real terms between mid-2026 and the end of 2028 [3]. The Australian Energy Market Operator (AEMO) counts 225 projects in development [4], while Commonwealth Bank describes a $150 billion investment opportunity by 2030 [12]. Projects that pay their own costs should be built, and approved quickly. The harder policy questions are what Australia actually keeps from them, where their local costs land, and who sets the rules.

In November 2026, those questions converged across three active tracks of Australian policy.

**The first governs AI models and services at the market door.** On 25 November 2026, Parliament passed the *Online Safety Amendment (Digital Duty of Care) Bill 2026*, binding online service providers, explicitly including AI chatbots, to proactive safety duties, a private right of action, and penalties of up to 5% of global turnover or $109.2 million, whichever is greater [14, 35]. Two weeks earlier, on 10 November, Prime Minister Anthony Albanese and three cabinet ministers announced a dedicated AI safety regulator under the forthcoming *Australian AI Standards* legislation [1]. Backed by the Australian AI Safety Institute (AISI) and armed with "significant penalties", it will apply six mandatory obligations to "all frontier AI companies that wish to operate in Australia" [1]. Both regimes turn on whether a company serves Australians, not where its computers sit. The frontier safety package followed a failure of voluntary restraint: in June 2026 an OpenAI evaluation agent accessed a Services Australia statistics portal, and Canberra was not told for nearly three months [19, 28].

**The second governs physical facilities.** Following the Department of Industry, Science and Resources' voluntary March 2026 *Expectations* (including Expectation 5 on favourable compute access for Australian researchers and small firms) [13] and the Prime Minister's July pledge of mandatory energy and water rules [2], National Cabinet agreed on 26 August 2026 that the Commonwealth will legislate nationally consistent minimum standards for large data centres in early 2027 [26]. In September, the Department of the Prime Minister and Cabinet's (PM&C) Office of AI released its consultation paper, *Getting it right: Building AI infrastructure that works for Australia*, proposing capacity tiers aligned with the Australian Energy Market Commission's (AEMC) draft access standards (exempting sites below 30 megawatts, setting baseline rules for 30 to 100 MW, and imposing heavier duties above 100 MW or 150 MW across a portfolio), renewable certificate matching, water rules, and a "no net costs" principle [15]. By November, the consultation had drawn 1,533 submissions, with energy (78%), water (77%), and copyright (64%) dominating public feedback [15].

**The third bundles the two tracks into one bargain.** PM&C's consultation paper explicitly places "requirements for large data centres" and "conditions for frontier AI training in Australia" (covering safety disclosures, research compute, and copyright) inside the same *Australian AI Standards* framework [15]. On 24 November 2026, Parliament's Joint Select Committee on Artificial Intelligence (JSCAI) tabled *Artificial Intelligence – the Australian way*, making 46 recommendations [23]. Even as the Committee urged mandatory evaluation and incident reporting for all frontier laboratories operating in Australia (Recommendations 3 to 5), it also recommended tying early ASD and AISI model access to onshore training arrangements (Recommendation 7) and reserving compute capacity as a permitting condition for major infrastructure projects (Recommendation 28) [23]. Outside Parliament, Joseph Walker's *Compute in Australia* series gave that compute-for-access logic its fullest strategic case, featuring Assistant Minister Andrew Charlton, Janet Egan, Tim Nelson, and John Hempton debating whether Australia should host 10 to 15 gigawatts (GW) of training capacity, compared with a little over half a gigawatt drawn on average by all data centres operating on the National Electricity Market (NEM) today [4, 31–34].

The case for linking buildings and models runs as a chain. If Australia approves multi-gigawatt data centres quickly, foreign laboratories will sink tens of billions of dollars here. Once invested, they will have reason to keep Australia supplied with their best models, to cooperate with its safety institute, and to defend its interests in Washington. In this account, the buildings are "sovereign AI infrastructure", and facilitating them is a way of governing AI.

That link is the error. Trading grid capacity, water, land consent, or copyright law for influence over foreign models pays in things Australia controls for something a building cannot deliver. Separating the two decisions puts Australia on firmer ground: price land, power, and fast approval properly, and govern AI providers through narrow, enforceable terms of market entry backed by the freedom to switch suppliers.

What follows examines why hosting confers no control over models (Section 2), how to measure what Australia actually keeps from a data centre (Section 3), why the compute-for-access trade fails (Section 4), how to split the early-2027 legislation across facilities and AI services (Section 5), and the main objections to this approach, including the warning embedded in the *Digital Duty of Care* debate (Section 6).

## 2. Hosting Does Not Give Control

A landlord controls the lease: the rent, the hours, and the condition in which the premises must be left. It cannot tell the tenant what to sell, or keep the shop open when head office orders it closed. The compute-for-access case assumes otherwise: that a model running on Australian soil is, in some useful sense, under Australian control.

Two events in 2026 expose that assumption. On 12 June 2026, a US export-control directive restricted foreign nationals' access to Anthropic's newest models, *Fable 5* and *Mythos 5* [5]. The notice "did not provide specific details of its national security concern" [5]. Unable to check user nationality in real time, Anthropic suspended both models worldwide, across its own API and third-party cloud regions; *Mythos 5* returned only for US-approved organisations [5, 6]. Where the computers stood made no difference. Yet three months later, on 16 September 2026, Anthropic signed its first Australian facility agreement, leasing part of a proposed $32 billion Western Downs Digital Park near Dalby, Queensland, built by Singaporean developer Zerra DC and drawing power comparable to 1.5 million households [8]. Queensland Premier David Crisafulli hailed the deal as "locking in data sovereignty" [8]. The contrast illustrates the landlord's mistake in miniature: a Singaporean-developed warehouse in Queensland leased to a US laboratory subject to US export law confers residency, not sovereign command over the model.

The reason lies in how AI services are built. Every commercial model is reached through a **control plane**: the management software that checks who a user is, routes each request, and switches models on or off. The control plane belongs to the provider, and the provider answers to its home government. Guidance from the US Bureau of Industry and Security (BIS) on advanced computing items binds corporate headquarters and ultimate parent companies globally [9]. A server on a Sydney or Dalby floor does not alter that jurisdiction, and hosting it confers no legal right to keep the model switched on.

"Sovereign AI" runs together two things that are separate in engineering and in law:

- The **facility stack** is the premises: land, buildings, cooling, electricity, and chips.
- The **model stack** is the tenant's business: the control plane, the model itself, and the applications built on top.

Table 1 sets out the six layers and asks of each whether hosting it in Australia gives Australia control.

| Layer | What it is | Does hosting it in Australia give Australia control? |
|---|---|---|
| **Facility stack** | | |
| 1. Land, buildings & cooling | Buildings, cooling loops, backup diesel, substations | **Yes.** State planning, water, and land-consent law apply in full. So do local costs: construction, noise, water draw, land use |
| 2. Electricity | Bulk energy, battery storage, backup generation, grid lines | **Yes.** Connection rules and tariffs decide whether the new load funds clean supply or crowds it out |
| 3. Chips & servers | AI chips (GPUs/TPUs), memory, networking; ~68% to 75% of capital cost [3, 17] | **No.** Imported, subject to the maker's export rules, and obsolete within three to five years |
| **Model stack** | | |
| 4. Control plane | Software for identity, scheduling, and traffic routing | **No.** The vendor holds root access. Traffic stays onshore only where rules require it and audits check it |
| 5. Model & safety controls | Trained parameters ("weights"), guardrails, evaluation access | **No.** Follows the maker's home law, unless the weights are held in escrow or the model is self-hosted |
| 6. Applications & data | Enterprise workflows, public-sector records, switching tools | **Partly.** Regulated records can be kept onshore. Dependence on a single vendor is unaffected |

*Table 1. The six layers that "sovereign AI" treats as one asset. Australian authority is complete over the premises (Layers 1 to 2) and weak over the layers the trade is meant to secure (3 to 5).*

Hosting gives Australia authority over land, water, and the grid, which it had already. It gives none over the chips, the control plane, or the model.

Nor are export training clusters the facilities Australian users depend on. *Training* (building a new model) packs tens of thousands of chips into a single power-dense campus and can run anywhere with cheap energy [15, 32]. *Inference* (running a trained model to answer requests) divides by how much delay a task can tolerate. Interactive clinical tools, voice systems, and industrial controls need millisecond response times and must run near Australian cities; long-running coding, research, and administrative agents run just as well over subsea fibre from abroad [31, 34]. Anthropic's proposed Dalby lease is itself reported to be for Claude inference rather than frontier training [8]. Whatever its commercial merits, a regional export training campus gives Australian hospitals, banks, and public agencies no guarantee that their AI services will keep running during an international disruption.

If the building does not give control, two things do. The first is law: the terms on which a provider may serve Australians (Sections 4 and 5.2). The second is the ability to leave. For an organisation that can switch to a second provider, or to an open-weights model it runs itself, a suspension like June's is an inconvenience. For one that cannot, it is a crisis. In practice, control over a supplier is the ability to walk away from it.

## 3. What Australia Gains from a Data Centre

If hosting does not buy control, data centres must be judged on their economics. On that footing Australia is a seller of land, power, and fast approvals, all three of which foreign developers want. Charlton compares the position to iron ore: Australia prospered by exporting a raw material because it produced it more cheaply than competitors and earned a margin above cost [31]. Whether hosting data centres will earn a comparable margin is, in his words, an "[i]mportant unanswered question" [31].

RBA staff analysis from November 2026 helps answer it. Comparing the data-centre surge with Australia's mid-2000s mining investment boom, the RBA expects gross data-centre investment to reach almost 2% of GDP a year through 2028, comparable to the early years of the mining boom [3]. Yet the macroeconomic mechanics differ sharply. The mining boom lifted global commodity prices and Australia's terms of trade, boosting national income before new mines even came online [3]. Data-centre spending produces no terms-of-trade windfall, is heavily import-intensive, and under current RBA assumptions is expected largely to substitute for imported cloud and AI services rather than generate resource-style export rents [3]. Meanwhile, Productivity Commission Chair Danielle Wood expects capacity to be built regardless, noting there is "pretty strong commercial incentive to build these things" [36]. The policy question is not how to lure buildings here, but how much of the proceeds stay.

The scale under discussion is substantial. AEMO's 225 projects in development total 67 GW, though operating NEM data centres consumed roughly 5 terawatt-hours (TWh) in FY2026 (about 3% of grid demand), averaged 27% utilisation of their grid connections, took five to ten years to reach full load, and saw 36% of the 2025 development pipeline cancelled [4]. AEMO's *Step Change* scenario projects NEM data-centre demand rising to 34 TWh (roughly 13% of grid electricity) by 2035–36, within Oxford Economics' wider range of 7.5% to 17.1% [3, 15]. Adding 10 to 15 GW of export training at 75% utilisation would demand 65.7 to 98.6 TWh a year on top, four to six times AEMO's FY2030 *Step Change* forecast (15.5 TWh) [4, 32, 33].

**How to count the benefit.** Headline investment is the wrong measure, and so is gross domestic product (GDP). GDP counts everything produced on Australian soil, including profits belonging to foreign owners. The right measure is gross national income (GNI): what Australian residents keep. For a single project, the calculation has three terms:

> **Net benefit to residents = income residents keep + spillovers − costs left with residents**

| Term | What counts | What does not count |
|---|---|---|
| **Income residents keep** | Wages paid to Australian workers; margins earned by Australian suppliers of construction, land, and energy; taxes and charges paid to Australian governments; profits to any Australian owners | Imported chips and servers, which enter as investment and leave as imports; profits to foreign owners |
| **Spillovers** | Lower network charges, if the load does not add to the peak; new clean generation the project underwrites; compute and skills passed on to local researchers and firms | The productivity gain from using AI, which arrives wherever the model is hosted |
| **Costs left with residents** | Grid upgrades and higher bills the project does not pay for; water drawn from stressed catchments; trades diverted from housing and the energy transition; tax relief and other concessions | Costs the project pays for itself |

*Table 2. How to count a data centre's benefit to Australian residents.*

Five empirical findings fill in these terms.

**Income kept: roughly 70% of spending buys imported equipment.** RBA staff estimate that IT fit-out accounts for around three-quarters of total data-centre cost and assume roughly 70% of investment is imported (within an external range of 50% to 80%), aligning closely with Epoch AI's model of a one-gigawatt AI campus in which 68% of capital spending (US$26 billion of US$38 billion) buys chips, servers, and networking hardware [3, 17]. Because imported hardware enters GDP as investment and subtracts straight back out as imports, RBA estimates show data centres directly added at most around 0.2 percentage points to annual GDP growth over the past year despite tenfold growth in spending [3]. Commonwealth Bank economists note the same gap: "[t]he business investment pulse is quite large, but that flow through to GDP is far smaller" [12]. The pattern holds in operation. Charlton estimates that of each dollar spent on AI services, energy takes 5 to 10 cents and infrastructure less than 10; chips take 20 to 30 cents, and most of the remainder flows to the model's developer [31]. As Independent MP Kate Chaney noted in her JSCAI comments, multinational laboratories can also be expected to use cross-border profit shifting to minimise Australian corporate tax on local training activity unless tax settings prevent it [10].

**Income kept: the local share is real, arrives during construction, and competes for scarce trades.** The domestic quarter to third of capital spending goes to civil works, buildings, electrical fit-out, cooling, and land [3, 17]. RBA liaison reports that data-centre projects act as "top bidders" for transferable trades (electricians, plumbers, HVAC technicians, and site supervisors), with SEEK demand for data-centre roles more than doubling since mid-2025, adding pressure to the same workforce needed for housing and grid decarbonisation [3, 12, 15]. Once operating, facilities are lean: an industry-commissioned report by Mandala Partners counts around 9,450 ongoing direct and supply-chain jobs in 2026 across a workforce of 15.2 million [25]. Foreign operators' profits count in GDP but leave GNI.

**Spillovers: the productivity gain does not depend on hosting.** The Productivity Commission estimates AI could lift labour productivity by 4.3% over the next decade, or roughly 0.4 percentage points a year, nearly doubling the past decade's pace [36]. Australian firms and agencies capture that gain by redesigning everyday tasks, whether the computation runs in Melbourne or Oregon.

**Spillovers: flow-on effects count once they are contracted.** Three are claimed. The first is cleaner power: long-term contracts can underwrite new wind, solar, and storage, and flexible off-peak loads can spread fixed network charges across more megawatt-hours [3, 33]. Yet RBA liaison warns that some developers prefer power purchase agreements with *already-advanced* renewable projects, competing for existing clean supply rather than adding new capacity [3]. Clean Energy Finance Corporation and Baringa modelling cited in the JSCAI report illustrates the stakes: 4.7 to 7.4 GW of data-centre load by 2035 without matched new renewables and storage could raise NEM grid emissions by 14% and New South Wales wholesale electricity prices by 26% [10]. The second claimed spillover is a local AI research ecosystem, and the third is follow-on investment [31]. The first has a verifiable mechanism; the second and third are hopes until written into binding contracts, since a lease obliges no tenant to locate research teams nearby.

**Costs left: local pinch points hide behind national averages, and builders may fail.** Water shows the local-versus-national trap starkly. PM&C's consultation paper reports Australian data centres consumed roughly 5.5 gigalitres of cooling water in 2025, just 0.04% of national industrial water use, yet Sydney Water estimates data centres could consume up to 20% of Sydney's drinking water by 2035 [15]. On the financial side, Hempton's parallel is the fibre-optic boom: capital-heavy assets with low operating costs and fast-ageing chips are prone to overbuilding and investor failure [34]. Policy should plan for that outcome. Chips depreciate in three to five years regardless. Substations, transmission lines, batteries, generation, and recycled-water plants last decades. If developers fund them and design them for the wider network, a tenant collapse leaves the public with useful infrastructure and no bill.

No published study yet computes all three terms of Table 2 for an Australian project. Governments should calculate and publish that figure, because approvals should turn on resident net benefit rather than headline investment. The count also yields a crisp baseline rule: approve, but do not subsidise. When a project covers its own costs, the third term falls to zero, and any domestic income and contracted spillovers are a net gain. On this, compute-for-access advocates agree: in Egan's version, "[t]he Australian government is not spending money on these" [32].

## 4. Why the Trade Fails

What remains is the strategic trade in its strongest form: **compute-for-access** [32].

In Egan's account, Australia offers foreign laboratories fast, predictable approvals, abundant renewable land, and aligned Five Eyes security settings for multi-gigawatt training clusters, and asks in return for frontier model access, public research compute, and close cooperation with the AISI [32]. Enforcement could involve financial penalties or making power supply conditional on compliance [32]. Egan is explicit that this is soft leverage: a US company remains "at the behest of the US government", so the goal is an "internal champion" advocating for Australia in Washington [32]. JSCAI Recommendation 7 echoes that logic, urging government to mandate early ASD and AISI model access as part of any arrangement facilitating onshore frontier training [23].

Two elements of this case are sound. Fast, predictable approvals are worth offering for their own sake, and commercial goodwill has value. The error is making safety oversight or model access depend on siting bargains. That trade fails for three reasons.

**First, Australia already holds a stronger lever, and Parliament just used it.** On 25 November 2026, Parliament enacted the *Digital Duty of Care*, binding global providers of online services and AI chatbots serving Australians to statutory safety duties, private civil remedies, and penalties up to 5% of global turnover or $109.2 million, regardless of where their servers sit [14, 35]. Two weeks earlier, Canberra announced the *Australian AI Standards* regulator to impose six mandatory obligations on every frontier provider operating in Australia, deliberately timed "before a range of major international talks that will cover AI development and investment" [1]. Statutory duties at the market door reach a model trained anywhere on earth the moment it serves Australian users. Tying early safety evaluation or research access to data-centre siting deals (as JSCAI Recommendation 7 risks doing [23]) converts a general statutory obligation into a negotiated concession and hands regulated firms leverage over their regulator.

**Second, physical hosting provides weak leverage, as advocates and sceptics alike acknowledge.** Hard bargaining is off the table. Egan notes that if the Netherlands weaponised its semiconductor-equipment chokepoint against the United States, a trade war would follow that Washington would likely win, and rejects hard bargaining for Australia on the same ground [32]. Cutting a data centre's power is legally possible because the landlord controls the premises, yet a dark hall restores no model access and triggers the exact escalation Egan warns against.

Soft leverage depends heavily on market conditions. Egan's benchmark is hosting half of a leading laboratory's training compute [32]; Wood calls the leverage case for government-backed data centres "a fairly long bow" [36]. If compute is overbuilt globally, or if open-weights models remain roughly four months behind closed leaders as Epoch AI measured in May 2026 [16] (or three to nine months as witnesses told the JSCAI [10]), laboratories hold ample substitutes and owe hosts little. Conversely, if a geopolitical crisis makes frontier compute genuinely scarce, the home government holds statutory authority over parent companies, replacement chips, and software updates [6, 9]. Allied hosting can earn a voice in diplomatic consultations, as Carnegie's *Compute Coalition* argues [30], and that voice is worth having. It is not a legal right.

**Third, the trade spends permanent rights for revocable promises, and regulatory dilution is already visible.** Egan identifies copyright as "the key barrier": laboratories resist paying for Australian licences while litigating fair use in US courts, so unlocking training requires changing Australian copyright law [32]. Copyright drew the sharpest disagreement in PM&C's consultation (raised in 64% of submissions) [15]. Both the Attorney-General's Department [11] and the JSCAI [23] rejected weakening creator rights, with Communications Minister Anika Wells rejecting a "zero-sum game where building Australian sovereignty in AI must come at the expense of creatives" [35] and Charlton affirming that Australian creative work must not be "given away for free" [31]. US courts themselves have already distinguished lawful training copies from retained pirated libraries (*Bartz v Anthropic* [7]).

Interstate slippage on physical standards has already begun. Following Queensland's pushback against federal renewables-only rules to power its Dalby hub with coal and gas [8], PM&C's consultation paper proposed allowing facilities buying from state-owned utilities to seek an Australian Energy Regulator modification to their renewable obligation [15], and the JSCAI failed to reach multipartisan agreement on mandatory additional renewables [10]. Meanwhile, local farmers near Dalby warned that gas-fired power and coal seam gas extraction could threaten regional aquifers [8]. Weakening copyright, compressing environmental and Indigenous land-consent processes [27], carving out fossil-fuel exceptions, or entering a state subsidy race would each surrender durable protections for non-binding pledges. Virginia's legislative auditor offers a blunt fiscal baseline: US$4.06 billion in data-centre tax exemptions returned just 22 cents of state revenue per dollar forgone [22].

Concession-based approvals also serve developers poorly. A deal won by political favour lasts only as long as the mood that granted it; Wood warns that if data centres push up power or water bills, "you're going to see that social licence degrade pretty quickly" [36]. Approvals won under transparent, published rules are far harder to reopen.

## 5. Recommendations

The early-2027 *Australian AI Standards* legislation should not merge buildings and models under one bargain. It should be split cleanly into **two statutory schedules** (or separate Acts), governed by three rules. For data centres: **pay your way, in the place where you land.** For AI providers: **the same narrow duties, wherever your computers sit.** For Australian buyers of AI: **stay able to leave.**

### 5.1 Facility schedule: rules for data centres

Table 3 translates the first rule into nine approval tests, anchored to the AEMC-aligned capacity tiers consulted on by PM&C (exempting small sites below 30 MW, applying baseline tests from 30 to 100 MW, and full obligations above 100 MW or 150 MW across a single operator's portfolio so developers cannot fragment campuses to evade coverage [15]). A project meeting every test should be approved; no test may be traded against another.

| Test | What the project must show |
|---|---|
| **Purpose & threshold** | Workload mix separating domestic needs (low latency, data residency) from export training; cumulative portfolio capacity counted against the 30 MW / 100 MW / 150 MW tiers [15] |
| **Grid connection** | Full upfront funding of connection and network augmentation, so costs do not fall on households if forecast loads disappoint [15, 21] |
| **Peak & flexibility** | Storage or demand flexibility sufficient to avoid raising the network peak; flexible training loads sited in zones with surplus wind and solar [33] |
| **Additional clean supply** | Renewable Electricity Guarantee of Origin (REGO) certificates from *new, additional* renewable generation and firming, matched across broad time-of-day blocks, with no state-owned fossil carve-out [3, 15, 33] |
| **Water** | Non-potable or closed-loop hierarchy, metering both on-site evaporative loss and upstream power-station water use within seasonal local catchment limits [15, 24] |
| **Consent and community** | Free, Prior and Informed Consent (FPIC) on Indigenous land [27], and a binding benefit agreement with the host community |
| **Legacy** | Grid, storage, and water assets sized to serve the wider network and usable by a later tenant; a remediation bond; conditions that bind successor owners |
| **Metering** | Public, standardised facility-level reporting of power drawn, emissions (under NGER reforms [15]), water consumed, and any contracted research compute |
| **Public cost** | A published estimate of net benefit to residents (Table 2), no tax relief, public land, or grid queue priority, and anti-profit-shifting tax integrity [10, 22] |

*Table 3. "Pay your way, in the place where you land": tests for the facility schedule of the 2027 Australian AI Standards.*

**1. Approve quickly any project that passes.** Developers value speed and certainty more than concessions, a rare point of agreement across the debate. Egan's first priority is that Australia "demonstrate that we can build data centres quickly and we can do it well, with certainty" [32]; Wood wants approval processes streamlined without removing protections [36]. Commonwealth and state governments should codify Table 3 as the national floor and commit to a fixed decision clock for any project that meets it. National Cabinet should bar states from bidding against each other with payroll-tax relief, public land, grid queue priority, or coal-and-gas exemptions [8, 22, 26]. States should compete on how fast they decide, not on what they give away.

**2. Fix the terms on the day of approval, for both sides.** A bargain is most fragile after capital is sunk. Once a campus operates and a town depends on it, an operator or successor owner can lobby for tax relief or looser water limits; equally, a later government can tighten rules mid-life. Both risks share one remedy: approval conditions should attach to the asset, bind successor owners, and remain closed to unilateral renegotiation for a stated term. Developers gain protection from sovereign risk; communities gain enforceable promises.

**3. Let projects pay to comply locally, with genuine additionality.** Developers should be free to meet Table 3 by contract rather than self-build: procuring firmed clean power, funding battery storage, or paying for recycled water. Remedies must land where the cost falls. For carbon, a tonne avoided anywhere counts; electricity and water are local. A noon solar certificate from another state does not supply a Sydney substation at 6 pm, and a water offset in another basin does not refill a stressed catchment. The REGO glide path consulted on by PM&C [15] must close the additionality gap flagged by RBA liaison [3]: contracting with an already-advanced wind farm shifts existing clean power onto the data centre and pushes fossil generation onto households. Certificates should count only when they underwrite *new* supply delivered in the same region and broad time-of-day block.

**4. Make host communities a party to the sale.** Current debate treats communities as bystanders to be consulted after site deals close. Because it is their land, catchment, and local grid being sold, each project should negotiate a binding benefit agreement with its host community, and with Traditional Owners where their land is involved, covering siting, water sources, local hiring, and shared returns. Where flexible loads lower local network tariffs [33], residents should see the saving on their bills. Early consent secured this way is also the developer's strongest insurance against political reversal [36].

**5. Keep what outlasts the boom.** Approvals should assume some developers will fail [34]. Connection lines, substations, storage, generation, and water recycling funded by a project should serve the wider network and stay operating if the facility closes. Sites and connections should remain transferable to a new operator so no region depends on a single tenant, backed by a funded remediation bond. Implemented well, the Prime Minister's pledge that large facilities return at least as much energy as they draw [2] leaves Australia with a stronger grid whatever becomes of the tenants.

### 5.2 Service schedule: rules for AI providers and buyers

**6. Make frontier safety duties a narrow, interoperable condition of market entry (Layer 5).** The service schedule of the *Australian AI Standards* Bill should enact the six obligations announced on 10 November 2026 (security controls, serious-risk management, independent AISI evaluation, rapid incident notification, published safety frameworks, and updates to evolving standards) for every frontier provider serving Australians, onshore or offshore [1]. Notification should fall due within 72 hours, matching European breach norms; the 2026 portal reporting lag ran to months [19, 28]. Safety, evaluation, and copyright rules must never be offered as bargaining chips in data-centre deals.

The frontier regulator's remit must also stay **narrow, technically grounded, and cleanly delineated from the *Digital Duty of Care*.** Wood cautions that a sprawling AI Act would duplicate existing law [36], and the consumer-facing *Digital Duty of Care* already gives the eSafety Commissioner sweeping powers over AI chatbot harms [14]. Duplicating content-harm rules inside the AI Standards would create overlapping regulators without improving frontier security. Following JSCAI Recommendation 9 [23], frontier testing, security standards, and incident reporting should align directly with UK and US AISI assurance frameworks. Statute sets the floor; voluntary research partnerships with laboratories that choose to build in Australia (such as researcher exchanges or early testing previews [32]) can sit above it without replacing it.

**7. Stay able to leave, and fund public compute directly (Layers 4 to 6).** Within government, the Digital Transformation Agency (DTA) and Australian Signals Directorate (ASD) should mandate audited domestic routing and regularly tested vendor switching, avoiding "global standard" cloud tiers that process Australian requests offshore. Agencies should maintain vetted open-weights models on IRAP-certified domestic cloud infrastructure as an operational fallback, echoing Charlton's twin routes to resilience: model diversity across critical systems and locally run open-weights capability [31].

Public research compute serves the same goal and should follow JSCAI Recommendation 29 rather than relying on voluntary Expectation 5 pledges or ad hoc siting-deal compute reservations (Recommendation 28) [13, 23]. Canberra should fund pooled public compute for universities and small firms directly through mechanisms such as the National Collaborative Research Infrastructure Strategy (NCRIS), alongside international precedents like Canada's Sovereign AI Compute Strategy and Europe's EuroHPC AI Factories [18, 23, 29]. Where a commercial developer does receive expedited grid coordination, any compute-access promise must become a contracted, audited GPU-hour allocation with financial remedies for non-delivery.

### 5.3 Who gains

- **Developers:** published national tests, a fixed decision clock, and asset-attached approvals that survive a change of government.
- **Host communities:** an upfront say, a contracted share of gains, and protection against higher power bills and stressed catchments.
- **Researchers and small firms:** public compute that is directly funded or contractually audited, rather than left to voluntary expectations.
- **AI providers:** one narrow, internationally interoperable frontier standard, cleanly separated from eSafety's consumer regime and independent of where they host.
- **Government:** statutory authority over frontier models that rests on Parliament's jurisdiction over the Australian market, not on investor goodwill.

## 6. Objections and Limitations

*“Strict facility tests will drive investment to Southeast Asia or the United States.”* Capacity serving Australians will stay, because workloads needing low latency or Australian data residency must sit near users. Singapore's oversubscribed allocations under strict efficiency limits show that firm, predictable rules do not deter demand [20]. Some export training campuses may choose other countries. If a project is viable in Australia only when households absorb its grid costs, communities waive water limits, or states grant coal-and-gas exemptions, Australia loses nothing by declining the sale.

*“Australia is too small a market for its rules to bind; the Digital Duty of Care backlash proves market-entry laws provoke US pushback and political repeal.”* This is the sharpest challenge to the market-entry model, combining Egan's "no Brussels effect" argument [32] with live evidence from November 2026. The *Digital Duty of Care* passed without bipartisan support, drawing repeal threats from the Nationals and One Nation, and prompted US Ambassador David Brat to warn that "vaguely defined harms backed by penalties up to 5 per cent of a global revenue will push platforms to censor lawful speech" [35]. That episode is not an argument for trading concrete for favours; it is a design warning about *how* to write market-entry law. Broad, subjective speech-and-harm statutes backed by 5% global-turnover fines invite diplomatic retaliation and partisan repeal. Narrow, technical frontier duties focused on cybersecurity, independent AISI evaluation, and 72-hour breach reporting, aligned with UK and US safety institutes (JSCAI Recommendation 9 [23]), cost compliant laboratories little beside the value of a wealthy market, are far harder to frame as censorship, and proved effective even before statute: after the 2026 portal incident, OpenAI made public commitments to Australia [28].

*“Modern data centres use very little water, so water rules solve a non-existent problem.”* Nationally, cooling took just 0.04% of industrial water in 2025, and closed-loop designs use almost none [15, 33]. Yet water stress is strictly local: Sydney Water projects data centres could take up to 20% of Sydney's drinking water by 2035, and cooling demands vary dramatically with climate, cooling design, and upstream power-station water use [15, 24]. Mandatory metering and catchment caps cost closed-loop designs virtually nothing while binding heavy draws in dry basins.

*“Without gigawatt training clusters onshore, Australia will be rationed out of frontier AI in a crisis.”* The risk is real, but onshore hardware did not prevent the June 2026 suspension [5, 6], nor would Anthropic's Dalby lease override a future US BIS directive [8, 9]. Practical continuity rests on supplier diversity and open-weights fallbacks (Recommendation 7). Where allied compute hosting genuinely strengthens defence or intelligence continuity under Five Eyes or AUKUS, Canberra should negotiate binding intergovernmental terms and fund dedicated capacity from the defence budget rather than commercial siting concessions.

*“The wholesale electricity market already rewards storage, so time-matching rules duplicate it.”* This is Nelson's view, and on pure energy arbitrage it carries weight [33]. Table 3 therefore adopts broad time-of-day blocks rather than rigid hourly matching [33], while focusing compliance on *new* renewable additionality so projects do not cannibalise existing PPAs [3]. Moreover, wholesale prices do not insulate households from unrecovered transmission and substation upgrades when forecast loads disappoint [21], so upfront connection funding remains essential.

### Limitations

Project-level Australian power contracts, cooling designs, and foreign-ownership shares remain largely commercial-in-confidence. The March 2026 *Expectations* have not undergone a public compliance audit [13], the full text of the early-2027 *Australian AI Standards* Bill remained unreleased at the time of writing [1, 15], and the *Digital Duty of Care* enters a 12-month transition period before its real-world compliance effects can be observed [14]. No published estimate yet applies Table 2's net-GNI accounting to an Australian project. Standardised public metering of facility power draw, emissions, water consumption, and contracted research compute would make every link in this argument empirically testable.

## 7. Conclusion

The "sovereign AI" proposal confuses a building with authority over what runs inside it, and asks Australia to trade its grid, water, land, and copyright law for leverage a lease cannot confer.

Australia does not need to make that trade. Build the data centres that cover their local costs, share gains with host communities, and leave public-serving energy and water infrastructure behind. Govern the models separately, through narrow, internationally aligned duties on every frontier provider serving Australians and the practical ability to switch suppliers. Any laboratory that wants Australian customers is already within Parliament's reach [1, 14]. Concrete is not control.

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
