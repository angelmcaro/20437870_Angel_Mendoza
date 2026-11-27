# Actividad 3 — Diccionario de datos operativo dentro del motor

## Diccionario extendido de gobierno y control

| Columna | Clasificación (Unidad II) | Finalidad | Control aplicado | ¿Cambios auditados? | Regla de calidad |
| :--- | :--- | :--- | :--- | :--- | :--- |
| id | Dato interno / técnico | Identificación única interna en el sistema | Llave primaria (PK) y secuencia automática | Sí, LAB-01 Parte B (disparador) | Unicidad y no nulidad |
| nombre | Dato personal (identificador directo) | Identificación del titular y atención comercial | Acceso restringido por rol (mínimo privilegio) | Sí, LAB-01 Parte B (disparador) | No nulidad y formato de texto válido |
| correo | Dato personal | Notificaciones y comunicación con el cliente | Control de acceso por rol | Sí, LAB-01 Parte B (disparador) | Unicidad (sin duplicados) y formato de correo válido |
| telefono | Dato personal | Contacto operativo y seguimiento | Vista enmascarada para soporte (U2) y auditoría de objeto (pgaudit) | Sí, LAB-01 Parte B y pgaudit (LAB-02) | Formato numérico válido (10 dígitos) y completitud |
| rfc | Dato personal | Facturación y cumplimiento fiscal | Vista enmascarada para soporte (U2) y auditoría de objeto (pgaudit) | Sí, LAB-01 Parte B y pgaudit (LAB-02) | Formato RFC (12 o 13 caracteres válidos) |
| edad | Dato personal | Analítica demográfica agregada | Vistas agregadas sin exposición individual | Sí, LAB-01 Parte B (disparador) | Rango válido (entre 18 y 120 años) |
| ciudad | Dato geográfico / demográfico | Logística y análisis regional de ventas | Acceso estándar de lectura para roles operativos | Sí, LAB-01 Parte B (disparador) | Catálogo o nombre estandarizado |
| codigo_postal | Dato personal (ubicación) | Facturación fiscal y cálculo de envíos | Control de acceso por rol | Sí, LAB-01 Parte B (disparador) | Formato numérico de 5 dígitos |
| fecha_alta | Dato interno / operativo | Trazabilidad de antigüedad del cliente | Generación automática por defecto (DEFAULT) y solo lectura operativa | Sí, LAB-01 Parte B (disparador) | No nulidad y fecha válida no futura |
| segmento | Dato interno de negocio | Clasificación comercial y reportes | Acceso por rol comercial y analítico | Sí, LAB-01 Parte B (disparador) | Valores permitidos por catálogo comercial |

## Preguntas

1. ¿Qué ventaja tiene guardar el significado en COMMENT en lugar de solo en un documento aparte?

Al almacenarse directamente en el catálogo del sistema (pg_description), la documentación viaja junto con la base de datos y nunca se desincroniza respecto a la estructura real de tablas y columnas. Cualquier DBA, analista o herramienta puede consultarla al instante desde psql o information_schema sin depender de archivos externos desactualizados o dispersos.

2. ¿Quedaron registrados los COMMENT en la bitácora? ¿Con qué nivel de log_statement?

Sí, quedan registrados en la bitácora cuando log_statement está configurado en ddl o all, ya que COMMENT ON es una sentencia de definición de datos (DDL). Con el nivel mod (usado en prácticas anteriores donde solo se registran cambios DML como INSERT, UPDATE o DELETE), los comandos COMMENT no se escriben en la bitácora.

3. ¿Qué información del diccionario debe mantenerse fuera del motor? ¿Por qué?

Deben mantenerse fuera del motor las políticas internas de seguridad, la ubicación exacta de los respaldos, los procedimientos de respuesta ante incidentes, las credenciales o mecanismos detallados de cifrado/enmascaramiento y los criterios de investigación de auditoría. Si un atacante logra acceso de lectura a los catálogos del motor, exponer esa información le facilitaría evadir los controles o comprometer el resto de la infraestructura.