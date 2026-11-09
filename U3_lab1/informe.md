# Informe 

## 1. Despliegue y situación inicial
*   **Cómo se desplegó el servidor:** El entorno se configuró utilizando una instancia local de PostgreSQL 16 sobre Windows[cite: 14], estableciendo la base de datos relacional `comercial` y creando roles específicos con privilegios segregados (`app_ventas`, `soporte_ana`, y el rol auditor).
*   **Qué registraba por defecto:** Inicialmente, el servidor contaba con una configuración predeterminada de bitácoras muy limitada. Los logs solo capturaban conexiones básicas y errores graves (`log_min_error_statement`), dejando desactivado el registro detallado de sentencias ejecutadas (`log_statement`), DDL o accesos.
*   **Por qué no permitía responder a Dirección:** Debido a la ausencia de políticas de logging e historiales de auditoría previos, cualquier modificación, intento de acceso o cambio de datos realizado antes de aplicar los mecanismos de control no dejó huella en el sistema, haciendo imposible reconstruir cronologías fidedignas o fincar responsabilidades sobre modificaciones no autorizadas (como el cambio inicial del RFC).


## 2. Configuración aplicada
Se modificaron diversos parámetros del motor de base de datos para habilitar la trazabilidad forense:
*   **`log_statement = 'ddl'`:** Configurado para registrar automáticamente todas las sentencias de definición de datos (`CREATE`, `ALTER`, `DROP`), permitiendo rastrear cambios estructurales.
*   **`log_line_prefix`:** Personalizado para inyectar contexto crítico en cada línea de la bitácora (incluyendo marca de tiempo UTC, ID de proceso `[%p]`, usuario de sesión, base de datos y dirección IP del cliente).
*   **`shared_preload_libraries = 'pgaudit'`:** Configurado a nivel de sistema para precargar la extensión avanzada `pgaudit`, requiriendo un reinicio del servicio de PostgreSQL en Windows para su activación[cite: 14].
*   **Parámetros de `pgaudit`:** Se estableció `pgaudit.log = 'role, ddl'`[cite: 18], `pgaudit.role = 'auditor_datos'`[cite: 18] y `pgaudit.log_relation = on`[cite: 18] para auditar de manera quirúrgica las operaciones sobre columnas sensibles (como RFC y teléfono).


## 3. Eventos observados
Durante el desarrollo del laboratorio se interpretaron diversos tipos de eventos registrados en las bitácoras y tablas de auditoría:
*   **Errores y accesos rechazados:** Intentos de usuarios (`soporte_ana`) por ejecutar operaciones fuera de su ámbito de privilegios (ej. `DELETE` en la tabla clientes), bloqueados de inmediato por el motor.
*   **Operaciones DDL:** Trazas exactas del momento en que el administrador alteró esquemas de tablas o desactivó momentáneamente disparadores.
*   **Eventos de objeto (`pgaudit`):** Registros detallados que indican el tipo de acción (`READ`, `WRITE`) sobre columnas específicas protegidas por privilegios de rol auditor.


## 4. Auditoría del dato
*   **Diseño de la tabla:** Se creó el esquema protegido `auditoria` con la tabla `cambios_clientes`, empleando tipos de datos robustos como `TIMESTAMPTZ` para marcas temporales UTC e incorporando campos en formato documental `JSONB` (`valores_antes` y `valores_despues`) para desacoplar el histórico de futuros cambios estructurales en la tabla principal.
*   **Papel de `SECURITY DEFINER`:** Permite que la función de auditoría se ejecute temporalmente con los privilegios del superusuario o creador de la misma, logrando insertar registros en el esquema de auditoría de manera transparente incluso cuando es invocada por usuarios operativos (como `app_ventas`) que carecen de permisos directos sobre dicho esquema.
*   **Papel de `session_user`:** Garantiza la captura fidedigna de la identidad real del usuario que estableció la conexión original a la base de datos, evitando que se oculte tras cambios dinámicos de privilegios.
*   **Resultado del incidente auditado:** Ante una modificación no autorizada del RFC de un cliente, el disparador (*trigger*) capturó automáticamente el estado previo y posterior en la tabla de auditoría, permitiendo identificar al actor, la aplicación de origen (`app-ventas-web`), la IP y los valores exactos modificados.


## 5. Limitaciones
*   **Lecturas (`SELECT`):** Las consultas de solo lectura no generan registros por defecto a menos que se implementen mecanismos específicos como `pgaudit` a nivel de objeto o configuraciones extensivas, ya que los disparadores relacionales (*triggers*) en PostgreSQL solo actúan ante eventos de modificación (`INSERT`, `UPDATE`, `DELETE`).
*   **Volumen de datos:** Un comando masivo (`UPDATE` sin `WHERE` en una tabla con millones de registros) activa el disparador fila por fila, generando una carga masiva de transacciones en la tabla de auditoría que puede saturar el almacenamiento y degradar drásticamente el rendimiento del servidor.
*   **Administrador con control total:** Ningún mecanismo de seguridad nativo dentro de la misma instancia de base de datos puede proteger la integridad de los logs frente a un superusuario o administrador con control absoluto del sistema operativo, el cual puede desactivar disparadores o alterar archivos locales.


## 6. Riesgos de la bitácora
*   **Secretos expuestos:** Si se utilizan niveles de registro excesivos como `log_statement = 'all'`, las bitácoras almacenan en texto plano datos sensibles (contraseñas, tokens, información personal y financiera), convirtiendo el archivo de log en un nuevo repositorio vulnerable.
*   **Pérdida de información:** Conservar los registros únicamente de forma local en el disco del servidor expone la evidencia ante fallas de hardware, corrupción del sistema o borrado intencional por parte de intrusos.
*   **Acceso de terceros:** Si los permisos de lectura sobre las carpetas de logs o los esquemas de auditoría no están estrictamente confinados, usuarios no autorizados podrían extraer información confidencial de la organización.


## 7. Cronología y conclusión
*   **¿Puede demostrarse quién cambió un dato sensible y qué valor tenía antes?:** Sí. Gracias a la combinación de una arquitectura basada en funciones de auditoría con disparadores (*triggers*), almacenamiento en formato `JSONB` para el estado histórico (`valores_antes`), y el soporte de la extensión `pgaudit`, el sistema es capaz de reconstruir cronologías exactas, identificar con precisión al usuario de sesión, la dirección IP y demostrar de manera irrefutable qué valor exacto poseía el dato sensible antes de ser modificado.

# Preguntas de reflexión

**1. ¿Por qué la auditoría no puede configurarse después de un incidente para investigarlo?**
Porque los mecanismos de auditoría (como los registros detallados en las bitácoras o los disparadores en las tablas) no son retroactivos; solo pueden capturar y registrar eventos a partir del momento exacto en que son activados y configurados en el servidor. Si un incidente ocurre cuando la auditoría estaba desactivada o con un nivel de logging insuficiente, la información de lo sucedido nunca se escribió en el disco, por lo que no existirá ningún rastro forense que investigar después del hecho.

**2. ¿Por qué conviene que la bitácora la administre el propio servidor y no el mecanismo de despliegue?**
Porque el motor de base de datos interactúa de manera directa, nativa y a nivel de transacciones con cada operación que ocurre sobre los datos. Un mecanismo externo de despliegue o contenedorización solo gestiona el ciclo de vida de la infraestructura, pero carece de la visibilidad interna para registrar las sentencias SQL específicas, el contexto de las sesiones, los cambios de filas o los errores de autenticación en tiempo real con la precisión y el aislamiento que ofrece el motor relacional.

**3. ¿Por qué el prefijo de línea es tan importante como el nivel de `log_statement`?**
Porque el nivel de `log_statement` determina *qué* tipo de acciones se graban (por ejemplo, DDL o modificaciones), pero el prefijo de línea (`log_line_prefix`) aporta el contexto crítico indispensable para darles sentido: **quién** lo hizo (usuario), **desde dónde** (dirección IP), **en qué proceso** (`pid`) y **cuándo** (marca de tiempo exacta en UTC). Sin un prefijo adecuado, una sentencia registrada en la bitácora es solo texto aislado que no permite identificar al autor ni reconstruir una línea de tiempo confiable.

**4. ¿Qué diferencia práctica hay entre registrar la sentencia y registrar el cambio en el dato?**
*   **Registrar la sentencia** (vía bitácoras o `log_statement`) guarda la instrucción SQL tal como fue enviada (ej. `UPDATE clientes SET rfc = '...' WHERE id = 3;`). Esto muestra la intención del usuario, pero no siempre preserva el valor exacto que existía previamente ni el resultado posterior si el dato vuelve a cambiar.
*   **Registrar el cambio en el dato** (vía triggers y tablas de auditoría con `JSONB`) captura de forma permanente el estado completo de la información antes y después de la modificación (`valores_antes` / `valores_despues`), permitiendo conocer con exactitud matemática el impacto real sobre el registro y facilitando operaciones de reversión (*rollback*).

**5. ¿Qué evidencia ofrece `pg_stat_activity` que no ofrece la bitácora, y viceversa?**
*   `pg_stat_activity` ofrece visibilidad **en tiempo real y dinámica**: muestra qué consultas se están ejecutando exactamente en este instante, el estado actual de los procesos activos, bloqueos y conexiones vivas. Sin embargo, al ser volátil, toda esa información desaparece en cuanto la sesión termina.
*   **La bitácora**, en cambio, ofrece **persistencia histórica**: guarda un registro cronológico permanente de eventos pasados (incluso de sesiones que ya finalizaron, errores o accesos fallidos), permitiendo realizar auditorías a posteriori, algo imposible con la vista estática.

**6. Si el administrador puede cambiar `log_statement` a `none` y desactivar el disparador, ¿quién audita al administrador?**
Técnicamente, ningún mecanismo interno dentro de la misma instancia de base de datos puede vigilar o restringir de manera infalible a un superusuario con control total, ya que este posee los privilegios necesarios para alterar cualquier configuración. Por lo tanto, la verdadera auditoría al administrador se logra mediante controles organizacionales y externos:
*   **Segregación de funciones (SoD):** Establecer por política que la persona que opera la base de datos no sea la misma que revisa los logs.
*   **Exportación centralizada (SIEM):** Enviar las bitácoras en tiempo real hacia un servidor de logs externo e independiente, protegido contra modificaciones, donde el administrador local no tenga permisos de borrado ni acceso root para alterar las evidencias.