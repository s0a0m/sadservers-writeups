# Apunte: Escenario Florence (Docker Compose, DNS, TLS y PostgreSQL)

## 1. Arquitectura del escenario

El entorno consta de un **proxy inverso (Nginx)** en el host y **3 servicios en Docker Compose** (más un contenedor auxiliar `docker-registry` en el puerto `5000` usado por SadServers para servir imágenes base sin acceso a internet):

| Componente | Tecnología | Puerto | Rol real en el escenario |
| :--- | :--- | :--- | :--- |
| **Nginx** (host) | Reverse Proxy | `80` → `443` (HTTPS) | Recibe peticiones para `sadserver.local`, termina TLS y redirige a `localhost:9000` (`api`). |
| **`db`** | PostgreSQL 9.6 | `5432` | Base de datos. Tiene un `sleep 5` intencional en su `entrypoint.sh` antes de inicializar. |
| **`api`** | Go | `9000` | Al arrancar se conecta a `db`, ejecuta las migraciones SQL (`users`, `comments` y el rol `api_aggregator`) y sirve HTTP (`up and running`). |
| **`api_aggregator`** | Node.js 18 | `3000` | No recibe tráfico de Nginx ni habla con `api`. Solo abre una conexión persistente a `db:5432` para mantenerse en estado `Up`. |

---

## 2. Docker y Docker Compose

### `root` del contenedor vs. `root` del host
* Cada contenedor tiene su propio `/etc/passwd` aislado.
* Si un `Dockerfile` no especifica `USER`, todas las instrucciones (`RUN`, `CMD`, `ENTRYPOINT`) corren como el **`root` interno del contenedor** (no es el `sudo` del host).
* **Fallo en `db` (`initdb: cannot be run as root`):** la imagen oficial `postgres:9.6` cambia internamente al usuario `postgres` en su entrypoint original. Al sobrescribir `ENTRYPOINT` con `entrypoint.sh` sin declarar `USER postgres`, el script corrió como `root` y PostgreSQL se negó a inicializar.
* **Solución:** agregar `USER postgres` en `postgresql/Dockerfile` **después** de `RUN chmod +x` (que sí requiere `root`) y **antes** de `ENTRYPOINT`.

### Anatomía del `entrypoint.sh`
```sh
#!/bin/sh
set -e                                          # Detiene el script si cualquier comando falla

echo "Need some time before running the database..."
sleep 5                                         # Retraso intencional (provoca race condition)
if [ ! -f /var/lib/postgresql/data/initialized ]; then
    initdb -D /var/lib/postgresql/data          # Inicializa la DB solo la primera vez
    touch /var/lib/postgresql/data/initialized  # Archivo bandera para futuros reinicios
fi

echo "host all  postgres   0.0.0.0/0  trust" >> /var/lib/postgresql/data/pg_hba.conf
echo "host all  api_aggregator   0.0.0.0/0  trust" >> /var/lib/postgresql/data/pg_hba.conf

exec postgres                                   # Reemplaza el shell por Postgres en primer plano (PID 1)
```

### Cuándo reconstruir imágenes (`--build`)
* **`docker compose restart <srv>`:** reinicia el contenedor existente sin leer cambios en `Dockerfile` ni en `docker-compose.yml`.
* **`docker compose up -d <srv>`:** recrea el contenedor si cambió `docker-compose.yml`, pero **reutiliza la imagen vieja** si ya existe.
* **`docker compose up -d --build <srv>`:** obligatorio cada vez que editás un `Dockerfile` o un archivo copiado dentro de la imagen (`COPY entrypoint.sh ...`).

### Race condition y orden de arranque
* Como `db` tarda 5 segundos en levantar y `api` no tiene lógica de reintento ni `healthcheck`, `api` falla al segundo 0 con `dial tcp 172.18.0.2:5432: connect: connection refused`.
* Una vez que `db` muestra `database system is ready to accept connections`, reiniciar `api` (`docker compose restart api`) dispara las migraciones (`migrated from version 0 to 2`).
* `api_aggregator` tampoco tiene `restart: always`: si falla al conectarse a Postgres, Node.js lanza una excepción no capturada y el contenedor muere (`Exited (1)`).

---

## 3. Resolución DNS en Linux (NSS)

El orden en que el sistema resuelve nombres de dominio lo define la línea `hosts:` en **`/etc/nsswitch.conf`** (*Name Service Switch*).

### Los 2 flujos posibles después de `/etc/hosts` (`files`)
1. **Modo moderno (`resolve` → `systemd-resolved`):**
   * En `nsswitch.conf` figura `resolve`.
   * `/etc/resolv.conf` suele ser un symlink a `/run/systemd/resolve/stub-resolv.conf` con `nameserver 127.0.0.53`.
   * `systemd-resolved` actúa como intermediario con caché local (se inspecciona con `resolvectl status`).
2. **Modo tradicional (`dns` → `/etc/resolv.conf` directo):**
   * `glibc` lee `/etc/resolv.conf` y envía la consulta directamente al servidor DNS listado.
   * En AWS EC2, `nameserver 10.1.0.2` es el DNS interno de la VPC (siempre ubicado en la IP base de la red + 2).

### Resolución local y verificación
* Como `sadserver.local` es un dominio local inexistente en DNS público, debe mapearse en `/etc/hosts`:
  ```bash
  echo "127.0.0.1 sadserver.local" | sudo tee -a /etc/hosts
  ```
* **Por qué usar `getent` y no `dig`/`nslookup`:** `dig` y `nslookup` consultan directamente al `nameserver` e **ignoran `/etc/hosts`**. En cambio, `getent hosts sadserver.local` respeta exactamente el orden de `/etc/nsswitch.conf`, igual que `curl`.

---

## 4. TLS / Certificados SSL en Nginx

### Qué hace paso a paso el `curl` de prueba
```bash
curl --cacert /etc/nginx/certs/sadserver.crt https://sadserver.local
```
1. Resuelve `sadserver.local` → `127.0.0.1` (vía NSS / `/etc/hosts`).
2. Abre conexión TCP al puerto **`443`** (Nginx).
3. Realiza el handshake TLS: confía en el certificado autofirmado indicado en `--cacert` y verifica dos cosas: **vigencia** (fechas) e **identidad** (que el dominio coincida con el `CN`/`SAN`).
4. Envía `GET /` con cabecera `Host: sadserver.local` dentro del túnel cifrado.

### Diagnóstico y renovación de certificado vencido
* **Error observado:** `curl: (60) SSL certificate problem: certificate has expired`.
* **Inspeccionar fechas y sujeto:**
  ```bash
  openssl x509 -in /etc/nginx/certs/sadserver.crt -noout -dates -subject
  ```
* **Regenerar certificado autofirmado por 365 días (con SAN obligatorio para `curl` moderno):**
  ```bash
  openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
    -keyout /etc/nginx/certs/sadserver.key \
    -out /etc/nginx/certs/sadserver.crt \
    -subj "/CN=sadserver.local" \
    -addext "subjectAltName=DNS:sadserver.local"
  ```
* **Aplicar cambios en Nginx sin cortar conexiones:**
  ```bash
  sudo nginx -t && sudo systemctl reload nginx
  ```

---

## 5. Autenticación en PostgreSQL

Cuando un cliente se conecta a Postgres, atraviesa **dos filtros secuenciales**:

### Filtro 1: `pg_hba.conf` (control de acceso por host/usuario/método)
Define quién puede intentar conectarse, desde qué IP y con qué método (`trust` = sin contraseña, `md5` = contraseña hasheada).
* **Error 1:** `no pg_hba.conf entry for host "172.18.0.4", user "api_aggregator", database "postgres", SSL off`.
* **Causa:** `entrypoint.sh` habilitaba `postgres` y `sadserver`, pero no `api_aggregator`.

### Filtro 2: Contraseña del rol (MD5 challenge-response)
Cuando el método es `md5`, Postgres envía un *salt* aleatorio, el cliente calcula el hash MD5 de `contraseña + usuario + salt` y Postgres lo compara contra el hash almacenado del rol.
* **Error 2:** `code: '28P01' (auth_failed)`.
* **Causa:** `docker-compose.yml` enviaba `sadserver`, pero la migración había creado el rol con:
  ```sql
  CREATE ROLE api_aggregator LOGIN PASSWORD 'md53ag67f31cc3e581ceas40fe1f36541e54';
  ```
  Como ese string contiene caracteres no hexadecimales (`g`, `s`), Postgres no lo reconoció como un hash precalculado y lo guardó como contraseña literal.
* **Solución directa en Postgres:**
  ```bash
  docker compose exec db psql -U postgres -c "ALTER ROLE api_aggregator WITH PASSWORD 'sadserver';"
  ```

---

## 6. Cheatsheet de comandos clave

| Objetivo | Comando |
| :--- | :--- |
| Ver contenedores (incluidos los caídos) | `docker compose ps -a` |
| Reconstruir imagen tras editar `Dockerfile` | `docker compose up -d --build <servicio>` |
| Ver últimos logs de un servicio | `docker compose logs --tail=25 <servicio>` |
| Verificar orden DNS del sistema | `grep ^hosts /etc/nsswitch.conf` |
| Probar resolución respetando `/etc/hosts` | `getent hosts sadserver.local` |
| Ver vigencia de un certificado `.crt` | `openssl x509 -in <archivo.crt> -noout -dates -subject` |
| Validar y recargar Nginx | `sudo nginx -t && sudo systemctl reload nginx` |
| Cambiar contraseña de un rol en Postgres | `docker compose exec db psql -U postgres -c "ALTER ROLE <rol> WITH PASSWORD '<pass>';"` |