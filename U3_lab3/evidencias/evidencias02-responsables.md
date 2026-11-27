| Conjunto de datos | Propietario | Custodio | Usuarios autorizados | Quién aprueba accesos | Quién aprueba correcciones |
| :--- | :--- | :--- | :--- | :--- | :--- |
| comercial.public.clientes (PostgreSQL) | Gerencia de Ventas y Atención a Clientes | DBA | app_ventas (lectura y escritura), soporte_ana (lectura restringida), analista_reportes (lectura) | Gerencia de Ventas y Atención a Clientes | Gerencia de Ventas y Atención a Clientes junto con el cliente titular |
| auditoria.cambios_clientes (PostgreSQL) | Oficial de Seguridad de la Información / Auditoría Interna | DBA | Rol de auditoría / cumplimiento (solo lectura), disparador del sistema (inserción automática) | Oficial de Seguridad de la Información / Auditoría Interna | No admite correcciones manuales (registro inmutable; solo revisión conjunta de Seguridad y Auditoría) |
| Bitácora de PostgreSQL | Oficial de Seguridad de la Información / Cumplimiento | DBA | DBA autorizado y personal de Auditoría / Seguridad | Oficial de Seguridad de la Información / Líder de Infraestructura | No admite correcciones (evidencia inmutable de sistema) |
| comercial.clientes (MongoDB) | Gerencia de Ventas y Atención a Clientes | DBA | Aplicación comercial (lectura y escritura), soporte y análisis (lectura según rol) | Gerencia de Ventas y Atención a Clientes | Gerencia de Ventas y Atención a Clientes junto con el cliente titular |
| comercial.system.profile (MongoDB) | Líder de Infraestructura / Rendimiento de Bases de Datos | DBA | DBA y personal de monitoreo o auditoría técnica | Líder de Infraestructura / Oficial de Seguridad | No admite correcciones manuales (datos operativos de diagnóstico; solo depuración por política de retención) |

## Preguntas

1. ¿Por qué el propietario de auditoria.cambios_clientes no debería ser el mismo que opera clientes?

Por el principio de separación de funciones. Si quien administra u opera la tabla clientes también controla la tabla de auditoría, podría alterar o borrar los registros de sus propias acciones indebidas, eliminando la trazabilidad y restando validez a la evidencia ante una revisión o incidente.

2. ¿Quién debería poder leer las bitácoras y la vista dba.bitacora? Relaciónalo con lo observado en el LAB-01 (secretos en la bitácora).

Únicamente personal autorizado de auditoría, seguridad de la información y administradores con privilegios estrictamente justificados (principio de mínimo privilegio). Como se observó en el LAB-01, las bitácoras pueden capturar sentencias con datos sensibles o secretos en texto claro, por lo que abrir su lectura a usuarios operativos o de soporte expondría información confidencial sin necesidad.

3. ¿Qué ocurre con la responsabilidad sobre un dato cuando nadie la tiene asignada? Relaciónalo con el problema inicial de la unidad.

La responsabilidad se diluye: nadie define reglas de validación, nadie autoriza correcciones ni depura duplicados o formatos inválidos, y el DBA queda atrapado sin autoridad funcional para modificar información de negocio. Esto provoca exactamente el problema inicial de la unidad, donde los errores operativos (correos duplicados, RFC incompletos o edades inválidas) se acumulan sin que exista un responsable que decida su saneamiento.