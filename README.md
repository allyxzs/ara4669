# Bench Tools Curator · ARA 4669

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara4669/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara4669/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Bench Tools Curator logo">

**bench tools curator with annotated selection, criteria, personal rankings and local recommendations.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

bench tools curator with annotated selection, criteria, personal rankings and local recommendations. The demo is offline and deterministic: same input, same output, every time.

- Rank by the bench you actually have: parts on hand, minutes and skill beat any global top-ten list.
- A bench is a system: light you can aim, power you can kill fast, and tools returned to their outline before the next project starts.
- Progress is information, not pressure: a slower week is data for the plan, and safety checks come before speed on the bench.
- Everything stays on this device: export a local JSON backup you control; nothing about your projects or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:46690> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Entries to rank (bench setups)** = `36.0`
- **Already ranked** = `9.0`
- **Ranked per week** = `2.0`
- **Weeks of curation** = `9.0`

Outputs:

- **Still to rank**: `27.0`
- **Needed per week**: `3.0`
- **Projected ranked**: `27.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara4669 demo
Bench Tools Curator
{"agent": "ara4669", "name": "Bench Tools Curator", "inputs": [36.0, 9.0, 2.0, 9.0], "result": [27.0, 3.0, 27.0, 25.0]}
$ ./bin/ara4669 calculate 36.0 9.0 2.0 9.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara4669","port":46690}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your maker data never leaves this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: low-voltage electronics only (battery and USB), no accounts and no tracking. Never work on household mains wiring yourself: that belongs to a licensed professional, and drone flying follows your local rules. A bench is a system: light you can aim, power you can kill fast, and tools returned to their outline before the next project starts.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (46xx · Robotics, Electronics & Maker Culture).
