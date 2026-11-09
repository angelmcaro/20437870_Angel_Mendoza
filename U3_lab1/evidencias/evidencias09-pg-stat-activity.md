# Actividad 9 — Sesiones activas con `pg_stat_activity`

**1. ¿Qué columna permite relacionar una sesión con sus líneas de bitácora?**
La columna `pid` (Process ID). Cada conexión o sesión en PostgreSQL es manejada por un proceso del sistema operativo dedicado, el cual tiene un ID único. En la vista `pg_stat_activity`, este valor se encuentra en la columna `pid`, y es exactamente el mismo número que aparece entre corchetes `[%p]` en cada línea de la bitácora según configuramos en nuestro `log_line_prefix`.

**2. Después de que termina el reporte, ¿qué fuente conserva evidencia de que existió?**
Solo la bitácora (los archivos de log, consultados a través de `dba.bitacora`) conserva la evidencia histórica. La vista `pg_stat_activity` es puramente dinámica y en tiempo real; en el instante en que la sesión termina o se desconecta, el registro desaparece de esta vista. Por tanto, para auditorías forenses a posteriori, dependemos exclusivamente de que el evento haya quedado registrado en la bitácora.

**3. ¿Por qué `client_addr` aparece vacío en la sesión del administrador?**
Aparece vacío (nulo) porque la sesión del administrador se conectó utilizando un *socket* de dominio Unix local en lugar de una conexión TCP/IP. Cuando la conexión es por *socket* local, no hay una dirección IP cliente ni puerto asociado que registrar, ya que la comunicación ocurre directamente a través del sistema de archivos interno del sistema operativo.