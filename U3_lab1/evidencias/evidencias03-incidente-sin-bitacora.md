# Actividad 3 — El incidente sin bitácora

**1. ¿Puedes demostrar quién modificó el RFC?**
No, es imposible demostrarlo con la configuración actual. Dado que la consulta a la bitácora arrojó cero resultados `(0 rows)` al buscar evidencias del evento, no existe ningún rastro físico del `UPDATE` ni del inicio de sesión de la cuenta `app_ventas`. 

**2. ¿Puedes demostrar que el cambio no lo hizo `soporte_ana`?**
Desde el punto de vista de la auditoría (la bitácora), no hay forma de demostrar absolutamente nada porque hay un vacío total de información. Sin embargo, analizando el control de acceso a nivel de motor (privilegios otorgados en la actividad de preparación), sabemos que `soporte_ana` solo tiene permisos de lectura (`SELECT`), por lo que la base de datos le habría denegado el `UPDATE`. Aún así, la bitácora no es capaz de respaldar este hecho.

**3. Los privilegios de la Unidad II, ¿impidieron el cambio? ¿Debían impedirlo?**
No lo impidieron, ya que la sesión de red ejecutó el comando exitosamente obteniendo un `UPDATE 1`. Y la realidad es que no debían impedirlo: el rol de una aplicación de ventas tiene la necesidad legítima y el permiso de modificar la información comercial. El error no radica en los privilegios, sino en la nula capacidad de trazar qué hizo la aplicación.

**4. ¿Qué tendría que haber estado configurado antes del incidente?**
Para poder responder al incidente, el servidor debió tener configurado de antemano el registro de conexiones entrantes, el registro de sentencias de modificación (DML) y un prefijo de log que capturara el usuario y la IP. Como establece el principio de esta actividad: la auditoría no se puede encender de forma retroactiva; lo que no se registró cuando sucedió, es información perdida para siempre.