# Parte 4: Optimización de Aplicaciones, Drivers y Red

## Capítulo 12: Conceptos Avanzados de Consultas e Indexación

Existen múltiples razones por las cuales tus consultas pueden resultar lentas (un término subjetivo que generalmente significa que tardan más de lo esperado o necesario). Muchos factores pueden contribuir a esto, incluida la falta de índices, índices subóptimos, recursos de hardware insuficientes, uso innecesario de operaciones ineficientes o una alta competencia con otras operaciones por los mismos recursos.

En este capítulo, examinaremos conceptos avanzados en la ejecución de consultas, cubriendo cómo las consultas utilizan los índices, cómo el optimizador de consultas (*query optimizer*) selecciona el mejor plan, formas de profundizar utilizando el comando `explain` y técnicas para mejorar el rendimiento. También presentaremos tipos especiales de colecciones e índices diseñados para casos de uso específicos donde las estrategias tradicionales resultan inadecuadas, además de identificar otros puntos donde la ineficiencia puede infiltrarse en el sistema.

Los temas cubiertos en este capítulo son los siguientes:

- El ciclo de vida de la ejecución de consultas
- El proceso de evaluación y análisis de la salida de `explain`
- Uso de mensajes de log para detectar, analizar y diagnosticar las causas raíz de consultas lentas
- Comprensión de la semántica de MongoDB Query Language (MQL) y el uso de índices
- Colecciones especiales, tipos de índices adicionales y funcionalidades para maximizar el rendimiento

---

### Sección 1: Comprendiendo la ejecución de consultas

Cuando se envía una operación desde la aplicación a la base de datos (ya sea mediante `find`, `update`, `delete` o un filtro `$match` en una agregación), ocurren varios pasos:

1. **Análisis (*Parsing*):** La consulta se normaliza en una forma canónica.
2. **Planificación de consultas (*Query Planning*):** El optimizador determina si existe un índice utilizable y, si hay varios, cuál es el más eficiente.
3. **Ejecución y retorno de lotes:** Se ejecuta el plan y se devuelve el primer lote de resultados al cliente. Las solicitudes posteriores (`getMore`) devuelven los lotes siguientes.

Dado que seleccionar el índice adecuado introduce sobrecarga, MongoDB almacena el plan ganador en la **caché de planes (*plan cache*)** para futuras consultas que compartan la misma "forma de consulta" (*query shape*, ignorando los valores literales: `{x: 5}` y `{x: 25}` tienen la misma forma).

> **Figura 12.1:** Proceso de planificación y caché de planes de consulta en MongoDB.

> [!NOTE]
> **Uso de la caché de planes con un único índice elegible:**
> Si solo existe un plan posible (por ejemplo, un solo índice elegible), no se guarda en la caché de planes. La caché de planes se utiliza estrictamente cuando múltiples índices candidatos compiten por satisfacer la consulta.

Durante la fase de evaluación, los planes candidatos se ejecutan en paralelo en un periodo de prueba corto (*trial execution*). El plan que genera resultados más rápido recibe la puntuación más alta y se convierte en el plan ganador. Si posteriormente el plan en caché rinde significativamente peor debido a cambios en la distribución de datos, el plan se desaloja de la caché y la consulta se vuelve a planificar.

#### Etapas del plan o "cómo se pueden usar los índices"

En los planes de consulta y en la salida de `explain` observarás diferentes etapas internas:

- **`IXSCAN`:** Escaneo de índice recorriendo un subconjunto del árbol B en un orden determinado.
- **`IDHACK` / `EXPRESS_IXSCAN`:** Escaneo de índice altamente optimizado para búsquedas por `_id` u otros índices únicos.
- **`DISTINCT_SCAN`:** Escaneo optimizado para encontrar valores distintos en el árbol B.
- **`COUNT_SCAN`:** Escaneo rápido para contar entradas dentro de un rango de índice.
- **`COLLSCAN`:** Escaneo completo de la colección (*full collection scan*) cuando no hay un índice elegible.
- **`FETCH`:** Recuperación del documento completo en disco/caché a partir del `recordId` obtenido del índice.
- **`SHARD_FILTER`:** Filtro aplicado en shards para descartar documentos huérfanos (*orphaned documents*).
- **`SORT`:** Ordenación de resultados en memoria.
- **`SORT_MERGE`:** Fusión de flujos de documentos que ya vienen ordenados previamente desde distintos índices o shards.

> [!TIP]
> **Las ordenaciones respaldadas por índices omiten la etapa `SORT`:**
> Cuando un índice cubre el orden solicitado en la consulta, no aparece la etapa `SORT` en el plan de ejecución, ya que los documentos ya se recuperan en el orden correcto directamente desde el árbol B.

#### Uso del comando explain

El comando `explain` permite inspeccionar en detalle el proceso de planificación y ejecución:

```javascript
db.collection.explain(<option>).find({<query>})
```

Opciones de verbosidad:
1. **`"queryPlanner"` (predeterminada):** Solo ejecuta el optimizador y devuelve el plan seleccionado.
2. **`"executionStats"`:** Ejecuta el plan ganador y recopila estadísticas reales de ejecución.
3. **`"allPlansExecution"`:** Ejecuta el plan ganador y captura también las estadísticas de los planes rechazados durante la fase de prueba.

##### La sección queryPlanner

Muestra información estructural: la consulta canónica, `queryHash`, `planCacheKey`, el `winningPlan` y los `rejectedPlans`.

##### La sección executionStats

Captura métricas críticas observadas durante la ejecución:
- `totalKeysExamined`: Número de claves de índice examinadas.
- `totalDocsExamined`: Número de documentos leídos.
- `nReturned`: Número de documentos devueltos.
- En etapas `SORT`: Memoria utilizada y si fue necesario volcar a disco (`usedDisk`).

Salida parcial de `explain` en una agregación:

```json
stages: [ 
  { 
    '$cursor': { 
      queryPlanner: { 
        executionStats: { ... } 
      } 
    }, 
    nReturned: Long('10805'), 
    executionTimeMillisEstimate: Long('21') 
  }, 
  { 
    '$set': { ... }, 
    nReturned: Long('10805'), 
    executionTimeMillisEstimate: Long('21') 
  }, 
  { 
    '$unwind': { ... }, 
    nReturned: Long('14804'), 
    executionTimeMillisEstimate: Long('22') 
  }, 
  { 
    '$group': { ... }, 
    maxAccumulatorMemoryUsageBytes: { count: Long('1768') }, 
    totalOutputDataSizeBytes: Long('3534'), 
    usedDisk: false, 
    nReturned: Long('13'), 
    executionTimeMillisEstimate: Long('23') 
  }, 
  { 
    '$sort': { sortKey: { count: -1 } }, 
    totalDataSizeSortedBytesEstimate: Long('3638'), 
    usedDisk: false, 
    spills: Long('0'), 
    nReturned: Long('13'), 
    executionTimeMillisEstimate: Long('23') 
  }
]
```

En clústeres particionados, `mongos` muestra cómo divide el pipeline entre los shards y la etapa de fusión:

```json
"mergeType" : "mongos", 
"splitPipeline" : { 
  "shardsPart" : [ ... ], 
  "mergerPart" : [ ... ] 
}
```

Y en los shards que requieren filtrar documentos huérfanos:

```json
winningPlan: { 
  stage: 'SHARD_MERGE', 
  shards: [ 
    { 
      shardName: 'shard01', 
      winningPlan: { 
        stage: 'FETCH', 
        inputStage: { 
          stage: 'SHARDING_FILTER', 
          inputStage: { 
            stage: 'IXSCAN', 
            keyPattern: { id: 1 }, 
            ...
          }
        }
      }
    }
  ]
}
```

#### Análisis de mensajes de log

Las operaciones que tardan más del umbral configurado (por defecto 100 ms) se registran en los logs de MongoDB en formato JSON estructurado:

```json
"type" : "command", 
"ns" : "test.coll", 
"collectionType" : "normal", 
"command" : { 
  "aggregate" : "coll", 
  "pipeline" : [ 
    {"$match" : {"$or" : [ {"x" : {"$gt" : 5,"$lt" : 10}}, {"a" : {"$gt" : 5,"$lt" : 10}} ]}}, 
    {"$sortByCount" : "$b"} 
  ], 
  "$clusterTime" : { ... }, 
  "$db" : "test" 
}, 
"planSummary" : "IXSCAN { x: 1 }, IXSCAN { a: 1 }", 
"planningTimeMicros" : 2572, 
"keysExamined" : 567, 
"docsExamined" : 567, 
"hasSortStage" : true, 
"nreturned" : 40, 
"planCacheKey" : "DAC1B215", 
"queryFramework" : "sbe", 
"locks" : {"Global" : {"acquireCount" : {"r" : 4}}}, 
"storage" : { }, 
"workingMillis" : 12, 
"durationMillis" : 12
```

#### Identificación de patrones problemáticos

##### Ratio de precisión de consultas (Query Targeting Ratio)

Es la proporción entre claves de índice o documentos leídos frente a los documentos finalmente devueltos (`nReturned`):
- **Ideal:** Ratio **1:1** (`keysExamined == docsExamined == nReturned`).
- **Consultas cubiertas (*Covered queries*):** `docsExamined: 0`.
- **Ineficiente:** Examinar miles de claves o documentos para devolver unos pocos:

```json
"keysExamined":977,"docsExamined":977,"nreturned":4 
"keysExamined":69070,"docsExamined":147,"nreturned": 0
```

##### Espera por disco u otros recursos

El campo `storage` en los logs indica si la consulta tuvo que leer páginas desde el almacenamiento secundario por no encontrarse en la caché de WiredTiger:

```text
storage:{data:{bytesRead:8674010,timeReadingMicros:6297}},durationMillis:105 
storage:{data:{bytesRead:15353,timeReadingMicros:918415}},durationMillis:919 
storage:{data:{bytesRead:31033716,timeReadingMicros:82948}},durationMillis:145
```

---

### Sección 2: Cómo influir en la ejecución de consultas

#### Uso de hint

La directiva `hint` obliga al motor de consultas a utilizar un índice específico:

```javascript
db.coll.find({<filter>}).hint("indexName")
```

> [!CAUTION]
> Usa `hint` con precaución en el código de aplicación: si eliminas el índice o cambias el esquema, las consultas que usen `hint` fallarán con error.

#### Uso de configuraciones de consulta persistentes (Query Settings)

Introducidas en MongoDB 8.0, las **Query Settings** permiten forzar sugerencias de índices o bloquear consultas a nivel de servidor sin modificar el código de la aplicación:

```javascript
db.adminCommand({ 
  setQuerySettings: { 
    find: "collName", 
    filter: {<filter>}, 
    $db: "dbName" 
  }, 
  settings: { 
    indexHints: { 
      ns: { db: "dbName", coll: "collName" }, 
      allowedIndexes: ["indexName"] 
    } 
  } 
})
```

Para bloquear una consulta perjudicial por completo, puedes configurar `reject: true`.

#### Otras opciones: --notablescan

El parámetro `--notablescan` al iniciar `mongod` bloquea todas las consultas que no utilicen un índice y requieran un `COLLSCAN`. Es una herramienta útil para entornos de pruebas o staging, pero no se recomienda en producción.

---

### Sección 3: Semántica de MQL e índices

#### Desafíos con arrays e índices multikey

- **La igualdad en MQL no es solo igualdad escalar:** En MQL, `{a: 5}` coincide tanto con `{a: 5}` como con `{a: [1, 5, 10]}`. Tan pronto como un campo contiene un array, el índice se convierte en **multikey**, lo que impide que las consultas sean cubiertas únicamente por el índice.
- **`$elemMatch` frente a condiciones múltiples:**
  - `{a: {$gt: 5, $lt: 10}}`: Coincide si un elemento es $>5$ y **otro elemento distinto** es $<10$ (como `{a: [1, 11]}`).
  - `{a: {$elemMatch: {$gt: 5, $lt: 10}}}`: Exige que el **mismo elemento** cumpla ambas condiciones simultáneamente.

| Índice no multikey en `a` | Índice multikey en `a` |
| --- | --- |
| ```json
"winningPlan" : { 
  "stage" : "FETCH", 
  "inputStage": { 
    "stage" : "IXSCAN", 
    "keyPattern": {"a":1}, 
    "isMultiKey" : false, 
    "indexBounds": {"a":["(5.0,10.0)"]}
  } 
}
``` | ```json
"winningPlan" : { 
  "stage" : "FETCH", 
  "filter" : {"a" : {"$lt" : 10}}, 
  "inputStage" : { 
    "stage" : "IXSCAN", 
    "keyPattern" : {"a" : 1}, 
    "isMultiKey" : true, 
    "indexBounds" : {"a" :["(5.0,inf.0]"]} 
  }
}
``` |

> **Tabla 12.1:** Comparación de límites de índice según si el índice es multikey o estándar

- **Deduplicación (*Deduplication*):** Al buscar múltiples valores en un array con `$in`, el optimizador debe realizar un trabajo adicional para descartar registros duplicados:

```json
executionStats: { 
  inputStage: { 
    stage: 'IXSCAN', 
    nReturned: 1, 
    works: 4, 
    advanced: 1, 
    isEOF: 1, 
    keyPattern: { a: 1}, 
    isMultiKey: true, 
    multiKeyPaths: { a: [ 'a' ] }, 
    indexBounds: { a: [ '[500, 500]', '[501, 501]', '[502, 502]' ] }, 
    keysExamined: 3, 
    seeks: 1, 
    dupsTested: 3, 
    dupsDropped: 2 
  }
}
```

#### Desafíos con null y $exists

`{a: null}` coincide con documentos donde `a` es explícitamente `null` o donde el campo `a` está ausente.
- Los índices estándar no pueden responder directamente a consultas `{a: {$exists: true}}` sin una etapa `FETCH`.
- Los **índices dispersos (*sparse indexes*)** sí permiten resolver consultas de existencia directamente desde el índice.

Límites de índice para `{a: {$ne: null}}`:

```json
stage: 'IXSCAN', 
keyPattern: { a: 1 }, 
indexBounds: { a: [ '[MinKey, null)', '(null, MaxKey]' ] }
```

#### Mejores prácticas adicionales

##### Actualizaciones eficientes

En lugar de reemplazar documentos enteros con `replaceOne`, utiliza modificaciones de campos individuales. Si recibes un documento completo desde una fuente externa, usa la sintaxis de pipeline de actualización con `$replaceWith`:

```javascript
db.coll.updateOne({_id:X}, [ {$replaceWith:{$literal:entire-new-document}}])
```

Esto permite a MongoDB calcular los deltas internamente y escribir una entrada mucho más pequeña en el oplog.

##### Uso adecuado de findAndModify / findOneAndUpdate

`findOneAndUpdate` realiza la actualización y devuelve el documento antes o después de la modificación. Utilízalo para colas o contadores atómicos:

```json
{_id:1, count: 35}
```

> [!WARNING]
> No uses `findOneAndUpdate` cuando baste un `updateOne`. Para soportar reintentos (*retryable writes*), `findAndModify` debe escribir una copia del documento previo en una colección lateral en el servidor, agregando sobrecarga.

##### Optimización de etapas y operadores

- **`$sample`:** Solo es rápido si es la primera etapa en colecciones de más de 100 documentos y solicita menos del 5% del total. De lo contrario, realiza un ordenamiento aleatorio costoso. Usa `$limit` cuando no requieras verdadera aleatoriedad.
- **`$facet`:** Envía todos los documentos de entrada a cada una de sus ramas. Si las ramas tienen filtros muy dispares, usa **`$unionWith`** en su lugar.
- **Evita JavaScript en el servidor:** Desaconseja `$where`, `$function`, `$accumulator` y `mapReduce`; son lentos y representan riesgos de seguridad.
- **`$regex` e índices:** Las expresiones regulares solo aprovechan eficientemente los índices B-tree si están ancladas al inicio (ej. `/^Abc/`) y no son insensibles a mayúsculas. Para búsquedas insensibles, utiliza **Collations**.
- **Cláusulas `$or` en el nivel superior:** Cada rama de un `$or` en el nivel superior puede utilizar un índice diferente (etapa `SUBPLAN`).

---

### Sección 4: Colecciones especiales, tipos de índices y funcionalidades

#### Colecciones de series temporales (Time-Series Collections)

Optimizadas para flujos de datos con marcas de tiempo (IoT, finanzas, métricas).
- Agrupan internamente las mediciones en cubos (*buckets*) organizados en formato columnar.
- Reducen el almacenamiento entre un **70% y un 90%** y aceleran las consultas por rango temporal de **3 a 5 veces**.

#### Índices geoespaciales (Geospatial Indexes)

- **`2dsphere`:** Permite consultas sobre coordenadas esféricas, polígonos GeoJSON, cálculo de distancias y cercanía (`$near`, `$geoWithin`).
- Se recomienda combinarlos en **índices compuestos** que incluyan tanto el campo geoespacial como los filtros de atributos adicionales.

#### Atlas Search

Integra el motor Apache Lucene directamente en el clúster de MongoDB. Proporciona búsqueda de texto completo con relevancia, concordancia aproximada (*fuzzy search*), sinónimos y autocompletado avanzado sin necesidad de sincronizar con motores de búsqueda externos.

#### Atlas Vector Search

Permite almacenar incrustaciones vectoriales (*vector embeddings*) y realizar búsquedas de similitud semántica mediante algoritmos como similitud del coseno o vecinos más cercanos aproximados (*ANN* - *Approximate Nearest Neighbor*), ideales para aplicaciones de inteligencia artificial y RAG.

#### Cotejamientos (Collations)

Permiten especificar reglas lingüísticas específicas para la comparación y ordenación de cadenas (incluyendo comparaciones insensibles a mayúsculas/minúsculas y acentos):
- Para aprovechar el índice, la consulta **debe especificar exactamente la misma collation** que el índice configurado.

---

### Sección 5: Resumen

La optimización de consultas en MongoDB requiere un conocimiento profundo del ciclo de vida de la ejecución, el funcionamiento del optimizador y la semántica interna de MQL. El análisis exhaustivo mediante `explain` y los logs estructurados permite diagnosticar cuellos de botella reales, como lecturas excesivas de claves o esperas de I/O de disco.

Al diseñar consultas con un ratio de precisión óptimo, evitar antipatrones de arrays o JavaScript en el servidor y utilizar colecciones y tipos de índices especializados (como series temporales, búsqueda geoespacial, Atlas Search o Vector Search), asegurarás que tu plataforma opere con la máxima eficiencia y escalabilidad.

En el próximo capítulo, exploraremos cómo los **sistemas operativos y los recursos de hardware** influyen directamente en el rendimiento y los costes de tus despliegues de MongoDB en producción.
