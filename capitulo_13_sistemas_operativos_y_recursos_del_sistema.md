# Parte 5: Infraestructura, Monitorización y Diagnóstico de Rendimiento

## Capítulo 13: Sistemas Operativos y Recursos del Sistema

Al gestionar un despliegue autogestionado de MongoDB, dispones de la flexibilidad de configurar los parámetros del kernel y del sistema operativo para adaptarlos a tus necesidades específicas. Sin embargo, esta flexibilidad también introduce variables adicionales y posibles cuellos de botella de rendimiento que deben considerarse cuidadosamente durante el proceso de ajuste.

Este capítulo es relevante principalmente para entornos autogestionados (*self-managed*), ya que MongoDB Atlas no permite el acceso directo al sistema operativo subyacente. En Atlas, la configuración se maneja automáticamente según el nivel de instancia (*cluster tier*) y las actualizaciones del sistema operativo se administran de forma automatizada para evitar problemas de rendimiento inesperados por cambios en el kernel o en el sistema. Además, Atlas puede escalar automáticamente la capacidad de cómputo y almacenamiento en respuesta a las variaciones en la carga de trabajo, una capacidad que exploraremos más adelante en el capítulo.

En este capítulo aprenderás a:

- Optimizar el rendimiento del sistema comprendiendo el impacto de las decisiones de infraestructura
- Ajustar las configuraciones del sistema operativo y del almacenamiento para mejorar la confiabilidad y el rendimiento (*throughput*)
- Identificar y resolver cuellos de botella de rendimiento tanto en entornos autogestionados como gestionados (Atlas)

---

### Sección 1: Requisitos técnicos

Este capítulo se centrará principalmente en Linux y en conceptos de alto nivel del sistema operativo. Para obtener detalles sobre sistemas operativos específicos y versiones de MongoDB, consulta la lista de verificación de operaciones en la documentación oficial ([https://www.mongodb.com/docs/manual/administration/production-checklist-operations/](https://www.mongodb.com/docs/manual/administration/production-checklist-operations/)) y las notas de producción ([https://www.mongodb.com/docs/manual/administration/production-notes/](https://www.mongodb.com/docs/manual/administration/production-notes/)).

Para monitorizar la utilización de los recursos del sistema en un solo servidor Linux, puedes emplear comandos como:
- `top` y `htop`: Para monitorizar la utilización de CPU y procesos.
- `vmstat`: Para memoria virtual, paginación y actividad del kernel.
- `iostat` e `iotop`: Para rendimiento, saturación y latencia de I/O de almacenamiento.
- `netstat`, `ss` e `ip`: Para estadísticas y conexiones de red.
- `dstat` y `sar`: Para recopilar, consolidar y visualizar métricas combinadas a lo largo del tiempo.

En despliegues autogestionados, puedes utilizar herramientas gráficas como Netdata, Prometheus + Grafana, Zabbix, Munin u Observium, además de soluciones APM comerciales (Datadog, Dynatrace, New Relic, etc.). En MongoDB Atlas, la monitorización integrada proporciona métricas históricas y en tiempo real combinando el estado del sistema con métricas internas de la base de datos.

---

### Sección 2: Gestión de recursos para un rendimiento óptimo

El rendimiento de un sistema suele estar delimitado por el agotamiento de uno o varios recursos clave: ciclos de CPU, memoria RAM, operaciones de almacenamiento o ancho de banda de red. Para optimizar el rendimiento, debemos aumentar la disponibilidad del recurso limitante o reducir su consumo.

#### Utilización de CPU

Cuando la CPU del nodo primario de MongoDB se convierte en el cuello de botella:
1. **Escalado vertical:** Migra a instancias con mayor cantidad de núcleos y frecuencias de reloj más altas.
2. **Escalado horizontal:** Si ya has alcanzado el límite práctico del escalado vertical en un replica set, es momento de fragmentar (*sharding*) para distribuir la carga de CPU entre múltiples nodos (visto en el Capítulo 6).
3. **Optimización de consultas:** Reduce el consumo de CPU diseñando índices eficientes (evitando escaneos de colección `COLLSCAN` y ordenaciones en memoria `SORT`), simplificando agregaciones pesadas y optimizando el modelo de datos.

Por defecto, MongoDB está configurado para utilizar todos los núcleos de CPU disponibles en el sistema. El motor de almacenamiento WiredTiger aprovecha intensamente el paralelismo multinúcleo. Por ello, es **altamente recomendable ejecutar MongoDB en servidores dedicados**, evitando que otros procesos compitan por ciclos de CPU.

#### Gestión de memoria

La memoria de un servidor que ejecuta MongoDB se distribuye en componentes críticos bien definidos:

> **Figura 13.1:** Distribución de la memoria en un sistema que ejecuta el servidor MongoDB.

- **Binarios residentes y SO:** Espacio ocupado por el código del kernel de Linux y el binario ejecutable de `mongod`.
- **Estructuras estáticas de MongoDB:** Metadatos iniciales y estructuras fijas asignadas al arrancar el servidor.
- **Caché de WiredTiger:** Por defecto, utiliza el **50% de la RAM física menos 1 GB**. Mantiene páginas de datos e índices calientes en memoria para minimizar accesos a disco.
- **Memoria de trabajo dinámica (*Working memory*):** Búferes para manipulación de documentos BSON, etapas de ordenación (`$sort`), acumuladores de agregación (`$group`) y la memoria consumida por cada conexión activa de cliente.
- **Memoria "Libre" (Caché del sistema de archivos / Page Cache):** Memoria restante utilizada por el kernel del sistema operativo para almacenar en caché bloques de archivos de disco. Actúa como un segundo nivel de caché crucial para WiredTiger (donde los datos permanecen comprimidos).

#### Almacenamiento

El rendimiento de los dispositivos de almacenamiento físico (HDDs, SSDs SATA, SSDs NVMe y discos virtuales en la nube) está condicionado por factores estructurales:

- **Velocidad del bus de interfaz:** NVMe (PCIe) ofrece anchos de banda muy superiores frente a SATA.
- **Borrado antes de escribir (*Erase-before-write*) en SSDs:** Las memorias NAND flash requieren borrar un bloque antes de reescribir celdas. Mecanismos como **TRIM** y la recolección de basura (*garbage collection*) permiten al SO y al firmware limpiar bloques en segundo plano para evitar penalizaciones de latencia en escrituras sucesivas.
- **I/O secuencial frente a I/O aleatoria:** El acceso secuencial ofrece mayor rendimiento tanto en SSDs como en HDDs mecánicos.
- **Degradación por sobrellenado:** Los SSDs pierden rendimiento drásticamente cuando superan el 80-90% de capacidad al carecer de espacio libre para algoritmos de sobreaprovisionamiento (*over-provisioning*).

> [!TIP]
> **Separación de journal y archivos de datos en despliegues autogestionados:**
> Puedes ubicar los archivos del journal (escrituras secuenciales críticas de alta frecuencia) en un disco SSD NVMe dedicado ultrarrápido y los archivos de datos en otro volumen, eliminando la contención de I/O en cargas con alta tasa de escritura.

#### Red

Factores de red determinantes:
- **Latencia de red y distancia geográfica:** Mantén la base de datos y las aplicaciones en la misma zona o región de nube.
- **Pérdida de paquetes y congestión:** Provoca reintentos acumulativos y retrasos en la replicación (*replication lag*).
- **Resolución DNS lenta:** Puede ralentizar la reconexión durante elecciones de replica set.
- **Políticas de firewall restrictivas o inspección profunda de paquetes (DPI):** Añaden latencia innecesaria y pueden cortar conexiones inactivas de forma anómala.

---

### Sección 3: Configuración de sistemas para el rendimiento de MongoDB

#### Comprender la relación ideal de operaciones simultáneas por núcleo de CPU

El rendimiento óptimo se alcanza cuando el número de hilos concurrentes que ejecutan operaciones coincide con la capacidad de procesamiento paralelo de los núcleos del servidor:

> **Figura 13.2:** Efecto en la utilización de CPU y el rendimiento al incrementar el paralelismo.

En un procesador de 16 núcleos, el rendimiento suele alcanzar su punto máximo con una relación típica de **4 hilos/conexiones activas por núcleo** (aproximadamente 64 operaciones en paralelo). Enviar menos operaciones subutiliza el hardware; enviar demasiadas crea contención por cambios de contexto (*context switching*).

#### Buscar otros procesos con uso intensivo de CPU durante caídas de rendimiento

Utiliza `top`, `htop`, `pidstat` o `perf` para identificar procesos competidores en momentos de lentitud:

```text
top - 18:09:15 up 10 min, 1 user, load average: 1.01, 0.02, 0.00 
%Cpu(s): 87.0 us, 13.0 sy, 0.0 ni, 0.0 id, 0.0 wa, 0.0 hi, 0.0 si, 0.0 st 
MiB Mem : 31373.4 total, 30190.5 free, 428.5 used, 754.3 buff/cache 
MiB Swap: 0.0 total, 0.0 free, 0.0 used. 30616.0 avail Mem 

  PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND 
 1927 ubuntu     5 -15  531488 139020  70108 R  47.3   0.4   1:08.63 mongod 
 1910 ubuntu     5   0  500288  99191   6436 R  16.1   0.1   0:25.98 python 
    1 root      20   0  167004  11108   7464 S   6.0   0.0   0:01.06 systemd 
    4 root       0 -20       0      0      0 I   0.0   0.0   0:00.00 rcu_par_gp 
  589 root      20   0   82100   3204   2796 S   0.3   0.0   0:00.03 irqbalance 
 1968 ubuntu     5 -15    7148   3296   2448 R   0.3   0.0   0:00.04 top 
    2 root      20   0       0      0      0 S   0.0   0.0   0:00.00 kthreadd
```

En este ejemplo se aprecia que no hay CPU ociosa (`0.0 id`) y un proceso Python externo está consumiendo el 16,1% de la CPU, restando capacidad a `mongod`.

#### Seleccionar el sistema de archivos adecuado para tu aplicación

##### Extent File System (XFS)

**XFS es el sistema de archivos recomendado oficialmente por MongoDB para entornos de producción.** Ofrece un rendimiento superior con alta concurrencia de lectura/escritura, mejor gestión de archivos grandes y fragmentados, y maneja de forma óptima los vaciados de memoria masivos durante los puntos de control de WiredTiger, minimizando los bloqueos de I/O.

##### Fourth Extended Filesystem (ext4)

`ext4` es una opción secundaria sólida si tu distribución de Linux no soporta XFS.

##### Otros sistemas de archivos a evitar

- **NFS:** No recomendado por problemas de latencia, consistencia de bloqueo y desconexiones.
- **Btrfs:** Su diseño de copia en escritura (*Copy-on-Write* o CoW) produce amplificación severa de escrituras en disco.
- **ZFS:** Diseñado para flujos secuenciales grandes; en accesos aleatorios pequeños de MongoDB rinde por debajo de XFS.
- **CephFS:** Añade una capa distribuida redundante que compite con la propia replicación y sharding de MongoDB.

##### Deshabilitar atime (noatime) en el montaje del sistema de archivos

Por defecto, Linux actualiza la marca de tiempo de acceso (`atime`) cada vez que se lee un archivo, generando escrituras en disco durante operaciones de solo lectura. Deshabilítalo en `/etc/fstab`:

```text
/dev/sdX /path/to/mongodb_data xfs defaults,noatime 0 0
```

#### Evitar RAID con paridad

- **No usar RAID 5 ni RAID 6:** El cálculo de paridad degrada gravemente el rendimiento de escritura en bases de datos.
- **Opciones recomendadas (si se requiere RAID a nivel de hardware):** **RAID 10** (combinación de espejado y *striping*) o **RAID 0** (confiando la tolerancia a fallos a la replicación de MongoDB).

#### Ajustar la configuración de lectura anticipada (Readahead)

El mecanismo de *readahead* precarga bloques de disco contiguos en memoria. Para patrones de acceso aleatorio típicos de MongoDB, valores altos desperdician memoria y ancho de banda.
- **Recomendación:** Configurar un valor de readahead de **32 bloques (16 KB)** o probar entre 16 y 64 bloques. Evitar valores superiores a 256.

#### Modificar la configuración de la caché del sistema de archivos (Dirty Pages)

El kernel de Linux acumula páginas modificadas ("sucias") en memoria antes de volcarlas a disco.
- **`vm.dirty_background_ratio`:** Porcentaje de memoria a partir del cual el kernel inicia el vaciado en segundo plano (por defecto suele ser 10%). Conviene reducirlo a **5-7%** para forzar vaciados más continuos y pequeños, evitando picos de I/O.
- **`vm.dirty_ratio`:** Porcentaje de memoria en el que los procesos que intentan escribir se bloquean hasta que se libere espacio (por defecto 20-30%). Se recomienda reducirlo a **15-18%**.

Diagnóstico de memoria sucia:

```bash
cat /proc/meminfo | grep -E "Dirty|Mem"
```

Ejemplo de salida:

```text
MemTotal: 32126312 kB 
MemFree: 3067873 kB 
MemAvailable: 3134261 kB 
Dirty: 6425262 kB
```

Monitorización de procesos bloqueados en I/O:

```bash
dstat -c --top-io
```

Ajuste en caliente mediante `sysctl`:

```bash
sudo sysctl -w vm.dirty_background_ratio=7
sudo sysctl -w vm.dirty_ratio=18
```

Para que persistan tras el reinicio, añade estas variables en `/etc/sysctl.conf`.

#### Comprobar el estado de los discos SSD

Verifica regularmente los datos **SMART** (`smartctl`), la tasa de desgaste de celdas (*wear leveling*), bloques reasignados y revisa logs del sistema (`dmesg`, `journalctl`, `/var/log/syslog`) en busca de advertencias de I/O del controlador de almacenamiento.

#### Evitar el doble cifrado y la doble compresión

Si MongoDB ya comprime y cifra los datos en la base de datos (con Snappy/zstd y cifrado nativo de WiredTiger), habilitar compresión o cifrado adicional en el controlador de almacenamiento o en el sistema de archivos genera sobrecarga de CPU sin aportar reducción de espacio adicional.

#### Asegurarse de que el uso de memoria residente se mantenga por debajo del 80%

Mantener la memoria residente por debajo del 80% evita que el sistema operativo intercambie páginas a disco (*swap*), que se produzcan pausas graves de I/O o que el proceso `mongod` sea terminado abruptamente por el **OOM Killer** (*Out of Memory*).

> [!TIP]
> **Aislamiento de cargas de trabajo (*Workload Isolation*):**
> Utiliza **nodos secundarios dedicados a analítica** (con tags de replica set o nodos dedicados en Atlas) para aislar consultas analíticas pesadas o reportes de BI, evitando que compitan por la memoria RAM con las operaciones transaccionales del nodo primario.

#### Buenas prácticas de red y parámetros del kernel

1. **`somaxconn` (`net.core.somaxconn`):** Incrementa el tamaño de la cola de conexiones pendientes en sockets TCP para absorber ráfagas de tráfico.
2. **`tcp_max_syn_backlog`:** Aumenta la cola de paquetes SYN pendientes durante el *handshake*.
3. **`tcp_syncookies`:** Habilitado para mitigar ataques de inundación SYN.
4. **`tcp_fin_timeout`:** Reduce el tiempo que un socket permanece en estado `TIME_WAIT` tras cerrarse, acelerando la liberación de recursos.

---

### Sección 4: Uso de escalado automático para el rendimiento en Atlas

MongoDB Atlas proporciona capacidades de **auto-escalado dinámico** para optimizar el rendimiento y controlar costes:

- **Escalado automático del nivel de clúster (*Cluster-tier auto-scaling*):** Escala automáticamente la capacidad de cómputo (CPU y RAM) subiendo o bajando de nivel (p. ej., de M20 a M40 durante picos y reduciendo tras finalizar el tráfico).
- **Escalado automático de almacenamiento (*Storage auto-scaling*):** Incrementa automáticamente el espacio en disco a medida que los datos crecen para evitar fallos por falta de espacio (solo escala hacia arriba).
- **Gestión proactiva:** Permite absorber ráfagas imprevistas de tráfico sin tiempo de inactividad mientras se configuran alertas personalizadas para auditar los eventos de escalado.

---

### Sección 5: Resumen

El rendimiento de un despliegue de MongoDB está profundamente ligado a las características de la infraestructura subyacente y a la configuración del sistema operativo. En entornos autogestionados, elegir el sistema de archivos adecuado (**XFS** con opción `noatime`), ajustar los parámetros de memoria sucia del kernel (`vm.dirty_background_ratio`), dimensionar la relación de hilos por núcleo de CPU y monitorizar el estado de los SSDs previene cuellos de botella severos.

Por su parte, entornos gestionados como MongoDB Atlas eliminan gran parte de esta complejidad operativa mediante el aprovisionamiento automatizado, la optimización por capas y el escalado automático de cómputo y almacenamiento.

En el próximo capítulo, profundizaremos en la **monitorización y la observabilidad**, aprendiendo a rastrear métricas clave de MongoDB, interpretar señales de alerta temprana e integrar herramientas de supervisión avanzadas para mantener despliegues de alto rendimiento.
