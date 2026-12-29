# SadServers: Taipei

## Estados de puertos y firewall (iptables)

Cuando un cliente intenta conectarse a un puerto de red, el comportamiento depende de si hay un servicio escuchando y de cómo responde el firewall:

* `open`: el servicio está escuchando y acepta la conexión (responde `SYN-ACK` en TCP).
* `closed`: no hay servicio escuchando o un firewall responde `REJECT` (paquete TCP `RST`, que el cliente ve como `Connection refused`).
* `filtered`: un firewall descarta el paquete en silencio (`DROP`) y el cliente se queda esperando hasta dar timeout.

En Linux, `iptables` controla el tráfico mediante tablas (por defecto `filter`), cadenas (`INPUT`, `OUTPUT`, `FORWARD`) y acciones (`ACCEPT`, `DROP`, `REJECT`). Al igual que `pg_hba.conf`, evalúa las reglas de arriba hacia abajo (First-Match) y, si ninguna coincide, aplica la política por defecto de la cadena.

Nota sobre `nmap`: cuando se escanean miles de puertos a la vez, `nmap` oculta todos los puertos en estado `closed` en una línea de resumen (`Not shown: ... closed ports`). Por eso un puerto bloqueado con `REJECT` no aparece en la tabla general aunque el servicio sí figure escuchando en `ss -tuln`.

## Port Knocking y SPA

El port knocking mantiene un puerto oculto detrás del firewall y lo abre solo cuando el servidor detecta paquetes dirigidos a uno o más puertos cerrados, generalmente mediante `knockd` (`/etc/knockd.conf`) o el módulo `recent` de `iptables`.

* En entornos reales se evita usar un solo puerto porque un escaneo masivo lo abriría por accidente. Se combinan secuencias estrictas de 3 o más puertos, ventanas de tiempo (`seq_timeout`), mezcla de TCP y UDP, y aperturas temporales.
* SPA (Single Packet Authorization): es la evolución moderna (por ejemplo `fwknop`), que reemplaza la secuencia de puertos por un único paquete UDP encriptado con marca de tiempo para evitar ataques de repetición (replay attacks).

## Comandos de diagnóstico sin sudo

Ver qué puertos están escuchando localmente sin privilegios de `root`:
```bash
ss -tuln
```

Probar HTTP con timeout de 3 segundos para distinguir `REJECT` de `DROP`:
```bash
curl -m 3 -v http://127.0.0.1
```

Escanear los 65.535 puertos de localhost o consultar un puerto puntual:
```bash
nmap -p- 127.0.0.1
nmap -p 80 127.0.0.1
```

Verificar el estado del servicio web y la respuesta final:
```bash
systemctl | grep nginx
curl http://127.0.0.1
```

## Resumen del fallo en Taipei

* Síntoma: `curl [http://127.0.0.1](http://127.0.0.1)` devolvía `Connection refused` aunque `nginx.service` estaba corriendo y `ss -tuln` mostraba el puerto `80` en estado `LISTEN`. El usuario `admin` no tenía permisos de `sudo` para leer `iptables` ni `/etc/knockd.conf`.
* Causa: el firewall bloqueaba el puerto `80` con `REJECT` a la espera de un golpe de port knocking en un puerto secreto.
* Solución: al ejecutar `nmap -p- 127.0.0.1`, el barrido de los 65.535 puertos golpeó el puerto secreto, activó la regla que abrió el puerto `80` y permitió que `curl [http://127.0.0.1](http://127.0.0.1)` devolviera `Who is there?`.