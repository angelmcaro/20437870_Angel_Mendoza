POL-06 — Política de Gestión de Cambios en Producción

Objetivo:        Reducir el riesgo de caídas del servicio, corrupción de esquema, pérdida de calidad de datos o desactivación accidental de controles de seguridad por modificaciones improvisadas en producción.

Alcance:         Aplica a todo cambio de estructura (DDL), reglas de validación (CHECK, UNIQUE), parámetros del motor, roles, disparadores o correcciones masivas de datos en el ambiente de producción (ambiente operativo que soporta la actividad real del negocio y contiene datos reales de clientes, diferenciado de desarrollo y pruebas según la Unidad I) en PostgreSQL y MongoDB.

Regla:           Antes del cambio, el solicitante debe registrar la petición en el sistema de control con justificación, análisis de impacto y plan de reversión, obteniendo aprobación del Propietario del dato y validación técnica del DBA tras probarlo en el ambiente de pruebas. Durante el cambio, el DBA ejecuta la modificación únicamente dentro de la ventana de mantenimiento aprobada manteniendo activa la bitácora DDL y de auditoría. Después del cambio, el DBA verifica la integridad de los objetos, actualiza los comentarios y el catálogo de datos, y cierra la solicitud con evidencia de ejecución.

Responsable:     Aprueba impacto funcional: Propietario del dato / Valida seguridad y ejecuta: DBA (con visto bueno del Oficial de Seguridad si afecta auditoría o permisos).

Excepciones:     Cambios de emergencia para contener una vulnerabilidad crítica activa o restablecer un servicio caído en producción pueden ejecutarse sin esperar la ventana ordinaria, previa autorización verbal del Líder de Infraestructura y el Oficial de Seguridad, debiendo registrarse formalmente en gobierno.solicitudes_cambio dentro de las 24 horas posteriores.

Evidencia:       Registro de solicitudes en gobierno.solicitudes_cambio (LAB-03, Actividad 7), registros DDL y COMMENT en bitácora de PostgreSQL con log_statement = ddl/all (LAB-01 y LAB-03, Actividad 3), líneas AUDIT de clase DDL/ROLE en pgaudit (LAB-02) y catálogo actualizado en evidencias/04-catalogo.md (LAB-03, Actividad 4).

Revisión:        Anual, o tras cualquier incidente derivado de un cambio fallido en producción.