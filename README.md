# Sharp statistical obstructions and recovery in multimode Gaussian photon counting

Principal minors, signed cycles and entanglement at the vacuum boundary

**Ali Reza Motavalli** · [ORCID 0009-0002-7640-125X](https://orcid.org/0009-0002-7640-125X) · Unrefereed preprint · 25 December 2026

[Read the paper (PDF)](Flagship.pdf) · [LaTeX source](Flagship.tex) · [Reproducibility archive](multimode-gaussian-photon-counting-reproducibility.zip) · [Verification scope](VERIFICATION.md)

## Main results

For every fixed mode count m≥3 and source trace cap E>2m, centered local binary photon counting has a sharp covariance minimax error of order N^(-1/(2m)) up to site parity. On every fixed nontrivial cut, ideal adaptive logarithmic-negativity estimation instead has sharp error N^(-1/(2m−1)). A rank-two signed-cycle obstruction gives the lower bound; a two-batch adaptive protocol with local symplectic whitening and connected rare-click determinant inversion gives a matching upper bound. The randomized open-loop lower has the slower covariance exponent up to logarithmic slack.

Under fixed known positive calibration in the stated optical model, the written results give three source-negativity regimes: ideal exponent with no floor-active sites, N^(-1/(2m−2/3)) if the active sites lie entirely on one cut side, and N^(-1/(2m)) if they straddle the cut. Post-probe inefficiency alone does not activate a floor. Unknown or vanishing calibration, displacement, number-resolving probes and collective measurement are not covered by these conclusions.

This paper is distinct from the [two-mode preprint](https://github.com/alirezmota-zo/two-mode-gaussian-photon-counting) and [local photon-count identifiability paper](https://github.com/alirezmota-zo/local-photon-counting). It focuses on finite-shot minimax conditioning rather than exact identification alone.

## Verification and limits

The new ideal actual quantum theorem closure includes 1,009 local Lean sources with strict compilation receipts and five final native-kernel replays. In the stated abstract bosonic Fock tensor model, the verified ideal endpoints construct actual centered Gaussian densities, verify binary Born cells, identify the partial-transpose trace norm and give the finite statistical upper/lower bound for each fixed m≥3. The randomized open-loop formal lower assumes a finite revealed state-independent seed; the separately written general probability-space argument is not asserted as fully machine-checked. The verified calibrated intermediate lower concerns the intrinsic spectral finite determinant-law model, not the full calibrated quantum upper/lower trichotomy. The latter and additional written theorems have separately documented scope. No empirical laboratory result, efficient reconstruction runtime or priority guarantee is claimed.

The exact paper received iterative mathematical and editorial AI critique from Google Gemini, including final review of the exact PDF without further required amendments (overall 9.2, rigor 9.7, originality 9.1); this is not independent human peer review or a proof certificate. The local Lean replay is separate from that critique.

## Contribution and disclosure

The author selected the research problems, interrogated intermediate arguments and directed solution pathways. OpenAI AI tools assisted mathematical development, formalization, computation and drafting; Gemini contributed mathematical critique and refinement. This is an unrefereed preprint.

Original material is licensed CC BY 4.0; external dependencies retain their own licenses. See [LICENSE](LICENSE).
