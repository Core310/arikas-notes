# Topic 4: File Organization, Indexing, and Hashing

Reference: Silberschatz Chapters 10 & 11, Lecture Topic 4, Practice HW 3

## Physical Storage Fundamentals
- Block Size: $B$ bytes.
- Record Size: $R$ bytes.
- Blocking Factor ($bfr$): Number of records per block.
  $$bfr = \left\lfloor \frac{B}{R} \right\rfloor$$
- Total Blocks ($b$): Number of blocks required to store $r$ records.
  $$b = \left\lceil \frac{r}{bfr} \right\rceil$$

## File Organization Comparison
1. Heap File (Unordered):
   - Insertion: $O(1)$. Appends to the last block ($1$ block read, $1$ block write).
   - Random Search (Equality): Requires linear scan. Average $\frac{b}{2}$ block transfers if record found; $b$ block transfers if not found.
   - Range Search: Requires scanning all $b$ blocks.
   - Deletion: Requires search + $1$ block write (or mark record as deleted).
2. Sequential File (Ordered):
   - Records sorted by an ordering search key.
   - Random Search (on ordering key): Binary search requires $\lceil \log_2 b \rceil$ block transfers.
   - Range Search: Very efficient. Binary search to start of range, then sequential read.
   - Insertion / Deletion: Costly. Maintaining physical order requires record shifting or overflow pointer buckets.
3. Hashed File:
   - Hash function $h(K)$ maps search key $K$ directly to bucket address.
   - Random Search (on hash key): $1$ to $2$ block transfers.
   - Range Search: Extremely inefficient; requires scanning all buckets.

## Index Structures & Classifications
- Primary Index:
  - Built on a physically ordered data file on the ordering key field (candidate/primary key).
  - Sparse Index: Contains one entry per data block (block anchor).
  - Number of index entries = number of data blocks $b$.
  - Search Cost: $\lceil \log_2 b_i \rceil + 1$ block accesses, where $b_i$ is number of index blocks.
- Clustering Index:
  - Built on a physically ordered data file on a non-key ordering field (where multiple records share the same search key value).
  - Sparse Index: Contains one entry per distinct search key value.
- Secondary Index:
  - Built on an unordered file, or on a non-ordering field of an ordered file.
  - Dense Index: Must contain an entry for every record (or one entry per key pointing to a pointer bucket).
  - Search Cost: $\lceil \log_2 b_{i2} \rceil + 1$ block accesses (or $+ S$ for non-key records).
- Dense vs. Sparse:
  - Dense: Contains an index entry for EVERY search key value in the file.
  - Sparse: Contains index entries for only SOME values (e.g., first record of each block). Sparse index requires data file to be physically sorted on the search key!

## B+ Tree Index Mechanics
- Node Capacity (Order $p$):
  - Internal Nodes: Up to $p$ child pointers and $p - 1$ search keys. Minimum $\lceil p / 2 \rceil$ pointers (except root which has at least $2$ pointers).
  - Leaf Nodes: Up to $p_{leaf} - 1$ key-data pairs and $1$ sibling pointer. Minimum $\lceil (p_{leaf} - 1) / 2 \rceil$ key values.
- Balanced Tree: All leaf nodes are at identical depth.
- Search Cost:
  $$\text{Block Accesses} = h + 1$$
  where $h$ is tree height (number of levels).
- Node Split Rules:
  - A node with $p$ keys splits into two nodes during insert.
  - For leaf nodes: Left node keeps $\lceil p / 2 \rceil$ keys; right node keeps remaining; copy of first key in right node is copied to parent.
  - For internal nodes: Left node keeps $\lceil p / 2 \rceil - 1$ keys; middle key is promoted (moved) to parent; right node keeps remaining.

## Dynamic Hashing (Extendible Hashing)
- Global Depth ($d$): Number of bits of hash value used by directory. Directory size = $2^d$.
- Local Depth ($d_i$): Number of bits used by individual bucket $i$.
- Overflow Resolution:
  - When bucket $i$ overflows:
    - If $d_i < d$: Bucket splits into two buckets, local depth increases $d_i \leftarrow d_i + 1$. Directory size DOES NOT change. Pointers in directory are re-routed.
    - If $d_i = d$: Directory doubles in size ($d \leftarrow d + 1$). The overflowing bucket splits, and local depths become $d_i + 1$.
