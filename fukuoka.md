# sadServers: Fukuoka

En un servidor Linux estándar Nginx corre como un servicio de systemd (nginx.service).

Systemd levanta un proceso master como root. Este master crea procesos worker que corren como usuarios no privilegiados (por lo general www-data -> esto es un usuario con baos privilegios que usan los workers) que atienden las peticiones y leen los archivos del disco. 

La configuración de Nginx esta en /etc/nginx/nginx.conf, ademas de al configuración principal contiene inlcudes. Algunos de los cuales son sites-enabled que contiene symlinks a los server blocks para decirle a nginx que el server block esta activo. 

sites-available (son los archivos de cada sitio o server blocks) no están incluidos en este archivo.

El server block en un archivo que contiene la configuración, por ejemplo, puerto en el que escucha, dominio al que responde, carpeta de los archivos, y location (como resuelve la ruta exacta de la url) 

Nginx usa un servicio de tipo forking, significa que al arrancar pasa a deamon y cambia el PID, el archivo .pid le guarda a systemd el numero del master para saber a que proceso mandarle las señales.

comandos: 

ss: reemplazo de netstat, muestra conexiones de red y puertos abiertos. -t (solo sockets tcp) -l (solo listening) -n (muestra el numero de puerto) -p (muestra el PID de proceso y dueño del puerto) 

nginx: el binario del servidor web. -t (testea la sintaxis de todos los archivos de configuración) -T (lo mismo que -t pero 	ademas imprime la configuración) -s (envia una señal por ejemplo reload para recargar el proceso master equivalente a sudo systemctl reload nginx) 

namei Desarma la ruta eslabón por eslabón desde / hasta el final, mostrando permisos, dueño y grupo de cada paso. Si encuentra un symlink, lo sigue y también desarma toda la ruta destino.


EL problema trataba sobre una mala configuración de permisos. El usuario www-data (otros) no tenia permisos x en las carpetas /etc/www ni en el contenido del html. 


