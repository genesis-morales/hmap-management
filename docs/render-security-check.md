# Verificación de seguridad en Render

Realiza esta revisión con acceso autorizado al servicio del backend y con una cuenta de solo lectura para consultar PostgreSQL. Anota los resultados y el SHA del despliegue. Guarda los datos sensibles en el canal aprobado del proyecto.

1. **Estado del servicio.** En el panel de Render, abre el Web Service del backend. Revisa el estado de la instancia, la hora del último despliegue exitoso y la ruta de salud en Settings. Consulta `/actuator/health` sin autenticación y registra el estado HTTP, la respuesta de salud y la hora. Si no responde, revisa los eventos de arranque y la conectividad de la base de datos desde el panel. [Comprobaciones de salud](https://render.com/docs/health-checks)
2. **Logs de arranque.** Abre Logs y el detalle del último despliegue. Localiza el arranque de Spring, la validación de Flyway y el inicio del servidor web. Revisa errores de conexión, migración o configuración JWT. Comparte solo una descripción redactada del error. [Logs de Render](https://render.com/docs/logging)
3. **Perfil de Spring.** Confirma que el arranque reporta únicamente `prod` como perfil activo. Contrasta el resultado con el Dockerfile y la configuración del servicio. Registra solo el nombre del perfil.
4. **Último commit.** En el despliegue activo, anota el SHA y la rama o el origen asociado. Compáralos con el commit aprobado de `hmap-api`. Un despliegue fallido posterior puede coexistir con una instancia que sigue ejecutando un commit anterior.
5. **Clave JWT.** En Environment, comprueba que `JWT_SECRET` está presente, ya sea directamente o mediante el grupo de entorno vinculado. Mantén el valor oculto. Pide al responsable del gestor de secretos confirmar que es una clave aleatoria exclusiva de producción de al menos 32 bytes, sin espacios al inicio o al final. Registra únicamente la presencia y el resultado de esa validación. [Variables y secretos en Render](https://render.com/docs/configure-environment-variables)
6. **Migraciones y cuentas sembradas.** Confirma el host y el esquema mediante el cliente de base de datos autorizado. Ejecuta la consulta de solo lectura y revisa con el responsable las identidades sembradas por `V4__reception_seed.sql` y `V5__seed_admin.sql`. Para comprobar si queda una credencial inicial, usa en una consulta de lectura los predicados de rol y huella de `V9__retire_default_staff_credentials.sql` y devuelve solo conteos. Las cuentas cuyo hash cambió requieren confirmación administrativa de que la credencial inicial ya no se usa. Registra por rol el estado de las cuentas sembradas, la cantidad de cuentas legítimas activas y las migraciones aplicadas. Omite correos, hashes y contraseñas del resultado.

   ```sql
   BEGIN READ ONLY;

   SELECT version, description, installed_on, success
   FROM flyway_schema_history
   WHERE version IN ('4', '5', '9')
   ORDER BY installed_rank;

   SELECT roles.name AS role, count(*) FILTER (WHERE users.active) AS active_accounts
   FROM roles
   LEFT JOIN users ON users.role_id = roles.id
   WHERE roles.name IN ('ADMINISTRADOR', 'RECEPCIONISTA')
   GROUP BY roles.name
   ORDER BY roles.name;

   ROLLBACK;
   ```

## Antes de autorizar un despliegue futuro

- Confirma un administrador legítimo activo e independiente de la cuenta sembrada y un procedimiento aprobado de recuperación. V9 deshabilita las cuentas de personal con los hashes exactos de instalación, invalida esos hashes y deja intactas las cuentas que ya los cambiaron. Si se reutilizó una contraseña inicial con un hash nuevo, hace falta una revisión administrativa.
- Verifica el estado de la base y de Flyway antes de aplicar una nueva migración. Mantén intactas V4 y V5. Gestiona cualquier rotación del JWT como un cambio autorizado que cerrará las sesiones existentes. [Migraciones versionadas de Flyway](https://documentation.red-gate.com/fd/versioned-migrations-273973333.html)
- Repite la consulta de salud y verifica los logs, el SHA desplegado, el perfil y los conteos con el despliegue futuro. La capacidad de iniciar sesión con las credenciales iniciales queda fuera de esta revisión productiva.
