# Actividad 7 — Cambios de privilegios: el límite más importante

**1. ¿Por qué un cambio de privilegios es uno de los eventos auditables más importantes?**
* **Escalada de privilegios y ruptura del mínimo privilegio:** Otorgar roles administrativos (como `dbAdmin` o `root`) a una cuenta operativa rompe el principio de menor privilegio y convierte una cuenta de bajo impacto en un vector de control total sobre la base de datos.
* **Evasión de controles posteriores:** Un usuario o atacante que obtiene privilegios elevados puede desactivar el perfilador, borrar colecciones de auditoría o crear cuentas traseras (*backdoors*) para ocultar sus acciones futuras.
* **Cumplimiento normativo e investigación de incidentes:** Las normativas de seguridad (ISO 27001, PCI-DSS, SOC 2) exigen demostrar quién tiene acceso a qué información y detectar de inmediato cualquier elevación no autorizada de permisos, ya sea por error operativo, abuso interno o compromiso de credenciales.

**2. ¿Con qué frecuencia tomarías instantáneas? ¿Qué factores influyen?**
* **Frecuencia recomendada:** En entornos productivos estándar, se recomienda ejecutar la captura de forma automatizada **cada 1 a 6 horas** (o al menos **una vez al día** en entornos de menor criticidad), complementándola con tomas manuales o disparadas por evento justo antes y después de cada ventana de mantenimiento.
* **Factores que influyen en la decisión:**
  * **Sensibilidad de los datos y cumplimiento:** Bases de datos con información financiera, fiscal o personal regulada requieren intervalos más cortos para reducir la ventana de exposición ante una escalada no autorizada.
  * **Tiempo máximo de detección tolerable:** Define cuánto tiempo puede permanecer activo un privilegio indebido antes de disparar una alerta al equipo de seguridad.
  * **Dinamismo operativo:** La frecuencia con la que se crean usuarios o modifican roles de manera legítima en la organización.
  * **Impacto en almacenamiento:** Dado que la metadata de usuarios ocupa muy pocos kilobytes, el costo de almacenamiento es mínimo, pero generar demasiadas instantáneas sin cambios puede dificultar la revisión si no se acompaña de alertas diferenciales.

**3. ¿Quién debería poder escribir en `auditoria.instantaneas_privilegios`?**
* **Exclusivamente una cuenta de servicio automatizada** (por ejemplo, `svc_auditoria_snapshots`) ejecutada mediante una tarea programada (*cron* o *Task Scheduler*) desde un entorno seguro y controlado.
* **Privilegios mínimos de solo inserción (`insert`):** Esta cuenta debe contar únicamente con permiso de inserción sobre la colección `auditoria.instantaneas_privilegios`, sin permisos de actualización (`update`) ni eliminación (`remove`), garantizando que el historial funcione como un registro inmutable (*append-only*).
* **Restricción a usuarios operativos y administradores:** Las cuentas de aplicación (`app_ventas`) no deben tener ningún acceso a la base `auditoria`, y los administradores operativos cotidianos deberían contar únicamente con permisos de lectura (`read`) para evitar que puedan alterar o borrar las evidencias.

**4. Redacta en tres líneas cómo comunicarías esta limitación a Dirección.**
La edición Community de MongoDB no registra de forma nativa en sus bitácoras los cambios de permisos administrativos en tiempo real.
Como control compensatorio, implementamos capturas periódicas automáticas que permiten detectar si algún usuario recibió privilegios adicionales y qué roles fueron modificados.
Este mecanismo acota el rango de tiempo en que ocurrió el cambio, pero no identifica quién lo ejecutó ni el instante exacto, por lo que para una trazabilidad forense completa se requeriría centralizar la administración o licenciar una edición con auditoría nativa.