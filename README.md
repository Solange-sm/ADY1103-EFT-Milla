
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

**Banco Cordillera** es una entidad financiera dedicada a la banca digital y al procesamiento ininterrumpido de Transferencias Electrónicas de Fondos (TEF) en modalidad 24/7. Al operar en un sector que exige garantizar la continuidad operativa, mantener bajos tiempos de respuesta en cada transacción y contar con trazabilidad detallada ante incidentes, la observabilidad constituye un requisito crítico tanto para resguardar la confianza de los clientes como para cumplir con las exigencias de los organismos reguladores.

El presente repositorio presenta el diseño, despliegue y documentación técnica de una solución híbrida de **Observabilidad Integral y FinOps**, desarrollada para resolver la ceguera operativa detectada tras un incidente crítico de Nivel 1 en el sistema central de transacciones del banco.

---

## 2. Planteamiento del Problema

### Análisis del Post-Mortem (`post-mortem-eft.md`)
Durante el incidente registrado en **Banco Cordillera** (con una duración crítica de 8 minutos entre los minutos 3 y 11), el servicio transaccional sufrió una degradación severa originada en la infraestructura base: el retraso en la resolución DNS hacia el proveedor externo de autorizaciones (de $1\text{–}15\text{ ms}$ a $150\text{–}400\text{ ms}$) provocó reintentos sin límite que agotaron los descriptores de archivo abiertos (`process_fds_open`) y saturaron los hilos de ejecución (`process_threads`). Al no existir telemetría correlacionada entre infraestructura, aplicación y costos, los errores HTTP 5xx escalaron hasta el $35\%$ del tráfico y el equipo técnico recién detectó el problema en el minuto 7 tras los reclamos de los clientes.

### SLA y SLO Vulnerados

| Nivel de Acuerdo / Objetivo | Compromiso Operativo (Rubro Banco) | Impacto Registrado en el Incidente |
| :--- | :--- | :--- |
| **SLA (Acuerdo de Nivel de Servicio)** | Disponibilidad continua del servicio transaccional (`99,0 %` mensual comprometido con clientes y reguladores). | Incumplimiento contractual directo, consumiendo el presupuesto de error mensual y gatillando multas regulatorias. |
| **SLO 1 – Disponibilidad / Errores 5xx** | `≥ 99,0 %` de peticiones exitosas (tasa máxima de error 5xx `≤ 1,0 %` por minuto). | Superado entre los minutos 3 y 13, alcanzando un pico de `35 %` de **errores 5xx** y **1.800 transacciones no completadas**. |
| **SLO 2 – Latencia (P95)** | Percentil 95 de tiempo de respuesta `≤ 1,0 segundo`. | Superado; la mitad de las peticiones tardó entre 2 y 5 segundos en el punto máximo del incidente. |
| **Impacto Económico Directo** | Mitigación de pérdidas operativas y contractuales. | **USD 81.000** por transacciones fallidas (`1.800 × USD 45`) + **USD 8.000** en penalidades SLA + **USD 1.440** en recuperación (`6 h × 4 personas × USD 60/h`) = **USD 90.440 de pérdida total por incidente** (**USD 271.320/año** proyectados a 3 incidentes anuales). |

> **Continuidad con la EP1 (Plan de Madurez):** En la Evaluación Parcial 1, **Banco Cordillera** operaba bajo acuerdos transitorios de estabilización (**SLO de disponibilidad 97 % / SLA 95 %** y latencia **< 1,5 s**) debido a la crisis inicial del día 21. Tras ejecutar el plan de mejora continua proyectado en dicha evaluación, la plataforma de transferencias TEF opera ahora bajo los **SLO objetivo de madurez bancaria: Disponibilidad ≥ 99 % (tasa máxima de error ≤ 1 %) y Latencia P95 < 1,0 s**.

---

## 3. Objetivos de la Observabilidad

1. **Eliminar la ceguera de infraestructura:** Monitorear en alta frecuencia (cada $15\text{ s}$ en Prometheus y $60\text{ s}$ en CloudWatch Agent) los recursos críticos del sistema operativo y procesos (`FDs`, hilos, CPU, RAM y disco) para anticipar cuellos de botella antes de que afecten al cliente.
2. **Asegurar la trazabilidad transaccional End-to-End:** Centralizar los logs estructurados del core bancario en AWS CloudWatch Logs, extrayendo métricas personalizadas en tiempo real y disparando notificaciones automáticas vía Amazon SNS en menos de 1 minuto.
3. **Establecer gobierno financiero (FinOps):** Categorizar la infraestructura cloud mediante una taxonomía estricta de etiquetas (`tags`), monitorear dimensiones de gasto (`Tiempo`, `Service`, `Region`) e implementar alarmas presupuestarias preventivas que justifiquen técnicamente el retorno de inversión.

---

## 4. Desarrollo de la Solución

### 4.1 Arquitectura Integral Implementada

```text
+-------------------------------------------------------------------+
|               EC2: Cordillera-EFT (t3.small - us-east-1)          |
|                                                                   |
|  [Simulador Core Banco]                                           |
|    |-- /metrics (:8000) ---> [Prometheus :9090] ----> [Grafana]   |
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
Correlación entre Capas `(Infraestructura → Aplicación → Costos)` 
De acuerdo con la causalidad demostrada en el post-mortem y la arquitectura del servicio, el incidente sigue una secuencia de propagación en tres niveles:
1. Capa de Infraestructura (Señal temprana): El retraso en DNS dispara los reintentos internos, provocando un aumento abrupto en los descriptores de archivo abiertos `(process_fds_open)` y en la contención de hilos `(process_threads)` antes de que caiga el servicio.
2. Capa de Aplicación y Negocio (Impacto al cliente): Al agotarse los recursos del proceso, la latencia P95 supera el umbral de $1,0\text{ s}$, la disponibilidad cae por debajo del $99\%$ y se generan ráfagas de errores HTTP 5xx registrados en `sre_transactions.log`.
3. Capa de Costos (UnblendedCost): En un entorno elástico productivo, los reintentos masivos, el aumento de conexiones concurrentes y el volumen extra de ingesta de logs incrementan el consumo horario en servicios como `RDS`, `EC2` y `CloudWatch`. (Nota metodológica: Esta relación se sustenta como causalidad técnica de arquitectura y evidencia del post-mortem, dado que la serie de costos del laboratorio es histórica y no una facturación medida en vivo durante la simulación).

### 4.2 Métricas de Infraestructura y Consultas PromQL

Se desplegó el stack contenedorizado mediante `docker-compose.yml` y `prometheus.yml` (ambos comentados línea por línea en la raíz del repositorio) con un intervalo de recolección (`scrape_interval`) de **15 segundos** sobre el endpoint de telemetría del simulador (`http://localhost:8000/metrics`).

Para aislar fallas críticas en infraestructura se construyeron **3 consultas PromQL optimizadas**:

1. **Detección de agotamiento de descriptores de archivo (Ventana móvil de 5 minutos):**
   ```promql
   max by (rubro) (max_over_time(process_fds_open[5m]))
   ```
   *Propósito:* Identificar el pico máximo de descriptores abiertos por rubro en los últimos 5 minutos, alertando fugas de sockets o archivos antes de alcanzar el límite del kernel (`ulimit`).

2. **Cálculo de latencia Percentil 95 (P95) por endpoint:**
   ```promql
   histogram_quantile(0.95, sum by (le, endpoint) (rate(http_request_duration_seconds_bucket[5m])))
   ```
   *Propósito:* Agregar los buckets de histograma mediante `rate()` y `sum by (le, endpoint)` para evaluar con precisión si el 95 % de las transferencias cumple el SLO de $\le 1,0\text{ s}$.

3. **Monitoreo de saturación de hilos de ejecución:**
   ```promql
   max by (rubro) (process_threads)
   ```
   *Propósito:* Detectar bloqueos o creación descontrolada de hilos en el proceso aplicativo antes de que degraden la CPU.

* **Evidencias de Prometheus (`evidencias/prometheus/`):**
  * ![Targets Activos UP](evidencias/prometheus/01_targets.png)
  * ![Ingesta de Series](evidencias/prometheus/02_ingesta.png)
  * ![Consulta PromQL Descriptores de Archivo](evidencias/prometheus/03_promql_fds.png)
  * ![Consulta PromQL Latencia P95](evidencias/prometheus/04_promql_latencia.png)
  * ![Consulta PromQL Hilos](evidencias/prometheus/05_promql_hilos.png)

---

### 4.3 Instrumentación, Logs y Trazabilidad End-to-End en AWS

#### Documentación Técnica de `agente.json` (Amazon CloudWatch Agent)
Dado que el formato JSON estándar no admite comentarios en línea (`#` o `//`) sin invalidar su sintaxis, el archivo `agente.json` se mantiene puro en la raíz del repositorio y se documenta cada uno de sus bloques a continuación:

| Bloque / Clave JSON | Configuración Aplicada | Lógica Técnica y Propósito SRE |
| :--- | :--- | :--- |
| `agent` | `"metrics_collection_interval": 60`, `"run_as_user": "root"` | Define un ciclo de muestreo base de 60 segundos para las métricas del sistema operativo y otorga permisos de lectura sobre archivos de registro y métricas de kernel. |
| `metrics.namespace` | `"SRELab/EC2"` | Aísla las métricas personalizadas de infraestructura en un espacio de nombres dedicado dentro de CloudWatch Metrics, facilitando su integración con Grafana y el Dashboard Unificado. |
| `metrics.append_dimensions` | `"InstanceId": "${aws:InstanceId}"` | Inyecta dinámicamente el identificador único de la instancia EC2 (`i-0edae357e4bc0c963`) como dimensión, permitiendo filtrar y correlacionar el consumo de recursos por nodo específico. |
| `metrics.metrics_collected.mem` | `"measurement": ["mem_used_percent"]`, `"metrics_collection_interval": 60` | Extrae el porcentaje real de memoria RAM utilizada en Ubuntu (métrica que AWS EC2 no expone por defecto a nivel de hipervisor), clave para detectar fugas de memoria o saturación antes de un *Out-Of-Memory*. |
| `metrics.metrics_collected.disk` | `"measurement": ["used_percent"]`, `"metrics_collection_interval": 60`, `"resources": ["/"]` | Monitorea cada 60 segundos el porcentaje de ocupación del volumen raíz (`/`), previniendo caídas silenciosas por agotamiento de almacenamiento debido al crecimiento de los registros transaccionales. |
| `logs.logs_collected.files.collect_list` | `"file_path": "/home/ubuntu/10_Evaluacion_Final_Transversal/sre_transactions.log"` | Apunta directamente al archivo JSON estructurado generado en tiempo real por el simulador del core bancario de **Banco Cordillera**, capturando cada evento mediante lectura continua (*tail*). |
| `log_group_name`, `log_stream_name` y `retention_in_days` | `"/sre-lab/transacciones"`, `"{instance_id}"`, `"retention_in_days": 7` | Centraliza los eventos en el grupo de registros `/sre-lab/transacciones` bajo el flujo identificado por el ID de la instancia con una política de retención de 7 días (optimizando costos FinOps de almacenamiento de logs) y habilitando el filtro métrico `errores-5xx-eft`. |

#### Secuencia de Trazabilidad del Incidente en CloudWatch y SNS
Ante la simulación de falla (`--incidente`), el pipeline procesa cada error en menos de un minuto siguiendo esta secuencia verificada en `evidencias/trazabilidad/`:

1. **Evento JSON en el Log Stream (`01.png`):** Registro estructurado con `"level": "ERROR"`, `"endpoint": "/api/login"`, `"status_code": 500` y `"rubro": "Banco"` ingestado desde `sre_transactions.log`.
   ![Evento JSON en Log Stream](evidencias/trazabilidad/01.png)
2. **Grupo de Registros Centralizado (`02.png`):** Log Group `/sre-lab/transacciones` con retención de 1 semana y flujo activo `i-0edae357e4bc0c963`.
   ![Log Group Centralizado](evidencias/trazabilidad/02.png)
3. **Filtro Métrico (`03.png`):** Regla `errores-5xx-eft` con patrón `{ $.level = "ERROR" }` que publica el conteo en la métrica personalizada `SRELab/Incidente` $\rightarrow$ `EventosIncidente`.
   ![Filtro Métrico CloudWatch](evidencias/trazabilidad/03.png)
4. **Disparo de Alarma (`04.png`):** Alarma `alarma-errores-incidente-eft` configurada con umbral `EventosIncidente >= 12` en `1 minuto` (umbral de referencia correspondiente al $1\%$ de error tolerable sobre un tráfico nominal de $1.200\text{ req/min}$), transicionando de `OK` a `En modo alarma` al alcanzar 33 eventos/min.
   ![Disparo de Alarma CloudWatch](evidencias/trazabilidad/04.png)
5. **Historial de Ejecución y Acción SNS (`05.png`):** Registro de auditoría que confirma la transición de estado y la ejecución exitosa de la acción hacia el tópico `arn:aws:sns:us-east-1:...:Alertas-Criticas-SRE`.
   ![Historial de Transiciones Alarma](evidencias/trazabilidad/05.png)
6. **Notificación Entregada al Soporte (`06.png`):** Correo electrónico recibido desde `AWS Notifications` detallando la superación del umbral y el enlace directo a la alarma.
   ![Correo SNS Recibido](evidencias/trazabilidad/06.png)

#### Dashboard Unificado en AWS CloudWatch (`evidencias/dashboards/Unificado.png`)
Se implementó el tablero ejecutivo **`Unificado-BancoCordillera`**, compuesto por **4 widgets heterogéneos** que centralizan la telemetría del incidente:

* **Tabla de Logs Insights (`Errores por minuto - /sre-lab/transacciones`):** Lista en tiempo real los eventos con `level = ERROR`, mostrando `@timestamp`, `endpoint`, `status_code` (`500`, `502`, `503`) y `duration_ms` (milisegundos).
* **Gráfico de Serie Temporal (`EventosIncidente`):** Muestra el conteo por minuto de errores extraídos desde el filtro métrico en el namespace `SRELab/Incidente` (unidad: conteo de eventos/minuto).
* **Gráfico Multivariable de Negocio (`SRELab/BusinessAPI`):** Correlaciona simultáneamente `ApiLatency` (ms), `ApiErrors` (conteo) y `ApiAvailability` (%) durante la ventana del incidente.
* **Widget de Estado de Alarma (`Estado alarma - errores incidente`):** Visualiza en tiempo real el semáforo operativo de `alarma-errores-incidente-eft`.

![Dashboard Unificado AWS CloudWatch](evidencias/dashboards/Unificado.png)

---

### 4.4 Estrategia FinOps y Relación Costo-Beneficio

* **Taxonomía de Etiquetado (`Tags`):** Todos los recursos desplegados (`EC2`, `Security Group`, `Log Group`, `SNS Topic` y `CloudWatch Alarms`) fueron etiquetados bajo el estándar corporativo (respaldado en `evidencias/gobernanza/`):

| Clave (Key) | Valor (Value) | Propósito FinOps / Operacional |
| :--- | :--- | :--- |
| `Project` | `ADY1103-EFT` | Identifica el proyecto académico y centro de imputación de costos. |
| `Rubro` | `Banco` | Segmenta las métricas y costos asociados al caso Banco Cordillera. |
| `Environment` | `Produccion` | Diferencia el entorno productivo para políticas de alertas y retención. |
| `Owner` | `Solange Milla` | Asigna responsabilidad operativa y trazabilidad directa sobre los recursos. |

* **Costo del Entorno vs. Pérdidas Evitadas:**
  * **Costo mensual estimado del entorno de observabilidad:** **USD 23,50 / mes** (**USD 282,00 / año**), compuesto por instancia EC2 `t3.small` 24/7 (`USD 15,18`), CloudWatch Logs con retención de 7 días (`USD 2,70`), métricas personalizadas y dashboards (`USD 5,30`) y alarmas/SNS (`USD 0,32`) según precios públicos de `us-east-1`.
  * **Pérdidas evitables del Post-Mortem:** **USD 90.440** por incidente (**USD 271.320 / año** considerando 3 incidentes anuales).
  * **Relación Beneficio-Costo Proyectada:** **962 : 1** (`USD 271.320 / USD 282`), bajo el supuesto operativo de que la alerta temprana en el primer minuto permite contener el incidente antes de que escale al colapso de 1.800 transacciones por evento.

* **Control Presupuestario (`alarma-costo-eft`):** A partir de la telemetría real extraída de CloudWatch (`FinOpsLab/Costos` / `UnblendedCost`, estadística `Sum` horaria) durante los últimos 13 días, el rubro **Banco** registra un gasto acumulado de **USD 9,02** (**USD 7,23** en Producción y **USD 1,79** en Desarrollo). Dentro de Producción, el servicio de mayor consumo es **RDS** (**USD 2,93** acumulados en la muestra, con una tasa media de **`1,466 USD/h`**, un máximo observado de **`1,477 USD/h`** y una cota estadística `Media + 3σ` de **`1,498 USD/h`**).
  * Siguiendo la referencia del análisis horario, se configuró en CloudWatch la alarma `alarma-costo-eft` sobre **RDS Producción** con período de **1 hora (`3.600 s`)**, estadística `Sum` y un umbral definido en **`1,60 USD/h`** (criterio técnico ubicado por encima del máximo observado de `1,477 USD/h` y de `Media + 3σ = 1,498 USD/h`). *(Nota metodológica: Si se configurara una alarma de cierre presupuestario diario con período de `86.400 s`, el umbral debería definirse dividiendo el presupuesto mensual objetivo asignado entre 30 días).*

* **Detección de Anomalía Histórica en Desarrollo (`evidencias/costos/Anomalia_desarrollo.png`):** Al inspeccionar la serie horaria de `UnblendedCost` para la dimensión `Environment = Desarrollo` y `Service = EC2` durante los 13 días de muestra (`USD 0,54` acumulados, con `Media/h = 0,272 USD/h` y `Media + 3σ = 0,319 USD/h`), se identificaron dos comportamientos clave:
  1. **Ciclicidad operativa:** El consumo sigue un patrón de horario hábil de lunes a viernes (descendiendo a ~`0,05 USD/h` en noches y fines de semana como el tramo `28/11–30/11`), lo que fundamenta la aplicación de políticas de apagado programado.
  2. **Pico anómalo el `27/11` (`1,14 USD/h`):** La gráfica evidencia un salto abrupto de casi **4 veces** sobre su media horaria normal (`1,14 USD/h` frente a `0,272 USD/h`), motivando la creación de una alarma secundaria de control sobre Desarrollo (`FinOps-Banco-Desarrollo-EC2`) para evitar que recursos de prueba permanezcan activos sin supervisión.

* **Optimización Propuesta:** Mediante la segmentación por etiquetas (`Environment = Desarrollo`), se propone aplicar apagado programado (*Instance Scheduler*) fuera de horario laboral (reduciendo la operación mensual de `730 h` a `238 h`, es decir, `492 h` menos o un **`67,4 %`** de reducción de tiempo de cómputo). Dado que la muestra del laboratorio registra `USD 1,79` en Desarrollo durante 13 días, la estimación de ahorro de **`~USD 35–45/mes`** se presenta exclusivamente como un **escenario hipotético proyectado** (bajo el supuesto de un entorno productivo continuo donde Desarrollo represente un gasto base de `USD 70–90/mes`), sin constituir facturación real de AWS.

* **Evidencias FinOps (`evidencias/costos/`):**
  * ![Resumen Inyector FinOps](evidencias/costos/Resumen_inyector.png)
  * ![Anomalía en Desarrollo EC2](evidencias/costos/Anomalia_desarrollo.png)
  * ![Alarma Presupuestaria FinOps](evidencias/costos/Alarma_costos.png)

> *Nota:* El desglose financiero completo, las dimensiones de costo y las limitaciones académicas del rol `LabRole` se detallan en [`justificacion-arquitectura.md`](justificacion-arquitectura.md).

---

### 4.5 Dashboards Implementados y Evidencias Dinámicas

Se diseñaron **3 dashboards especializados en Grafana** con al menos 3 paneles de distinto tipo cada uno, unidades explícitas y semaforización basada en los SLO:

Se diseñaron **3 dashboards especializados en Grafana** (más el tablero unificado en AWS CloudWatch), cada uno con al menos 3 paneles heterogéneos, unidades explícitas y semaforización dinámica frente al incidente simulado:

| Dashboard | Audiencia y Enfoque | Paneles y Semaforización Observada en Ejecución | Evidencia Dinámica |
| :--- | :--- | :--- | :--- |
| **1. Infraestructura** | Ingeniería SRE (técnico) | **4 paneles:** Latencia P95 por endpoint (`2,70 s` y `2,55 s` en rojo al superar `1,0 s`), Descriptores de archivo (`474` en verde), Memoria RAM EC2 (`24,2 %`) y CPU del proceso subiendo sobre `70 %`. | [Ver video Infraestructura](evidencias/dashboards/infraestructura.mp4) |
| **2. Negocio y Alertas SLO** | Gerencia de Operaciones y SRE | **3 paneles + Alerta:** Disponibilidad TEF cayendo en rojo (`80,6 %` $\rightarrow$ `78,8 %`), Tasa de error HTTP 5xx subiendo en rojo (`3,81 %` $\rightarrow$ `4,86 %`, sobre el límite `1 %`), transacciones por estado y regla `Alerta-SLO-5xx-Banco` en estado **`Firing`**. | [Ver video Negocio](evidencias/dashboards/negocio.mp4) / [Ver Alerta Firing](evidencias/dashboards/alerta_grafana.mp4) |
| **3. Costos y Pérdidas (FinOps)** | Dirección Ejecutiva y Finanzas | **3 paneles:** Mermas TEF (`USD 90.440 / incidente`), Costo acumulado 13d por servicio en Producción (`RDS` líder seguido por `EC2`) y comparativa Producción vs. Desarrollo. *(Nota: el video registra una corrida previa del inyector con escala ~100x mayor a la captura `Resumen_inyector.png`, manteniendo la misma proporción por servicio).* | [Ver video Costos y Pérdidas](evidencias/dashboards/costos.mp4) |
| **4. Unificado CloudWatch** | Auditoría Centralizada AWS | **4 widgets:** Logs Insights (`/sre-lab/transacciones` con errores `500/502/503`), métrica `EventosIncidente`, `SRELab/BusinessAPI` y estado de alarma. | [Ver video CloudWatch](evidencias/dashboards/unificado_cw.mp4) |

---

## 5. Estructura del Repositorio

```text
ADY1103-EFT-Milla/
├── evidencias/
│   ├── alertas/                       # Configuración de alarmas CloudWatch y Grafana Alerting
│   ├── costos/                        # Resumen del inyector, anomalía en Desarrollo y alarma-costo-eft
│   ├── dashboards/                    # Videos de los 3 dashboards + Unificado.png de CloudWatch
│   ├── gobernanza/                    # Etiquetado (Tags) en EC2, Security Group, Log Group, SNS y Alarma
│   ├── prometheus/                    # Capturas de targets (01) y consultas PromQL (02 a 05)
│   └── trazabilidad/                  # Secuencia 01.png a 06.png (Log -> Filtro -> Alarma -> Historial -> SNS)
├── .gitignore                         # Exclusión de llaves privadas (.pem), logs y borradores
├── agente.json                        # Configuración del Amazon CloudWatch Agent
├── docker-compose.yml                 # Orquestación de Prometheus y Grafana (comentado línea a línea)
├── justificacion-arquitectura.md      # Justificación arquitectónica, umbrales y análisis FinOps
├── post-mortem-eft.md                 # Documento Post-Mortem del caso Banco Cordillera
├── prometheus.yml                     # Configuración de scrape y targets (comentado línea a línea)
└── README.md                          # Informe técnico ejecutivo 
```

---

## 6. Conclusiones

La implementación de esta arquitectura híbrida demuestra que combinar la recolección de alta frecuencia de **Prometheus y Grafana** con la centralización de logs, métricas personalizadas y alertas desacopladas de **AWS CloudWatch y SNS** permite resolver la falta de visibilidad durante fallas críticas. Al vincular en tiempo real el comportamiento de la infraestructura con el rendimiento del negocio y el consumo en la nube, **Banco Cordillera** pasa de una gestión reactiva con pérdidas de **USD 90.440** por cada caída a operar bajo un modelo preventivo capaz de detectar anomalías en su primer minuto y proteger **USD 271.320** anuales con una inversión operativa de apenas **USD 23,50** al mes.




