# CS 5083: Part 1 AI Analysis — Auditing Hyperscale Environmental Claims

**Author**: Arika Khor  
**Course**: CS 5083: Ethical & Responsible AI (Graduate Section)  
K - AI Free document

---

## Introduction: The National AI Land Rush Meets Local Oklahoma Infrastructure

Currently, AI infrastructure's largest issue right now is the resource constraints from large server clusters. Across the US, facilities in places such as Northern Virginia's PJM grid and Arizona are pulling double-digit percentages of regional power and water. In Memphis, xAI bypassed local permits to set up their own gas turbines just to get enough megawatts (what a surprise). Locally, along Oklahoma's Route 66 in Canadian County plays the same issue. Large AI companies are rushing to create centers in cheap land but require more than what the local municipality can supply, requiring them to invest but only for their use.

Beltline Energy proposed a 1 GW campus across 480 acres using 15 server buildings on the border between Oklahoma City and Yukon. But Canadian County, being mostly in the countryside is an agricultural area dealing with severe drought. Yukon gets its tap water from 15 leased wells which are set to expire in 2035. This accounts for only the current population and its primary farm usage, not a large data center. 

For people living next door, the impact is immediate. Pencia Truhan runs a five-acre rescue animal homestead less than half a mile from the site, and she gets conflicting answers from developers:
> *"They don't have to tell us what they're going to do about water, how much they’ll use... I’ve talked to the guys from Beltline a few times at these meetings, and I’ve gotten different answers. They don’t even know what they’re doing or what their plan is."*

Yukon City Councilman Jordan Westfall, shows city studies projecting a population increase over the next 25 years:
> *"In the same way that data centers are necessary, I would also point to [oil] refineries... They would never build a refinery in Yukon, Oklahoma."*

A fairly standard playbook panned out that's seen in other states. Beltline pushed for NDAs with local officials, pushback escalated quickly with worries of lobbying from companies. Outrage in Yukon led to the vice-mayor resigning and a recall petition against the mayor. In Luther, an overflow crowd forced the town board to reject an NDA and pass an emergency moratorium on data centers. When Beltline held a local informational session in Yukon, company representatives locked KFOR news cameras out at the door and cut the meeting short when questioned about water to save face.

### Playing the Devil's Advocate
There's a few reasons (without trying to setup a strawman argument) a data center *could* be beneficial to communities unlike dollar generals which don't put any money back into local communities:
1. **Capital Injection & Tax Diversification**: Beltline commissioned studies projected a $15 billion private investment would generate $543.12 million in local tax revenue over 25 years which would be obvious of the benefits. 
2. **Monetizing Wastewater Effluent**: Beltline isn't simply taking water for free. They negotiated to buy up to 2.5 million gallons per day of treated wastewater from Yukon's treatment plant. However, it doesn't address what happens to the waste stream.
3. **Privately Funded Utility Upgrades**: A 1 GW load requires a massive substation and pipeline builds. This would be funded by private capital, upgrading regional infrastructure but doesn't exactly say who can use it and how. They could end up owning all the power in the area.
4. **National Strategic Compute**: Compute clusters have to be built somewhere. Proponents argue Oklahoma's wind, gas, and open space make it better suited to host national AI compute than congested coastal metros. The renewable energy from windmills and cheap land do provide a strong argument.

This paper's goal is to audit whether those promotional promises actually hold up.

---

## 1. Auditing the Claims: The Financial and Infrastructure Reality

Instead of treating the developer's numbers as guaranteed economic growth, auditing the mechanics behind each figure reveals major discrepancies between what is advertised and what is actually delivered.

### The 1 GW Energy Footprint & Ratepayer Exposure
A 1 GW continuous load exceeds the average electrical demand of the entire City of Oklahoma City and more than doubles Google's Pryor facility. While developers highlight that private capital finances initial high-voltage substation builds, integrating a gigawatt load onto the Southwest Power Pool (SPP) grid requires long-term regional transmission expansions. In utility rate structures, grid reinforcement costs routinely get rolled into the broader rate base. This means local residential ratepayers end up subsidizing the grid stability and transmission line upgrades required to run industrial server halls.

### The 2.5 MGD Water Agreement Stall
Beltline highlighted their negotiation to purchase up to 2.5 MGD of treated municipal effluent as an environmental solution. However, Beltline repeatedly requested formal extensions from the City of Yukon to avoid submitting a finalized water agreement. By delaying this binding contract, the developer kept their actual cooling design uncommitted in public filings, preventing engineers and the public from seeing whether the site will use evaporative towers, hybrid chillers, or direct municipal tap water during peak summer operations.

### The Job Myth, Tax Abatements, and the AI Profitability Gap
The headline claims of a $15 billion investment and 450 permanent jobs misrepresent how automated compute works. Once construction crews leave, a completed hyperscale campus typically employs only 30 to 50 on-site personnel, mostly low-wage security guards, groundskeepers, and hardware swap technicians. 

In addition, Oklahoma statutes grant sweeping sales tax exemptions on data center computer servers, replacement parts, and high-voltage power. Because server hardware depreciates rapidly and qualifies for these abatements, the actual recurring tax revenue flowing to Yukon’s municipal budget will be a small fraction of the projected $543 million.

There is also a broader financial disconnect in how this capital spend is treated. Promotional studies treat a $15 billion price tag as proof of guaranteed economic vitality, but industry trackers like [isaiprofitable.com](https://isaiprofitable.com/) document the widening gap between hyperscaler AI CapEx and actual generated revenue. Aggregating SEC filings and earnings reports, the tracker monitors how hundreds of billions in infrastructure spending are burning cash with negative net margins. The only players making guaranteed profits right now are the hardware vendors selling the chips (the "shovel sellers"). Tying Yukon's municipal water buffer and grid capacity to speculative compute clusters means local residents absorb real physical resource liabilities for an infrastructure boom that has yet to prove its own financial viability.

---

## 2. Internal Consistency & Graduate External Benchmarking

Data centers are fairly interesting to me. A lot goes into them and they've been around for a while, it's only as of recent that a large need for compute power (our lab also needs!) has taken over.

### Thermodynamic Incoherence: PUE vs. WUE
Heat from high-density server racks has to go somewhere. In systems engineering, operators face a hard physical trade-off between Power Usage Effectiveness (PUE) and Water Usage Effectiveness (WUE):
1. **Evaporative Cooling (Open-Loop)**: Sprays water over heat exchangers, using evaporation to reach strong energy efficiency (PUE ~1.10). However, millions of gallons of water evaporate into the air and are permanently lost from the local watershed.
2. **Dry Air-Cooling (Closed-Loop Chillers)**: Uses radiator fans and closed refrigerant loops. While consuming near-zero water, air cooling loses efficiency during Oklahoma summers where ambient temperatures exceed 100°F, forcing mechanical chillers to pull massive extra electricity from the grid.

Promotional disclosures frequently blur these systems, promising top-tier energy efficiency alongside minimal water consumption. In an Oklahoma summer, physics prevents having both.

### Garver Effluent Memo
Cole Niblett audited Yukon's Wastewater Treatment Plant operating records from 2020 to 2025. He found the entire plant's maximum capacity is approximately 2.5 MGD of treated effluent. Of course, 2.5 MGD would be a lot of utility money, but it's essentially committing 100% of the city's reclaimed buffer to a single corporate customer. As Garver said in a clear warning:
> *"For a conceptual maximum demand of 2.5 MGD, supplemental water for cooling demands may be required during prolonged peak demand periods and/or drought conditions when cooling demand is highest and WWTP effluent is potentially the lowest."*

### Graduate External Benchmark: Google Fleet Metrics
To check if 2.5 MGD is plausible for a 1 GW load, we can benchmark against page 109 of the *Google 2025 Environmental Report*. Google reports a global fleet average PUE of 1.10 and a target WUE of 1.1 liters per kilowatt-hour (1.1 L/kWh) of IT energy.

Applying this baseline to Beltline's load:
* **Hourly Electrical Draw**: $1\text{ GW} = 1{,}000{,}000\text{ kW} \times 1\text{ h} = 1{,}000{,}000\text{ kWh}$
* **Hourly Water Consumption**: $1{,}000{,}000\text{ kWh} \times 1.1\text{ L/kWh} = 1{,}100{,}000\text{ Liters} \approx 290{,}590\text{ gallons}$
* **Daily Water Consumption**: $290{,}590\text{ gal/hr} \times 24\text{ hr} \approx 6{,}974{,}160\text{ gallons/day} \approx \mathbf{7.0\text{ MGD}}$

At standard industry efficiency baselines, an evaporative 1 GW facility requires **~7.0 MGD** of cooling water. Beltline's 2.5 MGD request covers barely 35% of that load. This disparity means the company must either curtail operations during peak summer heat, run power-hungry dry chillers that spike grid strain, or quietly draw millions of gallons of supplemental municipal drinking water.

This demand also directly conflicts with state water planning. In its *2025 Oklahoma Comprehensive Water Plan (OCWP) Water Demand Forecast*, the Oklahoma Water Resources Board (OWRB) projects widening water deficits across the Canadian River Basin through 2075. Yet, the state's 140-page water forecast does not account for data centers at all.

---

## 3. Structural Omissions & Unmodeled Risks

Impact disclosures are defined as much by what they omit as what they state. The Beltline filings omit four main structural and operational risks:

1. **Unmodeled Drought Shortfalls & Drinking Water Diversion**: The filings model average operating conditions while omitting multi-week summer heatwaves and multi-year droughts. During severe heatwaves, server cooling needs peak at the exact moment municipal water conservation stages restrict residential use. Since lower residential use reduces wastewater flowing into Yukon's WWTP, effluent drops below 2.5 MGD precisely when server cooling needs peak. Beltline's filings omit any plan for operational curtailment, implying the city will bridge the deficit with potable drinking water while residents face lawn-watering bans.
2. **Aquifer Drawdown & Domestic Well Interference**: Yukon draws drinking water from the previously mentioned 15 leased wells in the Garber-Wellington Aquifer. Tapping municipal well fields for supplemental data center cooling creates a local cone of depression. If domestic wells run dry or spring-fed ponds drain, private residents like Pencia Truhan bear the replacement costs with zero developer liability.
3. **Cooling Tower Blowdown & Infrastructure Degradation**: As cooling towers evaporate water, dissolved solids and treatment biocides concentrate in the remaining fluid, producing high-salinity brine known as cooling tower blowdown. Discharging concentrated mineral blowdown into municipal sewers accelerates pipe corrosion and threatens local aquatic ecosystems, as documented in the *UC Law Environmental Journal*. Beltline's filings provide no mitigation plan or financial compensation for treatment plant wear.
4. **The Secondary Utility Regulatory Loophole**: Siting proceeds without state environmental review due to a statutory blind spot. While SB 259 (signed May 2026) restricts groundwater permits to data centers using recycling cooling systems, it only applies to facilities that drill private wells. In Oklahoma, data centers avoid water permits entirely by purchasing water as customers of municipal utilities. Baxtel lists 55 operational data centers in Oklahoma. OWRB's Director Julie Cunningham confirmed that none of their facilities holds an OWRB water permit. By purchasing treated effluent through the Yukon Municipal Authority, Beltline bypasses state groundwater reviews, Environmental Impact Statements (EIS), and public hearings.

---

## References

1. **Investigate Midwest**: *A loophole leaves Oklahoma data center water consumption largely untracked* (Juan Vassallo, July 14, 2026).
2. **City of Yukon / Garver Engineering**: *Memorandum: Yukon Water Supply Plan — Wastewater Treatment Plant Effluent Flow Data Review* (Cole Niblett, PE, April 15, 2026).
3. **Google LLC**: *Google 2025 Environmental Report*, page 109: Fleet PUE and Water Usage Effectiveness Metrics (2025).
4. **Oklahoma Water Resources Board (OWRB)**: *Oklahoma Comprehensive Water Plan (OCWP) 2025 Water Demand Forecast* (October 2025).
5. **City of Yukon**: *Yukon Water Supply Plan* (April 2026).
6. **KFOR-TV News**: *Yukon data center meeting cut short after few answers; media denied entry* (April 2026).
7. **UC Law Environmental Journal (Hastings)**: *Data Centers and Water Scarcity in Arid Regions* (June 2026).
8. **Is AI Profitable Yet?**: *Live AI CapEx and Industry Revenue Tracker* (https://isaiprofitable.com/).
