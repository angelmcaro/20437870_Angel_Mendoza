
* Acceso: Implementación de Control de Acceso Basado en Roles (RBAC). El área de operación tiene permisos de lectura/escritura limitados a tablas transaccionales; analítica solo tiene SELECT sobre vistas específicas; auditoría tiene acceso de solo lectura a los logs.   
 * Minimización: Creación de vistas (Views) para el área de analítica que transforman datos exactos en métricas agrupadas, garantizando que los usuarios solo vean la información estrictamente necesaria para su labor.   Protección de 

* información sensible: Aplicación de cifrado en reposo para columnas críticas (como el RFC) y uso de protocolos seguros (TLS) para proteger la información en tránsito entre la base de datos y los clientes.   
* Retención: Configuración de rutinas automatizadas (jobs) que archivan o depuran lógicamente los registros una vez que ha expirado su ciclo de vida legal o comercial.   
* Trazabilidad: Uso de triggers en las tablas operativas que insertan automáticamente un registro en el esquema de Auditoría indicando qué usuario modificó un dato, cuándo lo hizo y cuál fue el cambio.   
* Eliminación: Procedimientos de borrado seguro que no solo aplican un DELETE en la tabla principal, sino que gestionan la propagación del borrado hacia sistemas secundarios y respetan las políticas de retención de respaldos.   
* Atención de solicitudes: Desarrollo de consultas predefinidas (procedimientos almacenados) que permiten extraer el perfil completo de un titular (Acceso), actualizar sus datos manteniendo la trazabilidad (Rectificación), o aplicar banderas lógicas como bloqueado_para_marketing = TRUE (Oposición/Cancelación) sin romper la integridad referencial.   

```text
                        BASE DE DATOS PRINCIPAL
                                   |
         +-------------------------+-------------------------+
         |                         |                         |
     Operación                Analítica                Auditoría
         |                         |                         |
  Tablas transaccionales    Vistas materializadas     Bitácoras (Logs)
  (clientes, soporte)       (v_analitica_clientes)    (trazabilidad)
         |                         |                         |
  Datos estrictamente       Datos anonimizados y      Registro de eventos
  necesarios para el        agrupados (ej. rangos     (INSERT, UPDATE,
  servicio diario.          de edad, ciudades).       DELETE, accesos).

