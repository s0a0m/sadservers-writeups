# sadServers: Saint John

En Linux cada proceso que lee o escribe mantiene un file descriptor (FD) abierto en el kernel.

Si un archivo se borrara pero se siguiera llenando, entonces con rm solo borramos el unlink pero el inodo y los bloques en el disco siguen vivos. con df -h seguiría subiendo. Para ver estos archivos borrados se usa sudo lsof +L1 
comandos 

lsof <ruta> consulta esa tabla fdtable del kernel para saber que proceso es el que esta tocando ese archivo, la información que te da es por ejemplo el programa, su PID, el usuario que lo corre, FD (por ejemplo 3w significa numero del fd es 3 y el modo de apertura es write) y por ejemplo el numero de inodo también. 

otra alternativa es sudo fuser -v <ruta>

