[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25550977.svg)](https://doi.org/10.5281/zenodo.25550977)
# FORM-20223 — Complete Resolution of Open Problems 25, 28, and 29

[![Lean 4](https://img.shields.io/badge/Lean%204-v4.36.0-blue.svg)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![unsolved-science](https://img.shields.io/badge/unsolved--science-FORM--20223%20PR%20%235035-informational.svg)](https://github.com/Okidoki9903/unsolved-science/pull/5035)

## Source
- **Problem ID:** `FORM-20223`
- **Paper:** A. Alrida Basheer, Katy D. Ahmad, and Rozina Ali, *"On Some Open Problems About n-Cyclic Refined Neutrosophic Rings And Number Theory"*, *Journal of Neutrosophic and Fuzzy Systems* (JNFS), Vol. 3, No. 2, pp. 37–42 (2022), DOI `10.54216/jnfs.030204`.
- **Resolved Open Problems:**
  - **Open Problem 25:** *Define inner products on an $`n`$-cyclic refined neutrosophic vector space.*
  - **Open Problem 28:** *Does the Cauchy–Schwarz inequality still hold true in $`n`$-cyclic refined neutrosophic vector spaces?*
  - **Open Problem 29:** *Does Parseval's identity still hold true in $`n`$-cyclic refined neutrosophic vector spaces?*

## Files
- `NeutrosophicInnerProduct.lean` — Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports) formalization of all definitions, theorems, counterexamples, and master resolutions (`open_problem_25_resolution`, `open_problem_28_resolution`, `open_problem_29_resolution`).
- `lean-toolchain` — Pins `leanprover/lean4:v4.36.0`.
- `verify_all.py` — Portable Python 3 stdlib-only verification script (compiles Lean 4, audits axioms and forbidden tokens, and runs exact rational arithmetic checks across $`n = 1, \dots, 7`$ and $`d = 1, \dots, 4`$).
- `REPORT.md` — Full mathematical report, theorem statements, proofs, and axiom audit.

## Quick Verification
```bash
python verify_all.py
```
Expected output: `ALL CHECKS PASSED`.

## Citation & Permanent Archive
- **Zenodo Version DOI (`v1.0.0`):** [`10.5281/zenodo.25550977`](https://doi.org/10.5281/zenodo.25550977)
- **Zenodo Concept DOI (all versions):** [`10.5281/zenodo.25550976`](https://doi.org/10.5281/zenodo.25550976)
