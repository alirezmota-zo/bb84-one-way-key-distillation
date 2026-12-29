# The optimal one-way key rate of ideal BB84 at low error — revised 9.22% interval

**Ali Reza Motavalli** · Independent researcher · [Contact](mailto:armotresearch@gmail.com)

[Paper (PDF)](Paper.pdf) · [LaTeX source](Paper.tex) · [Full Lean proof archive](LeanProof.zip) · [SHA-256 checksums](SHA256SUMS)

For the ideal measured i.i.d. Bell-diagonal model with equal bit and phase error probabilities $q$, the exact gross one-way asymptotic secret-key rate per sifted raw-key bit equals the optimum independent private-flip rate $r_1(q)$ for $0\le q\le461/5000=0.0922$. Arbitrary randomized classical forward block preprocessing, including finite public and private auxiliary labels, is covered for every compatible joint Bell law and finite-dimensional purification. The unrestricted exact rate curve above this interval remains open. The operational source coding theorem and its reduction are cited externally.

## Reproduction

```sh
shasum -a 256 -c SHA256SUMS
unzip -q LeanProof.zip
cd Lean
python3 -I Verify.py ../clean-922 --jobs 6
```

Use the pinned Lean 4.37.0 and Mathlib revisions listed in `Lean/Packages.txt`, and read `Lean/README.md` for setup. The principal unconditional root is `BB84.Exact.Full.measured_full` in `src/FullFinal.lean`. The clean 193-module build verified 109 selected endpoints, 3,079 distinct declarations, 2,522 theorems and 65,211 reachable constants in a fresh kernel, using only `propext`, `Classical.choice` and `Quot.sound`. The archive includes the literal sources, checks, pins and replay evidence. No numerical checker is an assumption of the main Lean theorem.

[Earlier version (8.025649%)](https://github.com/alirezmota-zo/bb84-one-way-key-distillation/tree/67688da21ce38c7693e87610078e00fdca62cac6/exact-rate-2026-12-29) · [Return to research repository](../README.md) · [Support this research](https://alirezmota-zo.github.io/donate)
