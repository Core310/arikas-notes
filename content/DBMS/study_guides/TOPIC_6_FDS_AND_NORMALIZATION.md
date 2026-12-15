# Topic 6: Functional Dependencies and Normalization

References: Silberschatz 7th ed. Chapter 7 (Sec. 7.1--7.9, pp. 303--347); Lecture Topic 6 Slides 8.1--8.46; Practice Homework 5 & Solutions; Graded Homework 4.

## 1. Armstrong's Axioms & Attribute Closure (Topic 6 Slides 8.11--8.17; Ch. 7 Sec. 7.4)
- Reflexivity: if $\beta \subseteq \alpha$, then $\alpha \to \beta$.
- Augmentation: if $\alpha \to \beta$, then $\gamma\alpha \to \gamma\beta$.
- Transitivity: if $\alpha \to \beta$ and $\beta \to \gamma$, then $\alpha \to \gamma$.
- Derived rules: Union ($\alpha \to \beta$ and $\alpha \to \gamma \implies \alpha \to \beta\gamma$), Decomposition ($\alpha \to \beta\gamma \implies \alpha \to \beta$ and $\alpha \to \gamma$), Pseudotransitivity ($\alpha \to \beta$ and $\gamma\beta \to \delta \implies \alpha\gamma \to \delta$).
- Attribute closure $\alpha^+$: iteratively add $B$ whenever $X \to B \in F$ and $X \subseteq \text{result}$.
- Candidate keys: $\alpha$ is a superkey iff $\alpha^+ = R$. $\alpha$ is a candidate key iff it is a minimal superkey (no proper subset $\gamma \subset \alpha$ has $\gamma^+ = R$). Shortcut: any attribute appearing on NO RHS of any FD in $F$ must belong to every candidate key; any attribute appearing on NO LHS and NO RHS belongs to every key; attributes only on RHS never belong to any candidate key.
- Canonical cover $F_c$:
  - Attribute $A \in \alpha$ is extraneous in $\alpha \to \beta$ if $(\alpha - A)^+ \supseteq \beta$ under $F$.
  - Attribute $A \in \beta$ is extraneous in $\alpha \to \beta$ if $\alpha^+ \supseteq A$ under $(F - \{\alpha \to \beta\}) \cup \{\alpha \to (\beta - A)\}$.
  - Replace $\alpha \to \beta_1$ and $\alpha \to \beta_2$ with $\alpha \to \beta_1\beta_2$ and strip all extraneous attributes until no changes occur.

## 2. Desirable Decomposition Properties (Topic 6 Slides 8.22--8.26; Ch. 7 Sec. 7.2.3, 7.4.4)
- Lossless-join decomposition: $r = \Pi_{R_1}(r) \bowtie \Pi_{R_2}(r)$ for all legal $r$. Sufficient test for binary split $\{R_1, R_2\}$: $(R_1 \cap R_2) \to R_1 \in F^+$ OR $(R_1 \cap R_2) \to R_2 \in F^+$ (common attributes form a superkey of at least one subschema).
- Dependency preservation: $(F_1 \cup F_2 \cup \dots \cup F_n)^+ = F^+$, where $F_i = F^+ \cap \text{attr}(R_i)$ is the restriction of $F^+$ to attributes of $R_i$. Test whether every $\alpha \to \beta \in F$ satisfies $\beta \subseteq \alpha^+_{(F_1 \cup \dots \cup F_n)}$ without explicitly enumerating $F^+$.

## 3. Normal Forms Hierarchy (Topic 6 Slides 8.27--8.35; Ch. 7 Sec. 7.3)
- 1NF: every attribute domain is atomic (no composite or multivalued entries inside a cell).
- 2NF: in 1NF, and every non-prime attribute (not part of any candidate key) is fully functionally dependent on every candidate key (no partial dependency $X \to A$ where $X \subset K$ is a proper subset of some candidate key $K$ and $A$ is non-prime).
- 3NF: for every FD $\alpha \to \beta \in F^+$, at least one holds:
  1. $\alpha \to \beta$ is trivial ($\beta \subseteq \alpha$), OR
  2. $\alpha$ is a superkey of $R$, OR
  3. Each attribute $A \in \beta - \alpha$ is prime (contained in some candidate key of $R$).
- BCNF: for every FD $\alpha \to \beta \in F^+$, at least one holds:
  1. $\alpha \to \beta$ is trivial ($\beta \subseteq \alpha$), OR
  2. $\alpha$ is a superkey of $R$.
- 4NF (Ch. 7 Sec. 7.6): for every multivalued dependency $\alpha \twoheadrightarrow \beta \in D^+$, either $\alpha \twoheadrightarrow \beta$ is trivial ($\beta \subseteq \alpha$ or $\alpha \cup \beta = R$) or $\alpha$ is a superkey.

## 4. Decomposition Algorithms & Trade-Offs (Topic 6 Slides 8.37--8.46; Ch. 7 Sec. 7.5, 7.9)
- BCNF decomposition algorithm: start with `result = {R}`. While some $R_i$ violates BCNF via non-trivial $\alpha \to \beta$ where $\alpha$ is not a superkey of $R_i$ (and $\alpha \cap \beta = \emptyset$), replace $R_i$ with $(R_i - \beta)$ and $(\alpha \cup \beta)$.
  - Guarantees: every subschema in BCNF and lossless-join.
  - Trade-off: does NOT always preserve dependencies (classic counterexample: $R(J, K, L)$ with $JK \to L, L \to K$).
- 3NF synthesis algorithm (Ch. 7 Sec. 7.5.2): compute canonical cover $F_c$; create $R_i = \alpha \cup \beta$ for each $\alpha \to \beta \in F_c$; if no $R_i$ contains a candidate key of $R$, add a schema containing any candidate key of $R$; remove redundant schemas contained in another.
  - Guarantees: 3NF, lossless-join, AND dependency-preserving.
- ER Modeling + Normalization (Ch. 7 Sec. 7.9, Slides 8.43--8.46): clean ER designs rarely need normalization and tend to satisfy 4NF; FDs help catch misplaced attributes (fixable in the ER diagram or via decomposition); materialized views and controlled denormalization may be used for read performance; year-split or crosstab tables pass BCNF yet perform poorly.
