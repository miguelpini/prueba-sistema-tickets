# SPRINT 3: ATENCIÓN TÉCNICA, CICLO DE VIDA, TIEMPOS Y EVIDENCIAS
## Automatización y Software del Bajío

### 1. Historias de Usuario Incluidas
* **HU-07: Clasificar y Asignar/Reasignar Ticket**
  * Asignación y reclasificación técnica exclusiva para el Administrador.
  * Validación obligatoria de técnico con rol `Responsable` y estatus `Activo`.
  * Nombre del responsable visible en listados y vista de detalle.
  * **Motivo obligatorio en cualquier reasignación técnica**.
  * Auditoría inmutable en `ticket_historial` (responsable anterior, nuevo, autor, fecha y motivo).

* **HU-08: Transiciones Válidas de Estado, Esperas y Tiempos**
  * Máquina de Estados Finita (FSM: `Abierto` $\to$ `En Proceso` $\to$ `En Espera` $\to$ `Resuelto` $\to$ `Cerrado`).
  * Rechazo automático de transiciones inválidas sin modificar el estado en base de datos.
  * **Motivo obligatorio en esperas (`En Espera`) y cancelaciones (`Cancelado`)**.
  * **Vinculación obligatoria al ticket original en caso de `Duplicado`**.
  * Cálculo y distinción de métricas temporales:
    - *Lead Time Total* (desde registro hasta resolución/cierre).
    - *Tiempo en Espera* (pausas justificadas acumuladas).
    - *Tiempo Neto de Atención* (Lead Time menos tiempos de pausa).

* **HU-09: Comentarios y Evidencias Cronológicas**
  * Registro de notas técnicas exclusivo para participantes autorizados (Admin, Responsable asignado, Solicitante creador).
  * Bloqueo estricto con HTTP 403 para usuarios externos o ajenos.
  * Autor (`usuario_id`, nombre, rol) y fecha (`created_at`) inmutables generados por el servidor.
  * Orden cronológico ascendente estricto en la bitácora.
  * Carga y descarga protegida de archivos de evidencia técnica (límite estricto $\le 10$ MB).

### 2. Estructura de Archivos del Sprint 3
```
sistema_tickets/
├── models/sprint_3/
│   └── ticket.py                 # Modelo completo de tickets, FSM, auditoría y tiempos
├── templates/sprint_3/
│   └── tickets/detail.html       # Vista de detalle con transiciones, reasignación y bitácora
├── database/sprint_3/
│   └── schema_sprint3.sql        # DDL con soporte completo de FSM, historial y adjuntos
├── tests/sprint_3/
│   ├── test_hu7_asignacion.py    # Pruebas automatizadas de asignación y auditoría
│   ├── test_hu8_transiciones.py  # Pruebas automatizadas de FSM, esperas y tiempos
│   ├── test_hu9_comentarios.py   # Pruebas automatizadas de bitácora y evidencias
│   └── run_sprint_3.py           # Ejecutor de la suite de Sprint 3
└── run_sprint3.bat               # Script ejecutable de 1 clic para Windows
```

### 3. Ejecución de Pruebas Automatizadas
```cmd
run_sprint3.bat
```
o con Python:
```bash
python tests/sprint_3/run_sprint_3.py
```

