# logscan

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/logscan/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/logscan/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Multi-threaded CLI parser and analyzer for Nginx / Common Log Format (CLF) access logs built in **Rust** with `memmap2`, `rayon`, and `regex`.

## Highlights

- **Focused Rust codebase** — structured around `Cargo.toml`.
- **Automated verification** — includes local checks and GitHub Actions CI.

---

## Architecture

```mermaid
flowchart LR
    IN[Input / Requests] --> CORE[Rust Engine]
    CORE --> OUT[Response / Output]
```

## Project layout

```text
Cargo.toml
Dockerfile
src/ (analyzer.rs, cli.rs, main.rs, output.rs...)
```

## Quick start

```bash
cargo build --release
```

### Docker

```bash
docker build -t logscan .
```

## Testing

```bash
cargo clippy --all-targets -- -D warnings
cargo test --all
```

## License

[MIT](LICENSE)
