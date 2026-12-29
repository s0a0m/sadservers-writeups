# SadServers: Jakarta (DNS en Linux)

## Flujo de resolución de nombres

Cuando una aplicación (`ping`, `curl`, `ssh`) necesita traducir un dominio a una IP, no consulta a internet directamente. Llama a la librería estándar (`glibc` → `getaddrinfo()`), que sigue el orden definido por **NSS** (*Name Service Switch*) en `/etc/nsswitch.conf`:

```text
hosts: files dns
```

El recorrido paso a paso es:

1. **Resolución local (`files`):** NSS busca el dominio en `/etc/hosts`. Si hay coincidencia, devuelve la IP y el flujo termina.
2. **Resolución DNS (`dns`):** Si no está en `/etc/hosts`, `glibc` lee `/etc/resolv.conf` para saber a qué **servidor DNS** enviar la consulta (puerto **53** UDP/TCP).
   * **Modo directo:** `/etc/resolv.conf` contiene una IP externa (ej. `nameserver 8.8.8.8`) y la consulta sale directo a internet.
   * **Modo con `systemd-resolved`:** `/etc/resolv.conf` es un **symlink** hacia `/run/systemd/resolve/stub-resolv.conf`, cuyo contenido apunta al **stub resolver** local:
     ```text
     nameserver 127.0.0.53
     ```
3. **Caché y reenvío (`systemd-resolved`):** El demonio local escucha en `127.0.0.53:53`. Si tiene el dominio en **caché**, responde al instante; si no, reenvía la consulta a los servidores DNS *upstream* recibidos por **DHCP** o definidos en `/etc/systemd/resolved.conf`.

---

## Persistencia y bloqueo de `/etc/resolv.conf`

En sistemas con **DHCP**, el cliente de red sobrescribe `/etc/resolv.conf` al reiniciar o renovar la IP. Para evitarlo en archivos estáticos, se aplica el atributo **inmutable** (`+i`) a nivel de filesystem, que impide modificar o borrar el archivo incluso como `root`.

---

## Comandos de diagnóstico

* **`ping`:** Prueba **conectividad** enviando paquetes ICMP.
  ```bash
  ping -c 2 8.8.8.8      # Prueba red (Capa 3) sin usar DNS
  ping -c 2 google.com   # Prueba red + resolución DNS
  ```
* **`getent`:** Consulta bases de datos del sistema respetando **NSS** (`/etc/nsswitch.conf`), simulando el comportamiento real de las aplicaciones.
  ```bash
  getent hosts google.com
  ```
* **`resolvectl`:** Inspecciona y consulta directamente a **`systemd-resolved`** (saltea `/etc/nsswitch.conf`).
  ```bash
  resolvectl status             # Muestra los DNS activos por interfaz
  resolvectl query google.com   # Prueba resolución directa contra el demonio
  ```
* **`dig`:** Envía consultas DNS directas según `/etc/resolv.conf` (ignora `/etc/hosts`).
  ```bash
  dig google.com           # Usa el DNS configurado en el sistema
  dig @8.8.8.8 google.com  # Fuerza la consulta a un DNS específico
  ```
* **`lsattr` / `chattr`:** Listan y modifican **atributos extendidos** del filesystem.
  ```bash
  lsattr /etc/resolv.conf         # Verifica si tiene el atributo 'i'
  sudo chattr +i /etc/resolv.conf # Bloquea modificaciones (inmutable)
  sudo chattr -i /etc/resolv.conf # Quita el bloqueo
  ```

---

## Resumen del fallo en Jakarta

* **Síntoma:** `ping 8.8.8.8` y `resolvectl query google.com` funcionaban, pero `getent hosts google.com` y `ping google.com` fallaban.
* **Causa:** `/etc/nsswitch.conf` solo tenía `hosts: files` (faltaba `dns`), por lo que las aplicaciones nunca llegaban a consultar `/etc/resolv.conf`.
* **Solución:** Agregar `dns` a la línea `hosts:` en `/etc/nsswitch.conf`.