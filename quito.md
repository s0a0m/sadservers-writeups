# Apunte: Escenario Quito (Docker-out-of-Docker y `docker.sock`)

## 1. Objetivo y estado inicial

* **Objetivo:** Iniciar el contenedor `nginx` (detenido) **desde adentro** del contenedor `docker-access`, sin arrancarlo desde el host ni desde otro contenedor.
* **Estado inicial (`docker ps -a`):**
  * `nginx`: imagen `nginx`, estado `Exited (137)`.
  * `docker-access`: imagen `docker-access`, comando `sh`, usuario `root` (por defecto), sin volúmenes montados (`Mounts: []`), estado `Exited (137)`.

---

## 2. Concepto clave: Unix Domain Socket y Docker-out-of-Docker (DooD)

Docker funciona con una arquitectura **cliente-servidor**:
* **Servidor (`dockerd`):** el daemon que corre en el host y gestiona los contenedores.
* **Cliente (`docker`):** la CLI que envía peticiones HTTP al daemon.

En Linux, ambos se comunican a través de un **Unix Domain Socket**: `/var/run/docker.sock`. Es un archivo especial (permisos `srw-rw----`, donde `s` indica *socket*) que permite comunicación entre procesos de la misma máquina sin pasar por TCP/IP ni abrir puertos de red.

### Cómo controlar contenedores desde otro contenedor (DooD)
En lugar de correr un daemon de Docker *dentro* del contenedor (*Docker-in-Docker*), se monta el socket del host como volumen dentro del contenedor:

```bash
-v /var/run/docker.sock:/var/run/docker.sock
```

De esta forma, la CLI `docker` instalada dentro de `docker-access` se conecta al **mismo `dockerd` del host** y puede listar y controlar contenedores hermanos (como `nginx`).

> **Nota de seguridad:** Montar `/var/run/docker.sock` en un contenedor equivale prácticamente a darle acceso `root` en el host, ya que desde ahí puede lanzar nuevos contenedores montando `/` del host.

---

## 3. Resolución paso a paso

1. **Inspeccionar la configuración original de `docker-access`** (imagen, montajes y usuario):
   ```bash
   docker ps -a
   docker inspect docker-access --format '{{.Config.Image}} | {{.Mounts}} | {{.Config.User}}'
   ```

2. **Eliminar el contenedor original y recrearlo montando el socket de Docker:**
   ```bash
   docker rm docker-access
   docker run -dit --name docker-access \
     -v /var/run/docker.sock:/var/run/docker.sock \
     docker-access sh
   ```
   *(Los flags `-dit` mantienen abierto `sh` en segundo plano con una terminal interactiva para que el contenedor quede `Up`).*

3. **Verificar el acceso al daemon y arrancar `nginx` desde adentro de `docker-access`:**
   ```bash
   docker exec docker-access docker ps -a
   docker exec docker-access docker start nginx
   ```

4. **Validar:**
   ```bash
   docker exec docker-access docker ps
   /home/admin/agent/check.sh
   ```

---

## 4. Cheatsheet de comandos clave

| Objetivo | Comando |
| :--- | :--- |
| Inspeccionar imagen, montajes y usuario | `docker inspect <cont> --format '{{.Config.Image}} \| {{.Mounts}} \| {{.Config.User}}'` |
| Verificar permisos del socket en el host | `ls -la /var/run/docker.sock` |
| Montar el socket de Docker (DooD) | `docker run -dit --name <nombre> -v /var/run/docker.sock:/var/run/docker.sock <imagen> sh` |
| Ejecutar un comando Docker desde adentro | `docker exec <cont> docker start <otro_cont>` |