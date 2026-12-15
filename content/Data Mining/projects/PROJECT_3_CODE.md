# Independent Project 3: Code Reference

This document catalogs the 9 mathematical implementations completed for CS 5593 Independent Project 3.

---

## Question 1: PCA Reconstruct
NumPy SVD reconstruction of centered matrices:
```python
def pca_reconstruct(A, B, r):
    \"\"\"Return reconstruction and retained training-variance fraction.\"\"\"
    mu = np.mean(A, axis=0)
    Ac = A - mu
    U, s, Vt = np.linalg.svd(Ac, full_matrices=False)
    retained_var = float(np.sum(s[:r] ** 2) / np.sum(s ** 2))
    Bc = B - mu
    B_hat = (Bc @ Vt[:r].T) @ Vt[:r] + mu
    return B_hat, retained_var
```

---

## Question 2: NMF Multiplicative H Update
Lee and Seung (1999) multiplicative update for nonnegative factor matrix $H$:
```python
def nmf_h_update(X, W, H, eps=1e-12):
    numerator = W.T @ X
    denominator = W.T @ W @ H + eps
    return H * (numerator / denominator)
```

---

## Question 3: Masked RMSE
Evaluates matrix completion RMSE strictly across observed entries:
```python
def masked_rmse(R, pred, mask):
    diff = R[mask] - pred[mask]
    return float(np.sqrt(np.mean(diff ** 2)))
```

---

## Question 4: Topic Word Probabilities
Matrix multiplication for pLSA/LDA document-word mixture probabilities:
```python
def topic_word_prob(theta, phi):
    return theta @ phi
```

---

## Question 5: Positive Pointwise Mutual Information (PPMI)
Computes positive PMI without artificial smoothing:
```python
def ppmi(C):
    \"\"\"Return a finite matrix with the same shape as C.\"\"\"
    C = np.asarray(C, dtype=float)
    N = C.sum()
    if N == 0:
        return np.zeros_like(C)
    row_sums = C.sum(axis=1, keepdims=True)
    col_sums = C.sum(axis=0, keepdims=True)
    expected = (row_sums @ col_sums) / N
    out = np.zeros_like(C)
    pos_mask = (C > 0) & (expected > 0)
    pmi = np.zeros_like(C)
    pmi[pos_mask] = np.log(C[pos_mask] / expected[pos_mask])
    out = np.maximum(pmi, 0.0)
    return out
```

---

## Question 6: Contrastive Loss
Numerically stable InfoNCE contrastive loss with temperature scaling:
```python
def contrastive_loss(similarities, tau):
    \"\"\"Return one scalar loss; the first candidate is positive.\"\"\"
    s = np.asarray(similarities, dtype=float)
    return float(logsumexp(s / tau) - s[0] / tau)
```

---

## Question 7: Two-NN Intrinsic Dimension
Facco et al. (2017) minimal neighborhood ratio estimator with duplicate rejection:
```python
def two_nn(X):
    \"\"\"Return a scalar intrinsic-dimension estimate.\"\"\"
    X = np.asarray(X, dtype=float)
    if len(X) < 3:
        raise ValueError(\"Need at least 3 points\")
    D = pairwise_distances(X)
    np.fill_diagonal(D, np.inf)
    D_sorted = np.sort(D, axis=1)
    r1 = D_sorted[:, 0]
    r2 = D_sorted[:, 1]
    if np.any(np.isclose(r1, 0.0, atol=1e-12)):
        raise ValueError(\"Duplicate points detected\")
    if np.any(np.isclose(r1, r2, atol=1e-12)):
        raise ValueError(\"Tied first and second distances detected\")
    mu = r2 / r1
    return float(1.0 / np.mean(np.log(mu)))
```

---

## Question 8: Mean Jaccard Overlap
Computes mean Jaccard overlap across matching rows of neighbor index arrays:
```python
def mean_jaccard(a, b):
    scores = []
    for x, y in zip(a, b):
        sx = set(x)
        sy = set(y)
        union = len(sx | sy)
        if union == 0:
            scores.append(1.0)
        else:
            scores.append(len(sx & sy) / union)
    return float(np.mean(scores))
```

---

## Question 9: RBF Gaussian Kernel
Pairwise Gaussian radial basis function gram matrix:
```python
def rbf_kernel(X, gamma):
    \"\"\"Return the n-by-n kernel matrix.\"\"\"
    sq_dist = pairwise_distances(X, metric=\"sqeuclidean\")
    return np.exp(-gamma * sq_dist)
```
