# Parte 5: Infraestructura, Monitorización y Diagnóstico de Rendimiento

## Capítulo 15: Depuración de Problemas de Rendimiento

Los problemas de rendimiento en bases de datos pueden desafiar incluso a los desarrolladores y administradores más experimentados. A menudo surgen de forma inesperada, causando lentitud en las aplicaciones, quejas de usuarios e incluso caídas del servicio. El recordado experto en MongoDB, William Zola, identificó tres razones fundamentales detrás del bajo rendimiento en MongoDB:

1. **Operaciones intrínsecamente lentas:** Consultas que consumen recursos masivos por su propia naturaleza (como escaneos completos de colección o agregaciones sin índices).
2. **Operaciones bloqueadas:** Procesos que esperan a que finalicen otras operaciones lentas o a que se liberen recursos y bloqueos.
3. **Recursos de hardware insuficientes o mal configurados:** Infraestructura que carece de la capacidad de cómputo, memoria o I/O necesaria para soportar la carga de trabajo.

Aunque MongoDB ha evolucionado notablemente desde que Zola formuló estos principios, siguen siendo extraordinariamente vigentes. La gran mayoría de los problemas de rendimiento pueden rastrearse hasta una de estas tres causas raíz, teniendo frecuentemente un diseño de esquema deficiente como factor subyacente.

En este capítulo aprenderás a:

- Identificar los síntomas de diferentes tipos de problemas de rendimiento
- Diagnosticar las causas raíz utilizando las herramientas de monitorización y observabilidad de MongoDB
- Implementar soluciones específicas para resolver cuellos de botella
- Establecer medidas preventivas para evitar que problemas similares se repitan en el futuro

---

### Sección 1: Identificación de operaciones intrínsecamente lentas

Las operaciones intrínsecamente lentas son aquellas que exigen un trabajo computacional o de I/O masivo a MongoDB:

- **Escaneos de colección (`COLLSCAN`):** Consultas sin índices adecuados que obligan a leer cada documento del disco.
- **Ratios desfavorables de precisión de consulta (*Query Targeting*):** Consultas que examinan miles o millones de documentos para devolver unos pocos.
- **Pipelines de agregación complejos:** Etapas sin índices, ordenaciones en memoria que desbordan a disco o transformaciones pesadas.
- **Conjuntos de resultados excesivamente grandes:** Consultas que devuelven volúmenes masivos de datos sin paginación ni proyecciones.
- **Construcción de índices no planificada:** Creación de índices pesados durante horas pico de tráfico.

#### Caso de estudio: Solución de problemas de rendimiento del clúster con Atlas

MongoDB Atlas utiliza clústeres internos para monitorizar los despliegues de los clientes. Con el rápido crecimiento de la plataforma, el clúster central de telemetría comenzó a mostrar signos de saturación:
- La CPU normalizada del sistema en el shard 0 aumentó del 45-55% al **70%**.
- Los ratios de *Query Targeting* comenzaron a elevarse sustancialmente.
- La latencia promedio subió y las operaciones pasaron de 21.000 a más de **30.000 operaciones por segundo** en cinco meses.

> **Figura 15.1:** Panel de hardware del clúster que muestra la CPU del sistema, CPU normalizada e IOPS de disco.

##### Diagnóstico de la causa

Se inició una investigación utilizando las herramientas de monitorización de Atlas. Se detectaron picos en `opcounters` cuando el nodo actuaba como primario y un pico pronunciado en *Query Targeting* a finales de marzo.

> **Figura 15.2:** Panel de estado del clúster que muestra Opcounters, tiempos de ejecución de operaciones y Query Targeting.

##### Identificación de la causa raíz

1. **Atlas Performance Advisor:** Recomendó 19 índices potenciales, confirmando la existencia de consultas subóptimas.
2. **Query Insights y Query Profiler:** Revelaron que ciertas consultas alcanzaban tiempos de ejecución de hasta **8 segundos**.
3. **Correlación de logs:** Durante periodos de 20.000 operaciones por segundo, se registraban unas 13.000 consultas lentas diarias. La forma de consulta lenta más repetida (9.000 veces al día) correspondía a una nueva funcionalidad desplegada sin índice:

```json
{ 
  "find": "db.collection_g", 
  "filter": { 
    "attribute1_Id": { "$oid": "621094e7bdbed43d3f408384" }, 
    "attribute1_Name": "aws-use1-1-v2-1", 
    "attribute2_Id": { "$oid": "65bd5e7ccff98a5722037dc6" } 
  }, 
  "limit": 1 
} 
"planSummary": "COLLSCAN",
"planningTimeMicros": 259,
"keysExamined": 0,
"docsExamined": 34436,
"nreturned": 1,
"durationMillis": 103,
"cpuNanos": 10987385
```

La consulta escaneaba más de 34.000 documentos (`docsExamined: 34436`) para devolver solo 1 (`nreturned: 1`).

> **Figura 15.3:** Panel de Query Insights del clúster que muestra consultas lentas por espacio de nombres.

##### Implementación de la solución

1. **Creación del índice compuesto adecuado:** Programado en horario de bajo tráfico.
2. **Eliminación de índices redundantes:** Se ocultaron e investigaron 9 índices que eran prefijos de otros índices compuestos antes de eliminarlos definitivamente, mejorando el rendimiento de escritura.
3. **Configuración de alertas preventivas:** Se configuró una alerta de *Query Targeting* en Atlas para detectar desbalances tempranos en futuras consultas.

> **Figura 15.4:** Creación de una nueva alerta para detectar consultas lentas por ratio de Query Targeting.

##### Resultados y aprendizajes

- La degradación suele coincidir con nuevos despliegues de código o cambios en los patrones de uso.
- Correlacionar métricas de CPU con los logs y el Query Profiler permite aislar la causa raíz con exactitud.
- Crear índices específicos y eliminar índices redundantes estabiliza el clúster y reduce costes operativos al permitir reducir el nivel de instancia (*tier*).

---

#### Caso de estudio: Consulta de administración inesperada que causa un escaneo de colección

Un cliente con un despliegue autogestionado experimentó una repentina subida masiva de latencia que degradó todo el sistema.

##### Diagnóstico de la causa

El soporte de MongoDB solicitó al cliente ejecutar `currentOp` para identificar operaciones activas de más de 10 segundos:

```javascript
db.currentOp({"secs_running":{ $gte: 10}}).inprog
```

Salida capturada:

```json
[ 
  { 
    type: 'op', 
    opid: 201, 
    host: 'somewhere.net:27017', 
    connectionId: 1063017, 
    client: '555.111.222.333:47140', 
    currentOpTime: '2024-12-31T00:29:08.230+00:00', 
    threaded: true, 
    secs_running: Long('5410'), 
    microsecs_running: Long('5410001296'), 
    op: 'command', 
    ns: 'admin.$cmd', 
    command: { /* Redacted */ }, 
    "planSummary": "COLLSCAN", 
    numYields: 0, 
    locks: {}, 
  } 
]
```

La consulta llevaba ejecutándose más de **90 minutos** (`secs_running: 5410`). Había sido ejecutada de forma ad-hoc por un administrador y realizaba un `COLLSCAN` masivo que expulsó todos los datos calientes de la caché de WiredTiger.

##### Implementación de la solución

Se procedió a cancelar la operación de inmediato con `killOp`:

```javascript
db.killOp(201)
```

Tras 2-3 minutos necesarios para que el conjunto de trabajo (*working set*) volviera a cargarse desde disco a la memoria RAM, el rendimiento se normalizó por completo.

> [!CAUTION]
> **Gobernanza de consultas ad-hoc:**
> Nunca ejecutes consultas ad-hoc no indexadas en el nodo primario de producción. Dirige las consultas exploratorias hacia nodos secundarios o réplicas dedicadas a analítica.

---

### Sección 2: Gestión de operaciones bloqueadas

Las operaciones bloqueadas se producen cuando una consulta o transacción no puede avanzar porque compite por bloqueos exclusivos (como en la creación de índices o modificaciones estructurales), sufre por saturación del pool de conexiones o experimenta fugas de recursos como cursores abiertos.

#### Caso de estudio: Investigación de fuga de cursores (Cursor Leak)

Un cliente detectó una ralentización progresiva y un incremento alarmante de cursores abiertos en Atlas, superando los **600.000 cursores activos**.

##### Diagnóstico y causa raíz

Al auditar los logs con comandos `grep`:

```bash
grep 'aCollection' mongodb.log* | grep -v 'getMore' | wc -l 
122784 
grep 'aCollection' mongodb.log* | grep '"cursorExhausted":true' | wc -l 
46954
```

Se comprobó que de 122.784 cursores creados, solo 46.954 (el 38%) se cerraban o agotaban correctamente.

La causa raíz era un error en el código de la aplicación: cuando las consultas comenzaron a devolver más de 101 documentos (el tamaño predeterminado del primer lote), la aplicación leía solo una parte de los resultados sin iterar hasta el final ni llamar a `cursor.close()`, dejando las sesiones y los cursores abiertos consumiendo memoria hasta alcanzar el tiempo límite de inactividad (10 minutos).

##### Solución

El equipo de desarrollo corrigió la aplicación para asegurar el cierre explícito de cursores mediante bloques *try-finally* y consumo completo de lotes. Tras el despliegue del parche, el número de cursores abiertos se redujo a un valor estable de ~100 y la métrica `cursor.lifespan.greaterThanOrEqual10Minutes` bajó a 0.

---

#### Caso de uso: Ráfaga de consultas mal optimizadas

Un cliente experimentó un pico de CPU al **100%** e I/O de lectura en caché de más de **3,7 GB/s** debido a consultas que escaneaban rangos de fechas de 6 meses sin índices adecuados:

> **Figura 15.5:** Actividad de caché y utilización de CPU del usuario durante el incidente.

> **Figura 15.6:** Query Profiler mostrando una cantidad masiva de documentos examinados.

En el profiler se observaba:

```json
"replanReason": "cached plan was less efficient than expected: expected trial execution to take 2 works but it took at least 20 works"
```

> **Figura 15.7:** Recomendaciones del Performance Advisor para la creación de un nuevo índice compuesto.

##### Solución

Se creó el índice compuesto recomendado por el Performance Advisor y se acotó el rango de fechas en la lógica de la aplicación, restaurando la velocidad de respuesta normal.

---

### Sección 3: Abordar las limitaciones de recursos de hardware

Cuando el esquema y los índices están optimizados, el hardware subyacente define el límite máximo de rendimiento.

#### Caso de estudio: Optimización de recursos del clúster en Atlas

En un clúster particionado, se detectó que el **shard-0** mantenía una utilización de CPU y una tasa de IOPS de escritura muy superior al resto de los shards:

> **Figura 15.8:** Gráfico que muestra la CPU de proceso no normalizada en los primarios de cada shard.

> **Figura 15.9:** Gráfico que muestra el histórico anual de IOPS de escritura en shard-0.

##### Diagnóstico y solución

La causa radicaba en que shard-0 era el *primary shard* de la base de datos, albergando por defecto todas las colecciones no particionadas (143 de las 163 colecciones de la base de datos).

Comprobación en `mongosh`:

```javascript
// List unsharded collections 
db.getCollectionNames().forEach(collectionName => { 
  if (!db[collectionName].stats().sharded) { 
    print(collectionName); 
  } 
}); 

// List sharded collections 
db.getCollectionNames().forEach(collectionName => { 
  if (db[collectionName].stats().sharded) { 
    print(collectionName); 
  } 
});
```

> **Figura 15.10:** Panel en tiempo real que muestra el nivel de actividad (*hotness*) de las colecciones.

> **Figura 15.11:** Gráfico de operaciones por segundo y latencia media en las últimas 24 horas.

La solución consistió en reubicar las colecciones no particionadas más calientes desde shard-0 hacia otros shards mediante el comando `moveCollection`:

```javascript
db.adminCommand({ 
  moveCollection: "db.collection_b", 
  toShard: "shard-1" 
})
```

> [!NOTE]
> El comando `moveCollection` bloquea brevemente las escrituras sobre la colección durante su sección crítica (máximo 2 segundos).

---

#### Caso de uso: Diagnóstico de IOPS insuficientes en MongoDB autogestionado

En un despliegue autogestionado en la nube, el análisis de los datos de diagnóstico **FTDC** (*Full-Time Diagnostic Data Capture*) y `vmstat` mostró un **39% de `iowait`** con una demanda real de 16.600 IOPS, superando el límite aprovisionado de 15.000 IOPS tras agotarse la capacidad de ráfaga (*bursting*).

Incrementar los IOPS aprovisionados de 15.000 a 18.000 en el proveedor de nube eliminó de inmediato las pausas en la aplicación.

---

### Sección 4: Enfoque sistemático para la solución de problemas de rendimiento

Para resolver cualquier incidente de rendimiento en MongoDB de forma estructurada y reproducible, sigue este marco metodológico:

1. **Identificar síntomas y recopilar datos iniciales:** Define el momento exacto en que comenzó el problema, las operaciones/colecciones afectadas y toma métricas de referencia de CPU, IOPS y latencia.
2. **Utilizar múltiples herramientas de diagnóstico:** Combina paneles en tiempo real, Query Profiler, logs estructurados, `serverStatus`, `currentOp()` y el Performance Advisor.
3. **Categorizar el problema:** Determina si se trata de una operación intrínsecamente lenta (`COLLSCAN`), una operación bloqueada (locks, colas de conexión o fugas de cursores) o una limitación de recursos de hardware (CPU, RAM o IOPS).
4. **Determinar el alcance:** Verifica si el impacto es global o está aislado en un namespace, un nodo o un intervalo horario específico.
5. **Implementar soluciones específicas:** Agrega índices necesarios, ajusta consultas, mata procesos colgados o escala recursos de infraestructura.
6. **Verificar la solución:** Monitoriza las métricas posteriores para asegurar que el rendimiento se ha normalizado sin efectos secundarios.
7. **Documentar hallazgos y medidas preventivas:** Registra la causa raíz, la remediación aplicada y configura alertas para evitar recurrencias.

---

### Sección 5: Resumen

La resolución efectiva de problemas de rendimiento en MongoDB combina el entendimiento riguroso de los principios de William Zola con el dominio de las herramientas de diagnóstico modernas. Identificar rápidamente si un problema se debe a consultas intrínsecamente ineficientes, contención de bloqueos o límites de infraestructura permite aplicar soluciones precisas y definitivas.

A lo largo de los quince capítulos de este libro, has adquirido un conocimiento integral que abarca desde los fundamentos de la arquitectura de MongoDB y el motor WiredTiger, pasando por el diseño de esquemas, la indexación avanzada, la replicación, el sharding y la optimización de drivers y redes, hasta la observabilidad y la depuración en producción. Con estas herramientas y metodologías, estás plenamente capacitado para construir, escalar y mantener aplicaciones de MongoDB de alto rendimiento y máxima confiabilidad.
