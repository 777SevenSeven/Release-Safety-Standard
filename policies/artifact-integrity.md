# Policy — Artifact Integrity

**Rule:** The artifact submitted to a store must be bit-identical to the artifact that passed final validation.

## Procedure

1. Build the release package (zip / store package) from validated source.
2. Run the validation battery **on the package itself** — install/load the artifact, don't just test source.
3. Compute and record `SHA-256` in `release-manifest.yaml`.
4. Declare freeze: no changes to source or package.
5. Submit exactly that file.

## Invalidation

Any post-validation change — however small — invalidates the approvals it affects:

- Source change → rebuild package → new hash → re-run impacted gates → re-hash.
- Package-only change (re-zip, metadata edit) → new hash → re-validate the package.
- "Just bumped the version in the store form" while source says otherwise → mismatch → stop.

When in doubt whether a change affects the artifact: it does. Re-validate.

## Verification at publish time

Immediately before submission, recompute the hash of the file about to be uploaded and compare to the manifest. Mismatch = abort and re-validate.
