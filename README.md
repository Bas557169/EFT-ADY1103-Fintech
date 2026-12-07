# EFT ADY1103 — Observabilidad Full-Stack y FinOps para NovaPay SpA (Fintech)

**Estudiante:** Bastian Ignacio Rubio Rojas  
**Asignatura:** ADY1103 — Observabilidad y Monitoreo en la Nube  
**Empresa y Rubro:** NovaPay SpA (`Fintech`)  

---

## 1. Resumen Ejecutivo

Implementación de una arquitectura integral de observabilidad técnica, de negocio y de costos (FinOps) sobre AWS EC2, Amazon CloudWatch, Prometheus, Grafana y Amazon SNS para el servicio transaccional de **NovaPay SpA**. El sistema correlaciona métricas de infraestructura y logs en tiempo real con el impacto financiero en USD, reduciendo el tiempo de detección de incidentes críticos (MTTD) de 7 minutos (reporte manual de clientes) a menos de 2 minutos mediante alertas automatizadas.

---

## 2. Arquitectura y Stack Implementado

- **Cómputo y Simulación:** Instancia AWS EC2 (`us-east-1`) ejecutando el simulador transaccional (`simulador_incidente_eft.py --rubro 3`) y el inyector de telemetría financiera (`inyector_telemetria_finops.py`).
- **Recolección de Telemetría:**
  - **Amazon CloudWatch Agent:** Envío de métricas de memoria/disco (`CWAgent`) y streaming de logs de aplicación (`sre_transactions.log`) hacia CloudWatch Logs.
  - **Filtro Métrico y Alarmas CloudWatch:** Detección de códigos HTTP `5xx` y envío de notificaciones inmediatas vía **Amazon SNS** (`alarma-errores-incidente-eft`).
  - **Prometheus:** Recolección de métricas de aplicación, latencia DNS, descriptores de archivo e hilos para consultas PromQL.
- **Visualización y Alertas Avanzadas (Grafana):**
  - `01 - Infraestructura (Técnico)`: Uso de CPU, memoria, descriptores de archivo, hilos y latencia DNS.
  - `02 - Negocio Fintech (Ejecutivo)`: Tasa de éxito vs. errores 5xx, latencia p95 y cumplimiento de SLO (99 %).
  - `03 - Costos y Pérdidas FinOps (Ejecutivo)`: Gasto diario (`UnblendedCost`), proyección de presupuesto y pérdida económica acumulada por incidentes (USD 83.200/evento).
  - Regla de alerta SLO (`Alerta-SLO-Errores-5xx-Fintech`): Evaluación PromQL cada 1 minuto con ventana sostenida de 2 minutos sobre umbral > 1 % de errores 5xx.

---

## 3. Estructura del Repositorio

```text
EFT-ADY1103-Fintech/
├── README.md
├── justificacion-arquitectura.md
└── evidencias/
    ├── alertas/
    │   ├── 01-grafana-alerta-firing.png
    │   └── 02-sns-correo-alerta.png
    └── dashboards/
        ├── 01-infraestructura-tecnico.png
        ├── 02-negocio-fintech-ejecutivo.png
        ├── 03-costos-finops-ejecutivo.png
        └── 04-cloudwatch-unificado.png