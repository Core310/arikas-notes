# Topic 2: Entity-Relationship (ER) Model

Reference: Silberschatz Chapter 6, Lecture Topic 2, Dr. Le Gruenwald Course Rubrics

## ER Construct Formalisms
- Entity Sets: Strong entity (single rectangle), Weak entity (double rectangle).
- Attributes: Simple, composite, single-valued, multivalued (double oval), derived (dashed oval).
- Primary Key: Solid underline. Partial key / discriminator (weak entity): Dashed underline.
- Relationship Sets: Association among entities (single diamond). Identifying relationship for weak entity (double diamond).

## Cardinality & Participation Constraints
- Binary Relationships:
  - 1:1 (One-to-One): Arrows to both entity sets.
  - 1:N (One-to-Many): Arrow to 1-side entity set, line to N-side.
  - M:N (Many-to-Many): Lines to both entity sets.
- Participation:
  - Total Participation (Existence Dependency): Double line connecting entity set to relationship set. Every instance must participate.
  - Partial Participation: Single line connecting entity set to relationship set.
- Arrow Semantics (Silberschatz):
  - Directed edge (arrow) indicates that each combination of other participants is associated with AT MOST ONE entity of the target set.
  - Undirected edge (line) indicates association with ANY number of entities.

## N-ary and Ternary Relationships
- Multi-Entity Binding: When an event, transaction, or action connects 3 entities simultaneously, a single ternary relationship set must be used.
- Binary Decomposition Fallacy: Decomposing a ternary relationship into pairwise binary relationships causes irreversible information loss (loss of specific participant binding).
- Example: Librarian organizing Event with Equipment requires Ternary Relationship (Librarian, Event, Equipment). Pairwise binary loses which librarian used which equipment for which event.

## Weak Entities
- Definition: An entity set that does not have sufficient attributes to form a primary key.
- Requirements:
  - Must participate in an identifying relationship set (double diamond) with an owner/identifying entity set.
  - Must have total participation in the identifying relationship.
  - Cardinality from owner to weak entity is 1:N (or 1:1).
  - Primary key of weak entity is formed by: (Primary key of identifying entity + Partial key / Discriminator of weak entity).

## Specialization & Generalization Hierarchies (ISA)
- Disjointness Constraint:
  - Disjoint (d): An entity instance can belong to at most one subclass.
  - Overlapping (o): An entity instance can belong to multiple subclasses simultaneously.
- Completeness Constraint:
  - Total Specialization (double line): Every superclass instance must belong to at least one subclass.
  - Partial Specialization (single line): A superclass instance can exist without belonging to any subclass.
- TA Deduction Safeguard: Never default to total specialization unless explicitly mandated in problem requirements. Default to partial specialization.
