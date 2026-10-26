# Actividad 11 — Diseñar una matriz de gobierno de datos

| Dato | Finalidad | Responsable | Usuarios autorizados | Protección |
| :--- | :--- | :--- | :--- | :--- |
| **nombre** | Identificación del titular para soporte y contratos. | Dirección | Atención al cliente, Facturación, DBA | Control de acceso basado en roles (RBAC) |
| **correo** | Envío de notificaciones, facturas y contacto principal. | Atención al cliente | Atención al cliente, Facturación, DBA | Control de acceso (RBAC) |
| **telefono** | Contacto directo y resolución de incidencias urgentes. | Atención al cliente | Atención al cliente, DBA | Control de acceso (RBAC) |
| **rfc** | Cumplimiento fiscal y emisión de facturas. | Facturación | Facturación, DBA | Cifrado en reposo, acceso restringido |
| **edad** | Análisis de tendencias y segmentación de mercado. | Analítica | Analítica, Dirección, DBA | Anonimización (rangos de edad) |
| **ciudad** | Logística y métricas de alcance geográfico. | Analítica | Analítica, Dirección, DBA | Control de acceso (RBAC) |
| **codigo_postal**| Zonificación para distribución y análisis socioeconómico. | Analítica | Analítica, Facturación, DBA | Control de acceso (RBAC) |