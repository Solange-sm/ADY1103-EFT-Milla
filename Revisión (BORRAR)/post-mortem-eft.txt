# Post-mortem de referencia · EFT

> Documento de referencia para la EFT. Las cifras son el punto de partida de tus cálculos en el paso 11 (dashboard de Costos y Pérdidas) y en el paso 15 (proyección). Si el docente publica otro post-mortem, usa ese y ajusta tu justificación.

## 1. Resumen

Incidente de Nivel 1 en el servicio transaccional de la empresa. Durante 8 minutos, las respuestas con error 5xx llegaron al 35 % del tráfico y la mitad de las peticiones superó los 2 segundos. Los clientes detectaron el problema antes que el equipo técnico. El servicio se recuperó con un reinicio controlado de sus procesos.

## 2. Cronología

Minutos contados desde el inicio del registro.

| Minuto | Evento |
|---|---|
| 0 a 3 | Operación normal. Respuestas 5xx cerca del 0,5 %. |
| 3 | La resolución DNS hacia el proveedor externo de autorizaciones sube de 1 a 15 ms a 150 a 400 ms. |
| 3 a 5 | Los procesos reintentan sin límite, acumulan descriptores de archivo y crean más hilos. Los errores 5xx suben. |
| 5 | Máximo del incidente: 35 % de respuestas 5xx y 50 % de peticiones lentas. |
| 7 | Soporte recibe reclamos de clientes. No hay alarma ni dashboard que lo muestre. |
| 9 | Se identifica la causa: reintentos sin límite contra el proveedor externo con DNS lento. |
| 11 | Reinicio controlado de los procesos. La tasa de errores empieza a bajar. |
| 13 | Régimen normal. |

## 3. Causa raíz

Reintentos sin límite contra un proveedor externo con resolución DNS lenta. Los procesos acumularon descriptores de archivo y hilos hasta agotar sus recursos. Entonces las peticiones fallaron con 5xx o tardaron más de 2 segundos. Las señales de infraestructura del proceso (descriptores, hilos y DNS) cambiaron antes que las de negocio.

## 4. Acuerdos y niveles de servicio afectados

| Acuerdo o indicador | Objetivo de referencia | Comportamiento durante el incidente |
|---|---|---|
| SLA de disponibilidad del servicio transaccional | 99 % mensual | El incidente consume presupuesto de error del mes. |
| SLO de respuestas 5xx | Menor o igual a 1 % por minuto | Superado desde el minuto 3 hasta el 13. Llegó al 35 % en el máximo. |
| SLO de latencia p95 | Menor o igual a 1 s | Superado. La mitad de las peticiones tardó entre 2 y 5 s en el máximo. |

## 5. Impacto económico por rubro

Fórmula: **pérdida total = transacciones no completadas × ticket promedio + penalidades SLA + horas de recuperación × 4 personas × USD 60/h**.

| Rubro | Ticket promedio (USD) | Transacciones no completadas | Pérdida por transacciones (USD) | Penalidades SLA (USD) | Horas de recuperación | Costo de recuperación (USD) | Pérdida total (USD) |
|---|---|---|---|---|---|---|---|
| Banco | 45 | 1.800 | 81.000 | 8.000 | 6 | 1.440 | 90.440 |
| Clinica | 120 | 260 | 31.200 | 6.000 | 4 | 960 | 38.160 |
| Fintech | 30 | 2.400 | 72.000 | 10.000 | 5 | 1.200 | 83.200 |
| Ecommerce | 55 | 1.100 | 60.500 | 3.000 | 5 | 1.200 | 64.700 |
| Contabilidad | 80 | 300 | 24.000 | 4.000 | 3 | 720 | 28.720 |

Usa la fila de tu rubro. El rubro del simulador (`--rubro`) y el del inyector de costos deben ser el mismo. Los nombres van sin tilde porque son valores de la dimensión `Rubro` del inyector y del simulador.

## 6. Frecuencia

El registro histórico muestra 3 incidentes de este tipo al año. Úsalo para proyectar las pérdidas evitables.

## 7. Nota de alcance

El simulador reproduce la forma del incidente (tiempos, tasas, fugas de recursos y latencias), no sus montos. Las pérdidas se calculan con la tabla de la sección 5, no con las mermas que registra el simulador.
