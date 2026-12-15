# CS/DSAI-4513 Midterm Exam Study Guide

Course: CS/DSAI-4513 Database Management Systems (Dr. Le Gruenwald)
Format: 9 Canvas Online Questions, 150 Points Total (15% Course Grade)
Duration: 80 Minutes (Tuesday, October 27, 2026, 6:00 PM - 7:20 PM CDT)
Coverage: Lecture Topics 1, 2, 3, and 4 (Silberschatz Chapters 1, 2, 3, 4, 5, 6, 7, 10, 11)

---

## 1. High-Yield Formulas & Cost Calculations (Topic 4)

### Blocking Factor & File Size
- Record size = $R$ bytes. Block size = $B$ bytes.
- Blocking factor ($bfr$): Records per block:
  $$bfr = \left\lfloor \frac{B}{R} \right\rfloor$$
- Total blocks for $r$ records ($b$):
  $$b = \left\lceil \frac{r}{bfr} \right\rceil$$

### File Search Costs (Block Accesses)
| Organization | Equality Search (Key) | Equality Search (Non-Key) | Range Search | Record Insertion | Record Deletion |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Heap File** | $\frac{b}{2}$ (avg), $b$ (worst) | $b$ block scans | $b$ block scans | $1$ read + $1$ write ($O(1)$) | Search + $1$ write |
| **Sequential File** | $\lceil \log_2 b \rceil$ (binary search) | $\lceil \log_2 b \rceil + \text{matches}$ | $\lceil \log_2 b \rceil + \text{range}$ | Costly (shifting / overflow) | Search + delete pointer |
| **Hashed File** | $1$ to $2$ block accesses | Full file scan | Full file scan | $1$ read + $1$ write | $1$ read + $1$ write |

### Index Types & Search Costs
- **Primary Index**: Ordered data file on ordering candidate key. Sparse index (1 entry per data block).
  - Number of index entries = $b$ (data blocks).
  - Search cost = $\lceil \log_2 b_i \rceil + 1$ block accesses ($b_i$ = index blocks).
- **Clustering Index**: Ordered data file on non-key ordering field. Sparse index (1 entry per distinct value).
  - Number of index entries = number of distinct values.
  - Search cost = $\lceil \log_2 b_{ci} \rceil + \lceil \text{matching records} / bfr \rceil$.
- **Secondary Index**: Unordered data file or non-ordering attribute of ordered file. Dense index (1 entry per record, or 1 entry per distinct value pointing to record pointer bucket).
  - Search cost = $\lceil \log_2 b_{i2} \rceil + 1$ block accesses.
- **B+ Tree Index**: Balanced multiway tree.
  - Internal node fan-out: Max $p$ child pointers, $p - 1$ search keys. Min pointers $\lceil p / 2 \rceil$.
  - Leaf node capacity: Max $p_{leaf} - 1$ records/pointers. Min entries $\lceil (p_{leaf} - 1) / 2 \rceil$.
  - Search cost: Tree height $h$ (or levels $t$) $+ 1$ data block access.
  - Split rules: On overflow, leaf copies middle key to parent; internal node promotes (moves) middle key to parent.
- **Extendible Hashing**:
  - Global depth $d$: Directory has $2^d$ entries.
  - Local depth $d_i$: Bucket $i$ uses $d_i$ bits.
  - Bucket split when $d_i < d$: Bucket splits, $d_i \leftarrow d_i + 1$, directory does NOT grow.
  - Bucket split when $d_i = d$: Directory doubles ($d \leftarrow d + 1$), bucket splits, $d_i \leftarrow d_i + 1$.

---

## 2. Conceptual ER Modeling Decision Rules (Topic 2)

### Binary vs. Ternary Associations
- **Rule**: If an association connects 3 entities simultaneously (e.g., Job connecting Assembly, Process, and Department; or Librarian organizing an Event using Equipment), a single **ternary relationship set** must be used.
- **Deduction Trap**: Splitting a 3-way association into pairwise binary relationships causes irreversible information loss (loss of which specific participant performed the action with which resource) and incurs a 3-point penalty.

### Specialization & Generalization Hierarchies
- **Disjoint (d)**: An entity instance can belong to at most one subclass.
- **Overlapping (o)**: An entity instance can belong to multiple subclasses simultaneously.
- **Completeness (Total vs. Partial)**:
  - Total Specialization (double line): Every superclass instance MUST belong to a subclass.
  - Partial Specialization (single line): A superclass instance CAN exist without belonging to any subclass.
- **Deduction Trap**: Never default to total specialization unless problem text explicitly states superclass instances cannot exist alone. Default to partial specialization.

### Weak Entities
- Has no primary key of its own; depends on an identifying entity set.
- Must have **total participation** (double line) in the identifying relationship set (double diamond).
- Discriminator / partial key is underlined with a **dashed line**.
- Identifying relationship cardinality is always $1:N$ from identifying entity to weak entity.

---

## 3. Formal Relational Reduction Rules (Topic 3)

1. **Strong Entities**: Table with all simple attributes. Composite attributes flattened; derived attributes omitted.
2. **Weak Entities**: Table with all simple attributes + primary key of identifying entity. Primary key is composite: (identifying PK, partial key).
3. **1:1 Relationships**: Embed primary key of one table into the other as foreign key (prefer the side with total participation to avoid NULLs).
4. **1:N Relationships**: Embed primary key of 1-side entity into the N-side entity table as foreign key.
5. **M:N Relationships**: Create standalone junction table with composite primary key: (PK1, PK2) plus relationship attributes.
6. **Ternary Relationships**: Standalone junction table with composite primary key spanning all participating entity keys. Embedded foreign keys from former binary associations must be stripped.
7. **Multivalued Attributes**: Separate table: (Entity_PK, Attribute_Value).

---

## 4. SQL Patterns & Query Semantics (Topic 3)

### Query Clause Execution Order
1. `FROM` & `JOIN` (Forms Cartesian product and filters join predicates)
2. `WHERE` (Filters tuples before aggregation)
3. `GROUP BY` (Partitions tuples into groups)
4. `HAVING` (Filters aggregated groups)
5. `SELECT` (Evaluates projection expressions and column aliases)
6. `ORDER BY` (Sorts final result set)

### Common Query Constructs
- **Group Aggregation**:
  ```sql
  SELECT dept_name, AVG(salary) AS avg_sal
  FROM instructor
  GROUP BY dept_name
  HAVING AVG(salary) > 50000;
  ```
- **Correlated Subquery (EXISTS)**:
  ```sql
  SELECT S.name
  FROM student S
  WHERE EXISTS (
      SELECT 1 FROM takes T WHERE T.ID = S.ID AND T.course_id = 'CS-101'
  );
  ```
- **Set Difference / Unmatched Rows**:
  ```sql
  SELECT course_id FROM course
  WHERE course_id NOT IN (SELECT course_id FROM section);
  ```
- **Record Insertion from Query**:
  ```sql
  INSERT INTO instructor
  SELECT ID, name, dept_name, 10000
  FROM student
  WHERE tot_cred > 100;
  ```

---

## 5. Storage Management & Record Maintenance (Topic 4)

- **Deletion Techniques**:
  1. Shifting subsequent records: Preserves physical order, but incurs high I/O cost ($O(b)$ rewrites).
  2. Swapping with last record: $O(1)$ writes, but destroys sorted file order.
  3. Free-list pointer chain / deletion flag: $O(1)$ write, preserves ordering, requires space overhead and periodic reorganization/compaction.
- **Primary vs. Secondary Index Distinction**:
  - A primary index can ONLY be defined on an attribute that physically orders the data file.
  - If a data file is sorted on attribute $A$, any index created on attribute $B$ MUST be a secondary index.
