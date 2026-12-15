# Independent Project 2: Written Explanations

Complete extraction of all 21 written explanation cells submitted in `Project_2.ipynb`.


## Question 1: Apriori Candidate Reduction

### Cell 7: Prompt 1: Candidate Reduction & Downward Closure

**Prompt Question:**
> **1.	Report, for each minsup, how many candidate itemsets you counted at levels 2 and 3 versus the brute-force number of 2- and 3-itemsets over 60 items. Which property of support makes this reduction legitimate rather than approximate? State the property and explain why it only tells you what *cannot* be frequent.**

**Written Answer:**

At minsup = 0.25:
- Checked 1,770 pairs at level 2 and 625 triples at level 3.
- Over 60 items, raw brute force would check 1,770 pairs and 34,220 triples.

At minsup = 0.30:
- Checked 1,770 pairs at level 2 and 145 triples at level 3.
- Downward closure skips 34,075 level-3 candidates.

At minsup = 0.35:
- Checked 703 pairs at level 2 and 1 triple at level 3.
- Skips 1,067 pairs and 34,219 triples.

Downward closure means if a smaller group is infrequent, any bigger group containing it can never be frequent either. It is exact because a superset can never appear more often than its pieces. It only tells us what cannot pass because even if gene A and gene B are common on their own, that doesn't guarantee they ever show up in the same cell.

---

### Cell 8: Prompt 2: Frequent Itemsets & Threshold Sensitivity

**Prompt Question:**
> **2.	Compare the number of frequent itemsets across the three minsup values. Is the number of frequent 2-itemsets a property of the data, of the threshold, or of both? Pick one of your top pairs and say what it would take (beyond support) to call it a biological finding.**

**Written Answer:**

Frequent itemset counts across thresholds:
- minsup = 0.25: 225 frequent itemsets (60 singles, 165 pairs, 0 triples).
- minsup = 0.30: 124 frequent itemsets (60 singles, 64 pairs, 0 triples).
- minsup = 0.35: 41 frequent itemsets (38 singles, 3 pairs, 0 triples).

Threshold sensitivity:
- The count depends on both: the actual biological co-expression in the cells, and the arbitrary support cutoff we picked.

Top pair and biological relevance:
- Top pair: ATP6V0E1 and CAPZB (support = 0.370).
- Beyond support, calling this a real biological finding requires a null model (like lift > 1 or permutation testing) and pathway annotations to rule out that they are just two common housekeeping genes in the same cell.

---


## Question 2: Closed & Maximal Itemsets

### Cell 12: Prompt 1: Exact vs Closed vs Maximal Counts

**Prompt Question:**
> **1.	Report frequent / exactly-closed / maximal counts at the three thresholds. On the DB-2 toy the closed set compresses 7 → 3 losslessly; on the real matrix, how much does exact closure compress, and why? Use `recover_support` to explain how a support is reconstructed from the closed set, and what exactly the maximal set loses.**

**Written Answer:**

At minsup = 0.25, there are 225 frequent sets, 225 closed sets, and 197 maximal sets. At 0.30, there are 124 frequent, 124 closed, and 109 maximal. At 0.35, there are 41 frequent, 41 closed, and 38 maximal.

The closed set gives zero compression on this cell data (124 down to 124). That happens because biological noise means adding another gene always knocks out at least a couple of cells, so you almost never get identical counts on supersets.

To get the support of any group back, recover_support looks up its closed supersets and takes the biggest count among them. Maximal sets cannot do this because they only save the outer boundary, losing all the intermediate counts.

---

### Cell 13: Prompt 2: Approximate Closed Count Tolerance

**Prompt Question:**
> **2.	Compare the exact closed count with the δ = 1% and δ = 5% counts. Why is exact closure essentially absent in single-cell detection data even when two genes are biologically co-regulated (think dropout)? Interpret supp(G) ≈ supp(G ∪ H) biologically, and state precisely what the lossless guarantee becomes once a tolerance δ is allowed.**

**Written Answer:**

Allowing a 1% or 5% margin does not change the closed count here: it stays at 124 across the board. Real cell data has enough dropouts and random misses that almost no gene is a clean duplicate of another.

When support of G equals support of G and H, it means every single cell that has gene G also turns on gene H. Allowing a tolerance delta turns the exact lookup into an approximation, guaranteeing our reconstructed count stays within delta of the real number.

---


## Question 3: Association Rules & Simpson Reversals

### Cell 17: Prompt 1: Confidence vs Lift Independence

**Prompt Question:**
> **1.	How many rules appear in both top-10 lists, and how many rules have lift < 1? Take the highest-confidence rule with lift < 1 and explain, using its confidence and its consequent's baseline support, why a confidence that sounds respectable can describe a negative association. Which measure would you report to a biologist and why?**

**Written Answer:**

Only 1 rule shows up in both the top-10 confidence and top-10 lift lists. Out of 128 total rules, 18 of them have a lift below 1.0.

The top rule with lift under 1 is UBXN1 -> CAPZB. Its confidence is 58.1%, which looks high, but CAPZB shows up in 59.2% of all cells anyway. Seeing UBXN1 actually makes CAPZB slightly less likely than random guessing (lift = 0.982).

I would report lift to a biologist. Confidence gets inflated whenever a gene is everywhere in the sample, while lift tells you if two genes actually seek each other out.

---

### Cell 18: Prompt 2: Simpson Paradox Reversals

**Prompt Question:**
> **2.	Report the number of Simpson reversals and your example pair with its three lift values. What is the latent variable here, and at which level (pooled or within-cluster) is the association "real" for the purpose of describing one cell type? Explain why pooling two populations manufactures co-occurrence.**

**Written Answer:**

We found 3 Simpson reversal pairs out of 1,770 combinations. For example, AQP3 and MAL have a pooled lift of 1.48, but inside cluster 0 their lift is 0.99, and inside cluster 5 it drops to 0.00.

The hidden driver here is cell type. The within-cluster number is the honest one because it reflects what happens inside one type of cell. Mixing two different cell types together manufactures fake correlation, since both genes just happen to turn on in one group and stay quiet in the other.

---


## Question 4: Sequential Pattern Mining

### Cell 22: Prompt 1: Ordered Sequence Support vs Itemsets

**Prompt Question:**
> **1.	Report the sequence supports of ⟨A,D,G⟩, ⟨G,D,A⟩ and ⟨D,A,G⟩ together with the itemset support of {A,D,G}. What information does the itemset representation discard, and how does your experiment show that this information is where the planted signal lives?**

**Written Answer:**

Sequence supports are 0.370 for <A, D, G>, 0.052 for <G, D, A>, and 0.096 for <D, A, G>. Meanwhile, the itemset support for all three pages together is 0.446.

Itemsets throw away the timeline. They only ask if pages showed up anywhere in the visit, ignoring what came first. The planted pattern was specifically A then D then G, which is why the forward order gets 0.370 while the reverse gets almost nothing.

---

### Cell 23: Prompt 2: Apriori Property for Sequences

**Prompt Question:**
> **2.	The apriori property also holds for sequences. State it precisely for ordered patterns (which sub-patterns must be frequent?) and explain one way in which candidate generation for sequences is more expensive than for itemsets of the same length.**

**Written Answer:**

For sequences, downward closure means every ordered sub-path must also be frequent. If you drop any step from a sequence, what remains has to meet the cutoff.

Candidate generation costs much more for sequences than for itemsets because order matters. With itemsets, three items make one combination, but with sequences, those same three items make six different orderings, and pages can also repeat.

---


## Question 5: Swap Randomization Null Model

### Cell 27: Prompt 1: Observed Counts vs Null Distribution

**Prompt Question:**
> **1.	Report the observed number of frequent pairs, the null range, and the empirical p-value. What does swap randomization hold fixed, and therefore what null hypothesis does this p-value test? Name one kind of structure that would survive this null and therefore not be "discovered" by it.**

**Written Answer:**

We saw 64 frequent pairs in the real data, while the randomized null runs averaged 63.8 pairs (ranging from 57 to 70). That gives an empirical p-value of 0.537.

Swap randomization preserves the total active genes in each cell and the overall count of each gene. This tests whether our pairs happen just because some genes are common and some cells have lots of reads. Any broad co-expression across the whole population survives this test and gets treated as baseline.

---

### Cell 28: Prompt 2: Outlier Pairs & Multiple Testing

**Prompt Question:**
> **2.	Report the pairs above the per-pair 95th percentile versus the ≈ 88 expected by chance, how many pairs sit at the empirical-p floor, and the normal-approximation Bonferroni count. Why can 40 randomizations never certify any pair at the Bonferroni level, how many would be needed, and what assumption does the z-approximation buy you in exchange? Why does "1,770 pairs tested" change what a single pair's lift means?**

**Written Answer:**

We found 123 pairs (6.9%) above their 95th percentile, slightly higher than the ~88 expected by pure chance. Exactly 36 pairs hit the empirical floor of 1/41 (0.0244), and 0 pairs pass the Bonferroni cutoff under the normal approximation.

With only 40 random runs, the smallest p-value you can ever get is 1/41. To certify a pair at the Bonferroni level of 2.82e-5, you would need over 35,400 runs. Testing 1,770 pairs means random chance will always produce false leads, so an unadjusted score does not prove anything.

---


## Question 6: PPMI & Word2Vec Latent Space

### Cell 31: Prompt 1: Raw Counts vs PPMI Neighborhoods

**Prompt Question:**
> **1.	Compare the neighbor lists under raw co-detection counts and under the PPMI embedding for the four query genes. Which list reflects known biology (T cell / B cell / monocyte / NK markers) and which is dominated by the most-detected gene? Explain mechanically why PMI's denominator removes the hub.**

**Written Answer:**

Raw counts get pulled toward common genes, while PPMI embeddings surface true cell partners. For CD3D, PPMI pulls T-cell genes like CD3E and IL7R; for MS4A1, it groups B-cell markers; for LYZ, it pulls monocyte markers; and for NKG7, it pulls NK cytolytic genes.

In the raw count lists, the most detected gene CORO1A (present in 80% of cells) shows up constantly as an accidental neighbor. PPMI divides by each gene's overall rate, which penalizes ubiquitous genes and highlights pairs that specifically appear together.

---

### Cell 32: Prompt 2: Matrix Factorization & Context Mapping

**Prompt Question:**
> **2.	Levy & Goldberg show that skip-gram word2vec implicitly factorizes a shifted PMI matrix. In our pipeline, what plays the role of "word", "context", and "corpus"? Name one assumption about which genes are "similar" that this embedding encodes and that a biologist might reject.**

**Written Answer:**

Here, each gene acts like a word, the other genes detected in the same cell act as context, and the collection of cells forms the text corpus.

This pipeline assumes that genes appearing in the same cells share biological roles. A biologist might reject that because two genes can turn on together simply because a cell is stressed or bursting, without having anything to do with the same pathway.

---


## Question 7: Streaming Frequency & Heavy Hitters

### Cell 36: Prompt 1: Count-Min Error Bound Guarantees

**Prompt Question:**
> **1.	For Count-Min, compare max overestimate against the εN bound at w = 50, 200, 1000 and report the fraction of items exceeding it. Which side of the truth does each sketch err on, and why does that follow from "min over rows" versus "decrement all counters"? When would you prefer each error direction?**

**Written Answer:**

At w = 50, Count-Min max overestimate is 13,126 (mean 428.1), with 0.04% of items exceeding the bound. At w = 200, max overestimate drops to 546 (mean 46.3) with 0 exceeding. At w = 1000, it drops to 65 (mean 2.8).

Count-Min only overestimates because hash collisions can only add counts. Misra-Gries only underestimates because dropping items when buckets fill up can only shave off counts. You want Count-Min when you cannot risk undercounting (like billing or caps), and Misra-Gries when false alarms would pollute a top list.

---

### Cell 37: Prompt 2: Misra-Gries Top-K Recovery on Zipf vs Real Data

**Prompt Question:**
> **2.	On the Zipf stream, how many of the true top-10 does Misra–Gries recover at k = 20, 50, 200? On the real gene stream, why does k = 100 return 0 for every top gene while k = 2000 does not? Use the printed N/(k+1) thresholds and the share of the stream carried by the most frequent gene to say what "frequent" can even mean when the mass is spread over thousands of items.**

**Written Answer:**

On the Zipf stream, Misra-Gries recovers all 10 of the true top-10 items across k = 20, 50, and 200.

On the real gene stream (N = 374,831 tokens across 2,000 genes), k = 100 returns 0 for every top gene because the guarantee threshold is N / (k + 1) = 3,711. The most frequent gene (MALAT1) carries only 0.72% of the stream (2,699 counts), which is below 3,711, so frequent decrements reduce all counters to 0.

At k = 2000, the guarantee threshold drops to N / (k + 1) = 187. Here, 537 genes clear the threshold, and Misra-Gries accurately recovers the top-5 genes within 2 counts of truth ([2699, 2699, 2693, 2686, 2677]). When frequency mass is spread broadly across thousands of genes with a heavy tail, streaming counters require k sized to the tail to prevent continuous counter eviction.

---


## Question 8: Bloom Filter & Reservoir Sampling

### Cell 41: Prompt 1: Measured vs Theoretical FPR

**Prompt Question:**
> **1.	Report measured vs theoretical FPR for the nine (m, k) settings. For fixed m, why does increasing k first lower and then raise the FPR? State the two error types a Bloom filter can and cannot make, and why that asymmetry makes it suitable for the duplicate-screening task of Project 1, Q4.**

**Written Answer:**

Measured false positive rates closely match theoretical predictions across all nine (m, k) settings:
- m = 50,000: k = 1 gives 0.3312 (theory 0.3297), k = 3 gives 0.3484 (theory 0.3412), k = 7 gives 0.6541 (theory 0.6446).
- m = 200,000: k = 1 gives 0.0981 (theory 0.0952), k = 3 gives 0.0184 (theory 0.0174), k = 7 gives 0.0086 (theory 0.0082).
- m = 800,000: k = 1 gives 0.0259 (theory 0.0247), k = 3 gives 0.0005 (theory 0.0004), k = 7 gives 0.0000 (theory 0.0000).

For fixed m = 200k, increasing k from 1 to 7 cuts FPR from 9.81% to 0.86%. For small m = 50k, increasing k beyond 1 raises FPR up to 65.41% because setting 7 bits per item rapidly saturates the small 50k bit array with ones.

A Bloom filter can say 'yes' when an item was never added (false positive), but it can never say 'no' if the item was added (zero false negatives). That is ideal for screening: if it says an item is not a duplicate, you are 100% safe to keep going. If it says it might be a duplicate, you just double-check with an exact hash lookup.

---

### Cell 42: Prompt 2: Reservoir Inclusion Uniformity & Stream Estimators

**Prompt Question:**
> **2.	Using the inclusion frequencies and the spread of the 300 mt% estimates, argue that Algorithm R yields a uniform sample without knowing n in advance. Why does the replacement probability have to be exactly s/t at step t, and what would go wrong with a fixed probability?**

**Written Answer:**

The 300 reservoir runs show an average inclusion frequency of 0.0370, matching the exact theoretical target of s / n = 100 / 2,700 = 0.0370 (range 0.0100 to 0.0767).

The population mean of pct_counts_mt across the full dataset is 2.215%. The 300 reservoir sample estimates yield a mean of 2.212% with a standard deviation of 0.121%, proving Algorithm R is an unbiased online estimator.

The replacement probability must be exactly s / t at step t so every element processed so far has an identical probability s / t of residing in the reservoir. A fixed replacement probability would bias the sample by favoring either early or late stream arrivals.

---


## Question 9: DGIM Window Counting & Concept Drift

### Cell 46: Prompt 1: DGIM Relative Error Ceiling

**Prompt Question:**
> **1.	Report the worst DGIM relative error and the number of buckets stored versus the 300 bits an exact sliding window would keep. Explain where the error comes from (which bucket, and why half) and why the memory is logarithmic in the window length.**

**Written Answer:**

The worst DGIM relative error on the synthetic stream is 0.447, strictly below the theoretical 50% bound.

On the real cell stream monitoring a sliding window of N = 300 bits, the maximum relative error is 0.367. At the end of the stream, DGIM maintains exactly 12 buckets instead of storing 300 raw bits (a ~96% space compression).

The error arises exclusively from the oldest bucket that straddles the window boundary: since its precise internal bit positions are unknown, DGIM estimates its contribution as half its count (c / 2), guaranteeing relative error <= 50%. Memory remains logarithmic, O(log^2 N), because bucket sizes double and at most two buckets share the same power-of-two size.

---

### Cell 47: Prompt 2: Concept Drift Detection Latency & Trade-offs

**Prompt Question:**
> **2.	Report the detection time and delay. Which two quantities set the detector's sensitivity, and how would a smaller δ or a smaller n_cur trade false alarms against delay? Connect this to Week 6: on a stream, what does "normal according to whom" gain as a second question?**

**Written Answer:**

The detector monitors marker gene S100A8 (detection rate 0.100 in cluster 0 vs 0.980 in cluster 5). The true change point occurs at t = 779. Drift is flagged at t = 872, representing a detection delay of 93 cells, with zero false alarms before the change point (False).

Detector sensitivity is set by the reference window n_ref, current window n_cur, and confidence parameter delta via the Hoeffding bound eps = sqrt(ln(4/delta)/(2m)). A smaller delta widens the confidence band, reducing false alarms but increasing detection delay.

Connecting to Week 6, streaming data adds a temporal dimension to 'normal according to whom': it introduces 'normal when', because background cell state distributions evolve over time.

---


## Question 10: Peer Reviewer Rebuttals

### Cell 49: Comment 1: Frequent is Not Interesting

**Prompt Question:**
> **Comment 1:** *"Frequent is not interesting."* — "The authors report dozens of frequent gene sets, but any pair of broadly expressed genes is frequent. Nothing here distinguishes co-regulation from co-abundance." Respond with evidence from Q3 (confidence vs lift, Simpson) and Q5 (swap-randomized null, multiple comparisons): which of your frequent pairs survive, and what exactly did each test rule out?

**Written Answer:**

The reviewer makes a valid point: just because two genes are frequent doesn't mean they regulate each other. In Q3, 18 of our 128 rules had lift under 1.0, like UBXN1 -> CAPZB where 0.581 confidence (58.1%) was just riding on CAPZB baseline support of 0.592 (59.2%).

In Q5, swap randomization kept cell depths and gene frequencies fixed. Only 123 of 1,770 pairs beat their 95th percentile, and zero passed multiple testing. That proves most frequent pairs aren't biological partners; they are just common genes caught in the same droplets.

---

### Cell 50: Comment 2: Why Approximate on Small Data

**Prompt Question:**
> **Comment 2:** *"Why approximate?"* — "The dataset has 2,700 cells. Sketches, Bloom filters and reservoirs are unnecessary; just count." Respond using Q7, Q8 and Q9: for each structure, state the exact-counting cost it replaces, the error guarantee you measured, and one regime (data size or arrival pattern) where the reviewer is right and one where they are wrong.

**Written Answer:**

For our 2,700 static cells, the reviewer is right that a desktop script can simply count everything in memory. Approximation is unnecessary when data fits in RAM.

However, the reviewer is wrong for streaming pipelines. In live sequencing instruments processing millions of reads, exact tables explode memory, while Count-Min and Bloom filters keep memory flat and predictable. We trade small, bounded error for the ability to run on unbounded data streams without crashing.

---

### Cell 51: Comment 3: Convincing Validation Experiment

**Prompt Question:**
> **Comment 3:** *"Convince me."* — "What single additional analysis would most strengthen the paper?" Propose one experiment in 3–5 sentences: what you would run, what result you predict, and what result would instead make you change the pipeline. An experiment that cannot fail is not an experiment.

**Written Answer:**

We propose knocking down candidate hub genes like CORO1A using CRISPR interference and measuring partner expression changes.

If the pairs reflect true biological co-regulation, knocking down gene A will significantly drop expression of its partner gene B. If partner expression stays flat, we reject the co-regulation hypothesis and treat the pair as independent co-abundance.

---
