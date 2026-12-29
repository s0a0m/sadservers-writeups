# SadServers: Bern (Redes Docker, DNS Interno, Alias y Diagnóstico de Logs)

## Redes en Docker: por defecto vs. definidas por el usuario

En Docker podés crear tantas redes virtuales como necesites (`docker network create <nombre>`) porque cada red es simplemente un **switch virtual (bridge)** independiente en el kernel de Linux del host (`docker0` para la red por defecto, `br-<id>` para las redes creadas por el usuario).

* **Red `bridge` por defecto:** conecta contenedores a la subred `172.17.0.0/16`, pero **no provee DNS interno**. Los contenedores solo pueden hablarse por IP, no por nombre.
* **Red `bridge` definida por el usuario (ej. `wp-net`):** habilita el **DNS interno de Docker (`127.0.0.11`)**. Permite que los contenedores se encuentren usando su nombre de contenedor o un **alias** (ej. `--alias mysql`).
* **Redes `host` y `none`:** vienen preinstaladas. `host` elimina el aislamiento de red (el contenedor usa la red del host directamente) y `none` deja al contenedor sin red (solo `localhost`).

## ¿Un contenedor puede estar en 2 redes al mismo tiempo?

**Sí.** Al correr `docker network connect wp-net wordpress`, no desconectaste al contenedor de `bridge`; le agregaste una **segunda interfaz de red virtual**.

* Funciona exactamente igual que un servidor físico con dos placas de red (`eth0` conectada a `bridge` en `172.17.0.x` y `eth1` conectada a `wp-net` en `172.18.0.x`).
* Desde el momento en que ambos contenedores comparten una red definida por el usuario (`wp-net`), Docker activa el DNS interno (`127.0.0.11`) para ese contenedor, resolviendo `mysql` a la IP de `mariadb` en `wp-net`.

## Por qué no aparecían logs de error de conexión

Es uno de los detalles más confusos al diagnosticar redes entre contenedores:

* **En MariaDB (`docker logs mariadb`):** no apareció ningún error porque **nunca le llegó ningún paquete**. Cuando WordPress intentó resolver el nombre `mysql`, la consulta DNS falló antes de abrir siquiera una conexión TCP. El único `Warning: Aborted connection` que apareció fue el de la prueba manual con `php fsockopen` contra la IP `172.17.0.2`.
* **En WordPress (`docker logs wordpress`):** solo se veía `GET / HTTP/1.1 500`. Por defecto, WordPress atrapa el fallo de conexión a la base de datos y devuelve una página HTML controlada (`Error establishing a database connection`) con código HTTP `500`, sin volcar el detalle técnico al `stderr` de Apache (a menos que esté activado `WP_DEBUG`).

## Permisos del socket y Unix Sockets

* `/var/run/docker.sock`: es el **Unix socket** (comunicación local entre procesos en memoria, sin TCP/IP) que usa la CLI `docker` para hablar con `dockerd`. Si el usuario actual no pertenece al grupo `docker`, devuelve `permission denied` y requiere `sudo`.
* `/run/mysqld/mysqld.sock`: es el Unix socket local de MariaDB. Solo sirve para clientes que corren dentro del mismo contenedor; un contenedor externo (como WordPress) debe conectarse por red TCP al puerto `3306`.

## Capas de red en el host (Kernel e iptables)

Al diagnosticar conectividad entre contenedores, siempre conviene descartar bloqueos del host:

* `net.ipv4.ip_forward = 1`: necesario para que el kernel enrute paquetes entre interfaces virtuales.
* `iptables` (cadena `FORWARD`): controla el tráfico que atraviesa el host hacia/desde contenedores (`DOCKER-USER` para reglas manuales, `DOCKER-ISOLATION` para separar redes distintas).

## Comandos clave de diagnóstico y solución

Ver redes, contenedores conectados e IPs:
```bash
sudo docker network ls
sudo docker network inspect bridge
```

Inspeccionar variables de entorno y configuración interna de WordPress:
```bash
sudo docker inspect wordpress --format '{{.Config.Env}}'
sudo docker exec wordpress grep -E "DB_HOST|DB_NAME|DB_USER|DB_PASSWORD" wp-config.php
```

Probar conectividad TCP desde un contenedor sin `ping` ni `nc`:
```bash
sudo docker exec -it wordpress php -r 'echo @fsockopen("172.17.0.2", 3306, $e, $s, 3) ? "OK\n" : "ERR: $s\n";'
```

Crear una red definida por el usuario y conectar ambos contenedores con alias DNS:
```bash
sudo docker network create wp-net
sudo docker network connect --alias mysql wp-net mariadb
sudo docker network connect wp-net wordpress
```

## Resumen del fallo en Bern

* Síntoma: `curl localhost` devolvía HTTP `500` con `Error establishing a database connection`, aunque ambos contenedores (`wordpress` y `mariadb`) estaban en estado `Up`, `ip_forward` estaba en `1`, `iptables` no bloqueaba el tráfico y la conexión TCP por IP (`172.17.0.2:3306`) funcionaba.
* Causa: `WORDPRESS_DB_HOST` no estaba definida en el contenedor `wordpress`, por lo que `wp-config.php` usaba el valor por defecto `mysql`. Como ambos contenedores estaban únicamente en la red `bridge` por defecto (sin DNS interno) y el contenedor de base de datos se llamaba `mariadb`, WordPress no podía resolver el nombre `mysql`.
* Solución: crear una red `bridge` definida por el usuario (`wp-net`), conectar `mariadb` asignándole `--alias mysql` y conectar `wordpress` a la misma red, habilitando la resolución DNS interna sin modificar código ni recrear contenedores.