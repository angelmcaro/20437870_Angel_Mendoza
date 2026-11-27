POL-02 — Política de Respaldo de Datos

Objetivo:        Reducir el riesgo de pérdida irreversible de información operativa, metadatos y registros de auditoría ante fallas de hardware, errores humanos o incidentes de seguridad.

Alcance:         Aplica a las bases de datos de producción y pruebas en PostgreSQL (comercial, esquemas public, auditoria y gobierno) y MongoDB (comercial), así como al diccionario de datos y archivos de configuración.

Regla:           Se debe realizar un respaldo completo diario fuera del horario pico de operación y respaldos incrementales cada 6 horas sobre las bases de datos de producción, almacenando las copias en un repositorio externo cifrado. El DBA debe ejecutar mensualmente una prueba de integridad y verificación de lectura sobre una muestra de los respaldos generados. El procedimiento técnico se definirá en la Unidad V.

Responsable:     Decide criterios y frecuencia: Propietario del dato junto con Líder de Infraestructura / Ejecuta y verifica: DBA.

Excepciones:     Puede posponerse una ventana de respaldo únicamente durante mantenimientos mayores programados en producción, previa autorización escrita del Líder de Infraestructura y el Propietario del dato, ejecutando el respaldo inmediatamente al concluir el mantenimiento.

Evidencia:       Catálogo de activos en evidencias/04-catalogo.md (LAB-03, Actividad 4) y exportación del diccionario en evidencias/diccionario-clientes.csv (LAB-03, Actividad 3); hoy no existe evidencia automatizada de ejecución ni verificación de respaldos en el laboratorio (se implementará en la Unidad V).

Revisión:        Anual, o tras cualquier cambio significativo en el volumen de datos o arquitectura de almacenamiento.