# aWriter v4.0.1 — SBM9 package consistency patch

- Align root and Claude-Upload package/deployment manifests and product identity to 4.0.1.
- Remove legacy `distribution/SIMS-aWriter-v3.6.0` release snapshot from the active development repository (source archive retained).
- Keep existing writer contracts: SIMS_WRITER_TREATMENT_REQUEST_V1 / SIMS_WRITER_TREATMENT_RESULT_V1.
- No changes to Claude runtime instructions or diagnosis/writing behavior.
- Distribution minimality remains UNVERIFIED: Claude-Upload contains 385 files; do not publish a customer ZIP before file-by-file allowlist review.
- Historical release-note filenames and shared subsystem versions are not product-version conflicts.

Git commit: fix(writer): align v4.0.1 deployment manifests and exclude legacy distribution snapshot
