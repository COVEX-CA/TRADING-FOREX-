# Datos de mercado

Guardar los históricos de trabajo en `data/raw/` y las series normalizadas en `data/processed/`. Registrar para cada conjunto la fuente, el par, la granularidad, el periodo y las condiciones de uso.

Para un primer backtest por velas, proponer un registro con símbolo, marca temporal en UTC, apertura, máximo, mínimo y cierre. Documentar si la marca corresponde a la apertura o al cierre de la vela y si los precios corresponden a bid, ask o punto medio. Si la fuente incluye spread, indicar su unidad.

Las muestras sintéticas pequeñas que acompañen a las pruebas pueden guardarse en `tests/fixtures/`.
