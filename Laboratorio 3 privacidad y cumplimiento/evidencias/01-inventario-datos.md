# Actividad 1 — Inventario y finalidad de los datos

| Campo | ¿Es dato personal? | Finalidad | ¿Es necesario? | Nivel de acceso | Retención | Justificación |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **id** | No | Identificador único del sistema (Llave primaria). | Sí | Administradores, Sistemas, BD | Permanente (mientras exista el registro) | Es un valor autogenerado para control interno relacional, no identifica a la persona por sí solo. |
| **nombre** | Sí | Identificar al cliente en comunicaciones, contratos y soporte. | Sí | Ventas, Soporte, Finanzas | Durante la relación comercial + periodo legal | Es un identificador directo fundamental para saber con quién se establece la relación. |
| **correo** | Sí | Comunicación principal, envío de notificaciones y facturación. | Sí | Ventas, Soporte, Marketing | Durante la relación comercial | Esencial para el contacto digital y validación de identidad del usuario. |
| **telefono** | Sí | Contacto rápido para soporte, logística o emergencias. | Sí | Soporte, Logística | Durante la relación comercial | Dato de contacto directo que requiere protección para evitar spam o acoso. |
| **rfc** | Sí (Sensible) | Cumplimiento de obligaciones fiscales y facturación. | Sí (si hay cobro) | Finanzas, Contabilidad (Restringido) | 5 a 10 años por obligación fiscal (según ley) | Es un requisito legal y fiscal ineludible, pero por su sensibilidad debe tener acceso estrictamente limitado. |
| **edad** | Sí | Análisis demográfico, validación de mayoría de edad. | Sí | Analítica (anonimizado), Marketing | Durante la relación comercial | Es útil para segmentación, aunque idealmente debería inferirse de la fecha de nacimiento para mayor precisión. |
| **ciudad** | Sí (Indirecto) | Logística, asignación de sucursales y análisis geográfico. | Sí | Logística, Ventas, Analítica | Durante la relación comercial | Dato geográfico necesario para la operación, pero que agrupado reduce el riesgo de identificación directa. |
| **codigo_postal** | Sí (Indirecto) | Logística de envíos y segmentación socioeconómica. | Sí | Logística, Analítica | Durante la relación comercial | Permite ubicar zonas de cobertura; combinado con otros datos puede facilitar la reidentificación. |
| **fecha_alta** | No | Auditoría, control de versiones y métricas de crecimiento. | Sí | Sistemas, Analítica, BD | Permanente (historial del sistema) | Es un metadato técnico administrativo generado por el sistema, no describe atributos del individuo. |


# Actividad 2 — Principio de minimización
## 1. ¿Todos los campos son necesarios para atención al cliente?
No. El área de soporte únicamente necesita los datos de contacto y de identificación básica para comunicarse con el cliente y atender su solicitud. Los datos fiscales, demográficos y geográficos detallados están fuera de su alcance operativo.

## 2. ¿Por qué soporte necesitaría conocer el RFC?
Soporte no necesita conocer el RFC bajo ninguna circunstancia general. El RFC es un dato fiscal sensible (PII) que solo debe ser accesible para los departamentos de contabilidad y facturación. Exponerlo a soporte aumenta innecesariamente el riesgo de filtración.

## 3. ¿Necesita conocer la edad?
No. La edad no aporta valor ni es un requisito para brindar asistencia técnica o resolver dudas de un cliente.

## 4. ¿Necesita conocer el código postal?
No. A menos que el ticket de soporte implique coordinar una visita técnica a domicilio o el envío físico de una pieza de reemplazo, el código postal es irrelevante para una interacción de soporte estándar.

## 5. ¿Qué principio de privacidad está relacionado con esta decisión?
El Principio de Minimización de Datos. Este principio establece que la recolección y el acceso a los datos personales deben ser adecuados, pertinentes y estar estrictamente limitados a lo necesario para cumplir con la finalidad específica para la cual son procesados (en este caso, brindar soporte).


# Actividad 3 — Separación por finalidad

**¿Por qué esta información puede ser más apropiada para analítica que entregar directamente la tabla completa de clientes?**

Entregar información agregada y segmentada es más apropiado porque aplica el principio de **Minimización de Datos** y **Privacidad por Diseño**. El departamento de analítica solo necesita descubrir patrones y tendencias (estadísticas); no tiene justificación operativa para conocer la identidad exacta (nombre), contacto (correo, teléfono) o datos sensibles (RFC) de una persona.

Al agrupar los datos (anonimización), se protege la confidencialidad de los clientes y se elimina el riesgo de exponer Información de Identificación Personal (PII) en caso de una filtración, manteniendo intacto el valor estadístico que requiere el área.

# Actividad 4 — Control de acceso relacionado con la finalidad
## 1. ¿Qué información puede consultar el rol?
El rol analista únicamente puede consultar la vista v_analitica_clientes, la cual expone exclusivamente los campos ciudad y rango_edad.

## 2. ¿Puede consultar directamente clientes?
No, el rol no tiene los permisos necesarios (SELECT) sobre la tabla original clientes, por lo que el motor de base de datos bloqueará cualquier intento de consulta directa.

## 3. ¿Puede obtener nombre, correo y RFC?
No, esos campos no están incluidos en la vista a la que tiene acceso y, al no poder consultar la tabla base, le es imposible acceder a la información de identificación personal o sensible.

## 4. ¿Qué principio de privacidad estás aplicando?
El principio de Limitación de la Finalidad (los datos solo se usan para el propósito analítico previsto) y de Minimización de Datos (solo se exponen los datos estrictamente necesarios).

## 5. ¿Qué principio de seguridad estás aplicando?
El Principio de Menor Privilegio (PoLP - Principle of Least Privilege), el cual dicta que un usuario o rol solo debe tener los permisos mínimos y exactos necesarios para realizar su trabajo, y nada más.