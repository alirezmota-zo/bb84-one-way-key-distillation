# One-way key distillation for ideal BB84

**Ali Reza Motavalli** · Independent researcher · [Contact](mailto:armotresearch@gmail.com) · [Support this research](https://alirezmota-zo.github.io/donate)

## 29 December 2026 — Exact low-error one-way rate extended through 9.22%

[Read the revised paper](exact-rate-922-2026-12-29/Paper.pdf) · [LaTeX source](exact-rate-922-2026-12-29/Paper.tex) · [Lean proof archive](exact-rate-922-2026-12-29/LeanProof.zip) · [SHA-256 checksums](exact-rate-922-2026-12-29/SHA256SUMS) · [Reproduction instructions](exact-rate-922-2026-12-29/README.md)

For the ideal measured i.i.d. Bell-diagonal model with equal bit and phase error probabilities, the exact optimal gross one-way asymptotic rate per sifted bit is the optimized independent private-flip rate for every \(0\le q\le461/5000=0.0922\). This covers arbitrary randomized forward classical block preprocessing, including finite public/private auxiliaries, uniformly over the compatible joint Bell laws and finite-dimensional purifications. The entire higher-error rate curve remains open.

The principal Lean theorem `BB84.Exact.Full.measured_full` verifies the attained finite optimum at every block length, the regularized value and normalized-score convergence. The final pinned closure comprises 193 modules and 2,522 theorems; an independent fresh kernel replay used only ordinary Lean axioms. Operational source coding and the reduction are cited mathematical inputs outside Lean. This is a scoped mathematical theorem, not a practical security or finite-key claim. The earlier 8.025649% release below is preserved.

## 29 December 2026 — Earlier version: The optimal one-way key rate of ideal BB84 at low error

[Read the paper](exact-rate-2026-12-29/Paper.pdf) · [LaTeX source](exact-rate-2026-12-29/Paper.tex) · [Lean proof archive](exact-rate-2026-12-29/LeanProof.zip) · [SHA-256 checksums](exact-rate-2026-12-29/SHA256SUMS)

For the ideal measured i.i.d. Bell-diagonal source with equal bit and phase error probabilities, the paper determines the exact optimal gross one-way asymptotic key rate per sifted bit for every (0\le q\le 0.08025649), including arbitrary randomized forward classical block preprocessing with a public auxiliary. Independent private flips attain the optimum in this interval. Above it the unrestricted exact rate curve remains open.

The mathematical measured-source entropy optimization and regularized limit are formalized in Lean 4.37.0 (77 modules, 1,032 theorems, standard axioms only); the operational source coding theorem is an established external input. See [reproduction instructions](exact-rate-2026-12-29/README.md). No device-level, finite-key or nonproduct security claim is made.

## 29 December 2026 — Fixed Hamming weights and the one-way positivity threshold for ideal BB84

[Read the paper](threshold-2026-12-29/Paper.pdf) · [LaTeX source](threshold-2026-12-29/Paper.tex) · [Lean proof archive](threshold-2026-12-29/LeanProof.zip) · [SHA-256 checksums](threshold-2026-12-29/SHA256SUMS)

For the ideal measured i.i.d. Bell-diagonal source, the paper proves a positive gross one-way asymptotic key rate per sifted bit when the bit and phase error bounds satisfy

\((1-2e)^2+(1-2p)^2>1\).

One sequence of classical forward protocols works uniformly over compatible joint Bell weights and all finite-dimensional purifications. In the symmetric case, the lower endpoint from this achievability theorem and the established literature upper bound give the exact positivity threshold \(q_*=(2-\sqrt{2})/4\approx 14.64466094\%\). The upper bound is external to Lean; the optimal rate function remains undetermined here. This ideal source model is not a claim of practical security for deployed devices or a net rate after authentication.

The principal achievability theorem and its alternative analytic proof are formalized in Lean 4.37.0. The complete pinned source closure comprises 155 modules and 61 selected theorem endpoints; the replay instructions and evidence are included in the archive. See [reproduction instructions](threshold-2026-12-29/README.md).

## Earlier paper — One-way key distillation at 13.4% error

**Ali Reza Motavalli**  
Independent researcher

[Read the paper](Paper.pdf) · [LaTeX source](Paper.tex) · [Lean proof archive](https://github.com/alirezmota-zo/bb84-one-way-key-distillation/releases/download/v1/LeanProof.zip) · [SHA-256 checksums](SHA256SUMS)

For the ideal i.i.d. Bell-diagonal reduced source with both marginal error probabilities equal to 67/500, the paper proves a limiting gross one-way rate strictly above 1.84389 × 10⁻²⁷ bits per sifted pair. One sequence of protocols works uniformly over the compatible joint Bell weight and all finite-dimensional purifications.

The proof uses an explicit reflected mixture on blocks of 8,192 sites, a finite entropy certificate and a binary Hankel assignment selected by existence. The assumptions include ideal measurements, private randomness and authenticated forward communication. The result does not address parameter estimation, general correlations between reduced pairs, the cost of authentication or practical performance. At the time of this earlier paper, the optimal one-way threshold remained open.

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
