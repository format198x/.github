# Format198x

Standalone Rust crates for the disk and media formats of 1970s–1990s computers —
ADF and IFF/ILBM, ProTracker MOD, PowerPacker, Koala and OCP Art Studio, SCR and
TAP, with more arriving as they earn a consumer.

Each crate is independent: its own version, its own crates.io release, no shared
lockstep, and no dependencies beyond the standard library. They exist in their
own right — any Rust tool or emulator can read an Amiga floppy image or a
Spectrum tape without taking on a whole family of software to do it.

A new format starts here once something needs it. One that began inside another
project moves here once something outside that project wants it too.

## Repositories

- **[format198x](https://github.com/format198x/format198x)** — the crate
  workspace.

## Part of the 198x family

A sibling to the emulator, assembler, curriculum and asset-tooling projects that
share a hardware-reference layer — [Emu198x](https://github.com/emu198x)
(emulators), [Asm198x](https://github.com/asm198x) (assemblers),
[Code198x](https://github.com/code198x) (curriculum) and
[Cat198x](https://github.com/cat198x) (asset cataloguing). The formats are the
part they all had to agree on.

## Foundations

Every project in the 198x family shares three documents: [why it exists](https://github.com/format198x/.github/blob/main/MANIFESTO.md), [the principles it decides by](https://github.com/format198x/.github/blob/main/PRINCIPLES.md), and [how it works on a subject](https://github.com/format198x/.github/blob/main/PRACTICE.md).
