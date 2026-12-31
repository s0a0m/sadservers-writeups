# Apunte: Escenario Rosario (MariaDB: recuperación de `root`, restore SQL y `unix_socket`)

## 1. Objetivo y estado inicial

* **Objetivo:** Restaurar la base de datos `main` en MariaDB a partir del volcado `/home/admin/backup.sql` para recuperar la tabla `solution`.
* **Trabas del escenario:**
  1. Se perdió la contraseña del usuario `root` de MariaDB (`ERROR 1045 (28000): Access denied`).
  2. El archivo `backup.sql` tiene un error de sintaxis que rompe la restauración.
  3. El script de validación (`/home/admin/agent/check.sh`) se conecta usando `sudo mysql -uroot` **sin contraseña**, por lo que requiere autenticación por `unix_socket`.

---

## 2. Conceptos clave

### MariaDB vs. MySQL en Debian/Ubuntu
MariaDB nació como un *fork* de MySQL diseñado para ser un reemplazo directo (*drop-in replacement*). Para mantener compatibilidad con scripts y herramientas antiguas, Debian crea **enlaces simbólicos (aliases)**:
* `mysql.service` apunta a `mariadb.service`. Al correr `systemctl status mariadb mysql`, ambos muestran el **mismo `Main PID`** porque se trata de un único proceso en ejecución.
* Comandos como `mysql` y `mysqld_safe` son enlaces directos a los binarios de MariaDB (`mariadb`, `mariadbd-safe`).

### Recuperación de acceso con `--skip-grant-tables`
Cuando se pierde el acceso `root` a MariaDB, se puede iniciar el daemon manualmente deshabilitando la tabla de privilegios:
* `--skip-grant-tables`: permite conectarse sin contraseña y con privilegios completos.
* `--skip-networking`: desactiva las conexiones TCP/IP mientras el servidor está desprotegido, limitando el acceso únicamente a la máquina local.
* Una vez adentro, es obligatorio ejecutar `FLUSH PRIVILEGES;` para volver a cargar las tablas de permisos en memoria antes de poder correr `ALTER USER`.

### Autenticación por `unix_socket` vs. contraseña
En instalaciones modernas de Debian, `'root'@'localhost'` suele autenticarse mediante el plugin **`unix_socket`**: MariaDB verifica la identidad del usuario a través del socket local del sistema operativo. Si ejecutás `sudo mariadb` (sos `root` en Linux), MariaDB te deja entrar sin pedir clave.
Si cambiás el usuario a autenticación por contraseña (`IDENTIFIED BY '...'`), los scripts que corren `sudo mysql -uroot` sin `-p` fallarán con `Access denied`.

---

## 3. Diagnóstico y resolución paso a paso

### Paso 1: Verificar el servicio y confirmar el bloqueo
```bash
systemctl status mariadb mysql
sudo mariadb
```
* Se confirma que `mariadb` y `mysql` comparten el mismo PID.
* `sudo mariadb` falla con `ERROR 1045 (28000): Access denied for user 'root'@'localhost' (using password: NO)`.

### Paso 2: Resetear el acceso `root` en modo recuperación
1. Detener el servicio gestionado por `systemd`:
   ```bash
   sudo systemctl stop mariadb
   ```
2. Levantar MariaDB manualmente sin verificación de permisos ni red:
   ```bash
   sudo mysqld_safe --skip-grant-tables --skip-networking &
   ```
3. Entrar a la consola sin clave y asignar una contraseña temporal (o cambiar directamente a `unix_socket`):
   ```bash
   sudo mariadb -u root
   ```
   ```sql
   FLUSH PRIVILEGES;
   ALTER USER 'root'@'localhost' IDENTIFIED BY 'sadserver';
   FLUSH PRIVILEGES;
   EXIT;
   ```
4. Matar el proceso manual y reiniciar el servicio normal:
   ```bash
   sudo pkill -f mysqld
   sudo systemctl start mariadb
   ```

### Paso 3: Diagnosticar y reparar `backup.sql`
Al intentar restaurar el dump original:
```bash
mariadb -u root -p'sadserver' main < /home/admin/backup.sql
```
MariaDB devuelve:
```text
ERROR 1064 (42000) at line 7: You have an error in your SQL syntax; ... near '?
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */?'
```
Al inspeccionar el archivo (`head -n 20 /home/admin/backup.sql`), se observa que los puntos y coma (`;`) al final de las sentencias SQL fueron reemplazados por signos de interrogación (`?`).

Se genera una copia corregida con `sed` y se importa en `main`:
```bash
sed 's/?/;/g' /home/admin/backup.sql > /tmp/backup_fixed.sql
mariadb -u root -p'sadserver' main < /tmp/backup_fixed.sql
```

### Paso 4: Ajustar la autenticación para `check.sh`
Al revisar `/home/admin/agent/check.sh`, se ve que valida la tabla ejecutando:
```bash
sudo mysql -u"root" -e "USE main; DESCRIBE solution;"
```
Como `'root'@'localhost'` quedó con contraseña, ese comando falla. Se devuelve el usuario a autenticación por `unix_socket`:
```bash
mariadb -u root -p'sadserver' -e "ALTER USER 'root'@'localhost' IDENTIFIED VIA unix_socket; FLUSH PRIVILEGES;"
```

*(Nota: en el Paso 2 se podía configurar directamente `IDENTIFIED VIA unix_socket` desde el modo recuperación para evitar asignar una clave temporal).*

### Paso 5: Validación final
```bash
sudo mysql -uroot -e "USE main; DESCRIBE solution;"
/home/admin/agent/check.sh
```
Resultado: `OK`.

---

## 4. Cheatsheet de comandos clave

| Objetivo | Comando |
| :--- | :--- |
| Verificar si `mariadb` y `mysql` son el mismo proceso | `systemctl status mariadb mysql` |
| Iniciar MariaDB en modo recuperación | `sudo mysqld_safe --skip-grant-tables --skip-networking &` |
| Cambiar `root` a autenticación por contraseña | `ALTER USER 'root'@'localhost' IDENTIFIED BY 'clave';` |
| Cambiar `root` a autenticación por socket Unix | `ALTER USER 'root'@'localhost' IDENTIFIED VIA unix_socket;` |
| Reemplazar caracteres corruptos en un dump SQL | `sed 's/?/;/g' backup.sql > /tmp/backup_fixed.sql` |
| Restaurar un dump `.sql` en una base específica | `mariadb -u root -p main < /tmp/backup_fixed.sql` |
| Ejecutar una consulta puntual desde Bash | `sudo mysql -uroot -e "USE main; SHOW TABLES;"` |