# Actividad 10 — Diseñar y crear el registro de auditoría

### Diseño de la tabla de auditoría

| Campo propuesto | Tipo | ¿Qué pregunta responde? | ¿Puede ser nulo? ¿Por qué? |
| :--- | :--- | :--- | :--- |
| `id_evento` | `BIGSERIAL` | ¿Cuál es el identificador único y el orden estricto de inserción de este evento? | No. Es la llave primaria (Primary Key) que garantiza la unicidad e integridad de cada registro de auditoría. |
| `momento` | `TIMESTAMPTZ` | ¿Cuándo ocurrió exactamente la modificación? | No. Toda auditoría requiere una marca de tiempo absoluta para reconstruir cronologías fidedignas. |
| `usuario_sesion` | `TEXT` | ¿Con qué cuenta se inició originalmente la sesión en la base de datos? | No. Es el actor principal que estableció la conexión; siempre debe existir alguien responsable de la sesión. |
| `usuario_efectivo` | `TEXT` | ¿Bajo qué rol o privilegios específicos se estaba ejecutando la operación en ese instante? | No. Siempre hay un rol activo en ejecución (aunque coincida con el de sesión). |
| `aplicacion` | `TEXT` | ¿Desde qué programa o módulo se originó la consulta (ej. `app-ventas-web`)? | Sí. Si el cliente no configuró el parámetro `application_name` en su cadena de conexión, el motor no puede adivinarlo. |
| `ip_cliente` | `INET` | ¿Desde qué dirección de red se conectó el usuario? | Sí. Puede ser nulo si la conexión se realizó de manera local a través de un socket de dominio Unix, donde no interviene el protocolo TCP/IP. |
| `operacion` | `TEXT` | ¿Qué acción se ejecutó sobre el registro (`INSERT`, `UPDATE` o `DELETE`)? | No. Es obligatorio saber el tipo de modificación para interpretar los valores del histórico. |
| `id_cliente` | `BIGINT` | ¿A qué registro específico de la tabla `clientes` afectó la operación? | No. Sin este ID es imposible relacionar el evento de auditoría con la fila concreta que fue alterada en la tabla origen. |
| `valores_antes` | `JSONB` | ¿Cuál era el estado exacto de los datos antes de la modificación? | Sí. Es nulo cuando se trata de una operación `INSERT`, ya que no existían datos previos. |
| `valores_despues` | `JSONB` | ¿Cómo quedaron los datos inmediatamente después de la modificación? | Sí. Es nulo cuando se trata de una operación `DELETE`, ya que el registro dejó de existir. |

---

### Preguntas

**1. ¿Por qué `momento` usa `TIMESTAMPTZ` y no `TIMESTAMP`?**
Porque `TIMESTAMPTZ` (Timestamp with Time Zone) almacena el momento exacto anclado al Tiempo Universal Coordinado (UTC). Esto previene que los registros de auditoría se corrompan o desfasen si el servidor cambia de zona horaria, si ocurren cambios por horario de verano, o si la base de datos se migra a un servidor en otra región geográfica. Garantiza una línea de tiempo inmutable.

**2. ¿Por qué se guarda el registro completo en `JSONB` y no solo la columna que cambió?**
Se guarda el registro completo en formato documental `JSONB` para lograr un "desacoplamiento estructural". Si la tabla principal (`clientes`) sufre alteraciones futuras (como cuando se añadió la columna `segmento`), la tabla de auditoría no se rompe ni requiere ser alterada; el `JSONB` simplemente absorbe la nueva estructura en los nuevos registros, mientras mantiene intacto el histórico antiguo. Además, guardar toda la fila permite hacer reconstrucciones (rollbacks) completas e inmediatas sin tener que recalcular el estado a partir de incrementos parciales.

**3. La tabla de auditoría también contendrá RFC. ¿Qué implica eso para su clasificación y su control de acceso?**
El RFC (Registro Federal de Contribuyentes) está clasificado legalmente como un Dato Personal. Al replicar este dato dentro del campo `JSONB`, la tabla de auditoría "hereda" la misma clasificación de sensibilidad que la tabla original. Esto implica que el control de acceso al esquema `auditoria` debe ser igual o incluso más estricto que el de la tabla `clientes`. Por ello, es imperativo mantener el `REVOKE ALL ON SCHEMA auditoria FROM PUBLIC;` y permitir el acceso únicamente a auditores legales o DBAs, negándoselo a los usuarios operativos o de soporte.