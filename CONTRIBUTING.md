# Contributing to Format198x

Thanks for taking a look. Format198x publishes small, dependency-free Rust
crates that read and write vintage disk and media formats.

This file applies to every repo in the [format198x](https://github.com/format198x)
org.

## What belongs here

A new format starts here when something needs it: name that first consumer in
its decision record. A format already implemented inside another project moves
here once something outside that project uses it. Formats are not added
speculatively.

## What a format crate owes its users

- **No dependencies.** A tool that wants to read one file format should not
  inherit a dependency tree to do it.
- **Round-trip tests against real media.** A layout claim is checked against an
  actual image, not restated from a secondary source.
- **Citations where the layout is not obvious.** Say which manual, disassembly or
  artefact establishes a field, especially where sources disagree.
- **Honest handling of the odd cases.** Real disks carry variants, corruption and
  vendor quirks. Model what the format does, not what it should have done.

## Naming

`format198x-{manufacturer}-{system}-{format}`. A registry entry has no folder to
sit in, so the name carries its provenance.

## Before opening a pull request

Run `cargo test`, `cargo clippy` and `cargo fmt --check`. Each crate versions and
releases independently, so keep a change scoped to the crates it affects.
