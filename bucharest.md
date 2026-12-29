# SadServers: Bucharest

## Funcionamiento de pg_hba.conf

El archivo `pg_hba.conf` (Host-Based Authentication) controla quién puede conectarse a PostgreSQL, desde dónde y con qué método. Cada regla tiene cinco columnas: `TYPE DATABASE USER ADDRESS METHOD`.

* `local` vs `host`: `local` aplica solo a conexiones por Unix domain socket (sin `-h`). `host` aplica a conexiones TCP/IP (como `-h 127.0.0.1` o `-h localhost`) y requiere una dirección en formato CIDR (`127.0.0.1/32` para IPv4 o `::1/128` para IPv6).
* Métodos comunes: `peer` compara el usuario de Linux con el de Postgres (solo `local`); `md5` y `scram-sha-256` exigen contraseña; `trust` permite entrar sin clave; `reject` bloquea la conexión de inmediato.
* Regla First-Match: PostgreSQL evalúa el archivo de arriba hacia abajo y aplica la primera regla que coincida. Si una regla general con `reject` (ej. `0.0.0.0/0`) está arriba de una regla específica, el cliente es rechazado sin llegar a leer las líneas de abajo.
* Recarga: los cambios en `pg_hba.conf` no se aplican solos; hay que recargar el servicio con `systemctl reload` o `SELECT pg_reload_conf();`.

## Verificación de la configuración real en memoria

En Debian/Ubuntu el archivo suele estar en `/etc/postgresql/<versión>/main/pg_hba.conf`, pero el parámetro `hba_file` puede redirigirlo a otra ruta (como el directorio de datos `/var/lib/postgresql/...`). Si los cambios en `/etc` no surten efecto, siempre hay que consultarle directamente al motor qué archivo y qué reglas tiene cargadas.

## Comandos de diagnóstico

Ver qué archivo `pg_hba.conf` está leyendo realmente PostgreSQL:
```bash
sudo -u postgres psql -c "SHOW hba_file;"
```

Listar las reglas activas en memoria con su número de línea y posibles errores de sintaxis:
```bash
sudo -u postgres psql -c "SELECT line_number, type, database, user_name, address, auth_method, error FROM pg_hba_file_rules;"
```

Ver reglas activas en un archivo sin comentarios ni líneas vacías:
```bash
sudo grep -vE '^\s*#|^\s*$' /var/lib/postgresql/17/main/pg_hba.conf
```

Recargar configuración y probar conexión TCP:
```bash
sudo systemctl reload postgresql@17-main.service
PGPASSWORD=app1user psql -h 127.0.0.1 -d app1 -U app1user -c '\q'
```

## Resumen del fallo en Bucharest

* Síntoma: la conexión TCP con `app1user` a la base `app1` en `127.0.0.1` fallaba con `FATAL: pg_hba.conf rejects connection`.
* Causa: doble problema. Por un lado, las reglas `reject` para `0.0.0.0/0` y `::/0` estaban ubicadas antes que las reglas de `app1user` (bloqueando por First-Match). Por otro, PostgreSQL tenía configurado `hba_file` apuntando a `/var/lib/postgresql/17/main/pg_hba.conf` en lugar del archivo estándar en `/etc/postgresql/17/main/pg_hba.conf`.
* Solución: ubicar el archivo real con `SHOW hba_file;`, mover las reglas de `app1user` arriba de los `reject` en `/var/lib/postgresql/17/main/pg_hba.conf`, recargar `postgresql@17-main.service` y verificar la conexión.