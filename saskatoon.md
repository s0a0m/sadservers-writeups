# sadServers: Saskatoon

En Nginx los archivos de error.log y access.log registran peticiones de errores y peticiones que hayan salido bien y mal (200 y 404). 

El formato es: ip origen, fecha y hora, petición, codigo de respuesta y bytes enviados, user-agent 

comandos

grep: busca lineas de texto que coinciden con un patrón. -c (count, devuelve la cantidad total), -F (busca texto literal), -f (lee el patrón desde un archivo) 

awk: procesa texto dividiendo cada linea en columnas (por defecto usando espacios). '{print $1}' imprime solo la primera columna.

sort: ordena lineas de texto alfabeticamente. -n (ordena por valor numerico segun el numero al inicio de la linea), -r (reverse, invierte el orden de mayor a menor), -V (ordena numeros de version o IPs).

uniq: agrupa lineas repetidas que esten pegadas entre si (por eso siempre va despues de sort). -c (count, agrega adelante cuantas veces se repite cada linea).

head: muestra las primeras lineas de un archivo o de una salida. -n N (especifica la cantidad de lineas a mostrar).

sha1sum: calcula el hash SHA-1 de un archivo o texto para verificar su integridad o comparar si dos salidas son identicas sin mostrar el contenido.