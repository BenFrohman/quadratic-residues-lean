# Quadratic Residues Lean

[![Kernel certificate](https://github.com/BenFrohman/./actions/workflows/kernel-certificate.yml/badge.svg?branch=main)](https://github.com/BenFrohman/./actions/workflows/kernel-certificate.yml) [![Layout and headers](https://github.com/BenFrohman/./actions/workflows/layout.yml/badge.svg?branch=main)](https://github.com/BenFrohman/./actions/workflows/layout.yml) [![Lean Build](https://github.com/BenFrohman/./actions/workflows/lean-build.yml/badge.svg?branch=main)](https://github.com/BenFrohman/./actions/workflows/lean-build.yml) [![Lean CI](https://github.com/BenFrohman/./actions/workflows/lean-ci.yml/badge.svg?branch=main)](https://github.com/BenFrohman/./actions/workflows/lean-ci.yml) [![Lean header](https://github.com/BenFrohman/./actions/workflows/lean-header.yml/badge.svg?branch=main)](https://github.com/BenFrohman/./actions/workflows/lean-header.yml) [![Paper PDF](https://github.com/BenFrohman/./actions/workflows/paper-pdf.yml/badge.svg?branch=main)](https://github.com/BenFrohman/./actions/workflows/paper-pdf.yml) [![Auto-publish PDF to Zenodo](https://github.com/BenFrohman/./actions/workflows/zenodo-auto-publish.yml/badge.svg?branch=main)](https://github.com/BenFrohman/./actions/workflows/zenodo-auto-publish.yml) [![License: Apache-2.0](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE) [![ORCID](https://img.shields.io/badge/ORCID-0009--0006--7068--3718-brightgreen.svg)](https://orcid.org/0009-0006-7068-3718)

Author: [Benjamin Stanley Frohman](https://orcid.org/0009-0006-7068-3718) (ORCID 0009-0006-7068-3718). Licensed under [Apache-2.0](LICENSE); see [NOTICE](NOTICE) and [CITATION.cff](CITATION.cff).


## Current official CI kernel certificate

[certificates/kernel-certificate-run47162033006-55cf5f28/](certificates/kernel-certificate-run47162033006-55cf5f28/) holds the unmodified CI artifact from [run 47162033006](https://github.com/BenFrohman/quadratic-residues-lean/actions/runs/47162033006) on commit `55cf5f28` (main), whose Lean sources match this branch. Quoted from its files:
- `lean-toolchain: leanprover/lean4:v4.14.0`
- `Build completed successfully.`
- `RESULT: 0 hits`
- `AUDIT PASS: 11 theorems in 3 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- `RESULT: 3 of 3 modules replayed through the kernel, 0 failures`

The earlier certificate files in `certificates/` (run 43937053385) are kept unchanged as history.

## Kernel certificate

[certificates/CERTIFICATE.md](certificates/CERTIFICATE.md): commit `ff7d45b`, `leanprover/lean4:v4.14.0`. `lake build` passes; the sorry/axiom scan finds 0 hits; **2 theorems depend only on `propext`, `Classical.choice`, `Quot.sound`**; 1 of 1 modules replayed through the kernel, 0 failures ([CI run](https://github.com/BenFrohman/quadratic-residues-lean/actions/runs/43937053385)).

Polished Lean 4 interface to Mathlib's formalization of:
- Legendre symbol and basic properties
- Law of quadratic reciprocity
- Jacobi symbol
- Dirichlet characters

Plus a short kernel-checked lemma that a residue class modulo 42 determines
divisibility by 2, 3 and 7 (`mod42_determines_divisibility_by_two_three_seven`).
The sieve-barrier claim that the truncated operator Ω_R is blind above the
sieve level independently of the Legendre or Jacobi symbol is recorded as a
named hypothesis; it is not proved in this repository.

Author: Benjamin Stanley Frohman (ORCID 0009-0006-7068-3718)
License: Apache-2.0

This is not a re-proof of classical results; it surfaces Mathlib theorems cleanly and adds a note separating the geometric residue certificates from modular quadratic residues.

## Zenodo records: current versions

Zenodo records cited above or linking to this repository, with their concept DOI and the current version on Zenodo. Version DOIs cited elsewhere in this README for a specific earlier version are left as they were.

- Classical Quadratic Residues: Summary and Connections to Residue Algebra Certificates and Sieve Barriers: concept DOI (all versions) [10.5281/zenodo.24483572](https://doi.org/10.5281/zenodo.24483572); current version 1.1.1 (2026-12-03) [10.5281/zenodo.24810595](https://doi.org/10.5281/zenodo.24810595).
