# Parte 1: Fundamentos y Arquitectura de MongoDB

## Capítulo 3: Índices

¿Cuál es la operación más común en una base de datos? Es una consulta, o la lectura de un solo documento o de varios documentos. Insertamos documentos una vez, los actualizamos algunas veces y los leemos con mucha frecuencia. Por lo tanto, es importante asegurarse de que esas lecturas sean lo más rápidas posible.

En este capítulo, aprenderás a utilizar índices para mejorar el rendimiento de tus consultas. Comenzarás entendiendo qué son los índices y cómo los utiliza MongoDB. Luego, explorarás los planes de consulta (*query plans*) y cómo interpretarlos para identificar operaciones lentas o ineficientes. También practicarás la creación y el uso de índices para acelerar consultas y verás cómo MongoDB elige qué índice utilizar. Al final de este capítulo, podrás tomar decisiones fundamentadas sobre cuándo y cómo usar índices para optimizar el rendimiento.

Este capítulo cubrirá los siguientes temas:

- Los índices y los tipos de índices que admite MongoDB
- Cardinalidad, selectividad y cómo afectan a los índices
- Buenas prácticas para optimizar índices compuestos
- Por qué los índices parciales y las consultas cubiertas por índices son importantes para el rendimiento

---

### Sección 1: Introducción a los índices

Comencemos examinando un ejemplo básico. Supongamos que tienes una colección de pedidos y deseas encontrar el pedido con el valor de ID 295:

```javascript
db.orders.find({ orderId: 295 })
```

Sin un índice, MongoDB tiene que examinar cada documento de la colección para verificar si tiene un campo `orderId` y luego comprobar si su valor es 295. Para una colección con millones de documentos, esto puede ser dolorosamente lento. Da como resultado una complejidad temporal de $\mathcal{O}(n)$, lo que significa que el tiempo que toma crece linealmente con el número de documentos.

Esto es análogo a empacar todo en cajas para una mudanza. Si no te tomas el tiempo de organizar, agrupar y etiquetar las cajas, encontrar un artículo específico más tarde implicará buscar a través de todo. Esto no es muy eficiente, aunque te ahorra tiempo al empacar. Los índices de bases de datos funcionan de la misma manera. Tienes que decidir si es más importante dedicar tiempo a organizar y etiquetar elementos al empacar (escribir) o si puedes permitirte tomar tiempo adicional al buscar un elemento (leer). En la mayoría de los casos, la decisión inteligente es dedicar un poco de tiempo al principio para que encontrar las cosas sea más fácil después.

#### ¿Qué es un índice?

En el mundo de las bases de datos, un índice es una estructura de datos que te permite encontrar registros rápidamente sin escanear toda la colección. MongoDB utiliza un tipo de estructura de datos llamada **árbol B** (*B-tree*) para la mayoría de sus índices.

Un árbol B es una estructura de datos de árbol autoequilibrado que mantiene los datos en orden y permite diversas operaciones en tiempo logarítmico, es decir, $\mathcal{O}(\log n)$. Esto significa que a medida que tus datos crecen, el tiempo para encontrar un documento aumenta mucho más lentamente en comparación con un escaneo de colección (*collection scan*), que escala linealmente con el tamaño de tus datos, o tiempo $\mathcal{O}(n)$.

Echemos un vistazo por debajo del capó. Si creamos un índice en nuestro campo `orderId`, el árbol B simplificado podría parecerse a la **Figura 3.1**:

> **Figura 3.1:** Vista simplificada del árbol B en el campo `orderId`.

Al buscar el ID de pedido 295, MongoDB seguiría estos pasos:

1. Comenzar en el nodo raíz, `[200]`.
2. Comparar 295 con 200. Como $295 > 200$, ir a la derecha.
3. Llegar al nodo `[300]`.
4. Comparar 295 con 300. Como $295 < 300$, ir a la izquierda.
5. Llegar al nodo `[250]`.
6. Comparar 295 con 250. Como $295 > 250$, ir a la derecha.
7. Continuar hacia la derecha hasta encontrar 295 o determinar que no existe.

Este proceso toma tiempo $\mathcal{O}(\log n)$, lo cual es drásticamente más rápido que el tiempo $\mathcal{O}(n)$ requerido para un escaneo de colección.

Los nodos hoja almacenan los valores indexados, así como punteros (`recordId`) a los documentos que contienen esos valores. Por lo tanto, cuando llegamos al nodo hoja que contiene el valor 295, encontramos el `recordId` asociado, que es un puntero o referencia a la ubicación real del documento. Si varios documentos comparten el mismo valor, el nodo hoja contiene múltiples identificadores de registro. Un árbol B suele tener más de dos ramas desde cada nodo y, al igual que un árbol B+ típico, los árboles B de MongoDB solo tienen datos en los nodos hoja; los nodos internos son solo para navegación.

Curiosamente, la estructura de datos específica utilizada no es tan importante como el hecho de que los valores indexados se almacenen en una estructura ordenada que se pueda buscar y recorrer eficientemente en orden. Si piensas en un índice como una lista ordenada o un árbol de búsqueda binaria, no estás muy lejos. Lo importante es que puedes acceder fácilmente a los datos y encontrarlos en orden, y debido a que están ordenados, es relativamente rápido (tiempo $\mathcal{O}(\log n)$) saltar a un valor particular o rango de valores.

#### Eficiencia de recursos y compensaciones (Trade-offs)

Los índices no sirven solo para acelerar las consultas; también son clave para utilizar los recursos de tu sistema de manera eficiente. Cuando realizas un escaneo completo de colección, estás forzando a MongoDB a cargar toda la colección en memoria (específicamente, en la caché de WiredTiger). Esto no solo toma más tiempo, sino que también consume un recurso limitado (memoria caché) y puede causar una gran cantidad de I/O de disco debido a la rotación constante (*churn*).

Alternativamente, cuando utilizas un índice, MongoDB solo necesita cargar las partes relevantes del índice (típicamente más pequeñas que una colección) y luego recuperar el documento o documentos específicos que coincidan con los criterios de consulta. Esto ahorra valiosa memoria e IOPS que pueden usarse para otras operaciones, haciendo que toda tu base de datos sea más eficiente.

Más allá de búsquedas más rápidas, los índices también satisfacen los requisitos de devolver resultados en un orden específico. Si los documentos se leen en orden a partir del índice, puedes evitar costosas operaciones de ordenación en memoria. En pocas palabras, los índices aceleran las consultas, minimizan la I/O de disco, reducen los requisitos de RAM y disminuyen la carga general de la CPU.

Pero los índices no son gratuitos; existe un compromiso. Cada índice que añades requiere actualizarse atómicamente cada vez que se modifica un valor indexado, se escribe un nuevo documento o se elimina un documento existente. Esto ralentiza las operaciones de escritura. Mantener índices en memoria consume más RAM, y escribir tanto en los índices como en los documentos incrementa el uso del disco.

El impacto en el rendimiento en la latencia de escritura para cada índice puede oscilar entre un **5% y un 70%**, dependiendo de la cantidad de campos, el tamaño general y el tipo de índice, y de tu carga de trabajo según las pruebas realizadas por el equipo de rendimiento de MongoDB. No existe una fórmula fija, y la única forma confiable de saber cuánto se ve afectada tu latencia de escritura es evaluar mediante pruebas comparativas (*benchmarks*) tus datos reales y tu carga de trabajo. Por eso debes ser estratégico acerca de qué índices creas, evitar mantener índices redundantes y no limitarte a indexar todo.

#### Uso de recursos

Mencionamos que los índices requieren espacio en disco y memoria RAM, pero ¿cuánta RAM utilizan? Puedes ver el tamaño de tu índice usando `$collStats`, pero el tamaño del índice no significa necesariamente que todo él deba caber en RAM. No todos los índices son iguales en cuanto al uso de recursos. Existe el mito de que todos tus índices deben caber en RAM para lograr el mejor rendimiento, pero eso solo sería cierto si estuvieras accediendo constantemente al índice completo. Esto no tiene por qué ser necesario en una aplicación bien diseñada.

Imagina que tu aplicación procesa pedidos con identificadores que aumentan secuencialmente. Los nuevos pedidos siempre tienen IDs más altos que los existentes. En tu índice de árbol B, todas las escrituras nuevas ocurren en el lado derecho del árbol, como se muestra en la **Figura 3.2**:

> **Figura 3.2:** Árbol B con toda la actividad reciente en el lado derecho.

Los nuevos pedidos siempre se insertan en el lado derecho del índice (valores más altos), y la mayoría de las actualizaciones ocurren en pedidos recientes, sin mencionar el hecho de que los pedidos más antiguos rara vez se leen. Esto crea lo que llamamos un **índice equilibrado a la derecha** (*right-balanced index*). La parte del índice con pedidos más antiguos rara vez se accede y, por lo tanto, no se cargará en RAM y puede permanecer "fría" en disco. Solo la parte a la que se accede del índice (la parte activa que contiene datos recientes) necesita estar en memoria.

Los campos que pueden crear un índice equilibrado a la derecha incluyen cualquier elemento que aumente de forma natural, por ejemplo:

- IDs autoincrementales, como IDs de pedidos
- Marcas de tiempo (*timestamps*) y/o fechas
- Object IDs generados automáticamente por MongoDB (porque incluyen un componente de marca de tiempo como los primeros cuatro bytes)

Por el contrario, cuando indexas un valor aleatorio, los patrones de acceso abarcarán todo el árbol B, lo que eventualmente requerirá que todo el índice se cargue en memoria, haciéndolo mucho menos eficiente. Los tipos de valores aleatorios que pueden obligar a que todo el índice permanezca en RAM incluyen los siguientes:

- UUID
- La mayoría de los valores de cadena (nombres, nombres de usuario, etc.)
- Cualquier valor con hash

Por lo tanto, si bien el tamaño del índice importa, la forma en que accedes a ese índice importa aún más. Diseñar cuidadosamente tus patrones de acceso a datos puede reducir significativamente el uso de memoria y aumentar el rendimiento.

#### Conceptos erróneos comunes sobre los índices en MongoDB

Hay algunos mitos comunes sobre MongoDB (y NoSQL en general). Uno es que MongoDB es tan rápido que no necesita índices. Esto solo podría cumplirse si tu conjunto de datos es tan minúsculo que todo cabe en RAM y cada consulta es rápida, a pesar de realizar un escaneo completo de colección. Este nunca sería el caso para un sistema de producción real. Otro mito es que cada campo se indexa automáticamente. En MongoDB, solo la clave primaria (el campo `_id`) se indexa automáticamente. Para lograr un rendimiento aceptable en entornos de producción, necesitas analizar tus patrones de consulta y crear los índices secundarios adecuados en consecuencia.

---

### Sección 2: Tipos de índices en MongoDB

MongoDB ofrece múltiples tipos de índices para optimizar diferentes patrones de consulta. La mayoría de ellos utilizan árboles B, pero no todos. Este capítulo se centrará en aquellos que sí utilizan árboles B como su estructura subyacente.

#### Campo frente a atributo en los tipos de índices

El tipo de índice puede referirse tanto a qué campos estás indexando como a qué atributos asignas al índice. Lo primero especifica los campos que se almacenarán en el árbol B; lo segundo se refiere más a las propiedades del índice en su conjunto.

Echemos un vistazo a algunos de los tipos de índices más comunes.

#### Índices de campo único (Single-field indexes)

Un índice de campo único en MongoDB es un índice creado en un solo campo de una colección. Así es como creas un índice básico en un solo campo:

```javascript
db.collection.createIndex({ fieldName: 1 })
```

En la sección *¿Qué es un índice?*, ya vimos un ejemplo usando `{orderId: 1}`, que acelera las consultas para IDs de pedidos específicos, así como ordenaciones o consultas de rango por ID de pedido.

Un índice de campo único que existe en cada colección regular es el índice `_id`, que hace cumplir la unicidad, aunque no muestra explícitamente el atributo único cuando ejecutas un comando para listar los índices:

```javascript
// Command to show all indexes on collection 
db.collection.getIndexes() 

// output showing _id index only 
[ 
  { 
    "v" : 2, 
    "key" : { 
      "_id" : 1 
    }, 
    "name" : "_id_" 
  } 
]
```

Así es como puedes ver los índices que existen para una colección en particular. La mayoría de los índices que crees en la vida real no serán índices de campo único; sin embargo, cada colección regular tendrá al menos un índice por defecto: un índice único en el campo `_id`, que es la clave primaria.

#### Índices compuestos (Compound indexes)

Los índices compuestos se crean sobre múltiples campos. A continuación se muestra un ejemplo que crea un índice en tres campos:

```javascript
db.collection.createIndex({ status: 1, country: 1, zipString: 1 })
```

Los índices compuestos almacenan múltiples valores de campo de cada documento, por lo que cada entrada tiene múltiples valores concatenados. El árbol B almacena los datos ordenados por los valores combinados. Veamos un ejemplo indexando por `status`, `country` y `zip`:

| Valores para status, country y zip en tu colección | El orden en el que se almacenan estos valores en el índice |
| --- | --- |
| `"processing","US","10007"` | `"done","FR",""` |
| `"done","US","95401"` | `"done","US","14850"` |
| `"done","FR",""` | `"done","US","90210"` |
| `"done","US","90210"` | `"done","US","95401"` |
| `"done","US","14850"` | `"processing","US","10007"` |

> **Tabla 3.1:** Cómo el orden del índice afecta a la recuperación de documentos

Primero, los registros se ordenan por `status`, luego por `country` y, finalmente, por `zip`. Probablemente puedas ver que el orden de los campos cuando creas un índice compuesto es muy importante. Te permite utilizar el índice compuesto para consultar solo por el primer campo o por cualquier campo que forme parte de su prefijo. Más sobre esto en breve.

#### Índices multiclave (Multikey indexes)

Un índice multiclave no es técnicamente un tipo de índice independiente que se crea de forma explícita; sigues creando un índice en uno o más campos. Pero si alguno de esos campos contiene un array, MongoDB crea una entrada de índice para cada elemento en el array y etiqueta el índice como multiclave (*multikey*). Aquí tienes un ejemplo simple:

```javascript
// If documents have: { tags: ["electronics", "sale", "new"] } 
db.collection.createIndex({ tags: 1 }) 
// Creates index entries for "electronics", "sale", and "new" 
// all of which point to the same recordID
```

Los índices de campo único, compuestos y de otros tipos pueden etiquetarse como multiclave si cualquier campo indexado contiene un array. Volveremos a examinar las implicaciones de esto a lo largo del resto de este capítulo y nuevamente en el **Capítulo 12: Conceptos Avanzados de Consultas e Indexación**.

#### Índices dispersos (Sparse indexes)

Si especificas que el índice debe ser disperso (*sparse*), solo los documentos que tengan los campos indexados se insertarán en el árbol B. Esto contrasta con los índices regulares (no dispersos), que indexarán todos los documentos de la colección, incluso aquellos que no tengan los campos indexados.

Así es como creas un índice disperso en MongoDB:

```javascript
// sparse is an attribute of index being created 
db.collection.createIndex({a:1}, {sparse:true})
```

Lo anterior crea un índice en el campo `a`, que solo contiene documentos donde el campo `a` está presente.

Debido a la semántica de valores nulos de MongoDB Query Language (MQL), los documentos indexados de forma no dispersa en los que falta un campo se indexan igual que los documentos en los que el campo existe con un valor de `null`. En un índice disperso, una entrada nula significa que el campo está presente y establecido en `null`. Exploraremos esto más a fondo en el **Capítulo 12: Conceptos Avanzados de Consultas e Indexación**.

#### Índices comodín (Wildcard indexes)

Los índices comodín (*wildcard indexes*) te permiten especificar un índice sin conocer los nombres de los campos de antemano. Esto no es infrecuente con un esquema dinámico:

```javascript
// Index fields inside attr subdocument 
db.collection.createIndex({ "attr.$**": 1 }) 

// Sample document 
// { 
//   ..., 
//   attr: { 
//     genre: "Mystery", 
//     author: "John Smith", 
//     pages: NumberInt(298), 
//     ... 
//   } 
// } 

// query using the index 
db.collection.find({"attr.pages":{$gt:500}})
```

Esto te permite consultar usando un índice en cualquiera de los atributos almacenados bajo `attr` sin tener que crear un índice separado para cada uno de ellos. Los índices comodín son dispersos por defecto.

#### Índices parciales (Partial indexes)

A veces, es posible que solo desees indexar y consultar un subconjunto de tus documentos. Los índices parciales solo indexarán documentos que coincidan con un filtro especificado. Este comando crea un índice en dos campos, pero solo indexa documentos donde `status` es igual a `"processing"`:

```javascript
db.orders.createIndex( 
  { country: 1, dateOrdered: 1 }, 
  { partialFilterExpression: { status: "processing" } } 
)
```

Una consulta con `{status: "processing"}` entre otros predicados de consulta podrá utilizar este índice parcial.

El uso de índices parciales puede reducir significativamente el tamaño del índice y ahorrar recursos. Esto es particularmente útil cuando tus consultas se dirigen solo a una pequeña porción de la colección. Por ejemplo, si consultas frecuentemente solo documentos activos, que constituyen un pequeño subconjunto de tus datos, un índice con un filtro parcial de `{active: true}` será a la vez compacto y eficiente. Cuando un documento se actualiza a `{active: false}`, se elimina automáticamente del índice.

Esta no es una lista exhaustiva de todos los tipos y atributos de índices; puedes leer más sobre ellos en la documentación del servidor de MongoDB en [https://www.mongodb.com/docs/manual/indexes/](https://www.mongodb.com/docs/manual/indexes/).

---

### Sección 3: Diseño de índices eficientes

Los índices son una piedra angular de la estrategia de optimización del rendimiento de MongoDB, permitiendo consultas y ordenaciones rápidas y eficientes sobre grandes conjuntos de datos. Sin embargo, diseñar índices eficaces requiere más que comprender su función básica; exige una cuidadosa consideración de los patrones de consulta, la cardinalidad de los campos y las necesidades operativas. Los conceptos erróneos comunes sobre los campos de baja cardinalidad y las consultas de desigualdad a menudo engañan a los desarrolladores, pero las estrategias de indexación adecuadas pueden mejorar drásticamente el rendimiento. Los índices compuestos, la compresión de índices, las consultas cubiertas y los índices parciales proporcionan herramientas potentes para optimizar las operaciones de bases de datos, y la directriz **Igualdad, Ordenación, Rango (ESR)** simplifica decisiones complejas sobre el orden de los campos.

En esta sección, exploraremos los principios fundamentales del diseño de índices, cubriendo temas críticos como cardinalidad frente a selectividad, diseño de índices compuestos, compresión de prefijos, índices parciales y cómo los índices respaldan las canalizaciones de agregación, brindándote las herramientas para diseñar índices que maximicen el rendimiento para tu aplicación.

#### Cardinalidad y selectividad

Existe un malentendido común de que los campos de baja cardinalidad (campos con pocos valores únicos) no deben incluirse en los índices. Esto simplemente no es cierto.

La **cardinalidad** en bases de datos se refiere a cuántos valores distintos puede tener un campo en particular. Un campo booleano tiene una cardinalidad de dos: `true` o `false`. Un campo de ID único tiene una cardinalidad igual al número de documentos de la colección. El apellido tiene una cardinalidad más alta que el nombre de pila. La cardinalidad no es tan importante para la eficacia de la consulta como la **selectividad**, que es la cantidad de documentos en la colección que coinciden con un valor específico en tu consulta.

Como ejemplo, imagina una colección `orders` con un campo `status`, que puede ser `"processing"` o `"done"`. En un momento dado, menos del 0,01% de los pedidos tienen `status: "processing"` porque la mayoría de los pedidos están `"done"`. Un índice en `status` sería excelente para consultar pedidos en procesamiento porque es altamente selectivo, a pesar de que el campo tiene baja cardinalidad. Por otro lado, usar ese índice para encontrar todos los pedidos que se han completado es de ayuda limitada porque coincide con el 99,99% de todos los documentos de la colección.

Esto nos lleva a un malentendido relacionado: que las consultas de desigualdad (como `$ne`) no pueden usar índices de manera efectiva. ¡Eso es falso! Si consultas `{status: {$ne: "done"}}` sobre la misma colección `orders`, será tan selectivo como consultar `{status: "processing"}`. El motor de consultas de MongoDB lo maneja de manera ligeramente diferente (se procesa como una consulta de rango), pero al ser altamente selectivo, sigue siendo muy eficiente, aunque utilizará un plan de consulta diferente:

```javascript
// For {status:{$ne:"done"}}, the index scan uses: 
"indexBounds": { 
  "status": [ 
    "[MinKey, \"done\")", 
    "(\"done\", MaxKey]" 
  ] 
} 

// For { status: "processing" }, the index scan uses: 
"indexBounds": { 
  "status": [ 
    "[\"processing\",\"processing\"]" 
  ] 
}
```

Estos son ejemplos de salida del método `explain`, del cual hablaremos más adelante, en el **Capítulo 12: Conceptos Avanzados de Consultas e Indexación**, donde comenzaremos a depurar nuestras consultas y validar cómo nuestros índices ayudan con el rendimiento. Saber si una operación es una consulta de igualdad o de rango es muy importante para nuestro siguiente tema: el orden de los campos en índices compuestos.

#### Construcción de índices compuestos

Los índices compuestos óptimos requieren comprender cómo los utilizan las diferentes consultas. Un índice compuesto indexa múltiples campos en un orden definido, y ese orden afecta significativamente la forma en que MongoDB utiliza el índice.

Un índice compuesto en MongoDB incluye múltiples campos y ordena los documentos primero por el valor del primer campo indexado, luego por el segundo, y así sucesivamente. Internamente, está organizado como una estructura de árbol ordenada, lo que permite un recorrido eficiente cuando la consulta coincide con el comienzo del patrón de clave del índice. Por ejemplo, un índice compuesto en `{a: 1, b: 1, c: 1}` permite a MongoDB localizar eficientemente documentos que coincidan con consultas que filtran por lo siguiente:

```javascript
{ a: <value> } 
{ a: <value>, b: <value> } 
{ a: <value>, b: <value>, c: <value> }
```

Esto se conoce como **coincidencia de prefijo** (*prefix matching*). La consulta debe coincidir con el prefijo de los campos del índice para poder optar a utilizar el índice. Una consulta que omite el primer campo, como `{b: <value>}` o `{c: <value>}`, no puede usar este índice. En esos casos, MongoDB realiza un escaneo completo de colección.

Veamos un ejemplo más práctico. Supongamos que creas un índice compuesto como este: `{category: 1, price: 1, stock: 1}`.

Este índice funciona bien para consultas como `{category: "books"}` o `{category: "books", price: {$lt: 20}}`. Usar una lista ordenada puede ayudarnos a visualizar cómo se puede utilizar el índice:

```text
"books",10,399 
"books",13,205 
"books",15,11 
"books",22,0 
"pens",2,175 
"pens",5,42 
"pens",12,109 
"pens",15,98
```

Cuando la lista está ordenada por categoría y luego por precio, es fácil encontrar rápidamente todos los libros o todos los bolígrafos y, una vez que encontramos una sola categoría, es fácil encontrar el rango de "precio inferior a \$20" y devolver esos registros en orden por precio.

Sin embargo, puedes ver que si solo solicitara todos los artículos de menos de \$20 sin especificar una categoría, tendríamos que revisar cada valor de categoría, lo que haría que el índice fuera mucho menos útil. Esto se debe a que la consulta omite el campo `category`. Dado que el índice está ordenado primero por categoría, MongoDB no tiene una forma eficiente de aislar el rango relevante de documentos solo por precio. Y el índice es completamente inutilizable para responder a una consulta como "qué artículos tienen stock 0". Para esa consulta, bien podríamos hacer un escaneo de colección.

Comprender cómo funciona la coincidencia de prefijos es importante para diseñar índices compuestos que se alineen con los patrones de consulta más comunes de tu aplicación.

#### Consultas de igualdad (Equality queries)

Un patrón de consulta común implica el uso de igualdad en múltiples campos. Por ejemplo, supongamos que estás almacenando direcciones, en su mayoría en los Estados Unidos, donde se aplica lo siguiente:

- `country` suele ser `"US"` (baja cardinalidad)
- `state` tiene unas 50 posibilidades (cardinalidad media)
- `zipString` tiene más de 42.000 valores únicos (alta cardinalidad)

Supongamos que siempre consultamos con igualdad en los tres campos:

```javascript
db.collection.find({country: "US", state: "NY", zipString: "10001"})
```

¿Qué índice compuesto funcionaría mejor?
- **Opción 1:** `{ country: 1, state: 1, zipString: 1 }`
- **Opción 2:** `{ zipString: 1, state: 1, country: 1 }`

La sabiduría convencional, o tu intuición, podría sugerir la Opción 2 porque el campo más selectivo se ordena primero. Pero resulta que eso no haría que las consultas se ejecutaran más rápido. Para consultas con condiciones de igualdad en todos los campos, ambos índices funcionarán igual de bien. Este es un concepto importante que debes comprender: al seleccionar sobre todos los campos, el árbol B para la Opción 1 y la Opción 2 tendrá el mismo tamaño porque tienen que indexar la misma cantidad de documentos; por lo tanto, tendrán la misma profundidad y encontrar un valor específico requerirá exactamente el mismo tiempo $\mathcal{O}(\log n)$ para ambos.

Dicho esto, aún deberías preferir la **Opción 1** si todo lo demás es igual. Cuando los campos de baja cardinalidad (como `country`, que solo podría ser `"US"` o `"CA"`) aparecen primero, MongoDB puede comprimir secuencias largas de valores repetidos de manera más efectiva. Debido a la **compresión de prefijos**, colocar primero los campos de baja cardinalidad reducirá significativamente el tamaño del índice tanto en disco como en RAM:

```text
"country_1_state_1_zipString_1": 620 KB 
"zipString_1_state_1_country_1": 804 KB
```

¡Eso es casi una diferencia del 30% en tamaño! Índices más pequeños significan menos uso de disco, cargas más rápidas y un uso de memoria más eficiente.

Aun así, puede haber razones válidas para ordenar los campos de cierta manera. Por ejemplo, el índice de la Opción 2 puede atender consultas solo sobre `zipString` o sobre `zipString` y `state`. Por lo tanto, puede haber buenos casos de uso para elegir la Opción 2 sobre la Opción 1, pero esperar "consultas más rápidas" con igualdad en los tres campos no es uno de ellos.

Las cosas se vuelven más interesantes (y más complejas) cuando comenzamos a agregar consultas de rango y operaciones de ordenación a la mezcla.

#### Ordenaciones y consultas de rango (Sorts and range queries)

Los índices nos permiten responder eficientemente a consultas de rango porque podemos encontrar rápidamente el valor en un extremo del rango y luego avanzar a través del índice, obteniendo documentos en orden hasta alcanzar el primer valor por encima de nuestro límite superior, de la siguiente manera:

> **Figura 3.3:** Uso de índices para consultas de rango y ordenación eficientes.

Para una consulta sobre `{field: {$gt: 205, $lt: 290}}`, encontramos nuestro rango inferior, 205, y luego recorremos a lo largo de los nodos hoja hasta encontrar un valor mayor que nuestro rango superior, 290. Observa que estamos obteniendo estos valores en orden desde el índice, por lo que si la consulta tuviera `sort: {field: 1}`, obtendríamos los valores en orden clasificado "gratis". Si la expresión de ordenación fuera `{field: -1}`, comenzaríamos buscando primero 290, el valor superior del rango, y luego escanearíamos el índice de derecha a izquierda (es decir, hacia atrás en lugar de hacia adelante) hasta pasar 205, el límite inferior, lo que nos daría los valores en orden descendente.

¿Qué sucede si tenemos una consulta de igualdad en un campo y una consulta de rango en otro campo? Veamos el índice en `{category: 1, price: 1}` y la consulta `{category: "books", price: {$lt: 20}}`. Ya vimos que podemos encontrar fácilmente documentos con igualdad en `category` y rango (u ordenación) en `price`:

```text
"books",10 
"books",13 
"books",15 
"books",22 
"pens",2 
"pens",5 
"pens",12 
"pens",15
```

Dado que el campo de igualdad viene primero, podemos navegar directamente a la parte del árbol ordenado que coincide con ese valor, y el segundo campo permanece en orden, por lo que aplicar un filtro de rango es igual de directo. Pero, ¿qué sucede si el índice está en `{price: 1, category: 1}`, lo que significa que el filtro de rango está en el primer campo y la igualdad en el segundo campo?

El índice ahora se vería así:

```text
2,"pens" 
5,"pens" 
10,"books" 
12,"pens" 
13,"books" 
15,"books" 
15,"pens" 
22,"books"
```

En este índice, cuando navegamos al rango del índice donde el precio es menor que 20, encontraremos que la categoría está mezclada. Esto significa que tendremos que escanear más entradas de índice con un precio inferior a 20, descartando aquellas que no coincidan con el predicado de igualdad, de las que examinaríamos con una estructura de índice diferente. ¿Y si necesitáramos una ordenación en el segundo campo después de aplicar el rango en el primer campo? Nuevamente, debido a que los valores no están en orden, tendríamos que hacer mucho más trabajo en memoria.

El mismo concepto se aplica si tenemos igualdad y ordenación. Si la igualdad está en el primer campo del índice compuesto, los valores del segundo campo siguen estando "en orden" en la parte del índice a la que hemos navegado. Pero si la ordenación está en el primer campo del índice, aunque podamos obtener esos valores en orden mientras escaneamos el índice completo, tenemos que seguir comprobando y descartando las entradas donde el segundo campo no sea igual a nuestro predicado.

¿Qué ocurre si tenemos las tres cosas: igualdad, predicado de rango y una ordenación en otro campo? Volvamos a nuestro ejemplo con tres campos en el índice `{category: 1, price: 1, stock: 1}` y estos valores:

```text
"books",10,399 
"books",13,205 
"books",15,11 
"books",22,0 
"pens",2,175 
"pens",5,42 
"pens",12,109 
"pens",15,98
```

Podemos ver que si consultamos sobre la categoría `"books"`, los precios están en orden, pero el stock no. Si el índice cambiara el orden de precio y stock para convertirse en `{category: 1, stock: 1, price: 1}`, tendríamos esto:

```text
"books",0,22 
"books",11,15 
"books",205,13 
"books",399,10 
"pens",42,5 
"pens",98,15 
"pens",109,12 
"pens",175,2
```

Ahora, podemos encontrar rápidamente artículos de categorías específicas que tengan stock cero, u ordenar categorías específicas por stock, pero ya no tenemos nuestros valores de precio en orden. Por lo tanto, si tuviéramos rango y ordenación o dos consultas de rango, aunque podríamos determinar si el documento coincide a partir del índice, no podríamos limitar la cantidad de entradas de índice que examinamos únicamente a las que coinciden.

Todo esto nos lleva a algunos principios generales que podemos aplicar.

#### La directriz ESR (Equality, Sort, Range)

Es posible que hayas oído hablar de la directriz **ESR** para índices compuestos:

- **E (Equality):** Campos de igualdad primero
- **S (Sort):** Campos de ordenación a continuación
- **R (Range):** Campos de rango al final

Si bien esta no es una regla estricta, sirve como una guía útil, y una parte de ella es absoluta: **coloca los campos de igualdad primero**. Aplicar la igualdad a los campos iniciales del índice compuesto nos permite seguir aprovechando que el resto de los valores de los campos estén en orden. Sin embargo, que los campos de ordenación o de rango deban ir a continuación depende de tus necesidades específicas:

- Si evitar las ordenaciones en memoria es crítico, coloca los campos de **ordenación antes que los campos de rango (ESR)**.
- Si tu predicado de rango en la consulta es muy selectivo, colócalo **antes de los campos de ordenación (ERS)** para reducir la cantidad de documentos a ordenar y permitir una ordenación en memoria eficiente.

Por lo tanto, la igualdad debe ser lo primero porque la estructura de un índice ordenado con múltiples campos nos permite aplicar un filtro de igualdad sin dejar de preservar el orden del resto de los campos.

#### Maximización de recursos con índices parciales

A veces, no necesitamos indexar cada documento, especialmente si una consulta solo se dirige a un subconjunto pequeño y bien definido de tu colección. En algunos casos, tu consulta de igualdad múltiple siempre puede especificar un campo particular con un solo valor. Por ejemplo, en una colección de pedidos que se están procesando, probablemente habrá muchos menos pedidos con un estado `"processing"` que aquellos marcados como `"done"`. Por otro lado, esos son los pedidos que con mayor probabilidad consultarás con frecuencia. En tal caso, crear un índice que admita consultas sobre pedidos en procesamiento (e ignore los pedidos completados) puede ser mucho más eficiente que un índice regular en cada documento.

Para admitir consultas de pedidos que se están procesando donde obtenemos `zip`, `state` y `country`, podemos crear el siguiente índice:

```javascript
{status:1, zipString:1,state:1,country:1}
```

Este índice ya se beneficiará de la compresión de prefijos, pero no se beneficiará de estar equilibrado a la derecha, a pesar de que solo consultamos documentos con estado en procesamiento, porque cuando el estado se actualiza a `"done"`, ahora tenemos que actualizar páginas en la parte del índice que normalmente no se lee. Ahorraríamos más espacio y recursos indexando solo los documentos con `status: "processing"`, de esta manera:

```javascript
db.coll.createIndex( 
  {zipString:1,state:1,country:1}, 
  {partialFilterExpression:{status:"processing"}}
)
```

Ahora, solo un pequeño subconjunto de toda tu colección se almacena en el índice, y cuando un pedido se actualiza para tener el estado establecido en `"done"`, se desindexará o eliminará automáticamente del índice, manteniendo su tamaño reducido.

#### Consultas cubiertas (Covered queries): el santo grial del rendimiento

Una **consulta cubierta** (*covered query*) es aquella en la que todos los campos necesarios para satisfacer la consulta están presentes en el índice, por lo que MongoDB no necesita examinar los documentos reales en absoluto. Estas consultas suelen requerir la menor cantidad de recursos. A continuación se muestra un ejemplo de lo que se necesitaría para tener una consulta cubierta:

```javascript
// We create this index: 
db.orders.createIndex({ orderId: 1, status: 1 }) 

// This query is covered, the index already contains status field: 
db.orders.find({ orderId: 295 }, { _id: 0, status: 1 }) 

// This query is not covered, we need to fetch documents to get the total field 
db.orders.find({ orderId: 295 }, { _id:0, total: 1 })
```

Sin embargo, existen algunas limitaciones. Las consultas cubiertas generalmente no pueden funcionar con índices multiclave cuando el campo que necesitas devolver podría ser un array. Esto se debe a que MongoDB necesita mirar el documento para ver si el valor a devolver es un escalar o un array. Algunas consultas sobre valores nulos no pueden cubrirse porque el índice no diferencia entre campos que contienen `null` y campos que no existen.

Ninguna forma de la cláusula `$exists` se puede determinar a partir de un índice regular debido a la misma semántica de valores nulos, por lo que si deseas tener una consulta indexada eficiente, mantente alejado de las cláusulas `$exists` por norma general, a menos que estés usando un índice disperso. Analizaremos este tema con más detalle en el **Capítulo 12: Conceptos Avanzados de Consultas e Indexación**.

#### Orden de índice ascendente frente a descendente

Si te has fijado, todos los ejemplos usaron `{field: 1}` en lugar de `{field: -1}`. Esto se debe a que normalmente no necesitamos que nuestro índice se almacene en orden descendente. El motor de consultas puede escanear el árbol B de izquierda a derecha o de derecha a izquierda, según si necesita los resultados en orden ascendente o descendente. Solo hay una excepción a esto: cuando tienes una ordenación en múltiples campos en direcciones opuestas. Supongamos que tenemos la siguiente consulta:

```javascript
db.coll.find({category:"books"}).sort({genre:1, price:-1})
```

Para crear un índice que admita esto por completo, tendríamos que hacer que el índice sea uno de los siguientes:

```javascript
{category:1, genre:1, price:-1} OR {category:1, genre:-1, price:1}
```

Esto se debe a que el orden de clasificación especificado en la consulta utiliza dos campos de ordenación en direcciones opuestas (uno ascendente y uno descendente); por lo tanto, el índice en esos dos campos también debe estar en orden opuesto para admitir la ordenación. Dado que el índice se puede escanear hacia adelante o hacia atrás, podemos invertir el orden de cualquiera de los dos campos de ordenación.

#### Indexación y canalizaciones de agregación (Aggregation pipelines)

Los índices pueden ser utilizados por todos los comandos de MongoDB que necesitan encontrar un subconjunto de documentos en una colección: `find`, `update`, `delete` e incluso `aggregate`. Pero este último a menudo genera cierta confusión: ¿cuándo puede usar índices para filtrar datos y cuándo no?

Piensa en lo que hacen los índices: ayudan a localizar documentos mediante sus identificadores de registro (`recordId`). Una vez que una canalización de agregación transforma los documentos en nuevas formas, esos índices ya no se aplican porque estamos tratando con documentos nuevos en memoria que no corresponden a la estructura de nuestra colección indexada. Pero cuando la agregación necesita obtener documentos de una colección que realmente existe, los índices son tan críticos como para cualquier operación `find`.

Los índices se utilizan en las etapas `$match` y `$sort` de la agregación cuando se aplican a documentos en la colección que se está agregando. Los índices también se utilizan en cualquier etapa que se dirija a otra colección, como `$unionWith` (que ejecuta una nueva canalización) o `$lookup` (que ejecuta una consulta en otra colección basada en un valor de la canalización actual). Examinaremos con más detalle cómo determinar qué índices se están utilizando en el **Capítulo 4: Agregaciones** y en el **Capítulo 12: Conceptos Avanzados de Consultas e Indexación**.

---

### Sección 4: Resumen

Los índices son herramientas poderosas que pueden acelerar significativamente tus consultas de MongoDB cuando se usan correctamente. Si bien mejoran el rendimiento de lectura, conllevan un ligero compromiso: escrituras más lentas. En la mayoría de los casos, este intercambio vale la pena por las ganancias de rendimiento. Es importante comprender cómo se comportan los diferentes tipos de índices. Por ejemplo, los índices equilibrados a la derecha, como los basados en ObjectID u otros valores secuenciales, son más eficientes en el uso de memoria.

Al elegir qué campos indexar, concéntrate en la **selectividad** (la capacidad de un campo para reducir los resultados) en lugar de en la cardinalidad por sí sola. En los índices compuestos, colocar primero los campos de baja cardinalidad puede mejorar la compresión de prefijos, pero también es esencial considerar la coincidencia de prefijos para minimizar la cantidad de índices que creas. Los índices parciales pueden marcar una gran diferencia al reducir drásticamente el tamaño del índice cuando solo es necesario indexar un subconjunto de documentos. Además, las consultas cubiertas (donde todos los campos requeridos están en el índice) suelen ser las más eficientes, así que tenlas en cuenta al diseñar tus índices.

Al aplicar estas mejores prácticas, estarás bien equipado para construir una base de datos MongoDB de alto rendimiento que satisfaga las demandas de tu aplicación. En el próximo capítulo, exploraremos el potente marco de agregación de MongoDB y profundizaremos en temas más avanzados, como la forma en que el optimizador de consultas selecciona los índices.
