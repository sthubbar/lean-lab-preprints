# Lean code for "On the proof of Theorem 1.1 of Helfgott's Major arcs for Goldbach's problem"

Zenodo doi 10.5281/zenodo.25163290. The 353 files under `LeanLab/` are byte for byte copies of the files in the private working lab, with the same paths and module names. One exception: in `LeanLab/HelfgottMajor/S16PVTailWire.lean` one `example` that compared two statement types is replaced by a comment, since the module it named is not imported; no theorem changed. Build with `lake exe cache get` and `lake build` in this directory, Lean and Mathlib v4.35.0.

What is proved: `LeanLab.HelfgottMajor.SplitGaussian123.major_arcs_of_book_zero_count : BookZeroCount -> Theorem11`, that is, Theorem 1.1 of arXiv:1305.2897v4 from two cited inputs taken as hypotheses: Platt's GRH verification, `HelfgottInput`, inside `Theorem11`, and the zero count (3.95) of Helfgott's book, `BookZeroCount`. Also proved: `LeanLab.HelfgottMajor.printed_gaussian_lemma_4_1_false`, the counterexample to the printed Lemma 4.1, the corrected lemma, and the repair of Proposition 4.6 in `LeanLab/HelfgottMajor/Lemma41Terms.lean`.

What is not proved: the two inputs. Some imported files state cited results with `sorry`, so the build prints warnings. The theorems above do not use them; `Papers/HelfgottMajorArcs.lean` prints the axioms of each one.

The Lean code was written by AI tools, chiefly Claude, with code also from Codex, DeepSeek, Gemini and Mistral, under the direction of Steve Hubbard. Some files under `LeanLab/PNTPort/StrongPNT/` and `LeanLab/PNTSieve/` are ported from PrimeNumberTheoremAnd, Apache-2.0; see `entries/helfgottmajor/PORTING.md` and `THIRD_PARTY.md` in github.com/sthubbar/goldbach-lean for authors and commits. Nothing here proves binary Goldbach.
