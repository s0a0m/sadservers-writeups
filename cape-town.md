# sadServers: Cape Town

Cuando systemd ejecuta nginx.service sigue un orden estricto. 

ExecStartPre: corre nginx -t antes de levantar algo. 

ExecStart: el master intenta abrir los puertos configurados y crea su .pid y abre los archivos de logs.

Si esto sale bien entonces crea los workers y systemd marca el servicio como active(running)

Un file descriptor (FD) es un numero que el kernel le da a un proceso cada vez que abre un recurso de entrada y salida. 

El archivo de configuración del servicio de ngnix tiene una variable que define esto (LimitNOFILE). Para aplicar cambios en los archivos de configuración de las unidades ejecutar sudo systemctl daemon-reload y luego sudo systemctl restart ngnix


problema 

Al ejecutar sudo ngnix se ven problemas de sintaxis y al solucionarlos y reiniciar tira un error 500 el localhost entonces observamos en /var/log/ngnix/error.log y salta el error de file descriptor entonces cambiamos la variable en la configuración de la unidad de nginx y reiniciamos y anda correctamente. 