# Independent Project 2: Authored Code Solutions

This document isolates ONLY the code written to complete the # TODO implementations across Questions 1 through 9. Scaffolding, starter templates, data loaders, and assertions have been excluded.

---

## Question 1: Apriori Frequent Itemsets

### support(B, itemset)
```python
# Vectorized row-wise subset support calculation without python loops
return float(B[:, list(itemset)].all(axis=1).mean())
```

### my_apriori(B, minsup, max_len=3)
```python
# Level 1: Count single item frequencies
ncand[1] = n_items
L1 = []
item_means = B.mean(axis=0)
for i in range(n_items):
    sup = float(item_means[i])
    if sup >= minsup:
        freq[(i,)] = sup
        L1.append((i,))
        
# Level k >= 2: Join prefix-sharing frequent itemsets and prune by downward closure
Lk = L1
for k in range(2, max_len + 1):
    if not Lk:
        ncand[k] = 0
        break
    candidates = []
    Lk_set = set(Lk)
    for i in range(len(Lk)):
        for j in range(i + 1, len(Lk)):
            p1, p2 = Lk[i], Lk[j]
            if p1[:-1] == p2[:-1]:
                c = p1 + (p2[-1],)
                subsets_ok = True
                for drop in range(k):
                    sub = c[:drop] + c[drop+1:]
                    if sub not in Lk_set:
                        subsets_ok = False
                        break
                if subsets_ok:
                    candidates.append(c)
                    
    ncand[k] = len(candidates)
    next_Lk = []
    for c in candidates:
        sup = support(B, c)
        if sup >= minsup:
            freq[c] = sup
            next_Lk.append(c)
    Lk = next_Lk
    
return freq, ncand
```

---

## Question 2: Closed & Maximal Itemsets and Support Reconstruction

### closed_itemsets(freq)
```python
closed = {}
for x, sup_x in freq.items():
    is_closed = True
    set_x = set(x)
    for y, sup_y in freq.items():
        if set_x < set(y) and abs(sup_y - sup_x) < 1e-12:
            is_closed = False
            break
    if is_closed:
        closed[x] = sup_x
return closed
```

### maximal_itemsets(freq)
```python
maximal = {}
for x, sup_x in freq.items():
    set_x = set(x)
    if not any(set_x < set(y) for y in freq):
        maximal[x] = sup_x
return maximal
```

### recover_support(itemset, closed)
```python
# Reconstruct exact support from closed supersets
set_item = set(itemset)
return max(closed[y] for y in closed if set_item <= set(y))
```

### tidset_support(B, itemset)
```python
# Support via tidset intersections
if not itemset:
    return 1.0
tids = None
for col in itemset:
    rows = set(np.flatnonzero(B[:, col]))
    if tids is None:
        tids = rows
    else:
        tids &= rows
return len(tids) / B.shape[0]
```

---

## Question 3: Association Rules (Confidence, Lift, Leverage)

### my_rules(freq, min_conf=0.5)
```python
rules = []
for itemset, sup_itemset in freq.items():
    if len(itemset) < 2:
        continue
    k = len(itemset)
    for r in range(1, k):
        for X in itertools.combinations(itemset, r):
            X_tup = tuple(sorted(X))
            Y_tup = tuple(sorted(set(itemset) - set(X)))
            sup_X = freq[X_tup]
            sup_Y = freq[Y_tup]
            conf = sup_itemset / sup_X
            if conf >= min_conf:
                lift = conf / sup_Y
                lev = sup_itemset - (sup_X * sup_Y)
                rules.append({
                    "antecedent": X_tup,
                    "consequent": Y_tup,
                    "support": sup_itemset,
                    "confidence": conf,
                    "lift": lift,
                    "leverage": lev
                })
return pd.DataFrame(rules)
```

---

## Question 4: Sequential Pattern Mining

### contains_subsequence(seq, pattern)
```python
# One-pass greedy pointer matching
if not pattern:
    return True
p_idx, p_len = 0, len(pattern)
for x in seq:
    if x == pattern[p_idx]:
        p_idx += 1
        if p_idx == p_len:
            return True
return False
```

### seq_support(db, pattern)
```python
return float(np.mean([contains_subsequence(s, pattern) for s in db]))
```

### mine_sequences(db, minsup=0.1, max_len=3)
```python
pats = {}
items = sorted(list(set(x for s in db for x in s)))
L1 = []
for it in items:
    p = (it,)
    sup = seq_support(db, p)
    if sup >= minsup:
        pats[p] = sup
        L1.append(p)
        
Lk = L1
for k in range(2, max_len + 1):
    if not Lk:
        break
    Lk_set = set(Lk)
    candidates = []
    for p in Lk:
        for (it,) in L1:
            c = p + (it,)
            ok = True
            for drop in range(k):
                sub = c[:drop] + c[drop+1:]
                if sub not in Lk_set:
                    ok = False
                    break
            if ok:
                candidates.append(c)
    next_Lk = []
    for c in candidates:
        sup = seq_support(db, c)
        if sup >= minsup:
            pats[c] = sup
            next_Lk.append(c)
    Lk = next_Lk
return pats
```

---

## Question 5: Swap Randomization Null Model

### swap_randomize(B, n_swaps=5000, seed=0)
```python
# Degree-preserving bipartite edge swapping with 2x2 checkerboard condition
rows, cols = np.where(M == 1)
n_ones = len(rows)
for _ in range(n_swaps):
    idx1 = rng.randint(n_ones)
    idx2 = rng.randint(n_ones)
    r1, c1 = rows[idx1], cols[idx1]
    r2, c2 = rows[idx2], cols[idx2]
    if r1 != r2 and c1 != c2:
        if M[r1, c1] == 1 and M[r2, c2] == 1 and M[r1, c2] == 0 and M[r2, c1] == 0:
            M[r1, c1] = 0
            M[r2, c2] = 0
            M[r1, c2] = 1
            M[r2, c1] = 1
            rows[idx1], cols[idx1] = r1, c2
            rows[idx2], cols[idx2] = r2, c1
return M
```

### empirical_p(observed, null_values)
```python
null_arr = np.asarray(null_values)
count = np.sum(null_arr >= observed)
return float((1.0 + count) / (1.0 + len(null_arr)))
```

---

## Question 6: PPMI Matrix & Embedding Cosine Neighborhoods

### ppmi(C, N)
```python
# Vectorized positive pointwise mutual information
diag = np.diag(C)
denom = np.outer(diag, diag)
with np.errstate(divide="ignore", invalid="ignore"):
    ratio = (C * N) / denom
    pmi = np.log(ratio)
    ppmi_mat = np.maximum(pmi, 0.0)
ppmi_mat[C == 0] = 0.0
ppmi_mat[~np.isfinite(ppmi_mat)] = 0.0
return ppmi_mat
```

---

## Question 7: Streaming Heavy Hitters (Misra-Gries & Count-Min)

### misra_gries(stream, k)
```python
counters = {}
for x in stream:
    if x in counters:
        counters[x] += 1
    elif len(counters) < k:
        counters[x] = 1
    else:
        to_drop = []
        for item in counters:
            counters[item] -= 1
            if counters[item] == 0:
                to_drop.append(item)
        for item in to_drop:
            del counters[item]
return counters
```

### CountMin.add(self, x)
```python
for r in range(self.d):
    self.T[r, self._h(x, r)] += 1
```

### CountMin.estimate(self, x)
```python
return min(self.T[r, self._h(x, r)] for r in range(self.d))
```

---

## Question 8: Bloom Filter & Reservoir Sampling

### Bloom.add(self, s)
```python
for r in range(self.k):
    self._set(h(s, r) % self.m)
```

### Bloom.maybe_contains(self, s)
```python
for r in range(self.k):
    if not self._get(h(s, r) % self.m):
        return False
return True
```

### reservoir_sample(stream, s=100, seed=0)
```python
# Online reservoir sampling algorithm R
for t, item in enumerate(stream, start=1):
    if t <= s:
        R.append(item)
    else:
        j = rng.randint(0, t)
        if j < s:
            R[j] = item
return R
```

---

## Question 9: DGIM Window Bit Counting & Concept Drift

### DGIM.add(self, bit)
```python
# Maintain invariant: at most 2 buckets of any power-of-two size
self.buckets.append([self.t, 1])
i = len(self.buckets) - 1
while i >= 2:
    if self.buckets[i][1] == self.buckets[i-1][1] == self.buckets[i-2][1]:
        self.buckets[i-2] = [self.buckets[i-1][0], self.buckets[i-1][1] * 2]
        del self.buckets[i-1]
        i -= 1
    else:
        i -= 1
```

### DGIM.query(self, N)
```python
cutoff = self.t - N
relevant = [b for b in self.buckets if b[0] > cutoff]
if not relevant:
    return 0
total = sum(b[1] for b in relevant[1:]) + relevant[0][1] // 2
return total
```

### drift_detector(x, n_ref=500, n_cur=200, delta=0.05, warmup=500)
```python
# Hoeffding bound based streaming concept drift detection
m = 1.0 / (1.0 / n_ref + 1.0 / n_cur)
eps_cut = math.sqrt(math.log(4.0 / delta) / (2.0 * m))
ref_slice = x[warmup - n_ref - n_cur : warmup - n_cur]
mean_ref = np.mean(ref_slice)
for t in range(warmup, len(x) + 1):
    cur_slice = x[t - n_cur : t]
    mean_cur = np.mean(cur_slice)
    if abs(mean_ref - mean_cur) > eps_cut:
        return t
return None
```
