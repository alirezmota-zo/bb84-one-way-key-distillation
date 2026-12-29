# Fixed Hamming weights and the one-way positivity threshold for ideal BB84

Ali Reza Motavalli · 29 December 2026

- [Paper](Paper.pdf), [LaTeX](Paper.tex)
- [Lean proof archive](LeanProof.zip), [SHA-256 manifest](SHA256SUMS)

Theorem 1 proves uniform positive gross one-way key rate for the ideal measured i.i.d. Bell-diagonal source throughout the strict region (1−2e)² + (1−2p)² > 1, where e and p are the marginal error bounds below 1/2. The symmetric positivity threshold follows by combining the achievability theorem with the established external upper bound. Exact rate optimization, general reduced-source correlations and practical device security are not established by this formal theorem.

## Reproduction

```sh
shasum -a 256 -c SHA256SUMS
unzip -q LeanProof.zip
cd Lean
python3 -I -B Verify.py ../lean-rebuild --jobs 3
```

The verifier requires Lean 4.37.0 and matching prebuilt dependency checkouts at the pinned Git revisions in `Packages.txt`; set `LEAN` and `PACKAGES` accordingly. Read the extracted `Lean/README.md` before running. The two principal roots are `src/PositiveRate.lean` and `src/PositiveDiameter.lean`. The evidence includes formal statements and kernel-replay reports. The 155-module source closure uses only the standard Lean axioms `propext`, `Classical.choice` and `Quot.sound`.

[Return to the research repository](../README.md) · [Voluntary support](https://alirezmota-zo.github.io/donate)
