# Actividad 5 — Accesos exitosos y fallidos

**1. La bitácora registra el usuario `app_ventas` en el intento fallido. ¿Eso prueba que la aplicación de ventas intentó entrar? ¿Qué prueba realmente?**
No, no prueba que haya sido la aplicación legítima de ventas. Lo único que prueba es que un cliente, conectado desde la dirección IP `127.0.0.1`, intentó iniciar sesión enviando la cadena de texto "app_ventas" en el campo de usuario, pero fracasó en la autenticación. Cualquier persona o script malicioso puede escribir ese nombre de usuario al intentar conectarse; la identidad no se confirma hasta que se valida la contraseña correcta.

**2. ¿Qué información adicional registra PostgreSQL cuando el rol no existe? ¿Por qué aparece en la bitácora y no en el mensaje que recibe el cliente?**
Cuando el rol no existe (como se vio en el intento con `usuario_inexistente`), PostgreSQL registra una línea extra de tipo `DETAIL` en la bitácora indicando específicamente: `Role "usuario_inexistente" does not exist`. Esta información detallada se guarda de manera interna para que el administrador pueda diagnosticar problemas, pero el cliente (el usuario o atacante) recibe un mensaje genérico de error (`FATAL: password authentication failed`). Esta separación es una medida de seguridad fundamental: evita filtrar información sobre qué nombres de usuario son válidos en el sistema, dificultando la enumeración de cuentas.

**3. ¿Por qué `app=[unknown]` en el intento fallido, pero `app=app-ventas-web` en la desconexión?**
Durante un intento fallido de conexión, el motor rechaza el acceso en las primeras etapas del protocolo de intercambio (handshake) antes de procesar o confiar en los parámetros opcionales enviados por el cliente, como el `application_name`. Por eso lo marca como `[unknown]`. En cambio, cuando la conexión es exitosa, el servidor procesa y asimila los parámetros del URI de conexión, adoptando el nombre `app-ventas-web` para identificar la sesión a lo largo de su ciclo de vida y hasta su desconexión.

**4. ¿Qué patrón de varias líneas te haría sospechar de un ataque de fuerza bruta? Escribe la consulta que contaría los intentos fallidos por usuario.**
Un patrón sospechoso consistiría en la aparición repetida y en ráfaga (en un lapso de tiempo muy corto, como un mismo segundo) de eventos tipo `FATAL: password authentication failed`, originados desde una misma dirección IP cliente (`client=X.X.X.X`). Podrían estar dirigidos contra un solo usuario o iterando sobre múltiples cuentas.

Consulta SQL para contar los intentos fallidos agrupados por el nombre de usuario extraído de la bitácora:

```sql
SELECT 
    substring(linea from 'user-([^\s]+)') AS usuario,
    COUNT(*) AS intentos_fallidos
FROM dba.bitacora
WHERE linea LIKE '%FATAL:  password authentication failed%'
GROUP BY usuario
ORDER BY intentos_fallidos DESC;