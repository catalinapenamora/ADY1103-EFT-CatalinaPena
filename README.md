# Andys Motors — Plan de mejora de observabilidad frente al incidente INC-2026-1114

> Evaluación Final Transversal — ADY1103 Monitoreo y Observabilidad
> Rol: Ingeniero de Observabilidad e Infraestructura

## Declaración de uso de Inteligencia Artificial

Se utilizó la herramienta **Claude (Anthropic)** con los siguientes propósitos específicos:

1. Apoyo en la estructuración y redacción formal de este informe a partir de las evidencias y
   resultados obtenidos en el laboratorio.
2. Orientación técnica para configurar Prometheus (`prometheus.yml`), diseñar las consultas
   PromQL, el filtro métrico y la alarma de CloudWatch, y construir el dashboard unificado.
3. Apoyo en el diseño de la taxonomía de etiquetas FinOps y en el cálculo de la proyección
   financiera (pérdida del post-mortem vs. costo de la observabilidad).

**Prompts utilizados (síntesis):**
- "Ayúdame a organizar la ruta de trabajo y el checklist para esta Evaluación Final Transversal."
- "Dame el paso a paso para conectar Prometheus a la instancia del incidente y escribir 3
  consultas PromQL orientadas a infraestructura."
- "Ayúdame a diagnosticar por qué mi alarma no se disparó durante la simulación del incidente."
- "Ayúdame a diseñar la taxonomía de etiquetas FinOps corregida y la proyección financiera
  usando los datos del post-mortem."

Todas las configuraciones, ejecuciones en AWS Academy Learner Lab, capturas de pantalla,
resultados numéricos y evidencias presentadas en este informe corresponden a trabajo realizado
directamente por el estudiante sobre su propia infraestructura.

---

## Tabla de contenidos
1. [Introducción](#1-introducción)
2. [Planteamiento del problema](#2-planteamiento-del-problema)
3. [Objetivos de la observabilidad](#3-objetivos-de-la-observabilidad)
4. [Desarrollo de la solución](#4-desarrollo-de-la-solución)
5. [Conclusiones](#5-conclusiones)

## 1. Introducción

Andys Motors es una empresa dedicada a la comercialización presencial de vehículos nuevos y
usados, con cinco sucursales (Santiago Centro, Providencia, Maipú, Concepción y Viña del Mar).
Su sitio web no vende directamente: permite consultar el catálogo, solicitar contacto y
**agendar visitas**. La venta la concreta un ejecutivo comercial a través del **CRM**, y se
formaliza mediante la **plataforma de Pagos**, que autoriza cada transacción con un proveedor
externo.

A lo largo de esta consultoría se construyó progresivamente la observabilidad de la empresa: en
la EP1 se definieron los niveles de servicio, en la EP2 se desplegó un stack de métricas con
Prometheus y Grafana, en la EP3 se centralizaron los logs en Amazon CloudWatch, y en la EP4 se
auditó el costo de esa telemetría. Este informe documenta la respuesta a un incidente real que
expuso los límites de esa arquitectura al momento en que ocurrió.

---

## 2. Planteamiento del problema

### Resumen del incidente INC-2026-1114 ("Sábado de agendas fantasma")

El sábado 14 de noviembre de 2026, durante la Feria de Usados Certificados (su campaña comercial
más importante del semestre), Andys Motors sufrió un incidente de **Nivel 1** que se extendió
entre las **10:12 y las 14:50** (4 h 38 min). Cuatro fallas se encadenaron sin que ninguna alerta
se disparara:

1. **`agenda_silenciosa`**: un despliegue de Agenda dejó de persistir los agendamientos, pero
   siguió respondiendo `201 Created` en ~30 ms.
2. **`db_lenta`**: una consulta de exportación de Marketing, sin índice, degradó la base de datos
   primaria y agregó entre 300 y 900 ms de latencia a todas las plataformas.
3. **`gateway_lento` / `gateway_rechazos`**: el proveedor externo de pagos se saturó, pasando de
   ~250 ms a 3-8 s por autorización, y llegó a rechazar ~45% de las operaciones (normal: 4%).
4. **`crm_huerfano`**: se desactivó la vinculación cliente-oportunidad para "aliviar" la base de
   datos, dejando oportunidades sin dueño.

Durante toda la ventana, **CPU, RDS, health checks y balanceador se mantuvieron en verde**. El
incidente lo detectó la sucursal Maipú, cuando clientes llegaron con confirmaciones que no
existían en el sistema — no una alerta automática.

### Acuerdos e Indicadores de Nivel de Servicio afectados

| SLI | SLO (09:00-19:00) | SLA | Observado (10:00-15:00) | Resultado |
|---|---|---|---|---|
| Disponibilidad técnica | ≥ 99,5% | ≥ 99,0% | 98,6% (Pagos: 85,9%) | **Incumplido** |
| Latencia p95 — Sitio web | ≤ 2 s | ≤ 3 s | 1,9 s | Al límite |
| Latencia p95 — Pagos | ≤ 2 s | ≤ 3 s | 7,4 s | **Incumplido** |
| Éxito de negocio — Agenda | ≥ 99% | ≥ 98% | **0%** entre 10:12 y 14:50 | **Incumplido** |

El presupuesto de error mensual de los tres SLO se consumió completo en un solo día.

### Indicadores de respuesta

| Indicador | Valor |
|---|---|
| MTTD (detección) | 3 h 08 min |
| MTTA (declaración Nivel 1) | 15 min |
| MTTR (restablecimiento) | 4 h 38 min |
| Alertas automáticas disparadas | **0** |

### Impacto económico

**CLP 154.843.440** (≈ USD 162.993) en pérdidas directas, sin contar daño reputacional (38 reseñas
de 1 estrella en 48 h). Desglose: 486 agendamientos perdidos, 163 oportunidades sin vincular, 229
de 412 pagos fallidos.

### Causa raíz

Ausencia de observabilidad orientada al negocio. La arquitectura de monitoreo de Andys Motors
medía infraestructura (CPU, memoria, disponibilidad del proceso), no resultados de negocio. La
métrica `agendamientos_confirmados_total` se quedó plana desde las 10:12 mientras
`agendamientos_solicitados_total` seguía subiendo — la señal existía, pero nadie la recolectaba.

### Comportamiento anómalo simulado

El script [`scripts/simular_incidente.py`](./scripts/simular_incidente.py) reproduce esta línea
de tiempo sobre el entorno del caso, con el reloj acelerado, dejando una bitácora CSV con la hora
real de cada evento para correlacionarla con los dashboards y alarmas.

---

## 3. Objetivos de la observabilidad

1. Detectar en **minutos**, no en horas, la brecha entre lo que el sitio "cree" que ocurrió
   (`agendamientos_solicitados_total`) y lo que realmente se guardó
   (`agendamientos_confirmados_total`).
2. Separar explícitamente la salud de **infraestructura** de la salud del **negocio**, para que
   un incidente como `agenda_silenciosa` (infraestructura sana, negocio roto) no vuelva a pasar
   desapercibido.
3. Centralizar los logs de las seis plataformas para poder reconstruir, en minutos, el recorrido
   de cualquier transacción mediante su `request_id`.
4. Convertir una métrica de negocio en una **alarma operativa** que notifique a soporte de forma
   automática, sin depender de que un cliente reporte el problema en una sucursal.
5. Traducir el impacto de una falla a **pesos en tiempo real**, y contrastarlo con el costo de
   mantener esta observabilidad activa, para justificar la inversión ante la gerencia.

---

## 4. Desarrollo de la solución

### 4.1 Arquitectura elegida

Para desplegar la solución se adoptó una **arquitectura distribuida en dos instancias EC2** heredada y consolidada desde las evaluaciones parciales anteriores, complementada con los servicios administrados de Amazon CloudWatch y SNS:

* **Instancia de aplicación y recolección (`andys-motors-ev3`, `t3.small`):** aloja las seis plataformas de Andys Motors (`web`, `stock`, `agenda`, `crm`, `pagos`, `gateway`), la base de datos PostgreSQL, el balanceador HAProxy, el exportador de sistema `node_exporter` (`:9100`) y el **CloudWatch Agent**, encargado de transmitir los logs estructurados (`/var/log/andysmotors/*.log`) hacia CloudWatch Logs.
* **Instancia dedicada de observabilidad (`monitoreo-andys-motors`, `t3.medium`):** aloja el stack Open Source compuesto por **Prometheus** (`:9090`) y **Grafana** (`:3000`), recolectando mediante *scraping* remoto por red privada (`172.31.3.184`) tanto las métricas de infraestructura como las métricas de negocio expuestas en `/metrics`.

**Justificación técnica:** aunque la guía de referencia propone consolidar los once contenedores en un único servidor `t3.medium`, mantener el stack de monitoreo desacoplado en una instancia independiente evita la **contención de recursos** (CPU y memoria RAM) durante picos de tráfico o degradaciones de la aplicación, y garantiza que la plataforma de observabilidad permanezca operativa incluso si el servidor productivo sufre un colapso.

### 4.2 Métricas de Infraestructura

**`prometheus.yml`** (fragmento comentado):

```yaml
# prometheus.yml - AndysMotors EFT
global:
  scrape_interval: 15s     
  evaluation_interval: 15s   

scrape_configs:
  # ==========================================
  # 1. MONITOREO LOCAL DEL STACK DE OBSERVABILIDAD
  # ==========================================
  - job_name: "prometheus"
    static_configs:
      - targets: ["localhost:9090"]

  - job_name: "node-exporter"
    static_configs:
      - targets: ["node-exporter:9100"]

  # ==========================================
  # 2. INSTANCIA DEL INCIDENTE (andys-motors-ev3)
  # ==========================================
  # Métricas de infraestructura del servidor (AC-1)
  - job_name: 'node_exporter_andysmotors_ev3'
    static_configs:
      - targets: ['172.31.3.184:9100']
        labels:
          instancia: 'andys-motors-ev3'
          entorno: 'incidente-INC-2026-1114'

  # Métricas de aplicación y negocio por plataforma (AC-1, AC-2)
  # Nota: No se define label 'plataforma' porque cada app ya expone la etiqueta 'servicio' en /metrics
  - job_name: 'andysmotors_web'
    static_configs:
      - targets: ['172.31.3.184:8081']
  - job_name: 'andysmotors_stock'
    static_configs:
      - targets: ['172.31.3.184:8082']
  - job_name: 'andysmotors_agenda'
    static_configs:
      - targets: ['172.31.3.184:8083']
  - job_name: 'andysmotors_crm'
    static_configs:
      - targets: ['172.31.3.184:8084']
  - job_name: 'andysmotors_pagos'
    static_configs:
      - targets: ['172.31.3.184:8085']
  - job_name: 'andysmotors_gateway'
    static_configs:
      - targets: ['172.31.3.184:8086']
  - job_name: 'andysmotors_haproxy'
    static_configs:
      - targets: ['172.31.3.184:8404']
```
<img width="1881" height="994" alt="image" src="https://github.com/user-attachments/assets/80f074ca-e429-40d1-934b-e96883e7dfbf" />
<img width="1880" height="916" alt="image" src="https://github.com/user-attachments/assets/6cddbf8b-cb71-4be2-98de-55e489a699c4" />


**Dashboard en Grafana 1. "Infraestructura y Rendimiento Técnico":**

<img width="1905" height="851" alt="image" src="https://github.com/user-attachments/assets/598edf4f-e161-4380-8af8-908e12429bc7" />

**3 consultas PromQL de infraestructura:**

1. **CPU de la instancia** (demuestra que nunca superó el 46-71% durante el incidente):
```promql
100 - (avg by (instance) (rate(node_cpu_seconds_total{job="node_exporter_andysmotors_ev3", mode="idle"}[2m])) * 100)
```
<img width="1543" height="939" alt="image" src="https://github.com/user-attachments/assets/10a3308d-fb83-4edc-9bef-7f8cb7a3b196" />

2. **Disponibilidad técnica por servicio** (SLI de disponibilidad, SLO ≥ 99,5%):
```promql
(sum by (servicio) (rate(http_requests_total{status_code!~"5.."}[2m])) / sum by (servicio) (rate(http_requests_total[2m]))) * 100
```
<img width="1535" height="911" alt="image" src="https://github.com/user-attachments/assets/0e5a3845-59a5-4376-a54a-d2acd3aa50da" />

3. **Latencia p95 por servicio** (SLI de latencia, SLO ≤ 2 s / SLA ≤ 3 s):
```promql
histogram_quantile(0.95, sum by (le, servicio) (rate(http_request_duration_seconds_bucket[2m])))
```
<img width="1547" height="927" alt="image" src="https://github.com/user-attachments/assets/6cd019c4-4c11-4bee-9878-13e274f6b039" />

**Dashboard en Grafana 2. "Observabilidad de Negocio":**

<img width="1878" height="803" alt="image" src="https://github.com/user-attachments/assets/a3f3c007-236a-4270-9f8e-cd048fc20aa6" />


### 4.3 Instrumentación y Logs

Los logs de las seis plataformas (`/var/log/andysmotors/*.log`) se centralizan en el Log Group
`/andysmotors/evaluacion3/aplicaciones` de Amazon CloudWatch Logs.

> **Nota técnica:** la instancia `andys-motors-ev3` cuenta con dos mecanismos de ingesta de logs
> heredados de evaluaciones anteriores: el CloudWatch Agent configurado en la EP3 (apuntando a
> `/andysmotors/plataformas`, con un stream por plataforma) y un segundo mecanismo que escribe en
> `/andysmotors/evaluacion3/aplicaciones` (un stream único por instancia). Se identificó que este
> segundo Log Group es el que efectivamente recibe los eventos del incidente simulado, por lo que
> el filtro métrico y la alarma de esta evaluación se configuraron sobre él.

**Consulta de Logs Insights:**
```
SOURCE "/andysmotors/evaluacion3/aplicaciones" START=-1h END=0s |
fields @timestamp, servicio, nivel, mensaje, sucursal, cliente_nombre
| filter mensaje = "agendamiento descartado sin persistir"
| sort @timestamp desc
```

Captura del Log Group con su stream, y de la consulta de Logs Insights ejecutada:
<img width="1879" height="936" alt="image" src="https://github.com/user-attachments/assets/c3f85523-b5cb-4a14-94fb-052470fd0258" />
<img width="734" height="774" alt="image" src="https://github.com/user-attachments/assets/8a634757-b8a0-43ab-9267-8909f03ff345" />

### 4.4 Alarmas y Notificaciones

- **Filtro métrico:** `AgendamientosDescartadosEFT`, patrón `{ $.mensaje = "agendamiento descartado sin persistir" }`, namespace `AndysMotors`.
- **Alarma:** `AndysMotors-AgendaSilenciosa-EFT`, estadística `Sum`, período 5 min, umbral `>= 1`,
  `treat missing data as not breaching`.
- **Notificación:** tópico SNS `andysmotors-alertas`, con suscripción por correo confirmada.

**Validación realizada:** se activó manualmente el escenario `agenda_silenciosa` con tráfico real
durante ~3 minutos. La alarma transicionó de `OK` a `ALARM` en el ciclo de evaluación siguiente, y
la notificación llegó correctamente al correo suscrito.

Filtro métrico:
<img width="1047" height="692" alt="image" src="https://github.com/user-attachments/assets/b7f588b3-3ebe-4edb-a83a-1aa496422d0f" />

Historial de la alarma:
<img width="1457" height="344" alt="image" src="https://github.com/user-attachments/assets/d11f88d1-5491-4e89-b43c-349f90383bf1" />

Detalles de la alarma:
<img width="1495" height="869" alt="image" src="https://github.com/user-attachments/assets/6a2328d2-d83f-43c1-a814-78f593bb94c7" />

Notificación de la alarma:
<img width="1740" height="692" alt="image" src="https://github.com/user-attachments/assets/f16691e5-f7b8-44ab-9aad-d159260327a8" />

### 4.5 Estrategia FinOps

**Taxonomía de etiquetas:**

| Clave | Pregunta que responde | Valores permitidos | Convención |
|---|---|---|---|
| `Entorno` | ¿En qué ambiente opera? | `Produccion`, `Staging`, `Laboratorio-SRE` | PascalCase |
| `Responsable` | ¿Qué equipo administra el recurso? | `Equipo-SRE`, `Equipo-Finanzas`, `Equipo-Desarrollo` | PascalCase con guion |
| `CentroDeCostos` | ¿A qué partida se imputa el gasto? | `Observabilidad-Incidente-INC20261114` | PascalCase con guion |
| `Proyecto` | ¿A qué iniciativa pertenece? | `ADY1103-EFT-AndysMotors` | Mayúsculas/guion |
| `Plataforma` *(propia)* | ¿Qué sistema monitorea? | `Web`, `Agenda`, `CRM`, `Pagos`, `Stock`, `Gateway`, `Transversal` | PascalCase |

**Aplicación y auditoría:** se etiquetaron los 6 recursos del caso (instancia del incidente,
instancia de monitoreo, Log Group, alarma, tópico SNS y dashboard unificado de CloudWatch)
mediante AWS CLI, y se validó en la consola de cada servicio. La auditoría vía Resource Groups
Tagging API confirmó los 6 recursos correctamente etiquetados con `Proyecto=ADY1103-EFT-AndysMotors`.

EC2 andys-motors-ev3:
<img width="1167" height="531" alt="image" src="https://github.com/user-attachments/assets/255eb266-0dac-41dc-a669-5726b66885cb" />

EC2 monitoreo-andys-motors:
<img width="1170" height="447" alt="image" src="https://github.com/user-attachments/assets/204d5019-d484-4512-b10a-a9dd0adf2b67" />

Log group:
<img width="1163" height="528" alt="image" src="https://github.com/user-attachments/assets/8bd51925-cc50-4956-a00f-11d2c640b826" />

Alarma CloudWatch:
<img width="1288" height="852" alt="image" src="https://github.com/user-attachments/assets/2592b2d1-709a-4814-9e92-55ace9a7ce29" />

SNS:
<img width="1491" height="563" alt="image" src="https://github.com/user-attachments/assets/0cb74331-5e27-4879-a57b-920b06b339a7" />

Dashboard en CloudWatch:
<img width="1915" height="696" alt="image" src="https://github.com/user-attachments/assets/b8573d22-9ca4-4864-946b-deb7c99a3f2a" />

Bloqueo del TagEditor:
<img width="1606" height="366" alt="image" src="https://github.com/user-attachments/assets/6c884c19-972d-4355-b838-4ab36181cf00" />

Auditoría final de los recursos taggeados:
<img width="1167" height="264" alt="image" src="https://github.com/user-attachments/assets/4ac5b92c-a09d-4d7a-a8d6-b26fdfaaff9b" />


**Cost Allocation Tags:** se intentó agrupar el gasto real de la cuenta por la etiqueta
`CentroDeCostos` mediante `aws ce get-cost-and-usage --group-by Type=TAG,Key=CentroDeCostos`. El
resultado agrupó el 100% del gasto bajo la categoría vacía `CentroDeCostos$`, confirmando que,
pese a que los recursos están correctamente etiquetados, la atribución por etiqueta requiere
activar los Cost Allocation Tags — función restringida en cuentas vinculadas (linked account) de
AWS Academy Learner Lab, reservada a la cuenta de pago (payer account) en una organización real.

**Proyección financiera — pérdida del incidente vs. costo de la observabilidad:**

> **Nota metodológica — Exposición bruta en tiempo real vs. pérdida neta del post-mortem:**
> El panel de **Pérdida Financiera Acumulada** en Grafana mide la **exposición bruta en tiempo real** (el 100% de las operaciones afectadas en el momento en que ocurren), ya que durante una crisis en curso es imposible saber qué porcentaje de clientes podrá rescatarse días después. En contraste, la cifra final del post-mortem (**CLP 154.843.440** / ≈ USD 162.993) corresponde a una reconstrucción posterior tras ejecutar la campaña de recontacto comercial e incorporar los costos operativos de respuesta:
>
> | Cifra | Qué mide | Cómo se calcula |
> | :--- | :--- | :--- |
> | **Pérdida bruta** *(dashboard en vivo)* | El 100% de las transacciones perdidas durante la ventana del incidente, sin descontar recuperaciones posteriores (exposición máxima de riesgo en tiempo real). | `(solicitados - confirmados) × 279.720 + ...` *(fórmula PromQL del panel AC-3, equivalente a **≈ CLP 219,5M** con los volúmenes totales del post-mortem)* |
> | **Pérdida neta de ventas** *(post-mortem)* | Solo el negocio que no se logró rescatar tras la campaña de recontacto: 272 de 486 agendamientos (44% recuperado) y 65 de 163 oportunidades (60% recuperado). | **CLP 141.418.440** |
> | **Impacto directo total** *(cifra final reportada)* | La pérdida neta de ventas más los costos operativos extraordinarios de la crisis (sala de crisis, campaña de recontacto y compensaciones = **CLP 13.425.000**). | `141.418.440 + 13.425.000` = **CLP 154.843.440** |

Fórmula de pérdida combinada (Dashboard de Costos y Pérdidas), basada en los parámetros
económicos de la sección 4.2 del post-mortem:

```promql
((sum(increase(agendamientos_solicitados_total[$__range])) - sum(increase(agendamientos_confirmados_total[$__range]))) * 279720)
+
((sum(increase(oportunidades_creadas_total[$__range])) - sum(increase(oportunidades_vinculadas_total[$__range]))) * 186480)
+
(clamp_min(sum(increase(pagos_total{resultado!="aprobado"}[$__range])) - (0.04 * sum(increase(pagos_total[$__range]))), 0) * 0.22 * 1132200)
```

Costo mensual estimado de la observabilidad (metodología EP4, precios de lista CloudWatch):

| Componente | Cantidad medida en cuenta | Costo c/ Free Tier (USD) | Costo Lista Sin Free Tier (USD) |
| :--- | :--- | :--- | :--- |
| Series de métricas personalizadas | 17 series (`AndysMotors`, `AndysMotors/Negocio`, `CWAgent`) | USD 2,10 | USD 5,10 |
| Logs — ingesta y almacenamiento | 9,79 MB actuales (~1,5 GB/mes proyectado en producción) | USD 0,00 | USD 0,75 |
| Dashboards en CloudWatch | 3 dashboards (`AndysMotors-EFT-Incidente`, `Infraestructura`, `Negocio`) | USD 0,00 | USD 9,00 |
| Alarmas estándar en CloudWatch | 3 alarmas (`AgendaSilenciosa`, `AgendaSilenciosa-EFT`, `CostoTelemetria`) | USD 0,00 | USD 0,30 |
| Instancia EC2 Monitoreo (`t3.medium`) | 1 instancia activa 24/7 (730 horas/mes × USD 0,0416/h) | USD 30,37 | USD 30,37 |
| **Total Mensual** | | **USD 32,47** | **USD 45,52** |

Un solo incidente de 4 h 38 min costó CLP 154.843.440 (≈ USD 162.993). Mantener toda  esta plataforma de observabilidad activa durante un mes completo cuesta apenas CLP 43.244 (USD 45,52 en tarifa plena) — es decir, CLP 518.928 al año. La pérdida de un solo incidente equivale a 298 años de operación continua de esta solución de monitoreo.

Dashboard de Impacto Financiero y Costos FinOps en Grafana:

<img width="1839" height="815" alt="image" src="https://github.com/user-attachments/assets/7f6f1603-fe69-49bd-87ef-7d9b83b36360" />


### Métricas Clave Monitoreadas
* **Pérdida Financiera Acumulada (CLP):** Cálculo total del impacto económico acumulado en la ventana de tiempo.
* **Costo Mensual Observabilidad (CLP):** Costo fijo estimado de la infraestructura de monitoreo (`43.244 CLP`).
* **Pérdida por Agendamientos Fantasma (CLP / min):** Impacto por minuto derivado de la diferencia entre agendamientos solicitados y confirmados.
* **Pérdida por Oportunidades Huérfanas CRM (CLP / min):** Tasa de pérdida asociada a registros no gestionados en el CRM.

Dashboard de AWS:

<img width="1908" height="966" alt="image" src="https://github.com/user-attachments/assets/bea675bd-24d1-4a11-8e47-5029c356aabf" />

### 4.6 Evidencias Dinámicas (GIF o video)

* **Grabación completa de los dashboards (AC-1, AC-2, AC-3 y CloudWatch Unificado):** [`simplescreenrecorder-2026-12-08_16.19.17.mkv`](./simplescreenrecorder-2026-12-08_16.19.17.mkv)
* **Bitácora oficial generada por el simulador:** [`evidencias/bitacora_incidente_20261208-185726.csv`](./evidencias/bitacora_incidente_20261208-185726.csv)

Se evidencia en la grabación de pantalla, el dashboard de infraestructura, negocio, de costos y pérdidas y el dashboard unificado de CloudWatch. Junto con su respectiva alarma y notificación.

### 4.7 Tiempos de detección (bitácora vs. tu solución)

La simulación oficial (`bitacora_incidente_*.csv`, ejecutada a velocidad acelerada `x12` entre las `18:57:26 UTC` y `19:28:16 UTC`) permitió correlacionar la activación de cada falla con la respuesta de nuestros tableros y alertas:

| Escenario | Hora activación (bitácora UTC) | Hora de detección (alarma / dashboard) | Tiempo de detección observado | Equivalente en tiempo real del incidente (x12) |
| :--- | :--- | :--- | :--- | :--- |
| `agenda_silenciosa` | `19:03:27` | `19:05:30` (Alarma CloudWatch `ALARM` + correo SNS y divergencia en AC-2/AC-3) | **~2 min 03 s** | **~24 minutos** (vs. **3 h 08 min** en el post-mortem) |
| `db_lenta` | `19:07:51` | `19:08:20` (Curva de latencia p95 sube en Grafana AC-1) | **~29 s** | **~5,8 minutos** |
| `gateway_lento` | `19:10:47` | `19:11:15` (Latencia p95 de `pagos` supera umbral SLO de 2 s en AC-1) | **~28 s** | **~5,6 minutos** |
| `crm_huerfano` | `19:13:16` | `19:13:45` (Brecha entre oportunidades creadas y vinculadas en AC-2/AC-3) | **~29 s** | **~5,8 minutos** |
| `gateway_rechazos` | `19:14:56` | `19:15:25` (Caída de disponibilidad bajo 99,5% en AC-1 y aumento de rechazos en AC-2) | **~29 s** | **~5,8 minutos** |

**Comparación frente al post-mortem (`INC-2026-1114`):** en el incidente original el **MTTD fue de 3 h 08 min** (188 minutos) porque la falla silenciosa en Agenda no generó errores HTTP 5xx ni consumo anómalo de CPU, siendo detectada manualmente por reclamos de clientes en la sucursal Maipú. Con la arquitectura implementada, la alarma personalizada de CloudWatch (`AndysMotors-AgendaSilenciosa-EFT`) y los tableros de Grafana detectaron la anomalía en **~2 minutos reales** (~24 minutos equivalentes en la escala acelerada), reduciendo el tiempo de detección en más de un **87%**.
---

## 5. Conclusiones

- ¿Cómo la arquitectura implementada habría detectado "agenda_silenciosa" en minutos en vez de 3 h 08 min?

1. **Detección temprana orientada al negocio frente a fallas silenciosas:**
   La arquitectura implementada demostró que medir únicamente salud de infraestructura (CPU, memoria y códigos HTTP `200/201`) resulta insuficiente ante degradaciones lógicas como `agenda_silenciosa` o `crm_huerfano`. Al recolectar las métricas de negocio expuestas en `/metrics` con Prometheus y centralizar los logs JSON en CloudWatch con filtros métricos (`AgendamientosDescartadosEFT`), el sistema detectó la pérdida de persistencia en **~2 minutos** y notificó automáticamente vía Amazon SNS, eliminando la dependencia de reportes manuales en sucursales (que tardaron **3 h 08 min** en el incidente original).

- ¿Qué habría cambiado en el impacto económico (CLP 154.843.440) si la detección hubiera sido casi inmediata?

2. **Justificación financiera y mitigación del impacto económico:**
   El incidente `INC-2026-1114` provocó pérdidas directas por **CLP 154.843.440** (**USD 162.993**), acumulándose minuto a minuto durante casi cinco horas sin visibilidad gerencial. Con el Dashboard AC-3 traducido a impacto monetario en tiempo real y un costo operativo de observabilidad de apenas **USD 45,52/mes** (**USD 546,24/año** en tarifa plena), una detección en minutos habría acotado el daño económico a una fracción mínima del incidente y permitido escalar de inmediato el incidente de pagos (evitando clasificarlo erróneamente como P3 durante más de una hora).

- ¿Qué limitaciones quedaron (ej. duplicidad de Log Groups entre EP3 y EFT, restricción de Cost Allocation Tags en Learner Lab) y cómo se resolverían en una cuenta de producción real?

3. **Limitaciones identificadas y plan de evolución a producción:**
   * **Unificación de pipelines de logs:** durante el diagnóstico se identificó coexistencia de dos Log Groups heredados (`/andysmotors/plataformas` y `/andysmotors/evaluacion3/aplicaciones`). En producción se debe consolidar una única configuración de CloudWatch Agent con streams separados por microservicio y retención controlada (7 a 30 días) para evitar duplicidad de ingesta y almacenamiento.
   * **Atribución de costos (Cost Allocation Tags):** en AWS Academy Learner Lab la activación de etiquetas de asignación de costos en AWS Billing está restringida por tratarse de una cuenta vinculada (*linked account*). En una organización productiva real, el equipo FinOps activaría la clave `CentroDeCostos` desde la cuenta pagadora (*payer account*) para automatizar el *chargeback* en AWS Cost Explorer junto con alertas de presupuesto en AWS Budgets.
   * **Dimensionamiento de cómputo:** aunque `andys-motors-ev3` (`t3.small`) soportó la carga del laboratorio al mantener desacoplado el stack de Prometheus/Grafana en `monitoreo-andys-motors` (`t3.medium`), en un entorno productivo de alta concurrencia se recomienda escalar los nodos de aplicación y separar la base de datos hacia Amazon RDS con réplicas de lectura dedicadas para reportes analíticos.
