Arika Khor (arikak@ou.edu), Jinay Patel, Harry Uwakwe, Taylor Wise, Marilou Bento
CS 5083 Ethical and Responsible AI
Collective Computing Party (Robinhood of RAM)
Response to Opposition: Public Compute Act

## Overview
Our opposition group (Tuan Nguyen, Sujal Shrestha, Thomas Petersen, Leou Kebebew, and Jackson McKay) raised eleven questions about our bill during the workshop. Most of their concerns fall into three main buckets: market legitimacy, definition vagueness, and practical data center logistics. Here is how our party is handling them.

## 1. Market Legitimacy and Company Powers
The opposition questioned whether restricting compute leasing defeats capitalism and asked what stops companies from suing over lost profits. Our bill does not nationalize tech firms or ban private computing. We treat high-performance compute as a dual-use utility, similar to telecommunications bandwidth or electrical grid access. Companies keep full private rights to lease, run models, and make profits. Hardware forfeiture only applies to severe, repeat violators who ignore compliance orders. Regulators routinely revoke commercial operating permits or factory emissions allowances when laws are broken without being liable for lost corporate revenue, and our bill uses that exact legal standard.

## 2. Defining Human Harm and Fault
The opposition correctly pointed out that human harm was too vague and asked how fault is split between a user and a model. We accept an amendment adding an explicit definition of Consequential Human Harm imported from the Colorado AI Act, specifically covering credit, education, employment, healthcare, housing, and unauthorized mass surveillance. For fault attribution, we added a strict liability rule for deployers unless they provide verifiable logs showing a human operator actively overrode the model.

## 3. Infrastructure Logistics and Workflow Stability
Regarding who manages energy costs, how compute is reduced, and how student workflows are protected, schools will not physically take in server racks. They receive remote API access tokens to reserved cloud partitions, with operating and power costs funded by the bill's one percent commercial cloud fee. We are clarifying that the 25 percent forfeiture specifically disconnects dedicated high-end GPU or TPU cluster capacity for confirmed Tier 3 violations. Finally, public educational workloads will use standard checkpointing and job queues so ongoing student jobs are never corrupted if cluster configurations shift.
