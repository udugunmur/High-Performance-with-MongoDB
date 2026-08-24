# Parte 1: Fundamentos y Arquitectura de MongoDB

## Capítulo 1: Sistemas y Arquitectura de MongoDB

Cada despliegue de base de datos opera dentro de un sistema más grande que incluye redes, aplicaciones, hardware y usuarios. Para escalar u optimizar MongoDB de manera efectiva, debemos abordarlo con la mentalidad de un diseñador de sistemas, en lugar de pensar únicamente como ingenieros de bases de datos. Este capítulo presenta ese cambio de pensamiento. Te ayudará a ver cómo pequeños cambios en un área pueden provocar efectos significativos y, a veces, inesperados en todo el sistema. Resolver problemas de rendimiento no se trata solo de ajustar configuraciones técnicas; también requiere una comprensión profunda de cómo se comportan los sistemas.

Comenzaremos examinando los sistemas de manera más amplia, partiendo de ejemplos de la naturaleza y del mundo real. Se te presentarán conceptos clave como retrasos, bucles de retroalimentación y cuellos de botella. Estas ideas te ayudarán a explicar por qué los sistemas a veces se comportan de formas contradictorias o sorprendentes cuando intentamos modificarlos. A medida que avance el capítulo, iremos reduciendo gradualmente nuestro enfoque. Pasaremos de los sistemas generales a los sistemas de software, luego a los servicios de datos y, finalmente, a MongoDB. A lo largo del camino, proporcionaremos una visión general de alto nivel sobre los cuellos de botella comunes y examinaremos dos ejemplos específicos con mayor detalle. También presentaremos un proceso paso a paso que puedes utilizar para diagnosticar y resolver problemas de rendimiento y escalabilidad.

Cada sistema contiene un factor limitante o cuello de botella. Cuando un sistema tiene múltiples entradas y componentes, el verdadero factor limitante no siempre resulta obvio. Mejorar otras partes del sistema no incrementará el rendimiento general a menos que se aborde el propio cuello de botella. En mi experiencia, muchas personas dedican tiempo a optimizar la parte equivocada del sistema porque asumen incorrectamente dónde reside el cuello de botella. Un enfoque estructurado, basado en mediciones y experimentación, facilita la identificación y resolución del problema real.

Este capítulo cubrirá los siguientes temas:

- Examinar las características fundamentales de los sistemas.
- Explorar un sistema de software típico e identificar posibles cuellos de botella en el rendimiento.
- Introducir la arquitectura de MongoDB y sus fundamentos.
- Comprender la conexión entre los componentes centrales de MongoDB y su papel en el rendimiento de las aplicaciones.
- Debatir estrategias para gestionar la complejidad en plataformas de datos modernas.
- Revisar herramientas de monitorización del rendimiento y técnicas de observabilidad.
- Encontrar cuellos de botella y el proceso iterativo de optimización.

---

### Sección 1: ¿Qué son los sistemas?

Un sistema es un conjunto interconectado de elementos organizados de tal manera que cumplen un propósito. Donella Meadows define los sistemas de la siguiente manera:

> Un conjunto de cosas —personas, células, moléculas o lo que sea— interconectadas de tal forma que producen su propio patrón de comportamiento a lo largo del tiempo. El sistema puede verse sacudido, restringido, desencadenado o impulsado por fuerzas externas. Pero la respuesta del sistema a estas fuerzas es característica de sí mismo, y esa respuesta rara vez es simple en el mundo real. [1]

Vemos sistemas a muchas escalas. Nuestro sistema solar es un sistema de planetas. La Tierra posee sistemas meteorológicos y climáticos, así como sistemas políticos y sociales como países y ciudades. Una ciudad contiene sistemas institucionales como universidades, las cuales, a su vez, cuentan con sistemas académicos como facultades, profesores y estudiantes. La facultad de ingeniería tiene un sistema de laboratorio con múltiples computadoras conectadas a través de un sistema de red de puentes (*bridges*) y enrutadores (*routers*). Cada computadora es un sistema de componentes de hardware y software, que incluye procesadores, memoria y aplicaciones.

Una tienda en la ciudad es un sistema que gestiona productos como computadoras, con procesos para el reabastecimiento de inventario a partir de proveedores y fábricas. Más allá de la ciudad, un bosque es un sistema ecológico que contiene árboles, siendo cada uno de ellos un sistema de raíces, ramas y hojas. Un jabalí en el bosque posee sistemas biológicos, incluidos los sistemas esquelético, nervioso, circulatorio y digestivo. Incluso una sola célula dentro de la oreja del jabalí es un sistema, con sus propios subsistemas internos como mitocondrias, núcleo y ribosomas.

El hilo conductor que unifica a todos estos sistemas diferentes es que sus elementos interactúan entre sí dentro del propio sistema y con otros sistemas que los rodean.

El rendimiento de un sistema a menudo no está determinado por el elemento más fuerte o más rápido, sino por el eslabón más débil. Esto se conoce a veces como el **cuello de botella** o el **factor limitante**. Este es el elemento dentro de un sistema que restringe significativamente el rendimiento o el crecimiento general del sistema. Los cuellos de botella pueden cambiar a lo largo del tiempo. Si solucionas un cuello de botella, otro elemento se convertirá en el nuevo cuello de botella. Recuerda: todo lo que es válido para los sistemas generales también lo es para los sistemas de software. En secciones posteriores, examinaremos los cuellos de botella típicos del software y algunas de las tácticas que puedes utilizar para solucionarlos.

---

### Sección 2: Características de los sistemas

En esta sección, analizaremos los posibles escollos con los que podemos encontrarnos al modificar sistemas. Veremos cómo los búferes y los retrasos pueden dificultar la comprensión del comportamiento de un sistema, y cómo los cambios pueden conducir a resultados inesperados.

#### Cambiar los sistemas es un negocio arriesgado

Los elementos de un sistema pueden interactuar de formas no lineales. Por ejemplo, una escuela es un sistema con elementos como estudiantes, aulas, patios de recreo y canastas de baloncesto. El comportamiento del sistema no siempre surge de una manera predecible, como se describe a continuación:

- **Los pequeños cambios pueden tener grandes efectos (efecto mariposa):** Una acción insignificante puede provocar consecuencias masivas e impredecibles. Por ejemplo, un estudiante empieza a correr en el patio. Otro estudiante empieza a correr tras el primero. Pronto, más y más estudiantes ven la diversión y se unen. De repente, la mitad del patio está jugando a perseguirse.
- **Bucles de retroalimentación (reacción en cadena):** Este es un proceso directo paso a paso donde un evento lleva a otro. En la cafetería, un estudiante cuenta un chiste. Si es gracioso, unos pocos se ríen. Sus risas despiertan la curiosidad de los demás en la cafetería y, pronto, todo el mundo se está riendo, incluso aquellos que no escucharon el chiste. La risa se propaga de una forma que se retroalimenta a sí misma. Esto se denomina un bucle de retroalimentación positiva.
- **Más que la suma de sus partes (sinergia):** Un sistema puede producir resultados mayores que la simple suma de sus componentes. Durante el ensayo de una banda, un solo golpe de batería suena simple. Una sola nota de trombón es genial. Pero cuando toda la banda toca junta, la música suena mucho mejor que la simple suma de los sonidos individuales.
- **Resultados inesperados (emergencia):** Los sistemas pueden crear resultados que no resultan obvios a partir de las partes individuales. Por ejemplo, durante la clase de arte, un estudiante mezcla pintura roja y amarilla para obtener naranja, lo cual le sorprende.

Las interacciones no lineales implican que las acciones pequeñas pueden desencadenar grandes cambios, los bucles de retroalimentación pueden amplificar sus efectos, los elementos pueden colaborar de formas inesperadas y pueden emerger nuevos resultados. En general, los seres humanos tienen dificultades para comprender las interacciones no lineales entre los diferentes elementos del sistema y tienden a percibir el comportamiento como una serie de eventos discretos, lo que facilita que se pasen por alto los patrones subyacentes.

Podemos construir modelos de sistemas y observar cómo se comportan. Por supuesto, el mundo real siempre será más complejo que cualquier modelo que podamos construir. Un modelo de un sistema tiene entradas, existencias (*stocks*), variables y bucles de retroalimentación. En la **Figura 1.1** se muestra un ejemplo de un sistema de tienda/inventario.

Utilizaremos este ejemplo para explicar los conceptos de existencias, variables y bucles de retroalimentación. Leyendo desde la esquina superior izquierda en sentido antihorario, el sistema tiene un flujo de entrada de entregas y un flujo de salida de ventas. Los productos en la tienda están almacenados, lo que se denomina inventario.

> **Figura 1.1:** Modelo de ejemplo de un sistema que muestra la gestión del inventario de una tienda.

El retraso en la entrega y la demanda de los clientes son entradas que regulan el flujo de productos. **B** representa un bucle de retroalimentación de equilibrio (*balancing feedback loop*). La demanda de los clientes hace que los productos salgan del sistema en forma de ventas, reduciendo el inventario. El gerente no desea revisar el stock todos los días, por lo que existe una variable de retraso de percepción. Tras este retraso, el gerente compara las ventas percibidas con el inventario deseado. El gerente no desea reaccionar de forma exagerada ante un cambio en la demanda de los clientes, por lo que dispone de una variable de retraso de respuesta que limita el tamaño del pedido al proveedor, quien luego entrega más producto tras un retraso.

Este modelo solo utiliza bucles de retroalimentación de equilibrio. El otro tipo de bucle de retroalimentación es el bucle de refuerzo (*reinforcing loop*), que normalmente incrementa el tamaño de las existencias. Por ejemplo, en una cuenta de ahorros bancaria, cuanto más dinero tengas en la cuenta, más intereses ganas, lo que a su vez incrementa la cantidad de dinero en la cuenta.

#### Un sistema sin retrasos es simple

Supongamos que el gerente desea mantener 10 días de demanda en el inventario y que la demanda es de 200 artículos al día. Esto significa que el inventario deseado es de 2.000 unidades. En el día 10, la demanda aumenta un 10%. Los clientes compran ahora 220 artículos por día. El gerente incrementa el tamaño del pedido y se entrega más inventario el mismo día. El inventario deseado sube a 2.200.

> **Figura 1.2:** Comportamiento a lo largo del tiempo en un sistema simple sin retrasos.

Cuando no hay retrasos en el sistema, los ajustes pueden realizarse de forma instantánea ante los cambios en la demanda, haciendo que el comportamiento del sistema sea sencillo y predecible.

#### Un sistema con retrasos puede comportarse de maneras inesperadas

En los sistemas complejos, a menudo existen retrasos entre la realización de una acción y la observación de su efecto, como describe Donella Meadows:

> Debido a los retrasos en la retroalimentación dentro de los sistemas complejos, para cuando un problema se hace evidente, puede resultar innecesariamente difícil de resolver. [1]

Por ejemplo, si los pedidos de inventario tardan varios días en llegar, un aumento repentino en la demanda podría no abordarse con suficiente rapidez. Este desfase puede causar sobrecorrecciones o desabastecimientos, generando inestabilidad. Comprender y gestionar estos retrasos es crucial para mantener un rendimiento fluido del sistema.

Ahora, añadamos algunos retrasos:

- **Retraso de percepción:** Antes de modificar el pedido, el gerente promedia las ventas durante un período de 5 días.
- **Retraso de respuesta:** El gerente cubre el 40% del déficit de inventario al modificar el pedido.
- **Retraso de entrega:** La fábrica tarda 5 días en entregar el pedido.

> **Figura 1.3:** Los niveles de inventario oscilan tras el aumento de la demanda debido a ajustes retrasados en los pedidos.

Como puedes ver en la **Figura 1.3**, después del día 10, cuando la demanda aumenta un 10% primero, vemos que los niveles de stock comienzan a caer. Luego, tras 5 días, el gerente ajusta el pedido para cubrir el 40% del déficit. Las entregas incrementadas comienzan a llegar y, en el día 20, el stock iguala al inventario deseado. Sin embargo, las entregas aumentadas continúan y, para el día 25, la tienda tiene exceso de existencias. El gerente reduce el pedido. El ciclo continúa y el inventario oscila entre el desabastecimiento y el sobreabastecimiento.

#### Intentando solucionar las oscilaciones

Aquí hay tres opciones que podrías intentar para corregir este comportamiento no deseado:

1. Percepción más rápida (reducir el retraso).
2. Respuesta más rápida (aumentar el pedido).
3. Respuesta más lenta (disminuir el pedido).

Cierra los ojos por un minuto y decide cuál de estas opciones intentarías primero. Examinaremos el resultado de cada opción.

En primer lugar, reduciremos el retraso de percepción de cinco días a dos, como se muestra en la **Figura 1.4**.

> **Figura 1.4:** Reducción del retraso de percepción de cinco días a dos días para una respuesta más rápida.

Así pues, el gerente reacciona antes y el inventario deseado sube a 2.200 más rápido, pero, en todo caso, las oscilaciones comienzan un poco antes y son ligeramente más altas. El pico de inventario justo antes de la marca de los 60 días es ahora de 2.994 artículos. Era de 2.981 antes de cambiar el retraso de percepción.

A continuación, intentaremos responder más rápido modificando el pedido para cubrir el 60% del déficit, que originalmente era del 40%. Como puedes observar en la **Figura 1.5**, el comportamiento empeora aún más. Las oscilaciones se hacen mucho mayores y el inventario máximo sube todavía más hasta los 3.800 artículos, llegando a caer a 1.400 en algunos días.

> **Figura 1.5:** Reducción del retraso de respuesta – las oscilaciones de inventario se incrementan.

Por último, probaremos con una respuesta más lenta, reduciendo el retraso de respuesta (el cambio en el pedido) al 25% en lugar del 60%, tal como vimos en el ejemplo anterior.

> **Figura 1.6:** Cambios de pedido más lentos reducen las oscilaciones de inventario.

Como se muestra en la **Figura 1.6**, el comportamiento del sistema es mucho mejor ahora. El inventario todavía oscila, pero comienza a estabilizarse cerca del inventario deseado alrededor de 20 días después del cambio en la demanda.

#### Los sistemas nos sorprenden

Los sistemas pueden reaccionar de formas contraintuitivas. En este sistema relativamente simple, el gerente de la tienda estaba reaccionando demasiado rápido. Nuestra inclinación natural nos llevaba hacia percepciones y respuestas más rápidas, pero estas hicieron que el sistema se comportara aún peor. Fue solo cuando intentamos algo que parecía contrario a la intuición (respuestas más lentas) cuando el comportamiento del sistema mejoró. Esto también es aplicable a los sistemas de software, y veremos algunos ejemplos prácticos más adelante en este capítulo. Cambiar algunas variables puede tener un gran impacto en el comportamiento general, pero otras pueden tener poco o ningún efecto. En estos ejemplos, vimos que un retraso en la percepción apenas tuvo efecto, mientras que un retraso en la respuesta sí lo tuvo.

Los sistemas reales siempre son más complejos que los modelos y pueden contener variables ocultas o bucles de retroalimentación. Este sistema era relativamente simple. Un sistema más complejo puede tener múltiples existencias y más bucles de retroalimentación. Los sistemas son inherentemente oscilatorios. El comportamiento del sistema se revela como una serie de eventos a lo largo del tiempo. Nuestras mentes humanas no son buenas comprendiendo el crecimiento no lineal y las interacciones entre elementos. Hacemos suposiciones sobre cuál es el cuello de botella actual e intentamos mejorar elementos del sistema que no incrementarán el rendimiento a menos que se mejore el factor limitante.

---

### Sección 3: Un sistema de software típico

Ahora, apliquemos lo que hemos discutido sobre los sistemas en general a un sistema de software. Comenzaremos examinando un sistema de software típico a un alto nivel, como se muestra en la **Figura 1.7**, y describiremos algunos de los posibles cuellos de botella.

> **Figura 1.7:** Vista de alto nivel de un sistema de software que muestra el flujo de solicitudes del cliente a la base de datos.

Mirando de izquierda a derecha, vemos dos clientes. Estos podrían ser una computadora de escritorio y un dispositivo móvil. Estos clientes se conectan a través de internet a una pasarela de API (*API gateway*), la cual envía solicitudes y recibe notificaciones. La pasarela de API se conecta a múltiples servidores de aplicaciones. Estos modifican, enrutan y reenvían las solicitudes de los clientes a uno o más componentes de software que se ejecutan en dichos servidores de aplicaciones. Cada servidor de aplicaciones puede albergar múltiples componentes de software utilizando uno o más frameworks (FW) como Spring o Rails. Estos suelen contener abstracciones de servicios de datos o componentes de modelado de objetos que utilizan un driver específico de base de datos (a veces llamado biblioteca de cliente) que se comunica con los servicios de datos.

Cualquiera de estos componentes (las computadoras en las que se ejecutan o las redes que los conectan) podría constituir un cuello de botella para el rendimiento o la escalabilidad de la aplicación en su conjunto.

A continuación se presentan dos ejemplos de cuellos de botella de rendimiento en un sistema de software:

- **Un cuello de botella en la pasarela de API (API Gateway):** A medida que el sistema gana popularidad y más usuarios se conectan a la pasarela de API, la API alcanza un punto en el que está gestionando tantas conexiones y solicitudes que la CPU se satura por completo. Esto podría identificarse observando la CPU inactiva disponible en la computadora que ejecuta la pasarela de API. Podría resolverse escalando verticalmente la computadora o la instancia en la nube que ejecuta la pasarela de API.
- **Un cuello de botella en el framework:** El software de la aplicación puede enviar solicitudes aparentemente simples al framework, pero por debajo estas solicitudes pueden desencadenar operaciones costosas en la base de datos, como un escaneo completo de una colección o tabla (*full collection or table scan*). Esta consulta ineficiente consume CPU y ancho de banda de almacenamiento en la base de datos, al tiempo que envía más datos de los necesarios de vuelta a los servidores de aplicaciones. Como resultado, se utiliza ancho de banda de red innecesario y se requieren recursos adicionales de CPU en el servidor de aplicaciones para procesar la información.

Este último cuello de botella podría identificarse de varias maneras:

- Realizar un perfilado (*profiling*) de la aplicación podría revelar que las solicitudes al framework están tomando una cantidad sorprendente de tiempo.
- Durante el desarrollo, se puede utilizar un rastreo de extremo a extremo (*end-to-end trace*) para seguir la solicitud de un usuario desde el cliente a través del código de la aplicación, el framework y la abstracción de servicios de datos, permitiendo ver qué tipo de consulta se ejecuta en los servicios de datos y las consiguientes operaciones de entrada/salida (I/O).

Esto podría identificar amplificaciones de lectura o escritura, donde una pequeña solicitud del cliente da lugar a una operación desproporcionadamente grande en la base de datos. Por ejemplo, una consulta de cliente que solicita un único punto de datos de 32 bytes podría viajar a través de todo el sistema y resultar en un escaneo de tabla en la base de datos que extrae 32 GB de datos a través de I/O y cachés sin ninguna justificación. Esto podría remediarse configurando el framework para que sea más eficiente.

Proporcionaremos ejemplos específicos de este tipo de cuellos de botella y soluciones a lo largo del libro, culminando en varios casos de estudio específicos en el **Capítulo 15: Depuración de Problemas de Rendimiento**.

Identificar posibles cuellos de botella es solo el primer paso para optimizar un sistema de software. Para eliminar estos cuellos de botella, necesitamos un enfoque estructurado aplicando principios de ingeniería de rendimiento.

Los principios de ingeniería de rendimiento abarcan desde la teoría algorítmica hasta la ley de Little. Al aplicar estos principios, los desarrolladores pueden minimizar los cuellos de botella, mejorar la escalabilidad y maximizar la eficiencia de los recursos. En las siguientes subsecciones, exploraremos algunos de estos principios y veremos cómo guían el diseño de sistemas de alto rendimiento, los cuales podrás tener presentes a medida que leas este libro.

#### Eficiencia algorítmica (complejidad)

La elección del algoritmo y de la estructura de datos es típicamente donde la mayoría de los cursos de ciencias de la computación introducen por primera vez el rendimiento. Un algoritmo que escala lineal o logarítmicamente con respecto al tamaño de la entrada funcionará mejor que uno que escala exponencialmente. Ninguna microoptimización compensará un algoritmo intrínsecamente lento. En los sistemas modernos, esto puede significar el uso de bibliotecas integradas (a menudo optimizadas en C o ensamblador) o el aprovechamiento de algoritmos paralelos.

#### Evitar la optimización prematura

Como dice el refrán: «Haz que funcione, luego hazlo rápido». En otras palabras, concéntrate en construir un sistema correcto y confiable antes de preocuparte por el rendimiento.

Esta idea es respaldada por el científico de la computación Donald Knuth, quien advirtió célebremente que «la optimización prematura es la raíz de todos los males». Los desarrolladores a menudo adivinan erróneamente qué es lo que está ralentizando sus sistemas; las herramientas de perfilado descubren habitualmente cuellos de botella de rendimiento en lugares inesperados. Los procesadores modernos también pueden ejecutar código compilado de formas que desafían la intuición humana.

Al resistir el impulso de optimizar demasiado pronto, mantienes tu código limpio y fácil de mantener. También te aseguras de que tus esfuerzos de rendimiento estén fundamentados en datos reales y no en suposiciones.

#### Ley de Amdahl (límite de aceleración paralela)

La ley de Amdahl explica por qué ciertas cargas de trabajo no se aceleran proporcionalmente al añadir más núcleos. Si una fracción $S$ de un programa debe ejecutarse secuencialmente, por ejemplo, para proteger una estructura de datos compartida, entonces, incluso con infinitos procesadores, la aceleración está limitada a $1/S$. Por ejemplo, si el 10% de una tarea es serial, la máxima aceleración general que puedes obtener se aproxima a 10x (asumiendo que el otro 90% se ejecuta en muchos procesadores). Al utilizar procesadores multinúcleo y computación distribuida, se deben identificar y reducir las porciones seriales de la carga de trabajo.

#### Localidad y almacenamiento en caché

Los programas normalmente acceden a una porción relativamente pequeña de datos o código de manera repetida en un corto período de tiempo. Las cachés se pueden utilizar para acelerar el acceso a los datos de uso frecuente. Los sistemas utilizan cachés en varios niveles: cachés en memoria para resultados de bases de datos y cachés de CPU para evitar recálculos o accesos lentos almacenando los resultados de operaciones costosas y reutilizándolos. Sin embargo, el almacenamiento en caché introduce complejidad, como datos obsoletos y sobrecarga de memoria. Por esta razón se menciona en el siguiente chiste:

> Hay 2 problemas difíciles en las ciencias de la computación: la invalidación de la caché, nombrar las cosas y los errores por uno (*off-by-1 errors*).
> 
> — *Leon Bambrick*

Irónicamente, ahora existe una contraparte para ese chiste:

> Hay 2 problemas difíciles en las ciencias de la computación: solo tenemos un chiste y no tiene gracia.
> 
> — *Phillip Scott Bowden*

El uso de almacenamiento en caché (por ejemplo, en operaciones de I/O) es crucial para obtener un buen rendimiento a partir de dispositivos lentos, pero también es aplicable en otras capas de los sistemas distribuidos.

#### Ley de Little (rendimiento vs. latencia)

El rendimiento es multidimensional. A veces el objetivo es procesar un alto volumen de operaciones (rendimiento o *throughput*), mientras que otras veces la prioridad es minimizar el retraso entre el inicio y la finalización de una única operación (latencia). En muchos casos, ambos aspectos son igualmente importantes.

Puedes aumentar la concurrencia para mejorar el rendimiento de procesamiento (por ejemplo, utilizando multihilo, I/O asíncrono o bucles de eventos no bloqueantes). Sin embargo, estas técnicas pueden introducir retrasos en cola que afecten a la latencia. Tener demasiadas operaciones concurrentes puede llevar a un sistema a un estado ineficiente. Es fundamental identificar primero tu objetivo de rendimiento y luego optimizar en consecuencia. Para un alto rendimiento de procesamiento (*throughput*), maximiza la utilización de recursos (CPU, red y disco) con concurrencia. Para una baja latencia, minimiza las esperas y la profundidad de procesamiento. Equilibrar ambos factores es un arte guiado por el análisis y las pruebas de rendimiento (*benchmarks*).

En resumen, la ingeniería de rendimiento debe basarse en datos, utilizando perfiladores y monitores para identificar cuellos de botella. Debe fundamentarse tanto en conocimientos clásicos (como la complejidad algorítmica y la ley de Amdahl) como en técnicas modernas (como la computación paralela, la vectorización y el balanceo de carga distribuido). Enfoca los esfuerzos de optimización donde aporten el mayor beneficio y verifica siempre el impacto mediante mediciones.

---

### Sección 4: Comprendiendo la arquitectura de MongoDB

Ahora que comprendes los sistemas en general, es momento de que comencemos a analizar los sistemas de MongoDB en particular. Antes de hacerlo, echemos un vistazo a la arquitectura de MongoDB a un alto nivel. Profundizaremos en cada uno de estos componentes a lo largo del libro.

En primer lugar, es importante entender los fundamentos de MongoDB. MongoDB fue creado para cerrar la brecha entre las bases de datos relacionales tradicionales y los almacenes clave-valor simples. La idea central era reunir los mejores aspectos de ambos mundos (flexibilidad, velocidad y un modelo de datos fácil de entender), al tiempo que ofrecía características como consultas potentes, indexación y agregaciones complejas. Además, desde sus inicios, MongoDB contó con bibliotecas nativas para múltiples lenguajes, replicación integrada, escalado horizontal mediante fragmentación (*sharding*) y un modelo de datos de documentos intuitivo.

Los almacenes clave-valor a menudo son elogiados por su velocidad y simplicidad. MongoDB, sin embargo, va más allá de ese enfoque simple al permitir almacenar y consultar documentos completos (objetos) con relaciones y estructuras enriquecidas. Las bases de datos relacionales, por otro lado, organizan los datos en tablas con columnas y relaciones predefinidas y aplican esquemas estrictos.

En la siguiente sección, examinaremos más de cerca el modelo de documentos de MongoDB y en qué se diferencia de una base de datos relacional.

#### El modelo de documentos: La base de MongoDB

En una base de datos relacional, los datos se normalizan típicamente en tablas separadas para admitir una amplia variedad de casos de uso. Esto puede requerir uniones (*joins*) complejas para las vistas específicas de la aplicación. Por el contrario, MongoDB te alienta a modelar los datos como documentos específicos de la aplicación, optimizados para la forma en que tu aplicación accede a ellos y los utiliza. Esta flexibilidad permite representar relaciones complejas y datos jerárquicos dentro de un solo documento.

JavaScript Object Notation (JSON) es un formato de datos ligero y legible por humanos que se utiliza para almacenar e intercambiar datos entre aplicaciones. El modelo de documentos de MongoDB almacena los datos en estructuras similares a JSON llamadas documentos Binary JSON (BSON).

A continuación se muestra un ejemplo de un documento:

```python
# A simple document representing a user
user = {
    "name": "Jane Doe",
    "age": 30,
    "email": "janedoe@example.com",
    "address": {
        "street": "123 Main St",
        "city": "Anytown",
        "state": "CA",
        "zip": "12345"
    },
    "interests": ["hiking", "photography", "travel"]
}
```

Esto contiene una serie de propiedades sobre un usuario. En una base de datos relacional, los intereses del usuario se almacenarían en una tabla separada, la cual tendría que consultarse por separado o unirse cada vez que necesitaras los intereses del usuario junto con el resto de su información. Desde una perspectiva de rendimiento, en MongoDB, el array de intereses se almacena junto con la información del usuario, de modo que toda la información del usuario puede leerse del almacenamiento en un solo acceso y ser recibida por la aplicación en una única consulta. Además, los intereses se pueden indexar para que consultar a todos los usuarios interesados en el senderismo (*hiking*), por ejemplo, sea simple y rápido.

¿Alguna vez has intentado modelar datos jerárquicos en una base de datos relacional? Si lo has hecho, sabrás que a menudo se siente como intentar encajar una clavija cuadrada en un agujero redondo. En MongoDB, las estructuras anidadas encajan de forma natural, sin necesidad de uniones complejas ni diagramas de entidad-relación.

#### Componentes arquitectónicos clave de MongoDB

El servidor de MongoDB utiliza un único proceso `mongod` que puede ejecutarse en cualquier lugar. Puedes desplegar el proceso `mongod` en muchas clases de computadoras, incluyendo portátiles, servidores autogestionados dentro de centros de datos de tu empresa, instancias en la nube gestionadas por tu empresa e instancias en la nube gestionadas por MongoDB Atlas.

Muchos de los conceptos que discutiremos se aplican a este proceso de servidor; sin embargo, también es un bloque de construcción del sistema distribuido de MongoDB. Un despliegue básico en producción normalmente consistiría, como mínimo, en un conjunto de réplicas (*replica set*) con tres computadoras, cada una ejecutando un proceso `mongod`. Una de ellas actuaría como primaria y las otras dos como secundarias. Todos los miembros de un conjunto de réplicas tienen la misma copia de los datos. Aprenderás más sobre esto en el **Capítulo 5: Replicación**, pero lo más importante que debes saber es que la replicación proporciona alta disponibilidad para tu aplicación al supervisar la salud de todos los miembros y elegir automáticamente un nuevo primario en caso de fallo del primario anterior.

Cuando escalas MongoDB horizontalmente, tratas tu conjunto de réplicas como el primer fragmento (*shard*) y luego añades tantos fragmentos adicionales como necesites. Cada fragmento es un conjunto de réplicas. Cada fragmento contiene un subconjunto de los datos, y un proceso enrutador inteligente dirige las operaciones al fragmento correcto, eliminando la necesidad de que tu aplicación sepa cómo están distribuidos los datos. Aprenderás más sobre esto en el **Capítulo 6: Sharding**.

Atlas es un conjunto integrado de base de datos en la nube y servicios de datos para acelerar y simplificar la forma en que construyes con datos. Atlas amplía la flexibilidad y la facilidad de uso de MongoDB para permitirte crear búsqueda de texto completo (*full-text search*), análisis en tiempo real y funciones basadas en eventos.

Las bibliotecas de cliente (o drivers) de MongoDB permiten que el código de tu aplicación se comunique con la base de datos utilizando una biblioteca nativa y APIs que se asemejan a cualquier otra API del lenguaje que estés utilizando. Construyes una solicitud en tu lenguaje de programación preferido y el driver la convierte en mensajes que MongoDB comprende.

MongoDB proporciona drivers oficiales para la mayoría de los lenguajes de programación más populares, incluidos Python, Java, C# y [Node.js](http://node.js/), entre otros. Puedes encontrar la lista completa en la documentación de MongoDB en https://www.mongodb.com/docs/drivers/.

A continuación se muestra un ejemplo simple de cómo conectarse a MongoDB e insertar un documento utilizando PyMongo, el driver oficial de MongoDB para Python:

```python
from pymongo import MongoClient

# Connect to MongoDB
client = MongoClient('mongodb://localhost:27017/')
db = client['store_database']
collection = db['products']

# Define a product document with nested information
product = {
    "name": "Ergonomic Keyboard",
    "price": 129.99,
    "category": "Computer Accessories",
    "details": {
        "weight": 1.2,
        "dimensions": "18 x 6 x 1 inches"
    },
}

# Insert the document
collection.insert_one(product)
```

Lo que no ves en el código anterior es todo el trabajo pesado que realiza la biblioteca de cliente: gestionar conexiones, comunicar el protocolo de conexión de MongoDB (*wire protocol*) al servidor, manejar tiempos de espera de red, implementar lógica de reintentos y transformar diccionarios de Python a BSON y viceversa.

El siguiente código consulta la colección `products` en busca de productos asequibles (menos de \$100):

```python
# Find affordable products
affordable_products = collection.find({'price': {'$lt': 100}})
for product in affordable_products:
    print(f"Found affordable product: {product['name']}")
```

Cuando MongoDB devuelve un documento, este llega como una estructura de datos nativa en tu lenguaje, que en este caso es un diccionario de Python. No se requiere ninguna conversión incómoda. Esta correspondencia natural entre el código de tu aplicación y la representación de la base de datos supone una ventaja significativa para la productividad del desarrollador.

---

### Sección 5: El sistema de servicios de datos

Hagamos ahora un acercamiento a la parte de servicios de datos del sistema de software general que vimos anteriormente en la **Figura 1.7**.

> **Figura 1.8:** Arquitectura de MongoDB que muestra las conexiones entre los componentes centrales de la base de datos.

Mirando de izquierda a derecha en la **Figura 1.8**, vemos que los servidores de aplicaciones se comunican con los servicios de datos a través de un driver o biblioteca de cliente. En este caso, estamos mostrando un clúster fragmentado (*sharded cluster*). Para despliegues más simples, el servidor de aplicaciones podría conectarse a un único conjunto de réplicas sin el `mongos` ni el servidor de configuración (`config server`). Elementos conceptuales como el esquema, las consultas y los índices se comparten entre el servidor de aplicaciones y la capa de servicios de datos. Algunos problemas de rendimiento y escalabilidad pueden ser provocados por estos elementos conceptuales, y modificarlos podría ser el origen de algunas mejoras.

En este caso, estamos viendo un diagrama de un despliegue de Atlas que incluye elementos como la interfaz de usuario de Atlas (que incluye monitorización y copias de seguridad), el plano de control de Atlas, gráficos y características como Búsqueda Vectorial y Semántica, y Federación de Datos.

El resto de los componentes se consideran la base de datos central y son los siguientes:

- `mongod`: Un proceso de servidor único. Atlas puede desplegar múltiples procesos `mongod` en conjuntos de réplicas (para alta disponibilidad) y fragmentos (para escalado horizontal).
- `mongos`: Un proceso enrutador para un clúster fragmentado. Enruta las consultas a uno o más fragmentos y combina los resultados de múltiples fragmentos en respuestas.
- `config`: Una base de datos interna especial que almacena los metadatos de un clúster fragmentado. Los metadatos reflejan el estado y la organización de todos los datos dentro del clúster fragmentado. `mongos` utiliza estos metadatos para enrutar las operaciones de lectura y escritura a los fragmentos correctos. También mantiene una caché de estos datos.

Finalmente, en la **Figura 1.8**, los procesos `mongod` guardarán y recuperarán los datos a través del subsistema de almacenamiento. Este podría ser un disco en un sistema MongoDB autogestionado o almacenamiento en la nube, como los siguientes:

- Elastic Block Storage (EBS) en AWS y Alibaba Cloud
- Managed Disks en Azure
- Persistent Disks (PD) en GCP
- SSDs efímeros conectados localmente

Cuando se utiliza Atlas, presentamos el sistema general de servicios de datos como una caja negra con un pequeño número de configuraciones que debes considerar. Atlas se encarga de los detalles por ti. Las configuraciones desde la perspectiva de Atlas son las siguientes:

- El número de fragmentos y miembros del conjunto de réplicas.
- El tamaño de la instancia, que determina el número de unidades centrales de procesamiento virtuales (vCPUs), la cantidad de memoria y el rendimiento de la red.
- La configuración del almacenamiento, que incluye el tamaño y el rendimiento del dispositivo. El rendimiento generalmente se define como operaciones de entrada/salida por segundo (IOPS).

Si autogestionas MongoDB en tus propios servidores físicos o en la nube, tienes visibilidad de muchas de las configuraciones de los componentes dentro del servidor y del software en el que se ejecuta el proceso `mongod`. Esto es un arma de doble filo. Tienes más parámetros que puedes ajustar para mejorar el rendimiento. Sin embargo, también tienes más elementos que gestionar y posibles cuellos de botella que explorar.

Ahora, si nos acercamos al `mongod`, encontramos que es en sí mismo un sistema con múltiples elementos. El siguiente diagrama (**Figura 1.9**) muestra los elementos principales dentro del servidor de MongoDB (`mongod`):

> **Figura 1.9:** Elementos dentro del servidor de MongoDB.

#### Motor de consultas (Query engine)

El motor de consultas de MongoDB toma tu consulta, determina la forma más eficiente de encontrar los datos que necesitas y devuelve los resultados. Utiliza índices para optimizar la ejecución de las consultas y pasa las solicitudes al motor de almacenamiento para ejecutar las operaciones.

Un índice es como el índice al final de un libro. En lugar de leer cada página de un libro para encontrar un tema, puedes usar el índice para saber directamente qué páginas contienen el tema. De manera similar, en una base de datos, un índice ayuda al motor de consultas a localizar los datos de manera más eficiente.

MongoDB te permite hacer mucho más que un almacén de clave-valor. Las capacidades de consulta e indexación de MongoDB rivalizan con las de las bases de datos relacionales tradicionales (y, en algunos aspectos, las superan):

- Puedes consultar sobre cualquier campo, no solo sobre la clave primaria.
- Puedes realizar operaciones lógicas complejas.
- Puedes consultar dentro de documentos anidados y arrays.
- Puedes agregar y analizar datos.
- Puedes crear índices sobre cualquier combinación de campos, incluidos arrays y subdocumentos.
- Puedes añadir múltiples índices a una colección de documentos.

Los índices hacen que las consultas sean más eficientes. Como ocurre con muchos aspectos del rendimiento, los índices también conllevan costes. Al crear o insertar nuevos documentos, cada índice requerirá una operación de escritura adicional en el almacenamiento. De manera similar, al actualizar un campo indexado de un documento, se necesitará una escritura adicional para actualizar el índice.

Puedes hacer que el sistema de consultas proporcione planes de explicación (*explain plans*), los cuales brindan detalles sobre cómo se ejecutó una consulta. Esto puede proporcionar información valiosa para encontrar posibles cuellos de botella y generar ideas de mejora.

Profundizaremos mucho más en los índices y las consultas en el **Capítulo 3: Índices** y en el **Capítulo 12: Conceptos Avanzados de Consultas e Indexación**.

#### Motor de almacenamiento / WiredTiger

Cada proceso `mongod` necesita almacenar los datos en disco. El motor de almacenamiento es el sistema de archivos de MongoDB; es el componente responsable de gestionar cómo se almacenan, recuperan y mantienen los datos en disco. Desde MongoDB 3.2, WiredTiger ha sido el motor de almacenamiento predeterminado.

El motor de almacenamiento se encarga de persistir los datos y los índices en disco, de recuperar los datos del disco, así como de gestionar la compresión y el cifrado de los datos en disco. También gestiona el *journal*, conocido como registro de escritura previa (*write-ahead log*) en muchas bases de datos. El motor de almacenamiento también contiene una caché en memoria de los documentos a los que se ha accedido más recientemente. Puedes cambiar el tamaño de la caché de WiredTiger utilizando la configuración `wiredTigerCacheSizeGB`. La memoria restante será utilizada por la caché del sistema de archivos (páginas) del sistema operativo. Aprenderás más sobre los motores de almacenamiento en el **Capítulo 7: Motores de Almacenamiento**.

#### Bibliotecas

Al desarrollar MongoDB, utilizamos muchos otros bloques de construcción y bibliotecas. Estos también cuentan con configuraciones que se pueden modificar para mejorar el rendimiento.

A partir de MongoDB Server 8.0, una versión más reciente del asignador de memoria (TCMalloc) admite cachés por CPU, en lugar de cachés por hilo. Esto puede reducir la fragmentación de la memoria y hacer que tu base de datos sea más resistente a cargas de trabajo de alto estrés. Es posible que sea necesario modificar varias opciones de configuración del sistema para utilizar cachés por CPU. Encontrarás más detalles sobre la configuración del sistema en el **Capítulo 13: Sistemas Operativos y Recursos del Sistema**. Si realmente sabes lo que haces, puedes cambiar controles como el tamaño de la página lógica, pero esto podría requerir modificar las configuraciones en el código fuente de MongoDB y recompilar el servidor. Nuevamente, Atlas proporciona valores predeterminados e implementa las mejores prácticas.

Los algoritmos de compresión son más accesibles. Puedes especificar el algoritmo de compresión de almacenamiento que se utilizará, ya sea al crear una colección o mediante opciones de configuración al iniciar el servidor. Por defecto, Atlas utiliza un algoritmo llamado Snappy. Al ejecutar MongoDB autogestionado, tienes cuatro opciones de compresores:

- **None:** Sin compresión.
- **Snappy:** El más rápido y con menor consumo de CPU; no comprime tanto los datos.
- **Zstd:** Un punto medio entre Snappy y Zlib.
- **Zlib:** El más lento y con mayor consumo de CPU; comprime mejor los datos.

También puedes utilizar compresión de red entre el driver y el servidor de MongoDB. En este caso, puedes seleccionar el algoritmo de compresión a través del driver en el código de tu aplicación, independientemente de si el servidor está en Atlas o no.

MongoDB utiliza OpenSSL para gestionar el cifrado TLS/SSL para lo siguiente:

- Conexiones cliente-servidor (por ejemplo, `mongod` ⇄ MongoDB Shell).
- Comunicación de replicación y clúster fragmentado.
- Drivers de MongoDB conectándose a la base de datos.

Las diferentes versiones de OpenSSL tienen diferentes características de rendimiento y escalabilidad en servidores/instancias de nivel superior.

#### Otros componentes del sistema que utiliza mongod

MongoDB se ejecuta dentro de un sistema operativo, el cual, a su vez, está gestionado por un kernel. En sistemas operativos como Linux, parámetros como `vm.dirty_ratio` y `vm.dirty_writeback_centisecs` ajustan los mecanismos del kernel para gestionar la memoria virtual. Estos cambian cómo se manejan los datos antes de escribirse desde la memoria al disco.

MongoDB puede ejecutarse dentro de máquinas virtuales (VMs). Sin embargo, debes asegurarte de que esté configurado correctamente desde la perspectiva de la VM. Por ejemplo, sobreasignar vCPUs puede provocar contención de CPU entre las VMs que se ejecutan en el mismo host, lo que puede degradar el rendimiento. Puedes obtener más información sobre conceptos como el *ballooning* y cómo configurar MongoDB para VMs en las notas de producción del servidor MongoDB en https://www.mongodb.com/docs/manual/administration/production-notes/.

MongoDB se ejecuta en muchos tipos de CPUs en sistemas en red con diferentes cantidades de memoria. Estos dependen normalmente del tamaño de la instancia en la nube o del servidor informático en el que despliegues MongoDB. En general, las instancias o servidores más grandes tendrán más CPUs, memoria y un mayor ancho de banda de red.

Como vimos anteriormente, con Atlas puedes seleccionar diferentes tipos y configuraciones de almacenamiento en la nube. Por lo general, tienes las mismas opciones cuando ejecutas tus propias instancias en la nube o almacenamiento autogestionado. Además, puedes elegir diferentes sistemas de archivos y configuraciones, como el *readahead*. Cuando un programa lee un archivo, Linux anticipa futuras lecturas y carga datos adicionales en la memoria. Esto reduce el número de operaciones de acceso a disco, haciendo que las lecturas secuenciales sean más rápidas. Esto se discutirá con más detalle en el **Capítulo 13: Sistemas Operativos y Recursos del Sistema**.

---

### Sección 6: Gestión de la complejidad en plataformas de datos modernas

Alejemos de nuevo el foco de un único proceso `mongod` para observar nuevamente la capa de servicios de datos. Para tu aplicación, el elemento de servicios de datos es un solo componente, pero en realidad puede ser un sistema distribuido complejo por derecho propio con múltiples servidores individuales.

El enfoque de MongoDB es proporcionar una API de servicios de datos que simplifique esta complejidad utilizando tres principios clave: un modelo de datos flexible, redundancia y resiliencia integradas, y escalado horizontal.

#### Modelo de datos flexible con capacidades rigurosas

El modelo de documentos te permite representar relaciones de forma natural sin dejar de admitir un gobierno de datos riguroso cuando sea necesario. Un usuario de MongoDB lo explicó a la perfección: «Podemos enviar actualizaciones a nuestra aplicación sin tener que coordinar migraciones complejas de bases de datos. El esquema evoluciona con nuestro código, no en su contra». Puedes obtener más información sobre este modelo de datos flexible en el **Capítulo 2: Diseño de Esquemas para el Rendimiento**.

#### Redundancia y resiliencia integradas

En lugar de tratar la alta disponibilidad como una funcionalidad añadida, MongoDB incorpora la resiliencia en su arquitectura central a través de la replicación:

- **Conmutación por error automática (*Automatic failover*):** Si el nodo primario falla, una elección determina un nuevo primario en cuestión de segundos.
- **Autorreparación (*Self-healing*):** Cuando los nodos caídos se recuperan, se ponen al día automáticamente y se reincorporan al conjunto de réplicas.

Nuevamente, Atlas proporciona valores predeterminados, implementa las mejores prácticas y simplifica la cantidad de configuraciones que debes considerar. Al autogestionar MongoDB, puedes profundizar más en los ajustes de replicación. Por ejemplo, si ejecutas MongoDB en tus propios servidores, puedes cambiar los parámetros del servidor para ajustar cómo se agrupan en lotes (*batching*) los datos de replicación. Los lotes más grandes reducen el tráfico de red y el número de IOPS requeridos en los secundarios, pero pueden añadir latencia a las escrituras. También puedes configurar el control de flujo (*flow control*), que puede evitar el retraso de replicación (*replication lag*) ralentizando las escrituras si los secundarios se están quedando atrás. Puedes aprender más sobre la replicación en el **Capítulo 5: Replicación**.

#### Escalado horizontal con distribución inteligente

La capacidad de fragmentación (*sharding*) de MongoDB distribuye los datos entre múltiples conjuntos de réplicas mientras mantiene juntos los datos relacionados:

- **Balanceo automático (*Automatic balancing*):** MongoDB rebalancea continuamente los datos entre los fragmentos a medida que crecen tus datos.
- **Enrutamiento de consultas (*Query routing*):** El enrutador de MongoDB (`mongos`) dirige inteligentemente las operaciones a los fragmentos adecuados.
- **Fragmentación por zonas (*Zone sharding*):** Puedes alinear la distribución de datos con tu infraestructura (manteniendo los datos de clientes europeos en servidores europeos, por ejemplo).

MongoDB Atlas simplifica el sharding automatizando procesos clave, habilitando las mejores prácticas y proporcionando funciones integradas para garantizar un rendimiento óptimo. Puedes leer más sobre esto en el **Capítulo 6: Sharding**.

---

### Sección 7: Herramientas de rendimiento

Puedes utilizar herramientas de monitorización del rendimiento para ayudar a encontrar posibles cuellos de botella o factores limitantes. Estos podrían encontrarse en cualquiera de los componentes o elementos que mencionamos anteriormente. Se proporcionarán más detalles en el **Capítulo 14: Monitorización y Observabilidad**.

Los procesos `mongod` y `mongos` escriben archivos de registro con información de rendimiento. También admiten el comando `serverStatus`, que devuelve información sobre el proceso en ejecución. El motor de consultas puede «explicar» cómo se ejecutará una consulta y admite una función de generador de perfiles (*profiler*). Se proporcionan herramientas de línea de comandos, como `mongostat` y `mongotop`, para monitorizar un proceso `mongod` en ejecución.

Para monitorizar la utilización de todo tipo de recursos del sistema, puedes utilizar comandos del sistema operativo, la monitorización de MongoDB Atlas y otras herramientas con interfaz gráfica (GUI) diseñadas específicamente para monitorizar múltiples servidores.

Para los recursos del sistema en específico, se pueden utilizar comandos de Linux como `top`, `vmstat`, `iostat` y `netstat` para monitorizar la CPU, la memoria, el almacenamiento y la red en un momento dado en un único servidor. Herramientas como `dstat` y `sar` pueden utilizarse para combinar datos de herramientas más simples y visualizarlos a lo largo de un período de tiempo.

La monitorización de MongoDB Atlas proporciona datos históricos y en tiempo real de los recursos del sistema, los cuales están integrados con métricas específicas de la base de datos. Cuenta con herramientas como el Panel de Rendimiento en Tiempo Real (RTPP), el Asesor de Rendimiento (*Performance Advisor*), *Namespace Insights* y el Perfilador de Consultas (*Query Profiler*). También puedes configurar alertas para eventos de rendimiento específicos.

Para despliegues autogestionados, puedes utilizar herramientas gráficas como Netdata, Prometheus + Grafana, Zabbix, Munin u Observium. Puedes utilizar marcos de trabajo de observabilidad como OpenTelemetry. Finalmente, puedes utilizar herramientas comerciales de monitorización del rendimiento de aplicaciones (APM) como AppDynamics, Datadog, Dynatrace, LogicMonitor, New Relic, SolarWinds y Splunk Observability.

#### Encontrando cuellos de botella

Como se mencionó al comienzo de este capítulo, cada sistema tiene un factor limitante o cuello de botella. Con múltiples entradas en un sistema, no siempre está claro cuál es el factor limitante. Necesitamos encontrar el elemento o componente que es el cuello de botella actual. Para hacer esto, necesitamos usar las herramientas mencionadas anteriormente para analizar el rendimiento de todos los posibles cuellos de botella que hemos mencionado hasta ahora.

En resumen, la siguiente tabla enumera los posibles cuellos de botella que podrías encontrar al optimizar una aplicación de software típica. La primera columna muestra los posibles cuellos de botella que podrías encontrar tanto en Atlas como en sistemas autogestionados. La segunda columna muestra los cuellos de botella adicionales de los que eres responsable en despliegues autogestionados. Como puedes ver, el uso de Atlas reduce significativamente la cantidad de cuellos de botella que debes considerar.

| Atlas y autogestionado (nube privada) | Autogestionado (nube privada) |
| --- | --- |
| Código de interfaz de usuario / aplicación | Red |
| Framework | Replicación |
| Driver | Motor de almacenamiento |
| Red | Bibliotecas (asignador de memoria, compresión y cifrado) |
| Esquema / modelo | Sistema operativo / kernel |
| Consultas | Máquina virtual |
| Índices | Memoria (detalles adicionales) |
| Sharding | CPU (detalles adicionales) |
| Almacenamiento en la nube | Almacenamiento (detalles adicionales) |
| CPU | — |
| Memoria | — |

> **Tabla 1.1:** Atlas vs. autogestionado (nube privada)

Durante el resto de esta sección, examinaremos con más detalle dos ejemplos de cuellos de botella.

Examinaremos primero un cuello de botella de almacenamiento, incluyendo las mediciones e indicadores que nos ayudarán a identificarlo. En este ejemplo, tenemos una carga de trabajo que principalmente lee datos:

- El 95% de las operaciones de base de datos en estado estable son lecturas de documentos utilizando el campo `_id` (clave primaria).
- Los documentos se recuperan en orden aleatorio, lo que significa que se accede a los valores de `_id` en un orden diferente al momento en que fueron insertados.
- El conjunto de datos es 10 veces más grande que la memoria en el servidor de la base de datos, por lo que la mayoría de las operaciones de lectura no se pueden satisfacer mediante una lectura de caché y necesitan acceder al dispositivo de almacenamiento.
- El dispositivo de almacenamiento está especificado para proporcionar 4.000 IOPS.

Vemos que el sistema está ejecutando 5.500 operaciones de base de datos por segundo usando `mongostat` o la monitorización de Atlas. Intentamos aumentar el rendimiento escalando verticalmente el tipo de instancia. El rendimiento de la base de datos se mantiene en 5.500 operaciones por segundo. Después de ejecutar este experimento, sabemos que el cuello de botella no es la CPU ni el tamaño de la memoria de los sistemas que ejecutan el servidor de MongoDB. Volvemos a reducir el tamaño de la instancia.

A continuación, analizamos las mediciones de I/O:

- Si ejecutas instancias autogestionadas, puedes observar el número de IOPS utilizando el comando `iostat` en Linux.
- Si ejecutas en Atlas, puedes observar la cantidad de IOPS que se utilizan en la métrica *Max Disk IOPS* cuando consultas la monitorización.

Para intentar mejorar el rendimiento, ahora aumentamos el número de IOPS de almacenamiento de 4.000 a 8.000. El rendimiento de la base de datos se duplica a 11.000 operaciones por segundo. Vemos esta situación con bastante frecuencia en los clientes. Asumen que necesitan utilizar una instancia de base de datos más potente cuando, en realidad, lo que realmente necesitan son más IOPS del subsistema de almacenamiento.

En el segundo ejemplo, nos centraremos en un subconjunto de la **Figura 1.8**. Aquí tenemos un servidor de aplicaciones que interactúa con una capa de servicios de datos:

> **Figura 1.10:** El servidor de aplicaciones se conecta al almacenamiento a través de los servicios de datos.

Inicialmente, asumimos que el cuello de botella está en algún lugar de la capa de servicios de datos o por debajo, pero cuando observamos la utilización de la CPU y de I/O, vemos tiempo de CPU inactivo y no se están alcanzando los IOPS ni el ancho de banda del almacenamiento. Por tanto, asumimos que el factor limitante está más arriba. A través de mediciones en el servidor de aplicaciones, vemos que no tiene tiempo de CPU inactivo, por lo que él es el cuello de botella. No está generando suficientes solicitudes para cargar completamente las capas de servicios de datos o de almacenamiento en la nube.

Como modelo general de un servicio en un sistema, las solicitudes llegan y son ejecutadas por un número de hilos dentro del servicio. Algunos hilos pueden interactuar a través de recursos compartidos; por ejemplo, en un servidor de MongoDB, una consulta ejecutada por un hilo podría ocupar espacio en la caché del motor de almacenamiento, ralentizando otros hilos.

> **Figura 1.11:** Los hilos de servicio gestionan las solicitudes.

En este ejemplo, el servidor de aplicaciones no está enviando suficientes solicitudes que puedan despacharse para ejecutarse en múltiples hilos dentro de la capa de servicios de datos. El rendimiento general de un sistema con este tipo de modelo es el siguiente:

> **Figura 1.12:** El rendimiento mejora a medida que aumentan la carga y los hilos hasta que el sistema se sobrecarga.

A medida que aumentan la carga y el número de hilos activos, el rendimiento en IOPS también aumenta hasta que el sistema alcanza un punto donde los hilos comienzan a competir por recursos compartidos. Más allá de este punto, aumentar aún más la carga y el número de hilos puede hacer que el rendimiento disminuya. La mayoría de los sistemas tienen esta característica. El rendimiento máximo suele ser un factor de lo siguiente:

- La cantidad de trabajo realizado para cada solicitud.
- La relación entre hilos y núcleos de CPU.
- La contención por recursos compartidos.

La mejor manera de entender este gráfico de carga/rendimiento para tu aplicación o carga de trabajo es ejecutar experimentos de estrés/carga antes de poner tu producto en producción.

Para resolver este problema, añadimos un segundo servidor de aplicaciones; el rendimiento general mejora, pero no alcanza nuestro objetivo de rendimiento.

Volvemos a analizar la carga de los componentes y ahora vemos que la CPU en el servidor que ejecuta el proceso `mongod` está completamente saturada. El rendimiento pasa de la parte *Subutilizada* (*Underutilized*) del gráfico a la parte *Sobrecargada* (*Overloaded*). Ahora vemos que el servidor de MongoDB es el cuello de botella.

Ahora que hemos duplicado la carga de los servidores de aplicaciones, podemos reducirla de una manera más granular reduciendo la cantidad de operaciones concurrentes o de hilos que se ejecutan en el servidor. Podrías gestionar esto desde tus servidores de aplicaciones, pero otra forma de hacerlo es reducir el límite `maxPoolSize` en tu driver de base de datos o framework/mapeador objeto-relacional (ORM). Esto reducirá el número máximo de conexiones a la base de datos, lo que reducirá el número máximo de hilos que pueden estar activos desde tu servidor de aplicaciones a la vez. Esto devuelve el rendimiento de `mongod` a la parte *Pico* (*Peak*) del gráfico de la **Figura 1.12**. Con estos dos cambios, ahora hemos alcanzado nuestro objetivo de rendimiento.

Este es otro ejemplo de lo que parece un cambio contrario a la intuición. Reducir algo puede mejorar el rendimiento.

#### Un proceso incremental para la optimización

En general, puedes seguir un proceso de siete pasos con un bucle de cinco pasos. Cuando hemos visto a personas tener problemas con el ajuste de rendimiento y el escalado, se debe a que comienzan por el medio, se saltan pasos o no saben en qué punto del proceso se encuentran:

> **Figura 1.13:** Un proceso incremental para la optimización y el ajuste.

Repasemos estos pasos en detalle:

1. **Determinar el objetivo / requisito:** Siempre hay margen de mejora en algún lugar de un sistema complejo. Sin un objetivo acordado al inicio del proceso, el ajuste de rendimiento puede convertirse en una tarea interminable. El objetivo puede convertirse en un blanco móvil a medida que cambian el mercado o los requisitos. Obtén el acuerdo sobre cuáles serán los requisitos de rendimiento por parte de los patrocinadores del proyecto y las partes interesadas antes de comenzar el proyecto. Un requisito de rendimiento debe ser **SMART**, lo que significa específico (*specific*), medible (*measurable*), alcanzable (*achievable*), relevante (*relevant*) y con un límite de tiempo (*time-bound*). «Hacerlo lo más rápido posible» no es muy específico, alcanzable ni delimitado en el tiempo. «1M de consultas por segundo en una CPU de 4 núcleos a 1 GHz con 3k IOPS» no es alcanzable. El requisito también debe ser relevante para tu usuario final.
   
   Este también es un buen momento para pensar en los límites de escalabilidad del sistema. Suponiendo que los datos no pueden aumentar indefinidamente para siempre, ¿cómo expirarán o se archivarán los datos a lo largo del tiempo? ¿Cuáles son los objetivos de rendimiento cuando los datos se están archivando?

2. **Recopilar datos:** Comienza recopilando datos. El conjunto de trabajo (*working set*) es el tamaño de los datos e índices de uso frecuente. ¿Cabe el conjunto de trabajo en la memoria? Veremos ejemplos de este cálculo más adelante en el libro. En general, ten en cuenta los costes de una operación en particular. Por ejemplo, si tu aplicación tiene una función de administrador que ejecuta una consulta ocasional sobre un gran conjunto de datos, es probable que los datos no se encuentren en ninguna de las muchas cachés. En el peor de los casos, la base de datos tendrá que recuperar cada documento de una ubicación de disco diferente, resultando en operaciones de I/O. Tu sistema tendrá algún límite en el ancho de banda de I/O, y este se comparte entre todas las consultas que se ejecutan al mismo tiempo.

3. **Generar hipótesis:** A continuación, genera hipótesis o posibles explicaciones para el cuello de botella actual. Por lo general, habrá más de una hipótesis posible. Es una buena idea reunir a un grupo de personas para una lluvia de ideas. Cada persona tendrá diferentes niveles de experiencia en diferentes partes del sistema. Sin embargo, todos tendrán teorías favoritas basadas en su experiencia. A veces las discusiones pueden estancarse en un área. Al principio, concéntrate en la cantidad; intenta que la gente sugiera posibles hipótesis sin juzgarlas ni analizarlas.

4. **Priorizar hipótesis:** Luego, revisa cada hipótesis e intenta priorizarlas. Toma nota de cualquier evidencia o dato que pueda respaldar una hipótesis. Nuevamente, es importante limitar el tiempo de la discusión y no dedicar demasiado tiempo a una sola hipótesis.

5. **Validar la n.º 1:** Ahora que tenemos una hipótesis número 1 o un sospechoso principal, debemos identificar una prueba que pueda demostrar o refutar la hipótesis. Por ejemplo, si creemos que una parte específica del sistema podría estar limitada por la CPU (*CPU-bound*), intenta aumentar el tamaño del servidor en el que se ejecuta.

6. **Realizar un cambio:** A continuación, realiza un cambio que debería mejorar la situación y demostrar la hipótesis. Por ejemplo, podrías aumentar el número de IOPS o reducir o aumentar la cantidad de hilos en tu aplicación. Lo ideal es realizar un cambio a la vez.

7. **Medir el efecto:** Finalmente, mide el cambio en el rendimiento. Con suerte, se tratará de una mejora. Si se cumple el requisito de rendimiento general, puedes realizar el despliegue y celebrar. Si no es así, deberás deshacer los cambios que no funcionaron, luego iterar y analizar la siguiente hipótesis y cuello de botella.

La optimización no es una tarea de una sola vez. Es un proceso estructurado e iterativo. Siguiendo los pasos en orden y evitando la tentación de saltar hacia adelante, puedes prevenir errores comunes y lograr mejoras medibles en el rendimiento del sistema.

---

### Sección 8: Resumen

Este capítulo comenzó describiendo las características de los sistemas en general y cómo pueden comportarse de maneras sorprendentes cuando los modificas. Luego examinamos los sistemas de software y los principios de rendimiento en general antes de observar los servicios de datos y MongoDB a un alto nivel. Enumeramos algunos de los posibles cuellos de botella o factores limitantes antes de analizar dos ejemplos específicos, y describimos un proceso que se puede utilizar al optimizar un sistema para el rendimiento.

También exploramos la arquitectura de MongoDB, la cual está diseñada teniendo en cuenta el rendimiento. Su modelo de documentos cierra la brecha entre las rígidas bases de datos relacionales y los simples almacenes de clave-valor, proporcionando flexibilidad sin sacrificar potencia. Analizamos componentes como el motor de almacenamiento, el optimizador de consultas y el mecanismo de replicación.

Al consolidar lo que tradicionalmente requeriría múltiples sistemas especializados, MongoDB ayuda a las organizaciones a reducir la complejidad operativa al tiempo que satisface sus diversas necesidades de datos. El enfoque no consiste en sacrificar potencia por simplicidad; se trata de hacer que las capacidades potentes sean más accesibles a través de un diseño reflexivo.

En el próximo capítulo, profundizaremos en la arquitectura de MongoDB explorando cómo aborda el diseño de esquemas y cómo puedes diseñar para lograr un rendimiento óptimo.
