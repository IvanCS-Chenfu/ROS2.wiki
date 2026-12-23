# 📦 Fundamentos y desarrollo con ROS 2

Este tema construye una base de ROS 2 desde cero: qué problema resuelve, cómo se organiza el software, cómo activar la instalación Jazzy y cómo crear nodos, paquetes e interfaces. No exige experiencia previa con ROS 2. Las variantes de C++ y Python se presentan en paralelo cuando expresan la misma capacidad.

## 📌 Ficha rápida

| Aspecto | Descripción |
|---|---|
| Nivel | Inicial a intermedio |
| Entorno de referencia | Instalación local ROS 2 Jazzy del proyecto |
| Lenguajes prácticos | C++ (`rclcpp`) y Python (`rclpy`) |
| Alcance | Fundamentos, entorno, paquetes, nodos e interfaces |
| Fuera de alcance | Nav2, MoveIt 2, `ros2_control`, Gazebo y descripción de robots |

## 🧭 Conocimientos previos

Se presupone manejo básico de archivos y terminal en Linux, y fundamentos elementales de C++ o Python para seguir el lenguaje de la práctica elegida. La wiki de [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki) cubre los lenguajes y herramientas generales; aquí se explican las APIs y convenciones propias de ROS 2.

## 📑 Índice maestro

- [1. Qué es ROS 2 y cómo está organizado](#s1)

  - [1.1. ROS 2 y las aplicaciones robóticas distribuidas](#s11)

  - [1.2. Nodos y ROS Graph](#s12)

  - [1.3. Descubrimiento de participantes](#s13)

  - [1.4. Capas de software y client libraries](#s14)

- [2. Entorno de trabajo](#s2)

  - [2.1. Distribuciones y Jazzy disponible](#s21)

  - [2.2. Activación y variables de entorno](#s22)

  - [2.3. Comprobaciones iniciales](#s23)

- [3. Workspaces, paquetes y compilación](#s3)

  - [3.1. Estructura de un workspace](#s31)

  - [3.2. Crear paquetes C++ y Python](#s32)

  - [3.3. ament, colcon y construcción](#s33)

  - [3.4. Dependencias y rosdep](#s34)

- [4. Nodos](#s4)

  - [4.1. Crear nodos con rclcpp](#s41)

  - [4.2. Crear nodos con rclpy](#s42)

  - [4.3. Callbacks y timers](#s43)

  - [4.4. Logging](#s44)

- [5. Interfaces y tipos de datos](#s5)

  - [5.1. Tipos y mensajes estándar](#s51)

  - [5.2. Mensajes personalizados](#s52)

  - [5.3. Interfaces de servicio](#s53)

  - [5.4. Interfaces de acción](#s54)

  - [5.5. Crear e inspeccionar interfaces](#s55)

- [Trabajo Final — Primer workspace con nodos e interfaces](#trabajo-final)

## 🧠 Mapa del tema

```mermaid
flowchart LR
  A["Qué es ROS 2"] --> B["Nodos y ROS Graph"]
  B --> C["Paquetes y workspace"]
  C --> D["Nodos rclcpp / rclpy"]
  D --> E["Interfaces"]
  E --> F["Comunicación: Tema 2"]
  D --> G["Ejecución: Tema 3"]
  click A "#s11" "Ir a ROS 2 y aplicaciones distribuidas"
  click B "#s12" "Ir a nodos y ROS Graph"
  click C "#s3" "Ir a workspaces"
  click D "#s4" "Ir a nodos"
  click E "#s5" "Ir a interfaces"
```

## <a id="s1"></a>1. Qué es ROS 2 y cómo está organizado

Este apartado responde qué aporta ROS 2 a un programa robótico y cuáles son sus piezas principales. Primero presenta la motivación; luego distingue nodo, proceso, grafo y capas de comunicación.

```mermaid
flowchart LR
  A["Aplicación distribuida"] --> B["Nodos"] --> C["ROS Graph"]
  C --> D["Discovery"]
  B --> E["rclcpp / rclpy"] --> F["rcl"] --> G["RMW"] --> H["Middleware"]
  click A "#s11" "Motivación"
  click B "#s12" "Nodos"
  click C "#s12" "ROS Graph"
  click D "#s13" "Discovery"
  click E "#s14" "Client libraries"
```

### <a id="s11"></a>1.1. ROS 2 y las aplicaciones robóticas distribuidas

ROS 2 es un conjunto de bibliotecas, herramientas, convenciones e interfaces que facilita construir software robótico por componentes. No es un sistema operativo y tampoco decide por sí mismo cómo debe funcionar un robot: el sistema operativo ejecuta procesos, mientras ROS 2 ofrece abstracciones para que esos procesos se comuniquen y se configuren.

Una aplicación distribuida reparte responsabilidades entre nodos. Por ejemplo, uno puede leer un sensor y otro procesar sus datos. Separarlos ayuda a sustituir, probar o ejecutar cada responsabilidad de forma independiente, aunque también introduce necesidades de comunicación, configuración y diagnóstico.

**TODO — código C++ y Python:** preparar dos nodos con responsabilidades separadas y una comunicación mínima; mostrar que pueden iniciarse e inspeccionarse de forma independiente. Servirá para hacer visible el beneficio y el coste de dividir una aplicación.

**En resumen:** ROS 2 facilita integrar componentes; no elimina la necesidad de diseñar sus límites y contratos.

| Error frecuente | Criterio de corrección |
|---|---|
| Llamar a ROS 2 «el sistema operativo del robot». | Distinguir ROS 2 de Ubuntu u otro sistema que ejecuta los procesos. |

| Contenido relacionado | Relación |
|---|---|
| [Nodos](#s12) | Unidad funcional habitual de una aplicación ROS 2. |

| Fuente | Concepto respaldado |
|---|---|
| [Conceptos básicos de ROS 2](https://docs.ros.org/en/jazzy/Concepts/Basic.html) | Propósito, arquitectura y componentes del software ROS 2. |

### <a id="s12"></a>1.2. Nodos y ROS Graph

Un **nodo** agrupa una responsabilidad dentro de una aplicación ROS 2 y puede crear publishers, subscriptions, services, actions y parámetros. Un proceso ejecutable puede contener uno o varios nodos, así que nodo y proceso no son sinónimos.

El **ROS Graph** representa los nodos y sus conexiones. Los nombres ayudan a identificar entidades; los topics, services y actions forman relaciones entre ellas. La vista del grafo es una abstracción de la comunicación, no una captura de todos los detalles internos del middleware.

**TODO — práctica C++ y Python:** ejecutar nodos de ambos lenguajes y consultar `ros2 node list` y `ros2 node info`; usar después `rqt_graph` en el Tema 2 para ver sus conexiones. El objetivo es relacionar entidades con procesos y APIs.

**En resumen:** el nodo es la unidad funcional y el ROS Graph es una representación de nodos y relaciones.

| Error frecuente | Criterio de corrección |
|---|---|
| Suponer que cada nodo siempre tiene un proceso propio. | Comprobar cómo se lanzan los nodos; la composición puede compartir proceso. |

| Contenido relacionado | Relación |
|---|---|
| [Topics y Publisher/Subscriber](Comunicacion-y-configuracion-de-aplicaciones#s2) | Una de las relaciones representadas en el grafo. |

| Fuente | Concepto respaldado |
|---|---|
| [Understanding ROS 2 nodes — Jazzy](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html) | Nodos y herramientas de inspección. |

### <a id="s13"></a>1.3. Descubrimiento de participantes

El **discovery** permite que los participantes ROS 2 localicen otros participantes y conozcan endpoints disponibles. Con la configuración habitual, los nodos pueden descubrirse sin un servidor central de nombres. Que dos procesos estén encendidos no garantiza que puedan verse: entorno, dominio, red y middleware influyen.

`ROS_DOMAIN_ID` separa grupos de participantes en dominios. Los nodos de dominios distintos no se descubren como miembros del mismo grafo. Esta opción es útil para aislar sistemas y también es una causa frecuente de que una terminal no vea nodos iniciados desde otra.

**TODO — práctica C++/Python:** arrancar dos nodos en el mismo dominio y repetir con un dominio diferente; guardar las salidas de `ros2 node list`. Enseñará a distinguir un fallo de discovery de un error en el código del nodo.

**En resumen:** el discovery encuentra participantes; pertenecer al mismo dominio es una condición práctica para descubrirse.

| Error frecuente | Criterio de corrección |
|---|---|
| Cambiar QoS cuando los nodos ni siquiera aparecen en el mismo grafo. | Primero comprobar entorno, red y `ROS_DOMAIN_ID`; luego revisar QoS. |

| Contenido relacionado | Relación |
|---|---|
| [Diagnóstico por capas](Ejecucion-avanzada-y-observabilidad-de-ROS-2#s51) | Método para acotar fallos de discovery. |

| Fuente | Concepto respaldado |
|---|---|
| [About different ROS 2 middleware vendors](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Different-Middleware-Vendors.html) | Middleware y configuración de participantes ROS 2. |

### <a id="s14"></a>1.4. Capas de software y client libraries

El código de aplicación suele usar una **client library**: `rclcpp` para C++ o `rclpy` para Python. Ambas exponen operaciones ROS 2 con interfaces adecuadas al lenguaje. Debajo, `rcl` ofrece una capa común en C; RMW abstrae el middleware, que transporta los datos y realiza el discovery.

Esta separación permite que una aplicación no dependa directamente de todos los detalles de un proveedor DDS. No significa que las implementaciones tengan idéntico rendimiento, configuración o cobertura de funciones. Las diferencias entre APIs se explican donde importan, sin forzar equivalencias.

**TODO — diagrama:** representar la ruta de una publicación desde `rclcpp`/`rclpy` hasta RMW y el middleware. Ayudará a ubicar dónde se define el mensaje y dónde se transporta.

**En resumen:** la aplicación usa una client library; las capas inferiores conectan la API ROS con un middleware.

| Error frecuente | Criterio de corrección |
|---|---|
| Pensar que `rclcpp` y `rclpy` son dos protocolos distintos. | Son APIs de lenguaje que acceden a ROS 2 y pueden interoperar mediante interfaces compatibles. |

| Contenido relacionado | Relación |
|---|---|
| [Interfaces](#s5) | Definen los tipos de datos generados para los lenguajes. |

| Fuente | Concepto respaldado |
|---|---|
| [About client libraries — Jazzy](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Client-Libraries.html) | Roles de `rclcpp`, `rclpy` y las capas comunes. |

## <a id="s2"></a>2. Entorno de trabajo

El objetivo aquí no es repetir una guía genérica de Ubuntu, sino explicar qué significa trabajar dentro de una distribución ROS 2 activada. La versión concreta se registra para que los comandos y ejemplos sean reproducibles.

```mermaid
flowchart LR
 A["Distribución instalada"] --> B["Activar setup"] --> C["CLI y paquetes visibles"] --> D["Workspace overlay"]
 click A "#s21" "Distribución"
 click B "#s22" "Activación"
 click C "#s23" "Comprobación"
```

### <a id="s21"></a>2.1. Distribuciones y Jazzy disponible

Una **distribución** de ROS 2 agrupa versiones coordinadas de paquetes y herramientas. Este proyecto toma como referencia la instalación local **Jazzy** alojada en `Instalaciones Realizadas/ROS2Jazzy`; la documentación debe indicar la distribución porque comandos, paquetes y plataformas compatibles pueden variar entre releases.

La instalación local se proporciona como bundle binario para Ubuntu Noble y dispone de CLI, `colcon` y cientos de paquetes; el estado del proyecto registra 351 paquetes visibles al comprobar `ros2 --help`. Esto describe esa instalación concreta, no una lista universal de todo ROS 2. Las instrucciones no deben mezclarse con los pasos antiguos para Iron.

**TODO — tabla de entorno:** registrar release, plataforma objetivo, método de activación y comprobaciones realizadas; evitará que un lector siga instrucciones de otra distribución.

**En resumen:** fijar la distribución y la plataforma evita combinar pasos de instalaciones distintas.

| Error frecuente | Criterio de corrección |
|---|---|
| Copiar una instrucción de Iron o Humble como si fuera específica de Jazzy. | Verificarla en la documentación Jazzy y en el entorno local. |

| Contenido relacionado | Relación |
|---|---|
| [Activación](#s22) | Una instalación debe cargarse en la terminal antes de usar sus herramientas. |

| Fuente | Concepto respaldado |
|---|---|
| [ROS 2 Jazzy documentation](https://docs.ros.org/en/jazzy/) | Referencia específica de la distribución. |

### <a id="s22"></a>2.2. Activación y variables de entorno

Una instalación binaria de ROS 2 incluye scripts `setup` que ajustan el entorno de la terminal para encontrar ejecutables, bibliotecas y paquetes. Activar un archivo con `source` modifica la sesión actual; no es lo mismo que instalar el software ni modifica por sí solo todos los procesos del equipo.

Los overlays añaden paquetes construidos por el usuario sobre un underlay existente. El orden de activación afecta a qué paquete se resuelve si hay versiones con el mismo nombre. La wiki de [Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki) explica shell y `PATH`; esta hoja se centra en el efecto de cargar el entorno ROS.

**TODO — demostración de terminal:** cargar Jazzy y mostrar `ROS_DISTRO`, `ros2 --help` y la resolución de un paquete; comparar con una terminal limpia. Servirá para diagnosticar errores de entorno antes de tocar el código.

**En resumen:** `source` prepara la sesión para localizar una instalación y sus overlays.

| Error frecuente | Criterio de corrección |
|---|---|
| Tener `ros2` disponible implica que todos los overlays están cargados. | Inspeccionar qué setup se cargó y en qué orden. |

| Contenido relacionado | Relación |
|---|---|
| [Workspace y overlays](#s31) | El overlay de desarrollo se superpone a la instalación base. |

| Fuente | Concepto respaldado |
|---|---|
| [Configuring your ROS 2 environment](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html) | Scripts setup y entorno de terminal. |

### <a id="s23"></a>2.3. Comprobaciones iniciales

Antes de crear código, conviene comprobar que la CLI está activa y que el entorno reconoce paquetes. Un publisher y subscriber de ejemplo confirman más que una mera salida de ayuda: prueban que pueden ejecutarse procesos y circular datos dentro de las condiciones de esa máquina.

Estas comprobaciones no certifican la red de producción, la compatibilidad de cada QoS ni el correcto funcionamiento de una instalación externa. Tampoco sustituyen pruebas del código propio.

**TODO — prueba inicial:** ejecutar un ejemplo estándar y un par mínimo propio, con publisher C++/subscriber Python y viceversa. Registrar qué comandos se ejecutaron y qué evidencia se consideró suficiente.

**En resumen:** verificar por etapas: entorno, ejecución de nodos y comunicación observable.

| Error frecuente | Criterio de corrección |
|---|---|
| Tratar `ros2 --help` como prueba de comunicación. | Ejecutar también un caso publisher/subscriber. |

| Contenido relacionado | Relación |
|---|---|
| [Topics](Comunicacion-y-configuracion-de-aplicaciones#s2) | Desarrolla el mecanismo usado en la comprobación talker/listener. |

| Fuente | Concepto respaldado |
|---|---|
| [Configuring the ROS 2 environment](https://docs.ros.org/en/jazzy/Tutorials/Beginner-CLI-Tools/Configuring-ROS2-Environment.html) | Primeras comprobaciones de CLI y entorno. |

## <a id="s3"></a>3. Workspaces, paquetes y compilación

Un workspace organiza paquetes fuente y resultados construidos. Este apartado explica las convenciones ROS 2, no reemplaza un curso general de CMake o Python packaging.

```mermaid
flowchart LR
 A["src: paquetes"] --> B["colcon build"] --> C["build / install / log"] --> D["source install/setup"]
 click A "#s31" "Fuentes"
 click B "#s33" "Construcción"
 click C "#s33" "Resultados"
 click D "#s33" "Activación"
```

### <a id="s31"></a>3.1. Estructura de un workspace

Un workspace típico contiene `src/` con los paquetes fuente y directorios generados por `colcon`: `build/`, `install/` y `log/`. Los resultados no reemplazan las fuentes. Activar el `install/setup` del workspace lo incorpora como overlay respecto al entorno base.

La separación facilita construir y ejecutar varios paquetes juntos. Los archivos generados pueden borrarse y regenerarse; antes de limpiar, hay que distinguirlos de fuentes y datos propios.

**TODO — diagrama y práctica:** crear un workspace vacío y uno con dos paquetes, marcar qué directorios aparecen tras compilar y activar el overlay. El propósito es leer la estructura sin confundir código con artefactos.

**En resumen:** `src` contiene paquetes; los demás directorios contienen productos de construcción.

| Error frecuente | Criterio de corrección |
|---|---|
| Editar archivos dentro de `build/` o `install/`. | Cambiar fuentes del paquete y volver a construir. |

| Contenido relacionado | Relación |
|---|---|
| [Activación](#s22) | El workspace se incorpora mediante su setup. |

| Fuente | Concepto respaldado |
|---|---|
| [Creating a workspace — Jazzy](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Creating-A-Workspace/Creating-A-Workspace.html) | Directorios y creación de workspace. |

### <a id="s32"></a>3.2. Crear paquetes C++ y Python

Un paquete declara nombre, dependencias y reglas de construcción. Los paquetes C++ suelen usar `ament_cmake`; los de Python, `ament_python`. Ambos aparecen en el índice de paquetes y se construyen desde el workspace con `colcon`, pero sus archivos de configuración y forma de instalar ejecutables difieren.

El manifiesto `package.xml` comunica metadatos y dependencias a las herramientas ROS. En C++, `CMakeLists.txt` describe targets e instalación; en Python, `setup.py`/`setup.cfg` y los entry points cumplen tareas análogas del empaquetado. No conviene copiar una estructura de un tipo de paquete al otro sin entenderla.

**TODO — dos paquetes mínimos:** crear uno C++ y otro Python con un ejecutable que emita un log; incluir tabla de archivos correspondientes. Enseñará qué es común en ROS y qué pertenece a cada build type.

**En resumen:** paquete es unidad de organización y distribución; build type define cómo se construye.

| Error frecuente | Criterio de corrección |
|---|---|
| El nombre del ejecutable debe coincidir necesariamente con el del paquete. | Inspeccionar cómo cada build type registra e instala ejecutables. |

| Contenido relacionado | Relación |
|---|---|
| [Nodos](#s4) | Los ejecutables de los paquetes crean nodos. |

| Fuente | Concepto respaldado |
|---|---|
| [Creating a package — Jazzy](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html) | Estructura y creación de paquetes ROS 2. |

### <a id="s33"></a>3.3. ament, colcon y construcción

`colcon` descubre paquetes, ordena dependencias y ejecuta la construcción. `ament` integra convenciones de ROS 2 con los sistemas de construcción y pruebas. Se puede construir el workspace o seleccionar paquetes; al terminar, se activa el resultado instalado.

`--symlink-install` puede facilitar iterar sobre archivos interpretados o recursos instalados, pero no evita compilar cuando cambia código C++ ni corrige dependencias. Los mensajes de build deben leerse desde el primer error relevante, no solo desde el resumen final.

**TODO — práctica dual:** construir los paquetes de 3.2, ejecutar cada nodo y cambiar un recurso instalado en Python bajo `--symlink-install`; comparar con un cambio C++ que requiere rebuild. Enlazar a [CMake y proyectos](https://github.com/IvanCS-Chenfu/Programacion/wiki) para fundamentos generales.

**En resumen:** `colcon` coordina la construcción; el build type determina los pasos internos.

| Error frecuente | Criterio de corrección |
|---|---|
| Repetir build sin activar el `install/setup` recién generado. | Cargar el overlay correcto antes de ejecutar. |

| Contenido relacionado | Relación |
|---|---|
| [Dependencias](#s34) | `colcon` construye respetando el grafo de paquetes. |

| Fuente | Concepto respaldado |
|---|---|
| [Using colcon to build packages](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Colcon-Tutorial.html) | Flujo general de construcción. |

### <a id="s34"></a>3.4. Dependencias y rosdep

Las dependencias deben declararse en `package.xml` para que otras personas y herramientas puedan reproducir la construcción. `rosdep` relaciona claves declaradas con dependencias del sistema según la plataforma y los índices disponibles. No reemplaza la declaración de dependencias ni garantiza que cualquier paquete esté disponible para cada OS.

Una dependencia ROS puede ser otro paquete del workspace o de la distribución instalada; una dependencia del sistema puede requerir instalación por el gestor de la plataforma. Los fallos de resolución pueden ser de nombre, plataforma, índice desactualizado o conectividad.

**TODO — práctica C++/Python:** declarar una dependencia común, resolverla con `rosdep`, construir y registrar diferencias entre fallo de resolución y fallo de compilación.

**En resumen:** declarar primero; resolver e instalar después; construir al final.

| Error frecuente | Criterio de corrección |
|---|---|
| Instalar una biblioteca manualmente y olvidar declararla en el paquete. | Documentar la dependencia para que el workspace sea reproducible. |

| Contenido relacionado | Relación |
|---|---|
| [Paquetes de interfaces](#s55) | Los paquetes consumidores deben declarar la dependencia de interfaces. |

| Fuente | Concepto respaldado |
|---|---|
| [Managing dependencies with rosdep](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Rosdep.html) | Resolución de dependencias de paquetes. |

## <a id="s4"></a>4. Nodos

Las client libraries ofrecen maneras distintas de construir el mismo tipo de componente ROS. Se comienza por un nodo y se deja el control avanzado del scheduling para el Tema 3.

```mermaid
flowchart LR
 A["Inicializar contexto"] --> B["Crear Node"] --> C["Crear entidades"] --> D["spin: atender callbacks"] --> E["Destruir y cerrar"]
 click B "#s41" "rclcpp"
 click B "#s42" "rclpy"
 click D "#s43" "Callbacks"
 click E "#s44" "Logging y diagnóstico"
```

### <a id="s41"></a>4.1. Crear nodos con rclcpp

En C++, `rclcpp::init` prepara el contexto, una clase derivada de `rclcpp::Node` representa el nodo y `rclcpp::spin` atiende sus callbacks. Al terminar, el proceso debe cerrar de forma ordenada el contexto. Una clase propia puede encapsular publishers, timers y estado.

El logger del nodo conserva nombre y severidad asociados. Los detalles de C++ —clases, constructores, memoria y CMake— pertenecen a la wiki de Programación; aquí se explica cómo se conectan con la API ROS.

**TODO — código C++:** nodo mínimo con nombre configurable y una línea de log; compilarlo como ejecutable del paquete y demostrar inicio/cierre limpio.

**En resumen:** inicializar, crear el nodo, hacer spin y cerrar.

| Error frecuente | Criterio de corrección |
|---|---|
| Crear el objeto Node sin inicializar el contexto ROS. | Seguir el ciclo de inicialización y cierre de la API. |

| Contenido relacionado | Relación |
|---|---|
| [Executors](Ejecucion-avanzada-y-observabilidad-de-ROS-2#s1) | `spin` delega la atención de callbacks a un executor. |

| Fuente | Concepto respaldado |
|---|---|
| [Writing a simple C++ publisher and subscriber](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Cpp-Publisher-And-Subscriber.html) | Ciclo y uso de `rclcpp`. |

### <a id="s42"></a>4.2. Crear nodos con rclpy

En Python, `rclpy.init` inicializa el contexto; una instancia de `Node` representa el nodo y `rclpy.spin` atiende callbacks. El cierre debe liberar la instancia y finalizar el contexto, incluso cuando una ejecución termina por excepción o interrupción.

La API comparte conceptos con `rclcpp`, pero los tipos, gestión de objetos y detalles de ejecución no son idénticos. Código que usa `rclpy` no se convierte automáticamente a C++ mediante traducción textual.

**TODO — código Python:** implementar el mismo nodo observable de 4.1 con `rclpy`; comparar ciclo, logs y nombre con la versión C++.

**En resumen:** la secuencia conceptual se conserva, aunque cambia la interfaz del lenguaje.

| Error frecuente | Criterio de corrección |
|---|---|
| Omitir `destroy_node`/shutdown y dejar recursos activos al cerrar. | Asegurar la limpieza explícita y comprobar salida ordenada. |

| Contenido relacionado | Relación |
|---|---|
| [Client libraries](#s14) | Sitúa `rclpy` en las capas de ROS 2. |

| Fuente | Concepto respaldado |
|---|---|
| [Writing a simple Python publisher and subscriber](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Writing-A-Simple-Py-Publisher-And-Subscriber.html) | Ciclo y uso de `rclpy`. |

### <a id="s43"></a>4.3. Callbacks y timers

Un **callback** es código que ROS 2 ejecuta cuando una entidad atendida por el nodo tiene trabajo disponible. Un timer solicita callbacks según un periodo, pero no garantiza ejecución exacta en cada instante: planificación, carga del proceso y sistema operativo influyen.

`spin` mantiene el executor atendiendo eventos. Un callback que espera durante mucho tiempo puede retrasar otro trabajo si comparte un executor de un solo hilo. Callback groups y executors multihilo se estudian en el [Tema 3](Ejecucion-avanzada-y-observabilidad-de-ROS-2#s11); la teoría general de threads se enlaza a [Programación/C++](https://github.com/IvanCS-Chenfu/Programacion/wiki).

**TODO — práctica C++/Python:** timer con periodo configurable y medición de intervalos observados; comparar solicitado/observado sin afirmar garantía de tiempo real.

**En resumen:** timers programan trabajo periódico; callbacks ejecutan el trabajo cuando el executor los atiende.

| Error frecuente | Criterio de corrección |
|---|---|
| Interpretar el periodo del timer como garantía de deadline. | Medir variación y distinguir comportamiento de escritorio de tiempo real. |

| Contenido relacionado | Relación |
|---|---|
| [Executors y callback groups](Ejecucion-avanzada-y-observabilidad-de-ROS-2#s11) | Explica scheduling y concurrencia ROS 2. |

| Fuente | Concepto respaldado |
|---|---|
| [Executors — Jazzy](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Executors.html) | Ejecución de callbacks. |

### <a id="s44"></a>4.4. Logging

ROS 2 ofrece logging con niveles como debug, info, warning, error y fatal. Cada nivel comunica la gravedad esperada; elegirlo bien facilita filtrar salida y distinguir operación normal de un estado que requiere atención.

El logging no sustituye el manejo de errores ni un sistema de métricas. `print` puede ser útil en exploración, pero no ofrece por sí solo las convenciones, niveles y configuración de un logger ROS.

**TODO — demostración C++/Python:** emitir mensajes por nivel y cambiar la verbosidad al ejecutar; mostrar cuándo se ve cada mensaje y cómo una advertencia no detiene automáticamente el nodo.

**En resumen:** registrar contexto útil con nivel apropiado y no confundir log con recuperación.

| Error frecuente | Criterio de corrección |
|---|---|
| Usar error/fatal para mensajes rutinarios. | Reservar severidad para significado real del evento. |

| Contenido relacionado | Relación |
|---|---|
| [Diagnóstico](Ejecucion-avanzada-y-observabilidad-de-ROS-2#s51) | Logs son una evidencia dentro de un diagnóstico por capas. |

| Fuente | Concepto respaldado |
|---|---|
| [Logging and logger configuration](https://docs.ros.org/en/jazzy/Concepts/Intermediate/About-Logging.html) | Niveles y configuración de logging ROS 2. |

## <a id="s5"></a>5. Interfaces y tipos de datos

La interfaz es el contrato de datos que usan los mecanismos del Tema 2. Una definición válida debe expresar con claridad los campos y sus tipos; una interfaz estándar debe preferirse cuando ya representa el dato requerido.

```mermaid
flowchart LR
 A["Tipos estándar"] --> B["msg"]
 A --> C["srv"]
 A --> D["action"]
 E["Paquete de interfaces"] --> F["Generación"] --> G["Uso desde C++ y Python"]
 B --> E
 C --> E
 D --> E
 click A "#s51" "Interfaces estándar"
 click B "#s52" "Mensajes personalizados"
 click C "#s53" "Servicios"
 click D "#s54" "Acciones"
 click F "#s55" "Generación e inspección"
```

### <a id="s51"></a>5.1. Tipos y mensajes estándar

Un mensaje ROS tiene un tipo plenamente cualificado por paquete, espacio de nombres y nombre de interfaz. Sus campos pueden ser primitivos o incluir otras interfaces. El tipo no es solo una etiqueta: determina la estructura de datos que los extremos deben compartir.

Mensajes estándar como `std_msgs/msg/String`, `geometry_msgs/msg/Twist` o `sensor_msgs/msg/LaserScan` expresan convenciones conocidas. Elegir uno depende del significado del dato; usar `String` para serializar estructuras arbitrarias suele perder tipado y claridad.

**TODO — prueba C++/Python:** inspeccionar una interfaz con `ros2 interface show`, rellenarla desde los dos lenguajes y demostrar interoperabilidad de tipo.

**En resumen:** el tipo forma parte del contrato de comunicación, no es decoración del nombre del topic.

| Error frecuente | Criterio de corrección |
|---|---|
| Publicar JSON en `String` cuando existe un tipo con campos definidos. | Preferir una interfaz tipada si el contrato es conocido. |

| Contenido relacionado | Relación |
|---|---|
| [Topics](Comunicacion-y-configuracion-de-aplicaciones#s2) | Publisher y Subscriber deben usar tipos compatibles. |

| Fuente | Concepto respaldado |
|---|---|
| [Standard ROS 2 interfaces](https://docs.ros.org/en/jazzy/Concepts/Basic/About-Interfaces.html) | Tipos y paquetes de interfaces ROS. |

### <a id="s52"></a>5.2. Mensajes personalizados

Un `.msg` define campos y tipos para un mensaje propio. El paquete de interfaces debe incluir reglas de generación para producir soporte utilizable desde las client libraries. Una vez generado, el mensaje se puede consumir desde C++ y Python si ambos usan la misma definición compatible.

Antes de definir un mensaje nuevo, conviene buscar interfaces estándar. Si se crea uno, nombres y campos deben comunicar unidades, marco y significado cuando esos detalles no sean evidentes; el formato no puede reparar un contrato semántico ambiguo.

**TODO — paquete de interfaz:** definir un mensaje pequeño y usarlo desde publisher C++ y subscriber Python y al revés; comprobar `ros2 interface show` y build.

**En resumen:** el `.msg` define estructura; la semántica y unidades también deben documentarse.

| Error frecuente | Criterio de corrección |
|---|---|
| Cambiar la definición sin reconstruir consumidores. | Reconstruir paquetes afectados y confirmar qué versión está activa. |

| Contenido relacionado | Relación |
|---|---|
| [Paquetes y dependencias](#s32) | Las interfaces se organizan y construyen en paquetes. |

| Fuente | Concepto respaldado |
|---|---|
| [Creating custom msg and srv files](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html) | Definición y generación de mensajes personalizados. |

### <a id="s53"></a>5.3. Interfaces de servicio

Un `.srv` separa una petición y una respuesta mediante `---`. La definición describe datos; no implementa por sí sola el servidor ni decide cómo manejar errores de negocio. Esos roles se desarrollan en [Services](Comunicacion-y-configuracion-de-aplicaciones#s4).

Las interfaces estándar son adecuadas para operaciones sencillas ya cubiertas. Un servicio personalizado resulta útil si la petición o respuesta necesita campos propios. Los tipos generados pueden usarse en nodos C++ o Python siempre que ambos paquetes dependan del mismo paquete de interfaces.

**TODO — prueba cruzada:** crear una interfaz con petición y respuesta tipadas; ejecutar servidor C++/cliente Python y servidor Python/cliente C++.

**En resumen:** `.srv` expresa el esquema; el patrón petición/respuesta se implementa en server y client.

| Error frecuente | Criterio de corrección |
|---|---|
| Intentar incluir progreso periódico en la respuesta final de un servicio. | Considerar una action si el trabajo es prolongado o requiere feedback. |

| Contenido relacionado | Relación |
|---|---|
| [Services](Comunicacion-y-configuracion-de-aplicaciones#s4) | Implementa el contrato `.srv`. |

| Fuente | Concepto respaldado |
|---|---|
| [Creating custom interfaces](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html) | Definición y generación de `.srv`. |

### <a id="s54"></a>5.4. Interfaces de acción

Un `.action` agrupa tres esquemas: goal, result y feedback. De esa definición se generan tipos para administrar una tarea con progreso. La interfaz no es una lista de mensajes independientes: forma parte del protocolo de actions de ROS 2.

Una action se usa para tareas que pueden durar y cuyo progreso o cancelación importa. El comportamiento completo de aceptación, ejecución y cancelación se explica en [Actions](Comunicacion-y-configuracion-de-aplicaciones#s5).

**TODO — prueba cruzada:** definir una action de conteo temporal con feedback y result; implementar server/client en C++ y Python y probar una cancelación solicitada.

**En resumen:** `.action` define el contrato de objetivo, progreso y resultado.

| Error frecuente | Criterio de corrección |
|---|---|
| Tratar feedback como resultado final. | Mantener el progreso en feedback y el estado final en result. |

| Contenido relacionado | Relación |
|---|---|
| [Actions](Comunicacion-y-configuracion-de-aplicaciones#s5) | Explica el ciclo operativo que consume esta interfaz. |

| Fuente | Concepto respaldado |
|---|---|
| [Writing an action server and client — Jazzy](https://docs.ros.org/en/jazzy/Tutorials/Intermediate/Writing-an-Action-Server-Client/Cpp.html) | Estructura de action y roles de sus partes. |

### <a id="s55"></a>5.5. Crear e inspeccionar interfaces

Las interfaces personalizadas se construyen como paquetes, a menudo con `ament_cmake`, para generar artefactos que consumen nodos escritos en varios lenguajes. El package manifest y la configuración de build declaran dependencias y generadores. `ros2 interface list/show` permite inspeccionar qué interfaces ve el entorno activo.

Un paquete consumidor puede fallar aunque el archivo fuente exista si el paquete no se construyó, si falta la dependencia o si no se cargó el overlay correcto. Por eso se comprueba la resolución del paquete, la generación y el uso desde un nodo.

**TODO — verificación:** construir un paquete de interfaces y probarlo desde nodos C++ y Python en el workspace overlay; mostrar qué información aporta cada comando de inspección.

**En resumen:** definición, generación, overlay y consumidor deben corresponder a la misma interfaz activa.

| Error frecuente | Criterio de corrección |
|---|---|
| CLI muestra un tipo viejo después de modificar la definición. | Revisar overlay activo y reconstruir paquetes dependientes. |

| Contenido relacionado | Relación |
|---|---|
| [Construcción](#s33) | Los generadores se ejecutan como parte del build. |

| Fuente | Concepto respaldado |
|---|---|
| [Custom interfaces tutorial](https://docs.ros.org/en/jazzy/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html) | Configuración y generación de interfaces. |

## <a id="trabajo-final"></a>Trabajo Final — Primer workspace con nodos e interfaces

El resultado teórico será un diseño mínimo con un nodo C++ y otro Python que intercambien un mensaje tipado, más un servicio cuya interfaz esté en un paquete separado. El lector deberá poder señalar qué paquete contiene cada entidad, qué tipo cruza cada conexión y cómo el overlay hace visibles los ejecutables e interfaces.

**TODO — código y prueba integrada:** crear y construir ambos paquetes, probar publishers/subscribers cruzados y cliente/servidor en lenguajes opuestos, y registrar comandos y salidas observables. **TODO — diagrama:** mostrar workspace, paquetes y flujo. **TODO — vídeo:** enseñar build, ejecución e inspección con CLI; la grabación corresponde al usuario.

## ➡️ Continuación

Sigue con [Comunicación y configuración de aplicaciones](Comunicacion-y-configuracion-de-aplicaciones).
