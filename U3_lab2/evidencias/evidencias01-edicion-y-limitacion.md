# Actividad 1 — Lo que no existe en esta edición

**1. ¿Qué edición de MongoDB estás usando? ¿Qué evidencia lo demuestra?**
Se está utilizando **MongoDB Community Edition** (versión `7.0.43`). La evidencia irrefutable que lo demuestra es el resultado del comando `db.adminCommand({ buildInfo: 1 }).modules`, el cual devuelve un arreglo vacío (`[]`). Si se tratara de MongoDB Enterprise Advanced, dicho arreglo incluiría explícitamente el módulo `"enterprise"`, que es el encargado de habilitar las funciones nativas de auditoría avanzada.

**2. ¿A dónde escribe tu servidor su bitácora? ¿Cómo lo sabes?**
*   **En el resultado de referencia mostrado:** Al no figurar la sección `systemLog` dentro de la salida de `db.serverCmdLineOpts().parsed`, el servidor está enviando sus registros de bitácora directamente a la **salida estándar (`stdout`)** de la consola o terminal donde se inició el proceso `mongod`.
*   **En un despliegue local configurado (como Windows o servicios de sistema):** Se comprueba inspeccionando el objeto `systemLog` dentro de la salida de `db.serverCmdLineOpts().parsed` (o revisando el archivo `mongod.cfg` indicado en la ruta `config`), donde se especifica el destino (`destination: file`) y la ruta exacta del archivo de log (`path`, por ejemplo, `C:\Program Files\MongoDB\Server\7.0\log\mongod.log`). *(Nota: Verifica tu salida local de `serverCmdLineOpts().parsed` para anotar la ruta exacta de tu instalación).*

**3. Según REF-U3-04, ¿qué cuatro categorías de eventos registraría la auditoría nativa?**
La auditoría nativa de MongoDB Enterprise registra eventos agrupados en cuatro categorías principales:
1.  **Autenticación y autorización:** Intentos de inicio de sesión (exitosos y fallidos) y validaciones de permisos.
2.  **Operaciones DDL (Definición de Datos):** Creación, modificación o eliminación de bases de datos, colecciones e índices (`createCollection`, `dropDatabase`, `createIndex`, etc.).
3.  **Operaciones DML / CRUD (Manipulación de Datos):** Lecturas, inserciones, actualizaciones y eliminaciones sobre los documentos (cuando se habilita `auditAuthorizationSuccess`).
4.  **Administración y replicación:** Cambios de configuración del servidor, gestión de usuarios/roles (`createUser`, `grantRolesToUser`), apagado del servidor y cambios en el estado de los *Replica Sets* o *Shards*.

**4. ¿Qué tendría que evaluar una organización antes de licenciar Enterprise o migrar a Atlas solo para obtener auditoría?**
Antes de asumir los costos de licenciamiento o migración hacia una solución comercial, la organización debe realizar un análisis integral considerando los siguientes factores:
*   **Costo-beneficio y presupuesto:** Evaluar si el costo de las licencias de MongoDB Enterprise o el consumo en la nube de MongoDB Atlas se justifica frente al valor crítico de los datos protegidos.
*   **Cumplimiento normativo y legal:** Determinar si las regulaciones aplicables a su industria (como PCI-DSS, HIPAA, GDPR o normativas financieras) exigen auditoría nativa certificada a nivel de lectura (`SELECT`/`find`), o si basta con controles compensatorios.
*   **Alternativas arquitectónicas en Community:** Analizar si es viable cubrir los requerimientos mediante soluciones alternativas en la edición gratuita, tales como **Change Streams** para capturar cambios en tiempo real, bitácoras a nivel de aplicación (middleware/API), o herramientas de monitoreo externo.
*   **Soberanía de datos y latencia (en caso de Atlas):** Evaluar si las políticas internas permiten alojar los datos en infraestructura de nube pública y el impacto en la latencia de red frente a un despliegue local (*on-premise*).