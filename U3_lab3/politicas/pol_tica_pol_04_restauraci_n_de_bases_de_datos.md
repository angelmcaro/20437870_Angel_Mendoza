POL-04 — Política de Restauración de Bases de Datos

Objetivo:        Reducir el riesgo de sobrescribir datos válidos de producción, provocar pérdida de trazabilidad o exponer datos personales en ambientes no productivos durante una recuperación ante fallas.

Alcance:         Aplica a cualquier operación de recuperación total, parcial o puntual sobre PostgreSQL y MongoDB en los ambientes de producción, pruebas y desarrollo.

Regla:           Ninguna restauración en producción puede ejecutarse sin una solicitud de incidente o cambio aprobada conjuntamente por el Propietario del dato y el Líder de Infraestructura. Toda restauración debe probarse primero en un ambiente aislado de pruebas para validar la consistencia de los datos y los registros de auditoría antes de aplicarse en producción. El procedimiento técnico se definirá en la Unidad V.

Responsable:     Autoriza: Propietario del dato y Líder de Infraestructura (con visto bueno de Seguridad si implica datos sensibles) / Ejecuta: DBA.

Excepciones:     Ante una caída total catastrófica de producción con impacto operativo inmediato, el Líder de Infraestructura puede autorizar el inicio urgente de la restauración previa notificación al Propietario del dato, documentando la aprobación formal dentro de las siguientes 12 horas.

Evidencia:       Registro de solicitudes de cambio en gobierno.solicitudes_cambio (LAB-03, Actividad 7) y registros de auditoría en auditoria.cambios_clientes (LAB-01); hoy no existe evidencia de ejecuciones ni actas de restauración en el laboratorio (se definirá en la Unidad V).

Revisión:        Anual, o después de cada simulacro de recuperación o incidente mayor en producción.