# Actividad 1 — Revisar la configuración de registro por defecto

**1. Con esta configuración, ¿se registra quién se conecta?**
No. El parámetro `log_connections` está configurado en `off`, por lo que el servidor no guarda ningún registro en la bitácora cuando un usuario inicia, o intenta iniciar, una sesión.

**2. ¿Se registran las sentencias UPDATE?**
No de forma rutinaria. Debido a que el parámetro `log_statement` tiene el valor `none`, las consultas de modificación de datos (como `UPDATE`, `INSERT` o `DELETE`) no se guardan en la bitácora. Solo quedarían registradas si la sentencia falla y produce un error, ya que `log_min_error_statement` está definido en `error`.

**3. ¿La línea de bitácora incluye el usuario o la dirección IP del cliente?**
No. El formato actual definido en `log_line_prefix` es `%m [%p] `. Esto indica que cada entrada en el log únicamente incluye la fecha/hora (`%m`) y el ID del proceso del sistema operativo (`%p`). Carece de las variables necesarias para registrar el usuario (`%u`) o la dirección IP/host del cliente (`%h`).

**4. ¿En qué zona horaria se registran los eventos? ¿Por qué importa al reconstruir una cronología?**
Los eventos se están registrando en la zona horaria `Etc/UTC` (Tiempo Universal Coordinado). Utilizar UTC es una práctica crítica en ciberseguridad para reconstruir cronologías exactas durante un incidente forense. Permite correlacionar los *logs* de la base de datos con los registros de firewalls, servidores web y aplicaciones distribuidas geográficamente, eliminando las discrepancias generadas por las zonas horarias locales o los cambios de horario de verano.

**5. Con logging_collector = off, ¿quién decide dónde termina la bitácora: PostgreSQL o el mecanismo con que se desplegó el servidor?**
Lo decide el mecanismo de despliegue (el sistema operativo, systemd, Docker, etc.). Al tener `logging_collector` en `off`, PostgreSQL renuncia a gestionar sus propios archivos de log internamente y simplemente escupe los mensajes hacia la salida de error estándar (`stderr`, definido en `log_destination`). Es el entorno que ejecuta el servicio quien captura esa salida y decide si la manda a la consola, al visor de eventos o a un archivo de texto plano.