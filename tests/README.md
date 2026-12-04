# Pruebas iniciales

| Componente | Casos para la primera entrega |
| --- | --- |
| Datos | Orden cronológico, duplicados, huecos, zonas horarias y coherencia de los precios de cada vela. |
| Estrategia | Una señal generada en un instante usa únicamente información disponible hasta ese instante. |
| Riesgo | Tamaño calculado según la configuración y rechazo de órdenes que superen los límites. |
| Simulación | Ciclo completo de una operación con precios, costes, saldo y posición final comprobables a mano. |
| Reproducibilidad | Dos ejecuciones con los mismos datos y parámetros producen el mismo registro de operaciones y las mismas métricas. |

Guardar en `tests/fixtures/` las series sintéticas y documentar el resultado esperado de cada caso.
