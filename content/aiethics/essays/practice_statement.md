Arika Khor (arikak@ou.edu)
CS 5083 Ethical and Responsible AI (Graduate Section)
Personal AI Practice Statement

## 1. Day 1
At the start of the semester, I had just started building my own homelab, and my Day 1 AI setup was pretty straightforward: I leaned on models for almost everything without stopping to question the habit much. Early on that meant basic setup help and small scripts, and across the semester I watched my usage change completely as the lab grew into cybersecurity checks, server tooling like Ansible and pssh over Tailscale, local RAG setups, MCP connectors, and a diff viewer to audit model output. Even back on Day 1, I still hesitated to let a model write an entire project from scratch, partly because models in August were far weaker than models by December, and I avoided letting AI write personal emails because AI prose felt bad to both read and write. On the first day of class discussions, I also noticed how punctuation habits like dashes and semicolons had already forced me to change my own writing just to avoid sounding synthetic.

What I did not yet know on Day 1 was how differently models fail once you move past small scripts. I had not seen how hard alignment training flattens your writing voice even when you give a model explicit style rules, how easily standard web chatbots pass along dead links and unverified company stats, or how fast models fall back on weak voluntary pledges whenever you ask for policy enforcement.

Looking back at the class AI policy we wrote together on September 14, the biggest gap was how clean and neat it assumed the workflow would be. That policy framed AI as a simple prompt and response tool for planning, brainstorming, and outlining, backed by a short disclosure template stating which tool helped with which task and a warning not to fake citations. It assumed students could neatly separate "thinking with AI" during an outline from letting the model take over the actual voice and argument. Over the semester, I saw that even with an outline and strict instructions, models still flatten prose into generic filler and slip vendor framing into analysis. A one sentence citation line does not catch that, and it does not push someone to actually edit or verify what they turn in.

If I rewrote the class policy for next semester, I would change two things. First, instead of treating disclosure as an honor code checkbox, I would give an automatic zero on low stakes assignments for obvious, unedited AI output, paired with a small bonus when students catch and prove AI use in peer work. That sounds harsh, though in practice it is usually fairly obvious when someone turns in raw AI text and it can often be proved beyond a shadow of a doubt, and learning to fix those habits forces a student to actually read, think, and rewrite things in their own voice. Second, I would require logging not just which tool was used, but what failed in the raw output and what the student changed by hand.

## 2. Habits I Saw Across the Weeks
Looking back across my journal entries, the biggest shift came from refining my own agent harness, ClearSet, to manage multiple project contexts without losing control. Early on, every new repo or class folder meant re-explaining directory layouts, build commands, and style preferences from scratch. By the end of the semester I was genuinely proud of how cleanly ClearSet isolates state across workspaces, using per-project SQLite blackboards, AST symbol indexing, and checkpoint files so an agent can jump between homelab configs, coursework folders, and capstone code without mixing up files or rules. Instead of dumping entire codebases into a prompt, ClearSet lets the agent query exact function outlines and recent decisions on demand.

Still, building that harness ran into a real limit: trying to hold context across everything at once causes context rot surprisingly fast. Once a session fills up with long command logs, half edited files, and leftovers from earlier tasks, model quality drops off quickly. Earlier constraints slip, instructions at the top get ignored, and the agent starts repeating generic assumptions or making subtle breaking changes. Even with a large context window, stale tool output crowds out the rules that actually matter, so a session that felt sharp at turn three starts drifting by turn fifteen. Letting models generate docs from diffs showed me how fast you start signing off on things you did not really write, while context rot made it clear that a huge context window does not save you if you do not fence off workspaces and reset sessions between tasks.

Another big shift showed up in where I actually spent tokens over break. While I dropped AI writing experiments completely when classes paused, my usage in homelab administration jumped: parsing firewall rules, checking container configs, running automated security audits, and checking CVE feeds against self hosted services. Those tasks work because the feedback is immediate and unforgiving. If a firewall rule blocks traffic or a patch breaks a service, the machine throws a real error right away. By contrast, whenever I tried tuning model output to match my own writing voice in notes or documentation, the tool kept drifting back to bland, wordy corporate filler no matter how many corrections I gave it. Writing felt like fighting the tool, while systems debugging worked like an extra pair of hands kept honest by real error logs.

One thing I still have not settled is the resource cost. Looking at how many cloud tokens I burned in heavy weeks and what that translates to in real data center electricity and cooling water made it obvious how hidden those costs are when sending a prompt feels free from a desk. Honestly, that environmental toll still has not changed how often I run models. The ecological damage feels too distant from my terminal, and in software and security, knowing how to run these tools feels pretty necessary for work right now. I am uncomfortable practicing skills inside an ecosystem that burns real power and water, even if I hope those tools can still be aimed at useful engineering work.

## 3. Two Part Analysis
Doing the Two Part AI Analysis back to back made the difference between reading primary material yourself and letting a model summarize it obvious. In Part 1 without AI, looking at Beltline Energy's proposed Yukon data center forced me to read local water leases, wastewater agreements, NDAs, and city council pushback directly. It took longer, though every conclusion came straight from real local records and community context rather than promotional claims.

In Part 2 under the AI assisted condition, looking at Tesla Autopilot safety claims showed both how far tooling has come and where writing still works better by hand. I ran that analysis twice: first in a plain web chat UI with no project context and no tools, and later through my refined ClearSet agent harness with CLI multi agent cross checking and live filing checks. With no context and no tools, the web chatbot simply repeated Tesla's headline crash comparisons against national averages, glossing over the gap between severe airbag deployments and police reported crashes, highway versus city driving differences, and Autopilot disengaging right before impact. It gave a smooth summary that sounded finished while missing basic checks on what the numbers actually counted.

Running the same question through my agent harness produced a huge jump in quality. Because the harness could pull raw regulatory filings, check whether cited URLs actually worked instead of serving dead links, and pit separate agents against each other to flag missing caveats, the research pass caught gaps the plain web chat never brought up. Even so, once all the facts were on the table, it was still easier to write the final pages myself to actually get what I wanted on paper. Model prose almost always comes out way too wordy, wrapping simple points in extra qualifying sentences and bloated transitions that I end up cutting anyway. Fixing the phrasing took longer than just typing out the point cleanly from my own notes.

That same difference shows up when coding. Standard web chatbots are pretty weak for technical auditing because they flatten edge cases and hide missing context, whereas a CLI harness with live link checks and isolated project context genuinely saves research time. Even then, for programming questions I still prefer opening real Stack Overflow threads over accepting a neat AI summary that strips out version caveats and competing answers. Reading the messy back and forth in comments gives you the edge cases that a single clean answer leaves out.

## 4. Legislation and Hearing
Drafting our party's Public Compute Act for the Collective Computing Party showed another clear limit on what models can handle. During our drafting weeks, AI worked well enough as a quick research index. It helped locate real policy examples like Singapore's public compute allocation programs, federal cloud access rules, and Colorado's AI bill revisions, and it sped up formatting routine definitions.

As soon as we asked models for actual enforcement mechanisms against corporate violators, the models had very little to offer. Every prompt returned the same mix of advisory ethics boards, annual impact checklists, and voluntary transparency pledges. In practice, that kind of paperwork just turns into weak checklists that corporate lobbying easily waters down, which is basically what happened when Colorado's AI rules got narrowed under industry pushback. Our party's core penalty, taking back contracted computing power from repeat violators and routing it to public schools and open research, never came from a model suggestion. Corporate whitepapers in training data treat private compute control as untouchable, so real enforcement had to come from human judgment.

At the Dec 7 mock hearing, arguing our bill out loud and cross examining Horizon's AI Patient Protection and Harm Reduction Act made that difference even more obvious. Pressing Horizon in public on their $10,000 fine cap, undefined "meaningful differences," and a clause barring hospitals from blocking unvetted clinical AI tools showed how fast vague wording falls apart once someone presses you on what happens in practice. At the same time, hearing prep actually shifted my view of where AI helps in policy work. When final bills, change logs, and opposition responses piled up before testifying, using AI to audit primary documents side by side caught way more errors and contradictions than manual skimming: change logs claiming rewrites missing from the bill text, $3 billion versus $1 billion funding mismatches, and small wording gaps in our own audit section. That made me expand my verification rule beyond code to treat AI as a fast contradiction checker across long policy drafts, while keeping arguments and final edits human.

## 5. Readings and Outside Research
Several patterns in my logs match the broad themes from our course books without needing to lean heavily on textbook details. Weapons of Math Destruction and Automating Inequality both point out how scaled automated systems amplify bad assumptions and shift error cleanup onto everyday people, while Data Feminism notes that what gets measured reflects priorities while hidden costs drop out of view.

The outside research that lines up closest with my daily experience is the 2025 Stack Overflow Developer Survey. Even though 84% of developers reported using or planning to use AI tools, trust in their accuracy actually flipped negative, with 46% actively distrusting AI output compared to 33% trusting it and only around 3% saying they highly trust what models produce. The biggest reason fits what I ran into all semester: 66% of developers named "almost right, but not quite" answers as their top frustration, and 45.2% said debugging AI output can take longer than just doing the work themselves.

That survey lines up with why context rot and wordy drafts end up wasting time in practice. When an agent starts losing track of earlier rules mid session or hands back bloated text and plausible looking patches that fail on an edge case, reading through and fixing something that is almost right takes more effort than writing directly in the first place. Research on language models reducing content diversity backs up why aligned models default to the same wordy phrasing even when prompted otherwise, while zero shot vulnerability repair studies show models handle isolated testable bugs far better than messy system context, matching my homelab results alongside outside critiques of Tesla safety metrics.

## 6. My AI Practice Policy
At this point my rules for using AI come down to a few practical habits rather than trying to lay out some big strict system:

- I let agents run on homelab stuff like security audits, firewall checks, container patching, CVE lookups, and small setup scripts because real error logs and failing configs catch mistakes right away, though I still check diffs before applying anything important.
- I skip regular web chatbots for research beyond quick sanity checks. When I am auditing policy files or checking claims, I run it through my CLI harness where live URL checks and side by side comparisons catch dead links and contradictions early.
- When I actually want to learn a tricky coding concept instead of pasting a quick fix, I open real Stack Overflow threads and primary docs rather than stopping at a clean AI summary that hides the edge cases.
- I keep each project fenced off inside ClearSet with regular checkpoints and resets so context rot does not creep in, and I write my own final pages instead of fighting bloated, wordy model drafts.

In practice, most of it comes down to whether you can quickly tell if the model got something wrong. Code and server configs fail loudly when they are wrong, research needs live link and primary document checks, and final writing or tough design choices stay faster and cleaner when I just do them myself.

This setup will probably keep shifting as models change. Seeing how much stronger they got just between August and December, I expect to hand off more routine homelab maintenance and move more workloads onto local open weights models where I control the hardware and my own data. Even if models keep improving, I am keeping the verification checks and context resets in place so sessions do not drift quietly. One thing I am still tinkering with is splitting work across subagents. Early on, a standalone reviewer agent kept rewriting too much without enough context, while routing that pass through ClearSet gave it the right workspace slice instead of blind edits, though I still want to test it across bigger projects before trusting it by default.

## References
```bibtex
@book{dignazio2020data,
  author       = {D'Ignazio, Catherine and Klein, Lauren F.},
  title        = {Data Feminism},
  year         = {2020},
  publisher    = {MIT Press}
}

@book{eubanks2018automating,
  author       = {Eubanks, Virginia},
  title        = {Automating Inequality: How High-Tech Tools Profile, Police, and Punish the Poor},
  year         = {2018},
  publisher    = {St. Martin's Press}
}

@article{goodall2023limitations,
  author       = {Goodall, Noah J.},
  title        = {Limitations of Tesla Vehicle Safety Report},
  journal      = {Transportation Research Record},
  year         = {2023},
  eprint       = {2311.06187},
  archivePrefix = {arXiv}
}

@techreport{koopman2023safe,
  author       = {Koopman, Philip},
  title        = {How Safe Is Safe Enough? Measuring and Predicting Autonomous Vehicle Safety},
  institution  = {Carnegie Mellon University},
  year         = {2023}
}

@book{oneil2016weapons,
  author       = {O'Neil, Cathy},
  title        = {Weapons of Math Destruction: How Big Data Increases Inequality and Threatens Democracy},
  year         = {2016},
  publisher    = {Crown Books}
}

@inproceedings{padmakumar2024does,
  author       = {Padmakumar, Vishakh and He, He},
  title        = {Does Writing with Language Models Reduce Content Diversity?},
  booktitle    = {International Conference on Learning Representations (ICLR)},
  year         = {2024},
  eprint       = {2309.05196},
  archivePrefix = {arXiv},
  primaryClass = {cs.CL},
  url          = {https://arxiv.org/abs/2309.05196}
}

@inproceedings{pearce2023examining,
  author       = {Pearce, Hammond and Tan, Benjamin and Ahmad, Baleegh and Karri, Ramesh and Dolan-Gavitt, Brendan},
  title        = {Examining Zero-Shot Vulnerability Repair with Large Language Models},
  booktitle    = {2023 IEEE Symposium on Security and Privacy (SP)},
  year         = {2023},
  pages        = {2339--2356},
  publisher    = {IEEE},
  doi          = {10.1109/SP46215.2023.10179339}
}

@misc{stackoverflow2025survey,
  author       = {{Stack Overflow}},
  title        = {2025 Stack Overflow Developer Survey: AI Section},
  year         = {2025},
  url          = {https://survey.stackoverflow.co/2025/ai}
}
```
