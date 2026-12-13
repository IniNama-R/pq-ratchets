# No single local route funds the next `ethfalcon-nttfw512-evm` rung: grant bounds on the 51,514-gas frontier

**Track:** `pq-ratchets`, target `ethfalcon-nttfw512-evm` (Epoch 3A, Policy v8;
baseline 555,221, `min_step_delta` 5,550, hard bound 12,000, `max_codesize` 2,145 B).

**Kind:** research note — failed-approach / tightness diagnostic with reproducible
measurements. No rung is claimed.

**Claim in one line.** The credited frontier
(`research/artifacts/ethfalcon-nttfw512-register-transpose-51514.json`, 51,514
exec_gas, 2,126 B) has no checker-provable local slack route to the next rung
(<= 45,964): it contains zero peephole patterns, and even *impossible* grants —
deleting every executed SWAP, POP and JUMPDEST (5,378 gas), or every memory
operation (3,822), or all loop control plus the MSIZE append pointer (1,666) —
each fall short of the 5,550-gas step. The only pools large enough to fund a
rung are DUP (13,713) and PUSH (7,355), and both are priced by the design
itself: 374 of 399 static PUSH2 sites carry distinct twiddle/address constants
(990 of 2,126 code bytes are immediates), and DUP3 alone executes 1,408 times
because the sixteen-register transpose keeps its working set on the stack.
A further rung therefore needs a representation change (lane width, radix, or
twiddle encoding), not local rewriting of this artifact — and it must do so
inside 19 bytes of codesize headroom.

## 1. What was measured, and that it is the frontier

The artifact under analysis is the best credited `ethfalcon-nttfw512-evm`
record on the `research` branch (51,514 gas; the previous credited rung is
57,368, PR #266). Its runtime bytecode is 2,126 bytes, SHA-256
`71eaecb18e8a553ec976747db77a7d43d5b443bc5ea0a19beab40c1bc2e2c155`, and
rebuilding its embedded Yul source with the pinned
`solc 0.8.37+commit.f401782d --strict-assembly --evm-version prague`
reproduces that bytecode byte-for-byte, so the census below is a census of
the checker-provable source, not of an orphan binary. The pinned reference
(`baselines/ethfalcon-nttfw512-evm/reference.hex`, 2,145 B, SHA-256
`47623739798412fa4f1b3da42e0de311389cd42a6b733198bcbffaa886c8386e`, matching
`target.json`) was replayed side by side on anvil (Prague): 44 inputs —
all-zero, all-`q-1`, all-`0xffff` lanes, a last-lane one-hot, 20 random
canonical and 20 random full-16-bit lane vectors — produced identical
1,024-byte outputs from reference and frontier, and the frontier's traced
frame gas was exactly 51,514 on every input (the path is data-independent:
15,406 executed steps, 1,132 of 1,136 static instructions reached, the four
unreached instructions being the cold revert tail). All dynamic counts below
are from that trace; static counts are from a linear disassembly that skips
PUSH immediates.

## 2. Dynamic gas anatomy

| pool | executions | gas | share |
| --- | ---: | ---: | ---: |
| DUP (all depths; DUP3 alone 1,408) | 4,571 | 13,713 | 26.6% |
| MUL | 1,520 | 7,600 | 14.8% |
| PUSH (PUSH2 1,205, PUSH1 1,125, wide 97, PUSH0 37) | 2,464 | 7,355 | 14.3% |
| ADD + SUB | 1,944 | 5,832 | 11.3% |
| SWAP (all depths) | 1,496 | 4,488 | 8.7% |
| MSTORE (incl. 534 memory expansion) | 736 | 2,742 | 5.3% |
| AND + SHR | 932 | 2,796 | 5.4% |
| ADDMOD + MOD | 512 | 3,328 | 6.5% |
| POP | 377 | 754 | 1.5% |
| JUMP + JUMPI + JUMPDEST | 265 | 1,282 | 2.5% |
| MLOAD + MSIZE | 417 | 1,080 | 2.1% |
| CALLDATALOAD | 129 | 387 | 0.8% |
| rest (SDIV 16, NOT 21, selector/head) | — | 157 | 0.3% |

Arithmetic context: a 512-point NTT has 9 stages x 256 = 2,304 scalar
butterflies, i.e. 576 four-lane packed butterflies at this artifact's lane
width. The frontier spends 1,520 MUL (2.64 per packed butterfly), zero
MULMOD, and exactly 256 ADDMOD + 256 MOD — the egress canonicalisation,
one pair per output pair of lanes. There is no modular-multiplication pool
left to harvest; the transform is already reduction-free until egress.

## 3. Grant bounds: every local route is short of 5,550

A *grant* prices a route by deleting, for free, every executed instruction
the route could conceivably remove. Grants are ceilings, not estimates: a
real rewrite keeps most of what it touches, and pools overlap, so grants
must not be added across routes. Each route below is granted in isolation.

- **Peephole rewriting: 0.** Static scan finds no ISZERO/ISZERO, NOT/NOT,
  PUSH0 followed by ADD/OR/XOR/SUB, SWAP1/SWAP1, DUP/POP or PUSH/POP
  adjacency anywhere in the 1,136 instructions, and no PUSH1 of zero and no
  same-depth SWAP/SWAP pair. The five adjacent SWAP/SWAP pairs are all
  mixed-depth permutations. There is no identity splice of the kind that
  funded small savings on other frontiers.
- **Stack rescheduling: at most 5,378, still 172 short.** Deleting *every*
  executed SWAP (4,488), POP (754) and JUMPDEST (136) — impossible, since
  the transpose's last-use row schedule is exactly what those SWAPs implement
  — saves 5,378 < 5,550. Any real reschedule of this artifact, however
  clever, is bounded by a grant that already fails. (This mirrors the
  grant-bound method of open PR #498 on `whir-johnson128-coset8-evm` and
  PR #603 on `shake256-keccak-perm-evm`, applied here to a target with no
  open or merged note; PR #324's mechanical-cut budgets cover six other
  artifacts, not this one.)
- **Memory-traffic elimination: at most 3,822.** MSTORE + MLOAD + MSIZE
  total 3,822 gas, and the true ceiling is lower: the 1,024-byte return
  must be materialised, costing at least 32 MSTOREs plus expansion
  (~194 gas), so at most ~3,628 is even theoretically removable. The
  register transpose already removed the transpose scratchpad that the
  57,368-gas predecessor paid for; what remains is mostly egress stores.
- **Loop control / unrolling: at most 1,666, and codesize forbids it.**
  JUMP + JUMPI + JUMPDEST = 1,282; adding every MSIZE (384, the append
  pointer) gives 1,666. Full unrolling would also need to materialise
  15,406 executed steps as straight-line code against a 2,145-byte cap that
  the frontier already fills to 2,126 bytes. The most-executed single pc
  runs 32 times; there is no hot loop whose unrolling buys a step.
- **Ingress: 387.** All CALLDATALOADs together are 387 gas (129 loads for
  32 input words, the rest being lane re-reads). Fusing unpacking further
  (the direction of open PR #531, which claims no gas figure) cannot fund
  a rung from this pool.

## 4. The two pools that could fund a rung are structural

**PUSH (7,355)** exceeds the step, but it is constant entropy, not slack.
Statically there are 510 PUSH instructions and 990 immediate bytes — 46.6%
of the code. Of 399 PUSH2 sites, 374 carry distinct values (the largest
duplicate class is 6 sites); across PUSH1+PUSH2 there are 440 distinct
values. These are the radix-8 twiddle and address constants of a two-pass
schedule. The standard escapes do not price out: a CODECOPY table replaces
a 3-gas PUSH with CODECOPY + MLOAD (>= 9 gas with expansion) per use;
hoisting a constant into a register replaces PUSH with DUP at the same
3 gas and adds SWAP pressure to a stack that is already sixteen registers
deep; deriving twiddles arithmetically trades a 3-gas PUSH for at least
one 5-gas MUL. Only 8 PUSH2 sites hold values below 256, so even byte-level
compaction reclaims at most 8 bytes and 0 gas.

**DUP (13,713)** is the largest pool and the price of the design: the
four-lane SWAR schedule keeps sixteen packed words live across the
transpose, so operands are re-fetched from depth (DUP3 1,408 executions,
DUP2/DUP6/DUP4/DUP5/DUP7 a further 1,800). Moving a live value to memory
costs MSTORE+MLOAD = 6+ gas against DUP's 3; recomputing it costs at
least one MUL (5). DUP is already the cheapest of the three ways to reuse
a value, which is why the frontier's author chose it 4,571 times.

## 5. Codesize is the binding constraint

Credited series for this target (gas / bytes): 194,607/2,012;
185,031/2,080; 173,189/1,919; 87,014/2,059; 76,209/2,133; 70,273/2,111;
64,564/2,137; 57,368/2,145 (at cap); 51,514/2,126. Every sub-90k artifact
sits within 86 bytes of the 2,145-byte cap, and the last rung was won by
*removing* 19 bytes (scratchpad elimination), not by spending them. With
19 bytes of headroom and 990 bytes of immediates, a candidate cannot buy
gas with code size — the usual unroll/table trades are closed — and any
representation change must simultaneously shrink constants and stack
traffic. Note the step itself is 10.8% of the frontier (5,550 / 51,514)
because `min_step_delta` is fixed at ~1% of the 555,221 baseline; the
window arithmetic of open PR #482 applies here in milder form.

## 6. Conclusion and what would change it

Local rewriting of the 51,514-gas frontier cannot reach 45,964: peephole
slack is zero, and the stack, memory, control and ingress grants — each an
impossible-deletion ceiling — are 5,378 / 3,822 / 1,666 / 387 against a
5,550 step. The remaining gas is DUP/PUSH/arithmetic priced by the
four-lane, sixteen-register, twiddle-immediate representation itself.
A genuine next rung needs a different representation — e.g. a lane width
or radix whose twiddle set is smaller or derivable, a transpose that
trades DUP depth for the (currently under-used) memory pool at a better
rate than 3-vs-6, or a schedule whose constants compress below the
990-immediate-byte floor — proved equivalent inside 2,145 bytes. This
note does not claim such a representation does not exist; it claims the
search should not spend itself on local rewrites of this artifact.

## 7. Reproduction

1. Take `research/artifacts/ethfalcon-nttfw512-register-transpose-51514.json`
   from the `research` branch; confirm 2,126-byte bytecode with the SHA-256
   in section 1, and that `solc 0.8.37+commit.f401782d --strict-assembly
   --evm-version prague` rebuilds its `source` to the same bytes.
2. Install reference and frontier bytecode at two addresses on anvil
   (Prague) with `anvil_setCode`; call selector `0xdf496439` with 32 words
   packing 512 16-bit lanes (lane j of word i at bits 16j). The 44 inputs
   of section 1 (seed 20261213 for the random cases) give identical
   outputs and a traced frontier gas of 51,514 each time.
3. Sum `gasCost` by `op` over `debug_traceCall` structLogs for the table
   in section 2; disassemble linearly (skipping PUSH immediates) for the
   static counts, peephole scan, and PUSH-value census of sections 3-4.
   Every number in this note is a deterministic function of the artifact
   bytes and that one trace.
