## Catálogo integrado de activos de datos (PostgreSQL y MongoDB)

| ID | Conjunto de datos | Motor | Ubicación | Propietario | Custodio | Clasificación | Contiene datos personales | Finalidad | Conservación | Diccionario | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| CAT-01 | Clientes | PostgreSQL 16 | u3-postgres / comercial / public.clientes | Gerencia Comercial | DBA | Confidencial | Sí | Operación comercial, facturación, logística y seguimiento de clientes | Vigencia de la relación comercial más el plazo legal fiscal (5 años) | diccionario-clientes.csv | 
| CAT-02 | Auditoría de clientes | PostgreSQL 16 | u3-postgres / comercial / auditoria.cambios_clientes | Oficial de Seguridad de la Información / Auditoría Interna | DBA | Confidencial / Restringida | Sí | Trazabilidad y evidencia forense de modificaciones sobre datos de clientes | Mínimo 1 a 5 años según política de auditoría y cumplimiento normativo | Esquema de auditoría interna (LAB-01) | 
| CAT-03 | Registro de cambios | PostgreSQL 16 | u3-postgres / comercial / gobierno.solicitudes_cambio | Comité de Gobierno de Datos / Líder de Arquitectura | DBA | Interna / Restringida | No (solo metadatos de control y solicitantes) | Control formal, aprobación y seguimiento de cambios estructurales o de reglas de calidad | Permanente durante el ciclo de vida del sistema | Esquema de gobierno (Actividad 7) | 
| CAT-04 | Clientes (tienda) | MongoDB 7 | u3-mongo / comercial / clientes | Gerencia Comercial | DBA | Confidencial | Sí | Operación y catálogo operativo de clientes en plataforma de tienda | Vigencia de la relación comercial más plazo legal aplicable | Esquema documental de tienda (U2) | 
| CAT-05 | Perfilado | MongoDB 7 | u3-mongo / comercial / system.profile | Líder de Infraestructura / Rendimiento de Bases de Datos | DBA | Confidencial / Uso interno técnico | Sí | Diagnóstico de rendimiento y análisis de consultas lentas en MongoDB | Rotación continua (colección capped; retención operativa de 7 a 30 días) | Metadatos nativos de perfilado MongoDB | 

## Preguntas

1. ¿Por qué CAT-02 y CAT-05 contienen datos personales aunque su propósito sea la auditoría?

Porque la tabla de auditoría (CAT-02) almacena los valores anteriores y nuevos de cada columna modificada (incluyendo nombre, correo, teléfono o RFC), mientras que el perfilador de MongoDB (CAT-05) guarda el texto completo de las consultas ejecutadas junto con sus filtros y documentos, exponiendo datos personales dentro de las operaciones registradas.

2. ¿Qué pasa si CAT-01 y CAT-04 tienen propietarios distintos y el RFC de un cliente difiere entre ambos motores?

Se genera ambigüedad sobre cuál es la fuente de verdad (dato maestro) y nadie tiene autoridad única para resolver la discrepancia. Cada área defenderá su propio registro, provocando inconsistencias en facturación, reportes duplicados o erróneos y conflictos operativos entre ambos sistemas.

3. ¿Qué información del catálogo cambia con más frecuencia y quién debe actualizarla?

Los metadatos operativos y técnicos —como el número estimado de filas, el tamaño en disco, el estado del diccionario tras nuevas columnas o los plazos de conservación ajustados— cambian con mayor frecuencia. El DBA (como custodio técnico) debe actualizar los datos de inventario estructural y volumen, mientras que el propietario del dato o el responsable de gobierno de datos debe actualizar los cambios de finalidad, clasificación o reglas de negocio.