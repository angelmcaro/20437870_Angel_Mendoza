# Actividad 4 — Reducir el volumen con un filtro

**1. ¿Qué perdiste de evidencia al aplicar el filtro? ¿Qué ganaste?**

* **Lo que se perdió:**
  * **Trazabilidad de lecturas (`query`):** Al restringir el filtro únicamente a operaciones de escritura (`insert`, `update`, `remove`), desaparece por completo el registro de consultas (`find`, agregaciones, conteos). Ya no es posible detectar accesos de solo lectura no autorizados ni auditar quién visualizó datos sensibles (como RFC o teléfonos).
  * **Comandos administrativos y de estructura:** Operaciones como `command` (creación o borrado de índices, colecciones o cambios de configuración) quedan fuera del filtro.
  * **Diagnóstico automático de consultas lentas:** Como advierte la respuesta del servidor (`note`), al definir una expresión `filter`, MongoDB ignora los parámetros `slowms` y `sampleRate`, por lo que las lecturas lentas que superen los 100 ms tampoco quedarán registradas.

* **Lo que se ganó:**
  * **Reducción drástica de ruido y volumen:** En entornos de producción, las lecturas suelen representar la gran mayoría del tráfico. Filtrarlas evita inundar `system.profile` y la bitácora del servidor con operaciones rutinarias de consulta.
  * **Mayor retención de eventos críticos:** Dado que `system.profile` es una colección de tamaño fijo (*capped collection*), evitar que se llene con consultas `find` impide que los registros importantes de modificación y borrado de datos se sobrescriban prematuramente.
  * **Menor impacto en el rendimiento:** Al escribir muchos menos documentos en `system.profile`, disminuye la sobrecarga de entrada/salida (I/O) sobre el servidor.

**2. ¿Qué filtro usarías si solo interesaran operaciones sobre la colección `clientes`?**

En el perfilador de MongoDB, el campo que identifica la base de datos y la colección afectada es `ns` (*namespace*), con el formato `"base_de_datos.coleccion"`. Para capturar únicamente las operaciones dirigidas a la colección `clientes` dentro de `comercial`, se debe utilizar el filtro `{ ns: "comercial.clientes" }`:

```javascript
db.setProfilingLevel(1, {
  filter: { ns: "comercial.clientes" }
})