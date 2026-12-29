# sadServers: Kihei

La pila de almacenamiento tradicional de linux (sin LVM) se organiza en 4 capas.

1. Block device: interfaz expuesta en /dev/ (/dev/sda, sdb, nvme1n1) que representa un medio de almacenamiento con acceso aleatorio por bloques de tamaño fijo.

2. Partición: División lógica del espacio de direcciones de bloque (LBA) de un único dispositivo físico en segmentos contiguos e independientes (/dev/nvme0n1p1).

3. filesystem: Estructura de datos escrita sobre el dispositivo de bloque (como ext4 o xfs) que organiza los bloques crudos en superbloques, tablas de inodos, directorios y bloques de datos. Se inicializa con mkfs.

4. Punto de montaje: Operación del kernel (mount) que vincula la raíz de un sistema de archivos a un directorio existente dentro del árbol único de directorios de Linux (punto de montaje).

El problema es que las particiones clásicas requieren sectores contiguos dentro de un mismo disco físico. No pueden abarcar múltiples discos ni expandirse libremente si existe otra partición ocupando los sectores adyacentes.

LVM introduce una capa de virtualización de almacenamiento entre los blocks devices y el filesystem. Internamente opera sobre el subsistema Device Mapper del kernel, que intercepta las operaciones de I/O y traduce direcciones de bloques lógicos a direcciones de bloques físicos.

Se compone de 3 niveles jerárquicos: 

1. PV (physical volume): Un dispositivo de bloque físico (disco completo o partición) al que se le escribe una cabecera de metadatos LVM. El espacio utilizable del PV se divide en unidades de asignación de tamaño fijo llamadas PE (Physical Extents), de 4 MiB por defecto.

2. VG (volume group): Capa de agregación que agrupa uno o más PVs en un único espacio de almacenamiento unificado. La capacidad del VG equivale a la suma de los PEs de todos los PVs que lo integran.

3. LV (logical volume): Dispositivo de bloque virtual creado a partir de un VG y expuesto por el kernel en /dev/mapper/<vg>-<lv> (con enlace simbólico en /dev/<vg>/<lv>). Un LV está formado por LE (Logical Extents) que el Device Mapper mapea a PEs de cualquier PV del grupo, sin requerir contigüidad física ni pertenencia al mismo disco.

comandos 

lsblk: muestra en forma de arbol todos los dispositivos de bloque (discos, particiones, volumenes LVM) y sus puntos de montaje. -f (muestra el tipo de filesystem y UUID).

df: muestra el espacio total, usado y disponible de los sistemas de archivos montados. -h (tamaños en formato legible como M o G), -T (muestra el tipo de filesystem).

du: calcula el espacio ocupado en disco por archivos y directorios. -s (summary, muestra solo el total de la ruta), -h (formato legible).

pvs / vgs / lvs: muestran el estado, tamaño y espacio libre de los Physical Volumes, Volume Groups y Logical Volumes de LVM.

pvcreate: inicializa un disco o particion como Physical Volume para que LVM pueda administrarlo.

vgcreate: crea un Volume Group agrupando uno o mas PVs (vgcreate nombre_vg /dev/disco1 /dev/disco2).

vgextend: agrega nuevos PVs a un Volume Group ya existente (vgextend nombre_vg /dev/disco_nuevo).

lvcreate: crea un Logical Volume a partir de un VG. -l 100%FREE (usa todo el espacio libre disponible), -n (especifica el nombre del LV).

lvextend: expande el tamaño de un Logical Volume existente. -l +100%FREE (suma todo el espacio libre del VG al LV).

mkfs.ext4: crea un sistema de archivos ext4 sobre un dispositivo de bloque o Logical Volume.

resize2fs: expande las estructuras internas de un filesystem ext4 para aprovechar el nuevo espacio despues de agrandar un LV.

mount: vincula un sistema de archivos a un directorio (punto de montaje) dentro del arbol de Linux (mount /dev/vg/lv /ruta).