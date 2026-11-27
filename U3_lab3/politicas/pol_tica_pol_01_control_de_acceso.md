POL-01 — Política de Control de Acceso

Objetivo:        Reducir el riesgo de accesos no autorizados, escalamiento indebido de privilegios y exposición de datos por permisos excesivos o cuentas huérfanas.

Alcance:         Aplica a todos los usuarios, roles de aplicación, personal técnico y cuentas administrativas en los ambientes de desarrollo, pruebas y producción sobre PostgreSQL (base comercial) y MongoDB (base comercial).

Regla:           Todo otorgamiento, modificación o revocación de privilegios debe ser solicitado formalmente por el líder de área o usuario interesado y aprobado previamente por el propietario del dato. El acceso se concede únicamente mediante roles funcionales bajo el principio de mínimo privilegio. El DBA y el Oficial de Seguridad revisan trimestralmente los privilegios activos y los concilian contra la matriz de responsables aprobada.

Responsable:     Decide y aprueba: Propietario del dato (Gerencia Comercial para datos de clientes; Oficial de Seguridad para auditoría) / Ejecuta y verifica: DBA.

Excepciones:     En caso de incidente crítico que interrumpa la operación, el DBA puede otorgar un acceso temporal de emergencia con autorización verbal o por correo del Oficial de Seguridad o Gerencia Comercial, debiendo regularizarse por escrito y revocarse en un plazo máximo de 24 horas.

Evidencia:       Líneas AUDIT de clase ROLE (GRANT/REVOKE) en bitácora de PostgreSQL con pgaudit (LAB-02, Actividad 5), registro de instantáneas de privilegios en MongoDB en auditoria.instantaneas_privilegios (LAB-02), matriz de gobierno en evidencias/02-responsables.md y acta de revisión trimestral (hoy no existe un sistema automatizado de tickets de aprobación).

Revisión:        Semestral, o cada vez que se incorpore un nuevo motor de base de datos o cambie la estructura organizacional.