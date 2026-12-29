# SadServers: Manhattan

### Arquitectura de PostgreSQL en Linux

En Debian/Ubuntu, PostgreSQL separa su configuración de los datos físicos en disco:

* Configuración principal: vive en `/etc/postgresql/14/main/postgresql.conf` (donde `14` es la versión y `main` el clúster). Ahí se define el puerto (`5432`) y el `data_directory`.
* Datos físicos (`PGDATA`): carpeta definida en `data_directory` (en este caso `/opt/pgdata`) donde se guardan tablas, índices, archivos de transacciones (`pg_wal`) y archivos de control como `postmaster.pid`.
* Usuario de sistema: el motor corre bajo el usuario `postgres`, nunca como `root`. Para ejecutar comandos locales se usa `sudo -u postgres psql`.
* Conexión local: `psql` se conecta por defecto a través de un Unix domain socket en `/var/run/postgresql/.s.PGSQL.5432`. Si el servidor no arranca, ese archivo no se crea y el cliente devuelve `No such file or directory`.
* Backups: PostgreSQL nunca genera archivos `.bk` dentro de su `data_directory`. Los respaldos reales se hacen con `pg_dump` o `pg_basebackup` hacia otra partición o servidor.

## Systemd, unidades plantilla y logs

* `postgresql.service`: es una unidad coordinadora (`oneshot`) que termina al instante y queda en `active (exited)` sin mantener procesos en RAM. Sirve para controlar todos los clústeres a la vez.
* `postgresql@14-main.service`: es la unidad plantilla (`@`) instanciada que realmente ejecuta el motor de base de datos.
* `journalctl` vs `/var/log/`: `journalctl` registra el ciclo de vida del servicio y lo que sale por `stdout`/`stderr`. Los errores internos de PostgreSQL se escriben directamente en `/var/log/postgresql/postgresql-14-main.log` (y `logrotate` los va renombrando a `.log.1`, `.log.2.gz`, etc.).

## Espacio en disco

En la salida de `df -h`, la columna `Avail` indica el espacio disponible para usuarios no-root (como `postgres`). Un sistema de archivos como ext4 reserva un porcentaje para `root`, por lo que un servicio puede fallar con `No space left on device` incluso si `df` muestra unos pocos kilobytes libres.

## Comandos de diagnóstico

Revisar uso de particiones y tamaño de archivos:
```bash
df -h
sudo du -sh /opt/pgdata/* | sort -h
```

Ver el estado de la unidad general y de la instancia real:
```bash
systemctl list-units --all '*postgres*'
journalctl -u postgresql@14-main.service
```

Revisar los logs propios de PostgreSQL y la ruta de datos:
```bash
sudo tail -n 30 /var/log/postgresql/postgresql-14-main.log
sudo grep "^data_directory" /etc/postgresql/14/main/postgresql.conf
```

Levantar la instancia y probar escritura:
```bash
sudo systemctl start postgresql@14-main.service
sudo -u postgres psql -c "insert into persons(name) values ('jane smith');" -d dt
```

## Resumen del fallo en Manhattan

* Síntoma: `psql` fallaba al conectarse indicando que no existía el socket `/var/run/postgresql/.s.PGSQL.5432`.
* Causa: la partición `/opt/pgdata` estaba al 100% por archivos `.bk` ajenos a PostgreSQL. Al intentar arrancar, el motor no podía crear `postmaster.pid` (`No space left on device`), abortaba el inicio y nunca generaba el socket.
* Solución: eliminar los archivos `.bk` (`sudo rm /opt/pgdata/*.bk`), iniciar `postgresql@14-main.service` y verificar el `INSERT 0 1`.