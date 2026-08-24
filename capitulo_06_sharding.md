# Parte 2: Arquitectura Distribuida y Alta Disponibilidad

## Capítulo 6: Sharding (Fragmentación)

A medida que las aplicaciones modernas generan y almacenan volúmenes de datos cada vez mayores, garantizar un alto rendimiento y escalabilidad se convierte en una preocupación clave para cualquier sistema de bases de datos. La arquitectura de **sharding** (fragmentación o particionamiento) de MongoDB es una solución diseñada para proporcionar escalabilidad horizontal a aplicaciones con conjuntos de datos masivos y requisitos exigentes de rendimiento (*throughput*). A diferencia del escalado vertical tradicional, que a menudo resulta en costosas actualizaciones de hardware limitadas por el tamaño físico, el particionamiento ofrece una forma más eficiente y rentable de escalar distribuyendo los datos a través de múltiples servidores. Comprender la arquitectura de sharding te ayudará a gestionar picos de actividad de usuarios, expansión global y la creciente complejidad de los datos.

Este capítulo profundiza en los principios fundamentales de la arquitectura de sharding de MongoDB, permitiéndote comprender cómo interactúa el particionamiento con la replicación para lograr alta escalabilidad y confiabilidad. Comenzaremos examinando los componentes centrales de un clúster particionado y sus funciones en el enrutamiento y la distribución de datos. A partir de ahí, exploraremos aspectos críticos como la selección de una clave de partición (*shard key*) óptima. Finalmente, abordaremos consideraciones prácticas como el refinamiento de la clave de partición, la ubicación estratégica de datos y las técnicas para gestionar importaciones a gran escala y operaciones de reparticionamiento (*resharding*). Al final de este capítulo, tendrás un sólido dominio del ecosistema de sharding de MongoDB, lo que te permitirá diseñar arquitecturas escalables que respalden las cambiantes demandas de datos de tu aplicación.

Este capítulo cubrirá los siguientes temas:

- Cómo el sharding habilita la escalabilidad horizontal distribuyendo datos entre conjuntos de réplicas (*replica sets*)
- Los roles y funcionalidades de los shards, los procesos `mongos` y los servidores de configuración (*config servers*) en un clúster particionado
- Estrategias para seleccionar una clave de partición eficiente que optimice la distribución de datos y la orientación de consultas (*query targeting*)
- Comparación de métodos de particionamiento basados en rangos, basados en hash y basados en zonas para distintas cargas de trabajo
- Uso del reparticionamiento (*resharding*) para redistribuir datos y abordar cuellos de botella de rendimiento sin tiempo de inactividad
- Técnicas para colocalizar datos relacionados con el fin de mejorar el rendimiento de transacciones y consultas de agregación
- Configuración y monitorización del equilibrador (*balancer*) para gestionar migraciones de fragmentos (*chunks*) de manera eficaz
- Enfoques para refinar las claves de partición y resolver problemas como fragmentos gigantes (*jumbo chunks*) o baja granularidad

---

### Sección 1: Comprendiendo la arquitectura fundamental de sharding

El particionamiento en MongoDB funciona en conjunto con la replicación para proporcionar escalabilidad horizontal en despliegues con grandes conjuntos de datos y altos requisitos de procesamiento. Tradicionalmente, cuando una carga de trabajo superaba las capacidades del servidor de base de datos, este debía actualizarse a un servidor más grande. Esto se conoce como **escalado vertical** y está limitado tanto en términos del tamaño máximo de cualquier servidor en particular como en la relación precio-rendimiento; ¡los supercomputadores suelen ser extremadamente costosos! En su lugar, si puedes distribuir la carga de trabajo entre múltiples servidores más pequeños, teóricamente puedes escalar tu sistema horizontalmente de manera casi infinita, con costes que idealmente aumentan de forma lineal con la cantidad de servidores. Esto es lo que el particionamiento de MongoDB te permite hacer cuando tu carga de trabajo sobrepasa las capacidades de un único replica set.

Si tu carga de trabajo tiene múltiples bases de datos distintas que están relativamente aisladas entre sí, no hay ningún inconveniente en desplegar un replica set independiente para cada una de ellas. Por ejemplo, podrías tener un replica set separado para usuarios, otro para cuentas y un tercero para la actividad de los usuarios. Sin embargo, con el tiempo, incluso un solo clúster puede no ser capaz de gestionar un subconjunto específico de la carga de trabajo global de tu aplicación. Es entonces cuando se hace necesario fragmentar o particionar la carga de trabajo entre múltiples **shards** (particiones), cada uno de los cuales es en sí mismo un replica set.

Por lo tanto, cuando tus datos crecen más allá de lo que un solo replica set puede manejar, el particionamiento los distribuye a través de múltiples replica sets, cada uno conteniendo un subconjunto de tus datos. Este escalado horizontal permite a MongoDB manejar conjuntos de datos masivos y requisitos de alto rendimiento. En esta sección revisamos la arquitectura de un clúster particionado y sus elementos clave de rendimiento.

#### Componentes arquitectónicos de un clúster particionado

Un clúster particionado consta de varios componentes esenciales:

- **Shards:** Cada shard es un replica set responsable de un subconjunto de los datos del clúster.
- **Procesos `mongos`:** Son los enrutadores de consultas, responsables principales de dirigir las operaciones a los shards correspondientes y devolver los resultados al cliente.
- **Servidores de configuración (*Config servers*):** Un replica set especial que mantiene los metadatos sobre la configuración del particionamiento y la ubicación de los datos en el clúster. A partir de MongoDB 8.0, los servidores de configuración no necesitan ser servidores independientes y pueden integrarse dentro de uno de los shards.

El proceso `mongos` es el componente más interesante aquí: desde el punto de vista del driver o de la aplicación cliente, actúa exactamente como si fuera la base de datos, aceptando solicitudes de operaciones CRUD y devolviendo los resultados al driver. Por otro lado, actúa como intermediario (*proxy*) ante los shards, enviándoles operaciones CRUD y reenviando luego el resultado al driver. Normalmente, existen múltiples procesos `mongos` en un clúster particionado en producción.

> **Figura 6.1:** Arquitectura de un clúster particionado en MongoDB y cómo se conecta la aplicación.

¿Cómo sabe `mongos` a qué shards reenviar las operaciones? Basándose en la información almacenada de forma persistente en los servidores de configuración, `mongos` mantiene una **tabla de enrutamiento** actualizada. Para cada colección, sabe dónde residen sus datos, y si la colección está particionada, rastrea dónde se encuentra cada parte de la colección. Luego reenvía las operaciones que recibe a uno o más shards según sea necesario; si se trata de más de un shard, también debe combinar o fusionar los resultados de cada uno para devolver un único resultado al cliente.

#### Particionar una colección y seleccionar una clave de shard

Cuando despliegas por primera vez un clúster particionado, debes decidir cómo deseas distribuir los datos entre los shards. Esto es crítico para lograr escalabilidad horizontal, ya que un clúster particionado escalable distribuye los datos de manera que las operaciones se dividan de manera uniforme entre todos los shards. Esto significa que deseas que todas tus operaciones de lectura y escritura se distribuyan de forma equilibrada entre todos los shards.

Aunque puedes optar por aislar colecciones completas en shards diferentes, lo más común es emplear el particionamiento cuando tienes una colección lo suficientemente grande que no puede ser gestionada por un solo shard. En ese momento, debes particionar la colección y decidir cómo se dividirá mediante la selección de una **clave de partición (*shard key*)**.

El valor de la clave de partición se utiliza para dividir la colección lógicamente en rangos denominados **fragmentos (*chunks*)**. Estos fragmentos se distribuyen luego entre los shards con el objetivo de equilibrar los datos de manera uniforme. En versiones anteriores de MongoDB, esto solía significar que cada shard tenía aproximadamente la misma cantidad de fragmentos, pero en versiones más recientes, los fragmentos solo se dividen cuando es necesario. Como resultado, aunque los datos se distribuyen uniformemente, esto no se traduce necesariamente en la misma cantidad de fragmentos en cada shard.

Considera un ejemplo simple: si tu clave de partición es `username` y los valores de `username` van de `aaaa` a `zzzz`, tus fragmentos pueden dividirse en rangos como `a-b`, `c-d`, `e-f`, etc. El **equilibrador (*balancer*)**, un proceso en segundo plano que se ejecuta en el clúster particionado, distribuirá automáticamente los datos correspondientes a estos rangos de fragmentos entre todos los shards, garantizando una distribución equitativa de los datos.

> [!WARNING]
> **Limitaciones del equilibrador al evaluar la actividad de la clave de partición:**
> El equilibrador actúa basándose únicamente en el tamaño de los datos y no puede determinar qué rangos de valores de la clave de partición son más activos que otros.

Ahora, `mongos` enrutará las operaciones que incluyan un `username` que comience con una letra específica al shard que posee el rango de fragmentos correspondiente.

Quizás te preguntes: ¿qué ocurre con una solicitud que no incluye un `username`? En tales casos, `mongos` tiene que enviar la solicitud a todos los shards. Este tipo de solicitud se denomina **operación de difusión o dispersión y recolección (*broadcast* o *scatter-gather*)**, y no escala horizontalmente con tanta eficacia como las operaciones dirigidas a un solo shard.

#### Por qué la dispersión y recolección (Scatter-gather) es perjudicial

Existe la idea errónea de que las consultas de dispersión y recolección son eficientes simplemente porque cada shard solo tiene que procesar un pequeño subconjunto de los datos. Si bien esto puede parecer intuitivamente cierto (y de hecho refleja cómo funcionaba el procesamiento de datos MapReduce original al dividir enormes cantidades de trabajo entre muchos servidores), este enfoque no escala bien horizontalmente en la mayoría de los casos.

Cuando una solicitud de consulta se dirige a un solo shard, ese shard ejecuta la operación y envía los resultados de vuelta a `mongos`, que los reenvía al cliente. Pero cuando una solicitud se dirige a todos los shards (una operación scatter-gather), cada shard debe ejecutar la operación en su propia porción de datos y enviar el resultado a `mongos` para fusionarlo y reenviarlo al cliente.

En un clúster con 20 shards, una sola operación scatter-gather se traduce en **20 operaciones**. Aunque pueda parecer una operación más ligera al procesar solo 1/20 parte de los datos totales, la sobrecarga de ejecución de la operación sigue existiendo en cada shard, y `mongos` tiene que realizar el trabajo adicional de combinar los resultados. En algunos casos, `mongos` no puede comenzar a devolver datos al cliente hasta que haya recibido respuesta de todos y cada uno de los shards que recibieron la consulta.

Supongamos que tu clúster procesa decenas o cientos de miles de consultas. Así es como se compara una solicitud dirigida a un solo shard frente a una consulta scatter-gather escalando en un clúster de 20 shards:

| Consultas del cliente | Solo consultas dirigidas (*Targeted*) | Solo consultas de dispersión y recolección (*Scatter-gather*) |
| --- | --- | --- |
| 100 | 100 | 2.000 |
| 1.000 | 1.000 | 20.000 |
| 10.000 | 10.000 | 200.000 |
| 100.000 | 100.000 | 2.000.000 |

> **Tabla 6.1:** Comparación del total de consultas ejecutadas a través de 20 shards

Imagina si duplicaras la cantidad de shards en la Tabla 6.1. La columna de consultas dirigidas se mantendría igual, pero la columna de consultas scatter-gather ¡se duplicaría! Por lo tanto, no obtienes el beneficio del escalado lineal, porque aumentar el número de shards en tu clúster incrementará también el número total de consultas ejecutadas. Como desventaja adicional, las consultas scatter-gather que necesitan esperar a todos los shards se vuelven cada vez más lentas a medida que crece el número de shards, ya que aumentan las probabilidades de que un shard experimente un retraso temporal (como una desconfiguración de red, una elección o una caída).

---

### Sección 2: Selección estratégica de la clave de shard

La selección de la clave de partición es una decisión crítica que impacta directamente en el rendimiento y la escalabilidad de un clúster particionado. Una buena clave de partición puede dirigir las operaciones a shards específicos, proporcionar una granularidad adecuada para distribuir los datos de manera uniforme y minimizar el riesgo de crear shards sobrecargados (*hot shards*).

#### Clave de shard para dirigir operaciones

Para comprender cómo la partición de datos influye en la distribución de operaciones, veamos un ejemplo de cómo se pueden particionar colecciones entre shards.

Supongamos que tienes una colección `orders`. Podrías particionarla por `order_id`, que es único y permitirá crear muchos rangos de fragmentos, logrando una distribución fina de los datos entre los shards. Sin embargo, si `order_id` es monótonamente creciente, el último fragmento (el que cubre desde un valor alto de `order_id` hasta `MaxKey`) recibirá siempre todas las inserciones nuevas.

Esto puede o no ser un problema: si la creación de nuevos pedidos es el cuello de botella en tu sistema, esto resultará problemático; pero si los pedidos nuevos se crean con poca frecuencia y la mayor parte de la carga proviene de actualizaciones, lecturas o agregaciones, puede no ser un gran inconveniente.

Ahora, considera una operación que lee todos los pedidos recientes de un cliente en particular. Dado que no sabes en qué rango están los pedidos del cliente, tendrás que difundir la consulta a todos los shards que tengan fragmentos para la colección `orders`, como se muestra en la **Figura 6.2**:

> **Figura 6.2:** Difusión de consultas (*Broadcasting query* / Scatter-gather).

Si sabes que tu aplicación siempre dispondrá del valor `customer_id` cuando interactúe con un pedido, sería mejor utilizar una clave de partición compuesta como `{customer_id: 1, order_id: 1}`. Esto mantendrá los pedidos de cada cliente en un solo shard (ya que tenderán a caer dentro de un solo fragmento), y las consultas sobre los pedidos de un cliente específico se dirigirán a un único shard en lugar de dispersarse entre todos:

> **Figura 6.3:** Consulta dirigida (*Targeted query*) a un solo shard.

En la **Figura 6.3**, todos los pedidos del cliente A están dentro del fragmento correspondiente al shard A. Como tal, la consulta para todos los pedidos recientes del cliente A solo se enviará al shard A. Como beneficio adicional, los nuevos pedidos de diferentes clientes ya no se crearán en el mismo shard. Sin embargo, en este caso, todas tus operaciones sobre pedidos deben incluir los valores de `customer_id` y `order_id` en la consulta para garantizar que se dirijan a un solo shard.

Escalar clústeres particionados consiste en **dirigir las operaciones a la menor cantidad de shards posible**. Una excelente clave de partición permitirá que la gran mayoría de las operaciones se dirijan a un solo shard.

#### Clave de shard con buena granularidad

Es fundamental elegir una clave de partición que ofrezca **buena granularidad**, principalmente porque permite que los fragmentos se dividan de manera efectiva. Dado que `order_id` es único, cualquier clave de partición que lo incluya como componente puede dividirse fácilmente en fragmentos más pequeños. Pero, ¿por qué es tan importante la granularidad y qué sucede si tu clave no es lo suficientemente granular?

Imagina un sistema multi-inquilino (*multi-tenant*) donde la clave de partición es `tenant_id`. A primera vista parece una buena idea porque cada operación de un inquilino siempre incluye el valor `tenant_id`, lo cual es ideal para dirigir las operaciones de un inquilino específico a un solo shard, y los nuevos inquilinos no se crean tan rápido como para saturar un único rango de fragmentos. Sin embargo, ¿qué pasa si un solo inquilino se convierte en un usuario masivo (*power user*), generando tantos datos que ya no caben en un solo shard?

Como todos los datos de ese inquilino tienen el mismo valor de clave de partición, los datos son indivisibles y el fragmento que contiene los datos se etiqueta como un **fragmento gigante (*jumbo chunk*)**.

> **Figura 6.4:** Clave de partición en `tenant_id` que genera un fragmento gigante indivisible.

En la **Figura 6.4**, el shard B tiene más datos que el shard A; sin embargo, dado que el fragmento no se puede dividir, el equilibrador no puede mover datos del shard B al shard A para equilibrar el clúster. Aquí es donde **refinar o extender la clave de partición** puede ayudar, añadiendo otro campo como componente de la clave de partición después de `tenant_id`.

Afortunadamente, existe un comando para refinar la clave de partición sin tiempo de inactividad. Esta es una operación económica, ya que permite añadir uno o más campos sin tener que mover ningún dato. Una vez extendida la clave de partición con otro campo (por ejemplo, `_id` u otro campo relevante de tu modelo de datos), MongoDB puede dividir el fragmento del gran inquilino basándose en el valor de `_id`, y parte de sus datos pueden equilibrarse o trasladarse a otro shard.

> **Figura 6.5:** Refinamiento de la clave de partición y reequilibrio de datos entre shards.

La mejor clave de partición será lo suficientemente granular como para permitir dividir rangos de datos y distribuirlos mejor entre los shards.

#### Evitar valores de clave de shard monótonamente crecientes o decrecientes

Una clave de partición monótonamente creciente puede generar cuellos de botella severos en las inserciones de nuevos documentos.

Piensa en la colección `content` de la aplicación Socialite, que recibe publicaciones de usuarios y experimenta un alto volumen de escrituras. Si particionamos la colección `content` por el valor `_id` de cada publicación utilizando el tipo `ObjectId` predeterminado, dado que los primeros cuatro bytes de `ObjectId` representan la marca de tiempo actual, cada inserción irá a parar al rango de fragmentos más alto:

> **Figura 6.6:** Shard sobrecargado (*hot shard*) causado por una clave de partición monótonamente creciente.

Como se observa en la **Figura 6.6**, las nuevas inserciones convertirán al shard que aloja el fragmento superior en un *hot shard*, mientras que los otros shards no recibirán escrituras. Incluso las eliminaciones de contenido antiguo crearán otro punto caliente en el rango más bajo de valores.

Tampoco obtendrías ningún beneficio para dirigir las lecturas, porque al consultar publicaciones para mostrarlas a un usuario en su feed, la consulta tendría un aspecto como este:

```javascript
// Query to get latest 20 posts for a subset of users 
// This query may result in a scatter-gather operation 
db.posts.find({userId:{$in:[ "..." ]}}).sort({_id:-1}).limit(20)
```

Este tipo de consulta generará una operación scatter-gather. Además, requiere esperar a que todos los shards ordenen sus resultados, los fusionen en `mongos` y comiencen a devolverlos al cliente, lo cual degrada la experiencia de usuario.

La solución consiste en usar una clave de partición compuesta como `{userId: 1, _id: 1}`, que colocará el contenido de cada usuario en el mismo fragmento. A medida que cientos o miles de usuarios crean publicaciones, estas se distribuirán entre todos los shards que poseen los fragmentos para esos usuarios.

En sistemas multiusuario o multi-tenant, **haz que el campo principal de la clave de partición sea tu ID de usuario o inquilino** para maximizar la orientación de consultas.

Si no estás seguro de tu elección de clave de partición antes de particionar o reparticionar una colección, puedes usar el comando `configureQueryAnalyzer` para recopilar una muestra de consultas en tu colección y luego ejecutar `analyzeShardKey` para evaluar la clave de partición propuesta.

---

### Sección 3: Tipos de sharding

MongoDB admite un mecanismo central para distribuir datos entre shards: el particionamiento basado en rangos. Sin embargo, también ofrece dos variantes especializadas: el **sharding con hash** (*hashed sharding*) y el **sharding basado en zonas** (*zone-based sharding*).

#### Sharding basado en rangos (Range-based sharding)

El particionamiento por rangos es el enfoque predeterminado y más intuitivo. Divide los datos según el orden natural de los valores de la clave de partición y luego distribuye esos rangos entre diferentes shards. Es el método adecuado para la mayoría de los casos de uso, siempre que se elija una buena clave de partición para los patrones de lectura y escritura.

#### Sharding con hash (Hashed sharding)

El particionamiento con hash toma tu clave de partición, la pasa por una función hash MD5 y luego aplica rangos a esos valores hash calculados. El resultado distribuye los documentos de forma pseudoaleatoria entre los shards, lo que resulta excelente para evitar puntos calientes de inserción en claves monótonamente crecientes (como `{_id: "hashed"}`).

Sin embargo, tiene contrapartidas:
- Las consultas de rango sobre la clave con hash son ineficientes y se convierten en operaciones scatter-gather.
- Requiere mantener un índice adicional de acceso aleatorio en cada inserción.
- **No añade granularidad:** Si tu clave tiene baja cardinalidad, aplicarle un hash no solucionará el problema de distribución.

En los casos en que una clave de partición con hash sea la mejor opción, MongoDB 7.0 introdujo la capacidad de eliminar el índice hash una vez que la colección esté equilibrada, siempre que tengas otro índice que respalde la clave de partición.

#### Sharding basado en zonas (Zone-based sharding)

El particionamiento por zonas te permite controlar qué rangos de datos residen en qué conjuntos específicos de shards según las políticas que definas. Es la forma de introducir consideraciones geográficas o limitar una colección particionada a un subconjunto de shards.

Para utilizar sharding por zonas:
1. Asignas etiquetas o nombres de zona a uno o varios shards.
2. Defines rangos de claves de partición asociados a esas zonas específicas.

Por ejemplo, una empresa global de SaaS que necesita almacenar los datos de usuarios europeos en la UE por motivos normativos puede asociar los rangos de la región `"EU"` a shards en Fráncfort y los de `"NA"` a shards en Norteamérica:

```javascript
// Shard a collection and assign zones for geo-based data placement 
sh.shardCollection("db.coll", {country:1, userid:1}) 
sh.addShardToZone("shard0", "NA") 
sh.addShardToZone("shard1", "EU") 
sh.addTagRange("db.coll", {country:"DE",userid:MinKey},{country:"DE",userid:MaxKey},"EU") 
sh.addTagRange("db.coll", {country:"US",userid:MinKey},{country:"US",userid:MaxKey},"NA")
```

También puedes usar zonas para aislar colecciones completas a subconjuntos de shards dentro de un clúster grande:

```javascript
// Example of distributing collections to subsets of shards using zones 
sh.addShardToZone("shard0", "C1") 
sh.addShardToZone("shard1", "C1") 
sh.addShardToZone("shard2", "C2") 
sh.addShardToZone("shard3", "C2") 
sh.addTagRange("db.coll1",{"<shKey>":MinKey},{"<shKey>":MaxKey},"C1") 
sh.addTagRange("db.coll2",{"<shKey>":MinKey},{"<shKey>":MaxKey},"C2")
```

---

### Sección 4: Administración avanzada de sharding

Al trabajar con clústeres particionados, existen consideraciones operativas clave para mantener el despliegue eficiente y con baja latencia a lo largo del tiempo.

#### Reparticionamiento (Resharding): Si procede, cuándo y cómo

Elegir la clave de partición correcta a la primera es lo ideal, pero los patrones de uso reales pueden evolucionar. La funcionalidad de **resharding** de MongoDB te permite cambiar la clave de partición de una colección sin tiempo de inactividad.

El reparticionamiento es una operación en segundo plano: lee y reescribe todos tus datos entre bastidores, creando una colección temporal y sincronizándola continuamente. Al finalizar, renombra la colección temporal y elimina la original.

A partir de MongoDB 8.0, puedes ejecutar `reshardCollection` con la misma clave de partición activando la opción `forceRedistribution: true` para redistribuir rápidamente los datos tras agregar o quitar varios shards a la vez:

> **Figura 6.7:** Migración tradicional de fragmentos frente a reparticionamiento en paralelo.

#### Consideraciones sobre el equilibrador (Balancer)

El equilibrador (*balancer*) monitoriza la distribución de datos y migra fragmentos entre shards para mantener el equilibrio. Cada migración implica copiar datos, actualizar metadatos en los servidores de configuración y eliminar la copia original, lo que consume recursos de I/O, CPU y red.

- **Ventanas de equilibrado (*Balancer windows*):** Puedes restringir las migraciones de fragmentos a horarios no pico o nocturnos para evitar que compitan con las operaciones de producción.
- **Monitorización:** El equilibrador actúa según el tamaño de los datos, no por frecuencia de acceso. Revisa regularmente no solo el tamaño sino también la carga en cada shard utilizando comandos como `balancerStatus`, `currentOp()` y `sh.status()`.

#### Pre-división (Pre-splitting): Si procede, cuándo y cómo

En escenarios como grandes importaciones iniciales de datos en una colección vacía, no deseas insertar todo en un solo shard y esperar a que el equilibrador distribuya los fragmentos después.

La **pre-división** consiste en crear manualmente los rangos de fragmentos a lo largo de todo el espectro de valores de la clave de partición y distribuirlos uniformemente entre los shards antes de iniciar la carga masiva de datos mediante el comando `moveRange`.

#### Mover colecciones no particionadas (Moving unsharded collections)

Las colecciones pequeñas no deben particionarse. Sin embargo, si todas las colecciones no particionadas residen en el mismo shard primario, pueden sobrecargarlo.

El comando `moveCollection` (admitido a partir de MongoDB 8.0) te permite mover manualmente una colección no particionada completa de un shard a otro de forma controlada:

```javascript
// Move unsharded collections to specific shards 
// Useful for balancing unsharded data across the cluster 
db.adminCommand({moveCollection:"testdb.E", toShard:"shard1"}) 
db.adminCommand({moveCollection:"testdb.F", toShard:"shard1"}) 
db.adminCommand({moveCollection:"testdb.G", toShard:"shard1"}) 
db.adminCommand({moveCollection:"testdb.H", toShard:"shard1"})
```

> **Figura 6.8:** Desplazamiento de colecciones no particionadas para equilibrar la carga entre shards.

#### Colocalización de fragmentos de colecciones particionadas

Existen dos casos críticos donde es beneficioso colocalizar los fragmentos de múltiples colecciones en los mismos shards compartiendo prefijos de clave de partición:
1. **Transacciones multidocumento:** Las transacciones que afectan a un solo shard son drásticamente más rápidas que las transacciones distribuidas multishard.
2. **Operaciones `$lookup`:** Permite que las uniones en agregaciones se ejecuten localmente en el shard sin transferir datos por la red.

Un ejemplo clásico es el benchmark TPC-C:

| Colección | Clave de shard |
| --- | --- |
| `WAREHOUSE` | `w_id` |
| `DISTRICT` | `w_id, d_id` |
| `CUSTOMER` | `w_id, d_id, c_id` |
| `ORDERS` | `w_id, d_id, c_id, o_id` |

> **Tabla 6.2:** Colecciones y sus claves de shard para el benchmark TPC-C

Podemos utilizar el particionamiento por zonas para asignar los mismos rangos de prefijo `w_id` a las mismas zonas:

```javascript
// Colocating sharded collection chunks together for TPC-C benchmark 
sh.shardCollection("db.WAREHOUSE", {w_id:1}) 
sh.shardCollection("db.DISTRICT", {w_id:1, d_id:1}) 
sh.shardCollection("db.CUSTOMER", {w_id:1, d_id:1, c_id:1}) 
sh.shardCollection("db.ORDERS", {w_id:1, d_id:1, c_id:1, o_id:1}) 

// Associate each shard to a unique zone 
sh.addShardToZone("shardA", "ZoneA") 
sh.addShardToZone("shardB", "ZoneB") 
sh.addShardToZone("shardC", "ZoneC") 

// For each collection, associate the range with the same prefix to the same zone 
sh.addTagRange("db.WAREHOUSE",{w_id:MinKey},{w_id:33},"ZoneA") 
sh.addTagRange("db.DISTRICT", {w_id:MinKey,d_id:MinKey}, {w_id:33, d_id:MinKey},"ZoneA") 
sh.addTagRange("db.CUSTOMER", {w_id:MinKey,d_id:MinKey,c_id:MinKey}, {w_id:33,d_id:MinKey,c_id:MinKey},"ZoneA") 
sh.addTagRange("db.ORDERS", {w_id:MinKey,d_id:MinKey,c_id:MinKey, o_id:MinKey}, {w_id:33, d_id:MinKey,c_id:MinKey,o_id:MinKey},"ZoneA") 

sh.addTagRange("db.WAREHOUSE", {w_id:33},{w_id:66},"ZoneB") 
sh.addTagRange("db.DISTRICT", {w_id:33,d_id:MinKey}, {w_id:66,d_id:MinKey},"ZoneB") 
sh.addTagRange("db.CUSTOMER", {w_id:33,d_id:MinKey,c_id:MinKey}, {w_id:66,d_id:MinKey, c_id:MinKey},"ZoneB") 
sh.addTagRange("db.ORDERS", {w_id:33,d_id:MinKey,c_id:MinKey,o_id:MinKey}, {w_id:66,d_id:MinKey,c_id:MinKey,o_id:MinKey},"ZoneB") 

sh.addTagRange("db.WAREHOUSE", {w_id:66}, {w_id:MaxKey},"ZoneC") 
sh.addTagRange("db.DISTRICT", {w_id:66,d_id:MinKey}, {w_id:MaxKey, d_id:MaxKey},"ZoneC") 
sh.addTagRange("db.CUSTOMER", {w_id:66,d_id:MinKey,c_id:MinKey}, {w_id:MaxKey, d_id:MaxKey, c_id:MaxKey},"ZoneC") 
sh.addTagRange("db.ORDERS", {w_id:66,d_id:MinKey,c_id:MinKey,o_id:MinKey}, {w_id:MaxKey,d_id:MaxKey,c_id:MaxKey,o_id:MaxKey},"ZoneC")
```

> **Figura 6.9:** Rangos coincidentes de diferentes colecciones colocalizados en el mismo shard.

---

### Sección 5: Resumen

La arquitectura de particionamiento de MongoDB es una herramienta poderosa y flexible para lograr escalabilidad horizontal en despliegues con conjuntos de datos masivos y requisitos de alto rendimiento. Al comprender los componentes centrales de un clúster particionado, la importancia de la selección de la clave de partición y la variedad de métodos disponibles, puedes diseñar un sistema que distribuya y dirija las operaciones de manera óptima.

Además, las técnicas avanzadas analizadas (como el refinamiento de claves de partición, el uso de zonas para la ubicación estratégica de datos, la pre-división durante importaciones masivas y la colocalización de datos relacionados) contribuyen a mantener un clúster eficiente y ágil a medida que tus datos y cargas de trabajo escalan.

En el próximo capítulo sobre motores de almacenamiento, cambiaremos nuestro enfoque de la distribución de datos al almacenamiento físico de los mismos, profundizando en el motor de almacenamiento WiredTiger, el predeterminado y más utilizado en MongoDB.
