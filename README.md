# One-way key distillation at 13.4% error

**Ali Reza Motavalli**  
Independent researcher

[Read the paper](Paper.pdf) · [LaTeX source](Paper.tex) · [Lean proof archive](https://github.com/alirezmota-zo/bb84-one-way-key-distillation/releases/download/v1/LeanProof.zip) · [SHA-256 checksums](SHA256SUMS)

For the ideal i.i.d. Bell-diagonal reduced source with both marginal error probabilities equal to 67/500, the paper proves a limiting gross one-way rate strictly above 1.84389 × 10⁻²⁷ bits per sifted pair. One sequence of protocols works uniformly over the compatible joint Bell weight and all finite-dimensional purifications.

The proof uses an explicit reflected mixture on blocks of 8,192 sites, a finite entropy certificate and a binary Hankel assignment selected by existence. The assumptions include ideal measurements, private randomness and authenticated forward communication. The result does not address parameter estimation, general correlations between reduced pairs, the cost of authentication or practical performance. The optimal one-way threshold remains open.

## Checking the proof

Download `LeanProof.zip` from [release v1](https://github.com/alirezmota-zo/bb84-one-way-key-distillation/releases/tag/v1) into this directory. Its exact size is 523,836,070 bytes. The archive contains the full Lean source, numerical certificates and offline replay driver. The paper's Appendix A and the archive README explain how to run the build with Lean 4.37.0 and the pinned library versions.

```sh
shasum -a 256 -c SHA256SUMS
unzip -q LeanProof.zip
cd LeanProof
python3 -I -B Replay.py --verify
```

These commands check file identity and module coverage. The full Lean build is a separate step. The operational theorem is `StructuredSource.joint`. The sharper bound on the discarded entropy is `Orbit134.slack`. Both use the same numerical sectors.

## Related work

The paper builds on [Titov's reflected preprocessing family](https://github.com/DTitovAI/physics-commons-research/blob/1b6ca2bf8e7dacfbef4d582bc74be350a97ad83b/pc-250-correlated-noise/proof.md#L5-L22) and the earlier group-translation construction of [Hayashi and Salek, Corollary IV.2](https://arxiv.org/html/2610.03580v1#S4). Section 1 explains the common reduced-source assumptions and numerical comparison.

---

[Voluntary gifts](https://alirezmota-zo.github.io/donate)
