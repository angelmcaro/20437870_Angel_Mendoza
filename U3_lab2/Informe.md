# 19. Informe

**1. Despliegue, edición y limitación**

* **Cómo se desplegó el servidor:** Se desplegó una instancia local de **MongoDB Community Edition 7.0.43** en entorno Windows con el control de acceso habilitado (`security.authorization: enabled`). Se configuró el usuario administrador `admin` con el rol `root` en la base `admin`, y el usuario operativo `app_ventas` con privilegios `readWrite` sobre la base de datos `comercial`.

* **Qué no existe en Community:** La edición Community carece del subsistema de **auditoría nativa (`auditLog`)**, funcionalidad reservada exclusivamente para MongoDB Enterprise Advanced y MongoDB Atlas. Por ello, no dispone de registro nativo de eventos administrativos de autorización, cambios de roles ni filtrado de auditoría certificado.

* **Cómo se verificó:** Se comprobó ejecutando `db.version()` (que retornó `7.0.43`), `db.adminCommand({ buildInfo: 1 }).modules` (que devolvió un arreglo vacío `[]`, confirmando la ausencia del módulo `"enterprise"`) y `db.serverCmdLineOpts().parsed` para validar los parámetros activos de arranque.

**2. Perfilador**

* **Configuración:** El servidor inicia por defecto con el perfilador apagado (`was: 0`). Durante las pruebas se activó en nivel 2 (`db.setProfilingLevel(2)`) para capturar la totalidad de las operaciones, y posteriormente se ajustó a nivel 1 con expresión de filtrado (`db.setProfilingLevel(1, { filter: { op: { $in: ["insert", "update", "remove"] } } })`) para registrar únicamente operaciones de escritura.

* **Interpretación:** Almacena documentos en la colección limitada `comercial.system.profile` registrando el tipo de operación (`op`), espacio de nombres (`ns`), comando ejecutado (`command`), usuario (`user`), IP origen (`client`), aplicación (`appName`) y marca temporal (`ts`). Permite atribuir consultas y modificaciones de datos a una sesión específica, pero **no** guarda el valor previo de los documentos modificados ni respalda el contenido de los documentos eliminados.

* **Costo:** Genera una sobrecarga de entrada/salida (I/O) al escribir un documento de perfilado por cada operación capturada. Además, presenta un alto costo de retención porque `system.profile` es una colección limitada (*capped collection*) de 1 MB por defecto: en nivel 2 o bajo tráfico intenso, los registros antiguos se sobrescriben de forma silenciosa en poco tiempo.

**3. Bitácora de mongod**

* **Dónde se escribe:** La configuración persistente de salida se define en el archivo de configuración de `mongod` mediante `systemLog.destination: file` y `systemLog.path` (o en salida estándar si no se especifica), verificable con `db.serverCmdLineOpts().parsed`. En memoria RAM, el servidor mantiene un búfer circular con los últimos 1024 eventos consultable mediante `db.adminCommand({ getLog: "global" })`.

* **Accesos:** Registra los eventos de red (`NETWORK`) y autenticación (`ACCESS`), diferenciando los inicios de sesión exitosos (`msg: "Successfully authenticated"`, `result: 0`, `id: 5286306`) de los rechazados (`msg: "Failed to authenticate"`, `id: 5286307`). Internamente distingue una contraseña incorrecta (`result: 18`, `SCRAM authentication failed`) de un usuario inexistente (`result: 11`, `UserNotFound`), mientras devuelve un mensaje genérico al cliente para evitar la enumeración de cuentas.

* **Cambios de configuración:** Registra alteraciones dinámicas como `msg: "Profiler settings changed"`, detallando el estado previo (`from`), el nuevo (`to`) y el contexto de conexión (`ctx`). Correlacionando ese `ctx` con el evento `Successfully authenticated` previo dentro de la misma ejecución continua del servicio, se logra identificar al usuario responsable (`admin`).

**4. Privilegios**

* **Evidencia disponible:** Nula en los mecanismos nativos de esta edición. Ni `system.profile` (incluso en nivel 2) ni la bitácora global (`getLog`) registran comandos de gestión de permisos como `grantRolesToUser` o `revokeRolesFromUser`.

* **Control compensatorio:** Se implementó una colección dedicada (`auditoria.instantaneas_privilegios`) donde se almacenan capturas periódicas (*snapshots*) del estado de usuarios y roles obtenidas mediante `db.getUsers()`.

* **Su límite:** Al comparar dos instantáneas consecutivas, el control permite demostrar **si** ocurrieron cambios de privilegios y **qué roles** se agregaron o revocaron, pero **no** identifica **quién** ejecutó la modificación ni el **instante exacto** en que sucedió (solo acota la ventana de tiempo entre ambas capturas).

**5. Conservación**

* **Riesgos observados:**

  * Volatilidad de `getLog`, que reside solo en RAM, se limita a 1024 eventos y se vacía por completo al reiniciar el servidor.

  * Reinicio automático del nivel del perfilador a `0` tras reiniciar el servicio `mongod` si la opción no está fijada en el archivo de configuración.

  * Sobrescritura circular en `system.profile` al alcanzar su límite de 1 MB.

  * Pérdida de bitácoras históricas en disco al reiniciar si `systemLog.logAppend` no está establecido en `true`.

* **Exportación realizada:** Antes de reiniciar el servicio, se exportó el contenido de `system.profile` en formato JSON extendido (`evidencias/system-profile.json`) y se volcaron los eventos de la bitácora en memoria (`evidencias/bitacora-mongod.log`), complementándolo con la copia del archivo físico indicado en `systemLog.path` cuando aplica. Finalmente, se calcularon las sumas criptográficas SHA-256 de cada archivo exportado (`evidencias/hashes.sha256`) para asegurar la integridad de la evidencia.

**6. Comparación**

* **PostgreSQL (bitácora + disparador):** Ofrece la mayor trazabilidad sobre los datos al capturar valores anteriores y posteriores en `JSONB` mediante disparadores (*triggers*), además de registrar accesos, DDL y cambios de privilegios en bitácora; su principal limitación radica en las lecturas (`SELECT`), que requieren `pgaudit` para auditarse selectivamente sin saturar los logs.

* **MongoDB Community (perfilador + bitácora):** Permite auditar accesos exitosos y fallidos, cambios en la configuración del perfilador y operaciones de lectura o escritura (vía `system.profile`), pero **carece** de registro para cambios de privilegios y no conserva valores anteriores de los documentos, sumado a restricciones estrictas de retención (1 MB en perfilador y 1024 eventos en memoria).

* **MongoDB Enterprise / Atlas (auditoría nativa):** Cubre de manera nativa e integral accesos, cambios de privilegios, operaciones DDL, lecturas/escrituras (`DML`) y cambios de configuración con filtros granulares y persistencia en archivo o syslog, aunque al igual que Community no respalda automáticamente el valor previo del documento antes de una actualización.

**7. Recomendación**

Para una organización que requiera auditar cambios de privilegios en MongoDB con validez forense y cumplimiento normativo, se recomienda **migrar a MongoDB Enterprise Advanced o MongoDB Atlas** habilitando la auditoría nativa (`auditLog`) filtrada para eventos de administración y autorización (`grantRolesToUser`, `revokeRolesFromUser`, `createUser`, `updateUser`), complementada con el envío en tiempo real de las bitácoras hacia un sistema externo centralizado (SIEM) y el uso de proveedores de identidad externos (LDAP/OIDC) para gestionar roles fuera de la base de datos.

* **Hechos verificados en este laboratorio:**

  * MongoDB Community Edition 7.0.43 no incluye el módulo de auditoría (`buildInfo().modules` devuelve `[]`).

  * Ni `system.profile` en nivel 2 ni `getLog` registran la ejecución de `grantRolesToUser`.

  * El control compensatorio mediante instantáneas en `auditoria.instantaneas_privilegios` detecta qué rol cambió (`dbAdmin`), pero no atribuye autoría ni marca temporal exacta.

* **Supuestos de la recomendación:**

  * Se asume que la organización dispone del presupuesto para asumir el costo de licenciamiento Enterprise o suscripción a Atlas.

  * Se asume que existen políticas de segregación de funciones (SoD) y un servidor SIEM externo de solo escritura para impedir que un administrador con acceso `root` desactive la auditoría o altere los registros locales.

### 20. Preguntas de reflexión

**1. ¿Por qué el perfilador no debe presentarse como un mecanismo de auditoría de seguridad?**
Porque su propósito original es el diagnóstico de rendimiento (*performance tuning*), no el control de seguridad ni el cumplimiento forense. Carece de protecciones contra manipulación (cualquier administrador puede vaciarlo con `drop()` o apagarlo), utiliza una colección limitada de 1 MB que sobrescribe registros antiguos de forma automática, omite eventos críticos de seguridad como la asignación de privilegios (`grantRolesToUser`) y no guarda el estado previo de los datos modificados o eliminados.

**2. ¿Por qué el perfilador sí aporta trazabilidad aunque no sea auditoría?**
Porque mientras permanece activo captura metadatos operativos detallados de cada sentencia ejecutada: el tipo de operación (`op`), la colección afectada (`ns`), los parámetros del comando (`command`), la marca de tiempo (`ts`), el usuario autenticado (`user`), la dirección IP del cliente (`client`) y el identificador de la aplicación (`appName`). Esta información permite reconstruir la secuencia cronológica de acciones sobre los datos y vincular una modificación específica con la sesión que la originó.

**3. ¿Qué riesgo introduce el nivel 2 al registrar filtros de consultas que pueden contener datos personales?**
Al registrar todas las operaciones de lectura y escritura con sus predicados completos, el perfilador almacena en texto plano dentro de `system.profile` (y en el archivo de bitácora si superan el umbral de lentitud) los valores utilizados en los criterios de búsqueda, tales como nombres, RFC, correos electrónicos, teléfonos o identificadores financieros. Esto convierte a la colección del perfilador en un nuevo repositorio de información confidencial expuesto a cualquier usuario con permisos de consulta administrativa, aumentando el riesgo de fuga de datos e incumplimiento de normativas de privacidad.

**4. ¿Qué diferencia hay entre detectar un cambio y atribuirlo a alguien?**
**Detectar un cambio** consiste en comprobar objetivamente que el estado de un dato o permiso fue alterado respecto a una referencia previa (por ejemplo, confirmar mediante dos instantáneas que un usuario obtuvo el rol `dbAdmin`). **Atribuirlo a alguien** (rendición de cuentas o *accountability*) implica vincular de manera irrefutable dicha modificación con una identidad específica (`user`), una dirección de origen (`client`), una aplicación (`appName`) y un momento exacto (`ts`). Sin atribución no es posible determinar responsabilidades operativas ni legales ante un incidente.

**5. ¿Por qué reconocer una limitación técnica es parte del trabajo profesional del DBA?**
Porque ocultar las carencias de una plataforma o asegurar niveles de trazabilidad que el motor no soporta expone a la organización a hallazgos graves en auditorías, incumplimientos legales y decisiones erróneas basadas en una falsa sensación de seguridad. Un DBA profesional documenta con rigor el alcance real de las herramientas disponibles, implementa controles compensatorios para mitigar los riesgos detectados y presenta evidencia técnica objetiva para justificar inversiones en licenciamiento o arquitectura cuando el negocio lo requiere.