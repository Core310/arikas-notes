Arika K (arikak@ou.edu)
CS 5593 - Independent Project 3 (Q1-Q10)

## Question 1: PCA Dimensionality Reduction

> 1. Compare at least two ranks using their retained-variance fractions and test MSEs. What information-cost tradeoff do the results support, and which rank would you select for reconstruction under a limited coordinate budget?

Rank 8:
- keeps 0.687 of training variance
- test MSE is 0.025 across the 150 test digits

Rank 16:
- keeps 0.857 of variance
- test MSE drops to 0.012

More coordinates buy lower error at a higher storage cost, with diminishing returns. Doubling from rank 8 to 16 adds only 0.170 variance for 0.013 less MSE, so under a tight budget rank 8 is the best pick since 8 coordinates already give readable digits.

> 2. Does good reconstruction establish that digit classes are well separated? Explain what the reconstruction objective measures and give one additional evaluation you would need before recommending these coordinates for a classification or retrieval task.

No, low reconstruction MSE only measures how well we rebuild raw pixels:
- the objective checks pixel differences and ignores digit labels completely
- similar shapes like 3 and 8 can rebuild cleanly while still overlapping in coordinate space
- before using these coordinates for classification or retrieval, check test kNN accuracy to see if matching digits actually group together

## Question 2: Non-negative Matrix Factorization (NMF)

> 1. Compare PCA and both NMF test errors and describe one visible difference in their bases. Does the lowest reconstruction error identify the most interpretable representation? Support your answer with both the numbers and basis images.

PCA (rank 8):
- test MSE 0.025 via direct SVD (0 iterations)
- bases are full-frame ghostly shapes with signed values that cancel out

NMF (rank 8):
- seed 0: 0.0313 test MSE (98 iterations)
- seed 1: 0.0309 test MSE (84 iterations)
- bases split digits into localized pen strokes and loops

Lowest error doesn't mean easiest to read. PCA gets lower MSE (0.025 vs 0.0313 and 0.0309), yet its blended signed shapes are harder to interpret than NMF's stroke parts.

> 2. Why need the two NMF runs not agree? Relate initialization and nonnegative additive components to their results, and explain why feeding ordinary NMF pixels standardized to negative values would violate its assumptions.

Both NMF runs disagree since:
- NMF is non-convex, so random starts can settle at different local solutions (98 vs 84 iterations)
- additive parts can be split or ordered in different ways with almost the same error (0.0313 vs 0.0309)

Feeding ordinary NMF standardized pixels with negative values breaks its nonnegative data and additive-parts requirement (>= 0), breaking the multiplicative updates and letting components cancel out.

## Question 3: Matrix Completion and Alternating Least Squares

> 1. Which rank did validation select, and how did the refitted model compare with the mean baseline on test entries? Cite the relevant values and distinguish the role of validation from final evaluation.

Validation (480 entries):
- mean baseline RMSE: 0.835
- rank 1 RMSE: 0.864
- rank 3 RMSE: 0.558
- rank 6 RMSE: 0.227 (selected)

Test (480 held-out ratings):
- refitted rank 6 ALS RMSE: 0.211
- mean baseline RMSE: 0.831

Refitted rank 6 ALS beats the mean baseline by 0.620 RMSE on held-out test entries (0.211 vs 0.831). Validation is only for picking settings like rank without touching test data, while final test scoring gives an honest check on unseen ratings.

> 2. Why would zero-filled SVD solve a different problem? Discuss one way selectively missing ratings could undermine a conclusion based on this random-mask experiment.

- zero-filling treats every unwatched movie as a 0 rating, so SVD fits fake zeros instead of real scores
- real viewers pick movies they expect to enjoy instead of rating at random
- our random mask hides entries uniformly, so test RMSE looks nicer than what you get under selective real-world viewing

## Question 4: Topic Modeling (pLSA and LDA)

> 1. Name the learned topics from their highest-weight words and compare one mixed document across methods. Explain why topic indices need not align and why normalized NMF weights are not automatically posterior probabilities.

Learned topics from top words:
- NMF: topic 0 travel (travel, city, ticket), topic 1 sports (team, match, goal), topic 2 cooking (kitchen, cook, soup)
- pLSA: topic 0 mixed sports/travel (team, match, city, travel, bake), topic 1 travel/kitchen (ticket, travel, kitchen, train, city), topic 2 sports (ball, team, player, coach, court)
- LDA alpha=0.1: topic 0 travel/kitchen (kitchen, ticket, travel, city, train), topic 1 sports with travel spillover (team, match, hotel, travel, court), topic 2 cooking (dinner, vegetables, bake, oven, flour)
- LDA alpha=1.0: topic 0 travel/kitchen (travel, city, kitchen, ticket, train), topic 1 sports (team, match, football, player, coach), topic 2 cooking/hotel (cook, hotel, dinner, flour, bake)

Mixed Document 15 (team travel train ticket match):
- NMF: 0.471 topic 0 (travel), 0.529 topic 1 (sports)
- pLSA: 0.467 topic 0 (sports/travel), 0.533 topic 1 (travel/kitchen)
- LDA alpha=0.1: 0.515 topic 0, 0.466 topic 1, 0.019 topic 2 (alpha=1.0: 0.500 / 0.375 / 0.125)

Topic indices don't line up across runs because none of these methods lock topics to fixed slot numbers. Dividing NMF weights to sum to 1 still doesn't produce posterior probabilities, since NMF just shrinks matrix error instead of fitting a probability model over topics and words.

> 2. Compare the two LDA mixture entropies. How does the observed result relate to the intended effect of alpha? Explain why neither a coherent topic name nor high in-sample likelihood alone establishes generalization.

LDA mean entropy:
- alpha 0.1: 0.248 (most single-theme docs sit at 0.962 on one topic)
- alpha 1.0: 0.858 (single-theme docs spread out to 0.750 / 0.125 / 0.125 or flatter)

Small alpha pushes each doc onto one main topic, while large alpha spreads the weights out across topics. Readable word lists and high training likelihood still don't prove generalization, because a model can easily memorize word pairings inside 18 short docs and fail on new text.

## Question 5: Positive Pointwise Mutual Information (PPMI)

> 1. Use two audited word-context pairs to compare raw counts with their observed/expected ratios and PMI. Which pair is more strongly associated relative to its baseline, and why need that ranking not follow raw frequency?

Both pairs appear 40 times:
- (coffee, cup): expected 14.470, ratio 2.764, PMI 1.017
- (ticket, fare): expected 13.639, ratio 2.933, PMI 1.076

(ticket, fare) has the stronger association relative to baseline (PMI 1.076 vs 1.017). Even though both pairs occur 40 times, ticket has a lower row total than coffee, giving (ticket, fare) a smaller expected count (13.639 vs 14.470) so 40 joint counts beat random chance by more. Raw counts just favor common words, while PMI divides out each pair's baseline rate.

> 2. Use the reconstruction and nearest-word results to assess the effect of SVD rank, including ties or zero vectors. Explain why shared context profiles can support similar word vectors even without direct word-word co-occurrence, and why association with a context is not proof of synonymy.

Effect of SVD rank:
- rank 1: 0.175 MSE; 3 transit words become zero vectors (undefined cosine), and coffee/tea/bread all have 2-way ties
- rank 2: 0.097 MSE; 0 zero vectors and food/transit blocks split apart, but all 6 words stay in 2-way ties
- rank 3: 0.023 MSE; ties break for coffee, tea, and bread, while train, bus, and ticket still keep 2-way ties (ticket stays tied even in full PPMI)

Coffee and tea don't need to show up together directly to get close vectors, since both sit next to cup and drink. Strong context association doesn't mean synonymy either: ticket and fare hit 1.076 PMI even though one is a pass and the other is a price.

## Question 6: Contrastive Representation Learning

> 1. Use all four losses and positive shares to explain the effect of the harder competitor and temperature. Why would a lower loss obtained solely by changing temperature not establish that the encoder improved?

Fixed similarity inputs at tau 0.2:
- easy negative: loss 0.077, positive share 0.926
- hard negative: loss 0.985, positive share 0.373

At tau 1.0:
- easy negative: loss 0.716, positive share 0.489
- hard negative: loss 0.956, positive share 0.384

Lowering tau pushes the softmax harder toward whichever score is highest. On the easy set where the positive wins, loss drops from 0.716 to 0.077, while on the hard set where the negative beats the positive (0.9 vs 0.8), loss goes up from 0.956 to 0.985. Getting a smaller loss just by changing tau doesn't show the encoder improved, since the similarity scores themselves never changed.

> 2. Propose a positive-pair rule for request-intent matching and give a pair that shares the refund topic but has different intent or state. Explain how a genuinely matching request used as a negative could conflict with that task.

- pair two messages as positives only when support needs to take the same action for both
- "Can I get a refund on my ticket?" (asking for a refund) and "Where is your refund policy posted?" (asking for info) share the refund topic but have different intent
- treating a real matching request as a negative teaches the encoder to push paraphrases of the same request apart, which hurts retrieval

## Question 7: Intrinsic Dimension and Graph Embeddings

> 1. Compare ambient dimension, estimated intrinsic dimension and display dimension using your three noise-dependent estimates. What does the noise experiment suggest, and why should the estimate not be treated as an exact integer or proof of a particular manifold?

Ambient space is 3D and display space is 2D.

TwoNN at noise:
- 0.0: 2.106
- 0.2: 2.358
- 0.8: 2.945

Clean points lie on a rolled 2D sheet, so TwoNN lands near 2. Noise scatters points off the sheet into 3D air until the cloud reads nearly 3D (2.945). TwoNN is just a noisy sample ratio, not an exact integer, so it can't prove one specific manifold when different surfaces share the same local dimension.

> 2. Cite two graph/quality results to discuss neighborhood scale, connectivity and possible shortcuts across folds. Why does a good local-neighbor score against ambient 3D distances not by itself establish preservation of global surface geodesics?

- graph k=6: 1 connected component, Isomap trustworthiness 0.990, kNN Jaccard 0.658
- graph k=24: 1 connected component, Isomap trustworthiness 0.896, kNN Jaccard 0.251

Too small a k can disconnect a graph, while k=6 here stays connected and follows the sheet. At k=24, edges jump straight across the air gap between folds and create bad shortcuts. Strong 3D local neighbor scores miss global surface distortion. Points on adjacent layers sit close through 3D air even when they are far apart along the roll.

## Question 8: t-SNE and UMAP Visualizations

> 1. Cite one within-method parameter comparison and one within-method seed comparison using both metrics. Explain why equal Jaccard overlap can hide different intrusion ranks, and which result appears more stable at the chosen evaluation scale.

t-SNE parameter change (seed 0, k=10):
- perplexity 10: trustworthiness 0.997, kNN Jaccard 0.695
- perplexity 40: trustworthiness 0.998, kNN Jaccard 0.765

Seed stability (k=10):
- t-SNE perplexity 40: seed 0 (0.998, 0.765) vs seed 1 (0.998, 0.762)
- UMAP n_neighbors 40: seed 0 (0.996, 0.665) vs seed 1 (0.996, 0.663); UMAP n_neighbors 10 swings more (0.654 to 0.666)

Two plots can tie on Jaccard overlap while having very different intrusion ranks. Jaccard only checks whether a 2D neighbor sits in the true top 10, ignoring whether an intruder came from rank 11 or the opposite end of the roll (which trustworthiness catches). At k=10, t-SNE at perplexity 40 keeps the most local neighbors and stays very steady across seeds (UMAP n_neighbors 40 moves slightly less between seeds, 0.665 to 0.663 vs 0.765 to 0.762, but starts with much lower overlap).

> 2. Identify a visual claim about island area, density or between-island distance that the plots do not justify. Explain how you would validate a clustering pipeline that uses a reduced representation instead of choosing it from visual separation alone.

- the 2D plots split the roll into separate islands and gaps that look like distinct clusters
- the real Swiss roll is one smooth sheet with even density; t-SNE and UMAP stretch areas apart to prevent crowding
- validate clusters back in the original 3D coordinates or test if cluster labels help a real prediction task

## Question 9: Kernel PCA and Autoencoders

> 1. Use kernel-similarity and neighborhood results from at least two gamma values to explain how the similarity scale changed. Why do these full-dataset pictures and local metrics not establish a uniquely correct representation or held-out generalization?

Gamma 0.2 (two moons, k=10):
- mean off-diagonal similarity 0.713, trustworthiness 0.999, kNN Jaccard 0.902
- wide similarity scale keeps points broadly linked in a smooth layout

Gamma 20.0 (two moons, k=10):
- mean off-diagonal similarity 0.049, trustworthiness 0.848, kNN Jaccard 0.439
- narrow scale makes points mostly match themselves and breaks local links

These fits only describe the 240 points already in the dataset, so they can't prove how held-out points will embed. They also don't establish one uniquely correct layout: changing gamma reshapes the kernel space, axes are still arbitrary up to sign flips or rotations, and strong k=10 local overlap at gamma 0.2 doesn't mean it is best for every downstream task.

> 2. Compare the two autoencoder/PCA test errors, citing iteration or warning information where relevant. Must finite nonlinear training beat PCA? Explain how identical reconstruction can coexist with different latent distances and why reconstruction alone does not validate a search space.

- linear PCA/AE reference: 0.023 train MSE, 0.025 test MSE (direct SVD, 0 iterations)
- nonlinear AE: 0.025 train MSE, 0.027 test MSE (stopped at 250 iterations with a ConvergenceWarning)

Finite nonlinear training doesn't have to beat PCA, because optimization can stall or stop early before finding better weights. An autoencoder can also stretch or rotate its 8 latent numbers and undo that warp in the decoder, so two models can tie on pixel MSE while organizing latent distances completely differently. That's why reconstruction error alone can't validate a search space.

## Question 10: Comparative Synthesis and Reviewer Rebuttal

> 1. In 150-200 words, respond to the reviewer using at least four numerical results with settings, including completion validation/test results and a neighborhood audit. Distinguish intrinsic, representation and display dimensions, and explain why matching dimensions does not make the objectives equivalent.

Intrinsic, representation, and display dimensions track different things, so matching one dimension count doesn't make two methods interchangeable:
- intrinsic dimension counts how many directions the data actually moves along. On the clean Swiss roll, TwoNN estimates 2.106 for a rolled 2D sheet, then jumps to 2.945 at noise 0.8 once points scatter into 3D.
- display dimension is just 2 coordinates picked for plotting on a screen. At k=10 on the Swiss roll, 2D t-SNE (perplexity 40, seed 0) keeps 0.765 kNN Jaccard and 0.998 trustworthiness, while 2D Isomap trustworthiness drops from 0.990 at graph k=6 to 0.896 at graph k=24 when edges cut across folds.
- representation dimension sets the coordinate budget for a specific task. ALS matrix completion validation picked rank 6 at 0.227 RMSE, and the refit reached 0.211 RMSE on the 480 test ratings vs 0.831 for the mean baseline.

Even two 2D layouts like t-SNE and Isomap optimize different goals, and neither matches rating completion, so the right model depends on the task rather than the output size.

> 2. In 100-150 words, propose one controlled follow-up experiment. State the task, what stays fixed, the factor changed, metric and predicted result. Give a concrete outcome that would change your recommendation and one limitation the experiment would leave unresolved.

For a controlled follow-up on handwritten digits, I would test downstream digit classification:
- keep the 450 training images, 150 test images, 8-coordinate budget, and one logistic regression classifier fixed.
- vary only the compression method (rank 8 PCA vs rank 8 NMF) and score both on held-out test accuracy.
- I expect PCA to score higher because it keeps more pixel variance across digits. If NMF beats PCA on test accuracy despite worse reconstruction MSE, I would switch to recommending NMF's stroke features.
- because all 600 digits are clean and centered in 8x8 frames, this test still won't show how either method handles noisy backgrounds or rotated digits.
