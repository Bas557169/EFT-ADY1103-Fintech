# Justificación de la arquitectura y costos

**Nombre del estudiante:** Bastian Ignacio Rubio Rojas
**Empresa y rubro (EP1):** NovaPay SpA — Fintech (Pasarela de Pagos y Transferencias)

---

## 1. Problema que la arquitectura debe resolver

Un incidente operativo de Nivel 1 causado por reintentos sin límite ante la degradación DNS de un proveedor externo provocó que los errores HTTP 5xx escalaran hasta el 35 % del tráfico y que el 50 % de las peticiones superara los 2 segundos durante 8 minutos, incumpliendo el SLO de tasa de errores (≤ 1 %) y el SLO de latencia p95 (≤ 1 s). Debido a la ausencia de alertas proactivas, los clientes reportaron la caída antes que el equipo técnico, generando una pérdida económica directa de **USD 83.200** por incidente (USD 72.000 por 2.400 transacciones fallidas a un ticket promedio de USD 30, USD 10.000 en penalidades de SLA y USD 1.200 en horas de recuperación).

---

## 2. Herramienta por función

| Función | Herramienta | Indicador de la pauta | Por qué esta herramienta |
|---|---|---|---|
| Métricas de infraestructura | CloudWatch Agent (memoria y disco) y métrica nativa de EC2 (CPU) para la instancia; Prometheus con el simulador para consultas PromQL | 1, 3, 4 | Permite correlacionar recursos del sistema operativo (`mem_used_percent`, `disk_used_percent`, `CPUUtilization`) con señales internas de proceso (descriptores de archivo, hilos y latencia DNS) antes de que impacten los indicadores de negocio. |
| Visualización técnica y de negocio | Grafana | 13 | Unifica fuentes heterogéneas (Prometheus y Amazon CloudWatch) en dashboards diferenciados por perfil: técnico para SRE (latencia p95, 5xx, saturación) y ejecutivo para FinOps y Gerencia (transacciones exitosas/fallidas y pérdidas en USD). |
| Logs de la aplicación | CloudWatch Agent y CloudWatch Logs | 6, 14 | Centraliza y persiste los registros transaccionales (`sre_transactions.log`) en un grupo de logs administrado con retención definida, evitando pérdida de evidencia forense si la instancia EC2 se reinicia o escala. |
| Métrica personalizada desde logs | Filtro métrico de CloudWatch | 6, 7, 14 | Transforma eventos de texto plano (`500`, `502`, `503`, `504`) en series temporales numéricas (`Errores5xxIncidente`) en tiempo real sin necesidad de modificar el código fuente de la aplicación transaccional. |
| Alarma y notificación | CloudWatch Alarms y SNS | 7, 10 | Automatiza la detección de desvíos sobre el SLO de errores en menos de 2 minutos y despacha notificaciones inmediatas por correo electrónico al equipo de guardia, eliminando el retraso de detección reportado en el post-mortem (minuto 7). |
| Costos | Telemetría de costos (`inyector_telemetria_finops.py`) leída desde CloudWatch | 9, 15, 16 | Expone el gasto diario acumulado (`UnblendedCost`) desglosado por servicio y rubro dentro del mismo ecosistema de observabilidad, vinculando el consumo de infraestructura con el costo operativo del incidente. |
| Atribución de gastos | Etiquetas (tags) de AWS | 8 | Permite segmentar y auditar costos e infraestructura por dimensión organizacional (`Rubro=Fintech`, `Entorno=Produccion`, `Proyecto=EFT-ADY1103`), facilitando la asignación financiera (chargeback/showback). |
| Control de presupuesto de costos | Alarma de CloudWatch sobre `UnblendedCost`, con periodo diario y umbral igual al presupuesto diario (presupuesto mensual ÷ 30) | 9, 16 | Previene sobrecostos silenciosos por autoescalado descontrolado o retención excesiva de logs al disparar una alerta preventiva en cuanto el gasto diario proyectado supera el presupuesto asignado. |

---

## 3. Umbrales de alerta

| Indicador | SLO o SLA de la EP1 | Umbral elegido | Justificación | Dónde se alerta (Grafana / CloudWatch) |
|---|---|---|---|---|
| Errores 5xx (alarma de CloudWatch, paso 8) | SLO de tasa de errores HTTP 5xx ≤ 1 % por minuto (SLA disponibilidad 99 % mensual) | ≥ 12 errores 5xx en ventana de 1 minuto (1 de 1 punto de datos) | Con una carga base de ~20 req/s (1.200 req/min), el 1 % de error equivale a 12 fallos por minuto; fijar el umbral en 12 detecta la ruptura exacta del SLO en el minuto 3–4 del incidente y envía notificación inmediata vía SNS. | CloudWatch (`alarma-errores-incidente-eft` → SNS) |
| Errores 5xx (alerta de Grafana, paso 12) | SLO de tasa de errores HTTP 5xx ≤ 1 % por minuto | `rate(http_requests_5xx) / rate(http_requests_total) > 0.01` sostenido durante `For: 2m` (evaluación cada 1m) | Evita falsos positivos ante micro-picos transitorios de 1 minuto, confirmando una degradación sostenida del 1 % sobre métricas PromQL antes de escalar el incidente crítico a `Firing`. | Grafana (`Alerta-SLO-Errores-5xx-Fintech`) |
| Presupuesto diario de costo (alarma, paso 15) | Presupuesto operativo FinOps mensual de USD 450 para el entorno transaccional y observabilidad | > USD 15,00 diarios (`UnblendedCost`, periodo de 1 día) | Representa el prorrateo diario exacto del presupuesto mensual (USD 450 ÷ 30 días), alertando desviaciones de consumo en EC2, NAT o ingesta de logs antes de cerrar el ciclo de facturación mensual. | CloudWatch (`alarma-presupuesto-diario-fintech`) |

---

## 4. Costos y relación costo-beneficio

- **Costo mensual estimado del entorno de observabilidad:** **USD 44,50 / mes** (USD 534,00 / año).
- **Supuestos del cálculo** (instancia, CloudWatch, SNS, periodo de retención):
  - Instancia EC2 `t3.medium` en región `us-east-1` (N. Virginia) operando 730 horas/mes bajo demanda: **USD 30,37 / mes**.
  - Amazon CloudWatch (3 métricas personalizadas, 2 alarmas estándar, 1 dashboard y 15 GB/mes de ingesta/almacenamiento de logs con retención de 14 días): **USD 13,63 / mes**.
  - Amazon SNS (notificaciones por correo electrónico bajo demanda): **USD 0,50 / mes** (dentro de capa gratuita para los primeros 1.000 envíos).
- **Dimensiones de costo (tiempo, producto y región) y su relación con el desempeño:**
  - *Tiempo:* El costo de cómputo es continuo (730 h/mes), mientras que la ingesta de CloudWatch Logs crece proporcionalmente al volumen de transacciones y errores 5xx durante incidentes.
  - *Producto:* EC2 concentra el 68 % del gasto fijo del laboratorio, mientras que CloudWatch representa el gasto variable ligado a la granularidad (1 minuto) y retención de logs.
  - *Región:* Se eligió `us-east-1` por ofrecer las tarifas base más bajas de AWS y menor latencia hacia los endpoints regionales de CloudWatch y SNS.
- **Pérdidas registradas en el post-mortem (rubro Fintech):** **USD 83.200 por incidente** (2.400 transacciones no completadas × USD 30 ticket promedio = USD 72.000 + USD 10.000 penalidades SLA + USD 1.200 costo de recuperación de 4 personas × 5 horas × USD 60/h).
- **Proyección para el mismo período:** Con una frecuencia histórica de **3 incidentes al año**, las pérdidas anuales sin observabilidad ascienden a **USD 249.600 / año** (USD 20.800 / mes prorrateados). Reducir el tiempo de detección de 7 minutos a menos de 2 minutos mediante alertas automáticas evita al menos el 70 % de la duración de cada caída, generando un **ahorro evitable estimado de USD 174.720 / año**.
- **Medida de optimización propuesta y ahorro mensual estimado:** Aplicar *right-sizing* cambiando la instancia de observabilidad a `t3.small` (suficiente para Grafana + Prometheus con < 40 % de uso de memoria) y reducir la retención de logs operativos en CloudWatch de 14 a 7 días archivando históricos en S3 Glacier, generando un **ahorro de USD 16,50 / mes** (reduciendo el costo mensual de observabilidad a **USD 28,00 / mes**).
- **Conclusión del análisis costo-beneficio:** Invertir **USD 534,00 al año** (o USD 336,00/año optimizados) en observabilidad full-stack protege contra pérdidas operativas de **USD 249.600 al año**, logrando un retorno sobre la inversión (ROI) superior a **320x** con solo mitigar parcialmente los incidentes recurrentes.

---

## 5. Limitaciones y riesgos

| Limitación o riesgo | Impacto en el monitoreo | Probabilidad (baja, media, alta) | Mitigación o declaración |
|---|---|---|---|
| Sin acceso a Billing ni Cost Explorer (rol `labrole`) | Impide consultar la facturación nativa real de AWS desde consola o API en tiempo real durante el laboratorio académico. | Alta | Se utiliza el inyector de telemetría FinOps (`inyector_telemetria_finops.py`) hacia el namespace personalizado de CloudWatch para validar alertas de presupuesto y dashboards de costos. |
| Costos simulados por el inyector, no facturación real | Los montos reflejados en el panel FinOps representan escenarios modelados del rubro Fintech y no cargos cobrados a una tarjeta corporativa real. | Alta | Se documenta explícitamente el origen sintético de la serie `UnblendedCost` y en producción se reemplaza por AWS Cost Explorer + AWS Budgets habilitados en la cuenta pagadora. |
| Punto único de fallo (SPOF) al alojar aplicación, Prometheus y Grafana en una sola EC2 | Si la instancia EC2 agota memoria o CPU por completo durante un incidente severo, Grafana y Prometheus pueden volverse inaccesibles simultáneamente. | Media | Las alertas críticas de errores 5xx (`alarma-errores-incidente-eft`) se evalúan externamente en CloudWatch Logs + SNS, garantizando notificación aunque la instancia local se degrade; en producción se desacopla en instancias o contenedores independientes. |

---

## 6. Conclusión

Mi arquitectura detecta de forma temprana tanto la saturación de recursos de proceso (descriptores de archivo, hilos y latencia DNS) como la ruptura del SLO de errores HTTP 5xx (> 1 %) y los desvíos del presupuesto diario de infraestructura. Esto permite a la gerencia y al equipo de operaciones intervenir antes de que los clientes reporten la falla, protegiendo hasta USD 249.600 anuales en pérdidas transaccionales y penalidades de SLA en NovaPay SpA. En un entorno productivo real con cuenta AWS empresarial sin restricciones de `labrole`, cambiaría la ingesta simulada de costos por AWS Cost & Usage Reports (CUR) nativos e implementaría *circuit breakers* con límite de reintentos y caché DNS local en la aplicación para erradicar la causa raíz.