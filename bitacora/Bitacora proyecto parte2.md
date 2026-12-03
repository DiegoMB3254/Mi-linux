# Bitácora — Proyecto Parte 2: Espacio de Usuario y Dispositivos
**Equipo:** Equipo 01 (`milinux-01`)

---

## Actividad 1: Compilar BusyBox (Evidencia E1)

* **P1. ¿Cuánto pesa el archivo `busybox` y cuántos enlaces simbólicos creó la instalación? Compare con el tamaño de su `init` de la Parte 1.**
  * *Respuesta:* El binario estático `busybox` pesa **2.3 MB** (`2332032` bytes), mientras que el `init` estático de la Parte 1 pesaba **742 KB** (aproximadamente tres veces menos, ya que `init` solo contenía un programa mínimo en C y BusyBox empaqueta cientos de utilidades completas). La instalación creó **402 enlaces simbólicos**.
* **P2. ¿A dónde apunta `rootfs/bin/ls`? Explique cómo un solo programa puede comportarse como `ls`, `cp` y `mount`.**
  * *Respuesta:* `rootfs/bin/ls` es un enlace simbólico que apunta a `busybox`. BusyBox es un ejecutable multipropósito (*multicall*): al ejecutarse, inspecciona `argv[0]` (el nombre del comando con el que fue invocado) y despacha internamente la función (*applet*) correspondiente a `ls`, `cp` o `mount`.

---

## Actividad 2: Jerarquía y Script `/init` (Evidencia E2)

### Script `/init` comentado
```sh
#!/bin/sh
# Indica al kernel que este script debe interpretarse con el shell /bin/sh de BusyBox
export PATH=/sbin:/usr/sbin:/bin:/usr/bin
# Define las rutas de búsqueda de ejecutables, ya que el kernel no entrega un PATH
mount -t proc     proc     /proc
# Monta el sistema de archivos virtual proc para exponer procesos y estado del kernel
mount -t sysfs    sysfs    /sys
# Monta sysfs para exponer la jerarquía de dispositivos, buses y controladores
mount -t devtmpfs devtmpfs /dev
# Monta devtmpfs para que el kernel cree automáticamente los nodos de dispositivo
hostname milinux-01
# Asigna el nombre de red/equipo milinux-01 al sistema
echo
echo "=== Mi Linux 01: espacio de usuario con BusyBox ==="
# Imprime el banner de bienvenida del sistema de usuario
echo "Kernel: $(uname -r)   Procesos: $(ls -d /proc/[0-9]* | wc -l)"
# Muestra la versión del kernel en ejecución y cuenta los procesos activos en /proc
echo
exec setsid cttyhack sh
# Reemplaza el script actual por una sesión de shell interactiva conectada a ttyS0 heredando el PID 1
```

* **P3. Explique para qué sirve cada carpeta creada en 2.1. ¿Cuáles de ellas estarán vacías en el archivo `rootfs.cpio.gz` y se llenarán solo al arrancar?**
  * *Respuesta:*
    * `/dev`: contiene los archivos especiales de dispositivo para interactuar con el hardware.
    * `/proc`: punto de montaje virtual para consultar información de procesos y métricas del kernel.
    * `/sys`: punto de montaje virtual que expone el modelo de dispositivos y controladores del kernel.
    * `/etc`: almacena archivos de configuración del sistema.
    * `/tmp`: directorio para archivos temporales en memoria.
    * `/root`: directorio personal del usuario administrador (`root`).
    * En `rootfs.cpio.gz` quedan vacías `proc`, `sys`, `tmp` y `root` (y `/dev` solo contiene `console` creado a mano), poblándose dinámicamente al arrancar y montar los sistemas de archivos virtuales.
* **P4. ¿Por qué el script usa `exec` en la última línea? Prediga qué PID tendrá la terminal.**
  * *Respuesta:* `exec` reemplaza la imagen del proceso del script `/init` por el nuevo programa (`setsid cttyhack sh`) sin hacer `fork()`, conservando el mismo identificador de proceso. Por tanto, la terminal tendrá **PID 1**.

---

## Actividad 3: Arrancar y Comprobar PID 1 (Evidencia E3)

* **P5. ¿Qué PID muestra `echo $$`? ¿Coincide con su predicción de P4? ¿Qué procesos aparecen en `ps` y cuáles tienen el nombre entre corchetes?**
  * *Respuesta:* `echo $$` muestra **1**, coincidiendo con la predicción de P4. En `ps` aparecen los procesos de espacio de usuario (`sh` con PID 1 y `ps`) junto con hilos internos del kernel entre corchetes `[...]` (como `[kthreadd]`, `[kworker/...]`, `[kswapd0]`), que se ejecutan en espacio de kernel sin memoria virtual de usuario propia.
* **P6. ¿Qué mensaje apareció al escribir `exit`? Relácionelo con la Actividad 5 de la Parte 1.**
  * *Respuesta:* Apareció el mensaje `Kernel panic - not syncing: Attempted to kill init!`. Al igual que en la Actividad 5 de la Parte 1, el kernel exige que el proceso PID 1 permanezca vivo; cuando el shell que ocupa el PID 1 finaliza, el sistema se detiene con un *kernel panic*.
* **P7. Copie la salida de `mount` e identifique los tres sistemas de archivos que montó su script.**
  * *Respuesta:*
    ```text
    rootfs on / type rootfs (rw,size=107024k,nr_inodes=26756)
    proc on /proc type proc (rw,relatime)
    sysfs on /sys type sysfs (rw,relatime)
    devtmpfs on /dev type devtmpfs (rw,relatime,size=107024k,nr_inodes=26756,mode=755)
    ```
    Los tres sistemas de archivos montados por `/init` son `proc` en `/proc`, `sysfs` en `/sys` y `devtmpfs` en `/dev`.

---

## Actividad 4: Explorar `/proc` y `/sys` (Evidencia E4)

* **P8. ¿Qué mostró `ps` después de `umount /proc`? Explique de dónde obtiene `ps` la información de los procesos.**
  * *Respuesta:* Mostró únicamente la cabecera (`PID USER TIME COMMAND`) sin ningún proceso listado. `ps` no consulta directamente una tabla interna, sino que recorre las carpetas numéricas (`/proc/<pid>/`) y lee archivos como `stat` o `status` dentro de `/proc`.
* **P9. En `/proc/1/status`, identifique `Name`, `State`, `PPid` y `VmRSS`. ¿Qué programa es el PID 1 ahora y cuánta memoria física usa?**
  * *Respuesta:* `Name` corresponde a `sh`, `State` indica el estado de ejecución (`S (sleeping)` mientras espera comandos), `PPid` es `0` y `VmRSS` indica la memoria RAM física residente ocupada por el proceso (alrededor de unos cientos de kB). El PID 1 actual es el shell `sh` de BusyBox.
* **P10. `ls -l /proc/meminfo` muestra tamaño 0, pero `cat` muestra contenido. Explique por qué.**
  * *Respuesta:* Porque `/proc/meminfo` es un archivo virtual que no ocupa espacio en disco; el kernel genera su contenido al vuelo en memoria justo en el momento en que un proceso realiza la llamada al sistema `read()` (como al ejecutar `cat`).
* **P11. Compare `MemTotal` de `/proc/meminfo` con los 256 MB que le dio a QEMU. ¿Por qué no son iguales?**
  * *Respuesta:* `MemTotal` reporta **220560 kB** (~215.4 MB) frente a los 256 MB (`262144 kB`) asignados a QEMU. La diferencia (~40.6 MB) corresponde a la memoria reservada por el firmware/BIOS, tablas de páginas y el propio código y estructuras estáticas del kernel cargadas durante el arranque.
* **P12. ¿Qué interfaces de red y qué dispositivos de bloque aparecen en `/sys`? ¿Quién los creó, si usted no instaló nada?**
  * *Respuesta:* En `/sys/class/net` aparecen `eth0`, `lo` y `sit0`; en `/sys/block` aparecen `loop0`–`loop7` y `sr0`. Fueron creados dinámicamente por el kernel y expuestos mediante `sysfs` al inicializar sus subsistemas internos y detectar los dispositivos virtuales emulados por QEMU.

---

## Actividad 5: Archivos de Dispositivo: `mknod` frente a `devtmpfs` (Evidencia E4)

* **P13. ¿Cuántos archivos había en `/dev` con `devtmpfs` y cuántos quedaron al desmontarlo? ¿De dónde salió el que quedó?**
  * *Respuesta:* Con `devtmpfs` montado había **111** entradas en `/dev`. Al desmontarlo con `umount -l /dev`, quedó **1** solo archivo (`console`), el cual provenía del sistema de archivos raíz base (`initramfs`) donde fue creado manualmente con `mknod` en la Actividad 2.1.
* **P14. `/dev/mi_consola` no se llama `console`, pero el texto apareció en la pantalla. Explique qué identifica realmente a un dispositivo.**
  * *Respuesta:* En Unix/Linux el nombre del archivo en `/dev` es solo una etiqueta para humanos; el kernel identifica al controlador y al dispositivo mediante su **tipo** (`c` de carácter), su **número mayor** (`5`, controlador de consola/TTY) y su **número menor** (`1`, dispositivo específico).
* **P15. Compare crear dispositivos con `mknod` y usar `devtmpfs`. ¿Qué problema tendría un sistema con cientos de dispositivos si los creara a mano?**
  * *Respuesta:* `mknod` requiere crear nodos estáticos manualmente con sus números mayor y menor exactos, mientras que `devtmpfs` puebla `/dev` automáticamente según el hardware real detectado por el kernel. En un sistema con cientos de dispositivos o hardware dinámico (USB, discos, redes), crearlos a mano sería inmanejable, propenso a errores de numeración y no reflejaría dispositivos conectados o desconectados en caliente.

---

## Actividad 6: Entrada/Salida e Interrupciones (Evidencia E5)

* **P16. ¿Cuánto aumentó el contador de `ttyS0` al presionar teclas? ¿En qué línea IRQ está? Explique qué hace el kernel en cada interrupción.**
  * *Respuesta:* `ttyS0` está asociado a la línea **IRQ 4** (`IO-APIC 4-edge`), partiendo de **2767** interrupciones antes de teclear y subiendo a **[COMPLETAR CON TU SEGUNDO VALOR]** tras presionar y borrar teclas (aproximadamente 2 interrupciones por cada pulsación: recepción del byte y eco en pantalla). En cada interrupción, el controlador avisa a la CPU, esta suspende brevemente su ejecución actual, guarda el contexto y ejecuta la rutina de atención (*ISR*) del controlador serial `8250/16550` para leer el byte del puerto y entregarlo al buffer de la terminal.
* **P17. ¿Qué velocidad reportó el primer `dd`? ¿Por qué es tan alta, si no hay disco involucrado?**
  * *Respuesta:* Reportó **8.3 GB/s** (200 MB copiados en 0.0235 s). Es tan alta porque no interviene ningún dispositivo físico lento ni controladora de disco: `/dev/zero` genera bytes de ceros directamente desde el kernel en CPU/RAM y `/dev/null` los descarta inmediatamente sin escribir nada.
* **P18. `/tmp` no tiene disco detrás. ¿Dónde se guardaron los 20 MB del segundo `dd`? Use `MemFree` para justificarlo.**
  * *Respuesta:* Se almacenaron directamente en la memoria RAM (dentro del `rootfs`/`tmpfs` en memoria). Se comprueba observando `MemFree` en `/proc/meminfo`, que descendió a **183780 kB** (unos 20 MB menos respecto a la memoria libre previa antes de crear `/tmp/archivo`) y se recupera al ejecutar `rm /tmp/archivo`.

---

## Trabajo Autónomo

### 1. Árbol de directorios de `rootfs`
```text
rootfs
├── bin        # Enlaces simbólicos a BusyBox para comandos esenciales de usuario (sh, ls, cp, mount...)
├── dev        # Punto de montaje de devtmpfs y nodos de dispositivos (console)
├── etc        # Archivos de configuración del sistema operativo
├── proc       # Punto de montaje virtual de procfs (procesos y estado del kernel)
├── root       # Directorio personal (home) del usuario administrador root
├── sbin       # Enlaces simbólicos a BusyBox para utilidades de administración del sistema
├── sys        # Punto de montaje virtual de sysfs (modelo de dispositivos y controladores)
├── tmp        # Directorio temporal en memoria RAM
└── usr        # Jerarquía secundaria de binarios (/usr/bin y /usr/sbin) apuntando a BusyBox
```

### 2. Tabla comparativa de montajes en `/init`
| Sistema de archivos | Punto de montaje | Qué información expone | Comando afectado en la práctica |
| :--- | :--- | :--- | :--- |
| **`proc`** | `/proc` | Estado de los procesos activos, memoria (`meminfo`), CPU (`cpuinfo`) e interrupciones (`interrupts`). | `ps` dejó de listar procesos al desmontar `/proc` y volvió a funcionar al montarlo. |
| **`sysfs`** | `/sys` | Estructura interna del modelo de dispositivos, clases (`net`, `block`) y buses del kernel. | Inspección de interfaces y bloques en `/sys/class/net/eth0/address` y `/sys/block`. |
| **`devtmpfs`** | `/dev` | Nodos de dispositivos de carácter y bloque detectados automáticamente por el kernel. | `ls /dev` bajó de 111 entradas a 1 (`console`) al desmontarlo con `umount -l /dev`. |