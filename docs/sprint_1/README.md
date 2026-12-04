# SPRINT 1: SEGURIDAD, AUTENTICACIÓN, ROLES (RBAC) Y CUENTAS
## Automatización y Software del Bajío

### 1. Historias de Usuario Incluidas
* **HU-01: Autenticación Segura y Cierre de Sesión**
  * Pantalla de login de alta fidelidad basada en mockups.
  * Validación criptográfica con PBKDF2-HMAC-SHA256 y salt único.
  * Mensaje genérico uniforme que previene enumeración de usuarios.
  * Cierre seguro de sesión con revocación de tokens y redirección.
  * Autoservicio de registro y recuperación de contraseña con validación de correo (`@`) y contraseña (mínimo 8 caracteres, números, mayúsculas y minúsculas).
  * Barra interactiva de seguridad (Débil, Buena, Excelente) y botones de ayuda contextual `?`.

* **HU-02: Control de Acceso Basado en Roles (RBAC) y Participación**
  * Tres roles de negocio: `Admin`, `Responsable`, `Usuario`.
  * Validación estricta a nivel de servidor (HTTP 403 Forbidden).
  * Usuarios comunes solo visualizan y operan tickets creados por ellos.
  * Técnicos únicamente visualizan tickets donde tienen asignación técnica.
  * Administradores cuentan con acceso global y exclusivo a paneles de gestión.

* **HU-03: Módulo de Gestión de Cuentas de Usuario**
  * Exclusivo para rol Administrador (`/admin/usuarios`).
  * Alta de cuentas con unicidad de nombre de usuario y correo electrónico.
  * Edición de perfiles y restablecimiento seguro de claves.
  * Desactivación y reactivación lógica conservando referencias históricas intactas.

### 2. Estructura de Archivos del Sprint 1
```
sistema_tickets/
├── models/sprint_1/
│   └── user.py                   # Modelo de usuarios, hashing PBKDF2 y validaciones
├── templates/sprint_1/
│   ├── login.html                # Pantalla de login con botones de ayuda (?) y recuperación
│   ├── register.html             # Registro con validación de @ y barra de seguridad
│   ├── recuperar_password.html   # Recuperación de contraseñas con barra de fortaleza
│   ├── dashboard.html            # Panel de control protegido por roles
│   ├── admin/users.html          # Gestión de cuentas de usuario
│   └── errors/403.html           # Plantilla de error HTTP 403 Forbidden
├── database/sprint_1/
│   └── schema_sprint1.sql        # DDL de usuarios, roles e índices
├── tests/sprint_1/
│   ├── test_hu1_auth.py          # Pruebas automatizadas de autenticación y sesiones
│   ├── test_hu2_rbac.py          # Pruebas automatizadas de RBAC y bloqueo 403
│   ├── test_hu3_users.py         # Pruebas automatizadas de administración de cuentas
│   └── run_sprint_1.py           # Ejecutor de la suite de Sprint 1
└── run_sprint1.bat               # Script ejecutable de 1 clic para Windows
```

### 3. Ejecución de Pruebas Automatizadas
```cmd
run_sprint1.bat
```
o con Python:
```bash
python tests/sprint_1/run_sprint_1.py
```

