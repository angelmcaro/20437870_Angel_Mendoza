# Actividad 5 — Accesos en la bitácora de mongod

**1. ¿Qué campo distingue un acceso fallido de uno exitoso?**
Existen varios campos dentro del objeto JSON de la bitácora que permiten diferenciarlos de forma inequívoca:
* **`msg` (mensaje del evento):** Es el indicador principal en texto legible; muestra `"Failed to authenticate"` cuando el acceso es rechazado y `"Successfully authenticated"` cuando la autenticación tiene éxito.
* **`attr.result` (código de resultado):** Vale `0` cuando la autenticación es exitosa, mientras que toma un código de error distinto de cero cuando falla (por ejemplo, `18` para falla de credenciales o `11` cuando el usuario no existe).
* **`id` (identificador estructurado del evento):** MongoDB asigna el identificador `5286306` a los eventos de autenticación exitosa y `5286307` a los intentos fallidos.
* **`attr.error`:** Este atributo solo aparece en los registros de intentos fallidos para detallar la causa interna del rechazo.

**2. ¿Qué diferencia hay entre el error de contraseña incorrecta y el de usuario inexistente? ¿Por qué el cliente recibe el mismo mensaje en ambos casos?**
* **Diferencia interna en la bitácora:**
  * **Contraseña incorrecta:** Registra el código `result: 18` con el detalle `AuthenticationFailed: SCRAM authentication failed, storedKey mismatch`. Esto confirma que el usuario `app_ventas` sí existe en la base `comercial`, pero la contraseña enviada no coincide con la clave criptográfica almacenada (`storedKey`).
  * **Usuario inexistente:** Registra el código `result: 11` con el detalle `UserNotFound: Could not find user "usuario_inexistente" for db "comercial"`, indicando que no existe ningún registro con ese nombre en dicha base de datos.
* **Por qué el cliente recibe el mismo mensaje (`MongoServerError: Authentication failed.`):** Se trata de un control de seguridad diseñado para evitar la **enumeración de usuarios**. Si el servidor informara al cliente externo que un usuario no existe, un atacante podría probar miles de nombres para descubrir qué cuentas son válidas en el sistema antes de intentar adivinar sus contraseñas. Devolver una respuesta genérica al cliente oculta esa información al exterior mientras el servidor conserva el detalle completo en la bitácora interna para el análisis del administrador.

**3. ¿Por qué el nombre de la aplicación del intento fallido es `mongosh 2.10.0` y no `app-ventas-web`?**
Porque en los comandos ejecutados para simular los intentos fallidos se omitió el parámetro `?appName=app-ventas-web` al final de la cadena de conexión (`URI`). Cuando no se especifica un nombre personalizado mediante `appName`, el cliente de conexión envía automáticamente por defecto el nombre y la versión del programa cliente utilizado durante el saludo inicial (`client metadata`), que en este caso corresponde a `mongosh 2.10.0`.