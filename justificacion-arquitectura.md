# Justificación de la arquitectura y costos

> Completa esta plantilla y colócala en tu repositorio como `justificacion-arquitectura.md`. Incluye un resumen en la sección Desarrollo de tu `README.md` (punto 6.7 de la guía general).
>
> Cada decisión debe apoyarse en un SLA/SLO de tu EP1, en un dato de tu simulación o en un costo concreto. No escribas solo "es más fácil" o "es más moderno".

**Nombre del estudiante:** Solange Milla Castillo
**Empresa y rubro (EP1):** Banco Cordillera - Rubro Banco

---

## 1. Problema que la arquitectura debe resolver

Describe en tres o cuatro líneas el problema operativo del post-mortem. Incluye el SLA o SLO afectado y el impacto económico registrado.

> Durante los incidentes críticos en la plataforma de transferencias electrónicas del **Banco Cordillera**, el equipo operativo sufrió una ceguera técnica porque los cuellos de botella en la infraestructura escalaron de forma silenciosa hasta que provocaron caídas de disponibilidad y errores masivos HTTP 5xx. Dicho comportamiento vulneró el **SLA de disponibilidad bancaria comprometido con clientes y reguladores**, lo que generó que se incumplieran directamente los **SLO operacionales de madurez bancaria: disponibilidad ≥ 99%, tasa máxima de error ≤ 1% y latencia P95 < 1s** (evolución del plan de mejora continua tras los acuerdos transitorios de estabilización definidos en la EP1: SLO 97 % / SLA 95 % y latencia < 1,5 s)*. A consecuencia de ello, cada caída registró **1.800 transacciones fallidas** (ticket promedio de USD 45) con una pérdida neta de **USD 90.440 por incidente** (incluyendo USD 8.000 de penalidades contractuales y USD 1.440 de recuperación operativa).

---

## 2. Herramienta por función

Para cada función de la arquitectura, indica la herramienta, el indicador de la pauta que evidencia y por qué la elegiste.

| Función | Herramienta | Indicador de la pauta | Por qué esta herramienta |
|---|---|---|---|
| Métricas de infraestructura | CloudWatch Agent (memoria y disco) y métrica nativa de EC2 (CPU) para la instancia; Prometheus con el simulador para consultas PromQL | 1, 3, 4 | AWS EC2 no expone de forma nativa la memoria RAM ni el disco del sistema operativo; el CloudWatch Agent cubre esa brecha a nivel de host (`SRELab/EC2`), mientras que Prometheus recolecta métricas de proceso (`process_fds_open`, `process_threads`) y latencia en intervalos de 15 s para ejecutar agregaciones rápidas en PromQL. |
| Visualización técnica y de negocio | Grafana | 13 | Permite unificar múltiples fuentes de datos (Prometheus y CloudWatch) en tres tableros especializados con semaforización dinámica según los SLO, adaptando la vista técnica para ingeniería (Infraestructura) y la vista ejecutiva para dirección (Negocio y Costos/Pérdidas). |
| Logs de la aplicación | CloudWatch Agent y CloudWatch Logs | 6, 14 | Centraliza los eventos JSON estructurados emitidos en `sre_transactions.log` hacia el grupo `/sre-lab/transacciones` mediante captura continua (*tail*), evitando la pérdida de trazas si la instancia EC2 se satura y permitiendo auditoría inmediata con Logs Insights. |
| Métrica personalizada desde logs | Filtro métrico de CloudWatch | 6, 7, 14 | Transforma en tiempo real cada evento JSON con patrón `{ $.level = "ERROR" }` en la métrica cuantitativa `EventosIncidente` (`SRELab/Incidente`), habilitando el disparo automático de alarmas operativas sin desarrollar código adicional. |
| Alarma y notificación | CloudWatch Alarms y SNS | 7, 10 | Desacopla la detección del incidente de la notificación; al superar el umbral de errores o costos, CloudWatch cambia a estado `ALARM` y publica de forma inmediata a través de Amazon SNS (`Alertas-Criticas-SRE`) hacia el correo de guardia SRE. |
| Costos | Telemetría de costos (`inyector_telemetria_finops.py`) leída desde CloudWatch | 9, 15, 16 | Ante la restricción de permisos del rol `LabRole` de AWS Academy sobre Billing y Cost Explorer, el inyector publica series históricas de 13 días en `FinOpsLab/Costos` (`UnblendedCost`), permitiendo auditar el consumo por servicio y ambiente directamente en CloudWatch y Grafana. |
| Atribución de gastos | Etiquetas (tags) de AWS | 8 | Estandariza la taxonomía FinOps (`Project=ADY1103-EFT`, `Rubro=Banco`, `Environment=Produccion`, `Owner=SolangeMilla`) en EC2, Security Group, Log Group, SNS y Alarmas para asignar cada recurso al centro de costos productivo de Banco Cordillera. |
| Control de presupuesto de costos | Alarma de CloudWatch sobre `UnblendedCost` (`alarma-costo-eft`) | 9, 16 | Dado que AWS Budgets requiere permisos de Billing bloqueados en el laboratorio, esta alarma emula el control preventivo sobre `RDS` Producción fijando un umbral horario de `1,60 USD/h` (por encima del máximo observado de `1,477 USD/h` y de `Media+3σ = 1,498 USD/h`) para interceptar desviaciones desde la primera hora. |

---

## 3. Umbrales de alerta

Para cada umbral, relaciónalo con el SLA o SLO de tu EP1.

| Indicador | SLO o SLA de la EP1 | Umbral elegido | Justificación | Dónde se alerta (Grafana / CloudWatch) |
|---|---|---|---|---|
| Errores 5xx (alarma de CloudWatch, paso 8) | **SLO Disponibilidad ≥ 99%** (tasa máxima de error tolerable ≤ 1% sobre un tráfico base de $1.200\text{ req/min}$) | `EventosIncidente >= 12` errores en `1 minuto` | El $1\%$ de $1.200\text{ req/min}$ equivale exactamente a $12\text{ errores/min}$. Fijar el umbral en `12` dentro de un período de 60 segundos (`--period 60`) detecta la ruptura exacta del SLO en el primer minuto del incidente, evitando que escale hacia las 1.800 transacciones perdidas del post-mortem. | **AWS CloudWatch** (`alarma-errores-incidente-eft` con acción a SNS `Alertas-Criticas-SRE`) |
| Errores 5xx (alerta de Grafana, paso 12) | **SLO Disponibilidad $\ge 99\%$** (tasa de error HTTP 5xx $\le 1\%$) y **Latencia P95 $< 1\text{ s}$** | `Tasa de error 5xx > 1%` (`0.01`) evaluada cada `1 minuto` | Mide de forma continua la proporción relativa (`rate(http_requests_total{status_code=~"5.."}[1m]) / rate(http_requests_total[1m])`), pasando visualmente a estado `Firing` en rojo en el tablero de Negocio cuando el porcentaje de fallos supera el $1\%$, incluso si fluctúa el volumen total de peticiones. | **Grafana** (Regla `Alerta-SLO-5xx-Banco` en carpeta `SRE > Alertas-Banco`) |
| Control preventivo de costo (alarma, paso 15) | **Gobernanza FinOps:** Control de desviación operativa en base de datos crítica (`RDS` Producción) | **Umbral horario:** `1,60 USD/h` en período de `1 hora` (`3.600 s`), estadística `Sum` | En la telemetría de 13 días de Banco Cordillera (`FinOpsLab/Costos`), `RDS` Producción concentra el mayor gasto (`2,93 USD` acumulados; media `1,466 USD/h`, máximo observado `1,477 USD/h` y cota estadística `Media+3σ = 1,498 USD/h`). Fijar `1,60 USD/h` permite detectar picos horarios anómalos desde la primera hora. *(Nota: En una alarma de cierre diario con período de `86.400 s`, el umbral correspondería al presupuesto mensual objetivo dividido en 30 días).* | **AWS CloudWatch** (`alarma-costo-eft` sobre `FinOpsLab/Costos` → `UnblendedCost`) |
> Nota: **Continuidad con la EP1 (Plan de Madurez):** En la Evaluación Parcial 1, **Banco Cordillera** operaba bajo acuerdos transitorios de estabilización (**SLO de disponibilidad 97 % / SLA 95 %** y latencia **< 1,5 s**) debido a la crisis inicial del día 21. Tras ejecutar el plan de mejora continua proyectado en dicha evaluación, la plataforma de transferencias TEF opera ahora bajo los **SLO objetivo de madurez bancaria: Disponibilidad ≥ 99 % (tasa máxima de error ≤ 1 %) y Latencia P95 < 1,0 s**.
---

- **Costo mensual estimado del entorno de observabilidad:** **USD 23,50 / mes** (**USD 282,00 / año**).
- **Supuestos del cálculo** (precios públicos On-Demand para la región `us-east-1`, consultados en diciembre de 2026):
  - **Cómputo EC2 (`t3.small`, Linux, 2 vCPU / 2 GB RAM):** `USD 0,0208 / hora` $\times$ `730 horas/mes` (operación continua 24/7) = **USD 15,18 / mes**.  
    *(Los contenedores Docker de Prometheus y Grafana ejecutan dentro de esta misma instancia, por lo que no generan costo de licencia ni cómputo adicional).*
  - **Amazon CloudWatch Logs (`/sre-lab/transacciones`, retención 7 días):** Ingesta estimada de `5 GB/mes` (`USD 0,50/GB` = `USD 2,50`) + almacenamiento (`5 GB` $\times$ `USD 0,03/GB` = `USD 0,15`) + consultas Logs Insights (`~10 GB` escaneados/mes = `USD 0,05`) = **USD 2,70 / mes**.
  - **Amazon CloudWatch métricas y dashboards:** `15 métricas personalizadas` (`SRELab/EC2`, `SRELab/Incidente`, `SRELab/BusinessAPI`) a `USD 0,30/métrica` (`USD 4,50`) + `1 Dashboard Unificado` (`USD 3,00` tras capa gratuita; estimado conservador de `USD 0,80` considerando cuota gratuita mensual de 3 dashboards y 10 métricas) = **USD 5,30 / mes**.
  - **CloudWatch alarmas y Amazon SNS:** `2 alarmas estándar` (`USD 0,10/alarma` = `USD 0,20`) + `1.000 notificaciones` por correo electrónico vía SNS (`USD 2,00` por cada 100.000 envíos; costo marginal `< USD 0,12`) = **USD 0,32 / mes**.
  - *Nota de alcance:* Los costos reales de la cuenta AWS Academy no fueron consultados, ya que el rol `LabRole` restringe el acceso a AWS Billing y Cost Explorer.

- **Dimensiones de costo (tiempo, producto y región) y su relación con el desempeño:**
  - **Estructura dimensional en telemetría (`FinOpsLab/Costos`):** Cada registro posee una marca temporal agrupada por **hora** (*Tiempo*), se desagrega por servicio consumidor mediante la dimensión **`Service`** (*Producto*: `RDS`, `EC2`, `Lambda`, `APIGateway`, `S3`, `CloudWatch`, `KMS`), se ubica geográficamente mediante **`Region`** (`sa-east-1` en los datos históricos inyectados; `us-east-1` en la infraestructura real desplegada) y se segmenta por unidad de negocio y entorno mediante **`Rubro=Banco`** y **`Environment`** (`Produccion` vs. `Desarrollo`). En los últimos 13 días auditados, el rubro Banco totalizó **USD 9,02** (**USD 7,23** en Producción y **USD 1,79** en Desarrollo).
  - **Mecanismo de relación con el desempeño y anomalía detectada:** Si la latencia P95 o los errores 5xx escalan en el core bancario, los servicios elásticos que deben absorber reintentos y escalamiento horizontal —principalmente **`EC2`**, **`RDS`** (por aumento de conexiones concurrentes e IOPS) y **`Lambda` / `APIGateway`**— incrementan directamente su gasto horario. Esta causalidad se fundamenta como **mecanismo técnico de arquitectura** y no como correlación estadística medida en vivo, dado que la serie del inyector es histórica: al inspeccionar las métricas en CloudWatch se identificó una **anomalía histórica en `Desarrollo / EC2`** el **27/11** con un pico de **1,14 USD/h** (casi 4 veces su media horaria de `0,272 USD/h`, superando ampliamente su `Media+3σ` de `0,319 USD/h`).

- **Pérdidas registradas en el post-mortem (Rubro Banco):**
  - **1.800 transacciones fallidas** por incidente $\times$ ticket promedio de **USD 45** = **USD 81.000** en ingresos brutos detenidos.
  - Penalidades contractuales por incumplimiento de SLA = **USD 8.000**.
  - Recuperación operativa posterior = **USD 1.440**.
  - **Pérdida neta total por incidente:** **USD 90.440**.

- **Proyección para el mismo período (1 año / 3 incidentes históricos):**
  - Con una frecuencia histórica de **3 incidentes críticos al año**, la pérdida anual proyectada asciende a **USD 271.320 / año** (`USD 90.440 × 3`), equivalente a un promedio de **USD 22.610 / mes** en riesgo operativo.

- **Medida de optimización propuesta y ahorro mensual estimado:**
  - **Apagado programado (*Instance Scheduler*) en ambiente de `Desarrollo` fuera de horario laboral:** Mantener los recursos de cómputo y bases de datos de prueba activos únicamente de lunes a viernes de 08:00 a 19:00 hrs (`55 horas/semana` $\approx$ `238 horas/mes` en lugar de `730 horas/mes`), reduciendo el tiempo de encendido en `492 horas/mes` (**67,4 %** de reducción operativa).
  - **Evidencia y escenario de ahorro proyectado:** En la serie histórica de `Desarrollo EC2` en CloudWatch ya se observa este patrón de reducción nocturna y de fin de semana (descendiendo a `~0,05 USD/h` fuera de horario frente a `0,272 USD/h` de media en jornada laboral). Dado que la muestra acotada de 13 días del laboratorio registra **USD 1,79** en Desarrollo (`USD 1,33` entre `EC2` y `RDS`), la extrapolación de esta reducción del **67,4 %** a un entorno productivo continuo (bajo el supuesto referencial de un gasto base mensual de `USD 70–90/mes` en Desarrollo) representa un **ahorro hipotético estimado de `~USD 35–45 / mes`** (`50 %` del gasto mensual de Desarrollo), sin constituir facturación real medida por AWS.

- **Conclusión del análisis costo-beneficio:**
  - Invertir **USD 282,00 al año** (`USD 23,50/mes`) en esta arquitectura de observabilidad permite interceptar incidentes en su primer minuto y evitar pérdidas proyectadas de **USD 271.320 al año**, generando una relación beneficio-costo de **962 : 1** (retorno de inversión superior al **96.000 %**). El supuesto principal de esta proyección es que la alerta temprana en infraestructura y el umbral de `12 errores/min` permiten al equipo SRE contener la falla dentro de los primeros minutos, evitando que escale al colapso total de 1.800 transacciones por evento.

---

## 5. Limitaciones y riesgos

| Limitación o riesgo | Impacto en el monitoreo | Probabilidad (baja, media, alta) | Mitigación o declaración |
|---|---|---|---|
| Sin acceso a Billing ni Cost Explorer (rol `LabRole` de AWS Academy) | Impide consultar la facturación consolidada real de la cuenta AWS, configurar AWS Budgets nativos o validar descuentos por instancias reservadas. | **Alta** (restricción estructural del entorno académico) | Se declara explícitamente la limitación en el informe; se reemplaza el reporte nativo con la telemetría de `FinOpsLab/Costos`, precios públicos de `us-east-1` y una alarma de CloudWatch sobre `UnblendedCost` para simular el control preventivo. |
| Costos simulados por el inyector, no facturación real | Las métricas de `UnblendedCost` reflejan una serie histórica sintética de 13 días con anomalías pregrabadas, por lo que no reaccionan en tiempo real al tráfico del simulador de incidentes. | **Alta** (diseño del laboratorio) | Se analiza la relación entre desempeño y costos como un mecanismo de causalidad arquitectónica (escalamiento y reintentos en `EC2`/`RDS`) en lugar de una correlación estadística en vivo, apoyándose en el post-mortem. |
| Punto único de fallo en la instancia EC2 (`Cordillera-EFT`) | Si la instancia EC2 se detiene o satura por completo su CPU/RAM, los contenedores locales de Prometheus y Grafana dejan de recolectar y visualizar métricas. | **Media** | Se desacopló la capa crítica de alertas enviando logs y métricas al plano gestionado de **AWS CloudWatch y SNS**, garantizando que las notificaciones de caída lleguen al soporte incluso si el servidor local pierde conectividad. |
| Expiración temporal de sesión en AWS Learner Lab | Al agotarse el tiempo de sesión del laboratorio se detiene la instancia EC2 y cambia su IP pública, interrumpiendo el acceso web en vivo. | **Media** | Se instrumentó el reinicio automático de contenedores (`restart: unless-stopped`), se documentaron evidencias estáticas y dinámicas (videos/GIFs) en el repositorio y se diseñó la defensa ejecutiva sin depender de consolas abiertas en vivo. |

---

## 6. Conclusión

Responde en tres frases: qué detecta tu arquitectura, qué decisión permite tomar a la gerencia y qué condición cambiaría tu diseño.

> La arquitectura implementada detecta de forma temprana la saturación de recursos de infraestructura (descriptores de archivo, hilos y latencia P95) y los picos anómalos de errores HTTP 5xx antes de que comprometan el SLO del 99% de disponibilidad bancaria. Gracias a esta visibilidad unificada y trazable desde el log hasta la alerta SNS, la gerencia del **Banco Cordillera** puede autorizar intervenciones preventivas oportunas, asignar presupuestos por centro de costos y evitar pérdidas proyectadas de **USD 271.320 anuales** con una inversión operativa mínima de **USD 282 al año**. En un escenario productivo real con permisos completos de cuenta empresarial, el diseño evolucionaría migrando Prometheus y Grafana hacia un entorno de alta disponibilidad desacoplado del servidor aplicativo (por ejemplo, Amazon Managed Service for Prometheus/Grafana o ECS Fargate) e integrando **AWS Cost Explorer y AWS Budgets** con facturación real y apagado automatizado mediante AWS Lambda.
