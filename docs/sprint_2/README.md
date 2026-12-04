# SPRINT 2: CATÁLOGOS, EQUIPOS INDUSTRIALES, SOLICITUDES Y FILTRADO
## Automatización y Software del Bajío

### 1. Historias de Usuario Incluidas
* **HU-04: Catálogos Básicos y Localización de Equipos**
  * Catálogo de equipos activos y áreas industriales de planta.
  * Localización por área y ubicación física específica.
  * Configuración de periodicidad preventiva en días (ej. 30, 60, 90, 180 días).
  * Semáforo de estatus preventivo (*Al día*, *Próximo*, *Vencido*).
  * Desactivación lógica conservando referencias históricas y trazabilidad.

* **HU-05: Registro de Solicitud Relacionada con Equipo**
  * Formulario de registro con selección obligatoria de equipo en estado Activo.
  * Generación de folio único correlativo (`TK-YYYY-NNN`).
  * Captura de solicitante, detector de la falla, situación y prioridad.
  * Carga de evidencias técnicas adjuntas con límite estricto de $\le 10$ MB.

* **HU-06: Consulta y Filtrado Avanzado para Participantes**
  * Búsqueda por folio único exacto o parcial.
  * Filtros combinados por equipo, solicitante, responsable, área, prioridad y estado.
  * Ámbito de visibilidad protegido según el rol y participación del usuario.
  * Manejo coherente de estado "Sin resultados" con botón de restablecimiento.
  * Detalle estructurado con descarga protegida de archivos de evidencia.

### 2. Estructura de Archivos del Sprint 2
```
sistema_tickets/
├── models/sprint_2/
│   └── equipment.py              # Modelo de equipos industriales, áreas y periodicidad
├── templates/sprint_2/
│   ├── equipos/list.html         # Inventario de equipos y semáforo preventivo
│   ├── equipos/form.html         # Formulario de alta y edición de equipos
│   ├── admin/areas.html          # Catálogo de áreas industriales
│   ├── tickets/create.html       # Registro de solicitudes vinculadas a equipos activos
│   └── tickets/list.html         # Listado de tickets con filtros combinados y búsqueda
├── database/sprint_2/
│   └── schema_sprint2.sql        # DDL de áreas, equipos, periodicidad y tickets base
├── tests/sprint_2/
│   ├── test_hu4_catalogos.py     # Pruebas automatizadas de catálogos y equipos
│   ├── test_hu5_ticket_equipo.py # Pruebas automatizadas de solicitud y evidencias <= 10 MB
│   ├── test_hu6_filtros.py       # Pruebas automatizadas de búsqueda y filtros
│   └── run_sprint_2.py           # Ejecutor de la suite de Sprint 2
└── run_sprint2.bat               # Script ejecutable de 1 clic para Windows
```

### 3. Ejecución de Pruebas Automatizadas
```cmd
run_sprint2.bat
```
o con Python:
```bash
python tests/sprint_2/run_sprint_2.py
```

