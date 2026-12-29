# SadServers: Oaxaca

## Inodos, espacio en disco y archivos abiertos

En Linux, el nombre de un archivo y sus datos en disco son cosas separadas:

* Inodo: estructura que guarda los metadatos del archivo (permisos, dueño, tamaño) y los punteros a los bloques reales en el disco.
* Entrada de directorio: es solo una etiqueta que apunta a un número de inodo. Al correr `rm`, Linux ejecuta `unlink()`, borra la etiqueta y resta 1 al contador de enlaces.
* Liberación de espacio: el kernel solo libera los bloques en disco cuando el contador de enlaces llega a 0 y ningún proceso mantiene un file descriptor abierto hacia ese inodo. Si se borra un archivo que sigue abierto, `df` sigue mostrando el espacio ocupado pero `du` ya no lo ve.
* `df` vs `df -i`: `df` muestra el uso de espacio físico en bloques; `df -i` muestra la cantidad de inodos usados y disponibles (útil para descartar agotamiento de inodos por exceso de archivos chicos).

## File descriptors (FD) y exec en Bash

Cada proceso mantiene en `/proc/<PID>/fd/` una lista numerada de archivos abiertos: `0` (`stdin`), `1` (`stdout`), `2` (`stderr`) y canales personalizados del `3` en adelante.

* `exec` con redirección y sin comando: en lugar de reemplazar el proceso actual, modifica de forma permanente los file descriptors de la sesión de Bash en curso.
* Abrir un FD: `exec 66> /ruta/archivo` abre el archivo en modo escritura y lo deja atado al canal `66` hasta que termine la sesión o se cierre manualmente.
* Cerrar un FD sin matar el proceso: el operador `>&-` le indica al kernel que cierre ese canal específico dejando el proceso intacto (por ejemplo, `exec 77>&-`).

## Comandos de diagnóstico

Revisar espacio en bloques e inodos:
```bash
df -h
df -i
```

Identificar qué proceso y qué file descriptor tienen abierto un archivo:
```bash
lsof somefile
```

Ver archivos borrados que siguen abiertos por algún proceso:
```bash
sudo lsof +L1
```

Inspeccionar el proceso y su árbol de dependencias para confirmar si es el propio shell:
```bash
ps -fp 1014
pstree -p 611
```

Cerrar el file descriptor en el Bash actual y verificar que se liberó:
```bash
exec 77>&-
lsof somefile
```

## Resumen del fallo en Oaxaca

* Síntoma: el archivo `somefile` estaba bloqueado por un proceso y había que cerrarlo sin matar el proceso que lo mantenía abierto.
* Causa: `lsof somefile` mostró que el proceso que retenía el archivo era la propia sesión activa de `bash` (PID `1014`) mediante el file descriptor `77w`. El script `openfile.sh` (`exec 66> ...`) solo funcionaba como pista de sintaxis, no era el proceso activo.
* Solución: cerrar el file descriptor `77` directamente desde el shell actual con `exec 77>&-`, verificar que `lsof somefile` quedara vacío y validar con `/home/admin/agent/check.sh`.