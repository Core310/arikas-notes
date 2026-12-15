# Graduate Policy Memo

Arika Khor (arikak@ou.edu)
CS 5083 Ethical and Responsible AI
Collective Computing Party (Robinhood of RAM)
Bill: Redistribution of Computing Power for Misbehaving Corporations Act

## Overview
Most corporate regulations rely on cash fines, and large tech companies usually just absorb those fines as a normal operating cost without fixing anything. Our party bill, the Redistribution of Computing Power for Misbehaving Corporations Act, goes after the resource AI companies actually care about: leased computing power. Instead of relying on polite warnings or small fees, the Collective Computing Authority leases out GPUs, RAM, CPUs, cloud storage, and virtual machines for fixed multi year terms and reduces a company's share when it breaks compliance rules or causes human harm. Reclaimed capacity goes into a Public Compute Pool for public universities, researchers, nonprofits, and small businesses, giving priority to communities hurt by the violation.

## Real World Precedents
During workshop review, other parties pushed back by saying cutting a company's compute is basically seizing private property and will trigger endless lawsuits over lost profits. We answered that by basing our leasing setup on the Communications Act, which our recitals mention directly. The federal government has licensed public radio spectrum to telecom companies for fixed terms without giving away ownership, and regulators can revoke or deny renewal when a company commits willful or repeated violations. Telecom still grew into a huge private industry because the rules and hearings are clear. Our bill follows that same model by stating that a lease grants use rather than ownership, and backs it up with written notice, time to respond and request a hearing, written findings, and a court appeal path, plus a fast emergency hold if there is ongoing physical harm.

For the practical side of managing compute, what I looked at during drafting was Singapore's national compute allocation setup along with US rules on remote cloud access to AI chips. The US remote access rules show that regulators can legally monitor and limit who rents cloud chip capacity based on compliance instead of treating data centers as untouchable. Singapore's program through its national media and supercomputing agencies shows a public body can run a shared GPU pool and distribute compute to universities, researchers, and smaller groups. Our team used the spectrum lease idea for our leasing rules rather than copying chip export rules directly, while Singapore's shared pool setup fed straight into our Public Compute Pool.

## Comparing Other Laws
Looking at the EU AI Act, Colorado's state AI bill, NIST's risk framework, and the Students First AI Act shows why putting hardware on the line matters.

The EU AI Act is the strongest real law right now because it treats AI like product safety instead of optional ethics. It bans extreme abuses like social scoring under large turnover based fines, and forces high risk systems in hiring or credit to keep logs, test for bias, and include human kill switches. Even with big penalties, cash fines still let dominant companies pay and move on or stall product rollouts in Europe. Our bill keeps scaled penalties without stopping at cash. A minor first mistake with no human harm only gets a written warning and a fix plan, while willful or discriminatory harm cuts a moderate share of leased compute, and physical harm or repeat willful offenses trigger heavy cuts or losing lease renewal.

Colorado's AI legislation shows what happens when a law leans mostly on paperwork. The original bill tried to set a duty of care against algorithmic discrimination along with yearly impact reports and attorney general notices. Industry lobbying and the governor's working group pushed revisions that gutted the duty of care, dropped impact reports, added a long cure window, and delayed enforcement. Watching that rollback showed how easily compliance checklists get watered down. Our bill keeps a broad human harm definition covering physical injury, financial loss, privacy breaches, and discriminatory denial across housing, credit, employment, education, healthcare, insurance, and government services, backed by real compute cuts rather than paperwork alone.

The NIST AI Risk Management Framework covers the technical side our bill needs without spelling out every detail in statute. Its core practices lay out practical ways to govern, map, measure, and track model risks and run audits. The catch with NIST is that it is completely voluntary, so companies can ignore it with zero consequences. Pairing NIST style standards with our bill gives the Authority a concrete baseline when checking compliance records and verifying fixes during the restoration audits we added after opposition feedback.

The Students First AI Act we reviewed earlier also gave a good contrast on what not to do. That bill handed schools an unfunded mandate and expected teachers to police students using statistical AI detectors that misfire constantly. Rather than pushing broken monitoring software onto underfunded schools, our bill targets compute infrastructure directly and routes reclaimed capacity back to public schools, universities, and small groups.

## Testimony and Readings
Recent Senate Banking Committee testimony backed up both why this bill is needed and what opponents will attack. Sarah Myers West pointed out that major tech firms are spending massive amounts on debt fueled data centers while pushing local power and grid upgrade costs onto regular utility bills. When local households are already subsidizing the grid behind those clusters, treating data center compute as untouchable private property misses who actually carries the cost.

Will Rinehart made the opposite case in the same hearing, comparing AI to farm tractors or electric motors that take decades to pay off and warning that heavy rules hurt smaller companies. We tried to account for that in our final draft while still keeping the penalties meaningful. First time technical mistakes with no harm only draw a warning, single penalties for lesser violations are capped, and our restoration audit tiers let smaller companies work directly with an Authority team instead of paying for a heavy outside audit when they do not need one.

Course readings like Weapons of Math Destruction, Automating Inequality, and Data Feminism all touch on the same broad pattern where big automated systems scale up mistakes, push cleanup onto people with less power, and hide who controls the infrastructure, which is roughly what our bill pushes against by tying corporate families together and reporting reclamations publicly.

## What Still Needs Work
Our post opposition changes tightened parts of the bill by adding clearer timelines and tiered restoration audits, yet a lot of our bill is still pretty vague and would be hard to pass in practice.

The biggest issue is that the bill assumes a huge amount of public infrastructure and oversight capacity is already sitting in place. Setting up a brand new Computing Authority that can meter leased cloud hardware across data centers, run complex audits, and manage a shared Public Compute Pool takes serious funding, technical tooling, and staff that the bill never really explains how to build or pay for.

On top of that, core definitions, safety standards, and audit cost splits are left fairly open ended for the agency to figure out later, which invites pushback from companies and courts over vague authority. The bill also assumes state borders can hold cloud workloads in place, when big providers run clusters across regions and could easily shift work elsewhere unless backed up by national rules, and making smaller recipients cover operating costs could price out the community groups the pool is supposed to help.

## References
```bibtex
@legislation{commact1934,
  title = {Communications Act of 1934},
  note  = {47 U.S.C. 301 et seq., public radio spectrum licensing and revocation},
  year  = {1934}
}

@legislation{euaiact2024,
  author = {{European Parliament and Council}},
  title  = {Regulation (EU) 2024/1689 (Artificial Intelligence Act)},
  year   = {2024}
}

@legislation{coloradosb205,
  author = {{Colorado General Assembly}},
  title  = {Senate Bill 24-205 (Colorado AI Act) and SB 189 Revisions},
  year   = {2024}
}

@techreport{nist2023airmf,
  author      = {{National Institute of Standards and Technology}},
  title       = {Artificial Intelligence Risk Management Framework (AI RMF 1.0)},
  institution = {U.S. Department of Commerce},
  year        = {2023}
}

@misc{bis2026remote,
  author = {{U.S. Bureau of Industry and Security}},
  title  = {Remote Cloud Access Rules for Advanced AI Chips},
  year   = {2026}
}

@misc{singaporeimda,
  author = {{Singapore IMDA and National Supercomputing Centre}},
  title  = {National AI Strategy Compute Allocation Framework},
  year   = {2024}
}

@misc{studentsfirst2026,
  title = {Students First AI Act (CS 4083 / CS 5083 Reference Bill)},
  year  = {2026}
}

@misc{west2026testimony,
  author = {West, Sarah Myers},
  title  = {Written Testimony before the U.S. Senate Banking Committee},
  note   = {AI Now Institute},
  year   = {2026}
}

@misc{rinehart2026testimony,
  author = {Rinehart, Will},
  title  = {Written Testimony before the U.S. Senate Banking Committee},
  note   = {American Enterprise Institute},
  year   = {2026}
}

@book{oneil2016weapons,
  author    = {O'Neil, Cathy},
  title     = {Weapons of Math Destruction},
  publisher = {Crown},
  year      = {2016}
}

@book{eubanks2018automating,
  author    = {Eubanks, Virginia},
  title     = {Automating Inequality},
  publisher = {St. Martin's Press},
  year      = {2018}
}

@book{dignazio2020data,
  author    = {D'Ignazio, Catherine and Klein, Lauren F.},
  title     = {Data Feminism},
  publisher = {MIT Press},
  year      = {2020}
}
```
