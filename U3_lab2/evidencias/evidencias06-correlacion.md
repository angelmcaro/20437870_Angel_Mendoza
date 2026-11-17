# Actividad 6 — Correlacionar un cambio de configuración con su autor

**1. ¿Qué usuario cambió la configuración del perfilador? ¿Qué dos eventos lo demuestran?**
* **Usuario responsable:** El usuario `admin` (autenticado contra la base de datos `admin` desde el cliente `127.0.0.1:37200`).
* **Los dos eventos que lo demuestran:**
  1. **Evento de autenticación (`Successfully authenticated`):** Registrado a las `2026-10-25T22:52:56.959+00:00` en el contexto de conexión `conn31`, el cual asocia de forma inequívoca dicha conexión con la identidad `user: 'admin'`.
  2. **Evento de modificación (`Profiler settings changed`):** Registrado 40 milisegundos después (`2026-10-25T22:52:56.999+00:00`) bajo el mismo identificador de contexto `ctx: 'conn31'`, en el que se cambia la configuración del perfilador en la base `comercial` de `level: 0` a `level: 1` con filtro de escritura.

**2. ¿Qué condición debe cumplirse para que esta correlación sea válida? (Piensa en qué pasa si el servidor se reinicia y los números de conexión vuelven a empezar.)**
Para que la correlación mediante el campo `ctx` sea válida, deben cumplirse dos condiciones fundamentales:
* **Continuidad del proceso sin reinicios del servidor:** Ambos eventos deben haber ocurrido dentro de la misma ejecución continua del servicio `mongod`. MongoDB asigna los nombres de contexto (`conn1`, `conn2`, `conn31`, etc.) mediante un contador incremental en memoria que se restablece a `1` cada vez que el servidor se reinicia. Si ocurre un reinicio, otro usuario posterior podría recibir el mismo identificador `conn31`.
* **Coherencia cronológica y de sesión:** La marca de tiempo (`t`) de la autenticación exitosa debe ser anterior a la del cambio de configuración, y no debe existir un evento de cierre de conexión (`end connection`) para ese `ctx` en el intervalo entre ambas operaciones.

**3. ¿Por qué es relevante que quede registrado un cambio de configuración del propio mecanismo de registro?**
* **Detección de sabotaje y técnicas anti-forenses:** Un atacante o administrador malintencionado suele desactivar el perfilador (`level: 0`) o modificar sus filtros antes de ejecutar acciones ilícitas para no dejar rastro. Registrar el cambio de configuración expone el intento de evasión y permite identificar quién apagó la vigilancia.
* **Justificación de huecos en la evidencia:** Permite auditar la disponibilidad del monitoreo y demostrar con certeza si la ausencia de registros en un periodo determinado se debió a falta de actividad o a una desactivación deliberada o accidental del perfilador.
* **Rendición de cuentas administrativa:** Garantiza que los usuarios con altos privilegios (`admin` / `root`) respondan por cualquier alteración realizada sobre los controles de seguridad de la base de datos.