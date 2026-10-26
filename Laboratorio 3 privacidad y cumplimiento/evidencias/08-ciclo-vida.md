# Actividad 8 — Derecho de cancelación y ciclo de vida

**Mapa de propagación de datos:**
clientes
   │
   ├── respaldos
   ├── réplicas
   ├── reportes
   ├── exportaciones
   └── sistemas externos

**¿Por qué eliminar un registro de una tabla no necesariamente significa que toda la información relacionada con esa persona haya desaparecido de la organización?**

Ejecutar una instrucción `DELETE` únicamente borra el dato de la tabla viva principal (transaccional). En el ciclo de vida de los sistemas modernos, la información se propaga y persiste en múltiples capas de la infraestructura:

* Respaldos (Backups)
* Entornos secundarios
* Exportaciones y archivos
* Sistemas externos (Integraciones)
* Bitácoras (Logs)

Por lo tanto, garantizar el "Derecho a la Cancelación" (Derecho al Olvido) no es solo lanzar un comando SQL, sino ejecutar un procedimiento técnico, orquestado y documentado en todas las ramas de este mapa de vida del dato.

# Actividad 9 — Derecho de oposición
## ¿Es necesario eliminar inmediatamente todos sus datos de la base?
No. El derecho de oposición significa que el titular se niega al tratamiento de sus datos para *ciertos fines específicos* (generalmente secundarios, como publicidad o perfilamiento), pero esto no cancela automáticamente la relación jurídica o comercial principal.

## Qué información podría necesitar mantenerse:
Se deben conservar todos los datos estrictamente necesarios para cumplir con el servicio principal contratado y con las obligaciones legales. Por ejemplo: datos de facturación (RFC, nombre), datos de contacto para soporte técnico o cobranza, y el historial de transacciones requerido por normativas fiscales.

## Qué información podría dejar de utilizarse para determinada finalidad:
Se debe dejar de utilizar cualquier dato personal en los procesos relacionados con la finalidad rechazada. Por ejemplo, si se opone al marketing, su correo electrónico, número de teléfono, edad y código postal ya no deben ser extraídos ni procesados por los sistemas de campañas publicitarias o analítica de ventas.

## Qué mecanismos técnicos podrían separar finalidades:
*   Banderas lógicas (Flags/Booleans): Agregar columnas en la base de datos como acepta_marketing = FALSE o acepta_analitica = FALSE.
*   Vistas filtradas (Views): Modificar las vistas que consultan los departamentos secundarios para excluir automáticamente a los usuarios que se han opuesto (ej. SELECT * FROM clientes WHERE acepta_marketing = TRUE).
*   Segregación de datos: Mover o replicar solo los datos permitidos a los esquemas de los departamentos correspondientes, bloqueando el acceso a la tabla principal mediante Control de Acceso Basado en Roles (RBAC).

## Por qué la decisión final no debe ser tomada únicamente por el DBA
El DBA es el ejecutor técnico, pero no es el experto legal. Las solicitudes de derechos ARCO tienen implicaciones jurídicas y normativas (como la LFPDPPP en México o el GDPR). El departamento legal o el Oficial de Privacidad (DPO) debe ser quien evalúe la viabilidad de la solicitud, determine qué leyes obligan a retener ciertos datos y, finalmente, gire la instrucción formal al DBA para que aplique los controles técnicos correspondientes.