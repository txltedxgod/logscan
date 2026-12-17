# logscan

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/logscan/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/logscan/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Багатопотоковий CLI-аналізатор логів доступу Nginx та Common Log Format (CLF) на **Rust** із використанням `memmap2`, `rayon` та `regex`.

## Ключові особливості

- **Чітка структура на Rust** — основні компоненти зосереджені в `Cargo.toml`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    IN[Вхід / Запити] --> CORE[Рушій Rust]
    CORE --> OUT[Відповідь / Вивід]
```

## Структура проєкту

```text
Cargo.toml
Dockerfile
src/ (analyzer.rs, cli.rs, main.rs, output.rs...)
```

## Швидкий старт

```bash
cargo build --release
```

### Docker

```bash
docker build -t logscan .
```

## Тестування

```bash
cargo clippy --all-targets -- -D warnings
cargo test --all
```

## Ліцензія

[MIT](LICENSE)
