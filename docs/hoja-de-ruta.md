# Hoja de ruta

| Fase | Entrega | Criterio de aceptación |
| --- | --- | --- |
| 1. Alcance y datos | Elegir un par, una temporalidad y una fuente. Documentar el contrato de datos y preparar una muestra sintética. | El validador identifica fechas inválidas, duplicados y huecos según el calendario definido. |
| 2. Simulador | Implementar el ciclo de una orden, el tamaño de posición y los costes de ejecución. | Un caso sintético comprueba las operaciones, los costes y el saldo final esperados. |
| 3. Estrategia de referencia | Ejecutar una estrategia sencilla e informar de rentabilidad, caída máxima y número de operaciones. | El informe documenta costes y parámetros. La misma configuración y los mismos datos reproducen el resultado. |
| 4. Evaluación | Reservar un periodo fuera de muestra y comparar los resultados bajo distintos supuestos de costes. | El informe identifica los periodos y permite reproducir las evaluaciones. |

## Decisiones abiertas

- Objetivo final del proyecto y usuarios previstos.
- Par inicial, temporalidad y proveedor de históricos.
- Lenguaje de implementación y plataforma objetivo.
- Reglas de la primera estrategia y modelo de ejecución.
- Alcance de una posible integración con una cuenta demo.
