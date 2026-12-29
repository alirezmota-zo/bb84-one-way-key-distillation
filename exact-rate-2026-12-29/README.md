# The optimal one-way key rate of ideal BB84 at low error

**Ali Reza Motavalli** · Independent researcher · [Contact](mailto:armotresearch@gmail.com)

[Paper (PDF)](Paper.pdf) · [LaTeX source](Paper.tex) · [Lean proof archive](LeanProof.zip) · [SHA-256 checksums](SHA256SUMS)

For the ideal measured i.i.d. Bell-diagonal source with equal bit and phase error probabilities (q), this work proves (R(q)=r_1(q)) for (0\le q\le8025649/10^8=0.08025649), with arbitrary randomized forward classical block preprocessing, including a public auxiliary, over every compatible joint Bell law and finite-dimensional purification. Here (r_1) is the optimum independent private-flip rate. The paper does not determine the unrestricted exact rate above this interval. The operational coding theorem is cited outside Lean.

## Reproduction

```sh
shasum -a 256 -c SHA256SUMS
unzip -q LeanProof.zip
cd Lean
python3 -I Verify.py ../clean --jobs 4
```

Read the extracted `Lean/README.md` for compiler and pinned dependencies. The principal theorem is `BB84.Exact.measured_rate` in `src/MeasuredRate.lean`. The 77-module closure has 1,032 theorems and was checked with ordinary Lean axioms only. This source archive includes arithmetic checks and replay evidence.

[Return to the research repository](../README.md) · [Support this research](https://alirezmota-zo.github.io/donate)
