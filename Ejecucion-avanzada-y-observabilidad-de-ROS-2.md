# 🧭 Ejecución avanzada y observabilidad de ROS 2

Este tema explica cómo ROS 2 atiende callbacks, organiza el tiempo, relaciona frames y permite observar y probar aplicaciones. RViz2 se usa como visualizador de datos ROS; Gazebo, URDF/Xacro, Nav2, MoveIt 2 y `ros2_control` quedan en sus repositorios de aplicación.

## 📌 Ficha rápida

| Aspecto | Descripción |
|---|---|
| Nivel | Intermedio–avanzado |
| Prerrequisitos | Fundamentos y comunicación ROS 2 |
| Client libraries | C++ y Python donde exista una capacidad equivalente |
| Excepción de API | `rclcpp_components` se explica como composición C++ |
| Alcance | Ejecución, tiempo, TF2, RViz2, diagnóstico, bags y pruebas |

## 🧭 Antes de leer

Se recomienda [Fundamentos y desarrollo](Fundamentos-y-desarrollo-con-ROS-2) y [Comunicación y configuración](Comunicacion-y-configuracion-de-aplicaciones). La concurrencia general de threads se enlaza a [Programación/C++, apartado 11](https://github.com/IvanCS-Chenfu/Programacion/wiki); aquí se explican el modelo ROS 2 y sus callbacks.

## 📑 Índice maestro

- [1. Ejecución avanzada de nodos](#s1)

  - [1.1. Executors y callback groups](#s11)

  - [1.2. Lifecycle nodes](#s12)

  - [1.3. Components y composición](#s13)

  - [1.4. Intra-process communication](#s14)

- [2. Tiempo en ROS 2](#s2)

  - [2.1. Relojes](#s21)

  - [2.2. Timestamps y coherencia](#s22)

  - [2.3. Tiempo simulado](#s23)

- [3. Transformaciones con TF2](#s3)

  - [3.1. Frames y árbol](#s31)

  - [3.2. Transformaciones estáticas y dinámicas](#s32)

  - [3.3. Buffer y TransformListener](#s33)

  - [3.4. Tiempo e inspección](#s34)

- [4. Visualizar datos con RViz2](#s4)

  - [4.1. Displays, topics y Fixed Frame](#s41)

  - [4.2. Visualizar TF2](#s42)

- [5. Diagnóstico y datos registrados](#s5)

  - [5.1. ros2 doctor y diagnóstico por capas](#s51)

  - [5.2. rosbag2](#s52)

  - [5.3. Reproducir e investigar un fallo](#s53)

- [6. Pruebas y propiedades avanzadas](#s6)

  - [6.1. Pruebas de paquetes, nodos y Launch](#s61)

  - [6.2. Seguridad de comunicaciones](#s62)

  - [6.3. Rendimiento y tiempo real](#s63)

- [Trabajo Final — Inspeccionar y verificar un sistema ROS 2](#trabajo-final)

## 🧠 Mapa del tema

```mermaid
flowchart LR
 A["Executors y callbacks"] --> B["Lifecycle y composición"]
 C["Reloj ROS"] --> D["Timestamps"] --> E["TF2"]
 E --> F["RViz2"]
 A --> G["Diagnóstico"]
 D --> H["rosbag2"]
 G --> I["Pruebas y propiedades"]
 H --> I
 click A "#s11" "Ejecución"
 click C "#s2" "Tiempo"
 click E "#s3" "TF2"
 click F "#s4" "RViz2"
 click G "#s51" "Diagnóstico"
 click H "#s52" "rosbag2"
 click I "#s6" "Pruebas"
```

## <a id="s1"></a>1. Ejecución avanzada de nodos

Un nodo puede crear callbacks pero necesita un executor para atenderlas. Este apartado explica scheduling de ROS 2, transiciones administradas y opciones de composición sin confundirlas con la teoría general de threads.

```mermaid
flowchart LR
 Q["Eventos disponibles"] --> E["Executor"] --> G["Callback group"] --> C["Callback ejecutada"]
 click E "#s11" "Executors"
 click G "#s11" "Callback groups"
 click C "Fundamentos-y-desarrollo-con-ROS-2#s43" "Callbacks básicas"
```

### <a id="s11"></a>1.1. Executors y callback groups

El executor selecciona y ejecuta callbacks disponibles de subscriptions, timers, services, actions y otros waitables. Un executor de un hilo atiende callbacks secuencialmente; una variante multihilo puede ejecutar callbacks en paralelo si las reglas de callback groups lo permiten y hay hilos disponibles.

Los callback groups organizan qué callbacks pueden solaparse. `MutuallyExclusive` impide solapamiento dentro del grupo; `Reentrant` permite reentrada, por lo que el código debe tolerar ejecuciones concurrentes. Esto no equivale a crear un thread por callback ni garantiza orden global. Un callback bloqueante puede impedir trabajo que comparte el hilo o grupo.

**TODO — pruebas C++ y Python:** nodo con timer y callback lenta; comparar single-threaded y multithreaded executor y registrar intervalos/orden. Enlazar a Programación/C++ apartado 11 para mutex, carrera de datos y sincronización de threads.

**Resumen:** executor decide cuándo ejecutar; callback groups limitan solapamiento; el código sigue siendo responsable de su seguridad.

| Error frecuente | Criterio de corrección |
|---|---|
| Asumir que executor multihilo vuelve thread-safe el estado compartido. | Proteger invariantes y razonar sobre callbacks que pueden solaparse. |

| Contenido relacionado | Relación |
|---|---|
| [Callbacks y timers](Fundamentos-y-desarrollo-con-ROS-2#s43) | Introduce callbacks antes de hablar del scheduling. |
| [Multithreading C++](https://github.com/IvanCS-Chenfu/Programacion/wiki) | Cubre sincronización general; este apartado cubre su interacción ROS 2. |

| Fuente | Concepto respaldado |
|---|---|
| [Executors — Jazzy](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Executors.html) | Executors y callback groups. |

### <a id="s12"></a>1.2. Lifecycle nodes

Un lifecycle node expone estados y transiciones controladas para configurar, activar, desactivar, limpiar o apagar recursos. El ciclo administrado permite que un sistema externo coordine cuándo una instancia está preparada para operar; no reemplaza el ciclo de vida ordinario del proceso.

Las callbacks de transición deben reportar resultados coherentes. Por ejemplo, activar un nodo no debería declararse exitoso si sus recursos necesarios no quedaron listos. La disponibilidad de interfaces y APIs depende de la client library; la implementación se validará para Jazzy antes de cerrar cualquier ejemplo.

**TODO — práctica C++/Python:** recorrer estados con CLI y comprobar efectos visibles; incluir una transición rechazada y explicar el estado resultante.

**Resumen:** lifecycle hace explícito el estado operativo y sus transiciones.

| Error frecuente | Criterio de corrección |
|---|---|
| Suponer que `active` equivale a proceso sano. | Verificar recursos y callbacks además del estado. |

| Contenido relacionado | Relación |
|---|---|
| [Executors](#s11) | Transiciones y callbacks se atienden dentro de ejecución ROS 2. |

| Fuente | Concepto respaldado |
|---|---|
| [Managed Nodes demo](https://docs.ros.org/en/jazzy/Tutorials/Demos/Managed-Nodes.html) | Estados y transiciones de lifecycle. |

### <a id="s13"></a>1.3. Components y composición

La composición carga varios nodos en un mismo proceso mediante componentes, lo que puede reducir procesos y habilitar caminos intra-process. El contenedor administra carga y descarga; las aplicaciones pueden elegir composición en runtime o composición estática según el diseño.

La guía de composición de Jazzy se centra en `rclcpp::Node` y `rclcpp_components`; por eso se explica como capacidad específica de C++ en esta planificación. No se inventa una equivalencia Python. Compartir proceso también amplía el impacto de fallos: aislamiento y rendimiento deben evaluarse para el caso real.

**TODO — prueba C++:** empaquetar dos componentes, cargarlos en un container y comparar lista de procesos con ejecución separada. Mostrar qué parte es una decisión de despliegue.

**Resumen:** composición cambia cómo se agrupan nodos en procesos, no su papel en el ROS Graph.

| Error frecuente | Criterio de corrección |
|---|---|
| Creer que un contenedor de componentes fusiona los nodos en uno. | Inspeccionar nodos y proceso por separado. |

| Contenido relacionado | Relación |
|---|---|
| [Nodos y ROS Graph](Fundamentos-y-desarrollo-con-ROS-2#s12) | Diferencia nodos funcionales de procesos. |

| Fuente | Concepto respaldado |
|---|---|
| [Composition — Jazzy](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Composition.html) | Containers y nodos componibles C++. |

### <a id="s14"></a>1.4. Intra-process communication

La comunicación intra-process ocurre entre nodos del mismo proceso y puede evitar trabajo de transporte/copia en ciertos caminos y tipos. Su coste depende del caso, de QoS, ownership, implementación y composición; no se debe prometer una mejora sin medirla.

En C++, opciones de composición y comunicación intra-process pueden reducir copias bajo condiciones concretas. Python comparte el concepto de proceso, pero no se presenta como API equivalente a `rclcpp` loaned/intra-process.

**TODO — medición:** comparar un escenario simple con y sin composición/intra-process en C++, documentando payload y método. Medir una alternativa Python solo si la prueba y la ruta de datos son comparables.

**Resumen:** intra-process es una optimización posible, no un requisito general ni garantía automática.

| Error frecuente | Criterio de corrección |
|---|---|
| Concluir que composición siempre mejora rendimiento. | Medir latencia, copias, carga y memoria bajo condiciones declaradas. |

| Contenido relacionado | Relación |
|---|---|
| [Components](#s13) | Composición permite compartir proceso. |

| Fuente | Concepto respaldado |
|---|---|
| [Composition — Jazzy](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Composition.html) | Formas de composición y ejecución intra-process. |

## <a id="s2"></a>2. Tiempo en ROS 2

Timestamps, timers y TF2 solo son interpretables si se entiende de qué reloj provienen. ROS 2 puede usar tiempo de sistema, steady time o ROS time; las APIs y la configuración deben mantener coherencia.

```mermaid
flowchart LR
 A["Fuente de reloj"] --> B["Timestamp / timer"] --> C["Datos y TF2"]
 D["use_sim_time"] --> A
 click A "#s21" "Relojes"
 click B "#s22" "Timestamps"
 click D "#s23" "Tiempo ROS"
```

### <a id="s21"></a>2.1. Reloj del sistema, steady time y reloj ROS

El reloj de sistema representa hora civil y puede ajustarse. Un reloj monotónico/steady sirve para medir intervalos sin retrocesos causados por cambios de hora. ROS time permite que una aplicación use tiempo de sistema o una fuente ROS `/clock`, según configuración.

No se deben restar timestamps de bases distintas sin conversión ni comparar una marca ROS con un intervalo monotónico como si fueran lo mismo. APIs C++ y Python ofrecen conceptos equivalentes con nombres propios.

**TODO — prueba C++/Python:** registrar timestamp ROS y duración steady para el mismo evento, etiquetar cada valor y mostrar una comparación válida y otra no válida.

**Resumen:** timestamp con significado compartido y reloj para medir duración responden preguntas diferentes.

| Error frecuente | Criterio de corrección |
|---|---|
| Usar hora civil para medir intervalos sensibles a ajustes. | Usar reloj monotónico para duración cuando corresponda. |

| Contenido relacionado | Relación |
|---|---|
| [QoS temporal](Comunicacion-y-configuracion-de-aplicaciones#s33) | Policies temporales deben interpretarse con su reloj/contexto. |

| Fuente | Concepto respaldado |
|---|---|
| [Clock and Time — Jazzy](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Clock-Time.html) | Relojes y ROS time. |

### <a id="s22"></a>2.2. Timestamps y coherencia de mensajes

Un timestamp de mensaje indica el tiempo asociado al dato según el contrato de esa interfaz. Para interpretar edad, ordenar o sincronizar mensajes, emisor y receptor deben usar una base temporal compatible. Una marca ausente, cero o incoherente necesita semántica definida por la aplicación.

Timestamps no garantizan que la medición se haya tomado exactamente en ese instante ni corrigen jitter del sensor. Un consumidor debe documentar si usa tiempo de adquisición, publicación o recepción.

**TODO — experimento dual:** enviar mensajes con header timestamp desde C++/Python y calcular edad bajo reloj común; probar valor incorrecto y explicar la alerta resultante.

**Resumen:** el significado temporal forma parte del contrato de datos.

| Error frecuente | Criterio de corrección |
|---|---|
| Comparar header stamp con reloj de otro dominio. | Confirmar fuente de reloj y significado de cada marca. |

| Contenido relacionado | Relación |
|---|---|
| [TF2 lookup temporal](#s34) | Transformaciones se consultan en un tiempo. |

| Fuente | Concepto respaldado |
|---|---|
| [Clock and Time](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Clock-Time.html) | Timestamp y ROS time. |

### <a id="s23"></a>2.3. Tiempo simulado y use_sim_time

Con ROS time, nodos configurados para `use_sim_time` pueden seguir mensajes `/clock` en vez del reloj de sistema. Esto permite avanzar, pausar o repetir tiempo según la fuente. Si no llega reloj, una aplicación puede observar tiempo sin avanzar o comportamiento distinto del esperado.

Este apartado explica el contrato ROS general; Gazebo documenta quién publica `/clock` y cómo configurarlo en una simulación. No se mezclan las instrucciones específicas de puente ni el ciclo de mundos.

**TODO — prueba:** configurar dos nodos C++/Python con y sin `use_sim_time`, publicar/controlar `/clock` de forma reproducible y comparar timer/timestamps; la integración Gazebo se enlazará a su wiki.

**Resumen:** todos los nodos que comparan tiempo deben compartir fuente y política coherentes.

| Error frecuente | Criterio de corrección |
|---|---|
| Unos nodos usan ROS time y otros sistema sin advertirlo. | Inspeccionar parámetro y fuente de reloj de cada proceso. |

| Contenido relacionado | Relación |
|---|---|
| [Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki) | Documentará el origen `/clock` de la simulación. |

| Fuente | Concepto respaldado |
|---|---|
| [Clock and Time](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Clock-Time.html) | ROS time y configuración de reloj. |

## <a id="s3"></a>3. Transformaciones con TF2

TF2 mantiene relaciones entre frames con tiempo asociado. Permite preguntar cómo expresar datos de un frame en otro; no define por sí mismo la geometría física correcta del robot.

```mermaid
flowchart LR
 A["Broadcaster"] --> B["Buffer / árbol temporal"] --> C["Listener: lookup"]
 D["Frames + timestamp"] --> B
 click A "#s32" "Publicación"
 click B "#s31" "Árbol"
 click C "#s33" "Consulta"
 click D "#s34" "Tiempo"
```

### <a id="s31"></a>3.1. Frames y árbol

Un frame nombra un sistema de coordenadas. Una transformación expresa pose relativa entre un frame padre y otro hijo. TF2 organiza relaciones como árbol: un hijo tiene un padre en esa estructura y la conectividad debe ser coherente para resolver caminos.

Una transformación tiene dirección y convención; el orden de frames importa. El árbol no es una colección de nombres decorativos y publicar dos autoridades para el mismo child frame puede generar ambigüedad.

**TODO — diagrama:** representar tres frames y una consulta encadenada; se acompañará de publisher C++/Python que publique transformaciones estáticas.

**Resumen:** frames dan referencia; transformaciones conectan coordenadas con dirección explícita.

| Error frecuente | Criterio de corrección |
|---|---|
| Invertir parent/child al publicar transformación. | Comprobar qué coordenadas se transforman y verificar en RViz2. |

| Contenido relacionado | Relación |
|---|---|
| [Tipos de mensaje](Fundamentos-y-desarrollo-con-ROS-2#s51) | `TransformStamped` expresa una relación temporal entre frames. |

| Fuente | Concepto respaldado |
|---|---|
| [tf2 — Jazzy](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Tf2/Tf2-Main.html) | Frames y biblioteca tf2. |

### <a id="s32"></a>3.2. Transformaciones estáticas y dinámicas

Una transformación estática describe una relación fija; una dinámica se actualiza con el movimiento o estado del sistema. El broadcaster publica parent, child, traslación, rotación y timestamp según la semántica del frame.

La elección no es solo optimización. Marcar dinámica una relación fija crea tráfico innecesario; marcar estática una relación cambiante hace que consumidores interpreten datos incorrectos.

**TODO — práctica C++/Python:** publicar un transform fijo y uno actualizado, con dos broadcasters y pruebas de actualización desde un listener.

**Resumen:** el tipo de broadcaster debe reflejar si la relación varía.

| Error frecuente | Criterio de corrección |
|---|---|
| Publicar el mismo child frame desde dos autoridades. | Mantener una fuente autoritativa por relación. |

| Contenido relacionado | Relación |
|---|---|
| [Frames](#s31) y [listener](#s33) | Publicación solo tiene sentido con árbol y consumidores. |

| Fuente | Concepto respaldado |
|---|---|
| [Writing a broadcaster — Jazzy](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Tf2/Writing-A-Tf2-Broadcaster-Cpp.html) | Publicación dinámica; tutorial tf2 incluye static transforms. |

### <a id="s33"></a>3.3. Buffer y TransformListener

El buffer almacena transformaciones recibidas con tiempo; el listener alimenta ese buffer desde el sistema ROS. Un lookup solicita transformar entre source y target en un instante determinado. La consulta puede fallar si falta conectividad, datos o cobertura temporal.

Una consulta a “tiempo más reciente” no es equivalente a una consulta histórica precisa. El timeout acota cuánto esperar a que llegue información, pero no crea una transformación ausente.

**TODO — código C++/Python:** listener que haga lookup entre dos frames; pruebas de éxito, frame desconocido y timestamp fuera del historial.

**Resumen:** buffer conserva información temporal; listener la obtiene; lookup puede fallar por disponibilidad o tiempo.

| Error frecuente | Criterio de corrección |
|---|---|
| Usar timeout mayor como solución permanente a un frame nunca publicado. | Inspeccionar árbol, autoridad y datos disponibles. |

| Contenido relacionado | Relación |
|---|---|
| [Tiempo](#s2) | Lookup se refiere a un instante y una fuente temporal. |

| Fuente | Concepto respaldado |
|---|---|
| [Writing a listener — Jazzy](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Tf2/Writing-A-Tf2-Listener-Cpp.html) | Buffer, listener y lookup. |

### <a id="s34"></a>3.4. Tiempo e inspección de TF2

TF2 permite inspeccionar frame graph y transforms, pero sus herramientas muestran información disponible, no certifican que la convención sea correcta para una aplicación. Extrapolation suele indicar que se pidió un tiempo fuera del intervalo almacenado.

Para diagnosticar: verificar spelling y mayúsculas de frames, autoridad de publicación, reloj/timestamp, conectividad y si se solicita el frame esperado. RViz2 aporta una comprobación espacial adicional cuando se configura su Fixed Frame.

**TODO — playbook:** reproducir frame desconocido, autoridad duplicada y extrapolation con C++/Python; capturar CLI TF2 y RViz2 y asociar cada síntoma a una causa.

**Resumen:** verificar frames, tiempo y autoridad en ese orden.

| Error frecuente | Criterio de corrección |
|---|---|
| Ocultar extrapolation aumentando waits sin revisar reloj. | Comparar timestamps del broadcaster, listener y consulta. |

| Contenido relacionado | Relación |
|---|---|
| [RViz2](#s4) | Visualiza frames y datos en un marco de referencia. |

| Fuente | Concepto respaldado |
|---|---|
| [tf2 tutorials](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Tf2/Tf2-Main.html) | APIs de inspección y consultas. |

## <a id="s4"></a>4. Visualizar datos con RViz2

RViz2 es una herramienta para visualizar mensajes y datos espaciales ROS. No es un simulador de física ni reemplaza Gazebo. Un display depende del tipo de dato, topic disponible y frame de referencia.

### <a id="s41"></a>4.1. Displays, topics y Fixed Frame

Un display representa una clase de mensaje o elemento de visualización. Para recibir datos debe apuntar al topic adecuado. `Fixed Frame` define el marco respecto al que la escena se presenta; si el frame no existe o no está conectado, los datos pueden no mostrarse correctamente.

**TODO — demostración C++/Python:** publicar mensajes visualizables estándar desde ambos lenguajes y configurar el display; cambiar topic y Fixed Frame para enseñar causas de vista vacía.

**Resumen:** revisar display, topic, tipo y frame de forma separada.

| Error frecuente | Criterio de corrección |
|---|---|
| El display está añadido, por tanto el topic existe. | Consultar publishers y tipo con CLI. |

| Contenido relacionado | Relación |
|---|---|
| [Topics](Comunicacion-y-configuracion-de-aplicaciones#s2) | Los displays consumen datos ROS. |

| Fuente | Concepto respaldado |
|---|---|
| [RViz user guide](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/RViz/RViz-Main.html) | Displays, configuración y Fixed Frame. |

### <a id="s42"></a>4.2. Visualizar TF2

RViz2 puede visualizar frames y relaciones TF. La visualización ayuda a encontrar nombres inesperados, relaciones desconectadas y transformaciones cuyo sentido parece invertido. No demuestra que una descripción de robot o calibración sea físicamente correcta.

Este repositorio explica la lectura de frames y visualización; cargar y construir modelos URDF/Xacro se enlaza al repositorio de Modelado 3D y la simulación a Gazebo.

**TODO — figura/vídeo:** mostrar el árbol de 3.1 en RViz2 con transforms C++ y Python y comparar cambio estático/dinámico.

**Resumen:** RViz2 facilita inspección espacial, pero juicio físico requiere validar datos y convenciones.

| Error frecuente | Criterio de corrección |
|---|---|
| Una vista plausible prueba que la transformación es correcta. | Contrastar coordenadas, sentido y unidades con el contrato. |

| Contenido relacionado | Relación |
|---|---|
| [TF2](#s3) | Explica datos que se están visualizando. |
| [Modelado 3D](https://github.com/IvanCS-Chenfu/Modelado-3D/wiki) | Modelos de robot quedan fuera de esta guía. |

| Fuente | Concepto respaldado |
|---|---|
| [RViz tutorials](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/RViz/RViz-Main.html) | Visualización de mensajes y frames. |

## <a id="s5"></a>5. Diagnóstico y datos registrados

El diagnóstico empieza por observar capas y formular hipótesis. rosbag2 permite conservar mensajes para revisar una ejecución, pero reproducir mensajes no reproduce automáticamente el estado interno ni todas las condiciones temporales del sistema.

### <a id="s51"></a>5.1. ros2 doctor y diagnóstico por capas

`ros2 doctor` recopila información sobre entorno y configuración ROS para detectar ciertos problemas. Se combina con `ros2 node/topic/service/action`, logs, dominio y QoS. Ninguna herramienta conoce por sí sola el significado de la aplicación.

Un orden práctico es verificar entorno activo, discovery/dominio, entidades y tipos, QoS, frecuencia y finalmente lógica del nodo. Mantener el orden evita cambiar código cuando la causa es un overlay incorrecto.

**TODO — playbook C++/Python:** introducir entorno no activado, dominio distinto, tipo/QoS incompatibles y callback que no procesa; ejecutar los comandos adecuados y registrar evidencia.

**Resumen:** diagnóstico útil relaciona síntoma, evidencia y una causa comprobable.

| Error frecuente | Criterio de corrección |
|---|---|
| Tratar `ros2 doctor` como una certificación de que el sistema está sano. | Usarlo como una herramienta entre otras y revisar el comportamiento real. |

| Contenido relacionado | Relación |
|---|---|
| [Discovery](Fundamentos-y-desarrollo-con-ROS-2#s13) | Primer nivel cuando nodos no se ven. |
| [QoS](Comunicacion-y-configuracion-de-aplicaciones#s3) | Revisar después de endpoints y tipos. |

| Fuente | Concepto respaldado |
|---|---|
| [Using ros2doctor](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Using-ros2doctor.html) | Información y uso de diagnóstico CLI. |

### <a id="s52"></a>5.2. rosbag2

rosbag2 puede grabar mensajes de topics y reproducirlos posteriormente. Un bag conserva datos y metadatos asociados a la grabación; la selección de topics, almacenamiento, QoS y timestamps afecta el resultado.

Reproducir un bag puede alimentar subscribers como si los datos llegaran de nuevo, pero no repone automáticamente services, actions, estado de procesos ni condiciones del hardware. Para una reproducción útil se documentan configuración y fuente temporal.

**TODO — práctica:** grabar topics publicados por nodos C++/Python, consultar metadatos y reproducir; comparar dato en vivo con bag.

**Resumen:** rosbag2 conserva y reproduce flujos de mensajes; no es una instantánea completa del sistema.

| Error frecuente | Criterio de corrección |
|---|---|
| Suponer que grabar un topic registra todo lo necesario para repetir el sistema. | Registrar también configuración, versión, procesos y condiciones relevantes. |

| Contenido relacionado | Relación |
|---|---|
| [Topics](Comunicacion-y-configuracion-de-aplicaciones#s2) | Los bags registran flujos de topics. |

| Fuente | Concepto respaldado |
|---|---|
| [Recording and playing back data](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Recording-And-Playing-Back-Data.html) | Grabación y reproducción con rosbag2. |

### <a id="s53"></a>5.3. Reproducir e investigar un fallo

Un fallo reproducible necesita evidencia suficiente: versión y entorno, comandos, parámetros, dominios, bag, logs y síntoma esperado/observado. Al reproducir, hay que comprobar si timestamps y frecuencia corresponden con la ejecución original.

Los fallos de concurrencia pueden depender del scheduling; el mismo bag no reproduce necesariamente el mismo interleaving de callbacks. Una conclusión debe limitarse a lo que la prueba demuestra.

**TODO — informe reproducible:** proporcionar bag, configuración y notas de una aplicación de prueba en C++/Python; introducir un fallo de tipo/configuración y documentar evidencia y límites.

**Resumen:** reproducir datos reduce incertidumbre, pero no garantiza reproducir estado o scheduling.

| Error frecuente | Criterio de corrección |
|---|---|
| Concluir que un bug desapareció porque la reproducción visual parece correcta. | Confirmar condición observada y ejecutar una prueba dirigida. |

| Contenido relacionado | Relación |
|---|---|
| [Pruebas](#s61) | Convierte observaciones en comprobaciones repetibles. |

| Fuente | Concepto respaldado |
|---|---|
| [rosbag2 documentation](https://github.com/ros2/rosbag2) | Grabación, almacenamiento y reproducción. |

## <a id="s6"></a>6. Pruebas y propiedades avanzadas

Las pruebas permiten verificar comportamientos de nodos y paquetes. Seguridad y tiempo real son temas de diseño de plataforma; ejemplos didácticos no sustituyen una revisión de producción ni certifican requisitos industriales.

### <a id="s61"></a>6.1. Pruebas de paquetes, nodos y Launch

Las pruebas unitarias comprueban unidades aisladas; pruebas de integración observan comunicación o coordinación de componentes. C++ suele usar herramientas como `ament_cmake_gtest`; Python, `ament_python` y pytest/unittest dentro del flujo ament. Launch testing puede comprobar un sistema arrancado bajo una configuración.

Una buena prueba comprueba comportamiento observable y limpia recursos. Para que el caso sea portable, evitar dependencia de hardware o red externa cuando una prueba controlada basta.

**TODO — pruebas duales:** probar función de lógica y comunicación de nodo en C++ y Python, más una integración de Launch que compruebe presencia de endpoints.

**Resumen:** unit, integration y launch testing cubren escalas distintas.

| Error frecuente | Criterio de corrección |
|---|---|
| Una prueba pasa porque solo comprueba que proceso arrancó. | Afirmar una condición de comportamiento concreta. |

| Contenido relacionado | Relación |
|---|---|
| [C++: pruebas](https://github.com/IvanCS-Chenfu/Programacion/wiki) | Fundamentos de herramientas de test general. |
| [Launch](Comunicacion-y-configuracion-de-aplicaciones#s8) | Configuración que puede someterse a integración. |

| Fuente | Concepto respaldado |
|---|---|
| [Testing — ROS 2 Jazzy](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Testing/Testing-Main.html) | Frameworks y pruebas de paquetes ROS 2. |

### <a id="s62"></a>6.2. Seguridad de comunicaciones

ROS 2 puede usar mecanismos de seguridad basados en DDS/SROS 2 para identidad, permisos y protección de comunicaciones. Requiere diseñar y distribuir credenciales/policies; no se activa por tener ROS 2 instalado. El alcance real depende de RMW y middleware configurados.

Una demostración local solo debería afirmar qué participantes se autentican y qué accesos se permiten en el escenario probado. No demuestra una auditoría, confidencialidad de todo el host ni seguridad de una aplicación completa.

**TODO — demostración si el entorno lo permite:** configurar dos enclaves y una regla de acceso permitido/denegado; registrar RMW, archivos usados y límites. No presentar resultado hasta ejecutarlo.

**Resumen:** seguridad es una configuración explícita de confianza, permisos y transporte.

| Error frecuente | Criterio de corrección |
|---|---|
| Asumir que dominios ROS aíslan por seguridad. | Diferenciar organización/discovery de autenticación y permisos. |

| Contenido relacionado | Relación |
|---|---|
| [RMW y middleware](Fundamentos-y-desarrollo-con-ROS-2#s14) | La implementación de transporte importa para seguridad. |

| Fuente | Concepto respaldado |
|---|---|
| [ROS 2 security](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Security.html) | Arquitectura y configuración de seguridad. |

### <a id="s63"></a>6.3. Rendimiento y tiempo real

Medir latencia y jitter ayuda a caracterizar una ejecución, pero no equivale a una garantía de tiempo real. El comportamiento depende de executor, middleware, sistema operativo, carga, memoria, prioridad y hardware. Jazzy instalado como bundle de escritorio no se debe presentar automáticamente como plataforma hard real-time.

QoS deadline, frecuencia de timer y pruebas de latencia describen aspectos observables. Para reclamar garantías hacen falta requisitos, plataforma y análisis adecuados que superan una medición promedio.

**TODO — medición comparativa:** emitir mensajes C++/Python bajo carga declarada, registrar percentiles y jitter, repetir ejecuciones y anotar entorno. El objetivo es aprender a medir, no coronar un lenguaje ni certificar tiempo real.

**Resumen:** medir condiciones concretas y comunicar límites; no confundir promedio con peor caso garantizado.

| Error frecuente | Criterio de corrección |
|---|---|
| Reportar el promedio como garantía de deadline. | Informar distribución, condiciones, pérdidas y límites de muestra. |

| Contenido relacionado | Relación |
|---|---|
| [QoS temporal](Comunicacion-y-configuracion-de-aplicaciones#s33) | Define parte de las expectativas temporales de comunicación. |
| [Executors](#s11) | El scheduling es una fuente de latencia. |

| Fuente | Concepto respaldado |
|---|---|
| [ROS 2 real-time programming](https://docs.ros.org/en/jazzy/Tutorials/Demos/Real-Time-Programming.html) | Consideraciones y demos de tiempo real. |

## <a id="trabajo-final"></a>Trabajo Final — Inspeccionar y verificar un sistema ROS 2

El diseño integrador contiene nodos C++ y Python, un flujo de mensajes y transformaciones TF2. La aplicación se configura con los mecanismos del Tema 2, se visualiza en RViz2, se registra con rosbag2 y se comprueba mediante pruebas y un diagnóstico reproducible. No necesita Gazebo ni paquetes de navegación/control.

**TODO — código:** paquetes y pruebas unitarias/integración en ambos lenguajes; probar casos cruzados y una consulta TF2. **TODO — recursos:** diagrama de nodos, tiempos y frames; bag reproducible y checklist de diagnóstico. **TODO — vídeo:** arrancar, visualizar e investigar un fallo controlado; grabación a cargo del usuario.

## ➡️ Vuelve a Home

[Home de la wiki ROS 2](Home)
