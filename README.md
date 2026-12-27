# Roguelikes Organizer · ARA 5186

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5186/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5186/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Roguelikes Organizer logo">

**roguelikes organizer with cards, collections, records and shared responsibilities.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

roguelikes organizer with cards, collections, records and shared responsibilities. The demo is offline and deterministic: same input, same output, every time.

- Everything in its folder: name saves, screenshots and references once, and setup stops eating the first half hour of play.
- A roguelike run is a story with dice: note the build that almost worked, laugh at the trap, and carry one lesson into the next descent.
- Progress is information, not pressure: a slower play week is data for the plan, and rest for hands, eyes and back comes before speed to the deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your saves, notes, references or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:51860> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Items to organize (roguelike runs)** = `30.0`
- **Already organized** = `7.5`
- **Organized per week** = `2.0`
- **Weeks available** = `8.0`

Outputs:

- **Still to organize**: `22.5`
- **Needed per week**: `2.81`
- **Projected organized**: `23.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5186 demo
Roguelikes Organizer
{"agent": "ara5186", "name": "Roguelikes Organizer", "inputs": [30.0, 7.5, 2.0, 8.0], "result": [22.5, 2.81, 23.5, 25.0]}
$ ./bin/ara5186 calculate 30.0 7.5 2.0 8.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5186","port":51860}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your pages, scenes and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. No betting and no real money: records, rankings and personal bests are play notes only. Protected game content only as brief reference; play and share only what you own or are licensed for. A roguelike run is a story with dice: note the build that almost worked, laugh at the trap, and carry one lesson into the next descent.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (51xx · Video Games, Digital Worlds & Play).
