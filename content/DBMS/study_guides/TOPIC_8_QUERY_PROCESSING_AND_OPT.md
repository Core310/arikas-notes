# Topic 8: Query Processing and Query Optimization

Primary Slide Deck: `docs/Lectures/Lecture_Topic_8-Query_Processing_and_Optimization-CS4513.pdf` (47 slides; reconciled Dec 6, 2026).
Textbook References: Silberschatz 7th ed. Chapter 15, Chapter 16, and Chapter 12 Sec. 12.3 (Magnetic Disk).

## 1. Basic Steps in Query Processing (Slides 1.2--1.9)
- Three basic steps:
  - 1. Parsing and translation: parser checks syntax, verifies relations, and translates SQL into internal form and then into relational algebra.
  - 2. Optimization: two phases:
    - Phase 1: find an equivalent relational-algebra expression that is more efficient to execute (fewer tuples accessed).
    - Phase 2: select a detailed strategy (evaluation plan / execution plan) with the lowest estimated cost using statistical information from the database catalog (number of tuples, tuple size, distinct values, etc.).
  - 3. Evaluation: query-execution engine takes the chosen query-evaluation plan, executes it, and returns the query answers.
- Evaluation plan (execution plan): an annotated relational-algebra expression that specifies exactly which algorithm is used for each operation and how operations are coordinated.
- Cost difference between evaluation plans can be enormous (seconds vs. days).
- Steps in cost-based query optimization (Slide 1.9):
  - 1. Generate logically equivalent expressions using equivalence rules.
  - 2. Annotate resultant expressions to get alternative query plans.
  - 3. Choose the cheapest plan based on estimated cost (relation statistics, intermediate result size estimates, and algorithm cost formulas).

## 2. Transformation of Relational Expressions & Equivalence Rules (Slides 1.11--1.25)
- Equivalence definition (Slide 1.11): two relational algebra expressions are equivalent if they generate the same set of tuples on every legal database instance (tuple order is irrelevant; behavior on instances violating integrity constraints does not matter).
- Heuristic transformation goals (Slides 1.12--1.16):
  - Selection Rule 1: perform selection as early as possible.
    - Lecture board example (Slide 1.12): `Customer(custname, street, customercity)`, `Deposit(branchname, accnumber, custname, balance)`, `Branch(branchname, assets, branchcity)`. Query: find assets and name of all banks with depositors living in Norman.
    - Initial expression: $\Pi_{\text{branchname, assets}}(\sigma_{\text{customercity='Norman'}}(\text{Customer} \bowtie \text{Deposit} \bowtie \text{Branch}))$.
    - Optimized equivalent expression: $\Pi_{\text{branchname, assets}}((\sigma_{\text{customercity='Norman'}}(\text{Customer}) \bowtie \text{Deposit}) \bowtie \text{Branch})$.
  - Selection Rule 2: $\sigma_{\theta_1 \land \theta_2}(r) = \sigma_{\theta_1}(\sigma_{\theta_2}(r))$.
  - Projection Rule 1: perform projections early; e.g., $\Pi_A(r \times s) = \Pi_A(r) \times \Pi_A(s)$ (keeping attributes needed by each side and any join attributes).
  - Join Rule 1: choose the join order producing fewer tuples in intermediate results using join associativity $(r_1 \bowtie r_2) \bowtie r_3 = r_1 \bowtie (r_2 \bowtie r_3)$.
    - Music department example (Slide 1.16, 1.24--1.25): compute $\sigma_{\text{dept\_name='Music'}}(\text{instructor}) \bowtie \sigma_{\text{year=2009}}(\text{teaches})$ first before joining with $\Pi_{\text{course\_id, title}}(\text{course})$, because Music instructors are a tiny subset whereas $\text{teaches} \bowtie \text{course}$ is huge.
- Complete 12 Equivalence Rules from Dr. Gruenwald's Slides (Slides 1.18--1.22):
  - Rule 1 (Conjunctive selection deconstruction): $\sigma_{\theta_1 \land \theta_2}(E) = \sigma_{\theta_1}(\sigma_{\theta_2}(E))$.
  - Rule 2 (Selection commutativity): $\sigma_{\theta_1}(\sigma_{\theta_2}(E)) = \sigma_{\theta_2}(\sigma_{\theta_1}(E))$.
  - Rule 3 (Projection cascade): only the outermost projection is needed, $\Pi_{L_1}(\Pi_{L_2}(\dots(\Pi_{L_n}(E))\dots)) = \Pi_{L_1}(E)$.
  - Rule 4 (Combine selection with Cartesian product and theta join):
    - 4a: $\sigma_\theta(E_1 \times E_2) = E_1 \bowtie_\theta E_2$.
    - 4b: $\sigma_{\theta_1}(E_1 \bowtie_{\theta_2} E_2) = E_1 \bowtie_{\theta_1 \land \theta_2} E_2$.
  - Rule 5 (Join commutativity): $E_1 \bowtie_\theta E_2 = E_2 \bowtie_\theta E_1$ (holds for both theta-joins and natural joins).
  - Rule 6 (Join associativity):
    - 6a (Natural join): $(E_1 \bowtie E_2) \bowtie E_3 = E_1 \bowtie (E_2 \bowtie E_3)$.
    - 6b (Theta join): $(E_1 \bowtie_{\theta_1} E_2) \bowtie_{\theta_2 \land \theta_3} E_3 = E_1 \bowtie_{\theta_1 \land \theta_3} (E_2 \bowtie_{\theta_2} E_3)$, where $\theta_2$ involves attributes only from $E_2$ and $E_3$.
  - Rule 7 (Selection distribution over theta join):
    - 7a: if $\theta_0$ involves only attributes of $E_1$, $\sigma_{\theta_0}(E_1 \bowtie_\theta E_2) = (\sigma_{\theta_0}(E_1)) \bowtie_\theta E_2$.
    - 7b: if $\theta_1$ involves only attributes of $E_1$ and $\theta_2$ only $E_2$, $\sigma_{\theta_1 \land \theta_2}(E_1 \bowtie_\theta E_2) = (\sigma_{\theta_1}(E_1)) \bowtie_\theta (\sigma_{\theta_2}(E_2))$.
  - Rule 8 (Projection distribution over theta join):
    - 8a: if $\theta$ involves only attributes from $L_1 \cup L_2$, $\Pi_{L_1 \cup L_2}(E_1 \bowtie_\theta E_2) = (\Pi_{L_1}(E_1)) \bowtie_\theta (\Pi_{L_2}(E_2))$.
    - 8b: if $\theta$ also uses attributes $L_3 \subseteq E_1$ and $L_4 \subseteq E_2$ not in $L_1 \cup L_2$, then $\Pi_{L_1 \cup L_2}(E_1 \bowtie_\theta E_2) = \Pi_{L_1 \cup L_2}((\Pi_{L_1 \cup L_3}(E_1)) \bowtie_\theta (\Pi_{L_2 \cup L_4}(E_2)))$.
  - Rule 9 (Set commutativity): $E_1 \cup E_2 = E_2 \cup E_1$ and $E_1 \cap E_2 = E_2 \cap E_1$ (set difference $E_1 - E_2$ is NOT commutative).
  - Rule 10 (Set associativity): $(E_1 \cup E_2) \cup E_3 = E_1 \cup (E_2 \cup E_3)$ and $(E_1 \cap E_2) \cap E_3 = E_1 \cap (E_2 \cap E_3)$.
  - Rule 11 (Selection distribution over set operations):
    - $\sigma_\theta(E_1 - E_2) = \sigma_\theta(E_1) - \sigma_\theta(E_2)$, and similarly for $\cup$ and $\cap$.
    - Also $\sigma_\theta(E_1 - E_2) = \sigma_\theta(E_1) - E_2$ and $\sigma_\theta(E_1 \cap E_2) = \sigma_\theta(E_1) \cap E_2$, but this one-sided pushdown does NOT hold for $\cup$.
  - Rule 12 (Projection distribution over union): $\Pi_L(E_1 \cup E_2) = (\Pi_L(E_1)) \cup (\Pi_L(E_2))$.

## 3. Estimation of Query Processing Cost & Result Sizes (Slides 1.26--1.31)
- Catalog statistics stored per relation $r$ (Slide 1.27):
  - $n_r$: number of tuples in $r$.
  - $b_r$: number of blocks containing tuples of $r$.
  - $l_r$: size of a tuple of $r$ (in bytes).
  - $f_r$: blocking factor of $r$ (number of tuples of $r$ that fit in one block).
  - $V(A, r)$: number of distinct values of attribute $A$ in $r$ (equals size of $\Pi_A(r)$).
  - If tuples of $r$ are stored physically together in a file: $b_r = \lceil n_r / f_r \rceil$.
- Cartesian product size ($r \times s$, Slide 1.28): $n_r \cdot n_s$ tuples, each tuple is $(l_r + l_s)$ bytes.
- Equality selection size ($\sigma_{A = v}(r)$, Slide 1.29): assuming uniform distribution across distinct values of $A$, estimated matching records = $n_r / V(A, r)$.
- Natural join size ($r \bowtie s$, Slides 1.30--1.31):
  - Case 1 ($R \cap S = \emptyset$): same as Cartesian product, $n_r \cdot n_s$ tuples.
  - Case 2 ($R \cap S = K_1$ is a key for $R$): each tuple of $s$ joins with at most 1 tuple of $r$, so size $\le n_s$.
  - Case 3 ($R \cap S = K_2$ is a key for $S$): each tuple of $r$ joins with at most 1 tuple of $s$, so size $\le n_r$.
  - Case 4 ($R \cap S = \{A\}$ is not a key for $R$ or $S$, uniform distribution):
    - From $r$'s view: $n_r \cdot n_s / V(A, s)$.
    - From $s$'s view: $n_r \cdot n_s / V(A, r)$.
    - Choose the lower of the two estimates: $\min\!\left(\frac{n_r \cdot n_s}{V(A, s)}, \frac{n_r \cdot n_s}{V(A, r)}\right) = \frac{n_r \cdot n_s}{\max(V(A, r), V(A, s))}$.

## 4. Join Strategies & Exact Slide Cost Formulas (Slides 1.32--1.40)
Cost estimate = number of disk block transfers + number of disk seeks (assuming all records of each relation are stored physically together on disk). Let $r$ be the outer relation ($n_r$ tuples, $b_r$ blocks) and $s$ be the inner relation ($n_s$ tuples, $b_s$ blocks).

- 1. Nested-Loop Join (tuple-at-a-time, Slides 1.35--1.36):
  - Requires no indices and works for any join condition ($\theta$-join). Expensive because it examines every tuple pair.
  - Worst case (memory holds only 1 block of each relation):
    - Block transfers: $n_r \cdot b_s + b_r$.
    - Disk seeks: $n_r + b_r$.
  - Best case (smaller relation fits entirely in memory): use the smaller relation as the INNER relation -> $b_r + b_s$ block transfers and $2$ seeks.
  - Slide 1.36 worked example (`student`: $n = 5{,}000, b = 100$; `takes`: $n = 10{,}000, b = 400$):
    - Worst case with `student` outer: $5{,}000 \times 400 + 100 = 2{,}000{,}100$ transfers and $5{,}000 + 100 = 5{,}100$ seeks.
    - Worst case with `takes` outer: $10{,}000 \times 100 + 400 = 1{,}000{,}400$ transfers and $10{,}000 + 400 = 10{,}400$ seeks.
    - If `student` fits in memory (as inner): $100 + 400 = 500$ block transfers and $2$ seeks.

- 2. Block Nested-Loop Join (Slides 1.37--1.38):
  - Pairs every block $B_r$ of outer $r$ with every block $B_s$ of inner $s$, checking all tuple pairs $(t_r, t_s)$ inside those two blocks. Preferable over tuple nested-loop join.
  - Worst case on Slide 1.38 (memory holds only 1 block for each relation):
    - Block transfers: $b_r \cdot b_s + b_r$.
    - Disk seeks: $2 \cdot b_r$.
  - Best case on Slide 1.38 (memory holds both entire relations simultaneously, or inner fits in memory):
    - Block transfers: $b_r + b_s$.
    - Disk seeks: $2$ (1 seek to scan outer $r$, 1 seek to scan inner $s$).
  - General $M$-buffer textbook extension (Silberschatz Ch. 15, if an exam problem specifies $M > 3$ memory blocks): use $M - 2$ blocks for outer $r$, 1 for inner $s$, 1 for output -> $\lceil b_r / (M - 2) \rceil \cdot b_s + b_r$ transfers and $2 \lceil b_r / (M - 2) \rceil$ seeks.

- 3. Merge-Join (Slides 1.39--1.40):
  - Assumption: each relation is sorted on the join attribute.
  - Can be used ONLY for equi-joins and natural joins.
  - Each block is read only once (assuming all tuples sharing a join attribute value fit in memory).
  - With $b_b$ buffer blocks allocated in main memory for each relation:
    - Block transfers: $b_r + b_s$.
    - Disk seeks: $\lceil b_r / b_b \rceil + \lceil b_s / b_b \rceil$.
    - Plus sorting cost if the relations are not already sorted.

## 5. Additional Slides: Chapter 12 Physical Storage Systems (Slides 1.33, 1.42--1.47)
Note: Slide 1.33 explicitly instructs "Read Section 12.3 (Chapter 12) Magnetic Disk" and Slides 1.42--1.47 cover physical storage concepts directly testable in T/F or MC questions.
- Storage Hierarchy (Slides 1.43--1.44):
  - Primary storage: fastest media, volatile (cache, main memory).
  - Secondary storage (on-line storage): non-volatile, moderately fast access time (flash memory, magnetic disks).
  - Tertiary storage (off-line storage): lowest level, non-volatile, slow access time (magnetic tape, optical storage).
    - Magnetic tape: sequential access, 1 to 12 TB capacity per tape; a few drives with many tapes; jukeboxes hold petabytes (1000s of TB).
- Magnetic Disks (Slides 1.45--1.47):
  - Read-write head: positioned very close to platter surface (almost touching), reads/writes magnetically encoded data.
  - Platter surface divided into circular tracks (over 50K--100K tracks per platter on typical hard disks).
  - Each track is divided into sectors: a sector is the smallest unit of data that can be read or written (typically 512 bytes; 500--1000 sectors on inner tracks, 1000--2000 on outer tracks).
  - To read/write a sector: disk arm swings to right track (seek), platter spins continuously, data is read/written as sector passes under head (rotational latency + transfer).
  - Head-disk assemblies: multiple platters on a single spindle (usually 1 to 5), one head per platter mounted on a common arm.
  - Cylinder $i$: consists of the $i$-th track across all platters.
  - Head-crashes: earlier disks had metal-oxide coatings that disintegrated on head crash and destroyed all disk data; modern disks are less susceptible though individual sectors can still corrupt.
  - Disk controller: interfaces computer system and disk drive hardware; accepts high-level sector read/write commands; moves disk arm and reads/writes; computes and attaches checksums to each sector to detect corruption on read-back; verifies writes by reading back the sector; performs remapping of bad sectors.

## 6. Supplementary Textbook Reference (Silberschatz Ch. 15--16, Not on Slides)
Keep handy only if an open-book question asks beyond the slide subset:
- Total I/O time: $b \cdot t_T + S \cdot t_S$ ($t_T$ = block transfer time, $t_S$ = seek time).
- Selection A1--A6: linear scan A1 ($t_S + b_r t_T$; key equality avg $t_S + (b_r/2) t_T$); clustering B+-tree equality on key A2 ($(h_i + 1)(t_T + t_S)$); clustering non-key A3 ($h_i(t_T + t_S) + t_S + b t_T$); secondary non-key A4 worst case $(h_i + n)(t_T + t_S)$.
- External sort-merge ($M$ memory blocks): $\lceil b_r / M \rceil$ runs, merge passes $\lceil \log_{\lfloor M/b_b \rfloor - 1}(b_r / M) \rceil$, transfers with $b_b = 1$ are $b_r(2\lceil \log_{M-1}(b_r/M) \rceil + 1)$.
- Hash join (equijoins only, no recursive partitioning): $3(b_r + b_s) + 4 n_h$ transfers and $2(\lceil b_r/b_b \rceil + \lceil b_s/b_b \rceil) + 2 n_h$ seeks.
- Materialization (writes intermediate results to disk) vs. Pipelining (streams tuples directly between operators in memory; demand-driven pull vs. producer-driven push).
