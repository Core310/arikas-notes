# Topic 3: Relational Model, Reduction Rules, and SQL

Reference: Silberschatz Chapters 2, 3, 4, 5, 7, Lecture Topic 3, Practice HW 2

## Formal Relational Reduction Rules (Silberschatz)
1. Strong Entity Set:
   - Create a table with all simple attributes. Composite attributes are flattened into component simple attributes. Derived attributes are omitted.
2. Weak Entity Set:
   - Create a table containing all simple attributes of the weak entity PLUS the primary key of the identifying entity set.
   - Primary Key = (Primary Key of identifying entity, Partial Key / Discriminator of weak entity).
   - Foreign Key references identifying entity with ON DELETE CASCADE.
3. 1:1 Binary Relationship Set:
   - Option A (Embedded FK): Add primary key of one entity as foreign key in the other table. Prefer adding to the entity set with total participation to prevent NULL values.
   - Option B (Junction Table): Create standalone table with composite primary key, used if both sides are partial.
4. 1:N Binary Relationship Set:
   - Embed primary key of the 1-side entity set as a foreign key in the table of the N-side entity set.
5. M:N Binary Relationship Set:
   - Create a standalone associative junction table.
   - Attributes: Primary keys of both participating entity sets plus descriptive attributes of the relationship.
   - Primary Key: Composite key composed of primary keys of both participating entities: (PK1, PK2).
6. Ternary / N-ary Relationship Set:
   - Create a standalone junction table with primary keys of all participating entity sets plus relationship attributes.
   - Primary Key: Spans participating entity primary keys (adjusted if cardinality constraints dictate at most one).
   - Stripping Rule: Strip any embedded foreign keys from participating entity tables that represented former binary relationships.
7. Multivalued Attribute:
   - Create a separate table with primary key of the entity set and the multivalued attribute value: (Entity_PK, Attribute_Value).
8. Specialization / Generalization Hierarchies:
   - Approach 1 (General): Superclass table with all shared attributes + separate table for each subclass containing subclass-specific attributes and the superclass primary key (acting as PK and FK).
   - Approach 2 (Single Relation): One consolidated table containing all superclass and subclass attributes plus a type indicator (best for disjoint, total specialization).
   - Approach 3 (Leaf Relations Only): Relations for subclasses only, each containing duplicated superclass attributes. Only valid if specialization is total and disjoint.

## SQL Syntax Patterns & Semantics
- Query Evaluation Order:
  1. FROM (Cross join / table joins)
  2. WHERE (Row-level predicate filtering)
  3. GROUP BY (Aggregation grouping)
  4. HAVING (Group-level aggregate filtering)
  5. SELECT (Projection and scalar expressions)
  6. ORDER BY (Sorting results)
- Subquery Predicates:
  - `EXISTS (SELECT * FROM ... WHERE ...)`: Returns true if subquery result is non-empty (correlated).
  - `IN / NOT IN`: Membership check against subquery result set.
  - `> ALL / > SOME`: Quantified comparison against all or at least one value.
- Outer Joins:
  - `LEFT OUTER JOIN`: Keeps all rows from left table; fills missing right columns with NULL.
  - `RIGHT OUTER JOIN`: Keeps all rows from right table; fills missing left columns with NULL.
  - `FULL OUTER JOIN`: Keeps all rows from both tables; fills non-matching sides with NULL.
- Integrity Constraints:
  - `PRIMARY KEY (col1, col2)`
  - `FOREIGN KEY (col) REFERENCES Parent(col) ON DELETE CASCADE ON UPDATE CASCADE`
  - `CHECK (condition)`
  - `NOT NULL`
  - `UNIQUE (col)`
