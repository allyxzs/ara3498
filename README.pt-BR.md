# Colheita e armazenamento · Misturador de solo · ARA 3498

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Mistura solo para caixas de colheita por volume: composto, drenagem, solo base e custo.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Mistura solo para caixas de colheita por volume: composto, drenagem, solo base e custo. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- As porcentagens são por volume, do jeito que jardineiros misturam.
- Se composto mais drenagem passar de 100%, o solo base zera: rebalanceie.
- Drenagem não é comida; a raiz ainda precisa do solo base.
- Misture um vasinho de teste e veja como drena.

![Print da interface](assets/print.png)

## Como rodar

Você precisa do [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:34980> — EN by default, PT/ES in the selector (preference saved).

## Exemplo real (demo determinística)

Entradas (see `exemplo/entrada.json`):

- **Mistura total (litros)** = `60.0`
- **Composto (%)** = `30.0`
- **Material de drenagem (%)** = `20.0`
- **Custo por litro** = `0.8`

Saídas:

- **Composto (litros)**: `18.0`
- **Drenagem (litros)**: `12.0`
- **Solo base (litros)**: `30.0`
- **Custo da mistura**: `48.0`

```console
$ ./bin/ara3498 demo
Harvest & Storage Soil Mixer
{"agent": "ara3498", "name": "Harvest & Storage Soil Mixer", "inputs": [60.0, 30.0, 20.0, 0.8], "result": [18.0, 12.0, 30.0, 48.0]}
$ ./bin/ara3498 calculate 60.0 30.0 20.0 0.8 3
```

![Figura principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3498","port":34980}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e no `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Seus números nunca saem desta máquina.

## Limites honestos

Auxílio de planejamento, não recomendação agronômica profissional: espaçamento, água e datas são estimativas iniciais para jardim caseiro. Solo, clima, cultivar e pragas mudam tudo - observe suas plantas, siga o envelope de sementes e a orientação local, e ajuste. Nada aqui substitui um agrônomo para cultivo comercial.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo, variante, validação, página trilíngue, READMEs linkados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Part of the ARA family (34xx · Garden, Plants & Cultivation).
