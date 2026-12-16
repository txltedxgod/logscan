# logscan

[English](README.md) · [Українська](README.uk.md)

Multi-threaded CLI parser and analyzer for Nginx / Common Log Format (CLF) access logs built in **Rust** with `memmap2`, `rayon`, and `regex`.

---

## Features

- Memory-mapped file reading (`memmap2`) split across worker threads (`rayon`).
- Regex-based CLF/Nginx access log parsing (`ip`, `method`, `path`, `status`).
- Filtering by HTTP status code or class (`--status 5xx`, `--status 404`) and custom regex (`--pattern`).
- Top-N aggregation for IPs, paths, status distribution, and error samples (`--top`).

## Quick Start

```bash
cargo build --release
./target/release/logscan --file /var/log/nginx/access.log --top 10 --status 5xx
```

### Docker

```bash
docker build -t logscan .
docker run --rm -v $(pwd)/logs:/logs logscan --file /logs/access.log
```

## CLI Options

- `--file <PATH>` — Path to access log file
- `--top <N>` — Number of top IPs/paths to display (default: `10`)
- `--status <CODE|CLASS>` — Filter by exact status or class (e.g. `404`, `5xx`)
- `--pattern <REGEX>` — Filter lines matching a regex
- `--threads <N>` — Override Rayon thread pool size

## Testing

```bash
cargo test --all
```

## License

[MIT](LICENSE)
