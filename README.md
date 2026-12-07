# EFT ADY1103 — Observabilidad Full-Stack y FinOps para NovaPay SpA (Fintech)

# Informe Técnico de Observabilidad y FinOps: NovaPay SpA (Fintech)

**Estudiante:** Bastian Ignacio Rubio Roja 
**Asignatura:** ADY1103: Observabilidad y Monitoreo en la Nube  
**Empresa y Rubro:** NovaPay SpA (`Fintech`: Pasarela de Pagos y Transferencias Digitales)  
**Repositorio:** `https://github.com/Bas557169/EFT-ADY1103-Fintech`

## Declaración de uso de IA

En cumplimiento con las normas de integridad académica, se declara el uso de herramientas de Inteligencia Artificial generativa como apoyo en la estructuración y validación documental de este proyecto:

* **Herramienta utilizada:** Google Gemini.
* **Propósito específico:** Asistencia en la redacción técnica y formateo en Markdown del informe (`README.md`) y de la justificación de arquitectura (`justificacion-arquitectura.md`), validación cruzada de cálculos financieros basados en el post-mortem de referencia (`post-mortem-eft.md`), verificación de expresiones PromQL y revisión de estructura de carpetas para el repositorio. Toda la configuración en AWS (EC2, CloudWatch, SNS), despliegue de contenedores (Prometheus, Grafana), ejecución de simulaciones y captura de evidencias fueron realizados directamente por el estudiante.
* **Prompts utilizados:**
  1. *"Ayúdame a redactar la justificación de arquitectura y costos para el rubro Fintech basándome en los datos de `post-mortem-eft.md` y la plantilla `plantilla-justificacion-arquitectura.md`."*
  2. *"Verifica si la estructura de carpetas en VS Code y las capturas de Grafana y correo SNS cumplen con las evidencias solicitadas."*
  3. *"Redacta el `README.md` como informe técnico de ingeniería contemplando Introducción, Planteamiento del problema, Objetivos de la observabilidad, Desarrollo de la solución y Conclusiones."*

---

## 1. Introducción

**NovaPay SpA** es una empresa del rubro **Fintech** dedicada al procesamiento de pagos electrónicos, transferencias instantáneas y autorización de transacciones financieras en tiempo real mediante APIs REST. En este modelo de negocio, la disponibilidad continua y la baja latencia constituyen factores críticos de confianza y retención de comercios afiliados: cada segundo de degradación o rechazo HTTP 5xx se traduce de forma inmediata en transacciones abandonadas, incumplimiento contractual de niveles de servicio (SLA) y pérdidas económicas directas.

El presente informe técnico documenta el diseño, instrumentación y validación de una arquitectura integral de observabilidad (métricas, logs, trazabilidad de costos FinOps y alertas proactivas) implementada sobre **Amazon Web Services (AWS)**, **Prometheus** y **Grafana**, orientada a detectar anomalías de infraestructura antes de que impacten los indicadores de negocio.

---

## 2. Planteamiento del problema

De acuerdo con el análisis forense registrado en el post-mortem operativo (`post-mortem-eft.md`), el servicio transaccional de NovaPay SpA sufrió un **incidente crítico de Nivel 1** con una duración de **8 minutos** (entre los minutos 3 y 11 del evento, estabilizándose en el minuto 13).

### Comportamiento anómalo observado y simulado
1. **Minuto 0 a 3 (Operación normal):** El sistema opera dentro de parámetros esperados con una tasa base de errores HTTP 5xx cercana al 0,5 % y resolución DNS entre 1 y 15 ms.
2. **Minuto 3 (Detonante técnico):** La resolución DNS hacia el proveedor externo de autorizaciones se degrada abruptamente, escalando de **1 a 15 ms a 150 a 400 ms**.
3. **Minuto 3 a 5 (Efecto cascada):** Al carecer de *circuit breakers* y límites de reintentos, los procesos de la aplicación reintentan indefinidamente, provocando fuga y acumulación de **descriptores de archivo (file descriptors)** y saturación de **hilos de ejecución (threads)**.
4. **Minuto 5 (Pico del incidente):** Los errores **HTTP 5xx alcanzan el 35 % del tráfico total** y el **50 % de las peticiones supera los 2 segundos** (con latencias p95 entre 2 y 5 segundos).
5. **Minuto 7 a 13 (Detección tardía y recuperación):** Los clientes reportan la caída a soporte en el minuto 7 sin que existiera una alarma técnica previa. Recién en el minuto 9 se diagnostica la causa raíz y en el minuto 11 se ejecuta un reinicio controlado de procesos, recuperando la normalidad en el minuto 13.

### Acuerdos e Indicadores de Nivel de Servicio (SLA / SLO) afectados

| Acuerdo o Indicador | Objetivo Comprometido | Comportamiento Durante el Incidente | Estado |
|---|---|---|---|
| **SLA de Disponibilidad Transaccional** | **99,0 % mensual** | La caída de 8 minutos con 35 % de fallos consume severamente el presupuesto de error mensual (*Error Budget*). | **Incumplido / En Riesgo** |
| **SLO de Tasa de Errores HTTP 5xx** | **≤ 1,0 % por minuto** | Superado continuamente desde el minuto 3 hasta el minuto 13, alcanzando un máximo de **35 %** en el minuto 5. | **Incumplido** |
| **SLO de Latencia p95** | **≤ 1,0 segundo** | Superado durante todo el evento; la mitad de las transacciones tardó entre **2 y 5 segundos**. | **Incumplido** |

### Impacto económico del incidente (Rubro Fintech)
Considerando una frecuencia histórica de **3 incidentes anuales** de esta naturaleza y los parámetros financieros del rubro Fintech (ticket promedio de USD 30, 2.400 transacciones fallidas, USD 10.000 en penalidades SLA y 5 horas de recuperación de 4 ingenieros a USD 60/h):
* **Pérdida por incidente:** **USD 83.200** (`2.400 × USD 30 + USD 10.000 + 20 h × USD 60/h`).
* **Pérdida anual proyectada sin observabilidad:** **USD 249.600 / año**.

---

## 3. Objetivos de la observabilidad

Frente a la ceguera operativa evidenciada en el post-mortem, la solución técnica persigue cuatro objetivos medibles:

1. **Reducir el Tiempo Medio de Detección (MTTD) de 7 minutos a < 2 minutos:** Detectar automáticamente la ruptura del SLO de errores 5xx (> 1 %) y la degradación de latencia DNS antes de que los clientes escalen reclamos a soporte.
2. **Correlacionar señales tempranas de infraestructura con impacto de negocio:** Vincular el aumento de descriptores de archivo, hilos y tiempos de resolución DNS (causa) con la caída de transacciones exitosas y pérdidas en USD (efecto).
3. **Centralizar la telemetría heterogénea en paneles orientados por rol:** Proveer dashboards técnicos para el equipo SRE y vistas ejecutivas financieras para FinOps y Gerencia.
4. **Establecer gobernanza y control preventivo de costos en la nube:** Atribuir gastos por rubro mediante etiquetas AWS (`Tags`) y alertar desviaciones presupuestarias diarias mediante métricas de costo en CloudWatch.

---

## 4. Desarrollo de la solución

La arquitectura integra recolección híbrida mediante **Amazon CloudWatch Agent** y **Prometheus**, procesamiento de logs y alarmas en **CloudWatch Logs / SNS**, y visualización unificada en **Grafana**.

### 4.1. Métricas de Infraestructura
* **Agentes y Exporters:** Se configuró `amazon-cloudwatch-agent` sobre la instancia EC2 (`us-east-1`) para recolectar métricas del sistema operativo (`mem_used_percent`, `disk_used_percent`) bajo el namespace `CWAgent`, complementadas con la métrica nativa `CPUUtilization` de EC2. Paralelamente, el simulador expone métricas internas de aplicación y proceso hacia **Prometheus** (`scrape_interval: 15s`).
* **Consultas PromQL clave implementadas:**
  * *Tasa porcentual de errores HTTP 5xx (SLO):*
    ```promql
    sum(rate(http_requests_total{status=~"5.."}[1m])) / sum(rate(http_requests_total[1m])) * 100
    ```
  * *Latencia percentil 95 (p95) en segundos:*
    ```promql
    histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[1m])) by (le))
    ```
  * *Latencia de resolución DNS y saturación de descriptores/hilos:*
    ```promql
    dns_lookup_duration_ms{rubro="Fintech"}
    process_open_fds{rubro="Fintech"}
    ```

### 4.2. Instrumentación y Logs
* **Captura centralizada de logs:** CloudWatch Agent monitorea en tiempo real el archivo transaccional `/var/log/sre_transactions.log` y transmite los eventos hacia el Log Group administrado en **Amazon CloudWatch Logs** con política de retención definida.
* **Filtro métrico y métricas de negocio:** Se implementó un filtro métrico en CloudWatch Logs que inspecciona los códigos de respuesta HTTP (`500`, `502`, `503`, `504`) para generar la métrica personalizada `Errores5xxIncidente`. Adicionalmente, el script `simulador_incidente_eft.py --rubro 3` instrumenta transacciones exitosas, fallidas y mermas operativas en tiempo real.

### 4.3. Alarmas y Notificaciones
Se implementaron dos capas de alertamiento temprano para evitar falsos positivos y garantizar redundancia:
1. **Alarma CloudWatch + SNS (`alarma-errores-incidente-eft`):** Evalúa la métrica extraída desde logs cada 1 minuto; al superar el umbral de **≥ 12 errores 5xx/minuto** (equivalente al 1 % del tráfico base de 1.200 req/min), transiciona a estado `ALARM` y despacha una notificación inmediata por correo vía **Amazon SNS**.
2. **Alerta SLO en Grafana (`Alerta-SLO-Errores-5xx-Fintech`):** Evalúa la expresión PromQL de tasa de errores 5xx > `0.01` (1 %) con evaluación cada `1m` y ventana sostenida `For: 2m`, pasando a estado crítico `Firing`.

**Evidencia 1: Regla de alerta SLO en estado `Firing` (Grafana)**
![Alerta Grafana Firing](evidencias/alertas/01-grafana-alerta-firing.png)

**Evidencia 2: Notificación de alarma recibida por correo electrónico (AWS SNS)**
![Notificación Correo SNS](evidencias/alertas/02-sns-correo-alerta.png)

### 4.4. Estrategia FinOps
* **Etiquetado de recursos (Tags):** Todos los recursos y series métricas fueron etiquetados con las dimensiones `Rubro=Fintech`, `Empresa=NovaPay`, `Entorno=Produccion` y `Proyecto=EFT-ADY1103` para garantizar trazabilidad financiera (*showback/chargeback*).
* **Telemetría y control de presupuesto:** Mediante `inyector_telemetria_finops.py` se publican métricas de gasto diario (`UnblendedCost`) en CloudWatch, protegidas por una alarma de presupuesto diario configurada en **USD 15,00/día** (prorrateo de un presupuesto mensual de USD 450).
* **Análisis de optimización:** El costo mensual base del entorno de observabilidad es de **USD 44,50/mes** (EC2 `t3.medium` USD 30,37 + CloudWatch USD 13,63 + SNS USD 0,50). Mediante *right-sizing* a `t3.small` y reducción de retención de logs a 7 días con archivado en S3 Glacier, el costo se optimiza a **USD 28,00/mes** (ahorro del 37 %). El detalle financiero completo se encuentra en [`justificacion-arquitectura.md`](./justificacion-arquitectura.md).

### 4.5. Dashboards Implementados y Evidencias Dinámicas

Cada dashboard fue diseñado cumpliendo los estándares de estructura (≥ 3 paneles heterogéneos), adaptación de lenguaje por audiencia, títulos/ejes explícitos y semaforización dinámica alineada con los SLA/SLO:

* **Dashboard 01: Infraestructura (Perfil Técnico SRE):** Lenguaje técnico con paneles de serie temporal, medidores (*gauges*) y estadísticas para `CPUUtilization` (%), `mem_used_percent` (%), `dns_lookup_duration_ms` (ms), descriptores de archivo abiertos e hilos activos. Semaforización en verde (< 15 ms DNS), amarillo (15 a 100 ms) y rojo (> 100 ms).
  ![Dashboard Infraestructura](evidencias/dashboards/01-infraestructura-tecnico.png)

* **Dashboard 02: Negocio Fintech (Perfil Ejecutivo):** Lenguaje orientado a continuidad operacional con paneles de disponibilidad SLA (%), tasa de errores HTTP 5xx (%), latencia p95 (s) y volumen de transacciones exitosas vs. rechazadas. Semaforización estricta en el umbral SLO: verde (≤ 1 % errores / ≤ 1 s p95) y rojo (> 1 % errores / > 1 s p95).
  ![Dashboard Negocio Fintech](evidencias/dashboards/02-negocio-fintech-ejecutivo.png)

* **Dashboard 03: Costos y Pérdidas FinOps (Perfil Ejecutivo/Gerencial):** Visualización financiera del gasto diario acumulado (`UnblendedCost` en USD), comparación contra presupuesto diario (USD 15/día) y contador de pérdidas económicas acumuladas por incidente en USD (referencia post-mortem: USD 83.200/evento).
  ![Dashboard Costos FinOps](evidencias/dashboards/03-costos-finops-ejecutivo.png)

* **Dashboard 04: Vista Unificada en AWS CloudWatch:** Correlación nativa en consola AWS entre errores HTTP 5xx extraídos desde logs, estado de alarmas y métricas de telemetría FinOps.
  ![Dashboard Unificado CloudWatch](evidencias/dashboards/04-cloudwatch-unificado.png)

> **Nota sobre Evidencias Dinámicas:** *(Si grabaste GIFs o un video demostrativo mostrando la transición de los 3 dashboards durante la inyección del incidente, enlázalo o reemplaza las rutas `.png` de arriba por `.gif` en `evidencias/dashboards/`)*.

---

## 5. Conclusiones

La implementación de esta arquitectura de observabilidad full-stack demuestra que monitorear únicamente el estado básico del servidor (como el uso de CPU) resulta insuficiente para proteger servicios transaccionales críticos en el rubro Fintech. Durante el incidente analizado, la degradación se originó en la resolución DNS hacia un tercero y en el agotamiento interno de descriptores de archivo e hilos, señales que permanecieron invisibles hasta que los errores HTTP 5xx alcanzaron el 35 % y los clientes reportaron la caída en el minuto 7.

Al instrumentar métricas granulares de proceso en Prometheus, filtrar logs transaccionales en CloudWatch Logs y vincular ambos orígenes con alertas automatizadas en Grafana y SNS, **el modelo sugerido detecta la anomalía en menos de 2 minutos** (en cuanto la tasa de errores 5xx cruza el umbral SLO del 1 %). Esta detección temprana permite al equipo SRE ejecutar acciones de mitigación inmediatas, o activar mecanismos de *circuit breaking*, antes de que el incidente escale, evitando pérdidas estimadas de hasta **USD 174.720 anuales** frente a una inversión operativa de solo **USD 44,50 mensuales** (optimizable a USD 28,00/mes).
