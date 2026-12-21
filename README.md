# Deadlines & Countdowns Date Offset Calculator · ARA 3776

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Adds days across countdown spans from a fixed start day-of-year: end day-of-year, years crossed, total hours and weeks.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Adds days across countdown spans from a fixed start day-of-year: end day-of-year, years crossed, total hours and weeks. The demo is offline and deterministic: same input, same output, every time.

- Day-of-year 15 is January 15 in any year; the demo date is fixed on purpose.
- Leap years have 366 days: February 29 shifts every later day-of-year by one.
- Weeks added ignore month lengths; months are not four weeks.
- Historical calendars differ: this is proleptic Gregorian-style counting, stated plainly.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:37760> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Start day-of-year (fixed demo: 15 = Jan 15)** = `15.0`
- **Days to add** = `90.0`
- **Year length (365 or 366)** = `365.0`
- **Hours per day** = `24.0`

Outputs:

- **End day-of-year**: `105.0`
- **Year boundaries crossed**: `0.0`
- **Total hours added**: `2160.0`
- **Weeks added**: `12.86`

```console
$ ./bin/ara3776 demo
Deadlines & Countdowns Date Offset Calculator
{"agent": "ara3776", "name": "Deadlines & Countdowns Date Offset Calculator", "inputs": [15.0, 90.0, 365.0, 24.0], "result": [105.0, 0.0, 2160.0, 12.86]}
$ ./bin/ara3776 calculate 15.0 90.0 365.0 24.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3776","port":37760}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning aid, not a live clock: this agent has no calendar sync, no time-zone database and no live data - every span, cycle, offset and hour is a number you type, and the demo uses fixed dates (start day-of-year 15, hour 9) so results are deterministic offline. Date math is proleptic Gregorian-style counting for the stated model; real holidays, DST rules, historical calendars and astronomy need official sources.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (37xx · Time, Calendars & Cycles).
