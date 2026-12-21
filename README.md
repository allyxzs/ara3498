# Harvest & Storage Soil Mixer · ARA 3498

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Mixes soil for harvest crates by volume: compost, drainage material, base soil and cost.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Mixes soil for harvest crates by volume: compost, drainage material, base soil and cost. The demo is offline and deterministic: same input, same output, every time.

- Percentages are by volume here, the way gardeners actually mix.
- If compost plus drainage passes 100%, base soil hits zero: rebalance.
- Drainage material is not food; roots still need the base soil.
- Mix a small test pot first and watch how it drains.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:34980> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Total mix (litres)** = `60.0`
- **Compost (%)** = `30.0`
- **Drainage material (%)** = `20.0`
- **Cost per litre** = `0.8`

Outputs:

- **Compost (litres)**: `18.0`
- **Drainage material (litres)**: `12.0`
- **Base soil (litres)**: `30.0`
- **Mix cost**: `48.0`

```console
$ ./bin/ara3498 demo
Harvest & Storage Soil Mixer
{"agent": "ara3498", "name": "Harvest & Storage Soil Mixer", "inputs": [60.0, 30.0, 20.0, 0.8], "result": [18.0, 12.0, 30.0, 48.0]}
$ ./bin/ara3498 calculate 60.0 30.0 20.0 0.8 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3498","port":34980}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning aid, not professional agronomy: spacing, water and dates are starting estimates for a home garden. Soil, climate, cultivar and pests change everything - observe your plants, follow the seed packet and local guidance, and adjust. Nothing here replaces an agronomist for commercial growing.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (34xx · Garden, Plants & Cultivation).
