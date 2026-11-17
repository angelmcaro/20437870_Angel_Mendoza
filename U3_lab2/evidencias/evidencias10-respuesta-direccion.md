# Actividad 10 — Responder a Dirección

**1. ¿Quién cambió el RFC de María García en la Actividad 2? ¿Y en la Actividad 3?**

* **En la Actividad 2:** **No hay evidencia con esta edición.**
  * **Motivo técnico:** MongoDB Community Edition carece del módulo de auditoría nativa (`modules: []`). Al encontrarse el perfilador de base de datos desactivado (`was: 0`), el motor `mongod` no registra operaciones de manipulación de datos (`updateOne`) en la bitácora global (`getLog`), conservando únicamente eventos de red y autenticación (`ACCESS`) que demuestran la conexión de `app_ventas` desde `app-ventas-web`, pero sin vincularla con la modificación del documento de María García (`_id: 3`).
* **En la Actividad 3:** **Sí hay evidencia.** El cambio fue ejecutado por el usuario **`app_ventas@comercial`** desde la dirección IP `127.0.0.1`, según consta en el registro capturado por la colección `comercial.system.profile` tras activar el nivel 2 del perfilador.

**2. ¿Cuándo y desde qué aplicación?**

* **En la Actividad 2:** **No hay evidencia con esta edición** respecto al instante exacto en que se modificó el documento, debido a que el perfilador estaba apagado (`level: 0`) y la bitácora estándar no audita sentencias CRUD. Únicamente se tiene registro de que la aplicación **`app-ventas-web`** estableció una sesión autenticada a las `2026-10-25T22:52:34.661+00:00`.
* **En la Actividad 3:** La actualización del RFC (`"GAMA780912XYZ"`) ocurrió exactamente el **`2026-10-25T22:52:45.909Z`** desde la aplicación identificada como **`app-ventas-web`**, dato registrado explícitamente en los campos `appName` y `ts` de `system.profile`.

**3. ¿Qué valor tenía antes?**

* **No hay evidencia con esta edición** (ni para la Actividad 2 ni para la Actividad 3).
* **Motivo técnico:** MongoDB Community Edition no dispone de auditoría nativa ni de disparadores (*triggers*) internos a nivel de motor que capturen el estado previo de un documento antes de ser sobrescrito. Por su parte, la colección `system.profile` únicamente guarda la instrucción ejecutada (`command: { q: { _id: 3 }, u: { '$set': { rfc: 'GAMA780912XYZ' } } }`), registrando el criterio de búsqueda y el nuevo valor asignado, pero nunca almacena una copia del estado anterior del documento.

**4. ¿Cambió alguien los privilegios de `app_ventas`?**

* **Sobre la existencia del cambio:** **Sí hay evidencia indirecta** mediante el control compensatorio implementado en `auditoria.instantaneas_privilegios`. Al comparar las dos instantáneas tomadas el `2026-10-25`, se comprueba que entre las `22:53:12.105Z` y las `22:53:12.220Z` se le asignó al usuario `app_ventas` el rol adicional `dbAdmin` sobre la base `comercial` (el cual fue posteriormente revocado).
* **Sobre quién realizó el cambio y en qué momento exacto:** **No hay evidencia con esta edición.**
* **Motivo técnico:** En MongoDB Community Edition, ni la bitácora del servidor (`getLog`) ni el perfilador (`system.profile`, incluso configurado en nivel 2) registran las operaciones administrativas de control de acceso y gestión de roles (`grantRolesToUser` o `revokeRolesFromUser`), funcionalidad que está reservada exclusivamente para la auditoría nativa de MongoDB Enterprise / Atlas.