
## ¿Qué problemas identificas?
Se están recolectando datos excesivos y altamente sensibles sin un propósito actual definido. Almacenar datos "por si acaso" aumenta exponencialmente el riesgo y el impacto de daño al usuario en caso de una filtración (data breach). Además, hay redundancia técnica (por ejemplo, guardar edad y fecha_nacimiento al mismo tiempo).

## ¿Qué principio de privacidad se está ignorando?
Se ignora por completo el principio de Minimización de Datos (recopilar única y exclusivamente lo necesario) y el de Limitación de la Finalidad (recabar información para un fin específico, legítimo y explícito).

## ¿Qué preguntas realizarías antes de aprobar el diseño?
* ¿Para qué proceso de negocio específico necesitamos cada uno de estos campos hoy?
* ¿Existe una base legal o requerimiento fiscal que nos obligue a recabar esta información?
* ¿Qué impacto tendría en la privacidad del usuario si estos datos caen en manos equivocadas?
* ¿Quién tendrá acceso a esta tabla y cómo la protegeremos?

## ¿Qué datos eliminarías?
Eliminaría edad (ya que se desactualiza y es redundante si se tiene la fecha de nacimiento). También eliminaría de forma absoluta ocupacion, salario y estado_civil, ya que son datos altamente privados, innecesarios para un registro básico y que requieren consentimientos muy específicos.

## ¿Qué datos requerirían una justificación adicional?
* rfc: Solo debería solicitarse si el cliente requiere explícitamente una factura.
* direccion, ciudad, codigo_postal: Solo deberían solicitarse si el servicio requiere enviar productos físicos al domicilio del cliente.
* fecha_nacimiento: Solo si es estrictamente necesario validar la mayoría de edad por ley.

## ¿Cómo aplicarías privacidad por defecto?
Diseñaría la base de datos y la aplicación para que el registro inicial pida únicamente la información vital para crear la cuenta (por ejemplo, id, nombre y correo). Cualquier otro dato (como la dirección o el RFC) se mantendría oculto y solo se le solicitaría al usuario de manera opcional (Opt-in) en el momento exacto en que vaya a utilizar un servicio que lo requiera.

# Actividad 13 — Diferenciar controles técnicos y administrativos

| Medida | Técnico | Administrativo |
| :--- | :---: | :---: |
| Crear roles de PostgreSQL | X | |
| Política de retención | | X |
| Cifrado de datos | X | |
| Procedimiento para solicitudes ARCO | | X |
| Vista con información limitada | X | |
| Clasificación de información | | X |
| Registro de auditoría | X | X |
| Política de control de acceso | X | X |

## Justificaciones 

Tanto el registro de auditoría como la política de control de acceso requieren una combinación de controles administrativos y técnicos. Por un lado, el aspecto administrativo define las directrices del negocio y el cumplimiento normativo; es decir, la gerencia o el área legal dictaminan qué eventos críticos deben monitorearse, por cuánto tiempo conservarse, y establecen las reglas de quién debe tener acceso a qué información basándose en el principio del menor privilegio. Por otro lado, el aspecto técnico es la ejecución real de estas reglas en la infraestructura tecnológica, lo cual involucra configurar logs o triggers en PostgreSQL para capturar inmutablemente la actividad, así como crear los roles (CREATE ROLE) y asignar los permisos exactos (GRANT/REVOKE) para garantizar que las políticas escritas en papel se apliquen y respeten a nivel de software.