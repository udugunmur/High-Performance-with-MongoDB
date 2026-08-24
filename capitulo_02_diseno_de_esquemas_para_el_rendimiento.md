# Parte 1: Fundamentos y Arquitectura de MongoDB

## Capítulo 2: Diseño de Esquemas para el Rendimiento

MongoDB fue creado para cerrar la brecha entre los almacenes clave-valor rápidos y horizontalmente escalables y las bases de datos relacionales tradicionales. Para lograr el mejor rendimiento, necesitas comprender las fortalezas de MongoDB y diseñar tu aplicación para aprovecharlas. Ya sea que manejes grandes volúmenes de lecturas, escrituras o ambos, el objetivo es equilibrar la legibilidad, la mantenibilidad y la velocidad. El diseño de esquemas flexible de MongoDB ofrece oportunidades únicas, pero requiere una planificación cuidadosa para evitar errores comunes.

En este capítulo, cubriremos los principios fundamentales del diseño de esquemas en MongoDB para un alto rendimiento. Comenzaremos abordando los principios clave del diseño de esquemas en MongoDB y aclarando algunos malentendidos comunes. Luego, veremos cómo el modelo de documentos de MongoDB facilita la creación de esquemas flexibles y eficientes. Después de eso, revisaremos los errores comunes y los antipatrones que pueden perjudicar el rendimiento o hacer que tus datos sean más difíciles de gestionar. Finalmente, compartiremos patrones prácticos de diseño de esquemas para ayudarte a optimizar lecturas y escrituras. Para consolidar todo, aplicaremos estas ideas a una aplicación de ejemplo para que puedas ver cómo funcionan en la práctica.

Este capítulo cubrirá los siguientes temas:

- Principios fundamentales del diseño de esquemas
- Puntos fuertes del modelo de esquemas de MongoDB
- Uso de la validación de esquemas para la integridad de los datos
- Patrones de diseño de esquemas organizados por beneficios

---

### Sección 1: Comprensión de los principios fundamentales del diseño de esquemas

El diseño de esquemas en MongoDB está impulsado por la forma en que tu aplicación accede y modifica los datos; no existe una única estructura correcta que se aplique a todos los casos de uso. Este es un cambio respecto al modelo relacional, donde la normalización es el punto de partida predeterminado y la desnormalización es un paso de optimización del rendimiento. En MongoDB, comienzas entendiendo tu carga de trabajo y luego diseñas tu esquema para que coincida con ella.

En esta sección, cubriremos principios clave como la colocación de datos (*data collocation*), los compromisos entre lectura y escritura, el dimensionamiento de documentos y los errores comunes. Estas pautas te ayudarán a construir modelos de datos que sean eficientes y estén alineados con el comportamiento de tu aplicación.

#### No hay una única manera correcta

Aquí está lo más importante sobre el diseño de esquemas que quizás no te hayas dado cuenta: no existe una única forma correcta de estructurar tus documentos. ¡Sí, leíste bien! Cada caso de uso exige un equilibrio único entre la eficiencia de lectura y escritura. La clave es pensar primero en la carga de trabajo de tu aplicación; los datos que se recuperan juntos con frecuencia deben almacenarse juntos para evitar búsquedas costosas.

Esto es fundamentalmente diferente de cómo pudiste haber aprendido a gestionar datos en bases de datos relacionales. En ese modelo, la normalización de datos es el enfoque esperado desde el principio. Solo cuando el rendimiento no puede seguir el ritmo de un modelo de datos completamente normalizado, comienzas a desnormalizar selectivamente parte de la información en función de su uso. Con MongoDB, comenzamos con la pregunta: *¿Cómo se utilizarán estos datos?* y creamos el modelo de datos que mejor se adapte a nuestros patrones de acceso.

Piensa en la planificación urbana. Algunas ciudades aíslan las zonas residenciales, comerciales e industriales en áreas distintas. Pero en una ciudad bien diseñada, las áreas no se organizan estrictamente por tipo, sino como vecindarios donde los habitantes tienen a su alcance las necesidades diarias. De manera similar, MongoDB te brinda la flexibilidad de organizar tus datos según la forma en que tu aplicación los usa realmente, no mediante categorizaciones arbitrarias.

#### Colocación de datos (Data collocation)

Una vez identificadas las entidades con las que trabajará tu aplicación, la decisión principal es si incrustar (*embed*) los datos relacionados o almacenarlos por separado y referenciarlos. Te preguntarás repetidamente si un objeto es una entidad independiente que debe almacenarse en su propia colección o si es un atributo de otro objeto y debe almacenarse como parte de este. De igual manera, para cada atributo de un objeto, deberás considerar si incrustarlo directamente o almacenarlo por separado.

Aquí es donde entra en juego el principio de **los datos que se utilizan juntos deben almacenarse juntos**. Puede sonar simple a primera vista, pero es poderoso cuando comprendes sus implicaciones. Así es como se aplica en la práctica:

- **Incrustar datos que siempre se recuperan juntos:** Esto reduce la cantidad de viajes de ida y vuelta (*round trips*) a la base de datos y mantiene las lecturas eficientes. Por ejemplo, incrustar las líneas de pedido (*order line items*) dentro de un documento de pedido tiene sentido si habitualmente se accede a ellos juntos.
- **Separar los datos a los que se accede con poca frecuencia:** Mantén los campos grandes pero raramente utilizados fuera del documento principal. Esto ayuda a prevenir la sobrecarga si la mayoría de las consultas no los necesitan. Almacenar atributos grandes que solo se necesitan ocasionalmente en un documento incrementa la I/O de disco y desperdicia memoria RAM. Por ejemplo, almacenar una imagen de tamaño completo de un usuario en el documento de usuario principal no es eficiente si solo se muestra una pequeña miniatura en la mayoría de las páginas de usuario.

El peor error probablemente sería tratar a MongoDB como una base de datos relacional, normalizando los datos en múltiples colecciones y luego uniéndolos para cada consulta. Por otro lado, la sobreincrustación (*over-embedding*) también puede ser subóptima si infla tus documentos en extremo. Terminarás necesitando significativamente más memoria caché, operaciones de entrada/salida por segundo (IOPS) y ancho de banda de red que si estructuraras los datos de acuerdo con las necesidades de tu aplicación.

#### Compensaciones entre lectura y escritura

Al diseñar tu esquema, puedes enfrentarte a requisitos contradictorios entre optimizar para lecturas frente a optimizar para escrituras. Esto no es exclusivo de MongoDB, pero el modelo de documentos te ofrece más opciones para resolver estos conflictos. Aquí hay algunos factores comunes a considerar al equilibrar el rendimiento de lectura y escritura en el diseño de tu esquema:

- **Indexación:** Los índices aceleran las lecturas, pero añaden sobrecarga a las escrituras y consumen otros recursos. Añadir múltiples índices a una colección puede mejorar drásticamente el rendimiento de las consultas, pero encarecerá las operaciones de escritura. Es un compromiso clásico, pero vale la pena asumirlo si los índices están correctamente diseñados para tu aplicación.
- **Acuerdos de nivel de servicio estrictos (SLAs):** Prioriza las operaciones con los requisitos de latencia más estrictos. A veces optimizas para escrituras y otras para lecturas, rara vez para ambas por igual. Por ejemplo, un sistema de procesamiento de pedidos puede priorizar escrituras rápidas, mientras que un sistema de informes puede optimizarse para la eficiencia de lectura.
- **Reducción de I/O:** Trabaja para minimizar la cantidad de lecturas y escrituras de datos. Cada bloque de datos al que accedes tiene un coste. Si puedes eliminar lecturas o escrituras innecesarias, todas las operaciones se vuelven más económicas y rápidas.

Estas consideraciones también influyen en si modelar los datos utilizando documentos grandes o pequeños, lo que afecta a la eficiencia con la que tu aplicación puede leer, escribir y actualizar información.

#### Documentos pequeños frente a grandes

Comprender cómo MongoDB almacena los documentos en el disco es crucial para optimizar el rendimiento. El motor de almacenamiento WiredTiger de MongoDB, que se cubre con más detalle en el **Capítulo 7: Motores de Almacenamiento**, utiliza una arquitectura orientada a páginas, donde los documentos se almacenan en páginas que se cargan en memoria según sea necesario.

He aquí por qué esto importa:

- **Tamaño mínimo de página:** WiredTiger tiene un tamaño mínimo de página sin comprimir de 32 KB. Los documentos más pequeños que este umbral (menos de 32 KB sin comprimir) comparten una página con otros documentos, lo que permite recuperar múltiples documentos pequeños en una sola lectura de página.
- **Fragmentación de documentos relacionados:** Si los datos relacionados se dividen en múltiples documentos, tu aplicación termina realizando múltiples consultas para recuperar el conjunto de datos completo. Además, estos documentos pueden residir en páginas diferentes, requiriendo más operaciones de I/O para recuperar todos los datos relacionados.
- **Amplificación de escritura:** Cuando se actualizan documentos grandes, incluso con cambios pequeños, el documento completo debe escribirse en disco durante los puntos de control (*checkpoints*). Cuanto más grande sea el documento, más probable es que cause escrituras mayores de lo necesario.

Comprender esto nos lleva al siguiente principio importante: **las cargas de trabajo con alta velocidad de lectura se benefician de los patrones de documentos incrustados**. Esto se debe a que los datos relacionados se almacenan en un solo lugar, en una sola página. Por otro lado, para **cargas de trabajo con alta velocidad de escritura**, donde actualizas con frecuencia pequeñas porciones de datos, los patrones de múltiples documentos pueden ser más eficientes.

#### Mitos comunes

Desmintamos algunos malentendidos comunes sobre el diseño de esquemas en MongoDB:

- **Desnormalización:** Desnormalizar datos no siempre significa más almacenamiento o duplicación de datos. En algunos casos, incrustar datos relacionados en un solo lugar reduce el uso general de espacio y disminuye la cantidad de índices requeridos. Por ejemplo, incrustar líneas de pedido dentro de un documento de pedido elimina la necesidad de índices de ID de pedido tanto en la colección de pedidos como en la de líneas de pedido, y puede ayudar a reducir el tamaño total de los datos. Incrustar datos de dominio a los que se accede frecuentemente y que rara vez o nunca cambian también reducirá búsquedas adicionales y mejorará el rendimiento general.
- **Esquema dinámico:** MongoDB ofrece flexibilidad, pero no tienes que usarla obligatoriamente. Puedes aplicar un esquema estricto a través de la capa de tu aplicación o mediante las capacidades de validación de esquemas propias de MongoDB, o incluso ambas. El esquema flexible es una opción, no un requisito.
- **Diseño intencional:** Si no diseñaste conscientemente tu estructura de datos, en realidad no es un esquema. Que alguien te pase un JSON que guardas directamente en la base de datos no es diseño de esquemas; es simplemente almacenar datos brutos (*payload*). El verdadero diseño de esquemas refleja las necesidades y requisitos específicos de tu aplicación.
- **La indexación no es automática:** No es un mito muy común, pero existe. Cada colección crea automáticamente un índice único en el campo obligatorio `_id`, que es la clave primaria de cada registro; si no lo proporcionas con el documento al insertarlo, se generará automáticamente. Sin embargo, una parte importante del diseño de esquemas es descubrir por qué atributos secundarios consultarás y asegurarte de crear todos los índices necesarios para respaldar eficientemente esas consultas. Aprenderás más sobre índices en el **Capítulo 3: Índices**.

¿Recuerdas cuando los profesionales de las bases de datos relacionales debatían si cada tabla necesitaba una clave subrogada o una clave natural? ¡Ahora tenemos discusiones más interesantes sobre si incrustar o referenciar datos relacionados, conversaciones que impactan directamente en el rendimiento de la aplicación!

---

### Sección 2: Puntos fuertes clave del diseño de esquemas en MongoDB

En comparación con las bases de datos relacionales, el modelo de documentos de MongoDB habilita patrones que simplifican el acceso a los datos, reducen la complejidad de las consultas, mejoran el rendimiento para cargas de trabajo con alta densidad de lectura y escritura, y se adaptan más fácilmente a los requisitos cambiantes de las aplicaciones. En lugar de imponer una estructura rígida, MongoDB permite a los desarrolladores modelar los datos de manera que reflejen los casos de uso del mundo real y los patrones de acceso. Esta flexibilidad es el núcleo del enfoque de MongoDB para el diseño de esquemas, permitiendo a los desarrolladores crear aplicaciones optimizadas para la velocidad y la escalabilidad. En esta sección, cubriremos los puntos fuertes clave del diseño de esquemas en MongoDB, incluido el manejo de relaciones uno a muchos, la incrustación de entidades débiles, el soporte para atributos dinámicos, el aprovechamiento de cachés e instantáneas, la optimización para casos de uso comunes y la adaptación fluida a la evolución de los esquemas.

#### Relaciones uno a muchos

Las relaciones uno a muchos en MongoDB se tratan como ciudadanas de primera clase, disfrutando los arrays, objetos y arrays de objetos de capacidades completas de consulta, actualización e indexación. Esta capacidad está integrada en la base del modelo de documentos de MongoDB, en lugar de ser un añadido posterior. Esto hace que MongoDB sea perfecto para almacenar datos estructurados y repetitivos, como comentarios en una publicación de blog, etiquetas para un producto o variaciones en mercancías. Por ejemplo, en una plataforma de blogs, el documento de una publicación puede contener sus comentarios en un array, lo que permite a la aplicación recuperar la publicación y sus comentarios en una sola consulta. Al almacenar los datos relacionados juntos, MongoDB elimina la necesidad de uniones costosas, reduce la complejidad de las consultas y minimiza las operaciones de I/O de disco, mejorando el rendimiento general.

#### Incrustación de entidades débiles

Las entidades débiles (elementos que dependen de una entidad principal para tener contexto) son candidatas ideales para la incrustación en MongoDB. Por ejemplo, las líneas de pedido en una plataforma de comercio electrónico dependen intrínsecamente de su pedido principal. Incrustar estas líneas de pedido dentro del documento de pedido garantiza que todos los datos relacionados se almacenen juntos, sin necesidad de búsquedas o uniones separadas. Un pedido sin sus líneas de pedido tiene poco valor, y mantenerlos juntos permite a los desarrolladores consultar y actualizar los datos del pedido de manera eficiente. Este enfoque mejora el rendimiento al reducir las operaciones de I/O y la complejidad de las consultas, acelerando la recuperación de datos y simplificando la lógica de la aplicación al mismo tiempo.

#### Atributos dinámicos

Las bases de datos relacionales a menudo tienen dificultades para modelar entidades donde los nombres de los campos o la cantidad de atributos no se conocen de antemano. Estos desafíos suelen implicar costosas migraciones de esquemas para agregar nuevas columnas o requieren almacenar los atributos en formatos engorrosos e ineficientes. MongoDB, sin embargo, adopta el modelado de datos dinámicos de forma nativa. Por ejemplo, un catálogo de productos puede incluir atributos variables como "color" para prendas de vestir o "tamaño del motor" para vehículos, sin requerir definiciones rígidas ni cambios estructurales. Los documentos pueden almacenar fácilmente nombres de atributos como claves con los valores correspondientes o utilizar arrays de pares clave-valor, ambos con soporte para indexación y consultas eficientes. Esto elimina la sobrecarga operativa y garantiza consultas más rápidas, incluso a medida que los datos evolucionan.

#### Cachés e instantáneas (Snapshots)

En las bases de datos tradicionales, la normalización de datos desaconseja la redundancia, pero MongoDB permite la duplicación selectiva para optimizar los patrones de acceso frecuentes. Por ejemplo, almacenar la dirección de envío de un cliente directamente dentro de cada documento de pedido garantiza una recuperación rápida de esta información sin necesidad de consultar una colección separada. De manera similar, almacenar un puñado de las acciones más recientes de un usuario, como publicaciones o reseñas, dentro de su documento principal reduce las consultas repetidas y acelera el acceso a los datos solicitados con frecuencia. Este uso de la duplicación de datos actúa como una caché eficaz o una instantánea en un momento determinado (*point-in-time snapshot*), reduciendo la sobrecarga de I/O y garantizando consultas más rápidas para aplicaciones sujetas a un alto tráfico de usuarios.

#### Optimización para casos de uso comunes

Algunos de los ejemplos mencionados anteriormente te permiten optimizar tu sistema para operaciones que ocurren miles de veces por minuto, como usuarios que consultan sus pedidos o las publicaciones de sus amigos, y te permiten preocuparte menos por operaciones que pueden ocurrir una vez cada mucho tiempo, si es que ocurren (¿con qué frecuencia un usuario cambia su nombre, y realmente esa operación necesita ser instantánea?). Esta optimización permite a los desarrolladores concentrarse en los flujos de trabajo clave, como recuperar publicaciones de usuarios o detalles de pedidos, mientras despriorizan operaciones raras, como usuarios cambiando la información de su cuenta. La flexibilidad del esquema de MongoDB permite a los desarrolladores centrarse en optimizar estas operaciones frecuentes, reduciendo la sobrecarga de procesamiento innecesaria y garantizando un rendimiento fluido y rápido para las transacciones cotidianas.

#### Evolución del esquema

¿Alguna vez has intentado añadir una columna a una tabla grande en una base de datos relacional en producción? Con el esquema dinámico de MongoDB, puedes comenzar a usar campos nuevos de inmediato mientras actualizas los documentos antiguos de forma diferida (*lazily*) o no los actualizas en absoluto, según tus necesidades. Las aplicaciones deben manejar adecuadamente nuevos campos o formas en los documentos. Esto puede garantizar la compatibilidad hacia atrás y transiciones fluidas durante las actualizaciones del esquema. Las buenas capas de acceso a datos en aplicaciones de MongoDB comprenden que los esquemas pueden evolucionar con el tiempo sin requerir una conversión completa de los datos.

Las fortalezas del diseño de esquemas de MongoDB proporcionan flexibilidad y eficiencia para aplicaciones modernas, capacitando a los desarrolladores para construir modelos de datos a medida que maximicen el rendimiento en el mundo real. Ya sea manejando relaciones uno a muchos, incrustando entidades débiles, admitiendo atributos dinámicos, aprovechando el almacenamiento en caché e instantáneas, optimizando para operaciones de alta frecuencia o facilitando la evolución del esquema, MongoDB permite a los desarrolladores crear aplicaciones de alto rendimiento que se adaptan a las necesidades cambiantes. Al simplificar las consultas, reducir la latencia y agilizar los patrones de acceso a los datos, MongoDB ofrece la potencia y la versatilidad requeridas para cargas de trabajo modernas y escalables. Su modelo de documentos no es solo una conveniencia; es una piedra angular de la optimización del rendimiento para aplicaciones del mundo real.

---

### Sección 3: Validación de esquemas

Si bien gran parte del diseño de esquemas se centra en cómo se estructuran los datos y cómo se accede a ellos, un aspecto a menudo pasado por alto pero crítico es la validación de esquemas. El hecho de que MongoDB sea flexible no significa que debas permitir que se almacene cualquier estructura de datos. La validación de esquemas es una herramienta importante para mantener la integridad de los datos y es casi completamente gratuita en términos de impacto en el rendimiento. El coste de rendimiento de validar documentos a medida que se insertan o actualizan es insignificante en comparación con el coste total de la escritura, y ofrece varios beneficios prácticos:

- **Detectar errores de forma temprana:** La validación evita que datos incorrectos o mal formados entren en tu base de datos.
- **Hacer cumplir las reglas de negocio:** Puedes definir requisitos como valores mínimos o patrones válidos directamente en tu modelo de datos.
- **Documentar tu esquema:** Las reglas de validación sirven como documentación viva para tu modelo de datos.
- **Evolución fluida:** Puedes adaptar fácilmente las reglas de validación a medida que tu esquema evoluciona.

Aunque MongoDB ofrece una gran flexibilidad, la validación de esquemas garantiza que dicha flexibilidad no se consiga a expensas de la integridad de los datos. Al definir reglas claras para tu modelo de datos, no solo previenes errores y haces cumplir la lógica de negocio, sino que también sientas las bases para esquemas mantenibles y en constante evolución. Veamos ahora los errores comunes en el diseño de esquemas, muchos de los cuales pueden evitarse con una validación reflexiva y una sólida comprensión de la estructura y los patrones de uso de tus datos.

---

### Sección 4: Errores comunes en el diseño de esquemas

El modelo de documentos flexible de MongoDB ofrece potentes ventajas cuando se utiliza de forma meditada. Las mismas características que permiten un alto rendimiento y agilidad para el desarrollador pueden dar lugar a ineficiencias o cuellos de botella si se aplican incorrectamente. Los errores comunes en el diseño de esquemas pueden socavar el rendimiento, aumentar la complejidad o anular los beneficios del modelo de MongoDB. Comprender estos escollos te ayudará a tomar decisiones de diseño mejor fundamentadas y evitar costosas reescrituras en el futuro.

#### Sobrenormalización (Overnormalizing)

Esto sucede a menudo cuando desarrolladores con experiencia en bases de datos relacionales aplican los mismos principios de normalización a MongoDB. Aquí tienes algunas señales de que podrías estar sobrenormalizando:

- Tu código realiza operaciones `$lookup` frecuentes (la versión de JOIN en MongoDB).
- Tienes múltiples colecciones que representan entidades a las que habitualmente se accede juntas.
- Las consultas de lectura requieren recopilar datos de múltiples colecciones.
- Necesitas transacciones multidocumento para actualizar campos relacionados almacenados en documentos separados que podrían almacenarse juntos y actualizarse atómicamente sin transacciones.

Si tienes la misma cantidad de colecciones en MongoDB que tendrías en una base de datos relacional, hay una alta probabilidad de que hayas sobrenormalizado tu esquema.

> **Coste de la sobrenormalización:**
> 
> Estaba revisando una aplicación donde los desarrolladores habían creado una colección separada para las preferencias de usuario, otra para los perfiles de usuario, otra para la configuración de usuario... Ya te haces una idea. ¡La carga de la página de cada usuario requería siete consultas diferentes! Consolidamos los campos a los que se accedía con frecuencia en un solo documento de usuario, y los tiempos de carga de la página cayeron de 600 ms a menos de 100 ms.

#### Sobreincrustación (Overembedding)

Este es el problema opuesto: cuando los desarrolladores se entusiasman con el modelo de documentos de MongoDB e intentan colocar demasiado dentro de un solo documento. Aquí hay algunas señales de que podrías estar sobreincrustando:

- El tamaño del documento continúa creciendo sin límites.
- Tienes documentos muy grandes.
- Estás almacenando datos a los que rara vez accedes dentro de documentos a los que accedes con frecuencia.
- Tienes arrays que crecen indefinidamente (como comentarios en publicaciones populares).
- Escribir consultas para devolver solo partes específicas del documento se vuelve complicado.
- Las actualizaciones de campos profundamente incrustados requieren operadores de actualización complejos.
- Crear índices efectivos para campos profundamente anidados se convierte en un desafío.

Si tus documentos se están acercando al límite de tamaño de documento de 16 MB, esa es una fuerte indicación de que debes reconsiderar el diseño de tu esquema.

#### Otros antipatrones comunes

Además de la sobrenormalización y la sobreincrustación, existen varios patrones de diseño de esquemas que a menudo causan problemas, o lo que llamamos antipatrones. Reconocer y evitar estos escollos puede ayudarte a construir aplicaciones más eficientes, mantenibles y escalables:

- **Requerir transacciones para todo:** Diseñar esquemas que siempre necesiten transacciones multidocumento anula los beneficios del modelo de documentos. Con una incrustación adecuada, la mayoría de las operaciones pueden ser atómicas sin transacciones.
- **Estrategia deficiente de indexación:** No saber cómo indexar adecuadamente para tus patrones de consulta conduce a escaneos completos de colecciones y a un rendimiento deficiente.
- **Actualizaciones complejas de datos incrustados:** Si no puedes actualizar fácilmente campos profundamente anidados, tu esquema puede ser demasiado complejo o estar sobreincrustado.
- **Consultas ineficientes:** Si no puedes consultar fácilmente solo las partes relevantes de tus documentos, reconsidera el diseño de tu esquema.
- **Tratar a MongoDB como una base de datos relacional:** Distribuir datos relacionados entre colecciones y unirlos con `$lookup` para cada consulta anula los beneficios del modelo de documentos. El uso excesivo de `$lookup` ralentiza las consultas y se puede evitar con una incrustación o desnormalización estratégica.
- **Crecimiento ilimitado de arrays:** Incrustar arrays que podrían crecer indefinidamente (como los comentarios en una publicación viral) puede generar problemas de tamaño de documento y un rendimiento deficiente.
- **Ignorar los patrones de escritura:** Optimizar solo para lecturas cuando tu aplicación tiene una gran cantidad de escrituras puede provocar contención y cuellos de botella en el rendimiento.
- **Sobreindexación:** Crear índices en cada campo por si acaso añade sobrecarga a las escrituras y no necesariamente mejora el rendimiento de las consultas.
- **Almacenar datos binarios grandes en documentos:** Aunque MongoDB puede almacenar datos binarios, los archivos muy grandes (>16 MB) deben usar GridFS o almacenarse externamente, con referencias en tus documentos.

Ahora que estás familiarizado con los errores comunes en el diseño de esquemas, centrémonos en los patrones que optimizan la eficiencia de las lecturas, escrituras, consultas, almacenamiento y más.

---

### Sección 5: Patrones de diseño de esquemas por beneficios

Ahora que hemos cubierto los fundamentos, exploremos un conjunto de patrones prácticos de diseño de esquemas, cada uno organizado por los beneficios específicos que ofrecen, como mejorar el rendimiento de lectura, la eficiencia de escritura o la flexibilidad de consulta. Estos patrones no son meramente teóricos; se fundamentan en casos de uso del mundo real y desafíos comunes.

A lo largo de esta sección, utilizaremos ejemplos de una aplicación de redes sociales llamada **Socialite** para ilustrar los patrones de diseño de esquemas. Socialite consta de tres almacenes de datos principales:

- **Almacén de contenido (*Content store*):** Contiene publicaciones, archivos multimedia y comentarios.
- **Grafo de usuarios (*User graph*):** Gestiona usuarios y relaciones entre usuarios (seguidores, seguidos).
- **Caché de línea de tiempo (*Timeline cache*):** Optimizada para la visualización rápida de contenido relevante cuando un usuario inicia sesión.

Esta separación permite a Socialite optimizar cada almacén para sus patrones de acceso específicos. A medida que exploremos diferentes patrones de diseño de esquemas, haremos referencia a estos componentes para demostrar algunas aplicaciones prácticas. Pero a continuación, analicemos algunas fortalezas de esquemas específicas de MongoDB.

#### Patrones para la optimización del rendimiento de lectura

En esta sección, veremos patrones de diseño de esquemas que son beneficiosos para optimizar el rendimiento de lectura. Estos incluyen el **patrón de incrustación**, que permite almacenar juntos los datos relacionados de acceso frecuente; el **patrón de referencia extendida**, que equilibra la incrustación y la referenciación para obtener flexibilidad y rendimiento; y el **patrón de subconjunto**, que ayuda a recuperar solo las partes más relevantes de un documento sin cargar datos innecesarios.

##### Patrón de incrustación (Embedding pattern)

En MongoDB, el patrón de incrustación implica incluir datos relacionados dentro del mismo documento en lugar de normalizarlos y referenciarlos desde otra colección. En el siguiente ejemplo, este patrón se utiliza en un documento de muestra de la colección `users` para almacenar información jerárquica y relacionada:

```javascript
{
  _id: ObjectId("5f4e5b6d3c1e2a1b3c4d5e6f"),
  username: "jane_smith",
  name: "Jane Smith",
  email: "jane.smith@example.com",
  profile: {
    bio: "Travel enthusiast and photographer",
    location: "San Francisco, CA",
    birthdate: ISODate("1988-04-12T00:00:00Z"),
    avatar: "https://socialite.com/images/avatars/jane_smith.jpg"
  },
  preferences: {
    theme: "dark",
    emailNotifications: true,
    privacySettings: {
      profileVisibility: "friends",
      activityStatus: "everyone"
    }
  }
}
```

Repasemos este documento para comprender cómo se ha aplicado aquí el patrón de incrustación:

- **Datos de perfil como subdocumento:** El campo `profile` está incrustado como un subdocumento que contiene detalles como `bio`, `location`, `birthdate` y `avatar`. En lugar de almacenar esta información en una colección separada y referenciarla, todos los datos relacionados con el perfil de usuario residen juntos como una unidad cohesiva. Esto mantiene los datos localizados para un acceso y recuperación rápidos.
- **Datos de preferencias como subdocumento:** De manera similar, el campo `preferences` incluye la configuración específica del usuario, como `theme`, `emailNotifications` y `privacySettings` anidados. Al incrustar estas preferencias directamente en el documento principal, se evita la complejidad de colecciones separadas y uniones, lo que facilita consultar y actualizar la configuración del usuario en una sola operación.
- **Configuración de privacidad anidada:** `privacySettings`, que es un subdocumento dentro de `preferences`, demuestra una incrustación más profunda ya que almacena `profileVisibility` y `activityStatus`. Esto muestra la flexibilidad de MongoDB para crear incrustaciones de múltiples niveles manteniendo una estructura lógica.

Al utilizar el patrón de incrustación para los subdocumentos de perfil y preferencias, el diseño logra la desnormalización de datos, reduce la necesidad de uniones costosas y garantiza la localización de datos para un rendimiento optimizado en lecturas y escrituras. Este patrón funciona bien en escenarios donde se accede frecuentemente a datos relacionados juntos, eliminando la necesidad de múltiples consultas.

##### Patrón de referencia extendida (Extended reference pattern)

El patrón de referencia extendida se utiliza en MongoDB cuando necesitamos referenciar otro documento en una colección relacionada y, al mismo tiempo, incluir algunos de sus campos clave por conveniencia y rendimiento al realizar consultas. Este enfoque ayuda a evitar búsquedas innecesarias, especialmente cuando los campos a los que se accede con frecuencia están disponibles de inmediato.

El siguiente ejemplo es un documento de la colección `posts` que contiene una referencia al autor y datos relacionados con este:

```javascript
{
  _id: ObjectId("5f4e5b6d3c1e2a1b3c4d6f4h"),
  content: "Just visited the Golden Gate Bridge! #travels #sanfrancisco",
  postDate: ISODate("2023-04-07T09:15:30Z"),
  media: ["https://socialite.com/images/posts/golden_gate.jpg"],
  likes: 42,
  comments: 7,
  author: {
    _id: ObjectId("5f4e5b6d3c1e2a1b3c4d5e6f"),  // Reference to complete user
    username: "jane_smith",                      // Duplicated for display
    name: "Jane Smith",                          // Duplicated for display
    avatar: "https://socialite.com/images/avatars/jane_smith.jpg" // Duplicated for display
  }
}
```

En este ejemplo, el documento `posts` utiliza el patrón de referencia extendida incluyendo un subdocumento `author`:

- **Referencia incrustada:** El subdocumento `author` contiene un campo `_id`, que es una referencia al documento completo de Autor/Usuario almacenado en la colección `users`. Esto permite vincular la publicación con su autor.
- **Campos clave duplicados para visualización:** En lugar de almacenar únicamente el valor `_id` del usuario, se incluyen detalles adicionales relacionados con el autor como `username`, `name` y `avatar` directamente dentro del documento de `posts`. Estos campos se copian del documento referenciado de `users` para mejorar el rendimiento y permitir mostrar los detalles del autor sin necesidad de realizar consultas adicionales o una operación de búsqueda (*lookup*).
- **Operaciones de lectura optimizadas:** Al incrustar `username`, `name` y `avatar`, el documento `posts` garantiza que las consultas comunes, como mostrar el contenido de las publicaciones junto con la información básica del autor, se puedan gestionar sin problemas y sin llamadas adicionales a la base de datos. Esto reduce la latencia y mejora la eficiencia en aplicaciones que muestran publicaciones y sus autores con frecuencia.

El uso del patrón de referencia extendida en este caso logra un equilibrio entre normalización y desnormalización. Mientras que `_id` proporciona un enlace definitivo al documento original de Autor/Usuario para actualizaciones o recuperación de datos más profunda, los campos duplicados, como `username` y `avatar`, garantizan una visualización rápida de las publicaciones con la información esencial del autor. Este patrón es particularmente útil en aplicaciones con alta carga de lectura como las plataformas de redes sociales.

##### Patrón de subconjunto (Subset pattern)

El patrón de subconjunto se utiliza en MongoDB para almacenar datos a los que se accede frecuentemente de forma separada de aquellos a los que se accede con poca frecuencia, optimizando las lecturas para consultas comunes y manteniendo información más detallada o menos necesaria disponible en un documento relacionado.

El siguiente es un ejemplo de datos de una sola publicación multimedia que se almacena en dos documentos separados:

```javascript
// Document 1: Frequently accessed media post data
{
  _id: ObjectId("5f4e5b6d3c1e2a1b3c4d6f5i"),
  postType: "video",
  title: "My Trip to Yosemite",
  authorId: ObjectId("5f4e5b6d3c1e2a1b3c4d5e6f"),
  thumbnailUrl: "https://socialite.com/thumbnails/yosemite-trip.jpg",
  duration: "3:42",
  viewCount: 1287,
  likeCount: 328,
  commentCount: 57
}
// Document 2: Infrequently accessed media post data
{
  _id: ObjectId("5f4e5b6d3c1e2a1b3c4d6f6j"),
  postId: ObjectId("5f4e5b6d3c1e2a1b3c4d6f5i"),
  highResVideo: "https://socialite.com/videos/yosemite-trip-hd.mp4",
  rawMetadata: {
    codec: "H.264",
    resolution: "1920x1080",
    fps: 60,
    bitrate: "12Mbps"
  },
  processingHistory: [
    { timestamp: ISODate("2023-04-05T14:20:00Z"), action: "uploaded" },
    { timestamp: ISODate("2023-04-05T14:25:12Z"), action: "processed" },
    { timestamp: ISODate("2023-04-05T14:30:45Z"), action: "published" }
  ]
}
```

Repasemos este ejemplo para comprender cómo se ha aplicado aquí el patrón de subconjunto. El patrón de subconjunto está diseñado para dividir un conjunto de datos en dos documentos separados (uno que almacena datos de acceso frecuente y otro con datos de acceso poco frecuente) para optimizar el rendimiento de las consultas comunes sin perder el acceso a información detallada cuando sea necesario.

El primer documento (**Documento 1**) contiene los campos altamente consultados sobre la publicación multimedia, incluidos los siguientes:

- `postType`: El tipo de medio (por ejemplo, "video").
- `title`: El título de la publicación multimedia.
- Métricas de interacción, como `viewCount`, `likeCount` y `commentCount`.
- `authorId`: Una referencia al perfil del autor.
- Información multimedia ligera, como `thumbnailUrl` y `duration`.

Este documento está diseñado para casos de uso como renderizar un feed de publicaciones, mostrar contenido en tendencia o cargar resúmenes de publicaciones multimedia. Al mantener este documento pequeño y enfocado en campos de acceso frecuente, las consultas sobre él son rápidas y ligeras.

El segundo documento (**Documento 2**) almacena datos detallados que rara vez se necesitan en las consultas diarias, tales como:

- La URL completa del vídeo, almacenada en `highResVideo` para la transmisión (*streaming*) o descarga del archivo de vídeo original.
- `rawMetadata`, que contiene detalles técnicos sobre el archivo multimedia, como su códec, resolución, FPS y tasa de bits (*bitrate*), los cuales son relevantes para el procesamiento en el backend pero no para las consultas de los usuarios.
- Un array `processingHistory` que registra el flujo de trabajo del archivo multimedia, incluidas las marcas de tiempo para acciones como carga (*uploaded*), procesamiento (*processed*) y publicación (*published*).
- Una referencia al primer documento con `postId`, que establece una relación entre ambos. Esto permite a las aplicaciones recuperar el documento detallado solo cuando sea necesario, como cuando se prepara el vídeo para su transmisión o se accede a datos históricos de procesamiento.

Este documento es más grande y detallado. Se almacena por separado para garantizar que las consultas habituales (por ejemplo, listar publicaciones en un feed) no se vean sobrecargadas con la carga de información técnica o histórica innecesaria.

El uso del patrón de subconjunto te permite dividir los datos en dos documentos separados: uno con campos de acceso frecuente y el segundo documento, almacenado por separado, contiene información grande y de acceso poco frecuente. Este enfoque equilibra la eficiencia para consultas frecuentes con la capacidad de recuperar datos detallados cuando sea necesario, convirtiéndolo en una solución ideal en escenarios donde diferentes partes del conjunto de datos tienen patrones de acceso significativamente distintos.

#### Patrones para la optimización del rendimiento de escritura

En esta sección, veremos patrones de diseño de esquemas que son beneficiosos para optimizar el rendimiento de escritura. Estos incluyen el **patrón de versionado de documentos**, que te permite gestionar los cambios en documentos actualizados con frecuencia de manera eficiente almacenando versiones anteriores dentro del mismo documento o en una colección separada; el **patrón de agrupamiento por cubos (*bucketing*)**, que agrupa múltiples registros relacionados en un solo documento para reducir la cantidad de escrituras y mejorar la eficiencia en cargas de trabajo con muchas escrituras; y el **patrón de prefijado de claves**, que diseña el valor del campo `_id` para evitar la creación de índices secundarios.

##### Patrón de versionado de documentos (Document versioning pattern)

En lugar de actualizar documentos existentes y almacenar qué cambió, crea nuevas versiones y mantén un puntero a la versión actual. Esto es particularmente útil cuando existe el requisito de mantener siempre el historial completo de cambios de una entidad.

El siguiente es un ejemplo de configuración de despliegue de funcionalidades en la aplicación Socialite que muestra dos documentos con dos versiones diferentes:

```javascript
// Current version (in main collection)
{
  _id: "feature_story_sharing",
  name: "Story Sharing Feature",
  isEnabled: true,
  userPercentage: 75,
  configuration: {
    maxDurationSeconds: 30,
    allowedFilters: ["sepia", "noir", "vintage"],
    maxFileSize: 15728640
  },
  version: 3,
  lastUpdated: ISODate("2023-04-12T16:30:00Z")
}
// History collection (previous versions)
{
  _id: ObjectId("5f4e5b6d3c1e2a1b3c4d7f2o"),
  featureId: "feature_story_sharing",
  name: "Story Sharing Feature",
  isEnabled: true,
  userPercentage: 50,  // Was 50%, now 75%
  configuration: {
    maxDurationSeconds: 30,
    allowedFilters: ["sepia", "noir"],  // "vintage" filter added later
    maxFileSize: 15728640
  },
  version: 2,
  updatedAt: ISODate("2023-04-10T09:15:00Z")
}
```

Repasemos este ejemplo para comprender cómo se ha aplicado aquí el patrón de versionado de documentos. El patrón de versionado de documentos se utiliza para rastrear los cambios en un documento a lo largo del tiempo almacenando la versión actual en una colección principal y las versiones anteriores del documento en una colección de historial separada:

- **Documento de la versión actual (la colección principal):** El primer documento representa la configuración activa de la funcionalidad, almacenando lo siguiente:
  - El estado actual de la funcionalidad (`isEnabled: true`, `userPercentage: 75`).
  - La última configuración establecida (`allowedFilters` ahora incluye "vintage").
  - El número de versión actual (`version: 3`) y la marca de tiempo (`lastUpdated`), indicando cuándo se modificó por última vez.
  
  Este documento se almacena en la colección principal, que se enfoca en la versión actual, atendiendo a las aplicaciones que necesitan acceder o modificar la configuración más reciente. Esto optimiza para lecturas y actualizaciones rápidas ya que representa los datos más actualizados.

- **Documento de versiones anteriores (la colección de historial):** El segundo documento proporciona una instantánea de una versión anterior de la configuración de la funcionalidad, incluyendo lo siguiente:
  - Configuraciones históricas, como `userPercentage: 50` y `allowedFilters`, antes de que se añadiera el filtro "vintage".
  - El campo `version: 2` muestra claramente que se trata de una versión anterior de la funcionalidad.
  - La marca de tiempo `updatedAt` documenta cuándo fue reemplazada esta versión por una más nueva.
  
  Este documento se almacena en una colección de historial separada dedicada a mantener las versiones de los documentos. Almacenar las versiones más antiguas por separado garantiza que la colección principal se mantenga ligera mientras se permite el acceso a datos históricos para casos de uso como auditorías, depuración o análisis comparativos.

El patrón de versionado de documentos evita la necesidad de una segunda escritura para registrar "qué cambió" al separar la versión actual de la configuración de una funcionalidad de sus versiones históricas. Este patrón es ideal para aplicaciones que requieren mantener un registro de auditoría, rastrear cambios a lo largo del tiempo o admitir reversiones (*rollbacks*), como sistemas de gestión de configuración, plataformas de publicación de contenido o cualquier sistema que necesite datos históricos sin comprometer el rendimiento de los flujos de trabajo activos.

##### Patrón de agrupamiento por cubos (Bucketing pattern)

Para datos de series temporales o de gran volumen, puedes usar el patrón de agrupamiento por cubos (*bucketing*) para agrupar puntos de datos relacionados en "cubos" (*buckets*) y reducir el número de documentos, cuando por alguna razón no sea posible utilizar una colección especial de series temporales.

El siguiente es un ejemplo de una caché de línea de tiempo en la aplicación Socialite que rastrea la actividad diaria de un usuario:

```javascript
// With bucketing (optimized for fast timeline displays)
{
  _id: ObjectId("5f4e5b6d3c1e2a1b3c4d5f2f"),
  userId: ObjectId("5f4e5b6d3c1e2a1b3c4d5e6f"),
  date: ISODate("2023-04-10T00:00:00Z"),
  activities: [
        {
     type: "post",
     postId: ObjectId("5f4e5b6d3c1e2a1b3c4d6f4h"),
     timestamp: ISODate("2023-04-10T10:00:00Z"),
     content: "Just posted a new photo!",
     mediaUrl: "https://socialite.com/images/photo123.jpg",
     likes: 42
   },
   {
     type: "follow",
     timestamp: ISODate("2023-04-10T10:15:12Z"),
     targetUser: {
       id: ObjectId("5f4e5b6d3c1e2a1b3c4d6f7j"),
       username: "travel_adventures"
     }
   },
   {
     type: "like",
     timestamp: ISODate("2023-04-10T10:25:30Z"),
     postId: ObjectId("5f4e5b6d3c1e2a1b3c4d6f8k"),
     postAuthor: "mountain_explorer",
     postSnippet: "Summit day at Mt. Rainier..."
   }
    // ... more activities within this day
  ],
  activityCount: 27
}
```

Repasemos este ejemplo para comprender cómo se ha aplicado aquí el patrón de agrupamiento por cubos:

- **Agrupación de actividades:** En lugar de almacenar cada actividad del usuario (como publicaciones, "me gusta" y seguimientos) como documentos individuales, todas las actividades del usuario en una fecha específica (`date: ISODate("2023-04-10T00:00:00Z")`) se agrupan en un solo documento bajo el array `activities`. Cada entrada en el array representa una actividad, lo que facilita el seguimiento de las acciones relacionadas dentro de ese período.
- **Metadatos para agregación:** El documento incluye un campo `activityCount`, que proporciona un resumen agregado de la cantidad de actividades almacenadas dentro del cubo para una referencia rápida.

En este ejemplo, el patrón de bucketing se aplica agrupando las actividades diarias de un usuario en un solo documento, en lugar de crear documentos individuales para cada actividad. Este patrón reduce drásticamente las operaciones de escritura y hace que mostrar la línea de tiempo de un usuario sea extremadamente rápido, ya que una sola consulta puede recuperar el valor de un día completo de actividad. El patrón de agrupamiento por cubos es ideal para casos de uso que involucran datos basados en el tiempo o agrupados lógicamente, como registros de actividad, seguimiento de eventos, lecturas de sensores IoT o datos de series temporales, donde existe una agrupación natural de registros y la consulta de registros agrupados es común.

##### Patrón de prefijado de claves (Key prefixing pattern)

El patrón de prefijado de claves implica agregar prefijos o identificadores significativos a un campo (generalmente el campo `_id`) para agrupar datos relacionados, permitir consultas eficientes y reducir la necesidad de índices secundarios. El patrón de prefijado de claves es mejor para cargas de trabajo con muchos documentos pequeños y relacionados que deben recuperarse juntos de manera eficiente sin usar índices adicionales.

El siguiente ejemplo de la aplicación Socialite incluye documentos que contienen datos sobre notificaciones de usuario:

```javascript
{
  _id: "user_5f4e5b6d3c1e2a1b3c4d5e6f",  // Main user document
  username: "jane_smith",
  email: "jane.smith@example.com"
  // ... other user fields
}
{
  _id: "user_5f4e5b6d3c1e2a1b3c4d5e6f_notif_001",  // Notification with prefix
  type: "like",
  message: "Alex liked your post",
  timestamp: ISODate("2023-04-10T10:30:00Z"),
  read: false
}
{
  _id: "user_5f4e5b6d3c1e2a1b3c4d5e6f_notif_002",  // Another notification
  type: "comment",
  message: "Sarah commented on your post",
  timestamp: ISODate("2023-04-10T11:15:00Z"),
  read: false
}
```

Repasemos este ejemplo para comprender cómo se ha aplicado el patrón de prefijado de claves. Aquí, el patrón se utiliza para estructurar el campo `_id` con el fin de asociar notificaciones con un usuario específico prefijando `_id` con el identificador de usuario:

- **Prefijo del documento principal:** El documento de usuario principal tiene un valor de `_id` (`user_5f4e5b6d3c1e2a1b3c4d5e6f`) donde el prefijo `user_` lo identifica claramente como un registro de usuario. Este valor estructurado de `_id` ayuda a organizar los documentos lógicamente y simplifica las consultas dirigidas a tipos específicos de registros.
- **Notificaciones relacionadas:** Las notificaciones relacionadas con el usuario utilizan el mismo prefijo (`user_5f4e5b6d3c1e2a1b3c4d5e6f`) seguido de un sufijo adicional (`_notif_001`, `_notif_002`). Esto garantiza que todas las notificaciones estén directamente asociadas con el usuario y se puedan consultar eficientemente mediante `_id`.

Con el índice predeterminado en el campo `_id`, puedes recuperar eficientemente todas las notificaciones de un usuario mediante una consulta de rango. Además, si la parte del prefijo después de `user_` es un Object ID, las notificaciones también se ordenan naturalmente por tiempo.

#### Patrones para la optimización de consultas y analítica

En esta sección, veremos patrones de diseño de esquemas que son beneficiosos para la optimización de consultas y análisis. Estos incluyen el **patrón computado**, que precalcula y almacena datos derivados o agregados para reducir el coste de los cálculos sobre la marcha durante la ejecución de consultas; el **patrón de versionado de esquemas**, que rastrea los cambios en las estructuras de los documentos a lo largo del tiempo para garantizar la compatibilidad entre versiones y facilitar el análisis en conjuntos de datos en evolución; y el **patrón polimórfico**, que permite almacenar diferentes tipos de datos relacionados en una colección unificada aprovechando esquemas flexibles, lo que permite realizar consultas y análisis eficientes sin necesidad de múltiples colecciones.

##### Patrón computado (Computed pattern)

Con el patrón computado, precalculas y almacenas los resultados de agregación para evitar cálculos costosos durante las operaciones de lectura. Esto incluye incrementar contadores cuando ocurren operaciones, de modo que los totales siempre reflejen las métricas actuales.

El siguiente es un documento de muestra de la base de datos de Socialite que contiene análisis de publicaciones:

```javascript
{
  _id: ObjectId("5f4e5b6d3c1e2a1b3c4d6f7k"),
  content: "Check out my new photography portfolio!",
  postDate: ISODate("2023-04-10T14:30:00Z"),
  
  // Pre-computed metrics
  engagementMetrics: {
    totalViews: 1432,
    uniqueViewers: 1053,
    likeCount: 287,
    commentCount: 43,
    shareCount: 18,
    avgTimeViewed: 12.5,  // in seconds
    conversionRate: 0.086  // % of viewers who took action
  },
  
  // Demographics of engagers (pre-computed)
  audienceBreakdown: {
    genderDistribution: {
      male: 0.48,
      female: 0.51,
      other: 0.01
    },
    ageGroups: {
      "18-24": 0.32,
      "25-34": 0.45,
      "35-44": 0.15,
      "45+": 0.08
    }
  }
}
```

Repasemos este ejemplo para comprender cómo se ha aplicado el patrón computado. Aquí, el patrón se utiliza para almacenar métricas de interacción precalculadas y desgloses demográficos de la audiencia junto con el contenido principal de la publicación:

- **Métricas de interacción:** El documento incluye un campo `engagementMetrics` precalculado que contiene datos agregados como `totalViews`, `uniqueViewers`, `likeCount`, `commentCount`, `shareCount`, `avgTimeViewed` y `conversionRate`. En lugar de calcular estas métricas dinámicamente para cada consulta, se almacenan directamente en el documento para su recuperación instantánea.
- **Demografía de la audiencia:** El campo `audienceBreakdown` proporciona datos precalculados sobre la distribución de género de los espectadores y los porcentajes por grupos de edad. Esto elimina la necesidad de realizar cálculos analíticos o ejecutar costosas canalizaciones de agregación (*aggregation pipelines*) en el momento de la consulta.

Al precalcular estos datos e incrustarlos en el documento, las consultas relacionadas con las estadísticas de interacción y la demografía de la audiencia se pueden ejecutar rápidamente, sin requerir acceso a registros de eventos sin procesar u otros conjuntos de datos relacionados.

Este patrón elimina la necesidad de consultas de agregación complejas durante las operaciones de lectura. Ten en cuenta que esto aumenta el coste de lo que normalmente sería solo una lectura o una escritura al agregar una escritura adicional; para evitar este coste, puedes poner en cola la escritura adicional para que se realice como una escritura asíncrona en lugar de hacerla obligatoria durante la operación original.

##### Patrón de versionado de esquemas (Schema versioning pattern)

Al aplicar el patrón de versionado de esquemas, incluyes un campo de versión para rastrear los cambios de esquema a lo largo del tiempo, lo que permite transiciones fluidas durante la evolución del esquema.

El siguiente ejemplo incluye dos documentos de usuario de muestra de la base de datos de Socialite:

```javascript
// New document with schema version 3
{
  _id: ObjectId("5f4e5b6d3c1e2a1b3c4d5e6f"),
  schemaVersion: 3,
  username: "jane_smith",
  name: {  // In schema v3, we split name into first/last
    first: "Jane",
    last: "Smith"
  },
  email: "jane.smith@example.com",
  // ... other fields
}
// Older document with schema version 2
{
  _id: ObjectId("5f4e5b6d3c1e2a1b3c4d5e7a"),
  schemaVersion: 2,
  username: "john_doe",
  fullName: "John Doe",  // In schema v2, we used a single name field
  email: "john.doe@example.com",
  // ... other fields
}
```

Repasemos este ejemplo para comprender cómo se ha aplicado aquí el patrón de versionado de esquemas:

- **Identificación de versión:** El campo `schemaVersion` indica explícitamente a qué versión se ajusta cada documento, lo que permite que la lógica a nivel de aplicación maneje variaciones en el esquema durante consultas, actualizaciones o lecturas.
- **Evolución del esquema:** En el ejemplo, los dos documentos están asociados con diferentes versiones de esquema. Para la versión 3, el nombre se almacena en dos campos (`first` y `last`), mientras que en la versión 2, el nombre se almacena como un único campo `fullName`.

Este patrón permite que tu aplicación maneje documentos con diferentes versiones de esquema sin problemas. Puede que no sea necesario utilizar un campo `schemaVersion` a menos que sea requerido para la validación del esquema o que partes de la aplicación no puedan arreglárselas usando simplemente la ausencia de un campo como indicación de la versión del esquema.

##### Patrón polimórfico (Polymorphic pattern)

El patrón polimórfico almacena entidades similares pero no idénticas en la misma colección para consultas flexibles.

El siguiente ejemplo incluye documentos de la base de datos de Socialite que contienen datos de feeds de actividad, incluyendo publicaciones, seguimientos y uniones a grupos:

```javascript
// Post activity
{
  _id: ObjectId("5f4e5b6d3c1e2a1b3c4d5e6f"),
  activityType: "post",
  userId: ObjectId("5f4e5b6d3c1e2a1b3c4d5e7a"),
  timestamp: ISODate("2023-04-10T15:30:00Z"),
  content: "Just posted a new photo!",
  mediaUrl: "https://socialite.com/images/photo123.jpg"
}
// Follow activity
{
  _id: ObjectId("5f4e5b6d3c1e2a1b3c4d5e7b"),
  activityType: "follow",
  userId: ObjectId("5f4e5b6d3c1e2a1b3c4d5e7a"),
  timestamp: ISODate("2023-04-10T16:45:00Z"),
  targetUserId: ObjectId("5f4e5b6d3c1e2a1b3c4d5e8c"),
  targetUsername: "alex_wong"
}
// Group join activity
{
  _id: ObjectId("5f4e5b6d3c1e2a1b3c4d5e8d"),
  activityType: "group_join",
  userId: ObjectId("5f4e5b6d3c1e2a1b3c4d5e7a"),
  timestamp: ISODate("2023-04-10T17:15:00Z"),
  groupId: ObjectId("5f4e5b6d3c1e2a1b3c4d5e9e"),
  groupName: "Photography Enthusiasts"
}
```

Repasemos este ejemplo para comprender cómo se ha aplicado aquí el patrón polimórfico:

- **Colección compartida:** Todas las actividades se almacenan en la misma colección. Cada documento representa un tipo de actividad distinto pero comparte campos comunes como `_id`, `activityType`, `userId`, `timestamp` y campos adicionales específicos de la actividad.
- **Campos específicos del tipo:** El campo `activityType` especifica el tipo de actividad (`post`, `follow` o `group_join`). Según este valor, se incluyen campos específicos de cada tipo en cada documento. Por ejemplo, una actividad de publicación incluye `content` y `mediaUrl`.

Ahora, en lugar de mantener colecciones separadas para cada tipo de actividad, las consultas pueden dirigirse a la colección única utilizando `activityType` como filtro.

Este patrón permite realizar consultas eficientes a través de diferentes tipos de actividades manteniendo campos específicos de cada tipo.

#### Patrón de archivado para la optimización del almacenamiento

En esta sección, veremos el patrón de archivado, el cual es beneficioso para la optimización del almacenamiento. Este patrón ayuda a reducir los costes de almacenamiento activo al mover datos históricos o a los que se accede con poca frecuencia a una colección o base de datos separada y optimizada para el almacenamiento a largo plazo.

Para aplicar el patrón de archivado, trasladas los datos antiguos o de acceso poco frecuente a colecciones separadas para mejorar el rendimiento de la colección principal.

El siguiente ejemplo incluye documentos de mensajes de dos colecciones: una para mensajes activos que son recientes y de acceso frecuente, y otra para el almacenamiento a largo plazo de documentos de mensajes antiguos:

```javascript
// Active messages collection
{
  _id: ObjectId("5f4e5b6d3c1e2a1b3c4d7f5q"),
  conversationId: ObjectId("5f4e5b6d3c1e2a1b3c4d7f6r"),
  sender: ObjectId("5f4e5b6d3c1e2a1b3c4d5e7a"),
  recipient: ObjectId("5f4e5b6d3c1e2a1b3c4d5e6f"),
  content: "Are we still meeting tomorrow?",
  timestamp: ISODate("2023-04-10T14:30:00Z"),
  read: true
}
// Archived messages collection (older than 90 days)
{
  _id: ObjectId("5f4e5b6d3c1e2a1b3c4d7f7s"),
  conversationId: ObjectId("5f4e5b6d3c1e2a1b3c4d7f6r"),
  sender: ObjectId("5f4e5b6d3c1e2a1b3c4d5e7a"),
  recipient: ObjectId("5f4e5b6d3c1e2a1b3c4d5e6f"),
  content: "Hey, how's it going?",
  timestamp: ISODate("2023-01-05T10:15:00Z"),
  read: true,
  archivedAt: ISODate("2023-04-05T00:00:00Z")
}
```

Repasemos este ejemplo para comprender cómo se ha aplicado aquí el patrón de archivado:

- **Colección de mensajes activos:** El primer documento es parte de la colección activa, que almacena datos recientes a los que se accede o actualiza con frecuencia, como los mensajes intercambiados entre usuarios. Este documento representa un mensaje enviado el 2023-04-10 y permanece en la colección activa porque se considera parte de las interacciones en curso.
- **Colección de mensajes archivados:** El segundo documento forma parte de una colección de mensajes archivados, que almacena mensajes antiguos que ya no forman parte de las interacciones activas. Este documento representa un mensaje enviado el 2023-01-05, que fue archivado el 2023-04-05 tras superar un umbral de 90 días. El campo `archivedAt` registra la marca de tiempo en que este mensaje se trasladó al archivo.

Al separar los datos en colecciones activas y archivadas, este patrón mantiene tus colecciones activas ligeras mientras preserva los datos históricos. Puedes archivar datos en otra colección en el mismo clúster, en otro clúster o en el archivo en línea (*online archive*) de Atlas.

---

### Sección 6: Aplicación en el mundo real: La aplicación Socialite

En las aplicaciones del mundo real, lograr un rendimiento óptimo a menudo requiere más que simplemente adoptar un único patrón de diseño de esquemas; implica combinar múltiples patrones. La flexibilidad de MongoDB permite a los desarrolladores hacer exactamente eso. Esta sección explora cómo la combinación de patrones de diseño de esquemas puede mejorar el rendimiento, ilustrado a través de ejemplos prácticos de escenarios de la aplicación Socialite.

#### Escenario 1: Perfil de usuario y feed de actividad

En el siguiente escenario, la aplicación Socialite necesita mostrar de manera eficiente el perfil de un usuario junto con su feed de actividad reciente. El enfoque tradicional sería almacenar los datos de usuario, publicaciones, comentarios, "me gusta" y seguimientos en colecciones separadas, y luego realizar uniones complejas a través de estas colecciones cada vez que se visualiza una página de perfil. Este método puede ser lento y consumir muchos recursos, especialmente a medida que crece el volumen de datos. Sin embargo, con MongoDB podemos optimizar este proceso utilizando una combinación de patrones de diseño de esquemas: el **patrón computado** y el **patrón de subconjunto**.

El siguiente ejemplo demuestra este enfoque. Muestra un único documento de la colección `users`:

```javascript
// User document
{
  _id: ObjectId("5f3d7eb8c242d20df83d3a8c"),
  username: "jane_smith",
  name: "Jane Smith",
  bio: "Photographer and travel enthusiast",
  profileImage: "https://socialite.com/images/profiles/jane_smith.jpg",
  followerCount: 1245,  // Computed pattern
  followingCount: 362,  // Computed pattern
  
  // Subset pattern - most recent activities
  recentActivities: [
    {
      type: "post",
      timestamp: ISODate("2023-04-07T10:22:15Z"),
      content: "Just posted photos from my Japan trip!",
      imageUrl: "https://socialite.com/images/posts/japan123.jpg",
      likeCount: 48
    },
    {
      type: "like",
      timestamp: ISODate("2023-04-07T09:15:30Z"),
      targetPost: {
        id: ObjectId("5f3d7eb8c242d20df83d3a94"),
        author: "travel_adventures",
        snippet: "My day at Mount Fuji..."
      }
    }
    // 3-5 more recent activities
  ]
}
```

Repasemos este ejemplo para comprender cómo se han aplicado aquí los patrones computado y de subconjunto:

- **Patrón computado:**
  - Campos como `followerCount` y `followingCount` se calculan con anticipación y se almacenan directamente en el documento de usuario.
  - Reduce la necesidad de agregaciones o consultas sobre la marcha para contar seguidores/seguidos durante las visualizaciones de perfiles.
- **Patrón de subconjunto:**
  - Incrusta un array de `recentActivities` directamente en el documento de usuario.
  - Incluye solo las publicaciones, "me gusta" o acciones más recientes, optimizado para un acceso rápido durante la carga de páginas de perfil.
  - El historial de actividad más completo se traslada a una colección separada para consultas menos frecuentes.

Este diseño optimiza la carga de las páginas de perfil al incluir actividades recientes directamente en el documento de usuario. El historial de actividad completo se almacena en una colección separada que solo se consulta cuando un usuario desea ver más actividades.

#### Escenario 2: Sistema de chat

En el siguiente escenario, la aplicación Socialite necesita implementar un sistema de mensajería que maneje eficientemente tanto el chat en tiempo real como el acceso al historial de mensajes de un usuario. Podríamos tener la tentación de almacenar todos los mensajes en una sola colección y consultarla repetidamente tanto para actualizaciones en tiempo real como para datos históricos, pero esto puede provocar cuellos de botella en el rendimiento a medida que el volumen de mensajes crece con el tiempo. Sin embargo, con MongoDB podemos optimizar esto combinando los patrones de **subconjunto**, **agrupamiento por cubos (*bucketing*)** y **archivado**.

El siguiente ejemplo demuestra este enfoque e incluye dos documentos: el primero de una colección de mensajes activos y el segundo de una colección de mensajes archivados:

```javascript
// Active messages collection - current conversation state (for fast access)
{
  _id: ObjectId("5f4e5b6d3c1e2a1b3c4d7f6r"),
  participants: [
    ObjectId("5f3d7eb8c242d20df83d3a8c"),  // jane_smith
    ObjectId("5f4e5b6d3c1e2a1b3c4d5e7a")   // john_doe
  ],
  lastMessage: {
    sender: ObjectId("5f4e5b6d3c1e2a1b3c4d5e7a"),
    content: "See you tomorrow!",
    timestamp: ISODate("2023-04-12T18:45:22Z")
  },
  unreadCount: {
    "5f3d7eb8c242d20df83d3a8c": 0,
    "5f4e5b6d3c1e2a1b3c4d5e7a": 1
  },
  
  // Recent messages (subset pattern)
  recentMessages: [
    {
      sender: ObjectId("5f4e5b6d3c1e2a1b3c4d5e7a"),
      content: "See you tomorrow!",
      timestamp: ISODate("2023-04-12T18:45:22Z"),
      read: false
    },
    {
      sender: ObjectId("5f3d7eb8c242d20df83d3a8c"),
      content: "Yes, 3 PM works for me.",
      timestamp: ISODate("2023-04-12T18:44:15Z"),
      read: true
    }
    // 10-15 most recent messages
  ]
}
// Archived messages collection - for older messages, using bucketing pattern
{
  _id: ObjectId("5f4e5b6d3c1e2a1b3c4d8f1t"),
  conversationId: ObjectId("5f4e5b6d3c1e2a1b3c4d7f6r"),
  date: ISODate("2023-04-11T00:00:00Z"),  // One bucket per day
  messages: [
    {
      sender: ObjectId("5f3d7eb8c242d20df83d3a8c"),
      content: "How about meeting tomorrow?",
      timestamp: ISODate("2023-04-11T15:30:12Z"),
      read: true
    }
    // More messages from this day
  ]
}
```

Repasemos este ejemplo para comprender cómo se han aplicado aquí los patrones de subconjunto, archivado y agrupamiento por cubos:

- **Patrón de subconjunto:**
  - El campo `recentMessages` en el primer documento de la colección de mensajes activos almacena los 10–15 mensajes más recientes directamente dentro del documento.
  - Permite un acceso rápido a los mensajes más recientes sin necesidad de realizar una consulta separada a un almacén de datos más grande.
- **Patrón de archivado:**
  - El segundo documento utiliza el patrón de archivado para almacenar mensajes más antiguos. El campo `conversationId` vincula el cubo a una conversación específica, garantizando una agrupación lógica por `conversationId`. El campo `date` representa el día cubierto por el cubo, permitiendo una organización cronológica de los mensajes.
  - Este patrón garantiza un almacenamiento y una recuperación eficientes de los mensajes más antiguos y a los que se accede con menos frecuencia, y reduce la sobrecarga al consultar o analizar conversaciones históricas, ya que las consultas pueden dirigirse a cubos específicos según la fecha y el `conversationId`.
- **Patrón de agrupamiento por cubos (Bucketing):**
  - Los mensajes más antiguos se agrupan en cubos diarios en el array `messages` en una colección separada, con un documento por conversación por día.
  - Organiza los mensajes históricos de manera eficiente para reducir la sobrecarga de consultar conjuntos de datos masivos y mejora la escalabilidad para conversaciones de larga duración.

Este enfoque permite un acceso rápido a los mensajes recientes mientras mantiene la escalabilidad organizando y consultando archivos de mensajes históricos de manera eficiente.

---

### Sección 7: Resumen

Al alinear tu esquema con los patrones reales de uso de datos (cómo lees, escribes o actualizas documentos), puedes minimizar la I/O y la contención de recursos. La estructura flexible de MongoDB puede ayudar, pero solo si se usa de manera reflexiva, con la combinación correcta de incrustación, referenciación e indexación.

Hay muchas conclusiones importantes aquí. Es fundamental comprender tu carga de trabajo y considerar tanto los patrones de lectura como de escritura antes de diseñar tu esquema. Asegúrate de pensar en documentos, no en tablas. Adopta la flexibilidad del modelo de documentos en lugar de forzar patrones relacionales. Recuerda diseñar para operaciones comunes y optimizar las operaciones con los requisitos de rendimiento más estrictos. Realiza pruebas con volúmenes de datos realistas: lo que funciona con 100 documentos podría fallar con 10 millones. Finalmente, sé siempre intencional: un diseño de esquema deliberado siempre superará al almacenamiento arbitrario de datos.

El diseño de esquemas en MongoDB es tanto un arte como una ciencia. Al comprender la carga de trabajo de tu aplicación y equilibrar la eficiencia de lectura y escritura, puedes crear esquemas que sean de alto rendimiento y fáciles de mantener.

MongoDB cierra la brecha entre los almacenes clave-valor rápidos y horizontalmente escalables y las bases de datos relacionales ricas en funcionalidades. Para aprovechar al máximo su potencia, diseña tu esquema para sacar provecho de los puntos fuertes del modelo de documentos: incrustar datos relacionados, evitar búsquedas innecesarias y optimizar para tus patrones de acceso específicos. En el próximo capítulo, nos basaremos en estos principios de diseño de esquemas para explorar estrategias de indexación que mejorarán aún más el rendimiento de tu aplicación.
