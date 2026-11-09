# Actividad 17 — Reconstruir la cronología y responder a Dirección

### 1. Tabla cronológica de eventos

| # | Fecha y hora | Usuario | Cliente | Tipo de evento | Qué ocurrió |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | 2026-10-25 22:49:50.539 UTC | `user-` | `client-` | Configuración | Modificación inicial de parámetros de bitácora (`log_connections`, `log_line_prefix`, etc.). |
| 2 | 2026-10-25 22:50:00.334 UTC | `app_ventas` | `127.0.0.1` | Acceso | Intento de conexión fallido (contraseña incorrecta). |
| 3 | 2026-10-25 22:50:09.341 UTC | `postgres` | `[local]` | Privilegio | Ejecución de sentencia `REVOKE` y `GRANT` sobre la tabla de clientes. |
| 4 | 2026-10-25 22:50:09.372 UTC | `postgres` | `[local]` | Estructura | Modificación de esquema de la tabla mediante `ALTER TABLE clientes ADD COLUMN segmento`. |
| 5 | 2026-10-25 22:50:52.903 UTC | `app_ventas` | `127.0.0.1` | Datos | Modificación (UPDATE) del RFC del cliente en la tabla comercial. |
| 6 | 2026-10-25 22:50:19.459 UTC | `soporte_ana` | `127.0.0.1` | Error | Intento fallido de borrado (`DELETE`) bloqueado por falta de permisos. |
| 7 | 2026-10-25 22:50:29.486 UTC | `soporte_ana` | `127.0.0.1` | Datos | Ejecución de reporte de larga duración consultado mediante `pg_stat_activity`. |
| 8 | 2026-10-25 22:50:52.903 UTC | `postgres` (efectivo) | `127.0.0.1` | Auditoría | Disparo de la función de auditoría registrando el cambio previo y posterior en `JSONB`. |

---

### 2. Respuestas a Dirección basadas estrictamente en la evidencia

**1. ¿Quién cambió el RFC la primera vez (Actividad 3)? ¿Y en las Actividades 7, 12 y 14?**
*   **Actividad 3:** **No hay evidencia.** Debido a que el servidor tenía el registro de modificaciones (`log_statement`) desactivado en ese momento, el evento no dejó rastro en la bitácora.
*   **Actividad 7:** Fue ejecutado por el usuario de la aplicación `app_ventas` conectado desde la dirección IP `127.0.0.1`.
*   **Actividad 12:** Fue realizado por el usuario de sesión `app_ventas` (bajo la aplicación `app-ventas-web`), quedando registrado formalmente en la tabla de auditoría `auditoria.cambios_clientes`.
*   **Actividad 14:** Fue ejecutado por el administrador (`postgres`) al realizar la actualización masiva de la columna segmento.

**2. ¿Quién cambió el teléfono?**
La evidencia en la bitácora y los registros de auditoría **no muestra** ninguna modificación al campo de teléfono; los cambios documentados en las prácticas correspondieron exclusivamente al campo del RFC y a la estructura de la tabla. Por tanto, no hay evidencia de cambios en el teléfono.

**3. ¿Hubo intentos de acceso fallidos? ¿De qué usuarios y desde dónde?**
Sí. La bitácora registra intentos fallidos de autenticación originados desde la dirección IP `127.0.0.1` correspondientes a:
*   El usuario `app_ventas` con credenciales incorrectas.
*   El intento de acceso utilizando un usuario completamente inexistente (`usuario_inexistente`).

**4. ¿Qué valor tenía el RFC antes de cada cambio?**
*   **Antes del incidente de la Actividad 3:** **No hay evidencia**, ya que la falta de logs impedía conocer el estado histórico previo.
*   **Before the audited change (Activity 12):** El valor registrado y respaldado por la tabla de auditoría en la columna `valores_antes` era `'GAMA780912XYZ'`.