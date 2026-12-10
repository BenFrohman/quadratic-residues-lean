# Official CI kernel certificate: run 47162033006 on commit 55cf5f28

`kernel-certificate-run47162033006.zip` is the GitHub Actions artifact `kernel-certificate`
(artifact id 15754926991) from the push run of the workflow "Kernel certificate":

- Run: https://github.com/BenFrohman/quadratic-residues-lean/actions/runs/47162033006 (conclusion: success)
- Commit: 55cf5f282bb98df9c2a3d4826f018b0bb1529b9e (main, "Merge pull request #5 from BenFrohman/ga50-ci-layout")
- Run date: 2026-12-03 11:24 CT (17:24 UTC)
- Artifact expires on GitHub: 2027-03-03
- Zip SHA-256: 8bebafbfdcf3d3113c3e8d27414ccc429fa14626e0e8a1f99d9d5ba0bf29e712

The zip is committed byte-for-byte as GitHub produced it (downloaded from the artifact API; its
members were checked against `gh run download` of the same artifact). The Lean sources, lakefile,
lake-manifest.json and lean-toolchain at 55cf5f28 are identical to those on `main` when this file was added.

Contents (11 files, unmodified; SHA-256 of each in `SHA256SUMS.txt`):
KernelCertificateAudit.lean, axioms.raw.txt, axioms.txt, build.log, environment.txt, lake-manifest.json, lake-manifest.json.sha256, lean-toolchain, leanchecker.txt, modules.txt, sorry-scan.txt.

Result lines, quoted from the files:
- environment.txt: `lean-toolchain: leanprover/lean4:v4.14.0`
- build.log: `Build completed successfully.`
- sorry-scan.txt: `RESULT: 0 hits`
- axioms.txt: `AUDIT PASS: 11 theorems in 3 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- leanchecker.txt: `RESULT: 3 of 3 modules replayed through the kernel, 0 failures`

Why a zip and not the extracted files: the artifact's generated `KernelCertificateAudit.lean`
has no module header and is not a built module, so committing it extracted would put an
unbuilt `.lean` file in the tree. The zip keeps every artifact file exactly as CI produced it.

The older certificate files elsewhere in certificates/ (run 43937053385) are unchanged and kept as history.
