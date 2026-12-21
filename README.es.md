# Cosecha y almacenamiento · Mezclador de suelo · ARA 3498

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Mezcla suelo para cajas de cosecha por volumen: compost, drenaje, suelo base y costo.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Mezcla suelo para cajas de cosecha por volumen: compost, drenaje, suelo base y costo. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Los porcentajes son por volumen, como mezclan los jardineros.
- Si compost más drenaje pasa del 100%, el suelo base llega a cero: rebalancea.
- El drenaje no es comida; la raíz aún necesita el suelo base.
- Mezcla una maceta pequeña de prueba y mira cómo drena.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:34980> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Mezcla total (litros)** = `60.0`
- **Compost (%)** = `30.0`
- **Material de drenaje (%)** = `20.0`
- **Costo por litro** = `0.8`

Salidas:

- **Compost (litros)**: `18.0`
- **Drenaje (litros)**: `12.0`
- **Suelo base (litros)**: `30.0`
- **Costo de la mezcla**: `48.0`

```console
$ ./bin/ara3498 demo
Harvest & Storage Soil Mixer
{"agent": "ara3498", "name": "Harvest & Storage Soil Mixer", "inputs": [60.0, 30.0, 20.0, 0.8], "result": [18.0, 12.0, 30.0, 48.0]}
$ ./bin/ara3498 calculate 60.0 30.0 20.0 0.8 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3498","port":34980}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación, no recomendación agronómica profesional: espaciado, agua y fechas son estimaciones iniciales para un jardín casero. Suelo, clima, cultivar y plagas lo cambian todo: observa tus plantas, sigue el sobre de semillas y la guía local, y ajusta. Nada aquí sustituye a un agrónomo para cultivo comercial.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (34xx · Garden, Plants & Cultivation).
