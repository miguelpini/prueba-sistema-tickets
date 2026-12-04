# SPRINT 4: CIERRE, RECURRENCIA, TRAZABILIDAD Y REPORTES EJECUTIVOS
## Automatización y Software del Bajío

### 1. Historias de Usuario Incluidas

* **HU-10: Resolución Técnica, Cierre Autorizado y Recurrencia**
  * **Registro de Solución:** Obligatoriedad de registrar la solución técnica detallada ($\ge 8$ caracteres) por parte del Responsable técnico asignado o Administrador.
  * **Cierre Conforme (Con Solución):** Confirmación formal de cierre por el Solicitante o Administrador, registrando solución documentada y fecha de cierre.
  * **Cierre Sin Solución (Justificado):** Modalidad de cierre cuando la avería no es técnicamente viable o el equipo está obsoleto; **conserva intactos todos los diagnósticos, comentarios e intentos previos** y exige obligatoriamente la justificación del motivo.
  * **Bloqueo Estricto tras Cierre (Inmutabilidad):** Al pasar a estado `Cerrado`, el ticket queda protegido y bloquea de manera terminante cualquier modificación ordinaria (cambio de estado, reasignación, nuevos comentarios ordinarios o carga de archivos).
  * **Atención por Recurrencia:** Si el problema reaparece en un ticket cerrado o resuelto, se permite generar una **nueva atención con folio correlativo independiente**, vinculada bidireccionalmente (`es_recurrencia=1`, `ticket_origen_recurrencia_id`), heredando equipo industrial, área y categoría.

* **HU-11: Auditoría y Trazabilidad Cronológica Completa**
  * **Recorrido Completo Reconstruible:** Reconstrucción integral de todos los eventos relevantes de la atención (creación, asignación, transiciones de estado, esperas, comentarios, evidencias, resolución, cierre y recurrencias).
  * **Identificación de Intervención:** Cada evento identifica claramente la **acción**, el **momento exacto** (timestamp inmutable generado por el servidor) y la **persona interviniente** (ID, nombre completo, correo y rol).
  * **Inmutabilidad Estricta:** Registro de solo adición (*append-only ledger*); no existe posibilidad de modificación o eliminación ordinaria de los registros de auditoría.
  * **Control de Visibilidad RBAC:** La trazabilidad respeta estrictamente los permisos de visibilidad del ticket, denegando el acceso (HTTP 403 Forbidden) a usuarios no participantes.

* **HU-12: Reportes Ejecutivos, Semáforo Preventivo y Exportación CSV**
  * **Resumen Ejecutivo y Métricas:** Conteos y distribución por estado, nivel de prioridad, categoría de falla y promedios de tiempos operativos (*Lead Time Total*, *Tiempo en Espera*, *Tiempo Neto de Atención*).
  * **Distinción de Situaciones Operativas:** Cuantificación analítica de tickets cerrados con solución, cerrados sin solución justificados, atenciones por recurrencia y tickets en espera.
  * **Semáforo de Mantenimiento Preventivo:** Monitoreo en tiempo real del estado de los equipos del catálogo industrial, clasificándolos en:
    - 🟢 **Al Día:** Mantenimiento vigente.
    - 🟡 **Próximo:** Vencimiento programado en $\le 7$ días.
    - 🔴 **Vencido:** Mantenimiento periódico expirado que requiere orden de trabajo.
  * **Exportación CSV Autorizada:** Descarga de reporte en formato CSV normalizado (RFC 4180) codificado con BOM UTF-8 (`\ufeff`) para compatibilidad directa y apertura nativa sin distorsión tipográfica en Microsoft Excel.

---

### 2. Estructura de Archivos del Sprint 4
```
sistema_tickets/
├── models/sprint_4/
│   ├── ticket.py                 # Modelo con resolución, cierre, recurrencia, bloqueo y trazabilidad
│   ├── reports.py                # Motor analítico de reportes, semáforo preventivo y exportador CSV
│   └── __init__.py               # Exportaciones de clases y compatibilidad retroactiva
├── templates/sprint_4/
│   ├── tickets/detail.html       # Vista de detalle con modales de solución, cierre, recurrencia y trazabilidad
│   └── reportes/dashboard.html   # Tablero ejecutivo con KPIs, filtros, semáforo y botón de exportación CSV
├── database/sprint_4/
│   └── schema_sprint4.sql        # DDL extendido con columnas de cierre, recurrencia y trazabilidad
├── tests/sprint_4/
│   ├── test_hu10_cierre_recurrencia.py # Pruebas automatizadas de HU-10
│   ├── test_hu11_trazabilidad.py        # Pruebas automatizadas de HU-11
│   ├── test_hu12_reportes_csv.py        # Pruebas automatizadas de HU-12
│   ├── run_sprint_4.py                 # Ejecutor autónomo de la suite Sprint 4
│   └── __init__.py
├── run_sprint4.bat               # Script ejecutable de 1 clic para Windows (Sprint 4)
└── run_all_tests.bat             # Suite integral completa (Sprints 1 a 4)
```

---

### 3. Ejecución de Pruebas Automatizadas

#### Ejecutar únicamente Sprint 4:
```cmd
run_sprint4.bat
```
o mediante línea de comandos:
```powershell
python tests/run_sprint_4.py
```

#### Ejecutar todos los Sprints (HU-01 a HU-12):
```cmd
run_all_tests.bat
```
o mediante línea de comandos:
```powershell
python tests/run_all_tests.py
```
