# Format198x — org container

> Read [`PRINCIPLES.md`](.github/PRINCIPLES.md) first. [`MANIFESTO.md`](.github/MANIFESTO.md) is why the project exists.

This folder is the org container for the **`format198x` GitHub organisation**. It is not a Git repo; each child folder is an independent repo with its own remote. Commit inside the repo that owns the file.

Format198x publishes the 198x family's standalone retro disk- and media-**format** crates: small, dependency-free Rust libraries usable by any tool, not only this family's. See the umbrella context at [`../AGENTS.md`](../AGENTS.md) and the binding decision at [`../decisions/formats-graduate-to-their-own-projects.md`](../decisions/formats-graduate-to-their-own-projects.md).

## Layout

- [`format198x/`](../format198x/) — the crate workspace; one independently-released crate per format.
- `format198x.github.io/` — the public site.
- `.github/` — this repo: org profile, community-health files, and the three shared foundation documents.

## The rule that governs what lands here

A format is not started here. It graduates from the project that first needed it, once something outside that project consumes it. Check that before adding a crate.

Crate names carry their org: `format198x-{manufacturer}-{system}-{format}`. See [`../decisions/crate-naming.md`](../decisions/crate-naming.md).
