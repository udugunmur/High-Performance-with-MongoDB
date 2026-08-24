# Parte 3: Procesamiento en Tiempo Real y Transacciones

## Capítulo 9: Transacciones

En este capítulo profundizaremos en las **transacciones ACID multidocumento** de MongoDB, una funcionalidad que amplió drásticamente las capacidades de la plataforma desde su introducción. Las transacciones son una herramienta fundamental en tu caja de herramientas de base de datos, pero así como no usarías un destornillador para clavar un clavo, es esencial utilizarlas solo cuando sean la herramienta adecuada para el trabajo. Aunque son sumamente potentes, las transacciones tienen el potencial de crear cuellos de botella de rendimiento graves si se usan de forma incorrecta.

Quizás te sorprenda saber que las transacciones en MongoDB no siempre son la solución que necesitas. De hecho, ¡a veces son exactamente lo opuesto a lo que deberías usar! A lo largo de este capítulo, obtendrás una comprensión integral de las capacidades transaccionales de MongoDB que va más allá de la simple sintaxis. Aprenderás a equilibrar la necesidad de coherencia de datos con los requisitos de rendimiento, tomando decisiones fundamentadas sobre cuándo las transacciones son verdaderamente necesarias. Exploraremos ejemplos prácticos utilizando tanto la API Core como la API Callback, analizaremos las implicaciones de rendimiento de los diferentes patrones transaccionales y te proporcionaremos estrategias para optimizar tus cargas de trabajo. Al finalizar, estarás equipado para implementar transacciones que mantengan la integridad de los datos sin sacrificar las ventajas de velocidad y escalabilidad de MongoDB.

Este capítulo cubrirá los siguientes temas:

- Cómo admite MongoDB las transacciones ACID multidocumento
- Uso de la API de Transacciones y gestión eficaz de sesiones
- Optimización del rendimiento de transacciones mediante mejores prácticas
- Identificación y prevención de antipatrones comunes en transacciones

---

### Sección 1: Comprendiendo las transacciones ACID multidocumento

Las transacciones ACID multidocumento marcaron un hito significativo en la evolución de MongoDB, pasando de ser una base de datos orientada a documentos básica a una plataforma capaz de gestionar cargas de trabajo críticas y complejas. Si bien MongoDB siempre ha ofrecido una potente atomicidad a nivel de documento, las transacciones multidocumento extienden estas garantías a través de múltiples documentos, colecciones y bases de datos.

Aunque muchas aplicaciones pueden aprovechar una rica estructura de documentos embebidos para garantizar que las escrituras relacionadas se realicen juntas, existen casos de uso que requieren coordinar escrituras entre múltiples documentos aislados. Por ello, es vital comprender qué garantizan las transacciones ACID en MongoDB y cómo aprovecharlas adecuadamente.

#### Historia y evolución de las transacciones en MongoDB

El soporte de transacciones en MongoDB ha evolucionado para responder a requisitos de aplicaciones cada vez más complejos:

- **La era del documento único (antes de MongoDB 4.0):** Desde sus inicios, MongoDB proporcionó atomicidad a nivel de un solo documento. Esto era suficiente para muchos casos de uso gracias al modelo de datos flexible que permite incrustar información relacionada dentro de un solo documento.
- **El hito del replica set (MongoDB 4.0, 2018):** Introdujo transacciones ACID multidocumento para replica sets, igualando a MongoDB con las bases de datos relacionales para aplicaciones que requieren una consistencia estricta en múltiples documentos dentro de un mismo replica set.
- **El avance de las transacciones distribuidas (MongoDB 4.2, 2019):** Extendió el soporte de transacciones multidocumento a clústeres particionados (*sharded clusters*). Este avance permitió transacciones distribuidas entre diferentes shards mediante un protocolo de confirmación en dos fases (*two-phase commit*).
- **Refinamientos continuos (MongoDB 4.4 en adelante):** Las versiones posteriores se han centrado en mejoras de rendimiento, reducción de sobrecarga operativa y soporte ampliado en los drivers.

#### Introducción a las propiedades ACID en MongoDB

Las propiedades ACID garantizan que las transacciones se procesen de forma confiable ante errores o fallos del sistema:

- **Atomicidad (*Atomicity*):** Garantiza que la transacción es "todo o nada"; cada operación tiene éxito o ninguna lo tiene. Si alguna operación falla, toda la transacción se revierte (*rollback*), dejando la base de datos en su estado original.
- **Consistencia (*Consistency*):** Asegura que una transacción lleve a la base de datos de un estado válido a otro, cumpliendo todas las reglas y restricciones de validación de esquemas e índices únicos, tanto dentro como fuera de transacciones.
- **Aislamiento (*Isolation*):** Garantiza que las transacciones concurrentes no interfieran entre sí. MongoDB proporciona **aislamiento por instantáneas (*snapshot isolation*)**: cada transacción observa una instantánea coherente de los datos tal como existían al inicio de la misma. Si dos transacciones intentan modificar el mismo documento de forma conflictiva, una de ellas fallará con un error de conflicto de escritura y deberá reintentarse.
- **Durabilidad (*Durability*):** Una vez confirmada (*committed*) una transacción con el *write concern* adecuado (como el predeterminado `{w: "majority"}`), sus cambios son permanentes y sobrevivirán a fallos de energía o reinicios del servidor gracias al registro en el journal de la mayoría de los nodos.

#### Atomicidad a nivel de documento frente a transacciones multidocumento

Comprender la diferencia entre la atomicidad predeterminada de un solo documento y las transacciones multidocumento es crucial para el modelado de datos y el rendimiento.

##### Atomicidad a nivel de documento

MongoDB siempre ha garantizado que las operaciones sobre un único documento son atómicas. Al actualizar varios campos dentro de un documento, todos los cambios se aplican o ninguno lo hace:

```json
{
  "_id": "order123",
  "customer": "jane_doe",
  "status": "shipped",
  "items": [
    { "product": "widget", "quantity": 5, "price": 10 },
    { "product": "gadget", "quantity": 1, "price": 20 }
  ]
}
```

Incrustar los elementos de la orden dentro del documento de la orden garantiza que las actualizaciones del estado y los artículos ocurran de manera atómica sin sobrecarga transaccional.

##### Atomicidad en transacciones multidocumento

Las transacciones multidocumento extienden las garantías de atomicidad a través de múltiples documentos, colecciones o shards cuando los datos no pueden incrustarse razonablemente:

```javascript
// Start a session and transaction
const session = client.startSession();
session.startTransaction();
try {
  // 1. Create and insert the order document
  const order = {
    customerId: "customer123",
    items: [
      { productId: "product456", quantity: 2, price: 25.99 },
      { productId: "product789", quantity: 1, price: 49.99 }
    ],
    totalAmount: 101.97,
    status: "processing",
    createdAt: new Date()
  };
  
  const orderResult = await db.orders.insertOne(order, { session });
  const orderId = orderResult.insertedId;
  
  // 2. Update inventory for multiple products
  await db.inventory.updateOne(
    { _id: "product456" },
    { $inc: { stockCount: -2 } },
    { session }
  );
  
  await db.inventory.updateOne(
    { _id: "product789" },
    { $inc: { stockCount: -1 } },
    { session }
  );
  
  // 3. Update customer purchase history
  await db.customers.updateOne(
    { _id: "customer123" },
    { 
      $inc: { totalSpent: 101.97, orderCount: 1 }
    },
    { session }
  );
  
  // If all operations succeed, try to commit the transaction
  await session.commitTransaction();
} catch (error) {
  // If an error occurred, abort the transaction
  await session.abortTransaction();
  console.error("Transaction aborted due to error:", error);
  throw error;
} finally {
  // End the session
  session.endSession();
}
```

> [!IMPORTANT]
> Las transacciones multidocumento conllevan una mayor sobrecarga de CPU, memoria y red en comparación con las operaciones de un solo documento. Utiliza la atomicidad de un solo documento siempre que sea posible.

#### Cuándo usar transacciones multidocumento en MongoDB

Escenarios donde las transacciones multidocumento son **necesarias**:
- **Operaciones financieras:** Transferencias bancarias o cobros que deben actualizar saldos y libros de contabilidad simultáneamente.
- **Gestión de inventario y pedidos:** Actualizar niveles de stock de múltiples productos independientes al mismo tiempo que se crea una orden de compra para evitar sobreventas (*overselling*).
- **Control de versiones de entidades:** Marcar una versión como activa mientras se desactiva la versión anterior de forma atómica.

Cuándo **evitar** las transacciones multidocumento:
- **Los datos relacionados caben en un solo documento:** Aprovecha el modelo de documentos embebidos.
- **Se tolera consistencia eventual (*relaxed consistency*):** En paneles analíticos, feeds sociales o contadores de vistas.
- **Operaciones masivas de escritura (*bulk operations*):** No uses transacciones para importar miles o millones de documentos; generará presión en la caché y abortos por límite de tiempo. Usa lecturas de instantánea (`{readConcern: "snapshot"}`) o vistas para consultas analíticas consistentes.

---

### Sección 2: API de transacciones y gestión de sesiones

MongoDB ofrece dos enfoques para trabajar con transacciones: la API Core y la API Callback.

#### API Core

La API Core otorga control explícito sobre cada paso del ciclo de vida de la transacción. El desarrollador es responsable de iniciar la sesión, comenzar la transacción, confirmar o abortar y cerrar la sesión:

```javascript
// Start a session
const session = client.startSession();
// Start a transaction
session.startTransaction();
try {
  // Perform operations within the transaction
  await collection1.updateOne({ _id: 1 }, { $set: { status: "active" } }, { session });
  await collection2.insertOne({ refId: 1, details: "..." }, { session });
  
  // Commit the transaction
  await session.commitTransaction();
} catch (error) {
  // If an error occurred, abort the transaction
  await session.abortTransaction();
  throw error;
} finally {
  // End the session
  session.endSession();
}
```

#### API Callback (Convenient API)

La API Callback simplifica drásticamente el código eliminando el código repetitivo (*boilerplate*), administrando la sesión y proporcionando **lógica automática de reintentos** ante errores transitorios:

```javascript
// Using the Callback API
await client.withSession(async (session) => {
  return await session.withTransaction(async () => {
    // Perform operations within the transaction
    await collection1.updateOne({ _id: 1 }, { $set: { status: "active" } }, { session });
    await collection2.insertOne({ refId: 1, details: "..." }, { session });
  });
});
```

Ventajas de la API Callback:
1. **Gestión automática de sesiones:** `withSession` crea y cierra la sesión automáticamente.
2. **Ciclo de vida transaccional automatizado:** `withTransaction` inicia la transacción, confirma los cambios al finalizar o aborta si se produce una excepción.
3. **Reintentos automáticos:** Gestiona internamente reintentos ante errores transitorios de red o conflictos de bloqueo.
4. **Código limpio:** Reduce la complejidad del manejo de errores.

#### Niveles de consistencia (Read/Write Concerns) y comportamiento de transacciones

Los niveles de *readConcern* y *writeConcern* se configuran a nivel de la transacción completa, no en operaciones individuales:

```javascript
// Example showing proper transaction read/write concern configuration
session.startTransaction({
  readConcern: { level: "snapshot" },  // Default
  writeConcern: { w: "majority" }      // Default 
});
```

- **Lecturas con mayoría especulativa (*Speculative majority read*):** Dentro de una transacción, las lecturas observan los datos más recientes en la instantánea, garantizando la semántica de "leer tus propias escrituras" (*read-your-own-writes*).
- **Write Concern `majority`:** Es el único valor recomendado para transacciones, asegurando que al confirmarse la transacción, los cambios persistan en la mayoría de los miembros del replica set.

---

### Sección 3: Consideraciones de rendimiento con transacciones

Las transacciones proporcionan fuertes garantías de consistencia pero introducen una sobrecarga de rendimiento que requiere optimización.

#### Transacciones en Replica Sets frente a Clústeres Particionados

- **Replica Sets:** Todas las operaciones son coordinadas localmente por el nodo primario. El rendimiento depende del número y tamaño de los documentos y de la latencia de red hacia el primario.
- **Clústeres Particionados (*Sharded Clusters*):**
  - **Transacciones en un solo shard (*Single-shard*):** Tienen el mismo rendimiento eficiente que en un replica set.
  - **Transacciones multishard de lectura y escritura única:** Penalización de rendimiento muy baja.
  - **Transacciones multishard con escrituras distribuidas (*Cross-shard writes*):** Requieren un coordinador de transacciones distribuido y el protocolo de confirmación en dos fases (*two-phase commit*), lo que incrementa sustancialmente la latencia y el uso de CPU/memoria.

> [!TIP]
> **Diseña para la localidad del shard (*Shard Locality*):** Estructura tus claves de partición para que los documentos que suelen modificarse juntos en la misma transacción residan en el mismo shard.

#### Consideraciones de la caché de WiredTiger

WiredTiger mantiene instantáneas de los documentos leídos o modificados en la caché en memoria hasta que la transacción se confirma o aborta.

- **`TransactionTooLargeForCache`:** Error crítico que ocurre cuando las modificaciones e instantáneas de una transacción exceden el tamaño disponible en la caché de WiredTiger.
- **Prevención:**
  - Limita el tamaño de la transacción a menos de 1.000 documentos modificados.
  - Mantén las transacciones cortas (menos de 60 segundos).
  - Asegura que la caché de WiredTiger disponga de al menos el 50% de la RAM en servidores con alta carga transaccional.
  - Monitoriza métricas como `wiredTigerCacheSizeBytes` y `wiredTigerCacheMaxBytes`.

#### Gestión de límites de tiempo de ejecución de transacciones y errores

MongoDB impone un **límite predeterminado de 60 segundos** (`transactionLifetimeLimitSeconds`) para la duración de una transacción. Las transacciones que excedan este tiempo serán abortadas automáticamente por el servidor.

Manejo de errores específicos:
- **`TransientTransactionError`:** Indica un fallo temporal (fallo de red, elección de primario o contención de bloqueos). Se debe reintentar la transacción completa con retroceso exponencial (*exponential backoff*).
- **`UnknownTransactionCommitResult`:** Ocurre si se pierde la conexión durante la confirmación. Solo se debe reintentar la operación `commitTransaction()`, no toda la transacción.

#### Adquisición de bloqueos y gestión de la contención

MongoDB utiliza un sistema de bloqueos de granularidad múltiple (desde nivel de base de datos hasta documento individual).
- La contención surge cuando múltiples transacciones compiten por modificar el mismo documento o durante operaciones DDL (como crear índices o colecciones).
- **Mitigación:** Asegura índices eficientes para que las operaciones encuentren los documentos rápidamente y reduzcan el tiempo de retención de bloqueos. Monitoriza tiempos de espera en `db.serverStatus().locks`.

#### Optimización del tamaño y la duración de las transacciones

1. **Prepara los datos antes de la transacción:** Realiza cálculos pesados y consultas externas antes de invocar `startTransaction()`.
2. **Utiliza consultas con índices:** Evita escaneos de colección (`COLLSCAN`) dentro de transacciones.
3. **Agrupa escrituras en lotes:** Emplea operaciones en lote para reducir los viajes de red.
4. **Divide operaciones grandes:** Segmenta procesos masivos en múltiples transacciones pequeñas e independientes.

---

### Sección 4: Antipatrones comunes de transacciones y sus costes de rendimiento

#### Transacciones de larga duración y su impacto en el rendimiento del sistema

Mantener transacciones abiertas durante segundos o minutos (por ejemplo, realizando llamadas a APIs externas o esperando interacción del usuario mientras la transacción está abierta) provoca:
- Alta contención de bloqueos que degrada la concurrencia global.
- Presión extrema en la caché de WiredTiger al impedir el desalojo de páginas sucias.
- Abortos automáticos al superar los 60 segundos.
- Retraso en la replicación (*replication lag*) al confirmar ráfagas masivas en el oplog.

#### Uso innecesario de transacciones cuando la atomicidad de un solo documento es suficiente

Migrar patrones relacionales sin adaptar el modelo de datos es un error común:

```javascript
// Instead of separate collections requiring transactions:
// users collection: { _id: userId, name: "Jane", ... }
// profiles collection: { userId: userId, preferences: {...}, ... }
// settings collection: { userId: userId, notifications: {...}, ... }
// Consider a consolidated model:
// users collection
{
  _id: userId,
  name: "Jane",
  profile: {
    preferences: {"..."}
  },
  settings: {
    notifications: {"..."}
  }
}
```

Al incrustar `profile` y `settings` en el documento de `users`, las actualizaciones se vuelven atómicas de forma nativa sin requerir transacciones.

#### Transacciones de un solo documento

Realizar múltiples modificaciones secuenciales sobre un mismo documento dentro de una transacción casi siempre puede sustituirse por una **única operación de actualización atómica** utilizando la sintaxis expresiva de agregación en `updateOne`.

#### Transacciones para operaciones de solo lectura

Usar transacciones únicamente para lecturas agrega sobrecarga innecesaria. Para obtener lecturas consistentes en un punto en el tiempo a través de múltiples documentos, utiliza **`readConcern: "snapshot"`** fuera de una transacción. Si requieres coherencia causal, utiliza sesiones causalmente consistentes (*causally consistent sessions*).

#### Malentendidos sobre el alcance de las transacciones y la atomicidad

`updateMany()` o actualizaciones con `multi: true` son atómicas únicamente a nivel de cada documento individual, pero **no** a nivel de la operación completa. Si requieres que la modificación de todos los documentos coincidentes sea tratada como una unidad indivisible, entonces sí debes envolverla en una transacción.

#### Transacciones pequeñas y frecuentes en documentos/colecciones saturados

Múltiples transacciones concurrentes compitiendo por actualizar un único documento popular (por ejemplo, una tabla de clasificación o un contador de inventario crítico) generan cuellos de botella por contención de bloqueos.
- **Solución:** Agrupa las actualizaciones en la aplicación y envíalas en lotes mediante una cola, o actualiza el documento más competido al principio de la transacción para fallar rápidamente si hay conflicto.

#### Manejo inadecuado de errores y lógica de reintento

- No reintentar ante un `TransientTransactionError`.
- Reintentar indefinidamente sin límite de intentos ni retroceso exponencial (*exponential backoff*).
- Reintentar la transacción completa en lugar de solo el commit ante un `UnknownTransactionCommitResult`.
- **Recomendación:** Utilizar la API Callback (`withTransaction`), que gestiona estos escenarios de forma automática y estandarizada.

#### Monitorización insuficiente de métricas de transacciones

Es imprescindible monitorizar en producción:
- Tasa de transacciones iniciadas, confirmadas y abortadas.
- Latencia de transacciones.
- Presión en la caché de WiredTiger.
- Tiempos de espera de bloqueos (`locks`).

---

### Sección 5: Resumen

Las transacciones en MongoDB proporcionan garantías estrictas de consistencia ACID multidocumento, pero deben utilizarse con prudencia. Aprovecha la atomicidad inherente del modelo de documentos incrustados siempre que sea posible, mantén las transacciones enfocadas, pequeñas y de corta duración, y utiliza la API Callback para beneficiarte de la gestión automática de errores y reintentos.

En el próximo capítulo, analizaremos las **bibliotecas de cliente (drivers)**, explorando cómo las aplicaciones interactúan con MongoDB de manera eficiente a través de los drivers oficiales.
