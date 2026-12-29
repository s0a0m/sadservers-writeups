# SadServers: Salta

## Contenedores vs. Hipervisores

Docker no es un hipervisor, sino un motor de contenedores.

* Hipervisor (KVM, VirtualBox, VMware): virtualiza el hardware completo (CPU, RAM, disco, red). Cada máquina virtual corre su propio sistema operativo y su propio kernel.
* Contenedores (Docker): virtualizan a nivel de sistema operativo. Todos los contenedores comparten el mismo kernel de Linux del host, pero corren como procesos aislados en el espacio de usuario. Por eso arrancan en milisegundos y consumen muchos menos recursos.

## Qué pasa por debajo al crear un contenedor

Un contenedor pasa por tres etapas:

1. `Dockerfile`: archivo de texto con las instrucciones (`FROM`, `WORKDIR`, `COPY`, `RUN`, `EXPOSE`, `CMD`) para armar el entorno de la aplicación.
2. Imagen (`docker build`): plantilla inmutable formada por capas de solo lectura apiladas mediante un filesystem de unión (OverlayFS, en `/var/lib/docker/overlay2/`).
3. Contenedor (`docker run`): instancia en ejecución. Docker agrega una capa fina de lectura/escritura sobre la imagen y lanza el proceso principal (PID 1). Si ese proceso termina o falla, el contenedor pasa a estado `Exited`.

La cadena de ejecución en Linux es `docker` (CLI) → `dockerd` (daemon) → `containerd` (gestor del ciclo de vida) → `runc` (runtime OCI que habla con el kernel y luego termina). El aislamiento real lo provee el kernel de Linux mediante dos mecanismos:

* Namespaces: aíslan lo que el proceso puede ver (su propio árbol de procesos `PID`, su sistema de archivos `MNT`, su propia interfaz de red virtual y tabla de puertos `NET`, y su hostname `UTS`).
* cgroups (Control Groups): limitan lo que el proceso puede consumir (CPU, RAM, I/O) registrando su PID en `/sys/fs/cgroup/`. Si excede la RAM asignada, el kernel lo mata con el OOM Killer (código de salida `137`).

## Puertos, EXPOSE y errores clásicos de red

* `EXPOSE <puerto>` en el `Dockerfile`: es solo documentación/metadato que indica en qué puerto escucha la app dentro del contenedor. No abre ni publica el puerto en el host.
* `-p <puerto_host>:<puerto_contenedor>` en `docker run`: es lo que realmente enlaza un puerto del host con el puerto interno del contenedor.
* `address already in use`: otro proceso del host (como `nginx`) ya está ocupando el puerto del host. Aunque `docker run` falle en ese punto, el contenedor ya quedó creado y puede iniciarse con `docker start <nombre>` una vez liberado el puerto.
* `Connection reset by peer` al hacer `curl`: el proxy de Docker aceptó la conexión en el puerto del host, pero nadie respondió en el puerto destino dentro del contenedor. Suele ocurrir porque la app escucha en un puerto distinto al mapeado (por ejemplo, un valor por defecto cuando `process.env.PORT` no está definido) o porque hace bind a `127.0.0.1` en lugar de `0.0.0.0`.

## Comandos de diagnóstico y gestión

Ver contenedores activos y detenidos (junto a sus códigos de salida y puertos):
```bash
docker ps -a
```

Revisar la salida estándar y errores de un contenedor:
```bash
docker logs app
```

Verificar qué proceso del host ocupa un puerto específico:
```bash
sudo ss -tulpn | grep 8888
```

Inspeccionar variables de entorno dentro de un contenedor corriendo o desde su configuración:
```bash
docker exec app printenv PORT
docker inspect app --format '{{.Config.Env}}'
```

Construir una imagen, eliminar un contenedor viejo y levantar uno nuevo mapeando puertos:
```bash
docker build -t app /home/admin/app
docker rm -f app
docker run -d -p 8888:<puerto_interno> --name app app
```

## Resumen del fallo en Salta

* Síntoma: `curl localhost:8888` no devolvía la respuesta de la aplicación Node.js de `/home/admin/app` y el contenedor previo figuraba en estado `Exited (1)`.
* Causa: tres problemas encadenados. Primero, el `Dockerfile` tenía un error de tipeo en el comando final (`CMD [ "node", "serve.js" ]` en lugar de `server.js`), provocando `MODULE_NOT_FOUND`. Segundo, `nginx` estaba ocupando el puerto `8888` en el host (`address already in use`). Tercero, `server.js` escuchaba en un puerto interno distinto al `8880` declarado en `EXPOSE`, generando `Connection reset by peer` al mapear el puerto incorrecto.
* Solución: corregir `serve.js` por `server.js` en el `Dockerfile`, reconstruir la imagen, detener `nginx` para liberar el puerto `8888`, y levantar un único contenedor mapeando el puerto `8888` del host al puerto real en el que escuchaba `server.js` (o pasando la variable `PORT`), validando luego con `curl localhost:8888` y `/home/admin/agent/check.sh`.
