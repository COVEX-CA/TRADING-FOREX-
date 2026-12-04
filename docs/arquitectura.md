# Arquitectura propuesta

Mantener separadas la lectura de datos, la generación de señales y la simulación permite probar cada parte con entradas controladas. Las rutas de código son propuestas para cuando se elija el lenguaje.

| Ruta | Responsabilidad |
| --- | --- |
| `src/data/` | Cargar, normalizar y validar datos de mercado. |
| `src/strategies/` | Generar señales a partir de los datos disponibles en cada instante. |
| `src/risk/` | Calcular el tamaño de posición y aplicar límites configurables. |
| `src/backtesting/` | Simular órdenes y posiciones, aplicar costes y registrar operaciones. |
| `src/reporting/` | Calcular métricas y exportar resultados por ejecución. |
| `tests/` | Comprobar componentes y reproducir un caso completo con datos sintéticos. |

## Flujo

1. Cargar el histórico y validar símbolos, zonas horarias, duplicados y huecos.
2. Avanzar cronológicamente y entregar a la estrategia solo los datos disponibles en ese instante.
3. Aplicar las reglas de riesgo y simular la ejecución con el modelo de costes configurado.
4. Registrar operaciones, curva de capital y métricas. Guardar junto al informe el periodo, la fuente de datos, los parámetros y la revisión de código utilizada.

Si una señal depende del cierre de una vela, el simulador deberá usar un instante de ejecución posterior compatible con los datos disponibles. La integración con un bróker se evaluará cuando estén definidos sus requisitos.
