# Parte 1: Fundamentos y Arquitectura de MongoDB

## Capítulo 4: Agregaciones

Si alguna vez has intentado transformar datos sin procesar en información significativa, sabrás que los documentos crudos por sí solos no son suficientes. Necesitas filtrar, dividir, transformar y resumir. Aquí es donde brilla el marco de agregación (*aggregation framework*) de MongoDB. Piensa en él como una línea de ensamblaje de datos: los documentos entran por un extremo, se someten a una serie de transformaciones a medida que pasan por varias etapas (*stages*) y emergen transformados en el otro extremo. Es potente y flexible, pero si no tienes cuidado, puede convertirse en un cuello de botella para el rendimiento.

En este capítulo, exploraremos cómo construir canalizaciones de agregación (*aggregation pipelines*) que sean tanto potentes como de alto rendimiento. Analizaremos estrategias de optimización de canalizaciones, técnicas de gestión de memoria, consideraciones específicas para cada etapa y enfoques para manejar grandes conjuntos de datos, todo con el rendimiento como nuestra estrella polar.

Este capítulo cubrirá los siguientes temas:

- Los fundamentos del marco de agregación de MongoDB
- Técnicas de optimización para el rendimiento de las canalizaciones de agregación
- Buenas prácticas para trabajar con grandes conjuntos de datos
- Agregación en entornos distribuidos y colecciones particionadas (*sharded collections*)
- Monitorización, creación de perfiles (*profiling*) y resolución de problemas de rendimiento en agregaciones

---

### Sección 1: El framework de agregación de MongoDB

El marco de agregación de MongoDB es la navaja suiza para la transformación y el análisis de datos en el mundo de las bases de datos. Pero antes de sumergirnos en las técnicas de optimización, comprendamos qué hace que esta herramienta sea tan especial.

En los primeros tiempos, las opciones de agregación de MongoDB eran, digámoslo así, minimalistas. Los desarrolladores dependían del comando `mapReduce` o de manejar las agregaciones en el código del cliente para realizar resúmenes de datos. Aunque funcionales, estos enfoques solían ser engorrosos, lentos y no especialmente fáciles de usar.

La introducción de la canalización de agregación (*aggregation pipeline*) en MongoDB 2.2 lo cambió todo. De repente, los desarrolladores pudieron encadenar una serie de etapas, cada una transformando los datos de alguna manera, de forma muy parecida a una línea de ensamblaje en una fábrica o a una tubería (*pipe*) en la línea de comandos de Unix. A lo largo de las versiones posteriores, el marco de agregación se ha vuelto más potente, añadiendo nuevas etapas, operadores, expresiones y optimizaciones de rendimiento para satisfacer necesidades de procesamiento de datos cada vez más sofisticadas.

Si vienes de un entorno SQL, es posible que estés acostumbrado a escribir consultas `SELECT ... GROUP BY ... HAVING ...` con múltiples operaciones `JOIN` y subconsultas. La canalización de agregación ofrece capacidades similares, pero con una diferencia: en lugar de una consulta monolítica, construyes una canalización de etapas, cada una de las cuales realiza una tarea o transformación específica. Los documentos fluyen desde una colección hacia la primera etapa, luego pasan a las etapas posteriores y, finalmente, se devuelven al cliente como resultado.

Este enfoque modular hace que las tareas complejas de procesamiento de datos sean más legibles y fáciles de mantener, especialmente cuando se trabaja con estructuras de documentos complejas habituales en MongoDB. Además, en las agregaciones de MongoDB puedes realizar operaciones, como trabajar con arrays complejos de documentos, que harían palidecer de complejidad a una consulta SQL tradicional.

#### Conceptos fundamentales de la canalización de agregación

Piensa en tus datos como un río, y en cada etapa de la canalización como una presa, filtro o turbina que cambia el flujo de alguna manera. Los documentos ingresan a la canalización, son transformados por cada etapa y emergen al final como el conjunto de resultados que deseas. Esto es muy similar al uso de tuberías (*pipes*) en la línea de comandos de Unix para realizar múltiples transformaciones en un archivo de texto grande:

```bash
grep xxx file.log | cut .. | sed | sort | head -20
cat file.log | awk '{print $2, $NF}' | ... >> newfile.log
```

El orden de las etapas importa... ¡y mucho! Filtrar temprano reducirá drásticamente la cantidad de trabajo en las etapas posteriores. Cada etapa trabaja exclusivamente con los documentos que recibe de la etapa anterior, y su salida se convierte en la entrada para la siguiente etapa en la secuencia.

> **Figura 4.1:** Los documentos se transforman a medida que fluyen a través de las etapas de la canalización.

Todo en la canalización utiliza una sintaxis específica para realizar su cometido:

- **Etapas (*Stages*):** Definen qué tipo de transformación ocurre, como la etapa `$match` para filtrar documentos, `$group` para agruparlos o agregarlos, `$set` para añadir nuevos campos o cambiar valores de campos existentes, y `$sort` para cambiar el orden de los documentos en el flujo. MongoDB ofrece muchas etapas de este tipo, cada una con un propósito específico. Puedes explorar la lista completa en [https://www.mongodb.com/docs/manual/reference/operator/aggregation-pipeline/](https://www.mongodb.com/docs/manual/reference/operator/aggregation-pipeline/).
- **Expresiones de agregación:** Expresiones como `$eq`, `$gt`, `$in` y `$convert` se utilizan para evaluar, calcular y asignar nuevos valores.
- **Expresiones de ruta (*Path expressions*):** Te brindan una forma de usar valores existentes en los campos actuales.
- **Expresiones de acumulador:** Expresiones como `$sum`, `$avg`, `$push`, `$min` y `$max` se utilizan dentro de las etapas de agrupación para realizar agregaciones sobre datos agrupados.

Las expresiones en el marco de agregación utilizan una sintaxis similar a JSON. Verás muchos signos de dólar (`$`); indican operadores, expresiones o rutas de campos. Las expresiones se pueden anidar, lo que permite cálculos potentes y flexibles. Por ejemplo, podrías usar `$add` para sumar dos campos, `$cond` o `$switch` para implementar lógica condicional, o una amplia gama de operadores integrados para aritmética, manipulación de cadenas, manejo de fechas y operaciones lógicas.

Puedes hacer referencia a campos dentro de tus documentos utilizando la notación de ruta de campo (campos simples con `"$nombreCampo"`, campos anidados con `"$objeto.campoAnidado"`). El marco también admite varios tipos de variables, incluidas variables del sistema como `$$ROOT` para hacer referencia al documento completo o `$$NOW` para obtener la hora actual, y te permite definir tus propias variables para mejorar la legibilidad.

#### Consideraciones de rendimiento

Aunque el marco de agregación es potente, no es mágico. Gran parte del rendimiento depende de cómo construyas tus canalizaciones. Una canalización bien diseñada puede ser increíblemente rápida, mientras que una mal diseñada puede poner a tu base de datos de rodillas. La clave es pensar en cómo fluyen los datos a través de tu canalización y cómo cada etapa afectará al rendimiento.

Por ejemplo, filtrar documentos de forma temprana con `$match` puede reducir drásticamente la cantidad de datos que las etapas posteriores necesitan procesar. El uso eficaz de los índices también es crucial. Al igual que con las consultas regulares, una canalización que puede usar un índice para encontrar rápidamente los documentos que necesita será mucho más eficiente que una que tenga que escanear toda la colección.

Como veremos en la siguiente sección, el optimizador de consultas de MongoDB hace mucho para mejorar el rendimiento automáticamente, pero comprender los principios detrás de estas optimizaciones te ayudará a escribir mejores canalizaciones.

#### Flujo de la canalización de agregación

Después de analizar la canalización, el optimizador de consultas de MongoDB la examina e intenta hacerla lo más eficiente posible. Puede reordenar etapas para mejorar el rendimiento (asegurándose de que no cambiará los resultados), combinar operaciones compatibles, empujar filtros más cerca de los datos para usar los índices disponibles de manera efectiva y crear un plan de ejecución óptimo basado en la estructura de tu canalización. También analiza qué campos de los documentos originales está utilizando tu canalización para limitar la cantidad de datos que trae a la canalización desde la colección.

Por debajo del capó, MongoDB envía lotes de documentos a través de la canalización en modo de transmisión continua (*streaming*). Cada etapa recibe un lote de documentos de la etapa anterior, aplica su transformación y pasa los resultados a la siguiente etapa. Este diseño minimiza el uso de memoria y permite un procesamiento eficiente de grandes conjuntos de datos.

Sin embargo, no todas las etapas pueden pasar cada lote a la siguiente etapa porque algunas etapas necesitan ver toda la entrada que les llega antes de que cualquiera de ella pueda pasarse. Piensa en `$sort`, que no sabe cuál es el valor más alto o más bajo hasta que ha visto el último documento, o en `$group`, que no puede saber si cada agrupación está completa hasta que ha examinado todos los documentos. A estas etapas se las denomina **etapas bloqueantes** (*blocking stages*), a diferencia de las **etapas de transmisión** (*streaming stages*). Las etapas de transmisión pueden mantener el flujo de cada lote de documentos a medida que completan su propio trabajo, pero las etapas bloqueantes deben recibir todos los documentos antes de que cualquier documento pueda pasar a la siguiente etapa.

> **Figura 4.2:** Canalización de agregación con etapas de transmisión y etapas bloqueantes.

En clústeres particionados (*sharded clusters*), cuando la canalización involucra documentos de más de un shard, MongoDB ejecuta la mayor parte posible de la canalización en los shards individuales para distribuir la carga de trabajo antes de fusionar los resultados. Por ejemplo, las etapas de filtrado y transformación se realizan en los shards, reduciendo la cantidad de datos enviados a través de la red, mientras que operaciones como agrupar o clasificar solo realizan el trabajo inicial en los shards, pero luego pueden requerir fusionar resultados intermedios y terminar el trabajo en el enrutador `mongos`.

MongoDB hace mucho trabajo para acelerar tu canalización. ¿Qué optimizaciones te quedan por hacer a ti?

#### Optimización de las canalizaciones de agregación

El orden de las etapas en tu canalización de agregación puede afectar significativamente al rendimiento. Si bien el optimizador de consultas de MongoDB es bastante inteligente y puede reordenar etapas automáticamente, comprender estas optimizaciones puede ayudarte a diseñar mejores canalizaciones.

El motor de consultas de MongoDB ejecuta una canalización ligeramente diferente de la que se pasa al optimizador de consultas. Puedes comparar la canalización real que se ejecutará con la que escribiste utilizando el método `explain()`, que revela cómo MongoDB ha transformado tu canalización para ganar eficiencia. Ejecuta tu agregación con `explain("executionStats")` o `explain("queryPlanner")` para examinar la canalización transformada que ejecuta MongoDB. El uso de `"executionStats"` también te mostrará la cantidad de documentos que fluyen de una etapa a otra, así como la cantidad total de tiempo consumido hasta ese punto. Esto te permite ver qué etapas consumen mucho tiempo y deben revisarse para una posible reestructuración, y cuáles contribuyen tan poco a la latencia general que intentar ajustarlas no se notará al ejecutar la canalización completa:

```javascript
db.collection.explain("executionStats").aggregate([ 
  {$match:{a:1} }, 
  {$match:{b:{$gte:2}}}, 
  {$set:{x:"$y"}}, 
  {$set:{a:"$b"}},
  {$project:{a:1, c:{$add:["$d","$e"]}, _id:0}}
]) 

{ 
  stages: [ 
    { 
      '$cursor': { 
        queryPlanner: { 
          parsedQuery: {'$and':[ {a:{'$eq':1}}, {b:{'$gte':2}} ]},
          winningPlan: { 
            stage: 'PROJECTION_SIMPLE', 
            transformBy: { b: 1, d: 1, e: 1, y: 1, _id: 0 }, 
            inputStage: { 
              stage: 'IXSCAN', 
              keyPattern: { a: 1, b: 1 }, 
              // ... 
            }
          }
        }, 
        executionStats: { 
          executionSuccess: true, 
          nReturned: 45, 
          executionTimeMillis: 2, 
          totalKeysExamined: 45, 
          totalDocsExamined: 45, 
          executionStages: { 
            stage: 'PROJECTION_SIMPLE', 
            nReturned: 45, 
            executionTimeMillisEstimate: 0, 
            transformBy: { b: 1, d: 1, e: 1, y: 1, _id: 0 }, 
            // ... 
          } 
        }, 
        nReturned: Long('45'), 
        executionTimeMillisEstimate: Long('2') 
      } 
    }, 
    { 
      '$set': { x: '$y' }, 
      nReturned: Long('45'), 
      executionTimeMillisEstimate: Long('2') 
    }, 
    { 
      '$set': { a: '$b' }, 
      nReturned: Long('45'), 
      executionTimeMillisEstimate: Long('2') 
    }, 
    { 
      '$project': { a: true, c: { '$add': [ '$d', '$e' ] }, _id: false }, 
      nReturned: Long('45'), 
      executionTimeMillisEstimate: Long('2') 
    } 
    /* ... */ 
  ]
}
```

Aquí puedes ver las etapas ejecutadas. La primera etapa se llama `$cursor`, aunque parece que está ejecutando la etapa `$match`. Te muestra qué campos está devolviendo en el campo `transformBy`, y puedes ver que las etapas `$set` y `$project` prácticamente no consumieron tiempo, ya que cada etapa muestra el tiempo acumulado invertido hasta ella misma, lo que significa que cada una de las etapas distintas de `$cursor` tardó 0 milisegundos en ejecutarse.

---

### Sección 2: Técnicas de optimización

Veamos varias técnicas de optimización y cómo pueden ayudar a que tu canalización se ejecute más rápido.

#### Filtrar datos de forma temprana

Si bien MongoDB reordena automáticamente las etapas, comprender los principios detrás de estas reordenaciones puede ayudarte a escribir canalizaciones más eficientes. La idea general es reducir el volumen de datos lo antes posible:

- **Coloca `$match` lo antes posible** y asegúrate de que pueda ser respaldado por un índice, lo que garantizará que solo los documentos necesarios entren en la canalización desde el principio, reduciendo la cantidad de documentos que deben leerse de la caché (o peor aún, del disco) y procesarse.
- **Coloca `$sort` lo antes posible** en la canalización y asegúrate de que pueda ser respaldado por un índice.
- **Evita etapas `$project` tempranas** para preservar la optimización de la canalización. No es necesario eliminar manualmente los campos que no se utilizarán. Esto es algo que la etapa de optimización de la canalización ya hace automáticamente por ti al examinar qué campos está usando tu canalización y evitar recuperar campos no utilizados. Esta optimización automática de la canalización puede verse frustrada involuntariamente al añadir una etapa de inclusión explícita innecesaria de `$project` al inicio, así que no uses `$project` hasta el final de la canalización para renombrar o remodelar los resultados en la estructura que espera el cliente.

MongoDB puede combinar ciertas etapas en una sola etapa más eficiente. Esta coalescencia reduce la sobrecarga y acelera la ejecución. Como mejor práctica, puedes agrupar operaciones similares tú mismo y evitar etapas innecesarias para ayudar al optimizador a hacer su trabajo, pero no pases demasiado tiempo en ello, ya que algunas de estas etapas ya pueden ser muy rápidas. Por otro lado, algunas etapas pueden acelerarse significativamente haciendo lo correcto:

- Cuando la etapa `$sort` va inmediatamente seguida de una etapa `$limit`, MongoDB optimiza esto combinándolas y rastreando solo los $N$ documentos ordenados principales. Esto reduce significativamente el uso de memoria para la ordenación. Esto se conoce como una **ordenación top-N** (*top-N sort*), y es infinitamente más eficiente que ordenar todo el conjunto de datos y luego conservar solo los $N$ valores principales.
- Múltiples etapas `$match` adyacentes normalmente se fusionan en una sola etapa `$match`, combinando sus condiciones de filtro con un `AND` implícito, por lo que no deberías necesitar combinarlas tú mismo. Pero asegúrate de tener un índice compuesto para respaldar las condiciones en el filtro combinado.

En general, cuando las etapas que el sistema de consultas de MongoDB puede optimizar se colocan al principio de la canalización, se empujan hacia abajo al subsistema de consultas, y solo los documentos que devuelve la consulta se procesan en la canalización. Al mirar la salida de `explain`, esto generalmente se manifestará haciendo que la primera etapa sea `$cursor`, la cual absorberá todas las etapas tempranas, como `$match`, `$sort` y `$limit`. En los casos en que no haya más etapas de agregación y la canalización completa se pudiera haber expresado como un comando `find`, en realidad se ejecutará de la misma manera que el comando `find` equivalente, y `explain` no mostrará etapas de agregación adicionales.

En esta sección, viste cómo ciertas etapas pueden empujarse hacia abajo al subsistema de consultas cuando se colocan al principio de la canalización. Deben optimizarse de la misma manera que las consultas equivalentes. Veamos ahora algunas de las otras etapas y escenarios potencialmente desafiantes.

#### Evitar $unwind y $group innecesarios

La etapa `$unwind` se utiliza para desestructurar arrays, y a menudo se malinterpreta como un enemigo del rendimiento, pero en realidad no es intrínsecamente lenta ni problemática. El desafío surge de lo que se hace con sus resultados. Cuando se desestructura o aplana un array para aplicar algunas etapas a los documentos resultantes, pero luego los resultados se agrupan nuevamente (usando `$group`) con `"$_id"` como clave de grupo (reconstruyéndolos de nuevo en los documentos originales), casi siempre se trata de un error al haber usado `$unwind` + `$group`. En su lugar, se deberían haber utilizado una o más expresiones de procesamiento de arrays en los documentos sin desestructurarlos.

La expresión `$map` te permite manipular cada elemento de un array y devuelve un array con los resultados, permitiendo transformar los elementos del array en su lugar (*in place*). Otras expresiones de arrays incluyen `$filter`, que devuelve solo los elementos del array que satisfacen una condición dada; `$sortArray` para ordenar los elementos del array; y `$reduce` para agregar elementos del array dentro de un documento sin necesidad de desenrollarlo.

A veces, por supuesto, desestructurar antes de `$group` es la única opción correcta, particularmente cuando necesitas agrupar por elementos individuales de un array a través de múltiples documentos. En tales casos, si no pretendes conservar todos los elementos, puedes usar `$match` con `$elemMatch` sobre el elemento del array antes de `$unwind`. Esto te permite utilizar un índice en el campo del array para mejorar el rendimiento.

#### Diseñar operaciones $group eficientes

La etapa `$group` puede ser intensiva en memoria, especialmente con claves de agrupación de alta cardinalidad o cuando cada documento de grupo va a ser grande. `$group` debe mantener el estado actual para cada grupo único que encuentra. Si el campo por el que estás agrupando (el campo `_id` dentro de `$group`) tiene muchos valores únicos, esta etapa podría necesitar almacenar más datos en memoria de los que tiene permitidos (por defecto, 100 MB es el límite de memoria para cualquier etapa individual, del cual hablaremos en breve).

Para controlar el tamaño del grupo, conserva únicamente los campos y valores que sean necesarios en la agrupación y evita usar `$push` con documentos entrantes completos a menos que sea absolutamente necesario.

Diferentes acumuladores también pueden tener diferentes características de rendimiento. Acumuladores como `$sum`, `$avg`, `$min`, `$max`, `$first` y `$last` son generalmente eficientes, ya que solo necesitan mantener un único valor acumulado continuo por grupo. Por el contrario, `$push` y `$addToSet` serán más intensivos en memoria cuando acumulan muchos elementos en arrays, especialmente cuando se trata de elementos grandes.

Si la entrada a `$group` ya está ordenada por la clave de grupo y otro valor, el motor puede optimizar algunos grupos sin almacenar todas las claves de grupo distintas en memoria simultáneamente. Por ejemplo, usar un `$sort` descendente seguido de `$group` con `$first` para encontrar el valor más alto por grupo es significativamente más eficiente que hacer que una etapa `$group` use `$max` para calcular el mismo valor más alto. Por supuesto, esta optimización se basa en tener el índice sobre los valores de `$group` + `$first` para usar:

```javascript
db.coll.explain("executionStats").aggregate([ 
  {$sort:{state:1, groupId:1}}, 
  {$group:{_id:"$state", firstGroup:{$first:"$groupId"}}} 
]) 

{ 
  "stages" : [ 
    { 
      "$cursor" : { 
        "queryPlanner" : { 
          "namespace" : "test.coll", 
          "optimizationTimeMillis" : 0, 
          "winningPlan" : { 
            "isCached" : false, 
            "stage" : "PROJECTION_COVERED", 
            "transformBy" : { "groupId" : 1, "state" : 1, "_id" : 0 }, 
            "inputStage" : { 
              "stage" : "DISTINCT_SCAN", 
              "keyPattern" : { "state" : 1, "groupId" : 1 }, 
              "indexName" : "state_1_groupId", 
              // ... 
            }
          }
        }
      }
    }
  ]
}
```

La salida de `explain` muestra que se utiliza el plan `DISTINCT_SCAN` para encontrar el primer valor de cada grupo.

#### Evitar problemas comunes de rendimiento con $lookup

La etapa `$lookup` permite realizar uniones entre colecciones, pero puede ser un cuello de botella en el rendimiento si no se utiliza con cuidado. Comprender dos tipos de `$lookup` es crucial:

- **Búsquedas por campo local/externo (*Local/foreign field lookups*):** La forma estándar que utiliza `localField` y `foreignField` compara campos entre colecciones mediante la semántica habitual de `find`. MongoDB las ejecuta de la misma manera que si tuvieras una etapa `$match` como primera etapa de la canalización interna, que utiliza el valor de `localField` en `find` con la condición `{foreignField: {$eq: <valor-localField>}}` cuando `localField` es un escalar, o `{foreignField: {$in: <array-localField>}}` cuando el valor de `localField` es un array. Esto permite que todos los índices en la colección externa (`from`) se utilicen de la misma manera que se utilizan en comandos normales de `find` con los operadores `$eq` o `$in`.
- **Uso de la opción `pipeline` para uniones avanzadas:** La opción `pipeline` se puede utilizar junto con la sintaxis de campo local/externo para agregar más etapas que implementen condiciones de unión adicionales, reduzcan el tamaño de los documentos devueltos (que van a parar al array `as`) y realicen cualquier otro procesamiento que requiera la unión.
- **Búsquedas expresivas (*Expressive lookups*):** Al no usar `localField` ni `foreignField` y usar solo la opción `pipeline`, normalmente se especifican las condiciones de unión en una etapa `$match` explícita que debe ser la primera en la subcanalización, y se puede hacer referencia a campos de los documentos de entrada (asignados a variables en la opción `let`). Cuando no hay ninguna condición que dependa de los campos de los documentos de entrada, esto da como resultado una **subconsulta no correlacionada** (*uncorrelated subquery*), que solo se ejecuta una vez y cuyos resultados se almacenan en caché, en lugar de ejecutarse una vez por cada documento entrante en la canalización. Esta sintaxis solo debe usarse cuando no haya una condición de unión por igualdad.

##### $lookup estándar frente a expresivo

La única diferencia entre las búsquedas estándar y expresivas es que una de ellas incluye `localField` y `foreignField`, mientras que la otra no. Ambas pueden especificar `pipeline` para añadir etapas a la ejecución de `$lookup`.

Para las formas con `localField` y `foreignField`, la optimización más crítica es **tener un índice en `foreignField` en la colección externa (`from`)**. Esto permite a MongoDB encontrar eficientemente los documentos coincidentes. Si los documentos externos son grandes pero solo necesitarás unos pocos campos, usa `$project` como la última etapa dentro de la agregación definida en el campo `pipeline` para conservar únicamente los campos necesarios. Si esperas que se devuelva solo un valor en el campo `as` y no deseas conservarlo como un array de un solo elemento, es totalmente gratuito desde el punto de vista del rendimiento hacer que a `$lookup` le siga inmediatamente la etapa `$unwind` sobre el campo `as`, ya que el optimizador absorberá la etapa `$unwind` dentro de la ejecución de `$lookup`. Existen optimizaciones adicionales disponibles si planeas usar `$unwind` en el array `as`; por ejemplo, una etapa `$match` sobre `"as.field"` que sigue a la combinación de `$lookup` y `$unwind` también se empujará hacia abajo dentro de `$lookup` como un filtro adicional:

```javascript
db.a.explain().aggregate([ 
  { 
    $lookup:{ 
      from: "b", 
      localField: "a._id", 
      foreignField: "_id", 
      as: "details" 
    }
  }, 
  {$unwind:"$details"}, 
  {$match:{"details.date":{$gt:ISODate("2025-05-20T00:00:00.000Z")}}} 
]) 

{ 
  "stages" : [ 
    {"$cursor" : { 
      "queryPlanner" : { 
        // ... 
      }, 
      // ... 
    }}, 
    {"$lookup" : { 
      "from" : "b", 
      "as" : "details", 
      "localField" : "a._id", 
      "foreignField" : "_id", 
      "let" : { }, 
      "pipeline" : [ 
        {"$match" : { 
          "date" : {"$gt":ISODate("2025-05-20T00:00:00Z")} 
        }} 
      ], 
      "unwinding" : { 
        "preserveNullAndEmptyArrays" : false 
      } 
    }} 
  ]
}
```

La salida de `explain` muestra que las etapas `$unwind` y `$match` son absorbidas dentro de la etapa `$lookup`.

Usa la opción de subcanalización expresiva con `$lookup` únicamente cuando no haya ninguna condición de igualdad en la unión. En este caso, asegúrate de que la primera etapa en la subcanalización sea una etapa `$match` que use campos indexados en la colección externa. Es probable que la etapa `$match` use la sintaxis `$expr` para incorporar variables de cada documento de entrada que hayas definido mediante `let`, así que asegúrate de que el campo o los campos referenciados en la colección externa estén en un índice.

#### Uso eficiente de $project y $addFields

`$project` y `$addFields` sirven para diferentes propósitos y tienen diferentes implicaciones de rendimiento:

- **Usa `$project` para inclusión** cuando necesites remodelar documentos controlando explícitamente qué campos incluir y cómo nombrarlos, generalmente solo como la última etapa de la canalización.
- **Usa `$project` para exclusión** cuando desees eliminar varios campos. Puedes usar su alias `$unset` en este caso para mayor claridad.
- **Usa `$addFields` (o su alias `$set`)** cuando desees agregar nuevos campos o actualizar/calcular campos existentes manteniendo todos los demás campos existentes sin cambios. `$addFields` también se puede usar para eliminar campos al mismo tiempo, asignando al campo innecesario el valor `$$REMOVE`.

Para cálculos muy complejos, puede resultar más claro dividir el trabajo en varias etapas, cada una realizando una parte del cálculo. Esto también puede mejorar la legibilidad y la mantenibilidad. No es estrictamente necesario hacerlo, ya que usar la expresión `$let` y crear variables temporales en tu etapa `$addFields` puede facilitar la escritura de expresiones muy complejas, pero múltiples etapas `$set` secuenciales no aumentarán significativamente el tiempo de ejecución en tu canalización, y probablemente no lo incrementarán de una manera medible.

Tener en cuenta todas estas técnicas será de gran ayuda cuando el tamaño de tu conjunto de datos crezca significativamente.

---

### Sección 3: Trabajando con grandes conjuntos de datos

El marco de agregación de MongoDB está diseñado para manejar desde colecciones pequeñas hasta conjuntos de datos masivos. Pero a medida que tus datos crecen, también lo hacen los desafíos. Exploremos estrategias para trabajar con grandes conjuntos de datos y mantener tus canalizaciones funcionando sin problemas.

#### Límites de la canalización de agregación

MongoDB impone varios límites para evitar que tus agregaciones se descontrolen:

- **Restricciones de tamaño de resultado:** Cada documento en el resultado debe adherirse al límite de 16 MB. El límite de tamaño máximo del documento también se aplica a los documentos que fluyen entre etapas. La etapa `$facet` solo puede devolver un único documento, que no puede ser mayor de 16 MB.
- **Límite de número de etapas:** Las canalizaciones pueden tener hasta 1.000 etapas. Si alcanzas este límite, ¡probablemente sea el momento de replantear tu enfoque!
- **Límite de memoria:** Las etapas de agregación individuales están limitadas de forma predeterminada a **100 MB de RAM**. Si una etapa supera este umbral, la operación de agregación utilizará archivos temporales en disco automáticamente, ya que `allowDiskUse` está habilitado de forma predeterminada desde MongoDB versión 6.0. Esta opción se puede deshabilitar si es necesario por razones de rendimiento, pero en ese caso las canalizaciones con etapas que superen este umbral fallarán y devolverán un error.

Estos límites están diseñados para proteger tu sistema de cargas de trabajo descontroladas, no para restringir un desarrollo bien planificado. Al comprenderlos y trabajar dentro de ellos, puedes diseñar canalizaciones de agregación que sean tanto eficientes como confiables, incluso a gran escala.

#### Gestión de restricciones de memoria con allowDiskUse

Las etapas bloqueantes como `$group` o un `$sort` sin indexar pueden ser consumidoras intensivas de memoria y, debido a eso, tienen un límite de memoria de 100 MB por defecto. Cuando alcanzas ese límite, los datos que se mantienen en memoria se vuelcan automáticamente al disco mediante archivos temporales. Este comportamiento está controlado por la opción `allowDiskUse`, que por defecto está establecida en `true`. Tienes dos opciones para evitar el uso de disco en las ordenaciones:

1. **Optimizar tu canalización** para reducir el uso de memoria (el mejor enfoque para el rendimiento).
2. **Deshabilitar explícitamente el uso de disco** con `allowDiskUse: false`, si prefieres que las operaciones fallen con un error antes que ralentizarse al tener que leer y escribir en disco.

Si bien tener `allowDiskUse` habilitado de forma predeterminada proporciona una red de seguridad para operaciones intensivas en memoria, es importante tener en cuenta que la I/O de disco es significativamente más lenta que las operaciones en memoria. Es posible que desees deshabilitarlo explícitamente configurando `allowDiskUse: false` en escenarios donde la baja latencia sea crítica y sea preferible que las operaciones fallen rápidamente (*fail fast*) en lugar de volverse potencialmente lentas debido al uso de disco.

#### Etapas bloqueantes y consideraciones sobre el uso de memoria

Solo ciertas etapas de agregación están sujetas a este límite; todas ellas son etapas bloqueantes:

- **Operaciones `$sort` sin indexar en grandes conjuntos de datos:** Ordenar una gran cantidad de documentos sin el beneficio de un índice y sin un `$limit` inmediato después requiere que todos los documentos a ordenar se mantengan en memoria.
- **`$group` con claves de alta cardinalidad o documentos de resultados grandes:** Si los campos utilizados en el `_id` de una etapa `$group` tienen muchos valores únicos y/o si cada agrupación tiene que mantener una gran cantidad de datos, la etapa necesita mantener una gran cantidad de datos para cada grupo distinto en memoria.
- **`$bucket`, `$bucketAuto` y `$setWindowFields`:** Estas etapas son variantes de `$group` y pueden consumir una memoria considerable bajo las mismas circunstancias que `$group`.

No todas las etapas bloqueantes pueden o suelen superar este límite de etapa. Por ejemplo, `$count` es una etapa bloqueante que necesita contar todos los documentos entrantes, pero dado que solo genera un único documento como resultado, su uso de memoria es trivialmente diminuto. La etapa `$sortByCount` es una etapa bloqueante que agrupa toda su entrada en documentos pequeños que contienen solo dos campos, pero luego tiene que ordenarlos en memoria. Si no especificas una etapa `$limit` después de `$sortByCount` y tienes bastante más de 1 millón de valores de clave de grupo distintos, el resultado podría superar los 100 MB, pero ese escenario es muy poco probable, ya que probablemente usarías `$limit` en lugar de devolver millones de resultados al cliente.

---

### Sección 4: Agregación en entornos distribuidos

El particionamiento (*sharding*), que cubriremos en el **Capítulo 6: Sharding**, es el ingrediente secreto de MongoDB para escalar horizontalmente, pero añade una capa de complejidad a las canalizaciones de agregación. Cuando tus datos están distribuidos en múltiples shards, comprender cómo funciona la agregación en este entorno distribuido es clave para mantener el rendimiento y evitar cuellos de botella.

#### Optimización de la agregación para colecciones particionadas

En un clúster particionado, las canalizaciones de agregación se pueden ejecutar en paralelo a través de los shards. MongoDB intenta empujar la mayor cantidad de trabajo posible a cada shard que contiene los datos necesarios para la agregación, minimizando la cantidad de datos que deben transferirse a través de la red.

- **Agregaciones dirigidas (*Targeted aggregations*):** Si una consulta de agregación se puede satisfacer con datos que residen en un solo shard (o un subconjunto de shards), `mongos` enrutará la consulta únicamente a los shards relevantes. Este es el escenario más eficiente, ya que minimiza la comunicación entre shards y la sobrecarga de coordinación. Esto ocurre normalmente cuando la consulta incluye un filtro sobre la clave de partición (*shard key*), o cuando la colección que se está agregando solo reside en uno o en un pequeño subconjunto de shards.
- **Operaciones de dispersión y recolección (*Scatter-gather*):** Si la agregación no se puede dirigir (por ejemplo, no hay filtro en la clave de partición y los datos residen en múltiples shards), `mongos` realiza una operación de dispersión y recolección. Envía la primera parte de la canalización a todos los shards que contienen datos para la colección de destino. Luego, `mongos` recopila los resultados y los fusiona ejecutando el resto de la canalización él mismo. También hay escenarios donde la etapa de combinación debe ocurrir en un shard seleccionado en lugar de en `mongos`.

La elección de la clave de partición puede encumbrar o arruinar el rendimiento de tu agregación. Una clave de partición bien elegida puede permitir que muchas consultas de agregación se dirijan a un solo shard, mejorando drásticamente el rendimiento. Por el contrario, una clave de partición mal elegida puede hacer que la mayoría de las agregaciones se conviertan en operaciones de dispersión y recolección, aumentando la latencia y la carga en el clúster.

#### Comprensión de operaciones locales en el shard frente a operaciones combinadas

No todas las etapas de la canalización son iguales. Algunas se pueden ejecutar en shards individuales, mientras que otras deben combinarse en `mongos`. Utiliza el comando `explain()` para determinar dónde se ejecuta cada etapa. La salida mostrará cómo se divide la canalización y qué partes se ejecutan en los shards y cuáles en `mongos`.

Todas las etapas de transmisión continua pueden ejecutarse en los shards, así como las primeras partes de las etapas bloqueantes. En algunos casos especiales, incluso `$group` puede ejecutarse completamente en un shard, si estás agrupando por la clave de partición. La parte final de la primera etapa bloqueante que no pueda ejecutarse completamente en el shard, y todas las etapas que le siguen, tendrán que ejecutarse en la ubicación de fusión, que generalmente es `mongos`.

Mantén la mayor cantidad de procesamiento posible en los shards para reducir el tráfico de red y acelerar tu canalización. Si una agregación puede ejecutarse completamente en un solo shard, evita la latencia de red y la sobrecarga de fusión en `mongos`.

Si tienes una etapa `$group` y la clave de grupo es (o incluye) la clave de partición, cada shard puede realizar la operación de agrupación completa localmente, con la canalización continuando de forma local, y `mongos` solo necesita devolver los resultados al cliente sin procesamiento adicional. Si la clave de grupo es diferente, o si hay otra etapa bloqueante, los shards realizan la parte inicial de esa etapa y `mongos` realiza una fusión final y todas las etapas siguientes, lo que supone más trabajo para `mongos`.

Las fusiones son frecuentemente inevitables, pero puedes minimizar su impacto. Las etapas tempranas en tu canalización (`$match`) deben filtrar documentos agresivamente. Cuantos menos datos envíe cada shard a `mongos` para la combinación, más rápida será la operación de fusión.

#### Monitorización y creación de perfiles del rendimiento de la agregación

Incluso la canalización de agregación diseñada con más cuidado puede encontrarse con problemas de rendimiento. Por eso, la monitorización y el análisis de perfiles son habilidades esenciales para cualquier profesional de MongoDB.

Viste brevemente cómo el método `explain()` es tu ventana al funcionamiento interno de una canalización de agregación. Revela el plan de ejecución, mostrando cómo se procesa cada etapa, qué índices se utilizan y dónde ocurre el trabajo más pesado. Mostraremos mucho más sobre `explain` en el **Capítulo 12: Conceptos Avanzados de Consultas e Indexación**.

Para obtener la salida de `explain` para una agregación, añade `.explain()` al nombre de tu colección antes del comando `aggregate()`, usa la opción `{explain: true}` dentro de `aggregate`, o en `mongosh`, añade `.explain()` al final de tu método `aggregate`. Los modos de detalle comunes incluyen los siguientes:

- **`explain("queryPlanner")`:** Muestra el plan seleccionado por el optimizador de consultas, incluidas las etapas tal como se ejecutarán y cómo se utilizan los índices.
- **`explain("executionStats")`:** Ejecuta la consulta y devuelve estadísticas detalladas sobre la ejecución, como el número de documentos devueltos (`nReturned`), el total de documentos examinados (`totalDocsExamined`), el tiempo total de ejecución después de cada etapa (`executionTimeMillis`) y el uso de índices.
- **`explain("allPlansExecution")`:** Igual que `executionStats`, pero incluye información y estadísticas adicionales sobre los planes de consulta rechazados en la etapa `$cursor`.

El objetivo principal de usar `explain()` es encontrar oportunidades de mejora. Busca `COLLSCAN` (escaneo de colección) como un `inputStage` para operaciones `$match` o `$sort` donde esperabas un `IXSCAN` (escaneo de índice). `COLLSCAN` significa que MongoDB tuvo que leer todos los documentos de la colección para encontrar los relevantes, lo cual suele ser ineficiente.

Las etapas como `$group` o `$sort` que muestran un alto aumento en `executionTimeMillis` respecto a la etapa anterior y procesan muchos documentos pueden ser intensivas en memoria. Los valores altos de `totalDocsExamined` en comparación con `nReturned` para una etapa `$match` sugieren que el filtro no es muy selectivo o no está utilizando un índice de manera efectiva.

Puedes ver si la etapa `$lookup` utilizó índices y, de ser así, cuán eficiente fue. También puedes asegurarte de que los índices utilizados sean los que esperabas que se seleccionaran y, si no es así, puedes comprobar si tienes índices redundantes que se puedan eliminar. También puedes ver si una etapa bloqueante se desbordó a disco y cuánto espacio de disco utilizó. Si la operación fue completamente en memoria, puedes ver cuánta memoria se utilizó y si puede estar acercándose al límite de 100 MB, punto a partir del cual las cosas se ralentizarán considerablemente.

La experiencia y la elaboración de perfiles suelen revelar patrones comunes que conducen a problemas de rendimiento.

#### Utilización de vistas materializadas

A veces, una agregación compleja será más lenta que el SLA requerido para devolver sus resultados, en cuyo caso puedes ejecutar la agregación periódicamente para almacenar en caché sus resultados en otra colección, la cual los clientes pueden consultar directamente.

Utiliza `$out` o `$merge` para almacenar resultados intermedios, ya que estas etapas escriben los resultados de la canalización de agregación en una colección especificada, que luego se puede consultar, indexar o utilizar como entrada para agregaciones posteriores.

---

### Sección 5: Resumen

Sinteticemos lo que has aprendido en este capítulo en principios clave que te ayudarán a construir canalizaciones de agregación potentes y de alto rendimiento:

1. **Filtra temprano:** La optimización más impactante que puedes hacer suele ser la más simple. Cada documento que puedas excluir de forma temprana significa menos trabajo para cada etapa posterior. Esto no se trata solo de añadir una etapa `$match` al principio, aunque esa es la optimización de mayor impacto. También se trata de añadir `$limit` cuando sabes que no vas a usar todos los documentos para minimizar el flujo de datos, no crear campos que no vayas a usar y revisar tu canalización con `explain` para verificar que solo los datos necesarios se pasen de etapa en etapa.
2. **Aprovecha los índices estratégicamente:** Los índices no son solo para operaciones `find()`; son vitales para el rendimiento de la agregación. Por ejemplo, las etapas iniciales `$match` pueden usar índices al igual que las consultas regulares; las operaciones `$sort` tempranas usarán índices cuando sea posible; `$lookup` usará índices en las colecciones `from`; y algunas operaciones `$group` pueden aprovechar índices. La clave es asegurarse de que la estructura de tu canalización permita a MongoDB usar esos índices. Por ejemplo, cuando necesites tanto filtrado como ordenación, asegúrate de tener un índice compuesto que admita ambas operaciones.
3. **Diseña pensando en el particionamiento (Sharding):** En un entorno particionado, comprender cómo se distribuyen las etapas de agregación a través de los shards puede ser determinante para el rendimiento. Para obtener los mejores resultados, filtra por la clave de partición de forma temprana para dirigirte solo a shards específicos, minimiza la cantidad de shards involucrados y sé consciente de qué etapas fuerzan una combinación (es decir, detienen la ejecución paralela).
4. **Monitoriza y mide el rendimiento:** Sigue experimentando, midiendo y refinando tu enfoque. La canalización más elegante no es necesariamente la que tiene menos etapas; es la que equilibra la legibilidad, la mantenibilidad y el rendimiento para ofrecer información de manera precisa y eficiente.

Con tu procesamiento de datos optimizado, es hora de dirigir nuestra atención a las vías que transportan tus datos.

El próximo capítulo explora la replicación, la preferencia de lectura (*read preference*) y la garantía de escritura (*write concern*), elementos esenciales para mantener la disponibilidad, consistencia y rendimiento de los datos en sistemas distribuidos.
