# Parte 3: Procesamiento en Tiempo Real y Transacciones

## Capítulo 8: Change Streams

Los **change streams** (flujos de cambios) representan una de las capacidades más potentes de MongoDB para construir aplicaciones reactivas e impulsadas por eventos (*event-driven*). Piensa en ellos como una transmisión de datos en vivo que envía constantemente notificaciones de actualizaciones a medida que ocurren dentro de tus colecciones, bases de datos o a lo largo de todo tu despliegue de MongoDB. Este capítulo explora la arquitectura, las estrategias de implementación y las consideraciones de rendimiento para los change streams, proporcionando una guía práctica para ayudarte a aprovechar esta funcionalidad de manera efectiva en entornos de alto rendimiento.

Comenzaremos examinando la arquitectura detrás de los change streams y su evolución desde el seguimiento manual del registro de operaciones (*oplog tailing*). Aprenderás cómo MongoDB transforma las operaciones de escritura en eventos de cambio, cómo se estructuran dichos eventos y cómo transcurren a lo largo de su ciclo de vida. A continuación, cubriremos cómo implementar change streams de forma eficaz seleccionando el ámbito de observación adecuado, aplicando filtrado en el lado del servidor mediante canalizaciones de agregación (*aggregation pipelines*) y utilizando estrategias de búsqueda de documentos que equilibren el rendimiento y la exhaustividad de los datos. Además, un ejemplo práctico demostrará cómo construir un servicio de monitorización de precios en tiempo real.

La segunda mitad del capítulo se centra en el rendimiento y la durabilidad: estrategias para la optimización de recursos, el diseño de consumidores resilientes y el manejo de flujos de eventos de gran volumen. También abordamos consideraciones especiales para clústeres particionados (*sharded clusters*), restricciones de tamaño de documentos y ciclos de vida de las colecciones. El capítulo concluye con pautas sobre monitorización, particularidades de los replica sets y un resumen de técnicas de ajuste para garantizar que tu implementación esté lista para producción.

Este capítulo cubrirá los siguientes temas:

- Comprensión de la arquitectura de los change streams y cómo funcionan
- Uso eficiente de los change streams
- Gestión del rendimiento y la durabilidad
- Patrones avanzados y preparación para producción

---

### Sección 1: Comprendiendo la arquitectura de change streams

En su esencia, un change stream es un cursor que permanece abierto y entrega eventos de cambio de la base de datos a las aplicaciones a medida que ocurren. Para utilizar plenamente los change streams, es esencial comprender cómo operan por debajo de la superficie. Antes de que se introdujeran en MongoDB 3.6, los desarrolladores que necesitaban eventos de cambio recurrían al sondeo periódico (*polling*), construían sistemas de notificación en la capa de aplicación o realizaban un seguimiento manual del oplog (*tailing*) de MongoDB.

Estos enfoques tradicionales presentaban múltiples desventajas:

- **Sondeo (*Polling*):** Añadía una carga innecesaria al servidor de la base de datos si el intervalo de sondeo era más frecuente que los cambios reales. Si era menos frecuente, la aplicación corría el riesgo de perder cambios o introducir latencias inaceptables.
- **Seguimiento manual del oplog (*Oplog tailing*):** Requería un conocimiento profundo de los aspectos internos de MongoDB y era una solución sumamente frágil, ya que el formato interno del oplog podía cambiar entre versiones de MongoDB.
- **Falta de garantías:** El seguimiento manual no ofrecía capacidad de reanudación automática si se perdía la conexión de red ni garantías de orden global consistente en clústeres distribuidos.

Los change streams resuelven estos problemas proporcionando una interfaz oficial y respaldada que abstrae las complejidades subyacentes, ofreciendo ventajas clave:

- **Confiabilidad:** No hay notificaciones de eventos duplicadas ni perdidas.
- **Documentos de eventos estructurados:** Formato bien definido con información detallada sobre cada cambio.
- **Capacidad de reanudación (*Resumability*):** Los tokens de reanudación integrados permiten una recuperación confiable tras desconexiones.
- **Garantías de ordenamiento:** Aseguran un orden global consistente de los eventos, incluso en clústeres particionados.
- **Capacidades de filtrado:** Filtrado nativo en el servidor utilizando canalizaciones de agregación.
- **Mayor seguridad:** A diferencia del oplog que expone todos los cambios del servidor, los change streams solo entregan actualizaciones a las que el usuario o código tiene permisos de acceso.
- **Simplicidad:** Los eventos solo se emiten para escrituras confirmadas por la mayoría (*majority-committed*), evitando que la aplicación tenga que gestionar reversiones (*rollbacks*).
- **Imágenes opcionales:** Posibilidad de obtener una copia del documento antes y/o después del cambio.

#### Cómo funcionan los change streams: de las operaciones de escritura a los eventos

Los change streams están construidos sobre la infraestructura de replicación de MongoDB. A nivel general, una aplicación cliente recibe una notificación de cambio mediante los siguientes pasos:

1. Una parte de la aplicación cliente realiza una operación de escritura en una colección de MongoDB.
2. La operación se registra en el oplog del nodo primario.
3. La funcionalidad de change streams monitoriza el oplog en busca de entradas confirmadas por la mayoría.
4. Las entradas sin procesar del oplog se transforman en un formato estructurado y amigable para el desarrollador.
5. Los eventos se entregan a las aplicaciones cliente a través de un cursor abierto.

> **Figura 8.1:** Secuencia de cómo se notifican los cambios de documentos a través de change streams.

En clústeres particionados, el proceso es más complejo, ya que el enrutador `mongos` debe coordinar múltiples shards preservando el ordenamiento cronológico global de los eventos.

#### Estructura y ciclo de vida de los eventos

Cada evento de change stream contiene información detallada sobre la modificación ocurrida y proporciona herramientas para mantener la continuidad del flujo. A continuación se muestra un ejemplo de un evento de cambio sobre el campo `price` en una colección `products`:

```json
{
  "_id": {
    "_data": "825F65A78B000000012B022C0100296E5A1004..."  // Resume token
  },
  "operationType": "update",
  "ns": {
    "db": "inventory",
    "coll": "products"
  },
  "documentKey": {
    "_id": ObjectId("5f65a78b0000000000000001")
  },
  "updateDescription": {
    "updatedFields": {
      "price": 29.99,
      "lastModified": ISODate("2023-09-15T14:22:01.123Z")
    },
    "removedFields": ["promotion"]
  },
  "fullDocument": {  // Only present with fullDocument option
    // Complete current state of the document
  }
}
```

Un cursor de change stream progresa a través de los siguientes estados durante su ciclo de vida:

1. **Apertura (*Opening*):** Establece su posición inicial en el oplog.
2. **Espera (*Waiting*):** Permanece inactivo hasta que se producen modificaciones.
3. **Entrega (*Delivering*):** Envía los eventos estructurados al cliente.
4. **Reanudación (*Resuming*):** Restablece el flujo tras una desconexión utilizando el token de reanudación.
5. **Invalidación (*Invalidation*):** Termina el cursor tras ciertas operaciones destructivas (como eliminar la colección observada).

---

### Sección 2: Implementando change streams de manera efectiva

Para obtener el máximo rendimiento, la implementación de change streams debe considerar el ámbito de observación, las estrategias de filtrado y el acceso a los documentos completos.

#### Elección del ámbito adecuado y estrategia de filtrado

MongoDB permite definir el ámbito de observación en tres niveles: colección, base de datos completa o despliegue completo.

| Ámbito (*Scope*) | Uso de recursos | Volumen de eventos | Casos de uso típicos |
| --- | --- | --- | --- |
| **Colección** | Más bajo | Focalizado | Eventos de negocio específicos, sincronización dirigida. |
| **Base de datos** | Medio | Moderado | Flujos de trabajo entre múltiples colecciones, auditoría a nivel de base de datos. |
| **Despliegue** | Más alto | Máximo | Auditoría global del clúster, difusión de eventos multi-inquilino (*multi-tenant*). |

> **Tabla 8.1:** Ámbitos de los change streams y sus características

> [!TIP]
> **Mejor práctica de ámbito:**
> Elige el ámbito más estrecho que satisfaga tus necesidades. Sin embargo, debes equilibrar esto con el número total de change streams abiertos: si tienes 20 colecciones en una base de datos y necesitas procesar cambios en 16 de ellas, es más eficiente abrir un único change stream a nivel de base de datos que 16 change streams individuales a nivel de colección.

#### Filtrado en el lado del servidor con pipelines de agregación

Una de las técnicas más efectivas para optimizar el rendimiento es aplicar **filtrado en el servidor** mediante etapas de agregación. Esto reduce drásticamente el ancho de banda de red y la sobrecarga de procesamiento en el cliente:

```javascript
// MongoDB Node.js driver code snippet
// Opening a change stream with a filter pipeline
const pipeline = [
  // Only capture update operations on the products collection
  { $match: { 'ns.coll': 'products', operationType: 'update' } },
  
  // Further filter to only include price updates
  { $match: { 'updateDescription.updatedFields.price': { $exists: true } } },
];
const filteredStream = collection.watch(pipeline);
```

#### Estrategias de búsqueda de documentos y rendimiento

MongoDB ofrece distintas opciones para acceder a los datos de los documentos modificados:

1. **Solo delta (*Delta-only*):** Comportamiento predeterminado. Incluye únicamente la descripción del cambio (`updateDescription`).
2. **Búsqueda del estado actual (`fullDocument: 'updateLookup'`):** Recupera el documento completo en su estado actual. Implica una lectura adicional en la base de datos y puede devolver una versión posterior si el documento cambia rápidamente antes de procesar el evento.
3. **Imágenes previas y posteriores (*Before and after images*, MongoDB 6.0+):** Captura el estado exacto del documento antes y después del cambio. Provoca cierta amplificación de escritura (*write amplification*) en el servidor para almacenar dichas imágenes, pero garantiza exactitud histórica.

#### Creación de un servicio de monitorización de precios

A continuación se presenta una implementación de un servicio que supervisa las variaciones de precio en tiempo real y notifica a los suscriptores cuando la diferencia supera un umbral:

```javascript
// Code snippets for MongoDB Node.js driver
// Configure the collection to using preImages (before the changes happen)
db.runCommand({ collMod: "yourCollectionName",  
                changeStreamPreAndPostImages: { enabled: true }
           });
// Setup the change stream with lookups and filtering
const priceMonitor = async (minimumPriceChange) => {
  try {
    const pipeline = [
      { $match: { operationType: 'update' } },
      { $match: { 'updateDescription.updatedFields.price': { $exists: true } } },
      { $project: { documentKey: 1, 'updateDescription.updatedFields.price': 1 } }
    ];
    options = { fullDocumentBeforeChange: 'required' };
    const stream = collection.watch(pipeline, options);
    
    // Process each change as it occurs
    for await (const change of stream) {
      const newPrice = change.updateDescription.updatedFields.price;
      const oldPrice = change.fullDocumentBeforeChange.price;
      const priceDiff = Math.abs(newPrice - oldPrice);
      
      // Only process significant price changes
      if (priceDiff >= minimumPriceChange) {
        await notifyPriceSubscribers(change.documentKey._id, oldPrice, newPrice);
      }
    }
  } catch (error) {
    console.error("Change stream error:", error);
    // Implement reconnection logic here
  }
};
```

---

### Sección 3: Gestión del rendimiento y la durabilidad

El diseño de aplicaciones de alto rendimiento basadas en eventos requiere equilibrar el consumo de recursos tanto en el servidor como en el cliente.

#### Estrategias de optimización de recursos

| Área de recursos | Factores de impacto | Enfoques de optimización |
| --- | --- | --- |
| **Servidor** | - Uso de CPU para procesar el oplog.<br>- Memoria para el estado del cursor.<br>- Consumo de ancho de banda de red. | - Filtrar agresivamente con `$match`.<br>- Usar el ámbito más pequeño posible.<br>- Multiplexar varios flujos en uno solo.<br>- Dimensionar adecuadamente el oplog para actuar como búfer. |
| **Aplicación** | - Uso del pool de conexiones.<br>- Capacidad de procesamiento de eventos.<br>- Memoria para almacenamiento en búfer.<br>- Ancho de banda de red. | - Dedicar conexiones específicas.<br>- Procesar eventos en lotes (*batch processing*).<br>- Escalar horizontalmente los consumidores. |

> **Tabla 8.2:** Compromisos entre el procesamiento en el servidor y en la aplicación

> [!TIP]
> En despliegues de gran volumen, despliega un **servicio dedicado** para procesar los change streams, consolidando múltiples consumidores en una única conexión de flujo continuo.

#### Manejo de flujos de eventos de gran volumen

Cuando la base de datos experimenta tasas de escritura muy altas:

- **Evitar caídas del oplog (*Oplog rollover*):** Si el oplog es demasiado pequeño y la aplicación se desconecta temporalmente, el oplog puede sobrescribir entradas antiguas antes de que el consumidor las procese, provocando un error irrecuperable en el change stream. Dimensiona el oplog para retener operaciones durante varios días o una semana completa (`rs.printReplicationInfo()`).
- **Proximidad de red:** Colocaliza el servicio consumidor en la misma región o centro de datos que el nodo primario de MongoDB.
- **Procesamiento por lotes:** Procesa eventos en bloques para reducir la sobrecarga por evento.
- **Gestión de eventos de invalidación:** Si una colección observada se renombra o elimina, el cursor emitirá un evento `invalidate` y se cerrará. Diseña la aplicación para capturar este evento y restablecer la suscripción de forma controlada.

#### Consideraciones especiales para despliegues particionados

En clústeres particionados, los change streams requieren que `mongos` coordine eventos entre todos los shards manteniendo el ordenamiento global:

```javascript
// MongoDB Node.js driver code snippet
// Configuring change streams for optimal performance in sharded clusters
const shardedStreamOptions = {
  fullDocument: 'updateLookup',
  maxAwaitTimeMS: 1000,  // Adjust based on latency requirements
  batchSize: 100         // Balance between throughput and processing time
};
// Use collection-level streams where possible to reduce coordination overhead
const productStream = db.collection('products').watch([], shardedStreamOptions);
```

- `batchSize`: Controla el número máximo de documentos devueltos por lote (hasta 16 MB).
- `maxAwaitTimeMS`: Define el tiempo máximo en milisegundos que el servidor espera nuevos cambios antes de devolver un lote vacío.
- `periodicNoopIntervalSecs`: Ajustar este parámetro (por defecto 10 segundos) asegura que los shards fríos o con pocas escrituras generen operaciones *no-op* periódicas, permitiendo que `mongos` avance los relojes lógicos sin bloquearse esperando respuestas.

---

### Sección 4: Patrones avanzados y preparación para producción

#### Visibilidad de transacciones y procesamiento por lotes de eventos

Todos los cambios realizados dentro de una transacción ACID en MongoDB solo se vuelven visibles para los change streams **después de que la transacción se confirma (*commits*)**. En ese instante, todas las operaciones de la transacción se emiten simultáneamente como eventos individuales manteniendo su orden lógico. Las aplicaciones consumidoras deben estar preparadas para manejar estas ráfagas repentinas de eventos.

#### Limitaciones de tamaño de documentos y ciclo de vida de colecciones

Los documentos de eventos de change streams están sujetos al límite de **16 MB de BSON**. Al utilizar `fullDocument: 'updateLookup'` en documentos muy grandes, es posible exceder este límite. En MongoDB 6.0.9+, puedes utilizar la etapa de agregación `$changeStreamSplitLargeEvent` para dividir eventos gigantes en fragmentos más pequeños.

Tras un evento de invalidación (por eliminación o renombrado de una colección), debes usar `startAfter` (y no `resumeAfter`) con un token de reanudación válido si deseas reiniciar el flujo.

#### Monitorización y comprobaciones de estado

Métricas críticas a supervisar en producción:
- **Cursores abiertos:** Consultable mediante `db.serverStatus().metrics.changeStream.currentOpen`.
- **Latencia y rendimiento de procesamiento:** Diferencia temporal entre la marca de tiempo del cambio en la base de datos y su procesamiento en la aplicación.
- **Ventana del oplog:** Monitorizada con `rs.printReplicationInfo()`.

#### Consideraciones sobre replica sets

En replica sets con nodos árbitros, si un nodo secundario falla y no se puede alcanzar el quórum mayoritario de almacenamiento de datos, las escrituras no se confirmarán por la mayoría y los change streams no emitirán nuevos eventos hasta que se restaure la mayoría.

#### Resumen de ajuste de rendimiento

1. **Aplica filtrado en el servidor:** Utiliza `$match` en el pipeline de agregación del change stream para descartar eventos innecesarios antes de que viajen por la red.
2. **Optimiza la estrategia de búsqueda de documentos:** Prefiere la información en `updateDescription` siempre que sea posible frente a `updateLookup` o imágenes completas.
3. **Dimensiona el oplog con holgura:** Asegura una ventana de tiempo suficiente para tolerar paradas de mantenimiento de tus consumidores sin perder eventos.
4. **Configura el pool de conexiones:** Asegúrate de que el tamaño del pool de conexiones exceda holgadamente el número de change streams activos.
5. **Aísla la infraestructura consumidora:** En entornos con volúmenes extremos de escritura, utiliza servicios dedicados e independientes para el consumo de eventos.

---

### Sección 5: Resumen

Los change streams transforman a MongoDB de una base de datos tradicional en una plataforma de datos reactiva en tiempo real. Cuando se implementan cuidadosamente considerando el filtrado en el servidor, el dimensionamiento del oplog y la arquitectura del clúster, proporcionan una base sólida y confiable para arquitecturas impulsadas por eventos.

En el próximo capítulo, nos centraremos en las **transacciones**, analizando la mecánica de las transacciones ACID multidocumento y las consideraciones clave para optimizar su rendimiento en diversas arquitecturas de MongoDB.
