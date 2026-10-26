## 1. ¿El hecho de que la organización ya tenga los datos significa automáticamente que puede utilizarlos para cualquier finalidad?
No. Por el principio de Limitación de la Finalidad, los datos personales solo pueden ser tratados para el propósito original informado al usuario al momento de recabarlos. Usarlos para una finalidad distinta (como marketing) requiere una nueva evaluación legal y, generalmente, un nuevo consentimiento explícito del usuario.

## 2. ¿Qué preguntas debería realizar la organización antes de implementar este tratamiento?
* ¿Tenemos el consentimiento expreso de los clientes para enviarles publicidad?
* ¿Nuestra política de privacidad actual contempla este uso o debemos actualizarla y notificarles?
* ¿Cuál es el mínimo de datos estrictamente necesarios para estas promociones?
* ¿Existe un mecanismo fácil para que el cliente pueda revocar este consentimiento (opt-out)?

## 3. ¿Qué datos serían realmente necesarios?
Solo se necesitaría un medio de contacto (como el correo), la ciudad, un rango_edad (en lugar de la edad exacta o fecha de nacimiento) y el historial de comportamiento de compra. Datos como el nombre completo, RFC, teléfono (si es por correo) o código postal no son estrictamente necesarios para esta finalidad.

## 4. ¿Necesitaría el área de marketing acceso directo a clientes?
No. Al igual que con el equipo de analítica, marketing no debe tener acceso directo a la tabla maestra clientes.

## 5. ¿Qué controles técnicos podrían limitar la información entregada?
* Vistas dedicadas: Crear una vista específica (ej. v_marketing_clientes) que solo exponga el correo y los datos de segmentación.
* Control de Acceso Basado en Roles (RBAC): Asignar un rol de solo lectura (SELECT) restringido únicamente a esa vista.
* Enmascaramiento de datos (Data Masking): Ocultar partes de la información si fuera necesario.
* Anonimización/Pseudonimización: Utilizar identificadores alternativos en lugar de exponer los datos reales hasta el momento exacto del envío.