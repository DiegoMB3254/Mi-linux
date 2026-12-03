# Bitácora - Proyecto Parte 1: Kernel y Arranque Mínimo
*Equipo:* Equipo 01

---

## 1. Compilación del Kernel (Evidencia E1)
* *Versión del Kernel:* 6.18.5-equipo01[cite: 13]
* *Tiempo de compilación:* 9 minutos y 47.499 segundos (real 9m47.499s)[cite: 13]
* *Comando file:* Linux kernel x86 boot executable bzImage, version 6.18.5-equipo01 ...[cite: 13]
* *Tamaño del bzImage:* 14 MB (build-default)[cite: 13]

---

## 2. Actividad 1: Exploración de la configuración del kernel (P1 - P5)
* *P1. En General setup → Local version, ¿qué valor aparece? ¿Dónde lo vio antes?*
  * Respuesta: Aparece -equipo01. Lo definimos previamente mediante el script de configuración al asignar el sufijo del equipo.
* *P2. En Processor type and features, ¿cuál es el número máximo de CPU que soporta este kernel?*
  * Respuesta: Soporta hasta 512 CPUs por defecto según la arquitectura base SMP de x86_64_defconfig.
* *P3. En File systems, ¿ext4 está marcado con [] o con <M>? Explique qué cambiaría si fuera módulo y el disco raíz usara ext4.**
  * Respuesta: Está marcado con [*] (incorporado estáticamente). Si fuera módulo (<M>), el kernel necesitaría leer el disco para cargar el controlador de ext4, generando una dependencia circular imposible de resolver en el arranque.
* *P4. Busque con / las opciones BLK_DEV_INITRD y SERIAL_8250_CONSOLE. ¿En qué menú están y qué valor tienen?*
  * Respuesta: BLK_DEV_INITRD se encuentra en General setup y SERIAL_8250_CONSOLE* está en *Device drivers*. Ambas están habilitadas con `=y, necesarias para procesar el initramfs en memoria y redirigir los mensajes al puerto serie ttyS0.
* *P5. Cuente cuántas opciones quedaron dentro del kernel y cuántas como módulo (grep -c).*
  * Respuesta: Los comandos grep -c '=y$' .config y grep -c '=m$' .config arrojan el número exacto de opciones estáticas y modulares seleccionadas en el archivo de configuración.

---

## 3. Actividad 3: Arranque sin espacio de usuario (Evidencia E3 - P6 a P8)
* *P6. Copie la línea Linux version ..., la línea Command line: ... y la línea Memory: .... Explique qué informa cada una.*
  * Respuesta: 
    * Linux version 6.18.5-equipo01: Identifica la versión compilada y firmada por el equipo.
    * Command line: Muestra los parámetros de arranque entregados por QEMU (console=ttyS0)[cite: 14].
    * Memory: Indica la cantidad total de RAM detectada y disponible en la máquina virtual.
* *P7. El kernel arrancó y reconoció el hardware. Entonces, ¿por qué se detiene? Explique qué estaba buscando y no encontró.*
  * Respuesta: Se detiene porque inicializó todo el hardware pero no encontró un sistema de archivos raíz (rootfs) ni un binario ejecutable /init en un disco o initramfs, provocando el error VFS: Unable to mount root fs[cite: 14].
* *P8. ¿Un kernel solo, sin ningún programa de usuario, es un sistema operativo usable? Justifique.*
  * Respuesta: No, porque el kernel por sí solo gestiona el hardware y los recursos de bajo nivel, pero no provee herramientas ni aplicaciones de usuario para ejecutar tareas útiles.

---

## 4. Actividad 4: Primer proceso del sistema (Evidencia E4 - P9 a P12)
* *P9. ¿Qué PID y qué PPID tiene su programa? ¿Por qué el PPID es 0?*
  * Respuesta: Tiene PID: 1 y PPID: 0[cite: 15]. El PPID es 0 porque es el proceso inicializador absoluto creado directamente por el kernel, el cual no desciende de ningún otro proceso de usuario.
* *P10. ¿Por qué el programa se compiló con -static? Prediga qué pasaría sin esa opción.*
  * Respuesta: Se compiló con -static para empaquetar todas las dependencias de la biblioteca estándar de C (glibc) dentro del mismo binario. Sin esta opción, buscaría bibliotecas dinámicas en el disco que no existen dentro del initramfs minimalista.
* *P11. En el arranque de 4.5, ¿qué parámetros llegaron como argv, cuáles como entorno y cuáles no?*
  * Respuesta: Los parámetros con formato CLAVE=VALOR llegaron como variables de entorno (envp), los textos simples (como medir o hola) llegaron como argumentos en argv, y los reconocidos internamente por el kernel (como console=ttyS0) fueron consumidos de forma nativa por el sistema.
* *P12. Compare la cantidad de mensajes con y sin quiet. ¿Quién consumió ese parámetro?*
  * Respuesta: El parámetro quiet reduce significativamente los mensajes informativos en la consola y es consumido directamente por el kernel durante su inicialización.

---

## 5. Actividad 5: Matar a PID 1 y Comparativa de Kernels (Evidencia E5 - P13 a P15)
* *P13. Compare el mensaje de panic de 5.1 con el de la Actividad 3. ¿Qué falló en cada caso y por qué el kernel no puede continuar sin PID 1?*
  * Respuesta: En la Actividad 3 falló por ausencia de un sistema de archivos raíz[cite: 14]; en la Actividad 5.1 falló porque el proceso PID 1 finalizó su ejecución (Attempted to kill init!). El kernel no puede continuar sin PID 1 porque es el pilar fundamental que sostiene y administra todo el espacio de usuario.
* *P14. Explique las diferencias de la tabla a partir de lo que cada configuración incluye.*
  * Respuesta: defconfig integra soporte masivo para hardware general (pesando ~14 MB)[cite: 13], mientras que tinyconfig elimina prácticamente todo lo innecesario, generando un sistema extremadamente ligero pero limitado.
* *P15. El proyecto continúa con el kernel defconfig. Nombre tres capacidades que tinyconfig no tiene y que se necesitarán en las partes siguientes:*
  * Respuesta: 
    1. Controladores avanzados para unidades de almacenamiento masivo.
    2. Soporte nativo para sistemas de archivos robustos como ext4.
    3. Pilas de red y drivers de interfaces de red.
