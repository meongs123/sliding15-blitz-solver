# sliding15 — exact optimal 15-puzzle solver

[![make.fun · u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012](https://make.fun/badge/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012.svg)](https://make.fun/bounty/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012)
[![rank](https://make.fun/badge/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012/meongs123/sliding15-blitz-solver/rank.svg)](https://make.fun/bounty/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012)
[![reward](https://make.fun/badge/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012/meongs123/sliding15-blitz-solver/reward.svg)](https://make.fun/bounty/u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-sliding-15-puzzle-blitz-fastest-solver-15911012)

Complete, fast, exact optimal-move solver for 15-puzzle boards.
Python 3, standard library only (`sys`, `os`, `lzma`, `binascii`, `struct`),
single file `main.py` (~976 KB, tables embedded).

## Search
- **A\*** over the full 16-tile state space, exact optimal.
- 256 integer-f bucket queue (f values 0–255 cover all reachable f;
  optimal solutions are ≤ 80 moves). Each bucket list is sorted
  ascending by g and popped from the end, so the deepest node (largest g)
  expands first within equal f.
- **prev-blank skip:** the blank is never moved back into the cell it just
  left (removes trivial 2-cycles).
- **best-dict generation filter:** a state (64-bit packed code, 4 bits/cell)
  is enqueued only if its g beats every g recorded for it; stale (higher-g)
  pop copies are discarded. The filter is evaluated as soon as the successor
  code is known — before its 9 key/table/WD updates — so rejected successors
  do not pay that work. This permits reopens, which the admissible-but-
  *inconsistent* heuristic requires, without losing optimality: buckets are
  drained in non-decreasing f order and the goal test (`Manhattan = 0`)
  happens on pop, so the first goal expanded is optimal.
- **minf tracking:** when the current bucket empties, f jumps to the
  smallest f among pending entries.
- No per-node board re-scan: state, 9 pattern keys, Manhattan total, and
  both WD keys are updated incrementally per move from precomputed deltas.

## Heuristic
`h = max(h_spatial, h_transpose, h_contig, h_WD)`

- **Three disjoint additive blank-aware PDB partitions** of the 15 tiles,
  each partition = 3 groups of 5 tiles:
  - spatial: `{1,2,5,6,9} {3,4,7,8,12} {10,11,13,14,15}`
  - transpose: `{1,2,3,5,6} {9,10,13,14,15} {4,7,8,11,12}`
  - contiguous: `{1,2,3,4,5} {6,7,8,9,10} {11,12,13,14,15}`
- **WD:** classic 2D row + column walking distance.

## Table encoding
- **9 group tables**, one per group: 4 blank-row regions × 16^5
  tile-position keys = **4,194,304 bytes** each.
  Key = `r·1048576 + p0 + 16·p1 + 256·p2 + 4096·p3 + 65536·p4`
  (r = blank row 0–3; p_j = position of the j-th tile in the group).
  Stored byte = `floor((PDB_r − M_g)/2)` where `PDB_r` = min over the 4
  blank cells of row r of the exact blank-aware disjoint PDB value for the
  group, and `M_g` = the group's tile Manhattan sum.
- **WD records:** 24,964 × (uint64 key, uint8 distance) = 224,676 bytes,
  appended after the 9 tables. Row key packs the blank row plus the base-5
  distribution of the 15 tiles' goal rows over the 4 board rows; column key
  analogous. `h_WD = WD[rkey] + WD[ckey]`.
- Per partition: `h_p = M + 2·(sum of its 3 group bytes)` where M is the
  total 15-tile Manhattan distance.

All tables are embedded in `main.py` as `PAYLOAD_B64`: 37,973,412 raw bytes
lzma-compressed (dict 4 MiB, preset 9 | EXTREME) then base64-encoded
(964,520 B of text). Decoding uses `binascii.a2b_base64`, chosen because
`base64.b85decode` is Python-level and cost ~0.1 s of startup. At import
the lzma stream is decompressed and the tables are memoryview slices of the
buffer, with no copies.

## Admissibility
- `PDB_r ≡ M_g (mod 2)` (every slide changes the group's Manhattan sum by
  ±1, so any solution length has the same parity), hence the floor is exact
  and `h_p = M + Σ_g (PDB_r − M_g) = Σ_g PDB_r` = the exact disjoint PDB
  value of the partition under the blank-row abstraction.
- Cost partitioning: each real slide moves exactly one tile of exactly one
  group and is a legal abstract move there; the blank-row abstraction
  additionally relaxes the blank, so `Σ_g PDB_r ≤` true remaining cost.
- WD row + column sum is admissible (standard 2D-WD argument); the max of
  admissible heuristics is admissible. Not consistent → the
  best-dict/reopen mechanism above preserves exactness.

## Usage
```
python3 entry/main.py            # all /input/*.in -> /output/<id>.out
python3 entry/main.py <id>       # /input/<id>.in -> /output/<id>.out
python3 entry/main.py --selftest # sample=9, solved=0, determinism
```
Board integers are read in chunks of 16; one optimal-move count per line,
trailing newline.

## Sizes and verification
- entry/ ≈ 981.5 KB total (main.py 976,073 B; cap 1,048,576 B).
- Verified: all 7 kit examples match `kit/examples/reference/` exactly;
  practice files (incl. p5-longest) wall at 0.45–0.56 s/file including
  interpreter startup (startup alone ~0.19 s, mostly lzma decompression of
  the 38 MB tables).
