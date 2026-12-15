# Topic 1: Introduction to Database Management Systems

Reference: Silberschatz Chapter 1, Lecture Topic 1

## Core Architecture & Schemas
- Three-Schema Architecture (ANSI/SPARC):
  - Physical / Internal Level: Describes physical storage structures, record layouts, access paths.
  - Logical / Conceptual Level: Describes database structure, entities, relationships, constraints for the entire enterprise without physical details.
  - External / View Level: Describes customized views for specific user groups; hides rest of database.
- Data Independence:
  - Physical Data Independence: Capacity to change internal schema (indexing, storage) without altering conceptual schema.
  - Logical Data Independence: Capacity to change conceptual schema (adding entity/attribute) without altering external views or application programs.

## DBMS Components & Roles
- Storage Manager: Buffer manager, file manager, authorization and integrity manager, transaction manager.
- Query Processor: DDL interpreter, DML compiler, query evaluation engine, query optimizer.
- Database Administrator (DBA): Schema definition, storage structure and access method definition, schema and physical organization modification, granting authorization, routine maintenance.
- End Users: Naive users (canned transactions), sophisticated users (analysts writing ad-hoc SQL), application programmers.
