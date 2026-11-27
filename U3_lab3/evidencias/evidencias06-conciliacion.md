# Actividad 7 — Registro de cambios y conciliación

## Tabla de conciliación entre bitácora y registro de solicitudes

| Momento (bitácora) | Usuario | Sentencia | Folio que lo autoriza | ¿Autorizado? | Hallazgo |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 2026-10-25 22:54:26.533 | postgres | ALTER TABLE clientes ADD COLUMN canal_alta VARCHAR(20); | CAM-2026-014 | Sí | — |
| 2026-10-25 22:50:53.549 | postgres | ALTER TABLE clientes DISABLE TRIGGER trg_auditoria_clientes | Ninguno | No | Hallazgo crítico: desactivación temporal del mecanismo de auditoría de datos sin folio registrado |
| 2026-10-25 22:50:53.460 | app_ventas | ALTER TABLE clientes DISABLE TRIGGER trg_auditoria_clientes | Ninguno | No | Intento no autorizado de desactivar el disparador de auditoría por parte de un rol de aplicación (rechazado por falta de permisos) |
| 2026-10-25 22:50:09.367 | postgres | GRANT UPDATE ON clientes TO app_ventas | Ninguno (preparación LAB-01) | No formalizado en tabla | Cambio de privilegios ejecutado antes de implantar el registro gobierno.solicitudes_cambio |
| 2026-10-25 22:50:09.341 | postgres | REVOKE UPDATE ON clientes FROM soporte_ana | Ninguno (preparación LAB-01) | No formalizado en tabla | Ajuste inicial de privilegios sin folio de control de cambios |
| 2026-10-25 22:50:09.372 | postgres | ALTER TABLE clientes ADD COLUMN segmento VARCHAR(20) | Ninguno (preparación LAB-01) | No formalizado en tabla | Modificación estructural previa a la existencia del registro de cambios |
| 2026-10-25 22:50:09.375 | postgres | CREATE ROLE rol_temporal LOGIN PASSWORD '[REDACTED]' | Ninguno (preparación LAB-01) | No formalizado en tabla | Creación de rol sin folio y exposición de contraseña en texto claro en la bitácora (debe redactarse antes de compartir) |

Nota: La creación de la vista dba.bitacora no figura en la bitácora porque se ejecutó cuando log_statement aún valía none (hueco de evidencia declarado). Asimismo, la contraseña visible en la línea 37 fue censurada en este reporte antes de su distribución.

## Preguntas

1. ¿Qué cambios de la bitácora no tienen folio? Clasifícalos: ¿son de preparación del laboratorio o representan hallazgos?

Ninguno de los cambios previos a CAM-2026-014 cuenta con folio porque la tabla gobierno.solicitudes_cambio aún no existía. Se clasifican en dos grupos:

- Preparación del laboratorio (líneas 34, 35, 36 y 37): incluyen el ajuste inicial de privilegios (REVOKE y GRANT sobre clientes), la adición de la columna segmento y la creación de rol_temporal. Aunque corresponden a la configuración inicial del entorno, en un ambiente real representarían cambios sin autorización documentada y además la línea 37 expone una contraseña en texto claro.
- Hallazgos de seguridad (líneas 163, 169 y 171): el intento de desactivar el disparador de auditoría por app_ventas (línea 163) y la desactivación/reactivación efectiva del disparador trg_auditoria_clientes por postgres (líneas 169 y 171) sin folio constituyen hallazgos graves de evasión de controles de auditoría.

2. La desactivación del disparador del LAB-01 (Actividad 14), ¿qué tan grave es como hallazgo? ¿Por qué? ¿Qué distingue la línea 163 de la 169?

Es un hallazgo de gravedad crítica, porque apagar trg_auditoria_clientes crea un punto ciego deliberado en el que cualquier modificación o borrado sobre datos sensibles de clientes deja de registrarse en auditoria.cambios_clientes, anulando la trazabilidad forense. La diferencia entre ambas líneas es que en la línea 163 la sentencia fue ejecutada por el usuario de aplicación app_ventas y falló por falta de privilegios de propietario sobre la tabla, mientras que en la línea 169 fue ejecutada por el superusuario postgres y sí logró desactivar efectivamente el disparador.

3. ¿Qué limitación tiene esta conciliación si log_statement estuvo en none durante algún periodo?

Cualquier sentencia DDL, cambio de privilegios o manipulación de disparadores ejecutada mientras log_statement valía none queda completamente ausente de la bitácora (como ocurrió con la creación de la vista dba.bitacora). En consecuencia, la conciliación es incompleta y no puede garantizar que todos los objetos o permisos actuales del servidor tengan respaldo documental ni detectar cambios ocultos ocurridos durante ese lapso.

4. ¿Quién debería realizar la conciliación: el DBA que hizo los cambios u otra persona?

Debe realizarla una persona independiente al DBA que ejecuta los cambios, como el Oficial de Seguridad de la Información, Auditoría Interna o un responsable de Gobierno de Datos. Por el principio de separación de funciones, si el mismo DBA concilia sus propias acciones, existe conflicto de interés y riesgo de que omita o justifique cambios no autorizados o desactivaciones de auditoría realizadas por él mismo.