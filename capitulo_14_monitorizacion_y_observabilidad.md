# Parte 5: Infraestructura, Monitorización y Diagnóstico de Rendimiento

## Capítulo 14: Monitorización y Observabilidad

En entornos de bases de datos de alto rendimiento, comprender lo que sucede internamente no solo es beneficioso: es esencial. La monitorización y la observabilidad constituyen la base para mantener y optimizar los despliegues de MongoDB, especialmente a medida que los sistemas escalan y las cargas de trabajo se vuelven más complejas.

Este capítulo proporciona una guía práctica sobre monitorización y observabilidad en MongoDB, dotándote del conocimiento necesario para mantener un alto rendimiento y confiabilidad a medida que tus sistemas crecen. Aprenderás a interpretar métricas clave, aprovechar herramientas integradas y externas, y responder proactivamente a las primeras señales de degradación antes de que impacten a tus aplicaciones. Tanto si ejecutas MongoDB en la nube con Atlas como si administras tu propia infraestructura autogestionada, este capítulo te ayudará a construir una estrategia de observabilidad robusta y adaptada a tus necesidades.

Los temas clave cubiertos en este capítulo incluyen los siguientes:

- La diferencia entre monitorización y observabilidad
- Por qué la monitorización y la observabilidad son fundamentales para el rendimiento de la base de datos
- Las métricas y señales centrales de MongoDB para rastrear la salud operativa y diagnosticar problemas
- Cómo utilizar MongoDB Atlas y herramientas autogestionadas para la monitorización y alertas en tiempo real
- Mejores prácticas para integrar métricas de MongoDB en plataformas de observabilidad externas

---

### Sección 1: Diferencias clave entre monitorización y observabilidad

Aunque a menudo se usan indistintamente, la monitorización y la observabilidad representan prácticas distintas pero complementarias:

- **Monitorización (Monitoring):** Responde a la pregunta *¿Hay algo funcionando mal?* mediante la recopilación de métricas predefinidas y la activación de alertas cuando se superan ciertos umbrales (tasa de operaciones, presión de caché, fallos de página o número de conexiones activas). Está enfocada en rastrear los **modos de fallo conocidos** de un sistema.
- **Observabilidad (Observability):** Responde a la pregunta *¿Por qué está sucediendo?* enriqueciendo esas métricas con datos contextuales como logs estructurados, trazas distribuidas y planes de ejecución (`explain`), lo que permite profundizar desde una alerta hasta la causa raíz. Permite explorar **problemas desconocidos o imprevistos** proporcionando una visión integral del estado interno del sistema.

En entornos de alto rendimiento (ya sea un único replica set o un clúster particionado global), las degradaciones sutiles de rendimiento pueden derivar en fallos en cascada. La observabilidad transforma las conjeturas en conocimientos respaldados por datos:

- **Correlacionar operaciones registradas con el uso de índices y planes de ejecución** para detectar índices faltantes o ineficientes.
- **Superponer la profundidad de la cola de disco (*disk queue depth*) con los tiempos de confirmación (*commit times*)** para descubrir contención de almacenamiento bajo picos de carga.
- **Graficar el retraso de replicación (*replication lag*) frente al rendimiento de escritura** para detectar cuellos de botella de red durante fallos o elecciones.
- **Monitorizar la presión de memoria** para identificar tamaños óptimos de caché de WiredTiger y prevenir fallos de página (*page faults*).
- **Rastrear patrones de conexión** para dimensionar adecuadamente los pools de conexión y evitar colas de espera en la aplicación.

---

### Sección 2: Métricas y señales principales de MongoDB

Las métricas de MongoDB se dividen fundamentalmente en dos categorías: **métricas operativas** (que ofrecen una visión en tiempo real de la actividad actual) y **métricas específicas de rendimiento** (que profundizan en el comportamiento de la carga de trabajo y los puntos de contención).

#### Métricas operativas

Responden a la pregunta: *¿Cómo está operando mi base de datos en este momento?*. Se exponen a través del comando `serverStatus` y pueden consultarse desde la shell, drivers o sistemas externos como Prometheus:

```javascript
// Run from the MongoDB shell 
// Example: Extract key operational metrics in the MongoDB shell 
const status = db.serverStatus(); 
printjson({ 
  opcounters: status.opcounters, // reads, writes, commands 
  memUsageMB: status.mem.resident, // resident memory in MB 
  cacheStats: status.wiredTiger.cache, // WiredTiger cache utilization 
  connections: status.connections // active vs available 
});
```

Campos principales:
- **`opcounters`:** Conteo de operaciones de base de datos (lecturas, escrituras, comandos) desde el inicio del servidor. Permite identificar tormentas de consultas (*query storms*) y desbalances entre lecturas y escrituras.
- **`memUsageMB` (`mem.resident`):** Memoria RAM física (en MB) consumida por el proceso de MongoDB.
- **`cacheStats` (`wiredTiger.cache`):** Estadísticas de uso de la caché de WiredTiger, proporción de páginas sucias y tasas de desalojo (*evictions*).
- **`connections`:** Conexiones de cliente activas frente a disponibles y total acumulado desde el arranque.
- **Métricas de replicación (`repl`, `oplog`):** Retraso de replicación, ventana de tiempo del oplog y latencia de *heartbeats*.
- **Métricas de I/O de disco (`wiredTiger`, `metrics`):** Profundidad de cola, latencia de lectura/escritura, rendimiento (MB/s) e IOPS.

#### Métricas específicas de rendimiento

Responden a la pregunta: *¿Dónde ocurren exactamente los problemas de rendimiento?*. Incluyen estadísticas de consultas lentas capturadas por el database profiler (`db.setProfilingLevel()` y la colección `system.profile`), análisis de contención y bloqueos (`locks`), y diagnósticos de ejecución mediante `explain()` (claves examinadas vs. devueltas).

---

### Sección 3: Monitorización con MongoDB Atlas

MongoDB Atlas proporciona un servicio en la nube totalmente gestionado que expone señales en tiempo real e integra herramientas automatizadas de optimización.

#### Características de la interfaz de Atlas

##### Panel de rendimiento en tiempo real (Real-Time Performance Panel - RTPP)

Disponible para clústeres M10+, el RTPP ofrece gráficos en vivo que se actualizan cada pocos segundos para evaluar incidentes de producción, pruebas de carga o validación post-despliegue:
- **Consumo de recursos:** Uso de CPU, memoria del sistema, IOPS de disco y tráfico de red (bytes in/out).
- **Tasas de operaciones:** Operaciones de lectura, escritura, comandos y agregaciones por segundo.
- **Tiempos de ejecución de consultas:** Latencia en tiempo real para lecturas y escrituras.
- **Precisión de consultas (*Query Targeting*):** Proporción entre documentos escaneados y documentos devueltos.
- **Retraso de replicación (*Replication Lag*):** Retraso entre primario y secundarios en segundos.
- **Colecciones más activas (*Hottest Collections*) y operaciones más lentas (*Slowest Operations*):** Permite inspeccionar consultas lentas individuales y cancelarlas si están bloqueando el clúster.

##### Asesor de rendimiento (Performance Advisor)

Analiza continuamente la carga de trabajo en busca de patrones de consulta ineficientes:
- **Sugerencias de índices:** Recomienda índices específicos para acelerar consultas lentas identificadas, estimando el porcentaje de mejora de impacto.
- **Gestión de índices:** Permite revisar, crear o eliminar índices sugeridos o no utilizados directamente desde la interfaz.

##### Información de consultas (Query Insights)

- **Namespace Insights:** Rastrear la latencia por colección en percentiles P50, P95 y P99 para evaluar la latencia de cola que experimentan los usuarios finales.
- **Formas de consulta y Profiler (*Query Shapes and Query Profiler*):** Agrupa operaciones que exceden el umbral `slowms` (por defecto 100 ms) por forma canónica, permitiendo identificar escaneos completos de colección (`planSummary: COLLSCAN`) y ratios desfavorables de claves/documentos examinados.

#### Alertas

Atlas permite configurar alertas a nivel de proyecto y organización:

- **Problemas de Atlas Search:** Alertas cuando el proceso de búsqueda (`mongot`) alcanza límites de CPU o RAM. Se soluciona escalando a un nivel de clúster superior o implementando **nodos dedicados de búsqueda (*search nodes*)**.
- **Problemas de conexión:** Alertas por saturación del límite de conexiones permitidas. Requiere auditar el código de la aplicación para corregir fugas de conexiones, ajustar los pools de conexión o escalar la instancia.
- **Problemas de precisión de consultas (*Query Targeting*):** Alertas cuando el ratio promedio de documentos u objetos escaneados respecto a los devueltos supera el umbral (por defecto 1000:1). Señal evidente de falta de índices.
- **Problemas del oplog de replicación:**
  - *Replication Oplog Window is (X):* La ventana temporal estimada en el oplog cae por debajo del umbral de seguridad.
  - *Oplog Data Per Hour is (X):* La tasa de generación de datos de oplog por hora es excesiva.
  - *Mitigación:* Incrementar el tamaño asignado al oplog y asegurar escrituras con `w: "majority"` para regular el flujo entre primario y secundarios.

---

### Sección 4: Herramientas de monitorización autogestionadas

En entornos autogestionados, MongoDB incluye utilidades de línea de comandos indispensables:

#### mongostat: Instantánea de actividad en tiempo real

Muestra métricas operativas por segundo en formato tabular:

```bash
// Run from the System Command Line 
mongostat --host localhost:27017 --rowcount 2
```

Salida típica:

```text
insert query update delete getmore command dirty used flushes vsize res 
     0     8      0      0       0     3|0  3.4% 7.4%       0  1.2G 512M 
     1    12      0      0       0     5|0  3.7% 2.5%       0  1.2G 210M
```

En clústeres o replica sets, utiliza la opción `--discover`:

```bash
mongostat --discover
```

#### mongotop: Tiempos de lectura/escritura a nivel de colección

Mide el tiempo empleado por el servidor en operaciones de lectura y escritura para cada colección:

```bash
// Run from the System Command Line 
mongotop --host localhost:27017 --rowcount 2
```

Salida:

```text
ns total read write 2025-04-30T16:30:27-04:00 
mydb.users 0.1ms 0.1ms 0.0ms 
mydb.orders 5.2ms 2.8ms 2.4ms
```

#### serverStatus: Métricas completas a través de la shell

Devuelve un documento exhaustivo con cientos de métricas del servidor:

```javascript
// Run from the MongoDB shell 
db.adminCommand({ serverStatus: 1 }) 
// Or using the shell helper 
db.serverStatus()
```

#### Generador de perfiles de base de datos (Database Profiler)

Registra operaciones individuales en la colección capped `system.profile`:
- **Nivel 0:** Desactivado.
- **Nivel 1:** Registra solo operaciones lentas que superan el umbral `slowms`.
- **Nivel 2:** Registra todas las operaciones (usar con precaución por sobrecarga de CPU/disco).

Activación del profiler con umbral de 20 ms y muestreo del 42%:

```javascript
db.setProfilingLevel(1, { slowms: 20, sampleRate: 0.42 })
```

Consulta de las 5 operaciones más recientes en el profiler:

```javascript
// Run from the MongoDB shell 
// Find the 5 most recent profiled operations 
db.system.profile.find().sort({ ts: -1 }).limit(5).forEach(printjson)
```

Ejemplo de documento capturado en `system.profile`:

```json
{ 
  "op": "query", 
  "ns": "mydb.orders", 
  "command": { 
    "find": "orders", 
    "filter": { 
      "status": "shipped", 
      "orderDate": { "$gt": ISODate("2025-01-01") } 
    }, 
    "sort": { "customerName": 1 }, 
    "limit": 100 
  }, 
  "keysExamined": 0, 
  "docsExamined": 1000000, 
  "nreturned": 53, 
  "responseLength": 24601, 
  "millis": 2543, 
  "planSummary": "COLLSCAN", 
  "execStats": { 
    // Detailed execution statistics 
  }, 
  "client": "192.168.1.50", 
  "user": "appuser", 
  "appName" : "my-custom-microservice-01" 
}
```

> [!TIP]
> **Mejores prácticas para el Profiler en producción:**
> En producción, mantén el nivel en **1**, ajusta `slowms` y usa `sampleRate` para auditar una fracción representativa sin penalizar el rendimiento del servidor.

---

### Sección 5: Integración con sistemas de monitorización externos

Integrar MongoDB en plataformas externas permite correlacionar el rendimiento de la base de datos con la infraestructura global y la experiencia del usuario.

#### Prometheus + Grafana

Atlas ofrece integración nativa con Prometheus (en clústeres M10+) mediante *HTTP Service Discovery*:

Configuración en `prometheus.yml`:

```yaml
scrape_configs: 
  - job_name: "<insert-job-name>" 
    scrape_interval: 10s 
    metrics_path: /metrics 
    scheme: https 
    basic_auth: 
      username: <prometheus-username> 
      password: <prometheus-password> 
    http_sd_configs: 
      - url: <url-of-the-service-discovery-configuration> 
        refresh_interval: 60s 
        basic_auth: 
          username: <prometheus-username> 
          password: <prometheus-password>
```

> **Figura 14.1:** Panel de métricas de MongoDB en Grafana.

#### Datadog

Integración directa desde Atlas (M10+) con dashboards preconfigurados y correlación automática de métricas, trazas y logs.

#### Plataformas de monitorización del rendimiento de aplicaciones (APM) y OpenTelemetry

Herramientas como New Relic, Dynatrace y AppDynamics interceptan las llamadas del driver en el código de la aplicación. Mediante **OpenTelemetry**, las operaciones de MongoDB se capturan automáticamente como *spans* dentro de trazas distribuidas:

```javascript
// tracing.js 
const opentelemetry = require('@opentelemetry/api'); 
const { NodeTracerProvider } = require('@opentelemetry/sdk-trace-node'); 
const { MongoDBInstrumentation } = require('@opentelemetry/instrumentation-mongodb'); 
const { registerInstrumentations } = require('@opentelemetry/instrumentation'); 

// Configure the tracer provider 
const provider = new NodeTracerProvider(); 
provider.register(); 

// Register MongoDB instrumentation 
registerInstrumentations({ 
  instrumentations: [new MongoDBInstrumentation()], 
}); 

// Export traces using your preferred exporter 
// (OTLP, Jaeger, Zipkin, etc.)
```

> **Figura 14.2:** Visualización de spans de operaciones de MongoDB capturados por OpenTelemetry.

#### Consideraciones de seguridad y sobrecarga

- Asigna usuarios con el rol mínimo necesario (`clusterMonitor`).
- Utiliza conexiones cifradas con TLS/SSL.
- Configura intervalos de sondeo adecuados (10 a 60 segundos) para no sobrecargar el servidor con consultas repetidas a `serverStatus`.

---

### Sección 6: Patrones de rendimiento comunes y qué monitorizar

#### Cuellos de botella en la I/O de disco

- **Latencia de disco:** Tiempos superiores a unos pocos milisegundos en lecturas o escrituras.
- **Profundidad de cola de I/O (*Queue Depth*):** Una cola constantemente alta indica saturación del almacenamiento.
- **IOPS y ancho de banda (MB/s):** Compara los valores reales con los límites aprovisionados de tu infraestructura de almacenamiento.

#### Presión sobre la caché (WiredTiger Cache Utilization)

Ocurre cuando el conjunto de trabajo activo (*working set*) supera la memoria asignada a la caché de WiredTiger:
- **Tasa de desalojo (*Eviction rate*):** Altas tasas de páginas desalojadas por segundo.
- **Páginas leídas a caché desde disco:** Indica que las consultas no encuentran los datos en memoria física.
- **Fallos de página (*Page faults*):** Incremento de peticiones al subsistema de almacenamiento del SO.

Script en la shell para verificar el estado de la caché de WiredTiger:

```javascript
// Run from the MongoDB shell 
// Check WiredTiger cache usage and eviction metrics 
const wtCache = db.serverStatus().wiredTiger.cache; 
const bytesInCache = wtCache["bytes currently in the cache"]; 
const maxBytes = wtCache["maximum bytes configured"]; 
const evictedPages = wtCache["unmodified pages evicted"]; 
print(`Cache utilization: ${(bytesInCache/maxBytes*100).toFixed(2)}%`); 
print(`Evicted pages: ${evictedPages}`);
```

#### Retraso de replicación y desviación de la ventana del oplog

El retraso excesivo compromete la consistencia de lecturas en secundarios y la disponibilidad en failovers.

Script en la shell para auditar el retraso de replicación y la ventana del oplog:

```javascript
// Run from the MongoDB shell 
// Check replication lag on all secondary nodes 
const rsStatus = rs.status(); 
const primary = rsStatus.members.find(m => m.state === 1); 
rsStatus.members.forEach(member => { 
  if (member.state === 2) { // secondary 
    const lagSeconds = Math.abs((primary.optimeDate.getTime() - member.optimeDate.getTime()) / 1000); 
    print(`Secondary ${member.name} lag: ${lagSeconds.toFixed(2)}s`); 
  } 
}); 

// Check oplog window size 
const oplogInfo = db.getReplicationInfo(); 
print(`Oplog window: ${oplogInfo.timeDiff / 3600}h`);
```

Salida esperada:

```text
Secondary mongo-secondary-0.example.com:27017 lag: 2.35s 
Secondary mongo-secondary-1.example.com:27017 lag: 1.80s 
Oplog window: 48.25h
```

---

### Sección 7: Resumen

La monitorización y la observabilidad efectivas transforman los datos sin procesar en decisiones proactivas de optimización y estabilidad. Diferenciar entre la detección de fallos conocidos (monitorización) y la investigación de las causas raíz mediante contexto enriquecido (observabilidad) permite a los equipos de ingeniería pasar de la mitigación reactiva de incidentes a la mejora continua del rendimiento.

Mediante las herramientas avanzadas de MongoDB Atlas (RTPP, Performance Advisor, Query Insights), las utilidades autogestionadas (`mongostat`, `mongotop`, `serverStatus`, Database Profiler) y la integración con plataformas líderes como Prometheus, Grafana, Datadog y OpenTelemetry, dispones de una visibilidad integral de tu arquitectura de base de datos.

En el próximo capítulo, abordaremos la **depuración y resolución sistemática de problemas de rendimiento**, consolidando un marco metodológico estructurado para resolver incidentes complejos en MongoDB.
