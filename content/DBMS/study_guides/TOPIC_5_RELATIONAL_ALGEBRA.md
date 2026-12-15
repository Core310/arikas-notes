# Topic 5: Formal Relational Query Languages (Relational Algebra Only)

References: Silberschatz 7th ed. Chapter 2 (Sec. 2.5--2.6, pp. 47--58) and Chapter 3 (Note 3.1, p. 80; Note 3.2, p. 97); Lecture Topic 5 Slides 1--44 and 63.

Exam Scope Notice:
- Per Final Exam Information (Nov 30, 2026), the Final Exam EXCLUDES Tuple Relational Calculus (TRC) and Domain Relational Calculus (DRC) (Topic 5 Slides 45--62).
- Focus strictly on pure Relational Algebra, Extended Relational Algebra, Multiset Relational Algebra, and SQL-to-RA equivalence.

## 1. Basic Relational Algebra Operators (Topic 5 Slides 4--21)
- Select ($\sigma_p(r)$): filters rows satisfying predicate $p$; maps to SQL `WHERE` (not SQL `SELECT`).
- Project ($\Pi_{A_1, \dots, A_k}(r)$): selects columns and removes duplicate rows in pure set RA; maps to SQL `SELECT` (with `DISTINCT` in pure set semantics).
- Union ($r \cup s$): requires union compatibility (same arity $n$ and compatible attribute domains).
- Set difference ($r - s$): tuples in $r$ not in $s$; requires union compatibility.
- Cartesian product ($r \times s$): pairs every tuple in $r$ with every tuple in $s$; attribute naming prefixes disambiguate shared column names.
- Rename ($\rho_x(E)$ or $\rho_{x(A_1, \dots, A_n)}(E)$): renames relation or attributes (essential for self-joins / max-value queries).

## 2. Additional Derived Operators (Topic 5 Slides 22--34)
- Set intersection: $r \cap s = r - (r - s)$.
- Natural join ($r \bowtie s$): pairs tuples agreeing on all common attributes, dropping duplicate common columns. Trap: if $r$ and $s$ share an unintended attribute (such as `student.dept_name` vs `course.dept_name` when finding students taking CS courses), project out or rename the unwanted attribute before joining.
- Theta join ($r \bowtie_\theta s = \sigma_\theta(r \times s)$).
- Assignment ($\leftarrow$): stores intermediate result in a temporary relation variable.
- Outer joins: left ($\mathbin{\text{⟕}}$), right ($\mathbin{\text{⟖}}$), full ($\mathbin{\text{⟗}}$) preserve unmatched tuples padded with `null`.
- Division ($r \div s$): finds tuples in $r$ associated with ALL tuples in $s$ ("for all" queries), expressible via $\Pi_{R-S}(r) - \Pi_{R-S}((\Pi_{R-S}(r) \times s) - \Pi_{R-S, S}(r))$.

## 3. Extended & Multiset Relational Algebra (Topic 5 Slides 35--44; Ch. 3 pp. 80, 97)
- Generalized projection: $\Pi_{F_1, F_2, \dots, F_n}(E)$ allows arithmetic expressions over attributes.
- Aggregation and grouping: $_{G_1, \dots, G_m}\mathcal{G}_{F_1(A_1), \dots, F_k(A_k)}(E)$.
- Multiset (bag) RA retains duplicates to match default SQL behavior:
  - Selection $\sigma_\theta$: preserves $c_1$ copies of $t_1$ if $t_1$ satisfies $\theta$.
  - Projection $\Pi_A$: produces one tuple per input copy (keeps duplicates).
  - Cross product $r_1 \times r_2$: produces $c_1 \cdot c_2$ copies of $t_1 \cdot t_2$.
  - Multiset union: $c_1 + c_2$ copies (`UNION ALL`); intersection: $\min(c_1, c_2)$ (`INTERSECT ALL`); difference: $\max(0, c_1 - c_2)$ (`EXCEPT ALL`).
- Basic SQL equivalence: `SELECT A1..An FROM r1..rm WHERE P` translates to $\Pi_{A_1, \dots, A_n}(\sigma_P(r_1 \times \dots \times r_m))$ in multiset RA.

## 4. Expressive Power & Excluded Topics (Topic 5 Slide 63)
- Basic relational algebra has equivalent expressive power to safe Tuple Relational Calculus and safe Domain Relational Calculus (Codd's Theorem).
- Excluded from Final Exam: TRC syntax/safety (Slides 45--56) and DRC syntax/safety (Slides 57--62).
