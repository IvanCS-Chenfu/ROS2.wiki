# 📡 Comunicación y configuración de aplicaciones

Este tema enseña a conectar nodos ROS 2 y convertirlos en una aplicación configurable. Los patrones se explican con nodos C++ y Python; en pruebas cruzadas, un nodo de cada lenguaje comparte las mismas interfaces. `rqt_graph` se utiliza en los apartados donde ayuda a observar las conexiones.

## 📌 Ficha rápida

| Aspecto | Descripción |
|---|---|
| Nivel | Inicial a avanzado |
| Prerrequisito | Nodos, paquetes e interfaces ROS 2 |
| APIs | `rclcpp` y `rclpy` |
| Enfoque | Diseño de comunicación, configuración y arranque |
| No cubre | Navegación, control, simulación ni teoría general de threads |

## 🧭 Antes de leer

Se recomienda [Fundamentos y desarrollo con ROS 2](Fundamentos-y-desarrollo-con-ROS-2). La mecánica general de multithreading en C++ está en [Programación, apartado 11](https://github.com/IvanCS-Chenfu/Programacion/wiki); aquí se explican executors, callbacks y las reglas ROS 2 que interactúan con ellos.

## 📑 Índice maestro

- [1. Elegir el patrón de comunicación](#s1)

  - [1.1. Topics](#s11)

  - [1.2. Services](#s12)

  - [1.3. Actions](#s13)

  - [1.4. Comparar y decidir](#s14)

- [2. Topics y Publisher/Subscriber](#s2)

  - [2.1. Publicar y recibir mensajes](#s21)

  - [2.2. Tipos, nombres y cardinalidad](#s22)

  - [2.3. Inspeccionar el grafo de topics](#s23)

- [3. Quality of Service (QoS)](#s3)

  - [3.1. History y Depth](#s31)

  - [3.2. Reliability y Durability](#s32)

  - [3.3. Deadline, Lifespan y Liveliness](#s33)

  - [3.4. Compatibilidad y selección](#s34)

- [4. Services](#s4)

  - [4.1. Servidor y cliente](#s41)

  - [4.2. Cliente asíncrono y errores](#s42)

- [5. Actions](#s5)

  - [5.1. Goal, Feedback y Result](#s51)

  - [5.2. Servidor y cliente](#s52)

  - [5.3. Cancelación y concurrencia](#s53)

  - [5.4. Inspección y diseño](#s54)

- [6. Parámetros](#s6)

  - [6.1. Declarar, leer y tipar](#s61)

  - [6.2. Descriptores y cambios](#s62)

  - [6.3. Archivos YAML](#s63)

- [7. Namespaces y remapping](#s7)

  - [7.1. Nombres relativos y absolutos](#s71)

  - [7.2. Namespaces](#s72)

  - [7.3. Remapping](#s73)

- [8. Launch](#s8)

  - [8.1. Launch files en Python](#s81)

  - [8.2. Argumentos, parámetros y remappings](#s82)

  - [8.3. Includes, condiciones y eventos](#s83)

  - [8.4. Diagnosticar el arranque](#s84)

- [Trabajo Final — Aplicación configurable](#trabajo-final)

## 🧠 Mapa del tema

```mermaid
flowchart LR
 A["Elegir patrón"] --> B["Topics"]
 A --> C["Services"]
 A --> D["Actions"]
 B --> E["QoS"]
 B --> F["rqt_graph / CLI"]
 C --> F
 D --> F
 G["Parámetros"] --> H["Launch"]
 I["Namespaces y remapping"] --> H
 H --> J["Aplicación integrada"]
 click A "#s1" "Elección"
 click B "#s2" "Topics"
 click C "#s4" "Services"
 click D "#s5" "Actions"
 click E "#s3" "QoS"
 click G "#s6" "Parámetros"
 click I "#s7" "Nombres"
 click H "#s8" "Launch"
```

## <a id="s1"></a>1. Elegir el patrón de comunicación

Los patrones responden a preguntas distintas. El dato fluye de forma continua, una operación devuelve una respuesta, o un trabajo necesita seguimiento y cancelación. Elegir por costumbre puede crear interfaces difíciles de observar o mantener.

```mermaid
flowchart TD
 T["¿Qué necesita el intercambio?"] -->|"Muestras continuas"| A["Topic"]
 T -->|"Petición y respuesta puntual"| B["Service"]
 T -->|"Tarea prolongada y progreso"| C["Action"]
 click A "#s11" "Topics"
 click B "#s12" "Services"
 click C "#s13" "Actions"
```

### <a id="s11"></a>1.1. Topics

Un topic distribuye mensajes publicados a cero o más subscriptions. Es apropiado para flujos de datos como telemetría o estado, donde el productor no necesita esperar una respuesta individual. Los extremos no tienen que conocerse directamente, pero sí deben coincidir en nombre resuelto, tipo y QoS compatible.

**TODO — demostración C++/Python:** publicar valores periódicos con un lenguaje y recibirlos con el otro. Mostrará desacoplamiento y flujo continuo.

**Resumen:** topics representan flujos; cada mensaje no implica una contestación del consumidor.

| Error | Corrección |
|---|---|
| Usar un topic como una llamada remota que espera resultado. | Para petición/respuesta, valorar service; para progreso, action. |

| Relacionado | Relación |
|---|---|
| [Publisher/Subscriber](#s2) | Implementa el patrón. |

| Fuente | Respalda |
|---|---|
| [Topics — Jazzy](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Topics.html) | Publicación y suscripción. |

### <a id="s12"></a>1.2. Services

Un service representa una petición con una respuesta asociada. El cliente conoce el tipo de operación y envía una petición; el servidor procesa y devuelve respuesta. Encaja en consultas o comandos breves cuyo resultado final importa y cuyo feedback intermedio no es esencial.

**TODO — prueba C++/Python:** implementar consulta pequeña en ambos sentidos de lenguaje; mostrar petición, respuesta y caso de servidor ausente.

**Resumen:** service expresa una operación de petición/respuesta.

| Error | Corrección |
|---|---|
| Bloquear indefinidamente una callback esperando respuesta. | Usar la API asíncrona y mantener vivo el executor. |

| Relacionado | Relación |
|---|---|
| [Services](#s4) | Desarrolla cliente y servidor. |

| Fuente | Respalda |
|---|---|
| [Services — Jazzy](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Services.html) | Modelo de servicio. |

### <a id="s13"></a>1.3. Actions

Una action sirve para operaciones que pueden durar, publicar progreso y permitir cancelación. El cliente envía un goal; el servidor puede aceptarlo, informar feedback y finalmente reportar resultado o estado terminal. La cancelación es una solicitud que el servidor debe atender cooperativamente.

**TODO — demostración C++/Python:** acción temporal con feedback, resultado y cancelación; enseñar el ciclo observable de la meta.

**Resumen:** action agrega seguimiento y gestión de una tarea en curso.

| Error | Corrección |
|---|---|
| Tratar cancelación solicitada como cancelación inmediata garantizada. | Comprobar aceptación y respuesta del servidor. |

| Relacionado | Relación |
|---|---|
| [Actions](#s5) | Implementa el ciclo de una meta. |

| Fuente | Respalda |
|---|---|
| [Actions — Jazzy](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Actions.html) | Goals, feedback y resultados. |

### <a id="s14"></a>1.4. Comparar y decidir

Topic, service y action son contratos distintos. Topics priorizan un flujo; services, una respuesta de una operación; actions, una tarea observada a lo largo del tiempo. La clasificación depende del comportamiento que la aplicación necesita, no del tamaño del mensaje.

**TODO — reto de diseño:** clasificar seis casos y justificar mecanismo, duración, necesidad de respuesta y cancelación. No requiere código.

**Resumen:** decidir primero qué interacción necesita el sistema y luego escoger interfaz.

| Error | Corrección |
|---|---|
| Usar action para cualquier operación o service para trabajo largo. | Comparar latencia, feedback, cancelación y resultado requerido. |

| Relacionado | Relación |
|---|---|
| [Temas del ecosistema](Home) | Las aplicaciones de navegación/control usan estos contratos generales. |

| Fuente | Respalda |
|---|---|
| [ROS 2 concepts](https://docs.ros.org/en/jazzy/Concepts/Basic.html) | Distinción entre patrones básicos. |

## <a id="s2"></a>2. Topics y Publisher/Subscriber

Un publisher produce mensajes; una subscription declara interés y recibe mensajes mediante callback. El middleware conecta endpoints compatibles. En estos subapartados se usan CLI y `rqt_graph` para observar las conexiones, sin convertir la herramienta en una lección independiente.

```mermaid
flowchart LR
 P["Publisher"] --> T["Topic / tipo / QoS"] --> S["Subscription"] --> C["Callback"]
 click P "#s21" "Publisher"
 click T "#s22" "Topic y tipo"
 click S "#s21" "Subscription"
 click C "#s23" "Inspección"
```

### <a id="s21"></a>2.1. Publicar y recibir mensajes

La creación de publisher y subscription asocia un nodo con un nombre de topic, un tipo y opciones QoS. Al publicarse un mensaje, el subscriber compatible lo recibe en una callback. La callback debe procesar el dato con suficiente rapidez o delegar trabajo para no bloquear otras callbacks.

En C++ se usan tipos generados para `rclcpp`; en Python, las clases generadas se usan con `rclpy`. Los lenguajes pueden intercomunicarse porque el contrato es la interfaz ROS, no la sintaxis de la aplicación.

**TODO — código C++/Python:** cuatro cruces publisher/subscriber, incluidos C++→Python y Python→C++; usar `ros2 topic echo` y `rqt_graph` para confirmar datos y ruta.

**Resumen:** tipo, nombre, QoS y ejecución de callback intervienen en una suscripción efectiva.

| Error | Corrección |
|---|---|
| Esperar datos antes de crear o ejecutar el subscriber. | Iniciar ambos nodos y revisar nombre, tipo, dominio y QoS. |

| Relacionado | Relación |
|---|---|
| [QoS](#s3) | Participa en la compatibilidad de endpoints. |

| Fuente | Respalda |
|---|---|
| [Publisher/subscriber C++](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Cpp-Publisher-And-Subscriber.html), [Python](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html) | APIs de ambas client libraries. |

### <a id="s22"></a>2.2. Tipos, nombres y cardinalidad

El nombre resuelto identifica el topic dentro del grafo; el tipo indica la estructura del mensaje. Un topic puede tener varios publishers y subscribers. Esto no establece orden total entre publishers ni implica que cada subscriber procese todos los mensajes bajo cualquier carga o QoS.

Los nombres relativos se resuelven respecto al namespace del nodo; los absolutos comienzan en raíz. Las reglas se desarrollan en el apartado 7. La CLI permite inspeccionar tipo y endpoints, pero una vista gráfica no reemplaza esas consultas precisas.

**TODO — práctica cruzada:** dos publishers y dos subscribers con un mismo tipo, luego introducir un nombre o tipo incorrecto; observar `ros2 topic info` y `rqt_graph`.

**Resumen:** el tipo y el nombre resuelto deben coincidir; cardinalidad múltiple es válida.

| Error | Corrección |
|---|---|
| Ver el topic en lista y asumir que publisher y subscriber son compatibles. | Inspeccionar endpoints, tipos y QoS. |

| Relacionado | Relación |
|---|---|
| [Namespaces](#s7) | Afectan la resolución de nombres. |

| Fuente | Respalda |
|---|---|
| [Understanding topics — Jazzy](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Topics.html) | Endpoints y tipos de topics. |

### <a id="s23"></a>2.3. Inspeccionar el grafo de topics

`ros2 topic list`, `info`, `type`, `echo`, `hz` y `bw` responden preguntas diferentes: qué nombres existen, qué endpoints tienen, qué tipo usan, qué mensajes llegan y qué ritmo/ancho de banda se observa. `rqt_graph` facilita una vista visual de nodos y conexiones, pero puede ocultar nodos internos o agrupar información según sus opciones.

Una conexión dibujada no prueba que los datos sean semánticamente correctos, que las callbacks procesen a tiempo ni que QoS permita entregar todas las muestras. La herramienta es una pista de observación, no una prueba integral.

**TODO — guía visual:** comparar salida CLI con `rqt_graph` para un grafo con dos publishers y varios subscribers, anotando qué pregunta responde cada vista.

**Resumen:** usar vista gráfica para orientación y CLI para inspección dirigida.

| Error | Corrección |
|---|---|
| Interpretar una línea de `rqt_graph` como prueba de datos correctos. | Confirmar tipo, echo, frecuencia, QoS y procesamiento del consumidor. |

| Relacionado | Relación |
|---|---|
| [Diagnóstico](Ejecucion-avanzada-y-observabilidad-de-ROS-2#s51) | Integra señales de varias herramientas. |

| Fuente | Respalda |
|---|---|
| [ROS 2 CLI](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Command-Line-Tools.html), [rqt_graph](https://docs.ros.org/en/jazzy/p/rqt_graph/) | Inspección textual y visual. |

## <a id="s3"></a>3. Quality of Service (QoS)

QoS configura políticas de entrega en los endpoints. Los defaults suelen ser adecuados para ejemplos, pero datos de sensores, estado latched y comandos pueden requerir perfiles distintos. Las policies no son garantías absolutas del sistema operativo ni del hardware.

```mermaid
flowchart LR
 H["History / Depth"] --> C["Retención"]
 R["Reliability"] --> K["Entrega"]
 D["Durability"] --> L["Late joiners"]
 T["Políticas temporales"] --> M["Eventos / disponibilidad"]
 C --> X["Compatibilidad endpoint a endpoint"]
 K --> X
 L --> X
 M --> X
 click H "#s31" "History y Depth"
 click R "#s32" "Reliability"
 click D "#s32" "Durability"
 click T "#s33" "Políticas temporales"
 click X "#s34" "Compatibilidad"
```

### <a id="s31"></a>3.1. History y Depth

`history` determina la estrategia de historial; `depth` limita cuántas muestras se conservan cuando se usa `KEEP_LAST`. Una cola pequeña reduce memoria, pero puede descartar mensajes cuando el consumidor va retrasado. `KEEP_ALL` tampoco significa memoria ilimitada: recursos y middleware imponen límites.

**TODO — prueba C++/Python:** producir secuencia numerada y ralentizar subscriber con diferentes depths; demostrar qué se recibe y no generalizar a todos los schedulers.

**Resumen:** seleccionar retención según consumo y recursos disponibles.

| Error | Corrección |
|---|---|
| Aumentar depth como arreglo universal de mensajes perdidos. | Medir productor/consumidor, frecuencia y motivo de pérdida. |

| Relacionado | Relación |
|---|---|
| [Inspección](#s23) | `hz` y logs ayudan a estudiar la recepción. |

| Fuente | Respalda |
|---|---|
| [QoS settings — Jazzy](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Quality-of-Service-Settings.html) | History y depth. |

### <a id="s32"></a>3.2. Reliability y Durability

`RELIABLE` busca entregar muestras según el protocolo y recursos disponibles; puede implicar retransmisión y coste. `BEST_EFFORT` prioriza continuidad y puede perder muestras. `VOLATILE` entrega a subscribers conectados según el historial; `TRANSIENT_LOCAL` permite que el publisher mantenga muestras para late joiners mientras su instancia sigue disponible.

Un perfil `RELIABLE` no puede emparejarse con todo perfil `BEST_EFFORT` de cualquier lado; compatibilidad se analiza desde las reglas de oferta y solicitud. La durabilidad de un endpoint tampoco equivale a una base de datos persistente.

**TODO — matriz de perfiles:** probar publicador y subscriber C++/Python en combinaciones fiables, best-effort, volatile y transient-local; mostrar casos compatibles e incompatibles.

**Resumen:** reliability trata entrega; durability, disponibilidad de muestras históricas para nuevos subscriptores.

| Error | Corrección |
|---|---|
| Llamar persistente a `TRANSIENT_LOCAL` como si sobreviviera al proceso. | Explicar que la retención depende del publisher vivo y su QoS. |

| Relacionado | Relación |
|---|---|
| [Compatibilidad](#s34) | Las policies deben formar una pareja compatible. |

| Fuente | Respalda |
|---|---|
| [QoS settings — Jazzy](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Quality-of-Service-Settings.html) | Reliability y durability. |

### <a id="s33"></a>3.3. Deadline, Lifespan y Liveliness

`deadline` expresa una expectativa temporal entre mensajes; `lifespan` limita cuánto tiempo una muestra se considera válida; `liveliness` aporta información sobre la actividad de un publisher. Estas políticas pueden generar eventos o afectar validez, pero no convierten una aplicación de escritorio en tiempo real garantizado.

Sus unidades y consecuencias deben leerse en la API y middleware usados. El comportamiento observado depende de configuración y temporización; una prueba breve no certifica el peor caso.

**TODO — experimento dual:** publicar con periodo controlado y provocar incumplimientos; registrar eventos y timestamps desde C++ y Python. El objetivo es interpretar políticas, no certificar deadlines duros.

**Resumen:** las policies temporales expresan condiciones observables, no garantías físicas universales.

| Error | Corrección |
|---|---|
| Suponer que `deadline` fuerza al publisher a producir. | Tratarlo como expectativa/condición que permite detectar incumplimiento. |

| Relacionado | Relación |
|---|---|
| [Tiempo ROS](Ejecucion-avanzada-y-observabilidad-de-ROS-2#s2) | El timestamp y el reloj influyen en análisis temporales. |

| Fuente | Respalda |
|---|---|
| [QoS settings — Jazzy](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Quality-of-Service-Settings.html) | Deadline, lifespan y liveliness. |

### <a id="s34"></a>3.4. Compatibilidad y selección

El publisher ofrece policies y el subscriber las solicita. Para emparejarse, las combinaciones deben cumplir las reglas de compatibilidad. Un endpoint puede aparecer en CLI o en el grafo y, aun así, no intercambiar muestras por incompatibilidad QoS.

El perfil se elige a partir de significado del dato, tolerancia a pérdidas, late joiners, carga y necesidad de detectar incumplimientos. Registrar el perfil elegido forma parte del contrato de la aplicación.

**TODO — laboratorio de diagnóstico:** preparar publisher/subscriber incompatibles en C++/Python, consultar información QoS, corregir una policy y demostrar la recepción.

**Resumen:** diagnosticar QoS después de confirmar discovery, nombre y tipo.

| Error | Corrección |
|---|---|
| Cambiar todas las policies al azar hasta que aparezcan mensajes. | Comparar oferta/solicitud y cambiar una variable cada vez. |

| Relacionado | Relación |
|---|---|
| [Diagnóstico por capas](Ejecucion-avanzada-y-observabilidad-de-ROS-2#s51) | Ordena la investigación antes de atribuir fallo a QoS. |

| Fuente | Respalda |
|---|---|
| [QoS compatibility](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Quality-of-Service-Settings.html) | Reglas de emparejamiento y policies. |

## <a id="s4"></a>4. Services

Un service vincula cliente y servidor mediante una interfaz `.srv`. El cliente solicita una operación; el servidor responde. El patrón no debe usarse como sustituto de un stream o de una tarea larga con feedback.

```mermaid
sequenceDiagram
  participant C as Cliente
  participant S as Servidor
  C->>S: petición tipada
  S-->>C: respuesta tipada
```

### <a id="s41"></a>4.1. Servidor y cliente

El servidor registra nombre y tipo y ejecuta una callback para cada petición; el cliente construye la petición y recibe la respuesta. Tanto `rclcpp` como `rclpy` ofrecen APIs, pero el ciclo y tipos concretos difieren.

**TODO — código C++/Python:** implementar servicio suma/consulta con prueba cruzada de idiomas; usar `ros2 service list/type/call` y `rqt_graph` para inspeccionar.

**Resumen:** el contrato debe acordarse antes de implementar los extremos.

| Error | Corrección |
|---|---|
| Cliente llama antes de que exista servidor y no trata espera/fallo. | Comprobar disponibilidad y definir comportamiento ante ausencia. |

| Relacionado | Relación |
|---|---|
| [Interfaz .srv](Fundamentos-y-desarrollo-con-ROS-2#s53) | Define request y response. |

| Fuente | Respalda |
|---|---|
| [Service/client C++](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Cpp-Service-And-Client.html), [Python](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Service-And-Client.html) | APIs de cliente y servidor. |

### <a id="s42"></a>4.2. Cliente asíncrono y errores

Una petición asíncrona permite que el executor atienda otro trabajo mientras llega una respuesta. C++ suele exponer futures/callbacks y Python futures con callbacks; no debe asumirse que una función de espera puede ejecutarse dentro de cualquier callback sin bloquear.

Es necesario distinguir no encontrar servidor, timeout del cliente, error de transporte y resultado de aplicación. Los services no incorporan feedback periódico ni una cancelación general equivalente a actions.

**TODO — prueba cruzada:** servidor demorado y caso sin servidor, probados con clientes C++/Python; registrar callback, timeout elegido y salida observable. Enlazar a [multithreading C++](https://github.com/IvanCS-Chenfu/Programacion/wiki) para fundamentos generales.

**Resumen:** la asincronía evita bloquear por diseño, pero requiere manejar estado y errores.

| Error | Corrección |
|---|---|
| Esperar un future desde callback atendida por el mismo executor. | Diseñar callback no bloqueante o revisar grupos/executor. |

| Relacionado | Relación |
|---|---|
| [Executors](Ejecucion-avanzada-y-observabilidad-de-ROS-2#s11) | Determinan cómo se atiende la respuesta. |

| Fuente | Respalda |
|---|---|
| [Services concepts](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Services.html) | Modelo de petición y respuesta. |

## <a id="s5"></a>5. Actions

Actions combinan objetivo, progreso y resultado mediante un protocolo que gestiona metas y estados. Una tarea puede ser aceptada, ejecutarse y finalizar; el cliente recibe feedback y puede pedir cancelación.

```mermaid
stateDiagram-v2
  [*] --> Accepted: goal admitido
  Accepted --> Executing
  Executing --> Succeeded
  Executing --> Canceled: cancelación aceptada
  Executing --> Aborted: fallo terminal
```

### <a id="s51"></a>5.1. Goal, Feedback y Result

El goal representa lo solicitado, feedback comunica progreso y result contiene la conclusión. El estado terminal distingue éxito, cancelación o aborto. Un goal rechazado no inicia ejecución.

**TODO — interfaz y prueba:** definir action de conteo; mostrar campos de cada parte y su evolución en nodos C++ y Python.

**Resumen:** feedback no es el resultado final; el estado de la meta también importa.

| Error | Corrección |
|---|---|
| Interpretar el último feedback como éxito. | Consultar result y estado terminal. |

| Relacionado | Relación |
|---|---|
| [Interfaz .action](Fundamentos-y-desarrollo-con-ROS-2#s54) | Define las tres estructuras. |

| Fuente | Respalda |
|---|---|
| [Actions concepts](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Actions.html) | Goal, feedback y result. |

### <a id="s52"></a>5.2. Servidor y cliente

El action server recibe metas y define su aceptación, ejecución y terminación. El action client envía una meta y registra callbacks para aceptación, feedback y respuesta final. Las APIs C++/Python contienen detalles de callbacks y tipos que deben seguirse según lenguaje.

**TODO — implementaciones C++/Python:** ejecutar tarea temporal con feedback y result; probar clientes y servidores cruzados y observar CLI.

**Resumen:** server implementa política y ejecución; client gestiona meta y respuestas.

| Error | Corrección |
|---|---|
| Bloquear el callback del servidor durante todo el trabajo. | Dividir ejecución y permitir que el executor atienda otros eventos. |

| Relacionado | Relación |
|---|---|
| [Executors](Ejecucion-avanzada-y-observabilidad-de-ROS-2#s11) | Atienden callbacks de acciones. |

| Fuente | Respalda |
|---|---|
| [Writing an action server and client](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Writing-an-Action-Server-Client/Cpp.html) | Ciclo y API de actions. |

### <a id="s53"></a>5.3. Cancelación y concurrencia

El cliente solicita cancelar; el servidor decide si acepta y debe cooperar con la interrupción. Un servidor puede admitir varias metas, pero la política de concurrencia y recursos es decisión de aplicación. Threads, callbacks y metas simultáneas son conceptos distintos.

La teoría general de threads C++ está en Programación/C++ apartado 11. ROS 2 explica cómo callbacks y ejecutores hacen avanzar la action; no garantiza que código bloqueante se vuelva concurrente automáticamente.

**TODO — prueba dual:** iniciar una meta, pedir cancelación y registrar aceptación/estado; probar una segunda meta y describir la política de concurrencia.

**Resumen:** la cancelación es protocolo cooperativo; concurrencia requiere diseño explícito.

| Error | Corrección |
|---|---|
| Marcar cancelada la meta antes de que server lo acepte. | Esperar confirmación y estado terminal. |

| Relacionado | Relación |
|---|---|
| [Programación/C++: multithreading](https://github.com/IvanCS-Chenfu/Programacion/wiki) | Fundamentos de threads; esta página cubre acciones ROS 2. |

| Fuente | Respalda |
|---|---|
| [Actions concepts](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Actions.html) | Estados y cancelación. |

### <a id="s54"></a>5.4. Inspección y diseño

`ros2 action list`, `info`, `type`, `send_goal` y la vista de `rqt_graph` ayudan a explorar nombres, tipos y relaciones. CLI es útil para una prueba manual; un cliente de aplicación debe implementar su propio manejo de estados, feedback y cancelación.

**TODO — playbook:** capturar un goal exitoso, uno cancelado y un server ausente, usando nodos C++/Python. El propósito es enseñar la diferencia entre inspección y lógica del producto.

**Resumen:** las herramientas observan; no reemplazan el protocolo del cliente.

| Error | Corrección |
|---|---|
| Concluir por el grafo que una meta terminó. | Revisar estado y result con cliente o CLI. |

| Relacionado | Relación |
|---|---|
| [Topics: inspección](#s23) | Mismo criterio: CLI concreta, grafo orientativo. |

| Fuente | Respalda |
|---|---|
| [ROS 2 CLI actions](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Command-Line-Tools.html) | Inspección desde CLI. |

## <a id="s6"></a>6. Parámetros

Los parámetros configuran un nodo y suelen tener propietario asociado. No sustituyen topics para datos que cambian de manera continua. Su ciclo de vida, tipos y YAML deben alinearse con el nombre efectivo del nodo.

```mermaid
flowchart LR
 A["Declaración y tipo"] --> B["Valor"] --> C["Validación / callback"]
 D["CLI o YAML"] --> B
 E["Launch"] --> D
 click A "#s61" "Declarar"
 click C "#s62" "Validar"
 click D "#s63" "YAML"
```

### <a id="s61"></a>6.1. Declarar, leer y tipar

El nodo declara parámetros o permite políticas explícitas sobre parámetros no declarados. Cada parámetro tiene nombre y tipo; las conversiones silenciosas no deben suponerse. Puede tener valor inicial y restricciones documentadas.

**TODO — código C++/Python:** declarar `rate` y `frame_id`, leer valores y probar default, override válido y tipo incompatible.

**Resumen:** declarar tipo y significado antes de usar configuración externa.

| Error | Corrección |
|---|---|
| Cambiar tipo de parámetro al vuelo esperando una conversión universal. | Mantener tipo estable y validar entrada. |

| Relacionado | Relación |
|---|---|
| [YAML](#s63) | Fuente común de valores iniciales. |

| Fuente | Respalda |
|---|---|
| [Using parameters in a class — Jazzy](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Using-Parameters-In-A-Class-CPP.html) | Declaración y acceso en nodo. |

### <a id="s62"></a>6.2. Descriptores y cambios

Los descriptores aportan información y restricciones para herramientas y validación. Callbacks pueden validar o reaccionar a cambios, pero deben evitar estados parciales: confirmar antes de aplicar cambios no válidos y definir qué recursos se actualizan.

**TODO — prueba dual:** parámetro con rango permitido y callback de rechazo; cambiarlo desde CLI y mostrar aceptación/rechazo.

**Resumen:** parámetros dinámicos requieren política de validación explícita.

| Error | Corrección |
|---|---|
| Aplicar parte de un cambio que después se rechaza. | Validar primero y mantener estado coherente. |

| Relacionado | Relación |
|---|---|
| [Executors](Ejecucion-avanzada-y-observabilidad-de-ROS-2#s11) | Callbacks de parámetros también se ejecutan en contexto del nodo. |

| Fuente | Respalda |
|---|---|
| [ROS 2 parameters](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Parameters.html) | Tipos y callbacks de parámetros. |

### <a id="s63"></a>6.3. Archivos YAML

YAML puede proporcionar overrides a nodos por nombre o selector aplicable. La jerarquía debe corresponder al nombre efectivo y las claves/valores deben conservar tipos. El archivo de parámetros no declara mágicamente un nodo ni cambia el tipo permitido por la aplicación.

**TODO — ejercicio:** aplicar el mismo conjunto lógico a nodos C++ y Python; introducir selector/nombre incorrecto y diagnosticar por qué no aparece el valor esperado.

**Resumen:** validar estructura, selector de nodo y tipo de cada valor.

| Error | Corrección |
|---|---|
| YAML se carga sin efecto porque el nodo tiene otro nombre. | Consultar nombre efectivo y revisar selector. |

| Relacionado | Relación |
|---|---|
| [Launch](#s8) | Launch puede pasar archivos de parámetros. |

| Fuente | Respalda |
|---|---|
| [ROS 2 parameters](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Parameters.html) | Overrides y representación YAML. |

## <a id="s7"></a>7. Namespaces y remapping

Namespaces organizan nombres de entidades; remapping cambia nombres al ejecutar sin editar la lógica del nodo. Ambos permiten reutilizar nodos y aislar instancias, pero una regla incorrecta puede separar endpoints que debían coincidir.

### <a id="s71"></a>7.1. Nombres relativos y absolutos

Un nombre relativo se resuelve respecto al namespace del nodo; uno que empieza por `/` se resuelve desde la raíz. El nombre totalmente cualificado de un nodo integra namespace y nombre. Resolver mentalmente estos nombres evita confusiones entre topic creado y topic esperado.

**TODO — tabla/prueba:** comparar resolución de `scan`, `robot/scan` y `/scan` bajo namespace `/alpha` para nodos C++/Python.

**Resumen:** el mismo nombre relativo puede resolverse a destinos distintos según namespace.

| Error | Corrección |
|---|---|
| Agregar `/` sin considerar que se vuelve absoluto. | Calcular el nombre final antes de lanzar. |

| Relacionado | Relación |
|---|---|
| [Topics](#s22) | El nombre resuelto debe coincidir entre endpoints. |

| Fuente | Respalda |
|---|---|
| [Node arguments](https://docs.ros.org/en/jazzy/How-To-Guides/Node-arguments.html) | Nombres, remapping y argumentos de nodo. |

### <a id="s72"></a>7.2. Namespaces

Un namespace prefija nombres relativos de entidades del nodo. Permite ejecutar varias instancias sin colisionar, siempre que nombres y parámetros se diseñen para esa reutilización. No crea aislamiento de seguridad y no modifica por sí solo todos los nombres absolutos.

**TODO — demostración dual:** arrancar dos parejas publisher/subscriber bajo namespaces diferentes; usar CLI y `rqt_graph` para comprobar que los canales quedan separados.

**Resumen:** namespace organiza nombres, pero no transforma un nombre absoluto.

| Error | Corrección |
|---|---|
| Creer que namespace cambia una ruta absoluta. | Revisar las reglas de resolución y remapping. |

| Relacionado | Relación |
|---|---|
| [Launch](#s8) | Permite asignar namespace al iniciar nodos. |

| Fuente | Respalda |
|---|---|
| [Node arguments](https://docs.ros.org/en/jazzy/How-To-Guides/Node-arguments.html) | Namespaces, nombres efectivos y argumentos. |

### <a id="s73"></a>7.3. Remapping

Remapping reemplaza nombres resueltos mediante reglas de ejecución. Sirve para adaptar nodos reutilizables a una aplicación concreta, cambiar nombres o namespace sin modificar el código y probar configuraciones.

**TODO — prueba C++/Python:** aplicar remapping a un topic y verificar con `ros2 topic list/info` y `rqt_graph` que cambió la conexión efectiva.

**Resumen:** remapping altera nombres durante ejecución; hay que verificar el resultado efectivo.

| Error | Corrección |
|---|---|
| Añadir regla al Launch y asumir que se aplicó. | Inspeccionar nombre final del endpoint. |

| Relacionado | Relación |
|---|---|
| [Launch](#s8) | Puede declarar remappings junto con nodos. |

| Fuente | Respalda |
|---|---|
| [Remapping names](https://docs.ros.org/en/jazzy/How-To-Guides/Node-arguments.html) | Sintaxis y aplicación de reglas. |

## <a id="s8"></a>8. Launch

Launch describe cómo iniciar varios procesos, pasar configuración y organizar su ciclo. Es código Python de orquestación aunque los nodos puedan estar escritos en Python o C++. Un Launch file no sustituye la gestión interna de errores de cada nodo.

### <a id="s81"></a>8.1. Launch files en Python

Una descripción Launch contiene acciones; `Node` identifica paquete y ejecutable, y puede recibir parámetros, namespace y remappings. Las ubicaciones de instalación deben declararse en el paquete para que `ros2 launch` encuentre el archivo.

**TODO — Launch mínimo:** iniciar un nodo C++ y otro Python, esperar a que estén visibles y comprobar conexiones con CLI.

**Resumen:** Launch configura el arranque de procesos; no cambia el lenguaje de los nodos.

| Error | Corrección |
|---|---|
| El archivo existe en `src` pero no se instala. | Declarar instalación de `launch/` según build type. |

| Relacionado | Relación |
|---|---|
| [Paquetes](Fundamentos-y-desarrollo-con-ROS-2#s32) | Launch file debe viajar con el paquete. |

| Fuente | Respalda |
|---|---|
| [Creating a launch file — Jazzy](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Launch/Creating-Launch-Files.html) | Descripción y ejecución Launch. |

### <a id="s82"></a>8.2. Argumentos, parámetros y remappings

Los argumentos hacen explícitas las opciones que varían entre ejecuciones. Launch puede transformar esos valores en parámetros, namespaces o remappings de un nodo. Debe quedar claro qué valor llega al proceso y qué nombres se resuelven al final.

**TODO — aplicación dual:** Launch con argumento de namespace y YAML compartido; ejecutar nodos C++/Python bajo dos configuraciones y validar las conexiones.

**Resumen:** declarar argumentos con valor y efecto claros; revisar configuración resultante.

| Error | Corrección |
|---|---|
| Usar valor de launch como si automáticamente fuera parámetro ROS. | Pasarlo explícitamente al nodo en la forma correspondiente. |

| Relacionado | Relación |
|---|---|
| [Parámetros](#s6) y [remapping](#s73) | Launch compone esas configuraciones. |

| Fuente | Respalda |
|---|---|
| [Launch substitutions and arguments](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Launch/Using-Substitutions.html) | Argumentos y sustituciones. |

### <a id="s83"></a>8.3. Includes, condiciones y eventos

Los includes permiten reutilizar descripciones; condiciones habilitan acciones según configuración y eventos reaccionan a cambios del ciclo de proceso. Una composición mantenible mantiene cada launch file con propósito comprensible y evita orden implícito difícil de depurar.

**TODO — ejemplo:** componer dos launch files con condición de arranque; mostrar procesos y argumentos sin añadir dependencia de Gazebo.

**Resumen:** dividir Launch según responsabilidades, no solo para reducir líneas.

| Error | Corrección |
|---|---|
| Lanzar procesos duplicados desde varios includes. | Trazar el árbol de includes y verificar procesos efectivos. |

| Relacionado | Relación |
|---|---|
| [Diagnóstico de Launch](#s84) | Eventos y procesos ayudan a localizar fallos. |

| Fuente | Respalda |
|---|---|
| [Launch system](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Launch.html) | Acciones y composición de launch descriptions. |

### <a id="s84"></a>8.4. Diagnosticar el arranque

Un launch puede fallar al resolver paquete/ejecutable, importar el launch file, validar argumentos o iniciar el proceso. Separar el origen acelera el diagnóstico: comprobar primero la configuración, luego proceso y finalmente nodos/endpoints.

**TODO — laboratorio:** introducir un ejecutable incorrecto y un selector YAML mal asociado; comparar logs de Launch, `ros2 node list` y `rqt_graph` con nodos C++/Python.

**Resumen:** launch iniciado no implica que todos los nodos estén activos ni conectados.

| Error | Corrección |
|---|---|
| Ver salida del comando `ros2 launch` como prueba de que todo funcionó. | Confirmar procesos, nodos y conexiones por separado. |

| Relacionado | Relación |
|---|---|
| [Diagnóstico](Ejecucion-avanzada-y-observabilidad-de-ROS-2#s51) | Método completo de observabilidad. |

| Fuente | Respalda |
|---|---|
| [Launch files — Jazzy](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Launch/Creating-Launch-Files.html) | Ejecución y diagnóstico inicial de launch. |

## <a id="trabajo-final"></a>Trabajo Final — Aplicación configurable de varios nodos

El diseño integra un topic, un service, una action, parámetros YAML, namespaces y Launch. Sus procesos incluyen C++ y Python para que la interoperabilidad sea parte del resultado, no una suposición. El trabajo no depende de navegación, control ni simulación.

**TODO — práctica integrada:** crear paquetes, nodos e interfaces y probar los cruces C++↔Python; lanzar dos instancias con namespaces distintos; inspeccionar con CLI y `rqt_graph`. **TODO — diagrama:** representar paquetes, nodos, interfaces y configuración. **TODO — vídeo:** mostrar el sistema y un fallo controlado; grabación a cargo del usuario.

## ➡️ Continuación

Continúa con [Ejecución avanzada y observabilidad de ROS 2](Ejecucion-avanzada-y-observabilidad-de-ROS-2).
