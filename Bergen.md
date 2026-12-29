# SadServers: Bergen (Sockets, Systemd y Reverse Proxy)

## Sockets y puertos

Un **socket** de red combina **protocolo + IP + puerto** (ej. `TCP 0.0.0.0:8000`). Al arrancar, un servicio ejecuta `bind()` y `listen()` en el kernel:

* **Exclusividad:** Dos procesos no pueden hacer `bind()` sobre la misma IP y puerto simultáneamente; el segundo falla con **`EADDRINUSE`** (`Address already in use`).
* **Direcciones de escucha:** `127.0.0.1` acepta solo tráfico local (*loopback*); `0.0.0.0` escucha en **todas** las interfaces.
* **Puertos privilegiados:** Los puertos menores a **1024** (como `80` o `443`) requieren `root` o la capacidad `CAP_NET_BIND_SERVICE`.

---

## Systemd y procesos

**`systemd`** (PID 1) gestiona demonios mediante archivos `.service` en `/etc/systemd/system/`.

* **Habilitación (`wants`):** Al ejecutar `enable`, `systemd` crea un **symlink** en `/etc/systemd/system/multi-user.target.wants/` para arrancar el servicio en el boot.
* **Procesos padre/hijo:** Servicios como Django (`manage.py runserver`) levantan un **proceso padre** (*auto-reloader*) que crea un **hijo** encargado del `bind()`. Matar solo el PID hijo con `kill` no libera el puerto porque el padre o `systemd` lo relanzan.
* **Recarga de cambios:** Tras editar un archivo `.service`, siempre se debe correr `daemon-reload` antes de reiniciar el servicio.

---

## Nginx como Reverse Proxy

En Debian/Ubuntu, Nginx usa el mismo patrón de symlinks que `systemd`: guarda configuraciones en `/etc/nginx/sites-available/` y las activa enlazándolas en `/etc/nginx/sites-enabled/`.

* **`proxy_pass`:** Recibe peticiones en el puerto **80** (`listen 80`) y las reenvía a un backend interno (ej. `[http://127.0.0.1:8001](http://127.0.0.1:8001)`).
* **`502 Bad Gateway`:** Ocurre cuando Nginx intenta conectarse al *upstream* configurado en `proxy_pass` y el kernel rechaza la conexión (`Connection refused`) porque el servicio backend está caído o en otro puerto.

```text
Cliente (:80) ──▶ Nginx (puerto 80) ──▶ proxy_pass ──▶ Django (puerto 8001)
                                       (puerto 8000 libre) ──▶ standalone
```

---

## Comandos de diagnóstico

* **`ss`:** Lista **sockets** activos y el proceso dueño (requiere `sudo` para ver PIDs).
  ```bash
  sudo ss -tlnp | grep :8000   # TCP (-t), Listen (-l), Numérico (-n), Proceso (-p)
  ```
* **`systemctl`:** Administra **unidades** de `systemd` y rastrea a qué servicio pertenece un PID.
  ```bash
  systemctl status <PID>                    # Identifica el .service de un proceso
  sudo systemctl daemon-reload              # Recarga cambios en archivos .service
  sudo systemctl disable --now <servicio>   # Detiene y deshabilita en un paso
  sudo systemctl reload nginx               # Aplica cambios sin cortar conexiones
  ```
* **`ps`:** Muestra usuario, **PPID** (proceso padre) y comando completo de un PID.
  ```bash
  ps -fp <PID>
  ```
* **`journalctl`:** Consulta los **logs** de un servicio gestionado por `systemd`.
  ```bash
  journalctl -u <servicio> -n 20
  ```
* **`nginx`:** Valida la **sintaxis** e inspecciona toda la configuración cargada en memoria.
  ```bash
  sudo nginx -t   # Valida sintaxis antes de recargar
  sudo nginx -T   # Vuelca toda la configuración activa (incluyendo sites-enabled)
  ```
* **`grep`:** Busca referencias a un puerto en archivos de configuración antes de mover un servicio.
  ```bash
  sudo grep -rn ":8000" /etc/nginx/
  ```

---

## Resumen del fallo en Bergen

* **Síntoma:** `/home/admin/standalone` fallaba con `bind: address already in use` en el puerto `8000`. Al detener `django.service`, `standalone` funcionó pero `curl localhost:80` devolvió `502 Bad Gateway`.
* **Causa:** `django.service` ocupaba el puerto `8000` (el mismo que requiere el binario `standalone` sin poder modificarlo) y Nginx reenviaba el tráfico del puerto `80` hacia `127.0.0.1:8000`.
* **Solución:** Mover `django.service` al puerto libre **`8001`** (`daemon-reload` + `restart`), actualizar `proxy_pass` en `/etc/nginx/sites-available/bergen` a `127.0.0.1:8001` y recargar Nginx (`nginx -t` + `reload`).