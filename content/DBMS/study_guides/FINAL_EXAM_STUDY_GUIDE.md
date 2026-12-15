# CS/DSAI-4513 Final Exam Context & Master Study Guide

Course: CS/DSAI-4513 Database Management Systems (Section 001, Fall 2026)
Instructor: Dr. Le Gruenwald
Official Notice: Final Exam Information (posted Nov 30, 2026)

## 1. Exam Logistics & Strict Rules
- Date & Time: Thursday, December 10, 2026, 6:00 PM to 8:00 PM CST (120 minutes, hard close at 8:00 PM CST).
- Weight: 200 points (20% of final course grade).
- Format: All questions are given on Canvas and answered directly online on Canvas (no file upload option, no email/late acceptance).
- Materials Policy: Open Book and Open Note Exam.
- Academic Integrity: Strictly individual work; NO collaboration and NO generative AI tools (ChatGPT, Gemini, Claude, Copilot, etc.) on any exam question.
- Time Management Advice (from Dr. Gruenwald's Midterm Advice): allocate time proportionally to question point values, and answer every question for partial credit rather than leaving blanks.

## 2. Exact Topic Coverage Matrix (8 Topics)
Covered on Final Exam: Topics 1--6 and Topics 8--9.
Explicitly Excluded:
- Topic 5: Tuple Relational Calculus (TRC) and Domain Relational Calculus (DRC) (Slides 45--62).
- Topic 7: Application Development (Ch. 7/9 non-security sections).
- Topic 10: Transaction Management and Database Recovery (Ch. 17, 19).

Topic-by-Topic Inventory:
- Topic 1 (Intro to DBMS, Ch. 1): [[DBMS/study_guides/TOPIC_1_INTRO_DBMS|Topic 1: Intro to DBMS]] | [Slides](../slides/Lecture_Topic_1-Intro_to_DBMS-CS4513.pdf)
- Topic 2 (ER Model, Ch. 6): [[DBMS/study_guides/TOPIC_2_ER_MODELING|Topic 2: ER Modeling]] | [Slides](../slides/Lecture_Topic_2-ER_model-CS4513.pdf) | Practice: PHW1
- Topic 3 (Relational Model & SQL, Ch. 2, 3, 4, 5, 7): [[DBMS/study_guides/TOPIC_3_RELATIONAL_MODEL_AND_SQL|Topic 3: Relational Model and SQL]] | [Slides Part 1](../slides/Lecture_Topic_3-Part_1_(Relational_Model)-CS4513.pdf) & [Part 2](../slides/Lecture_Topic_3-Part_2_(SQL)-CS4513.pdf) | Practice: PHW1, PHW2
- Topic 4 (File Org, Indexing, Hashing, Ch. 13--14 / syllabus Ch. 10--11): [[DBMS/study_guides/TOPIC_4_STORAGE_INDEXING_HASHING|Topic 4: Storage, Indexing, and Hashing]] | [Slides](../slides/Lecture_Topic_4-File_Organization_Indexing_Hashing-CS4513.pdf) | Practice: PHW2, PHW3
- Topic 5 (Relational Algebra Only, Ch. 2 & 3 Note 3.1): [[DBMS/study_guides/TOPIC_5_RELATIONAL_ALGEBRA|Topic 5: Relational Algebra]] | [Slides](../slides/Lecture_Topic_5-Formal_Relational_Query_Languages-CS4513.pdf) (Slides 1--44, 63; TRC/DRC excluded) | Practice: PHW4, HW4
- Topic 6 (FDs & Normalization, Ch. 7 / syllabus Ch. 8): [[DBMS/study_guides/TOPIC_6_FDS_AND_NORMALIZATION|Topic 6: FDs and Normalization]] | [Slides](../slides/Lecture_Topic_6-Functional_Dependencies_and_Normalization-CS4513.pdf) | Practice: PHW5, HW4
- Topic 8 (Query Processing & Optimization, Ch. 15--16 + Ch. 12.3): [[DBMS/study_guides/TOPIC_8_QUERY_PROCESSING_AND_OPT|Topic 8: Query Processing and Optimization]] | [Slides](../slides/Lecture_Topic_8-Query_Processing_and_Optimization-CS4513.pdf)
- Topic 9 (Information Security & Privacy, Silberschatz Ch. 9 + Elmasri Ch. 24 + Baase Ch. 2): [[DBMS/study_guides/TOPIC_9_SECURITY_AND_PRIVACY|Topic 9: Security and Privacy]] | [Slides](../slides/Lecture_Topic_9-Information_Security_and_Privacy-CS4513.pdf)

## 3. Common Exam and Grading Pitfalls
- SQL formatting: write SQL as one clean block per table or per query with blank lines separating blocks.
- Required queries: never leave required SQL queries commented out.
- ER Modeling: use ternary relationships whenever 3 entities participate simultaneously; default ISA specialization to partial unless total is explicitly mandated; weak entity needs double line, double diamond, and dashed discriminator.
- Relational Reduction: strip old binary foreign keys when upgrading to a ternary junction table.
- Indexing: a primary (clustered) index requires the data file to be physically sorted on that index's search key; any index on another attribute of a sorted file must be secondary.
- Written justifications: always show formulas, step-by-step derivations, and justifications in typed exam answers.

## 4. High-Yield Cross-Topic Formulas & Rules
- File & Block Math (Topic 4): $bfr = \lfloor B / R \rfloor$, $b = \lceil r / bfr \rceil$, sequential search $\lceil \log_2 b \rceil$, extendible hash splits double directory only when $d_i = d$.
- Relational Algebra Traps (Topic 5): project out shared `dept_name` before joining `course` with `student`; SQL `SELECT` = $\Pi$ and SQL `WHERE` = $\sigma$; SQL uses multiset (bag) RA by default.
- Normalization & FDs (Topic 6): lossless binary join iff $(R_1 \cap R_2) \to R_1 \in F^+$ or $(R_1 \cap R_2) \to R_2 \in F^+$; 3NF preserves lossless join AND dependencies; BCNF guarantees lossless join but may lose dependencies.
- Query Processing & Optimization (Topic 8, exact slide formulas): 12 equivalence rules (push selections/projections early; selection one-sided pushdown works for $-$ and $\cap$, NOT $\cup$); join cardinality estimate = $\frac{n_r n_s}{\max(V(A, r), V(A, s))}$; nested-loop worst case = $n_r b_s + b_r$ transfers + $n_r + b_r$ seeks (smaller relation as inner if it fits in memory -> $b_r + b_s$ transfers + $2$ seeks); block nested-loop slide worst case (1 block/rel) = $b_r b_s + b_r$ transfers + $2 b_r$ seeks (best case $b_r + b_s$ transfers + $2$ seeks); merge-join (sorted equijoin/natural join) = $b_r + b_s$ transfers + $\lceil b_r / b_b \rceil + \lceil b_s / b_b \rceil$ seeks; Ch. 12.3 magnetic disks (sector = smallest R/W unit ~512B; cylinder $i$ = $i$-th track across all platters; disk controller checksums + bad-sector remapping).
- Security & Privacy (Topic 9, exact slide coverage): 3 threats (integrity, availability, confidentiality); 4 countermeasures (access control, inference control for statistical DBs, flow control / covert channels, encryption); 4 DBA actions (account creation = whole DBMS, grant/revoke = DAC, security level assignment = MAC); Access Matrix $M(i,j)$; SQL `GRANT`/`REVOKE` + `WITH GRANT OPTION` cascading revoke + views + RBAC role inheritance; Bell-LaPadula MAC ($\text{TS} \ge \text{S} \ge \text{C} \ge \text{U}$: simple security no read up $\text{class}(S) \ge \text{class}(O)$, $*$-property no write down $\text{class}(S) \le \text{class}(O)$) & multilevel schema $R(A_1, C_1, \dots, A_n, C_n, TC)$; 3 SQL injection types (SQL manipulation, code injection, function call injection) defended by `PreparedStatement`; Baase privacy (3 aspects: intrusion, info control, surveillance; 5 threat categories; 7 data collection principles; HIPAA & Privacy Act; security is a building block for privacy).
