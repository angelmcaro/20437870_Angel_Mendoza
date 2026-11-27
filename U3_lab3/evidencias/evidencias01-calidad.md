## Registro de hallazgos

| # | Hallazgo | Registros | Regla de calidad | ¿Quién decide la corrección? | Acción propuesta |
| :--- | :--- | :--- | :--- | :--- | :--- |
| C1 | Posible cliente duplicado | 1, 7 | Unicidad del correo | Área de Ventas / Atención a Clientes (dueño del dato) | Validar con el cliente si ambos registros pertenecen a la misma persona para consolidarlos sin perder el historial. |
| C2 | RFC incompleto | 7 | Formato del RFC | Área de Ventas / Facturación (con el cliente) | Solicitar el RFC completo (13 caracteres para persona física o 12 para moral) y actualizarlo por el canal oficial. |
| C3 | Correo con formato no válido | 8 | Formato de correo electrónico | Área de Ventas / Soporte (con el cliente) | Contactar al cliente para obtener un correo válido que sustituya `sin-correo` o registrar su ausencia según política. |
| C4 | Edad fuera de rango (`-3`) y RFC ausente (`NULL`) | 8 | Rango válido de edad (18–120) y completitud de RFC | Área de Ventas / Calidad de Datos (con el cliente) | Corregir la edad negativa capturada por error y recabar el RFC faltante del cliente. |

---

## Preguntas

### 1. ¿Por qué el DBA no debe corregir por su cuenta el RFC del registro 7?
Porque el DBA administra la infraestructura y la integridad técnica de la base de datos, pero no es el dueño funcional ni fiscal de la información. Completar o inventar un carácter faltante sin confirmación del cliente o del área responsable puede invalidar el RFC ante el SAT y provocar errores en facturación.

### 2. ¿Qué restricción (`CHECK`, `UNIQUE`) habría evitado cada hallazgo? ¿Quién debería aprobar agregarla?
* **C1 (Duplicado de correo):** Una restricción o índice `UNIQUE` sobre `lower(correo)` para impedir correos repetidos sin importar mayúsculas o minúsculas.
* **C2 (RFC incompleto):** Una restricción `CHECK` con expresión regular (`rfc ~ '^[A-ZÑ&]{3,4}[0-9]{6}[A-Z0-9]{3}$'`).
* **C3 (Correo inválido):** Una restricción `CHECK` con expresión regular para validar la estructura `usuario@dominio.ext`.
* **C4 (Edad fuera de rango):** Una restricción `CHECK` (`edad BETWEEN 18 AND 120`).
* **Aprobación:** Debe aprobarla el **dueño del dato / líder del área operativa** (Ventas o Atención a Clientes) junto con **Calidad de Datos**, ya que aplicar reglas estrictas en la base puede bloquear capturas reales si el flujo operativo aún admite registros parciales.

### 3. Si el DBA corrige un dato, ¿qué mecanismo del LAB-01 (Parte B) dejará evidencia del cambio?
El disparador (`TRIGGER`) de auditoría configurado sobre la tabla `clientes` (que guarda automáticamente el registro con los valores anterior y nuevo en `auditoria.cambios_clientes`), complementado por la bitácora del servidor (`log_statement = mod`).