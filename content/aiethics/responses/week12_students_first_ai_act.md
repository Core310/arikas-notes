Arika Khor (arikak@ou.edu)
CS 4083 / CS 5083: Ethical and Responsible AI
Week 12: Students First AI Act
Party: Collective Computing Party (CCP)

## NPR Takeaway
The NPR report shows how quickly broad legislative proposals stall under internal contradictions during subcommittee debate. In particular, the student delegates almost wrecked the bill arguing over whether to grant individual teachers total classroom discretion or guarantee students an affirmative right to use or opt out of AI tools. For our party, the Collective Computing Party (CCP), the direct takeaway is that legislative language cannot rely on vague administrative discretion. If we write a bill redistributing compute or regulating model hardware, the statutory mandate has to be uniform and binding across every district rather than something local school boards can water down.

## Bill Purpose
The formal purpose defined in the act is establishing a nationwide baseline for integrating AI into K-12 education. It seeks to enforce student data privacy, require baseline AI literacy as soon as classroom devices are issued, bar automated student profiling, and prevent algorithmic software from making unilateral grading or disciplinary determinations while protecting human teacher interaction.

## Key Loopholes
The bill defines generative AI broadly without establishing parameter count thresholds, model architecture classes, or the boundary between local edge execution and proprietary cloud inference. More critically, the people who drafted this act clearly do not understand how AI works in practice. They seem to think AI is nothing more than an open web prompt box where a student types a query and copies out an essay. They show zero awareness of anything extending beyond that prompt box, such as agentic tool calls, local offline model weights, IDE autocomplete, background retrieval pipelines, or automated formatting scripts.

Because the authors assume AI begins and ends at an interactive chatbot box, the bill leaves the phrase AI detector undefined and ignores how models integrate into modern software. This oversight creates a massive loophole. Edtech vendors rebrand generative completion engines as grammar checkers or study buddies to evade restrictions, while school districts waste public funds purchasing statistical detector software that is fundamentally broken. Detecting AI writing statistically is virtually impossible in practice. Token probability distributions and n-gram perplexity scores overlap heavily with standard human writing, especially for non-native speakers. Tasking school boards with catching synthetic text creates a regime of false accusations against honest students while anyone using minor prompt adjustments or automated pipelines walks right past the filter.

## Requirements
The statutory requirements span five specific areas:
- General provisions mandate that commercial edtech vendors disclose known biases and bar automated student profiling, but vendor self-disclosure without mandatory third-party code audits is toothless.
- Student provisions require AI literacy instruction upon receiving school hardware and restrict generative outputs for graded writing, while permitting high schoolers to use tools for studying with teacher permission.
- Teacher provisions require posting written classroom AI policies and conducting personal investigations before escalating flagged work, but forcing teachers to investigate unprovable algorithmic flags wastes instructional hours.
- Parent provisions encourage balanced digital habits at home while rejecting a total parental veto over school AI curricula to avoid undermining baseline education.
- Administrator provisions restrict automated grading and require vetting vendor data retention policies before procurement.

A severe internal contradiction exists between teacher discretion and student due process rights. The bill gives teachers broad instructional discretion to permit or ban AI while simultaneously granting students the right to appeal algorithmic accusations. If a teacher relies on a commercial detector that outputs an arbitrary 80% synthetic score, the student has no objective standard to prove they wrote their own paper. The two provisions pull against each other because subjective instructor authority overrides the procedural protections promised to the student.

## Enforcement
Enforcement is decentralized to local school administration and individual teachers with zero federal oversight, independent review panels, or statutory penalties. When a bill relies solely on school administrators to police undetectable writing, enforcement devolves into subjective guesswork. Some schools will issue academic integrity strikes based on flawed detector outputs, while neighboring districts will ignore enforcement entirely due to liability fears. Without independent technical review or legal penalties against vendors peddling non-working detection tools, the enforcement framework is an advisory code of conduct rather than enforceable law.

## Funding
The bill suggests that the federal government provide financial support for underprivileged schools to cover AI literacy programs, but it establishes zero revenue streams, budget appropriations, or hardware subsidies. This structure creates an unfunded mandate. Wealthy suburban districts with existing device budgets will implement literacy curricula with ease, whereas underfunded public schools will be forced to cannibalize existing teaching budgets or sign predatory contracts with commercial edtech vendors to satisfy compliance requirements.

## Party Support
Our party, the CCP, would vote against this bill or demand major structural amendments before offering support. While we agree with prohibiting automated disciplinary profiling and protecting student data privacy, the bill treats students and schools as captive consumers for private tech monopolies. The bill lets closed cloud providers run proprietary models on public school data as long as they provide superficial bias disclosures.

The CCP platform demands that computing power belongs to the public. Instead of begging corporate tech giants to behave and forcing teachers to act as forensic interrogators over undetectable text from a chat prompt box, an effective bill must redistribute data center compute, high-bandwidth memory, and open-weights models directly to public classrooms. Real literacy requires running and auditing local models on public hardware, not licensing closed cloud APIs under an unfunded mandate.
