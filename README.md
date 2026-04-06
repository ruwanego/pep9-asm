# pep9-asm

A deterministic two-pass assembler for the Pep/9 architecture, written in Rust.

## Overview

`pep9-asm` parses Pep/9 assembly source code, validates syntax and semantics, resolves symbols, and emits machine code. The design emphasizes correctness, determinism, and clear diagnostics.

This project is intended for:

- learning and teaching computer architecture
- building reliable low-level tooling
- experimenting with assembler design in Rust

---

## Features

- Two-pass assembly (symbol resolution + encoding)
- Support for Pep/9 instructions and addressing modes
- Label handling with forward references
- Core directives (`.WORD`, `.BYTE`, `.ASCII`, `.BLOCK`, `.END`)
- Structured, human-readable error diagnostics
- Deterministic output (same input → same binary)

---

## Installation

### Prerequisites
- Rust (stable) installed via https://rustup.rs

### Build from source

```bash
git clone https://github.com/your-username/pep9-asm.git
cd pep9-asm
cargo build --release
````

The binary will be available at:

```bash
target/release/pepasm
```

---

## Usage

```bash
pepasm input.pep -o output.bin
```

### Options

| Flag        | Description                        |
| ----------- | ---------------------------------- |
| `-o <file>` | Output binary file                 |
| `--list`    | Generate listing file              |
| `--sym`     | Print symbol table                 |
| `--strict`  | Enforce strict Pep/9 compatibility |

---

## Example

### Input (`example.pep`)

```asm
        LDWA 5,i
        ADDA 7,i
        STWA result,d
        STRO msg,d
        DECO result,d
        STOP

msg:    .ASCII "Answer = \x00"
result: .WORD 0
        .END
```

### Run

```bash
pepasm example.pep -o example.bin
```

### Output

```
Answer = 12
```

---

## Project Structure

```text
src/
  main.rs
  lib.rs

  lex/      # tokenizer
  parse/    # syntax parser
  sema/     # semantic validation
  asm/      # pass1 / pass2 / encoding
  pep9/     # ISA definitions
  diag/     # diagnostics and errors

tests/
  golden/   # expected output tests
  errors/   # invalid input tests
```

---

## Development Status

Phase 1 — Core assembler

* [ ] Lexer
* [ ] Parser
* [ ] Symbol table (Pass 1)
* [ ] Instruction encoding (Pass 2)
* [ ] Diagnostics
* [ ] Basic directives

---

## Design Principles

* Deterministic output
* Strong typing (no string-based logic after parsing)
* Strict separation of pipeline stages
* Clear, actionable error reporting
* Minimal dependencies

---

## Roadmap

* Full Pep/9 instruction coverage
* Improved diagnostics with source highlighting
* Listing file generation
* Compatibility testing against reference assembler
* Optional simulator integration

---

## License

This project is licensed under either:

* MIT License
* Apache License 2.0

at your option.

```
```
