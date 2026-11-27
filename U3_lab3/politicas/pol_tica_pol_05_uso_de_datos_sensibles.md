POL-05 — Política de Uso y Protección de Datos Sensibles

Objetivo:        Reducir el riesgo de divulgación no autorizada, consulta injustificada o uso indebido de datos personales identificadores (RFC, correo electrónico, teléfono, nombre y domicilio) tanto en tablas operativas como en bitácoras.

Alcance:         Aplica a las columnas clasificadas como dato personal en comercial.public.clientes (PostgreSQL) y comercial.clientes (MongoDB), así como a las vistas enmascaradas, tablas de auditoría y bitácoras donde se reflejen dichos valores en todos los ambientes.

Regla:           El acceso directo a columnas con datos personales está restringido exclusivamente a los roles operativos indispensables, obligando a roles de soporte o análisis a consumir vistas enmascaradas. Toda lectura o modificación sobre campos críticos como rfc y telefono queda registrada mediante auditoría de objeto, y los registros de auditoría se conservan al menos 12 meses conforme a POL-03 para permitir investigaciones ante posibles incidentes de exposición. Queda prohibido copiar datos personales reales de producción hacia desarrollo sin enmascaramiento previo.

Responsable:     Decide justificación y acceso: Propietario del dato y Oficial de Seguridad / Implementa controles y monitoreo: DBA.

Excepciones:     El acceso temporal a datos sin enmascarar para diagnóstico de errores críticos en soporte requiere autorización expresa del Propietario del dato y del Oficial de Seguridad con vigencia máxima de 24 horas y monitoreo reforzado.

Evidencia:       Vista enmascarada de soporte (Unidad II), registros AUDIT de lectura y escritura sobre rfc y telefono generados por pgaudit con el rol auditor_datos (LAB-02, Actividad 5), disparador en auditoria.cambios_clientes (LAB-01, Parte B), vista restringida dba.bitacora (LAB-01) y diccionario de clasificación en evidencias/03-diccionario.md (LAB-03, Actividad 3).

Revisión:        Semestral, o cada vez que se agreguen nuevas columnas con datos personales al catálogo de datos.