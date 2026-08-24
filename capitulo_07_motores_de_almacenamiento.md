# Parte 2: Arquitectura Distribuida y Alta Disponibilidad

## Capítulo 7: Motores de Almacenamiento

Como vimos en el **Capítulo 1: Sistemas y Arquitectura de MongoDB**, WiredTiger es un componente dentro del servidor de MongoDB y el motor de almacenamiento más común para esta base de datos. Los motores de almacenamiento actúan como la interfaz entre la estructura lógica de los datos (tal como la ven los usuarios, las aplicaciones y las capas superiores de la base de datos) y el almacenamiento físico de esos datos. Como tales, son un factor crítico al diagnosticar y resolver problemas de rendimiento. Este capítulo tiene como objetivo equiparte con una comprensión de alto nivel del motor de almacenamiento WiredTiger, permitiéndote tomar decisiones fundamentadas sobre su configuración. Al final de este capítulo, tendrás un sólido dominio del funcionamiento interno de WiredTiger relacionado con el rendimiento y el conocimiento necesario para ajustarlo en busca de la máxima eficiencia.

Los temas cubiertos en este capítulo incluyen los siguientes:

- Una visión general de los motores de almacenamiento y su función en MongoDB
- La arquitectura de WiredTiger, incluido su formato de almacenamiento, control de concurrencia y estrategias de almacenamiento en caché
- Cómo gestiona WiredTiger su caché, garantiza la durabilidad de los datos y maneja la recuperación tras fallos inesperados
- Los algoritmos de compresión admitidos por WiredTiger y los compromisos entre la eficiencia de compresión y el uso de recursos
- Opciones clave de configuración para WiredTiger y cómo ajustarlas para tu carga de trabajo y configuración de hardware específicas

---

### Sección 1: Explorando los motores de almacenamiento

Los diferentes motores de almacenamiento emplean diversas estructuras de datos, algoritmos y técnicas para optimizar el rendimiento, la escalabilidad, la confiabilidad y otras características del sistema de base de datos.

Algunos tipos comunes de motores de almacenamiento incluyen los siguientes:

- **Motor de almacenamiento orientado a filas (*Row-oriented*):** Estos motores almacenan datos en filas, donde cada fila representa un registro y contiene múltiples columnas o campos.
- **Motor de almacenamiento orientado a columnas (*Column-oriented*):** Estos motores almacenan datos en columnas, donde cada columna representa un campo y contiene valores de múltiples filas.
- **Motor de almacenamiento clave-valor (*Key-value*):** Estos motores almacenan datos como colecciones de pares clave-valor, donde cada clave única está asociada con un único valor correspondiente. La aplicación puede acceder a un valor utilizando su clave. Por ejemplo, una clave podría ser una cadena o un ID de usuario, y el valor podría ser una estructura de datos anidada compleja.

WiredTiger es un motor de almacenamiento clave-valor que se puede configurar para almacenar datos en filas o columnas. Otros ejemplos populares de motores de almacenamiento de bases de datos son InnoDB, MyISAM y RocksDB. La elección del motor de almacenamiento puede afectar significativamente el rendimiento, la escalabilidad y la funcionalidad de un sistema de base de datos. Los diferentes motores de almacenamiento están optimizados para diferentes cargas de trabajo y casos de uso, y pueden ofrecer compromisos entre varios factores, como el rendimiento de lectura/escritura, la compresión de datos, el soporte de transacciones y la consistencia de los datos.

Por ejemplo, InnoDB es actualmente el motor de almacenamiento predeterminado para MySQL. Proporciona características como transacciones, bloqueo a nivel de fila (*row-level locking*) y soporte de claves foráneas. MyISAM, un motor de almacenamiento más antiguo, es conocido por su simplicidad y velocidad para operaciones con alta densidad de lectura, pero no admite transacciones ni bloqueo a nivel de fila.

En teoría, WiredTiger podría utilizarse como motor de almacenamiento para otras bases de datos, y MongoDB podría utilizar otros motores de almacenamiento. MongoDB ha definido una API de motor de almacenamiento que permite a los desarrolladores implementar adaptadores para otros motores de almacenamiento. Por ejemplo, MongoRocks es un módulo de motor de almacenamiento RocksDB para MongoDB.

Una base de datos específica podría utilizar solo un subconjunto de las características de un motor de almacenamiento y permitir a los usuarios configurar un subconjunto de sus parámetros de configuración. Por ejemplo, al momento de escribir este libro, MongoDB no utiliza características como el almacenamiento en columnas de WiredTiger ni estructuras de datos como los árboles de fusión estructurados por registros (*Log-Structured Merge-trees* o LSM). Esto se debe a que MongoDB no implementa actualmente características que utilicen estas capacidades, pero podría hacerlo en el futuro. Las opciones de configuración del servidor MongoDB admiten un subconjunto de las opciones de configuración de WiredTiger.

#### Visión general de WiredTiger

WiredTiger es el motor de almacenamiento predeterminado y más comúnmente utilizado para MongoDB. Ha estado disponible desde la versión 3.0 de MongoDB. Antes de eso, el motor de almacenamiento predeterminado para MongoDB era MMAPv1, que utilizaba archivos mapeados en memoria para gestionar los datos. Aunque MMAPv1 era funcional, tenía varias limitaciones.

La estructura de datos fundamental subyacente a WiredTiger es el **árbol B** (*B-tree*), que mantiene los datos ordenados y permite búsquedas, accesos secuenciales, inserciones y eliminaciones en tiempo logarítmico. Cada nodo en un árbol B puede contener múltiples claves (entradas de datos), donde la cantidad de claves que un nodo puede contener está determinada por el grado u orden del árbol. La búsqueda de una clave en un árbol B implica navegar desde la raíz hasta una hoja, siguiendo los punteros que representan rangos de claves. Esto es eficiente porque la altura del árbol es logarítmica en relación con el número de claves. En comparación con los árboles de búsqueda binaria, los árboles B son menos profundos porque permiten más de dos hijos por nodo. Esto reduce la cantidad de accesos al disco necesarios al recorrer el árbol, lo cual es crucial para las bases de datos donde las operaciones de I/O son costosas.

> **Figura 7.1:** El árbol B de WiredTiger.

Cada nodo del árbol B contiene claves y valores. Los nodos hoja almacenan los datos reales, mientras que los nodos internos guían el proceso de búsqueda a través del árbol. El componente básico fundamental de WiredTiger es el par clave-valor. Múltiples pares clave-valor se pueden combinar en páginas, y cada dato está asociado con una clave única, lo que permite una recuperación y actualizaciones eficientes. Las claves internas se denominan identificadores de registro (**record IDs**).

> [!NOTE]
> **Páginas en el kernel de Linux frente al motor de almacenamiento WiredTiger:**
> El concepto de páginas existe tanto en el kernel de Linux como en el motor de almacenamiento WiredTiger. Aunque el término "página" se utiliza en ambos contextos, representa conceptos distintos en cada uno. Una página en el kernel de Linux es la unidad fundamental de gestión de memoria virtual del sistema operativo (habitualmente de 4 KB), mientras que una página en WiredTiger es la unidad de I/O y estructura de datos en disco y caché.

Por ejemplo, al intentar recuperar un documento con un campo indexado específico, como `_id`, primero se busca en el árbol B del índice utilizando la clave `_id` para obtener el valor del record ID. Luego, este record ID se utiliza como clave para buscar en la colección y devolver el valor, que corresponde a un documento de MongoDB.

WiredTiger emplea el **control de concurrencia multiversión (MVCC)** para gestionar el acceso concurrente a los datos en árboles B y páginas. Esto permite que múltiples lectores y escritores operen simultáneamente, ofreciendo mayor concurrencia que los esquemas de bloqueo tradicionales.

Los datos se almacenan de forma persistente en archivos que contienen las estructuras de árbol B junto con los metadatos. Estos archivos pueden crecer dinámicamente según sea necesario. En el disco, encontrarás un archivo separado para cada índice y cada colección de MongoDB.

Otro conjunto de archivos de WiredTiger se utiliza para almacenar el **journal** (diario), que a menudo se denomina registro de escritura anticipada (*write-ahead log* o WAL) en otros sistemas de bases de datos. Cada operación que modifica la base de datos se escribe primero en el journal para garantizar la durabilidad de las escrituras en caso de que el servidor falle o se quede sin energía.

Cuando se accede por primera vez a una colección o índice, la raíz y la primera capa de nodos internos se cargan en la memoria caché. A medida que se producen las operaciones de lectura y escritura, la caché en memoria se va poblando con páginas bajo demanda. De forma predeterminada, la caché de WiredTiger utiliza el **50% de la memoria RAM disponible menos 1 GB**. Por ejemplo, en un sistema con un total de 8 GB de RAM, la caché de WiredTiger utilizaría 3,5 GB de RAM ($0.5 \times (8\text{ GB} - 1\text{ GB}) = 3.5\text{ GB}$).

La implementación actual no permite fijar (*pin*) documentos o colecciones explícitamente en la caché. La caché se comparte entre todas las bases de datos y colecciones de un servidor MongoDB. WiredTiger crea periódicamente **puntos de control (*checkpoints*)** coherentes que capturan una instantánea persistente de la base de datos en un momento específico en el tiempo.

WiredTiger admite transacciones totalmente ACID, lo que garantiza la consistencia y la integridad de los datos incluso ante fallos. Las siguientes subsecciones unirán todos estos conceptos describiendo las operaciones de búsqueda, actualización e inserción.

##### Una operación de búsqueda (Lookup)

Cuando una aplicación ejecuta una consulta en la base de datos, se traduce en una o más operaciones de búsqueda en el motor de almacenamiento, cada una de las cuales realiza lo siguiente:

1. Suponiendo que estamos leyendo un documento identificado por un campo indexado, WiredTiger recorre el árbol B del índice desde la raíz hasta la hoja que contiene la clave.
2. Si alguna página no está en la caché, se carga desde el almacenamiento tanto en la caché del sistema de archivos del sistema operativo como en la caché de WiredTiger. Finalmente, WiredTiger encuentra el record ID correspondiente al campo indexado.
3. El record ID del paso anterior se utiliza para recorrer el árbol B de la colección.
4. Si alguna página no está en la caché, se carga desde el almacenamiento tanto en la caché del sistema de archivos del sistema operativo como en la caché de WiredTiger, donde se descifra y descomprime.
5. Cuando WiredTiger encuentra el record ID, devuelve el documento contenido en la página.

Esta operación garantiza que las páginas se utilicen desde la memoria si están en la caché y evita I/O innecesarias en el almacenamiento.

##### Una operación de actualización (Update)

Cuando la aplicación actualiza un documento, la base de datos traduce esto en una operación de actualización en el motor de almacenamiento:

1. El documento se lee en la caché como se describió en la sección anterior.
2. La página se marca como sucia (*dirty*), y los nuevos valores del documento se almacenan en una lista de actualizaciones en memoria.
3. Si la escritura es parte de una transacción, espera hasta que la transacción sea confirmada (*committed*).
4. Se escribe una entrada en el log de WiredTiger que contiene suficiente información para rehacer la operación en caso de fallo. Esta escritura de registro se vuelca al dispositivo de almacenamiento.
5. Más adelante, cuando se ejecuta un punto de control o la página necesita ser desalojada de la caché, WiredTiger recorre la lista de actualizaciones de la página y escribe la página en memoria en el almacenamiento. Las versiones anteriores del documento se escriben en un archivo separado de almacenamiento de historial (*history store*).

Este mecanismo proporciona durabilidad, recuperación ante fallos y seguimiento de versiones, todos ellos esenciales para operaciones de bases de datos confiables.

##### Una operación de inserción (Insert)

Para las operaciones de inserción, WiredTiger realiza lo siguiente:

1. Recorre el árbol B para encontrar el nodo hoja adecuado donde insertar la clave para el registro/documento.
2. Al escribir el nodo en el almacenamiento, si está lleno, se divide (*split*). La operación de división puede propagarse en cascada hacia arriba en el árbol si el nodo padre también está lleno.

Al igual que las lecturas y las actualizaciones, las inserciones dependen de un recorrido eficiente del árbol B y de una gestión dinámica de los nodos para mantener el rendimiento y la integridad estructural de los datos.

#### Desalojo, puntos de control y recuperación (Eviction, checkpointing, and recovery)

La memoria caché tiene un tamaño limitado, por lo que WiredTiger necesita desalojar (*evict*) páginas de la caché cuando requiere espacio para datos más nuevos. WiredTiger utiliza hilos en segundo plano (*background threads*) para gestionar el proceso de desalojo. Estos hilos evalúan continuamente el estado de la caché y realizan tareas de desalojo en paralelo con otras operaciones de la base de datos.

Las páginas se seleccionan para el desalojo en función de una variación del algoritmo de **menos utilizado recientemente (LRU)**, donde las páginas a las que se ha accedido hace más tiempo son candidatas para ser desalojadas. Esto significa que las páginas a las que se accede con frecuencia deben permanecer en memoria/caché durante más tiempo.

WiredTiger rastrea tres tipos de datos en caché: datos totales, datos sucios (*dirty data*) y actualizaciones. Para cada uno, tiene dos umbrales para gestionar el desalojo de la caché:

- **Objetivo (*Target*):** Cuando la caché alcanza este nivel, WiredTiger inicia actividades de desalojo para reducir gradualmente el uso de la caché.
- **Disparador (*Trigger*):** Si se supera este nivel, WiredTiger recurre a los hilos de operaciones de la base de datos del usuario para liberar espacio rápidamente y evitar que la caché se llene. Esto reduce la cantidad de hilos que pueden ejecutar operaciones simultáneas de la base de datos.

Estos umbrales se pueden configurar al ejecutar MongoDB autogestionado. Cuando se utiliza Atlas, MongoDB selecciona estos umbrales automáticamente en función del tamaño de la instancia.

Un **punto de control (*checkpoint*)** toma todas las estructuras de datos en memoria y escribe las modificaciones en el almacenamiento. Puedes configurar la frecuencia con la que se produce la creación de puntos de control. El resto del servidor de base de datos continúa leyendo y escribiendo en las páginas durante el proceso del punto de control.

El proceso de punto de control implica los siguientes pasos:

1. WiredTiger garantiza que todas las transacciones que se han confirmado hasta ese punto se almacenen de forma duradera en la imagen de disco de la base de datos escribiendo todas las páginas sucias de la caché.
2. Se vacían (*flush*) todas las escrituras pendientes en los archivos.
3. Se rotan los archivos del journal que contienen los registros de transacciones.
4. WiredTiger marca el final del punto de control en sus registros y metadatos. Esto permite una recuperación segura a partir de este punto en adelante.

Desde una perspectiva de rendimiento, si se escribe un gran volumen de datos entre dos puntos de control, se llevarán a cabo muchas operaciones de almacenamiento y archivos durante el segundo punto de control. En sistemas con restricciones de IOPS o ancho de banda, esto puede provocar caídas periódicas en el rendimiento.

La **recuperación** es necesaria si el servidor que ejecuta MongoDB se apaga inesperadamente o pierde energía sin un cierre ordenado. Cuando el servidor se reinicia, comienza el proceso de recuperación cargando primero el estado de la base de datos desde el último punto de control completado. Si el apagado anterior no fue limpio, los cambios adicionales almacenados en el log de WiredTiger (journal) se reproducen sobre el último punto de control. En consecuencia, cuanto mayor sea el intervalo entre puntos de control, mayor será el tiempo de recuperación.

#### Compresión y cifrado

Si bien la compresión ayuda a ahorrar espacio de almacenamiento, conlleva el coste de un mayor uso de CPU. Si tu carga de trabajo ya está limitada por el uso de CPU en el servidor que ejecuta MongoDB, puedes optar por deshabilitar la compresión en cualquiera de los siguientes casos:

- No te preocupa el tamaño de los archivos en tus dispositivos de almacenamiento.
- Los datos que estás almacenando no son muy comprimibles.

Alternativamente, puedes cambiar a un algoritmo de compresión diferente para reducir el uso de CPU, aunque esto suele traducirse en archivos más grandes debido a una compresión menos efectiva. MongoDB admite actualmente tres opciones de compresión:

| Algoritmo de compresión | Uso de CPU | Eficiencia de compresión | Notas |
| --- | --- | --- | --- |
| **Snappy** | El más bajo | La más baja | La opción más rápida con un coste mínimo de CPU; compresión menos efectiva. |
| **zstd** | Medio | Mejor que Snappy | Una elección equilibrada entre velocidad y ratio de compresión. |
| **zlib** | El más alto | La mejor | El más lento, pero ofrece la compresión más alta. |

> **Tabla 7.1:** Algoritmos de compresión y sus características de rendimiento

La opción de compresión principal se utiliza para comprimir tanto el journal como los datos de la colección. Los índices utilizan una forma de **compresión de prefijos**, que resulta muy eficaz para datos con campos indexados que comparten secuencias iniciales comunes.

Cada carga de trabajo y conjunto de datos es único, por lo que es importante realizar tus propios experimentos para determinar la mejor configuración. Por ejemplo, si utilizas `zlib` con un conjunto de datos grande y altamente comprimible, cada lectura de almacenamiento puede expandirse en más páginas dentro de la caché de WiredTiger. Esto puede provocar un aumento de los desalojos y potencialmente más fallos de caché (*cache misses*) al volver a leer o actualizar documentos.

MongoDB Enterprise utiliza algoritmos estándar de la industria como **AES** (*Advanced Encryption Standard*) para el cifrado de datos en reposo, específicamente AES-256 en modo Cipher Block Chaining (CBC) configurado con relleno PKCS#7. MongoDB Atlas utiliza cifrado en reposo de forma predeterminada para todos los datos almacenados en sus clústeres. Los procesadores modernos cuentan con aceleración por hardware para estos algoritmos, lo que significa que la seguridad añade muy poca sobrecarga de rendimiento.

---

### Sección 2: Configuración para mejorar el rendimiento

Esta sección describe varias opciones de configuración para el motor de almacenamiento WiredTiger que pueden ayudar a mejorar el rendimiento. En general, MongoDB Atlas no permite la manipulación directa de muchos ajustes internos de WiredTiger, ya que los gestiona y optimiza automáticamente en función de las capas de instancia. Sin embargo, si ejecutas un clúster autogestionado de MongoDB, puedes configurar y experimentar con los parámetros de WiredTiger.

#### Cambiar el tamaño de la caché de WiredTiger

Si sabes que tu carga de trabajo está limitada por la I/O (*I/O bound*), puedes aumentar el tamaño de la caché de WiredTiger para reducir la cantidad de operaciones de disco necesarias. Por ejemplo, con 4.200 IOPS aprovisionados, un conjunto de datos más grande que la caché y una carga de trabajo compuesta por un 95% de lecturas y un 5% de actualizaciones, aumentar el tamaño de la caché permite que más operaciones de base de datos se ejecuten en memoria.

Para ajustar el tamaño de la caché a 20 GB en caliente desde la shell de MongoDB, puedes usar el siguiente comando:

```javascript
db.adminCommand({setParameter: 1, wiredTigerEngineRuntimeConfig: 'cache_size=20G'})
```

Sin embargo, también hay situaciones en las que **reducir el tamaño de la caché puede mejorar el rendimiento**. Por ejemplo, si tienes una carga de trabajo con lecturas intensivas que accede a documentos aleatorios y comprimibles en un conjunto de datos mucho más grande que la caché, reducir la caché de WiredTiger deja más espacio libre para la **caché del sistema de archivos del SO**, donde los datos permanecen comprimidos. Cada lectura aleatoria que falle en la caché de WiredTiger tendrá más probabilidades de acertar en la caché del sistema de archivos, reduciendo las I/O físicas y aumentando las operaciones por segundo.

#### Modificar syncdelay

Reducir `syncdelay` aumenta la frecuencia de los puntos de control y es beneficioso cuando necesitas operaciones de escritura en disco más pequeñas, constantes y frecuentes para evitar picos de rendimiento. También reduce el tiempo de recuperación si un servidor se cae y se reinicia.

> **Figura 7.2:** Caídas periódicas en el rendimiento durante los puntos de control con un `syncdelay` elevado.

Puedes reducir `syncdelay` (en segundos) cambiando el valor en el archivo de configuración (por defecto es 60 segundos):

```yaml
storage:
  syncdelay: 30
```

Alternativamente, puedes configurarlo mediante la línea de comandos al iniciar `mongod`:

```bash
mongod --syncdelay 30
```

Esto atenuará las caídas de rendimiento y los picos de I/O durante los puntos de control:

> **Figura 7.3:** Caídas de rendimiento más pequeñas con puntos de control más frecuentes.

Por otro lado, **aumentar `syncdelay`** puede ser beneficioso para cargas de trabajo de escritura por lotes (*batch processing*), donde un mismo documento se actualiza varias veces entre puntos de control, reduciendo el total de operaciones de I/O a disco.

#### Modificar minSnapshotHistoryWindowInSeconds

El parámetro `minSnapshotHistoryWindowInSeconds` en MongoDB especifica la ventana de tiempo mínima (en segundos) durante la cual el motor de almacenamiento retiene el historial de instantáneas. Una ventana más grande te permite consultar el valor de un documento en un punto específico en el tiempo utilizando el *snapshot read concern* durante un período más prolongado.

Sin embargo, mantener un historial de instantáneas más largo, especialmente para documentos que se actualizan frecuentemente, requiere más almacenamiento y puede afectar el rendimiento de escritura.

Para establecer este parámetro en 5 segundos en tiempo de ejecución:

```javascript
db.adminCommand({setParameter: 1, minSnapshotHistoryWindowInSeconds: 5})
```

> [!CAUTION]
> **Evita modificar la ventana de historial de instantáneas en los nodos de servidores de configuración:**
> En clústeres particionados, evita cambiar el valor predeterminado en los nodos de servidores de configuración (*config servers*), ya que esto puede causar que fallen operaciones internas.

#### Cambiar el funcionamiento del desalojo

Durante un punto de control, pueden ocurrir una gran cantidad de IOPS de escritura en el dispositivo de almacenamiento, superando a veces la capacidad aprovisionada y provocando una caída en las operaciones de base de datos por segundo:

> **Figura 7.4:** Caídas periódicas en el rendimiento durante los puntos de control.

Un enfoque eficaz para mitigar esto consiste en ajustar la configuración de desalojo para limpiar y desalojar datos de la caché más rápidamente antes del punto de control. Esto implica reducir `eviction_dirty_target` de su valor predeterminado del 5% al 2% de la caché y aumentar la cantidad de hilos de trabajo de desalojo:

```json
"storage": {
  "wiredTiger": {
    "engineConfig": {
      "configString": "eviction_dirty_target=2, eviction=(threads_max=6)"
    }
  }
}
```

Al hacer esto, más hilos de trabajo estarán desalojando páginas sucias con un umbral más bajo antes de que comience el punto de control, por lo que será necesario escribir menos datos de golpe durante el mismo:

> **Figura 7.5:** Picos y caídas menos pronunciados tras ajustar los parámetros de desalojo.

#### Cambiar al motor de almacenamiento en memoria (In-Memory)

El motor de almacenamiento en memoria te permite evitar completamente la I/O de disco, brindando un rendimiento mucho más alto y una latencia baja y predecible. Salvo algunos metadatos e información de diagnóstico, no escribe ningún dato en el disco.

> [!NOTE]
> El motor de almacenamiento en memoria solo está disponible en despliegues autogestionados de MongoDB Enterprise y no es compatible con MongoDB Atlas.

De forma predeterminada, utiliza el 50% de la RAM física menos 1 GB. Puedes configurarlo en el archivo de configuración:

```yaml
storage:
  engine: inMemory
  dbPath: <path>
  inMemory:
    engineConfig:
      inMemorySizeGB: <newSize>
```

Las operaciones de escritura que harían que los datos excedan el tamaño de memoria especificado devolverán un error. Puedes configurar réplicas híbridas con una mezcla de nodos en memoria y nodos WiredTiger para combinar acceso ultrarrápido con persistencia duradera.

#### Modificar el tamaño máximo de página hoja (leaf_page_max)

El tamaño de página predeterminado de WiredTiger es de **32 KB para colecciones** y **16 KB para índices**. Si ejecutas una aplicación que realiza lecturas aleatorias en un conjunto de datos mucho más grande que la caché y tus documentos miden solo 1 KB, cada fallo de caché lee 32 KB para usar solo 1 KB, desperdiciando ancho de banda de almacenamiento.

Puedes cambiar el ajuste `leaf_page_max` (para nuevas colecciones) mediante el archivo de configuración:

```yaml
storage:  
  engine: wiredTiger  
  wiredTiger:  
    collectionConfig:  
      configString: "leaf_page_max=8192"  # 8kB
```

O al crear una colección específica:

```javascript
db.createCollection("myCollection", {  
  storageEngine: {  
    wiredTiger: {  
      configString: "leaf_page_max=8192"  # 8kB
    }  
  }  
})
```

> [!IMPORTANT]
> **Cambiar `leaf_page_max` requiere reescribir los datos:**
> No puedes cambiar el valor de `leaf_page_max` para datos existentes; para aplicar el nuevo tamaño de página a una colección existente, debes leer los datos y reescribirlos en una nueva colección.

---

### Sección 3: Resumen

WiredTiger es un motor de almacenamiento sofisticado que combina estructuras de datos eficientes basadas en árboles B, control de concurrencia multiversión avanzado (MVCC) y una sólida gestión de datos para ofrecer una solución de almacenamiento escalable y de alto rendimiento.

MongoDB seleccionó los valores predeterminados actuales de WiredTiger para lograr un equilibrio sólido en una amplia variedad de cargas de trabajo. Sin embargo, dado que cada carga de trabajo y conjunto de datos es único, experimentar en entornos de pruebas antes de pasar a producción te permitirá identificar configuraciones optimizadas que liberen el máximo rendimiento.

En el próximo capítulo, profundizaremos en las capacidades reactivas de MongoDB explorando patrones avanzados, buenas prácticas y consideraciones del mundo real para el uso de **Change Streams** en entornos de producción.
