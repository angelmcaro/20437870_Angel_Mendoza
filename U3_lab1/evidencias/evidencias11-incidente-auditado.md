# Actividad 12 — El incidente auditado

**1. Compara tu hipótesis de la Actividad 11 con este resultado.**
La hipótesis de la Actividad 11 se cumple totalmente. Predijimos que si la función no fuera `SECURITY DEFINER` (sino `SECURITY INVOKER`), el comando `UPDATE` de la aplicación fallaría debido a que el rol `app_ventas` carece de permisos directos sobre el esquema y la tabla de auditoría. Gracias a que la función utiliza `SECURITY DEFINER`, esta se ejecuta temporalmente con los privilegios del superusuario o creador de la misma, permitiendo registrar el cambio en la tabla `auditoria.cambios_clientes` de forma transparente y sin otorgarle privilegios administrativos peligrosos a la aplicación.

**2. Escribe la sentencia UPDATE que restauraría el valor anterior.**
Basándonos en la consulta de comparación campo por campo (donde se observa que el campo afectado fue el `rfc` del cliente con ID `3` y que su valor previo era `'GAMA780912XYZ'`), la sentencia SQL para revertir el cambio es:

```sql
UPDATE clientes 
SET rfc = 'GAMA780912XYZ' 
WHERE id = 3;