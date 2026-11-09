# Actividad 6 — Cambios de privilegios y de estructura

**1. ¿Qué tipo de evento es cada una de las tres primeras sentencias (privilegio o estructura)?**
- `REVOKE UPDATE ON clientes FROM soporte_ana;` es un evento de **privilegio**.
- `GRANT UPDATE ON clientes TO app_ventas;` es un evento de **privilegio**.
- `ALTER TABLE clientes ADD COLUMN segmento VARCHAR(20);` es un evento de **estructura**.

**2. ¿Por qué `GRANT` y `REVOKE` quedan registrados con `log_statement = 'ddl'`?**
Aunque estrictamente los comandos para el control de acceso (`GRANT` y `REVOKE`) pertenecen a la categoría DCL (Data Control Language), PostgreSQL los clasifica y procesa bajo el mismo paraguas que las operaciones DDL (Data Definition Language) para propósitos de auditoría y *logging*. Esto ocurre porque ambas categorías de comandos alteran el catálogo del sistema y definen el esquema general y la seguridad de la base de datos, en contraposición a los comandos DML que simplemente manipulan los datos de las tablas.

**3. Si la bitácora contiene contraseñas, ¿quién debería poder leerla? Relaciónalo con la gestión de secretos de la Unidad II.**
Si la bitácora tiene el potencial de almacenar secretos en texto claro (como ocurre al ejecutar un `CREATE ROLE ... PASSWORD '...'`), su acceso debe estar restringido exclusivamente a los administradores de base de datos autorizados (DBAs de alto nivel) o al equipo de ciberseguridad/auditoría. Nadie más debe tener permisos de lectura.
Relacionándolo con la gestión de secretos: la presencia de contraseñas legibles en los logs demuestra exactamente por qué en entornos de producción los desarrolladores o DBAs **nunca** deben escribir credenciales directamente en las sentencias SQL. En lugar de ello, deben utilizar metacomandos interactivos (como `\password` que solo envía el hash SCRAM), bóvedas de secretos (como HashiCorp Vault), o archivos `.pgpass`, garantizando que el secreto original no viaje ni quede almacenado en texto plano en la bitácora del servidor.