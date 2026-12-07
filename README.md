
# ADY1103-EFT: Observabilidad integral y FinOps en Banco Cordillera 
**Autora** Solange Milla
**Asignatura:** ADY1103 - Monitoreo y Observabilidad.
**Infraestructura:** AWS EC2 `Cordillera-EFT` (`t3.small`, `us-east-1`) + Stack Prometheus / Grafana / CloudWatch / SNS

---

## Declaración de uso de IA
- **Herramienta utilizada:** Gemini
- **Propósito:** Apoyo en la sintaxis de las consultas en PromQL, y revisión del estilo técnico de los documentos (`README.md` y `justificacion-arquitectura.md`).
- **Prompts utilizados:**
 - Valida las consultas PromQL para detectar saturación de descriptores de archivos, hilos de proceso y latencia P95 sobre el simulador de métricas.
 - Revisa la estructura de la tabla explicativa del archivo `agente.json` de CloudWatch Agent.
 - Organiza y formatea en sintaxis Markdown para un archivo README.md de GitHub la siguiente información técnica del proyecto, convirtiendo las especificaciones del agente y métricas en tablas comparativas limpias y las consultas PromQL en bloques de código, manteniendo los datos y configuraciones originales."
---

## 1. Introducción
**Banco Cordillera** es una entidad financiera dedicada a la banca digital y al procesamiento ininterrumpido de transferencias electrónicas de fondos. Al operar en un sector que exige mantener la disponibilidad del servicio, reducir los tiempos de respuesta en cada una de las transacciones y contar con un registro detallado ante posibles incidentes, son factores claves para resguardar la confianza de los usuarios y también cumplir con las exigencias de los organismos reguladores. 

El presente repositorio presenta el diseño, despliegue y la documentación técnica de una solución híbrida de observabilidad integral y FinOps. Esta propuesta se crea con la finalidad de resolver la falta de visibilidad en tiempo real detectada luego de una falla crítica de nivel 1 en el sistema central de transacciones. 

---

## 2. Planteamiento del problema
### Análisis del Post-Mortem (`post-mortem-eft.md`)
El incidente que ocurrió en el Banco, se debió a que el sistema de transacciones experimentó una caída importante causada por problemas en su infraestructura base. El consumo excesivo de descriptores de archivos abiertos  (`process_fds_open`), el bloqueo en la gestión de hilos  (`process_theads`) y los retrasos al resolver consultas DNS avanzaron sin emitir avisos tempranos, desencadenando interrupciones generalizadas del servicio y múltiples errores HTTP 5xx. Como no existía monitreo integrado que vinculara el estado de la infraestructura, el rendimiento de la aplicación y los costos asociados, el equipo técnico recién detecto el problema luego de los reclamos de los usuarios por el fallo en las transferencias. 

### SLA y SLO Vulnerados
| Nivel de Acuerdo / Objetivo | Compromiso Operativo (Rubro Banco) | Impacto Registrado en el Incidente |
|---|---|---|
| **SLA (Acuerdo de Nivel de Servicio)** | Disponibilidad continua de canales digitales y transferencias TEF comprometida con clientes y reguladores. | Incumplimiento contractual directo, gatillando multas regulatorias por indisponibilidad. |
| **SLO 1 – Disponibilidad** | $\ge 99,0\%$ de peticiones exitosas (tasa máxima de error $\le 1,0\%$). | Caída abrupta de disponibilidad bajo el umbral mínimo; **1.800 transacciones fallidas** en la ventana del incidente. |
| **SLO 2 – Latencia (P95)** | Percentil 95 de tiempo de respuesta $< 1,0\text{ segundo}$. | Degradación severa de tiempos de respuesta por saturación de hilos y esperas de red antes de los timeouts 5xx. |
| **Impacto Económico Directo** | Mitigación de pérdidas operativas y reputacionales. | **USD 81.000** en transacciones detenidas (`1.800 × USD 45`) + **USD 8.000** en penalidades SLA − **USD 1.440** de recuperación = **USD 90.440 de pérdida neta por incidente** (**USD 271.320/año** proyectados a 3 incidentes anuales). |

---

## 3. Objetivos de la observabilidad
1. **Eliminar la ceguera de infraestructura:** Monitorear de forma frecuente (cada 15 s en Prometheus y 60 s en CloudWatch Agent) los recursos críticos del sistema operativo y procesos (`FDs`, hilos, CPU, RAM y disco) para anticipar cuellos de botella antes de que afecten al cliente.
2. **Asegurar la trazabilidad transaccional End-to-End:** Centralizar los logs estructurados del core bancario en AWS CloudWatch Logs, extrayendo métricas personalizadas en tiempo real y disparando notificaciones automáticas vía Amazon SNS en menos de 1 minuto.
3. **Establecer gobierno financiero:** Organizar la infraestructura en la nube mediante reglas claras de etiquetado (`tags`), monitorear dimensiones de gasto (`Tiempo`, `Service`, `Region`) e implementar alarmas presupuestarias preventivas que justifiquen técnicamente el retorno de inversión.

---

## 4 Desarrollo de la solución
### 4.1 Arquitectura Integral Implementada
```text
+-------------------------------------------------------------------+
|               EC2: Cordillera-EFT (t3.small - us-east-1)          |
|                                                                   |
|  [Simulador Core Banco]                                           |
|    |-- /metrics (9101) ----> [Prometheus :9090] ----> [Grafana]   |
|    |-- sre_transactions.log -> [CloudWatch Agent]     (:3000)     |
+--------------------------------------|----------------------------+
                                       |
                                       v
+-------------------------------------------------------------------+
|                      AWS CloudWatch & FinOps                      |
|                                                                   |
|  [Log Group: /sre-lab/transacciones]                              |
|    |-- Filtro Métrico (errores-5xx-eft) -> [SRELab/Incidente]     |
|                                               |                   |
|  [Métricas Host: SRELab/EC2]                  v                   |
|  [Telemetría Costos: FinOpsLab/Costos] -> [CloudWatch Alarms]     |
|                                               |                   |
|                                               v                   |
|                                     [Amazon SNS -> Email SRE]     |
+-------------------------------------------------------------------+

```
### 4.2 Métricas de Infraestructura y Consultas PromQL

Se desplegó el stack contenedorizado mediante docker-compose.yml y prometheus.yml (ambos comentados línea por línea en la raíz del repositorio) con un intervalo de recolección (scrape_interval) de 15 segundos sobre el endpoint de telemetría del simulador (172.17.0.1:9101).

Para aislar fallas críticas en infraestructura se construyeron 3 consultas PromQL optimizadas:
1. Detección de agotamiento de descriptores de archivo (Ventana móvil de 5 minutos):
```promql
max by (rubro) (max_over_time(process_fds_open[5m]))
```
Propósito: Identificar el pico máximo de descriptores abiertos por rubro en los últimos 5 minutos, alertando fugas de sockets o archivos antes de alcanzar el límite del kernel (ulimit).
2. Cálculo de latencia Percentil 95 (P95) por endpoint:
```promql
histogram_quantile(0.95, sum by (le, endpoint) (rate(http_request_duration_seconds_bucket[5m])))
```
Propósito: Agregar los buckets de histograma mediante rate() y sum by (le, endpoint) para evaluar con precisión si el 95 % de las transferencias cumple el SLO de < 1 s.
3. Monitoreo de saturación de hilos de ejecución
```promql
max by (rubro) (process_threads)
```
Propósito: Detecta bloqueos o creación descontrolada de hilos en el proceso aplicativo antes de que degraden la CPU.

### 4.3 Instrumentación, Logs y Trazabilidad End-to-End en AWS
Documentación Técnica de agente.json (Amazon CloudWatch Agent)
Debido a que el formato JSON estándar no permite comentarios en línea (# o //) sin invalidar su sintaxis, el archivo agente.json se mantiene puro en la raíz del repositorio y se documenta cada uno de sus bloques a continuación:

| Bloque / Clave JSON | Configuración Aplicada | Lógica Técnica y Propósito SRE |
| :--- | :--- | :--- |
| `agent` | `"metrics_collection_interval": 60`, `"run_as_user": "root"` | Define un ciclo de muestreo base de 60 segundos para las métricas del sistema operativo y otorga permisos de lectura sobre archivos de registro y métricas de kernel. |
| `metrics.namespace` | `"SRELab/EC2"` | Aísla las métricas personalizadas de infraestructura en un espacio de nombres dedicado dentro de CloudWatch Metrics, facilitando su integración con Grafana y el Dashboard Unificado. |
| `metrics.append_dimensions` | `"InstanceId": "${aws:InstanceId}"` | Inyecta dinámicamente el identificador único de la instancia EC2 (`i-0edae357e4bc0c963`) como dimensión, permitiendo filtrar y correlacionar el consumo de recursos por nodo específico. |
| `metrics.metrics_collected.mem` | `"measurement": ["mem_used_percent"]`, `"metrics_collection_interval": 60` | Extrae el porcentaje real de memoria RAM utilizada en Ubuntu (métrica que AWS EC2 no expone por defecto a nivel de hipervisor), clave para detectar fugas de memoria o saturación antes de un *Out-Of-Memory*. |
| `metrics.metrics_collected.disk` | `"measurement": ["used_percent"]`, `"metrics_collection_interval": 60`, `"resources": ["/"]` | Monitorea cada 60 segundos el porcentaje de ocupación del volumen raíz (`/`), previniendo caídas silenciosas por agotamiento de almacenamiento debido al crecimiento de los registros transaccionales. |
| `logs.logs_collected.files.collect_list` | `"file_path": "/home/ubuntu/10_Evaluacion_Final_Transversal/sre_transactions.log"` | Apunta directamente al archivo JSON estructurado generado en tiempo real por el simulador del core bancario de Banco Cordillera, capturando cada evento mediante lectura continua (*tail*). |
| `log_group_name`, `log_stream_name` y `retention_in_days` | `"/sre-lab/transacciones"`, `"{instance_id}"`, `"retention_in_days": 7` | Centraliza los eventos en el grupo de registros `/sre-lab/transacciones` bajo el flujo identificado por el ID de la instancia con una política de retención de 7 días (optimizando costos FinOps de almacenamiento de logs) y habilitando el filtro métrico `errores-5xx-eft`. |

### Secuencia de Trazabilidad del Incidente en CloudWatch y SNS
Ante la simulación de falla `(--incidente)`, el pipeline procesa cada error en menos de un minuto siguiendo esta cadena verificada:
1. **Origen del Log:** El simulador escribe eventos JSON con `"level": "ERROR"` y `"status_code": 500/503` en `sre_transactions.log` `(evidencias/trazabilidad/01.png)`.
2. **Ingesta Centralizada:** El agente transmite las trazas en tiempo real al Log Group `/sre-lab/transacciones` (evidencias/trazabilidad/02.png).
3. **Filtro Métrico** (errores-5xx-eft): Evalúa el patrón `{ $.level = "ERROR" }` y publica el conteo en la métrica personalizada `SRELab/Incidente` -> `EventosIncidente` (evidencias/trazabilidad/03.png).
4. **Disparo de Alarma (alarma-errores-incidente-eft)**: Configurada con umbral `>= 12 errores/min` (equivalente al `1%` de error tolerable sobre `1.200 req/min`), transiciona de `OK` a `ALARM` (evidencias/trazabilidad/04.png.)
5. **Notificación Inmediata:** Ejecuta la acción hacia el tópico SNS `Alertas-Criticas-SRE`, entregando el correo de alerta al ingeniero de guardia (evidencias/trazabilidad/05.png).
6. **Dashboard Unificado AWS CloudWatch:** Consolida en un único tablero ejecutivo las métricas de host `(SRELab/EC2)`, errores de aplicación `(SRELab/Incidente)`, estado de alarmas y consultas en vivo de Logs Insights (evidencias/trazabilidad/06.png).

### 4.4 Estrategia FinOps y Relación Costo-Beneficio
* **Taxonomía de etiquetado `(tags)`:** Se etiquetaron todos los recursos desplegados `(EC2, Security groups, SNS Topic y CloudWatch Alarms)` bajo el estándar corporativo:

| Clave (Key) | Valor (Value) | Propósito FinOps / Operacional |
| :--- | :--- | :--- |
| `Project` | `ADY1103-EFT` | Identifica el proyecto académico y centro de imputación de costos. |
| `Rubro` | `Banco` | Segmenta las métricas y costos asociados al caso Banco Cordillera. |
| `Environment` | `Produccion` | Diferencia el entorno productivo para políticas de alertas y retención. |
| `Owner` | `Solange Milla` | Asigna responsabilidad operativa y trazabilidad directa sobre los recursos. |

* **Costo del Entorno vs. Pérdidas Evitadas:**
  * **Costo mensual estimado del entorno de observabilidad:** `USD 23,50 / mes` (`USD 282,00 / año`), compuesto por instancia EC2 `t3.small` 24/7 (`USD 15,18`), CloudWatch Logs con retención de 7 días (`USD 2,70`), métricas personalizadas y dashboards (`USD 5,30`) y alarmas/SNS (`USD 0,32`) según precios públicos de `us-east-1`.
  * **Pérdidas evitables del Post-Mortem:** `USD 90.440` por incidente (`USD 271.320 / año` considerando 3 incidentes anuales).
  * **Relación Beneficio-Costo:** `962 : 1` (la solución se financia completamente evitando apenas el `0,1 %` de un único incidente).
    
* **Control Presupuestario (`alarma-costo-eft`):** Sobre la telemetría histórica de `FinOpsLab/Costos` (donde Banco Cordillera registra `USD 9,02` en 13 días: `USD 7,23` en Producción y `USD 1,79` en Desarrollo), se configuró una alarma preventiva sobre el servicio de mayor consumo (**RDS Producción**, presupuesto de referencia `USD 860,77 / mes` o `USD 28,69 / día`) con umbral horario de `1,60 USD/h` (por encima de `Media + 3σ = 1,498 USD/h`) para interceptar desviaciones desde la primera hora.
* **Optimización Propuesta:** Apagado programado (*Instance Scheduler*) del entorno de Desarrollo fuera de horario laboral (reduciendo su operación en `67,4 %`), generando un ahorro estimado del `50 %` sobre el gasto de Desarrollo (`~USD 35–45 / mes` en entorno productivo real).

> *Nota:* El desglose financiero completo, las dimensiones de costo y las limitaciones académicas del rol `LabRole` se detallan en [`justificacion-arquitectura.md`](justificacion-arquitectura.md).

### 4.5 Dashboards implementados y evidencias dinámicas
Se diseñaron **3 dashboards especializados en Grafana** con al menos 3 paneles de distinto tipo cada uno, unidades explícitas y semaforización basada en los SLO:

| Dashboard | Audiencia y Enfoque | Paneles y Semaforización | Evidencia Dinámica (Video / GIF) |
| :--- | :--- | :--- | :--- |
| **1. Infraestructura** | Ingeniería SRE (técnico) | Uso de CPU, Memoria RAM (`mem_used_percent`), Disco (`/`), Descriptores de Archivo abiertos (FDs), Hilos de proceso y Latencia P95 con umbrales en verde (`< 0,5 s`), amarillo (`0,5–1,0 s`) y rojo (`> 1,0 s`). | Ver demostración en `evidencias/dashboards/` |
| **2. Negocio y Alertas SLO** | Gerencia de Operaciones y SRE | Disponibilidad porcentual en tiempo real (rojo `< 99%`), tasa de peticiones por segundo (RPS), errores HTTP `5xx` y estado de la regla de alerta `Alerta-SLO-5xx-Banco` pasando a `Firing`. | Ver demostración en `evidencias/dashboards/` |
| **3. Costos y Pérdidas (FinOps)** | Dirección Ejecutiva y Finanzas | Gasto acumulado por ambiente (`Produccion` vs. `Desarrollo`), desglose horario por servicio (`RDS`, `EC2`, `Lambda`, `APIGateway`), impacto económico proyectado del incidente y comparación frente al costo de observabilidad. | Ver demostración en `evidencias/dashboards/` |

### 6 Conclusiones
La implementación de esta arquitectura híbrida demuestra que combinar la recolección de alta frecuencia de Prometheus y Grafana con la centralización de logs, métricas personalizadas y alertas desacopladas de AWS CloudWatch y SNS permite resolver la falta de visibilidad durante fallas críticas. Al vincular en tiempo real el comportamiento de la infraestructura con el rendimiento del negocio y el consumo en la nube, **Banco Cordillera** pasa de una gestión reactiva con pérdidas de  `USD  90.440 ` por cada caída para operar bajo un modelo preventivo capaz de detectar anomalías en su primer minuto y proteger  `USD 271.320 ` anuales con una inversión operativa de apenas  `USD 23,50 ` al mes.




