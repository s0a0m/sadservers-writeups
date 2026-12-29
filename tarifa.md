# SadServers: Tarifa (HAProxy, Load Balancing y Redes Múltiples en Docker Compose)

## HAProxy vs. Nginx

* **Nginx:** servidor web (sirve archivos estáticos como `index.html`) que también puede actuar como *reverse proxy*.
* **HAProxy (*High Availability Proxy*):** dedicado exclusivamente a **balanceo de carga (*load balancing*) y *reverse proxy*** (HTTP y TCP). No sirve archivos propios: recibe tráfico en un punto único, verifica la salud de los servidores internos y reparte las peticiones.

### Anatomía básica de `haproxy.cfg`

* **`frontend http-in` (`bind *:5000`):** define en qué puerto escucha HAProxy y a qué `backend` envía el tráfico (`default_backend nginx_backends`).
* **`backend nginx_backends`:** define el algoritmo (`balance roundrobin`, uno y uno) y los servidores destino (`server nginx_0 nginx_0:80 check`).
* **`check`:** activa *health checks* periódicos. Si un servidor no responde o falla la resolución DNS, HAProxy lo marca como **`DOWN`** y desvía el 100% del tráfico a los nodos sanos (por eso `curl` siempre devolvía `nginx_0`).
* **`default-server init-addr last,libc,none`:** evita que HAProxy aborte el arranque si al inicio no puede resolver el DNS de un backend.
* **Inspección en vivo (opcional):** agregando `stats enable` y `stats uri /stats` en el `frontend`, se puede consultar el estado en CSV con `curl -s "localhost:5000/stats;csv" | cut -d',' -f1,2,18,37`.

## Redes múltiples en Docker Compose (`driver: bridge`)

* El campo `driver:` define la tecnología de red (`bridge` para switch virtual local, `host`, `none`, `overlay`, `macvlan`).
* Si un servicio está en `frontend_network` y otro en `backend_network`, Docker los aísla por completo y el DNS interno (`127.0.0.11`) de una red **no resuelve** nombres de la otra.
* **Conectar un contenedor a dos redes:** agregando ambas redes bajo `networks:` en `haproxy`, el contenedor recibe dos interfaces virtuales y puede alcanzar tanto a `nginx_0` como a `nginx_1`, manteniendo a ambos Nginx aislados entre sí.

## Volúmenes y la trampa de `EXPOSE`

* **Volúmenes (`HOST:CONTENEDOR`):** mapean carpetas o archivos locales dentro del contenedor. El sufijo `:ro` monta el archivo como solo lectura (*read-only*).
* **`EXPOSE 80` vs. `listen 81;`:** la columna `PORTS` de `docker ps` muestra `80/tcp` porque es metadata fija de la imagen oficial de Nginx, pero el puerto real donde escucha el proceso lo define su configuración montada (`custom-nginx_1.conf` tenía `listen 81;`).

## Comandos clave y diferencias en Docker Compose

* **`docker ps -a` vs. `docker compose ps -a`:** el primero lista todos los contenedores del servidor; el segundo filtra solo los definidos en el `docker-compose.yml` del directorio actual.
* **`docker compose restart <servicio>` vs. `docker compose up -d <servicio>`:**
  * `restart` apaga y prende el **mismo** contenedor (sirve si solo editaste un archivo montado como `haproxy.cfg`).
  * `up -d <servicio>` actúa como **sincronizador**: compara el `docker-compose.yml` con el estado actual y **recrea** únicamente ese servicio si cambió su estructura (redes, puertos, volúmenes o variables).

## Entorno sin `root` (`sudo`)

* Sin acceso `root` no se pueden modificar reglas de `iptables` ni parámetros de `sysctl`, lo que descarta problemas de firewall o kernel del host.
* Los comandos de Docker funcionan sin `sudo` porque el usuario `admin` pertenece al grupo `docker` (acceso a `/var/run/docker.sock`).

## Resumen del fallo en Tarifa

* **Síntoma:** los tres contenedores (`haproxy`, `nginx_0`, `nginx_1`) estaban en `Up`, pero `curl localhost:5000` respondía siempre `hello there from nginx_0` sin balancear hacia `nginx_1`.
* **Causa (doble):**
  1. **Aislamiento de red:** `haproxy` y `nginx_0` estaban en `frontend_network`, mientras que `nginx_1` estaba en `backend_network`, impidiendo que HAProxy resolviera el DNS de `nginx_1`.
  2. **Puerto desalineado:** `custom-nginx_1.conf` escuchaba en el puerto `81` (`listen 81;`), mientras que `haproxy.cfg` apuntaba a `nginx_1:80`.
* **Solución:** cambiar `server nginx_1 nginx_1:80 check` a `nginx_1:81` en `haproxy.cfg`, agregar `backend_network` a la sección `networks:` de `haproxy` en `docker-compose.yml`, aplicar los cambios con `docker compose up -d haproxy` y validar el balanceo *round-robin* con `curl localhost:5000` y `/home/admin/agent/check.sh`.