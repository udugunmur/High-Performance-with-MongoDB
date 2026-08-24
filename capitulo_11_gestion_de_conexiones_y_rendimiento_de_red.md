# Parte 4: Optimización de Aplicaciones, Drivers y Red

## Capítulo 11: Gestión de Conexiones y Rendimiento de Red

Una estrategia adecuada de gestión de conexiones puede marcar la diferencia entre una solución ultrarrápida y resistente y una que se desmorona bajo una carga pesada. En este capítulo, exploraremos el papel crucial que desempeña la gestión de conexiones para lograr un rendimiento y una confiabilidad óptimos.

Primero, examinaremos los fundamentos de las conexiones y los factores de red que afectan el rendimiento de la base de datos, incluidos la latencia, la rotación excesiva de conexiones (*connection churn*) y la saturación de la red. Luego, exploraremos la arquitectura de conexiones de MongoDB, desde la capa TCP/IP hasta la agrupación en pools de conexiones (*connection pooling*) en los drivers, y analizaremos en detalle el ciclo de vida de una conexión para comprender cómo se establecen, utilizan y terminan. Finalmente, cubriremos estrategias esenciales para monitorizar, solucionar problemas y optimizar la gestión de conexiones para evitar fallos en cascada y garantizar que tus aplicaciones de MongoDB mantengan su máximo rendimiento en condiciones reales de producción.

Los temas cubiertos en este capítulo incluyen los siguientes:

- Conceptos clave detrás de cómo funcionan las conexiones en MongoDB
- Cómo es el ciclo de vida típico de una conexión
- Cómo ciertos fallos de conexión pueden provocar problemas sistémicos más amplios
- Una mirada a cómo gestiona MongoDB las conexiones internamente
- Consejos prácticos para gestionar conexiones de manera eficiente

---

### Sección 1: Fundamentos de las conexiones

El rendimiento de la red a menudo se convierte en un cuello de botella oculto en aplicaciones basadas en bases de datos. Incluso con hardware potente y consultas optimizadas, una conectividad de red deficiente puede deteriorar negativamente la capacidad de respuesta y la experiencia del usuario. Varios factores contribuyen a este impacto:

- **Latencia de ida y vuelta (*Round-trip latency*):** Cada operación en la base de datos requiere al menos un viaje de ida y vuelta a través de la red, lo que genera retrasos perceptibles en aplicaciones interactivas donde los usuarios esperan respuestas en submilisegundos. Esto resulta especialmente problemático en arquitecturas de microservicios, donde una única solicitud de usuario puede desencadenar múltiples operaciones en cascada hacia la base de datos.
- **Sobrecarga en el establecimiento de conexiones:** La creación de nuevas conexiones requiere el protocolo de enlace TCP (*handshake*), negociación TLS y autenticación en MongoDB. Estos pasos pueden añadir cientos de milisegundos a la primera consulta de una sesión. El impacto es más evidente en entornos *serverless* o aplicaciones de alta concurrencia donde las conexiones se crean y destruyen con frecuencia.
- **Limitaciones de ancho de banda:** Grandes conjuntos de resultados o consultas masivas pueden saturar la capacidad de red disponible, ralentizando todas las operaciones que comparten la misma ruta de red.
- **Estabilidad de la red:** La pérdida de paquetes o la conectividad intermitente provocan reintentos y tiempos de espera agotados (*timeouts*), generando tiempos de respuesta erráticos.
- **Complejidad de sistemas distribuidos:** En arquitecturas modernas distribuidas entre múltiples regiones o nubes, la sobrecarga de coordinación y la latencia interregional multiplican el coste de las conexiones.

#### Gestión de conexiones bajo carga de producción

Los problemas de conexión a menudo solo se manifiestan bajo cargas de tráfico reales en producción. Existen tres factores de red determinantes:

##### 1. Latencia

La latencia es el retraso entre el envío de una solicitud y la recepción de su respuesta:
- **Distancia geográfica:** Despliega los servidores de MongoDB en la misma región o zona de disponibilidad que los servidores de aplicaciones. En aplicaciones globales, utiliza clústeres multirregión con preferencias de lectura (`readPreference: "nearest"`) o capas de caché periféricas (*edge caching*).
- **Calidad de red:** Supervisa la congestión y las rutas inestables con herramientas de diagnóstico.
- **Agrupación de operaciones:** Envía operaciones en lote (*bulk writes*) para amortizar la latencia acumulada de múltiples viajes individuales.

##### 2. Rotación excesiva de conexiones (Connection Churn)

La creación y destrucción continua de conexiones introduce una enorme sobrecarga de recursos:
- Cada conexión nueva requiere un *handshake* TCP (1 RTT) y una negociación TLS (1 a 2 RTTs adicionales con computación criptográfica intensiva de CPU).
- La autenticación SCRAM-SHA-256 requiere entre 2 y 3 viajes de red adicionales antes de que la conexión esté lista.
- Tanto el cliente como el servidor deben asignar memoria de búferes, descriptores de archivos y estructuras de hilos para cada nueva conexión.
- **Entornos Serverless:** Si cada invocación de una función *serverless* (AWS Lambda, Cloud Functions) abre una conexión nueva, los picos de tráfico pueden generar miles de solicitudes por segundo, saturando el servidor.

##### 3. Saturación de la red

Cuando las conexiones o el ancho de banda alcanzan sus límites:
- El servidor MongoDB alcanza el límite de conexiones entrantes concurrentes.
- El exceso de conexiones agota los hilos de CPU disponibles en el servidor de base de datos.
- Las operaciones se encolan en el cliente o en el servidor, incrementando drásticamente la latencia.

---

### Sección 2: Comprendiendo el ciclo de vida de las conexiones

Las conexiones de MongoDB pasan por tres etapas bien definidas a lo largo de su ciclo de vida.

#### Establecimiento de la conexión (Connection Establishment)

1. **Apretón de manos TCP (*TCP three-way handshake*):** Establece el canal de transporte básico mediante paquetes SYN, SYN-ACK y ACK.
2. **Negociación TLS/SSL (si está habilitada):** Intercambia certificados, valida la identidad del servidor y negocia protocolos criptográficos (TLS 1.2 o TLS 1.3).
3. **Handshake específico de MongoDB:** El driver y el servidor intercambian comandos `hello` para conocer capacidades, versiones y compatibilidad de protocolo.
4. **Proceso de autenticación:** Valida las credenciales mediante mecanismos como SCRAM-SHA-256, certificados X.509 o Kerberos/LDAP.
5. **Asignación de recursos en el servidor:** El servidor reserva descriptores de archivo, búferes de memoria y capacidad en los hilos de ejecución.

#### Utilización de conexiones y agrupación en pools (Connection Utilization and Pooling)

Los drivers de MongoDB mantienen **pools de conexiones** para evitar la sobrecarga repetida del establecimiento:
- **Reutilización:** Cuando la aplicación ejecuta una operación, el driver toma prestada una conexión disponible del pool.
- **Liberación:** Al terminar la operación, la conexión se devuelve al pool en lugar de cerrarse, quedando inmediatamente disponible para la siguiente solicitud.
- **Comprobación de salud (*Heartbeats*):** El driver envía comandos ligeros periódicos para verificar que las conexiones inactivas sigan siendo válidas y no hayan sido cerradas por firewalls o proxies intermedios.

#### Terminación de la conexión (Connection Termination)

- **Cierre por inactividad:** Las conexiones que permanecen ociosas más allá del tiempo configurado (`maxIdleTimeMS`) se cierran para liberar recursos.
- **Apagado ordenado de la aplicación:** La aplicación debe invocar `client.close()` al detenerse para liberar de inmediato todos los descriptores de archivo y memoria en el servidor.
- **Cierre abrupto por error de red:** Caídas de red o reinicios de nodos secundarios fuerzan el cierre de sockets, lo que dispara la lógica de reintento del driver.

> [!IMPORTANT]
> **Cierre explícito de `MongoClient`:**
> Siempre debes llamar al método `client.close()` en las rutinas de parada ordenada (*graceful shutdown*) de tu aplicación para evitar fugas de recursos en el servidor.

---

### Sección 3: Arquitectura de conexiones en MongoDB

#### TCP/IP y el protocolo de cable (MongoDB Wire Protocol)

El protocolo de cable de MongoDB es un protocolo basado en sockets de tipo solicitud-respuesta sobre TCP/IP:
- **Formato BSON:** Serialización y deserialización binaria de alta velocidad con bajo consumo de CPU.
- **Mensajes `OP_MSG`:** Es el formato estándar unificado para solicitudes y respuestas desde MongoDB 5.1.
- **Compresión con `OP_COMPRESSED`:** Envuelve mensajes comprimidos con Snappy, zlib o zstd.
- **Secuencia de conexión:** Resolución DNS (registros SRV y TXT) $\rightarrow$ Handshake TCP $\rightarrow$ Negociación TLS $\rightarrow$ Handshake `hello` $\rightarrow$ Autenticación SCRAM.

#### Agrupación de conexiones en el driver (Driver Connection Pooling)

Parámetros clave del pool de conexiones en los drivers:
- **`maxPoolSize`:** Número máximo de conexiones simultáneas permitidas en el pool (por defecto 100 en la mayoría de drivers).
- **`minPoolSize`:** Número mínimo de conexiones que se mantienen activas de forma permanente (por defecto 0).
- **`maxConnecting`:** Número máximo de conexiones que el pool puede intentar abrir concurrentemente (por defecto 2).
- **`maxIdleTimeMS`:** Tiempo máximo que una conexión inactiva puede permanecer en el pool antes de ser eliminada.

> [!TIP]
> En aplicaciones asíncronas basadas en eventos (como Node.js o async Python), ajusta `maxPoolSize` para que coincida con la **concurrencia de operaciones esperada**, no con el número de hilos de la CPU.

#### Gestión de conexiones en el servidor de MongoDB

- **`net.maxIncomingConnections`:** Controla el número máximo de conexiones cliente simultáneas que aceptará `mongod` o `mongos` (por defecto 65.536 o hasta 1 millón en Windows; en Linux suele ser el 80% del límite de descriptores de archivos).
- **Límites del Sistema Operativo:** Cada conexión consume un descriptor de archivo (*file descriptor*), por lo que el límite del sistema (`ulimit -n`) debe ser configurado adecuadamente.

#### Monitorización y resolución de problemas de conexiones

Los drivers implementan la especificación **CMAP** (*Connection Monitoring and Pooling*), permitiendo escuchar eventos del pool:

```javascript
// Node.js example using event listeners for CMAP events
const uri = "mongodb+srv://user:pass@abcdef.mongodb.net/"; 
const client = new MongoClient(uri); 
client.on('connectionPoolCreated', event => console.log(event)); 
client.on('connectionCheckedOut', event => console.log(event)); 
client.on('connectionCheckedIn', event => console.log(event));
```

En el servidor, podemos consultar el estado de las conexiones con `serverStatus`:

```javascript
db.adminCommand({ serverStatus: 1 }).connections
```

Salida representativa:

```json
{ 
  "connections": { 
    "current": 123,        // Current active connections 
    "available": 63877,    // Remaining available connections 
    "totalCreated": 1578   // Total connections created since startup 
  } 
}
```

##### Síntomas y diagnóstico de errores comunes

- **`socketTimeout`:** La operación tardó más que `socketTimeoutMS`. Suele indicar consultas sin índices, contención de bloqueos o saturación del servidor.
- **`EOF` (End of File) / `Broken pipe`:** El socket se cerró inesperadamente por un firewall que cortó conexiones inactivas o por reinicio del servidor.
- **Agotamiento del pool de conexiones (`MongoWaitQueueTimeoutException`):** La aplicación genera más solicitudes concurrentes que la capacidad del pool, formando colas de espera.
- **Diagnóstico DNS:** Si fallan las cadenas de conexión con protocolo `mongodb+srv://`, verifica la resolución SRV y TXT con herramientas estándar:

```bash
dig srv _mongodb._tcp.your-cluster-hostname.mongodb.net 
dig txt your-cluster-hostname.mongodb.net
```

---

### Sección 4: Optimización de la gestión de conexiones

#### Optimización del pool de conexiones

- **Cargas de trabajo OLTP:** Pools moderados (50-100 conexiones por instancia de aplicación) para operaciones cortas y frecuentes.
- **Cargas de trabajo OLAP / Analíticas:** Pools más pequeños (10-20 conexiones) dimensionados según las consultas pesadas simultáneas.
- **Procesamiento por lotes (*Batch*):** Dimensiona el pool en función del paralelismo de los hilos de procesamiento.

#### Configuración de tiempos de espera de conexión

- **`connectTimeoutMS`:** Tiempo máximo de espera para establecer una conexión (configúralo mayor que la peor latencia de red hacia un nodo).
- **`socketTimeoutMS`:** Tiempo máximo de espera para recibir respuesta de una operación (configúralo a 2 o 3 veces la duración de la operación normal más lenta).
- **`maxIdleTimeMS`:** Ajusta el tiempo de inactividad antes de cerrar sockets para evitar que firewalls intermediarios corten conexiones de forma silenciosa.

> [!CAUTION]
> **No uses `socketTimeoutMS` para cancelar consultas lentas:**
> `socketTimeoutMS` solo aborta el socket en el cliente, dejando la consulta ejecutándose en el servidor. Para cancelar consultas lentas en el servidor, utiliza **`maxTimeMS()`** o **`timeoutMS`** (CSOT).

#### Configuración del sistema operativo y del servidor

En despliegues autogestionados, ajusta la configuración de MongoDB en `mongod.conf`:

```yaml
net: 
  maxIncomingConnections: 65536
```

Y configura los límites de descriptores de archivos en el sistema operativo:

Para **systemd** (`/lib/systemd/system/mongod.service`):

```ini
[Service] 
# In the MongoDB systemd service file 
LimitNOFILE=64000
```

Para entornos sin systemd (`/etc/security/limits.conf`):

```ini
mongodb soft nofile 64000 
mongodb hard nofile 64000
```

Verificación en Linux:

```bash
ulimit -n # For the current shell session 
cat /proc/$(pidof mongod)/limits # For the running MongoDB process
```

---

### Sección 5: Optimización del rendimiento mediante compresión de red

#### Beneficios y compromisos de la compresión de red

- **Ventajas:** Reduce el tráfico de red de forma drástica en documentos con campos de texto extensos o estructuras JSON repetitivas, mejorando el rendimiento en conexiones WAN o con ancho de banda limitado.
- **Compromisos:** Consume ciclos adicionales de CPU para comprimir y descomprimir tanto en el cliente como en el servidor. No se recomienda si la base de datos ya está saturada de CPU o si los datos almacenados ya son binarios comprimidos (imágenes, PDFs).

#### Algoritmos de compresión disponibles

1. **Snappy:** Excelente equilibrio entre ratio de compresión (30-50%) y velocidad ultrarrápida con mínimo consumo de CPU (recomendado por defecto).
2. **zstd:** Alta tasa de compresión con gran eficiencia de procesamiento.
3. **zlib:** Máxima compresión (20-40% del tamaño original), pero con un coste de CPU sustancialmente mayor.

Habilitación en la cadena de conexión:

```text
mongodb://hostname/?compressors=snappy,zlib
```

#### Estrategias de conexión para entornos Serverless

Las funciones sin servidor (AWS Lambda, Google Cloud Functions, Azure Functions) son efímeras y se destruyen rápidamente. Para evitar la tormenta de conexiones (*connection storms*) y los costes de *cold starts*:

1. **Inicializa `MongoClient` fuera del manejador (*handler*):** Permite reutilizar el pool de conexiones entre invocaciones "calientes" (*warm invocations*).
2. **No cierres el cliente al final de la función:** Evita llamar a `client.close()` en el cuerpo del handler.
3. **Configura pools pequeños:** Establece `maxPoolSize: 3-5` y `minPoolSize: 0` por contenedor de función.

```javascript
const { MongoClient } = require('mongodb'); 
// MongoClient now auto-connects so no need to store the connect() 
// promise anywhere and reference it. 
const client = new MongoClient(process.env.MONGODB_URI); 

export const handler = async() => { 
  const databases = await client.db('admin').command({ listDatabases: 1 }); 
  return { statusCode: 200, databases: databases }; 
};
```

---

### Sección 6: Resumen

La gestión eficiente de las conexiones y la optimización de la red son indispensables para sostener aplicaciones de alto rendimiento y alta disponibilidad con MongoDB. Al utilizar pools de conexiones correctamente dimensionados, configurar tiempos de espera adecuados, ajustar los descriptores de archivos del sistema operativo y aplicar compresión de red, previenes fallos en cascada y aseguras un tiempo de respuesta óptimo.

En el próximo capítulo, abordaremos los **conceptos avanzados de consultas e indexación**, explorando en detalle el ciclo de vida de ejecución de consultas, el análisis de planes con `explain`, el diagnóstico de logs y el dominio de la semántica de MQL.
