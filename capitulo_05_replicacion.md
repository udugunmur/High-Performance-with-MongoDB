# Parte 2: Arquitectura Distribuida y Alta Disponibilidad

## Capítulo 5: Replicación

En este capítulo, aprenderás cómo MongoDB utiliza la replicación para el funcionamiento continuo y la conmutación por error automática (*failover*). Los conjuntos de réplicas (*replica sets*) coordinan la sincronización de datos a través de múltiples nodos, garantizando que tu aplicación permanezca en línea cuando surjan problemas de hardware o de red. Verás por qué la combinación correcta de nodos es crucial para la confiabilidad y cómo características como la preferencia de lectura (*read preference*) y la garantía de escritura (*write concern*) te permiten ajustar tu sistema para equilibrar rendimiento, consistencia y durabilidad.

Aprenderás sobre procesos como las elecciones y la conmutación por error, y profundizarás en configuraciones avanzadas de replica sets que proporcionan aislamiento de cargas de trabajo, reducen la tensión en la red y evitan que la analítica interfiera con las consultas operativas. Al final de este capítulo, tendrás las herramientas para diseñar, configurar y monitorizar replica sets para despliegues robustos de MongoDB.

Este capítulo cubrirá los siguientes temas:

- Cómo los replica sets garantizan la alta disponibilidad y la conmutación por error automática
- Los roles de los nodos primario, secundario y árbitro
- Estrategias para equilibrar el rendimiento, la consistencia y la durabilidad con ajustes de lectura y escritura
- Monitorización del estado de la replicación, diagnóstico del retraso (*lag*) y gestión de la conmutación por error
- Funcionalidades avanzadas como la replicación encadenada, nodos de analítica y dimensionamiento óptimo del oplog

---

### Sección 1: Comprendiendo los replica sets de MongoDB

La replicación en MongoDB garantiza la disponibilidad de los datos y la resiliencia del sistema manteniendo copias de los datos en múltiples servidores, organizados en un **replica set** (conjunto de réplicas). Dentro de este conjunto, un único servidor primario gestiona las operaciones de escritura, mientras que los servidores secundarios mantienen copias de los datos, habilitando las solicitudes de lectura y proporcionando capacidades de conmutación por error. La **preferencia de lectura** (*read preference*) controla qué servidores se utilizan para las operaciones de lectura, otorgándote un mayor control sobre qué nodos gestionan esas lecturas.

La **garantía de escritura** (*write concern*) determina el nivel de confirmación que proporciona la base de datos tras una operación de escritura, permitiéndote ajustar el compromiso entre la velocidad de escritura y la durabilidad de los datos.

Estos elementos combinados crean un sistema que puede tolerar fallos del servidor y gestionar cargas de lectura intensas. Dicho de forma sencilla: la replicación crea copias de datos, la preferencia de lectura elige desde dónde leer y la garantía de escritura dicta el nivel de confirmación necesario tras escribir datos, dando como resultado un sistema de base de datos robusto.

#### Componentes de un replica set

Un replica set típico de MongoDB incluye un número impar de nodos para proporcionar tolerancia a fallos y alta disponibilidad, y consta de un nodo primario y uno o más nodos secundarios:

- **Primario (*Primary*):** El nodo primario es responsable de gestionar todas las operaciones de escritura. Mantiene el estado más reciente de los datos y propaga los cambios a los nodos secundarios.
- **Secundarios (*Secondaries*):** Los nodos secundarios replican continuamente los datos del primario para mantener copias actualizadas. También pueden atender operaciones de lectura si la aplicación está configurada para permitir lecturas secundarias.
- **Árbitros (*Arbiters*) (opcional):** Un nodo árbitro participa en las elecciones pero no almacena datos. No se recomienda el uso de árbitros en configuraciones de producción; sin embargo, si las limitaciones del sistema impiden almacenar datos, pueden utilizarse para desempatar en escenarios de votación cuando se tiene un número par de nodos con datos.

> **Figura 5.1:** Arquitectura de un replica set en MongoDB.

Los replica sets utilizan un proceso de elección para garantizar la alta disponibilidad. Si el nodo primario deja de estar disponible, se desencadena una elección para seleccionar un nuevo primario. El proceso de elección sigue estos pasos:

1. Un nodo convoca una elección si considera que puede convertirse en primario (por ejemplo, si un secundario no puede comunicarse con el primario).
2. Los nodos emiten sus votos en función de factores como la configuración de prioridad, el estado de la replicación y la disponibilidad.
3. El nodo que recibe la mayoría de los votos es elegido como el nuevo primario.

Al diseñar un replica set de MongoDB para un rendimiento óptimo, debes considerar cuidadosamente la cantidad de nodos, su ubicación geográfica y cómo configurar las elecciones y las preferencias de lectura. Una configuración bien diseñada de replica set te ayudará a equilibrar los requisitos de rendimiento (*throughput*), tolerancia a fallos y latencia, garantizando al mismo tiempo una alta disponibilidad para tu aplicación.

Tener un **número impar de miembros con derecho a voto** en un replica set de MongoDB es esencial para garantizar que el proceso de elección pueda completarse con éxito. Cuando solo hay disponible un número par de miembros votantes, es más probable que no se pueda alcanzar el quórum y que la elección exitosa de un nuevo primario se retrase.

En algunos despliegues, se pueden añadir nodos secundarios adicionales para distribuir las cargas de trabajo de lectura o admitir analítica sin afectar al rendimiento del primario. Esta configuración garantiza la alta disponibilidad de los datos al tiempo que permite el aislamiento de cargas de trabajo mediante la segmentación de lecturas.

#### Los nodos secundarios son para redundancia, no para escalabilidad

Aunque la preferencia de lectura te permite dirigir las lecturas a los secundarios, esto no está pensado como un mecanismo para escalar las lecturas en todo el clúster. Los secundarios proporcionan al clúster alta disponibilidad y resiliencia.

#### Replicación y alta disponibilidad

Siempre que un clúster tenga un mínimo de tres nodos (la configuración predeterminada en MongoDB Atlas), será tolerante a fallos y resiliente desde el primer momento. En caso de una interrupción del miembro primario, el proceso de elección del replica set detecta automáticamente el fallo, elige un miembro secundario como reemplazo y promueve a ese miembro secundario para que se convierta en el nuevo primario.

Todo el proceso de elección y conmutación por error ocurre en cuestión de segundos, sin intervención manual.

> **Figura 5.2:** Proceso de conmutación por error (*failover*) en un replica set de MongoDB.

El tiempo de conmutación por error depende de varios factores, incluida la latencia de la red. El proceso de elección de MongoDB está diseñado para evitar conmutaciones innecesarias y brindar flexibilidad para diferentes necesidades de despliegue.

Para minimizar el tiempo de inactividad durante las conmutaciones por error, una configuración adecuada de la elección, que incluya prioridades y tiempos de espera apropiados, es crucial para garantizar una transición fluida y rápida del liderazgo entre los miembros del replica set:

- **Prioridad del nodo (*Node priority*):** Asigna valores de prioridad más altos a determinados nodos para influir en los resultados de las elecciones.
- **Tiempos de espera de elección (*Election timeouts*):** Configura `electionTimeoutMillis` para equilibrar entre una conmutación rápida por error y evitar elecciones innecesarias debido a problemas temporales de red. El valor predeterminado de 10.000 (10 segundos) debería ser adecuado para la mayoría de las configuraciones.

Los miembros del replica set intercambian mensajes de latido (*heartbeat*) cada 2 segundos para monitorizar el estado de los demás. Si la conexión falla debido a un error de red, según el miembro que se esté monitorizando, un primario que no reciba un latido de la mayoría de los miembros votantes renunciará (*step down*), mientras que un secundario que no reciba un latido del primario puede convocar una elección. Si no hay un fallo de red y no se recibe una respuesta dentro del umbral `electionTimeoutMillis`, se tomará la misma medida.

#### Comprensión del proceso de elección de MongoDB

Como se acaba de mencionar, un replica set de MongoDB utiliza un proceso de elección totalmente automatizado para determinar qué miembro del conjunto se convertirá en el nuevo miembro primario. Los replica sets pueden desencadenar una elección en respuesta a una variedad de eventos, tales como los siguientes:

- Pérdida de conectividad con un miembro primario durante más tiempo que el tiempo de espera configurado (para MongoDB Atlas, el valor predeterminado es de 5 segundos, o 10 segundos en otros entornos).
- Adición de un nuevo nodo al replica set.
- Realización de tareas de mantenimiento en el replica set.

Durante cualquiera de estos eventos, algoritmos sofisticados controlan el proceso de elección de miembros. El algoritmo de elección procesa una serie de parámetros, incluido un análisis histórico para identificar qué miembros del replica set han aplicado las actualizaciones más recientes del primario, el estado del latido (ping o conectividad) y las prioridades definidas por el usuario asignadas a los miembros del conjunto. Este proceso garantiza que el miembro secundario más adecuado sea promovido a primario. Una vez que se ha elegido el nuevo miembro primario, los miembros secundarios restantes comienzan a replicar automáticamente desde la fuente de sincronización configurada, como se explica en la siguiente sección sobre *Replicación encadenada*. Si el primario original vuelve a estar en línea, reconocerá que ya no es el primario, se reconfigurará para convertirse en un miembro secundario del replica set y comenzará a ponerse al día.

---

### Sección 2: Configuración de replica sets

En esta sección, profundizamos en configuraciones especializadas de replica sets que van más allá de las configuraciones básicas de primario-secundario. Estas técnicas avanzadas pueden ayudarte a optimizar el rendimiento, reducir la sobrecarga operativa o satisfacer requisitos específicos de carga de trabajo. Si bien cada funcionalidad introduce complejidades adicionales, pueden resultar invaluables para los equipos que buscan perfeccionar sus despliegues de MongoDB.

> [!NOTE]
> La reconfiguración manual del replica set no está disponible en MongoDB Atlas.

#### Replicación encadenada (Chained replication)

De forma predeterminada, los secundarios pueden obtener los cambios de datos (entradas del oplog) desde el primario o desde otro secundario. La replicación encadenada permite que un secundario obtenga datos del oplog de otro secundario. Este enfoque puede ayudar a reducir la carga de red en el primario en despliegues grandes o distribuidos geográficamente. La replicación encadenada funciona de la siguiente manera:

1. MongoDB determina el secundario más cercano o más adecuado para que actúe como fuente de sincronización (*sync source*).
2. El secundario que se sincroniza obtiene continuamente entradas del oplog de esta fuente secundaria en lugar del primario.
3. Los cambios se propagan a través del replica set reduciendo el uso del ancho de banda en el nodo primario.

Aunque la replicación encadenada ofrece muchas ventajas, también puede presentar algunos inconvenientes:

| Ventajas | Desventajas |
| --- | --- |
| **Ayuda a despliegues distribuidos globalmente:** Los nodos secundarios en regiones remotas pueden sincronizarse desde una fuente geográficamente más cercana, reduciendo la latencia. | **Mayor retraso en las cadenas:** Si un secundario intermedio se retrasa, los nodos que dependen de él en la cadena también acumularán retraso. |
| **Optimiza el tráfico de red:** Particularmente beneficioso en despliegues multirregión donde el ancho de banda de red entre regiones puede ser limitado o costoso. | **Complejidad en la resolución de problemas:** Rutas de replicación más largas pueden complicar el diagnóstico de problemas de replicación. |
| — | **Retrasos en cascada:** Problemas de red que afecten a nodos intermedios pueden impactar a múltiples secundarios aguas abajo. |

> **Tabla 5.1:** Ventajas y desventajas de la replicación encadenada en replica sets de MongoDB

Puedes permitir (o no permitir) la replicación encadenada ajustando la configuración del replica set desde una conexión de MongoDB Shell a tu clúster:

```javascript
cfg = rs.conf(); 
cfg.settings = cfg.settings || {}; 
// true allows secondaries to replicate from other secondaries 
// false restricts them to replicate only from the primary 
cfg.settings.chainingAllowed = true; 
rs.reconfig(cfg);
```

> [!NOTE]
> La replicación encadenada está habilitada de forma predeterminada; sin embargo, está deshabilitada para replica sets de una sola región en MongoDB Atlas.

Cuando se utiliza la replicación encadenada, la monitorización se vuelve aún más crítica. El siguiente script imprimirá la fuente de sincronización y la información de estado de cada miembro del conjunto:

```javascript
// Check the sync source for each member 
rs.status().members.forEach(function(member) { 
  print("Member: " + member.name + ", Sync Source: " + (member.syncSourceHost || "none") + ", State: " + member.stateStr); 
});
```

Asegúrate de monitorizar más de cerca el retraso de replicación y la latencia del write concern mayoritario si el encadenamiento está habilitado, especialmente en entornos con alta latencia.

#### Etiquetas de replica set y nodos de analítica

MongoDB Atlas ofrece **nodos de analítica**, que son nodos especializados de solo lectura utilizados para aislar consultas que no deseas que afecten a tu carga de trabajo operativa. Son útiles para gestionar datos analíticos, como consultas de informes ejecutadas por herramientas de Business Intelligence (BI). Dentro del contexto de un replica set, los nodos de analítica son similares a otros miembros secundarios pero tienen una prioridad de 0 y no pueden ser elegidos como primarios. Sin embargo, mediante la configuración de etiquetas (*tags*) del replica set, se pueden excluir de las cargas de trabajo operativas típicas y dirigir específicamente a otras mediante una preferencia de lectura adecuada.

Por ejemplo, para configurar un miembro para analítica, se podría aplicar la siguiente reconfiguración de replica set:

```javascript
conf = rs.conf(); 
conf.members[0].tags = { "usage": "production" }; 
conf.members[1].tags = { "usage": "reporting" }; 
conf.members[2].tags = { "usage": "production" }; 
rs.reconfig(conf);
```

El nodo de analítica, que hemos identificado con una etiqueta de `usage: "reporting"`, puede ser el objetivo de cargas de trabajo específicas mediante el uso de la configuración de preferencia de lectura adecuada, como en el siguiente ejemplo:

```javascript
db.collection.find({}).readPref("secondary", [{ "usage": "reporting" }]);
```

Las etiquetas de replica set no se pueden configurar directamente en MongoDB Atlas; sin embargo, Atlas ofrece un conjunto de etiquetas predefinidas que se pueden utilizar para el aislamiento de cargas de trabajo:

| Nombre de etiqueta predefinida | Descripción | Ejemplo |
| --- | --- | --- |
| `nodeType` | Tipo de nodo. Los valores posibles son: `ELECTABLE`, `READ_ONLY`, `ANALYTICS`. | `{"nodeType" : "ANALYTICS"}` |
| `provider` | Proveedor en la nube en el que está aprovisionado el nodo. Los valores posibles son: `AWS`, `GCP`, `AZURE`. | `{"provider" : "AWS"}` |
| `region` | Región en la nube en la que reside el nodo. | `{"region" : "US_EAST_2"}` |

> **Tabla 5.2:** Nombres de etiquetas predefinidas comunes para miembros de replica sets de MongoDB

Para obtener una lista completa de las etiquetas predefinidas y los posibles valores de región disponibles en MongoDB Atlas, consulta [https://www.mongodb.com/docs/atlas/reference/replica-set-tags](https://www.mongodb.com/docs/atlas/reference/replica-set-tags).

Si una aplicación realiza operaciones complejas o de larga duración, como extracción, transformación y carga (ETL) o generación de informes, puedes aislar las consultas de la aplicación del resto de tu carga de trabajo operativa dirigiendo exclusivamente esas consultas a nodos de analítica. Esto se puede configurar según las etiquetas predefinidas para una aplicación que se conecte a un clúster de MongoDB Atlas:

```text
mongodb+srv://<db_username>:<db_password>@abc123.mongodb.net/test?readPreference=secondary&readPreferenceTags=nodeType:ANALYTICS
```

Configurar tu aplicación con la cadena de conexión anterior garantizará que todas las lecturas se dirijan únicamente a miembros secundarios que tengan aplicada la etiqueta `nodeType:ANALYTICS`.

> [!NOTE]
> Los nodos de analítica en MongoDB Atlas se configuran con una prioridad de 0, lo que impide que sean elegidos como primarios.

---

### Sección 3: Aspectos internos de la replicación y rendimiento

La replicación en MongoDB involucra mecanismos para mantener los datos sincronizados entre nodos mientras se gestionan los retrasos y el uso de recursos. Factores como el oplog, el control de las tasas de escritura y el tratamiento de los retrasos entre nodos influyen en el rendimiento general. Equilibrar estos elementos es importante para mantener la consistencia y la disponibilidad de los datos. En esta sección, analizaremos los aspectos clave de los aspectos internos de la replicación y las consideraciones de rendimiento en MongoDB.

#### Control de flujo (Flow control)

El **control de flujo** (*flow control*) es una funcionalidad en MongoDB que limita la velocidad a la que el primario aplica nuevas operaciones cuando los secundarios se quedan demasiado atrás. Esto ayuda a prevenir un retraso de replicación excesivo a costa de una latencia ligeramente mayor en lo que respecta a la confirmación de las escrituras.

MongoDB proporciona parámetros internos para ajustar el comportamiento del control de flujo. Por ejemplo, el parámetro `flowControlTargetLagSeconds` define el umbral de retraso aceptable antes de que se active el control de flujo:

```javascript
// Check current flow control settings 
db.adminCommand({ getParameter: 1, flowControlTargetLagSeconds: 1 }); 

// Configure flow control settings 
db.adminCommand({ setParameter: 1, flowControlTargetLagSeconds: 10 });
```

El ajuste predeterminado de 10 segundos debería ser óptimo para la mayoría de los casos de uso, y no se recomienda modificarlo.

> [!NOTE]
> El comando administrativo `setParameter` no está disponible en MongoDB Atlas.

#### Replicación y el oplog

El registro de operaciones (**oplog**) es un componente central de la replicación en MongoDB. Es una colección limitada (*capped collection*) especial donde los nodos registran todas las operaciones de escritura. Los nodos secundarios utilizan el oplog para replicar cambios y mantenerse sincronizados con el primario.

Estas son algunas características clave del oplog:

- **Colección limitada (*Capped collection*):** El oplog tiene de forma predeterminada un tamaño fijo que opera sobre la base de *primero en entrar, primero en salir* (FIFO). Las entradas más antiguas se eliminan automáticamente cuando el oplog alcanza su límite de tamaño.
- **Proceso de replicación:** Los nodos secundarios aplican continuamente las entradas del oplog desde el primario para replicar los cambios.
- **Consideraciones de rendimiento:** El dimensionamiento adecuado del oplog es crucial. Si el oplog es demasiado pequeño, los nodos secundarios pueden retrasarse y requerir una resincronización completa (*full resync*). Por el contrario, un oplog sobredimensionado puede consumir almacenamiento innecesario.

Supongamos que tu carga de trabajo genera 2 GB de actualizaciones por hora. Para garantizar una replicación fluida, el oplog debe tener el tamaño suficiente para almacenar varias horas de operaciones, típicamente entre 24 y 48 horas. Esto reduce el riesgo de resincronizaciones prolongadas si un nodo secundario se desconecta temporalmente.

Por ejemplo, si configuras un tamaño de oplog de 10 GB, esto proporcionará aproximadamente 5 horas de historial de operaciones. Este búfer permite a los nodos secundarios ponerse al día después de breves interrupciones de red o períodos de mantenimiento sin requerir una resincronización completa de los datos, pero puede ser demasiado corto si el nodo falla de una manera que toma más de 5 horas volver a ponerlo en línea.

Un oplog más grande proporciona una ventana de tiempo más amplia para que los secundarios se pongan al día si se retrasan debido a problemas de red, restricciones de recursos o mantenimiento. Esto es particularmente importante en entornos con alto rendimiento de transacciones o durante tiempos de inactividad planificados para los nodos secundarios.

Para determinar el tamaño adecuado del oplog para tu despliegue, considera lo siguiente:

- El volumen de escritura promedio y pico de tu aplicación
- La duración máxima esperada de posibles interrupciones
- La confiabilidad de la red entre centros de datos (para despliegues distribuidos geográficamente)
- La cantidad de nodos secundarios (más secundarios pueden requerir una ventana de tiempo más amplia)

MongoDB proporciona herramientas para monitorizar el uso del oplog y estimar tu ventana actual:

```javascript
// Check oplog size and replication window 
db.printReplicationInfo(); 

// Sample output: 
// configured oplog size: 5120MB 
// log length start to end: 86400secs (24hrs) 
// oplog first event time: Wed Apr 02 2025 10:03:25 GMT+0000 
// oplog last event time: Thu Apr 03 2025 10:03:25 GMT+0000 
// now: Thu Apr 03 2025 10:05:01 GMT+0000
```

Los límites del oplog se pueden establecer de dos maneras, por **tamaño** y por **tiempo**:

- `size`: El tamaño máximo del oplog en megabytes, que se puede configurar a cualquier valor entre 990 MB y 1 petabyte.
- `minRetentionHours`: El número mínimo de horas para preservar una entrada del oplog.

Como el oplog es una colección limitada, cuando se alcancen estos límites configurados, las entradas más antiguas del oplog se eliminarán.

Cambiar el tamaño configurado del oplog de su valor actual a 16 GB se podría hacer de la siguiente manera:

```javascript
db.adminCommand({ "replSetResizeOplog": 1, size: Double(16384)})
```

De manera similar, si en lugar de un tamaño fijo quisieras asegurarte de que siempre estuvieran disponibles exactamente 48 horas de contenido del oplog, el comando sería:

```javascript
db.adminCommand({ "replSetResizeOplog": 1, minRetentionHours: 48})
```

> [!WARNING]
> **Riesgo de agotamiento del espacio en disco con `minRetentionHours`:**
> Cuando `minRetentionHours` está configurado, el oplog puede crecer sin restricciones para retener las entradas durante el número de horas configurado. Esto puede resultar en una reducción o agotamiento del espacio en disco del sistema debido a una combinación de alto volumen de escritura y un período de retención prolongado.

Cambiar el tamaño del oplog o el período mínimo de retención de un miembro de replica set determinado con `replSetResizeOplog` no cambia el tamaño del oplog de ningún otro miembro en el replica set. Debes ejecutar `replSetResizeOplog` en cada miembro del replica set de tu clúster para cambiar el tamaño del oplog o el período mínimo de retención para todos los miembros.

#### Gestión del retraso de replicación

El **retraso de replicación** (*replication lag*) ocurre cuando los nodos secundarios no pueden mantener el ritmo de las operaciones que procesa el primario. Esto puede dar lugar a lecturas obsoletas (*stale reads*) y tiempos de conmutación por error más prolongados si el nodo rezagado necesita convertirse en primario. Para minimizar el retraso de replicación, considera implementar las siguientes estrategias:

| Estrategia | Acción | Consideraciones |
| --- | --- | --- |
| **Optimizar la red** | Colocar los secundarios más cerca del primario o actualizar los enlaces de red. | Considerar enlaces de red dedicados entre miembros del replica set. Implementar priorización de ancho de banda para el tráfico de replicación. |
| **Escalar recursos** | Incrementar la capacidad de CPU, memoria o I/O de disco. | Actualizar el hardware en los nodos existentes. |
| **Mejorar la segmentación de lecturas** | Descargar consultas intensivas a secundarios dedicados para analítica, manteniendo el resto del replica set equilibrado. | Configurar preferencias de lectura para dirigir cargas de trabajo específicas a los nodos apropiados. |

> **Tabla 5.3:** Estrategias para reducir el retraso de replicación en replica sets de MongoDB

Al abordar de manera proactiva el retraso de replicación mediante estas estrategias, puedes garantizar conmutaciones por error más rápidas, un rendimiento de lectura más consistente y una mayor estabilidad general dentro de tu replica set. La monitorización regular y el ajuste fino basado en los patrones de carga de trabajo ayudarán a mantener una replicación óptima a medida que tu despliegue escala.

---

### Sección 4: Estrategias de lectura y escritura

MongoDB ofrece estrategias flexibles para optimizar lecturas y escrituras en replica sets. La configuración de la preferencia de lectura determina qué nodos gestionan las consultas de lectura, equilibrando consistencia, disponibilidad o latencia. La garantía de escritura define cuántos nodos deben confirmar una escritura, lo que afecta a la durabilidad de los datos frente a la latencia de escritura.

Ajustar cuidadosamente estas estrategias ayuda a gestionar la latencia y mantener la resiliencia. En esta sección, analizaremos los enfoques clave y las consideraciones para las operaciones de lectura y escritura en MongoDB.

#### Preferencia de lectura (Read preference)

Un replica set contendrá más de un servidor capaz de atender una operación, y las bibliotecas cliente de MongoDB pueden realizar la selección del servidor en función de una preferencia de lectura configurada para garantizar que las operaciones se enruten al servidor deseado.

De forma predeterminada, una aplicación dirige sus operaciones de lectura al miembro primario en un replica set (es decir, el modo de preferencia de lectura es `"primary"`); sin embargo, los clientes pueden especificar una preferencia de lectura para enviar operaciones de lectura a los secundarios.

> **Figura 5.3:** Comportamiento de la preferencia de lectura de MongoDB a través de centros de datos.

La preferencia de lectura consta del **modo de preferencia de lectura** y, opcionalmente, una **lista de conjuntos de etiquetas** (*tag set list*) y la opción `maxStalenessSeconds`. Dado que los miembros del replica set pueden retrasarse respecto al primario (debido a congestión de red, bajo rendimiento de disco, operaciones de larga duración, etc.), la opción `maxStalenessSeconds` te permite especificar un retraso de replicación máximo (o nivel de obsolescencia) para las lecturas desde los secundarios.

Cuando la obsolescencia estimada de un secundario supera `maxStalenessSeconds`, el cliente deja de usarlo para operaciones de lectura. De forma predeterminada, no hay una obsolescencia máxima y los clientes no considerarán el retraso de un secundario al elegir dónde dirigir una operación de lectura; sin embargo, al configurar esta opción, debes especificar un valor de 90 segundos o más.

Hay varios modos de preferencia de lectura disponibles:

| Modo de preferencia de lectura | Descripción |
| --- | --- |
| `primary` | La preferencia de lectura predeterminada, donde todas las operaciones leen del primario actual del replica set. Para maximizar la consistencia y evitar lecturas obsoletas, se debe utilizar este modo. |
| `primaryPreferred` | En la mayoría de las situaciones, las operaciones leen del primario, pero si no está disponible, leen de los miembros secundarios. Este modo permite la máxima disponibilidad, ya que se entregarán operaciones de lectura consistentes siempre que haya un primario disponible. Si el primario no está disponible, aún puedes consultar los secundarios. |
| `secondary` | Todas las operaciones leen de los miembros secundarios del replica set. |
| `secondaryPreferred` | Las operaciones típicamente leen datos de miembros secundarios del replica set. Si el replica set tiene solo un miembro primario y ningún otro miembro, las operaciones leen datos del miembro primario. |
| `nearest` | Para minimizar la latencia, las operaciones leen de un miembro elegible aleatorio del replica set, independientemente de si ese miembro es primario o secundario, según un umbral de latencia especificado. La operación considera: la opción `localThresholdMS`, la opción `maxStalenessSeconds` y cualquier lista de conjuntos de etiquetas especificada. |

> **Tabla 5.4:** Modos de preferencia de lectura en MongoDB

Para aplicaciones distribuidas geográficamente, una preferencia de lectura de `nearest` puede mejorar aún más el rendimiento de lectura, ya que las operaciones se enrutarán a cualquier miembro con la ventana de latencia más pequeña, según lo define `localThresholdMS` (por defecto, 15 milisegundos).

Si un miembro o miembros del replica set están asociados con etiquetas, puedes especificar una lista de conjuntos de etiquetas (array de conjuntos de etiquetas) en la preferencia de lectura para dirigirte a esos miembros.

Por ejemplo, considera la siguiente lista con tres conjuntos de etiquetas:

```javascript
[ { "region": "South", "datacenter": "A" }, { "rack": "rack-1" }, { } ]
```

Primero, MongoDB intenta encontrar miembros etiquetados con `"region": "South"` y `"datacenter": "A"`. Si se encuentra un miembro, no se consideran los conjuntos de etiquetas restantes. En su lugar, MongoDB utiliza este conjunto de etiquetas para encontrar a todos los miembros elegibles.

Si no se encuentra ningún miembro, se prueba a continuación `{ "rack": "rack-1" }`, seguido de la etiqueta final `{ }`, que coincidirá con cualquier miembro elegible.

> [!NOTE]
> Las etiquetas y `maxStalenessSeconds` no son compatibles con el modo de preferencia de lectura `primary`.

Las configuraciones de preferencia de lectura permiten a las aplicaciones dirigirse a los miembros primarios o secundarios del replica set según necesidades específicas. Esto puede mejorar el rendimiento y la disponibilidad al distribuir las cargas de lectura entre múltiples nodos, reducir la latencia y garantizar el acceso continuo a los datos incluso si el nodo primario no está disponible.

#### Garantía de escritura y durabilidad (Write concern and durability)

En los replica sets de MongoDB, el **write concern** (garantía de escritura) es una opción de configuración importante que determina el nivel de confirmación que un cliente requiere de la base de datos al realizar una operación de escritura. Este mecanismo impacta directamente en el delicado equilibrio entre la durabilidad de los datos y el rendimiento del sistema.

A partir de MongoDB 5.0, el write concern predeterminado implícito es `w: "majority"`. Con este write concern, las escrituras solicitan la confirmación de que la mayoría calculada de los miembros votantes con almacenamiento de datos ha escrito duraderamente el cambio en su oplog local. La mayoría calculada se determina tomando el menor de los siguientes valores:

- La mayoría de todos los miembros votantes (incluidos los árbitros)
- El número de todos los miembros votantes con almacenamiento de datos

El write concern para replica sets describe la cantidad de miembros con almacenamiento de datos (es decir, el primario y los secundarios, pero no los árbitros) que deben confirmar una operación de escritura antes de que la operación se devuelva como exitosa.

> **Figura 5.4:** Write concern con confirmación mayoritaria en MongoDB.

Una aplicación que emite una operación de escritura espera hasta que el primario reciba la confirmación del número requerido de miembros para el write concern especificado:

- Para un write concern de `w` mayor que 1 o `w: "majority"`, el primario espera hasta que el número requerido de secundarios confirme la escritura antes de devolver la confirmación del write concern.
- Para un write concern de `w: 1`, el primario puede devolver la confirmación del write concern tan pronto como aplique localmente la escritura, ya que es elegible para contribuir al write concern solicitado.

Cuantos más miembros confirmen una escritura, menos probable es que los datos escritos se reviertan (*rollback*) si el primario falla. Sin embargo, especificar un write concern alto puede aumentar la latencia, ya que el cliente debe esperar hasta recibir el nivel solicitado de confirmación.

El write concern se especifica utilizando dos parámetros principales: `w` y `wtimeout`:

1. **`w`:** Determina la cantidad de nodos que deben confirmar la escritura:
   - **Valores numéricos (1, 2, 3):** Número específico de miembros del replica set.
   - **`"majority"`:** (Predeterminado) Una mayoría de miembros votantes debe confirmar.
   - **Etiquetas de replica set:** Subconjunto personalizado de miembros del replica set.
2. **`wtimeout`:** Especifica un límite de tiempo, en milisegundos, para que una operación de escritura se propague a suficientes miembros para alcanzar el write concern después de que la operación tenga éxito en el primario. Si se supera el valor de `wtimeout` y se devuelve un error de write concern al cliente, la operación de escritura probablemente aún tendrá éxito; sin embargo, el cliente no estará esperando más tiempo de este período para obtener la confirmación. Por defecto, `wtimeout` es "infinito", por lo que si deseas que tu aplicación devuelva un error en lugar de esperar hasta que la replicación a una mayoría calculada del clúster tenga éxito, debes proporcionar tu propio valor adecuado de `wtimeout`.

El siguiente ejemplo demuestra la configuración de un write concern personalizado en una operación de inserción que garantiza que la escritura ha sido confirmada por la mayoría calculada de nodos y devolverá un error de write concern si la escritura no ha sido confirmada dentro de 5 segundos:

```javascript
db.collection.insertOne( 
  { item: "example" }, 
  { writeConcern: { w: "majority", wtimeout: 5000 } } 
);
```

Todos los drivers de MongoDB brindan la capacidad de especificar write concerns tanto a nivel de conexión como por operación individual, lo que permite un control granular.

Puedes modificar el write concern predeterminado global emitiendo el comando `setDefaultRWConcern`:

```javascript
db.adminCommand({ "setDefaultRWConcern" : 1, "defaultWriteConcern" : { "w" : 2 } })
```

El ejemplo anterior establece el write concern global en `w: 2`. Si emites una operación de escritura con un write concern específico, la operación de escritura utiliza su propio write concern en lugar del predeterminado.

Recomendamos dejar `w` en su valor predeterminado `"majority"`, aunque pueda parecer que la latencia sería mejor sin esperar a la replicación. Ten en cuenta que si los secundarios comienzan a retrasarse, el control de flujo entrará en acción y comenzará a regular tus escrituras.

---

### Sección 5: Resumen

El sistema de replicación de MongoDB proporciona una base sólida para construir despliegues de bases de datos altamente disponibles y tolerantes a fallos. La arquitectura de replica sets, combinada con la conmutación por error automática a través de elecciones, garantiza que tu base de datos pueda soportar fallos de nodos mientras mantiene la integridad de los datos. El oplog sirve como la columna vertebral del proceso de replicación, permitiendo que los nodos secundarios se mantengan sincronizados con el primario.

Al diseñar tu replica set, considera factores como la distribución geográfica de los datos y el tamaño adecuado del oplog para las características de tu carga de trabajo. Estas decisiones impactarán significativamente en la resiliencia de tu base de datos, el rendimiento y la capacidad de satisfacer las necesidades específicas de tu aplicación.

Recuerda que la configuración adecuada no es una tarea de una sola vez, sino un proceso continuo que debe evolucionar con el crecimiento de tu aplicación y los requisitos cambiantes. A través de la observación continua y mejoras iterativas, puedes mantener un comportamiento de replicación óptimo incluso a medida que tu despliegue de MongoDB escala.

En el próximo capítulo, exploraremos cómo el particionamiento (*sharding*) de MongoDB funciona junto con la replicación para proporcionar escalabilidad horizontal para despliegues con grandes conjuntos de datos y requisitos de alto rendimiento.
