# logscan

[English](README.md) · [Українська](README.uk.md)

Багатопотоковий CLI-аналізатор логів доступу Nginx та Common Log Format (CLF) на **Rust** із використанням `memmap2`, `rayon` та `regex`.

---

## Можливості

- Читання файлів через memory-mapped I/O (`memmap2`) із паралельною обробкою фрагментів у потоках (`rayon`).
- Розбір рядків Nginx/CLF за допомогою регулярних виразів (`ip`, `method`, `path`, `status`).
- Фільтрація за HTTP-статусом чи класом (`--status 5xx`, `--status 404`) та довільним regex (`--pattern`).
- Підрахунок Top-N IP-адрес, шляхів, розподілу кодів відповіді та прикладів помилок (`--top`).

## Швидкий старт

```bash
cargo build --release
./target/release/logscan --file /var/log/nginx/access.log --top 10 --status 5xx
```

### Docker

```bash
docker build -t logscan .
docker run --rm -v $(pwd)/logs:/logs logscan --file /logs/access.log
```

## Параметри CLI

- `--file <PATH>` — Шлях до файлу логів
- `--top <N>` — Кількість записів у рейтингу IP та шляхів (за замовчуванням: `10`)
- `--status <CODE|CLASS>` — Фільтр за кодом або класом статусу (наприклад, `404`, `5xx`)
- `--pattern <REGEX>` — Фільтр рядків за регулярним виразом
- `--threads <N>` — Кількість потоків Rayon

## Тестування

```bash
cargo test --all
```

## Ліцензія

[MIT](LICENSE)
