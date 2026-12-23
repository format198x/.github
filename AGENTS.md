# Format198x — org container

> Read [`PRINCIPLES.md`](.github/PRINCIPLES.md) first. [`MANIFESTO.md`](.github/MANIFESTO.md) is why the project exists.

This folder is the org container for the **`format198x` GitHub organisation**. It is not a Git repo; each child folder is an independent repo with its own remote. Commit inside the repo that owns the file.

Format198x publishes the 198x family's standalone retro disk- and media-**format** crates: small, dependency-free Rust libraries usable by any tool, not only this family's. See the 198x family's shared project context (private; not part of this repository) and the binding decision, the 198x family's decision *A format graduates out of the project that first needed it* (private; not part of this repository).

## Layout

- [`format198x/`](format198x/) — the crate workspace; one independently-released crate per format.
- `format198x.github.io/` — the public site.
- `.github/` — this repo: org profile, community-health files, and the three shared foundation documents.

## The rule that governs what lands here

A new format starts here, with its first consumer named in its decision record. A format whose code already sits in another project graduates here once something outside that project consumes it. Check which case applies before adding a crate.

Crate names carry their org: `format198x-{manufacturer}-{system}-{format}`. See the 198x family's decision *Published crates carry their org as a prefix* (private; not part of this repository).
