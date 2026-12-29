# SadServers: Helsingør (Docker Compose, Redes Bridge y Replicación en PostgreSQL)

## Dockerfile vs. Docker Compose

* `Dockerfile`: receta para construir **una** imagen (`docker build`), definiendo sistema base, dependencias y comando de inicio.
* `docker-compose.yml`: plano declarativo para levantar y conectar **múltiples** contenedores juntos (`docker compose up`), especificando imágenes, variables de entorno, volúmenes, límites de recursos y redes compartidas. No requiere un `Dockerfile` si utiliza imágenes oficiales (como `postgres:16`).

## Redes Bridge y DNS interno

Una red `bridge` funciona como un switch virtual dentro del host: asigna IPs privadas a cada contenedor conectado y hace NAT hacia afuera sin exponer puertos al host salvo que se publiquen explícitamente (`ports:`).

* Cuando Docker Compose crea una red dedicada (como `pg-net` con `driver: bridge`), habilita un **DNS interno** (`127.0.0.11`).
* Gracias a esto, los contenedores se comunican usando el **nombre del servicio** (por ejemplo, `-h postgres-db-master`) sin depender de IPs fijas.

## Replicación en PostgreSQL (Master / Replica)

La replicación mantiene una o más copias sincronizadas para alta disponibilidad y distribución de lecturas (`SELECT`):

* **Master (Primary):** recibe las escrituras y registra cada cambio en el **WAL** (*Write-Ahead Log*).
* **Replica (Standby):** copia el estado inicial (mediante `pg_basebackup`), entra en modo standby (`standby.signal`) y aplica continuamente el flujo de cambios del master. Con `hot_standby = on` permite consultas de solo lectura mientras replica.

**Regla crítica de configuración:** los archivos `postgres.conf` del master y la réplica no tienen que ser idénticos, pero ciertos parámetros de límites estructurales en la réplica deben ser **iguales o mayores** que en el master (`max_connections`, `max_worker_processes`, `max_wal_senders`, `max_locks_per_transaction`, `max_prepared_transactions`). Si alguno es menor, la réplica aborta el arranque con `FATAL` (exit code `1`) y entra en bucle `Restarting` si tiene `restart: always`.

## Volúmenes y `--force-recreate`

Cuando un archivo del host se monta dentro del contenedor mediante `volumes:` (como `./postgres/replica/postgres.conf:/etc/postgresql/16/main/postgresql.conf`), editarlo en el host no hace que `docker compose up -d` detecte cambios en el `docker-compose.yml`. Para aplicar la nueva configuración a un servicio puntual sin tocar los demás se usa `--force-recreate` indicando el nombre del servicio (o `docker compose restart <servicio>`).

## Comandos de diagnóstico y gestión

Ver estado y logs de los servicios del stack:
```bash
docker compose ps -a
docker compose logs --tail=20 postgres-db-replica
```

Comparar diferencias entre la configuración del master y la réplica:
```bash
diff -u ./postgres/master/postgres.conf ./postgres/replica/postgres.conf
```

Recrear únicamente el contenedor de la réplica sin reiniciar el master:
```bash
docker compose up -d --force-recreate postgres-db-replica
```

## Resumen del fallo en Helsingør

* Síntoma: el contenedor `postgres-db-master` funcionaba correctamente, pero `postgres-db-replica` quedaba en bucle `Restarting (1)` abortando el arranque con `FATAL: recovery aborted because of insufficient parameter settings`.
* Causa: el archivo montado `./postgres/replica/postgres.conf` tenía cuatro parámetros de recursos configurados por debajo de los valores del master: `max_connections` (`80` vs `100`), `max_worker_processes` (`4` vs `8`), `max_wal_senders` (`5` vs `10`) y `max_locks_per_transaction` (`32` vs `64` por defecto).
* Solución: comparar ambos archivos con `diff -u`, igualar los cuatro parámetros en `./postgres/replica/postgres.conf` a los valores del master, recrear el contenedor de la réplica con `docker compose up -d --force-recreate postgres-db-replica` y validar con `docker compose ps` y `/home/admin/agent/check.sh`.