# Actividad 3 — Activar el perfilador y registrar operaciones

## 9.1 Interpretar los documentos

| # | op | Usuario | Cliente | Aplicación | Momento | Qué hizo | Documentos afectados |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `query` | `app_ventas@comercial` | `127.0.0.1` | `app-ventas-web` | `2026-10-25T22:52:45.906Z` | Consultó `nombre` y `ciudad` filtrando por `ciudad: "Culiacán"` | `docsExamined: 5`, `nreturned: 3` |
| 2 | `update` | `app_ventas@comercial` | `127.0.0.1` | `app-ventas-web` | `2026-10-25T22:52:45.909Z` | Actualizó el campo `rfc` a `"GAMA780912XYZ"` del cliente con `_id: 3` | `docsExamined: 1`, `nModified: 1` |
| 3 | `remove` | `app_ventas@comercial` | `127.0.0.1` | `app-ventas-web` | `2026-10-25T22:52:45.915Z` | Eliminó el documento del cliente con `_id: 2` | `docsExamined: 1`, `ndeleted: 1` |

---

## Preguntas

**1. ¿Puedes saber cuál era el RFC antes del cambio con la información de `system.profile`?**
No. La colección `system.profile` únicamente registra el comando o instrucción ejecutada (`command: { q: { _id: 3 }, u: { '$set': { rfc: 'GAMA780912XYZ' } } }`), es decir, guarda el nuevo valor asignado y el criterio de búsqueda, pero no captura ni almacena el estado anterior del documento antes de la actualización.

**2. ¿Puedes saber qué datos tenía el documento eliminado?**
No. Al ejecutar el borrado, el perfilador solo guarda la condición de filtrado utilizada para eliminar el registro (`command: { q: { _id: 2 }, limit: 1 }`) y el conteo de documentos afectados (`ndeleted: 1`), pero no respalda el contenido completo del documento previo a su eliminación.

**3. A diferencia de `log_statement = 'mod'` en PostgreSQL, el nivel 2 sí registró la consulta. ¿Qué ventaja y qué riesgo tiene eso?**
* **Ventaja:** Permite obtener visibilidad completa sobre las operaciones de lectura (`find`, agregaciones, conteos), lo cual es indispensable para auditar accesos indebidos o exfiltración de datos confidenciales que no alteran la información, además de facilitar el diagnóstico de consultas lentas o ineficientes.
* **Riesgo:** Genera un volumen masivo de registros en la colección limitada (*capped collection*) `system.profile` en entornos con alto tráfico, provocando que los eventos antiguos se sobrescriban rápidamente y se pierda evidencia histórica, además de degradar el rendimiento del servidor por la sobrecarga de escritura y exponer parámetros de búsqueda sensibles en texto plano.

**4. ¿Por qué el campo `user` incluye `@comercial`?**
Porque en MongoDB la identidad de un usuario está ligada a la base de datos de autenticación (*authentication database*) donde fue creado. El sufijo `@comercial` indica que el usuario `app_ventas` fue definido y autenticado específicamente contra la base de datos `comercial` (y no en la base administrativa global `admin`), diferenciándolo de otros posibles usuarios con el mismo nombre en distintas bases de datos del mismo servidor.