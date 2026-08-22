<a id="inicio"></a>

# Introducción a ROS 2

> Hoja conceptual para construir un **modelo mental de ROS 2** antes de programar: qué problema resuelve, qué es el ROS Graph, cómo se organiza un sistema distribuido y qué papel tienen nodos, interfaces, middleware y herramientas.

> [!WARNING]
> La distribución usada en toda la wiki es **ROS 2 Iron Irwini sobre Ubuntu 22.04**. Iron está EOL, pero se conserva deliberadamente como entorno de referencia del proyecto.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Disciplina | Robótica / software distribuido |
| Tema | Fundamentos de ROS 2 |
| Nivel | Básico |
| Requisitos | Terminal básica; no exige experiencia previa con ROS |
| Lenguajes | Independiente de lenguaje; ejemplos posteriores usan C++ y Python |
| Conceptos clave | nodo, ROS Graph, topic, service, action, interface, QoS, RMW, DDS |
| Aplicaciones | integración de sensores, control, navegación, percepción y simulación |

---

## 🧭 Antes de leer esta página

No necesitas dominar C++ ni Python para comprender la arquitectura. Cuando aparezcan conceptos lingüísticos se enlazarán a la wiki de [Programación](https://github.com/IvanCS-Chenfu/Programacion/wiki).

---

<a id="indice"></a>

## 📑 Índice

1. [El problema que intenta resolver ROS 2](#1-el-problema-que-intenta-resolver-ros-2)
   - [1.1. De programa monolítico a sistema distribuido](#1-1-de-programa-monolitico-a-sistema-distribuido)
   - [1.2. Separación de responsabilidades](#1-2-separacion-de-responsabilidades)
2. [Qué es y qué no es ROS 2](#2-que-es-y-que-no-es-ros-2)
   - [2.1. Un framework de robótica](#2-1-un-framework-de-robotica)
   - [2.2. No es un sistema operativo](#2-2-no-es-un-sistema-operativo)
3. [ROS Graph](#3-ros-graph)
   - [3.1. Entidades del grafo](#3-1-entidades-del-grafo)
   - [3.2. Discovery](#3-2-discovery)
4. [Capas de software](#4-capas-de-software)
   - [4.1. Aplicación y client libraries](#4-1-aplicacion-y-client-libraries)
   - [4.2. rcl y RMW](#4-2-rcl-y-rmw)
   - [4.3. DDS y otras implementaciones](#4-3-dds-y-otras-implementaciones)
5. [Los tres patrones de comunicación](#5-los-tres-patrones-de-comunicacion)
   - [5.1. Topics](#5-1-topics)
   - [5.2. Services](#5-2-services)
   - [5.3. Actions](#5-3-actions)
6. [Configuración, lanzamiento e inspección](#6-configuracion-lanzamiento-e-inspeccion)
   - [6.1. Parámetros](#6-1-parametros)
   - [6.2. Launch](#6-2-launch)
   - [6.3. Herramientas](#6-3-herramientas)
7. [Cómo pensar un sistema ROS 2](#7-como-pensar-un-sistema-ros-2)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    R["ROS 2"]
    G["ROS Graph"]
    N["Nodos"]
    I["Interfaces"]
    C["Comunicación"]
    CFG["Configuración"]
    EX["Ejecución"]
    OBS["Inspección"]
    MW["RMW / DDS"]

    R --> G
    G --> N
    N --> I
    I --> C
    C --> MW
    N --> CFG
    CFG --> EX
    EX --> OBS

    click N "https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos" "Abrir Nodos"
    click I "https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos" "Abrir Interfaces"
    click C "https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2" "Abrir Comunicación"
    click CFG "https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros" "Abrir Parámetros"
    click EX "https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch" "Abrir Launch"
    click OBS "https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion" "Abrir Herramientas"
```

---

<a id="1-el-problema-que-intenta-resolver-ros-2"></a>

# 1. El problema que intenta resolver ROS 2

## 📚 Bibliografía y enlaces de interés

- [ROS 2 Concepts — Iron](https://docs.ros.org/en/iron/Concepts.html) — Índice oficial de conceptos.
- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/index.html) — Documentación de la distribución usada en la wiki.
- [ROS 2 design, architecture and uses](https://arxiv.org/abs/2211.07752) — Visión de arquitectura y decisiones de diseño.

## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    A["Robot complejo"] --> B["Responsabilidades separadas"] --> C["Procesos independientes"] --> D["Interfaces explícitas"] --> E["Sistema observable"]
```

<a id="1-1-de-programa-monolitico-a-sistema-distribuido"></a>

## 1.1. De programa monolítico a sistema distribuido

Un robot real rara vez puede describirse cómodamente como un único programa. Incluso un robot móvil sencillo puede necesitar simultáneamente adquisición de LiDAR, cámara, odometría, estimación de estado, planificación, control, interfaz de usuario y registro de datos. Si todo se concentra en un único ejecutable, cada modificación tiende a afectar al resto del sistema y resulta difícil sustituir componentes.

ROS 2 propone separar esas responsabilidades en **nodos** que se comunican mediante contratos explícitos. Un nodo no necesita conocer la implementación interna del otro: necesita conocer **qué interfaz ofrece** y **cómo acceder a ella**.

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    M["Programa monolítico"] --> S["Separar funciones"] --> N["Nodos"] --> I["Interfaces"] --> R["Reutilización"]
```

### 💡 Ideas importantes

- Separar procesos no es un fin por sí mismo; permite aislar responsabilidades y sustituir componentes.
- La comunicación explícita hace visible la arquitectura.
- Un sistema distribuido añade complejidad: nombres, discovery, QoS, sincronización y diagnóstico pasan a ser parte del diseño.

### 📝 Mini resumen

ROS 2 ayuda a convertir un robot complejo en un conjunto de componentes observables y reemplazables, conectados mediante mecanismos de comunicación definidos.

<a id="1-2-separacion-de-responsabilidades"></a>

## 1.2. Separación de responsabilidades

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM1_1_2["1.2. Separación de responsabilidades"]
    RM1_1_2 --> RM1_1_2_1["Responsabilidad"]
    RM1_1_2 --> RM1_1_2_2["Frontera"]
    RM1_1_2 --> RM1_1_2_3["Interfaz"]
    RM1_1_2 --> RM1_1_2_4["Reutilización"]
```


Una división razonable para un robot diferencial podría ser:

```mermaid
flowchart LR
    S["Sensores"] --> E["Estimación"] --> P["Planificación"] --> C["Control"] --> A["Actuadores"]
    UI["Interfaz"] --> P
    LOG["Registro"] --- S
    LOG --- E
    LOG --- C
```

Este diagrama no prescribe cuántos nodos deben existir. Una mala arquitectura también puede fragmentar en exceso. La pregunta útil es: **¿qué responsabilidad tiene sentido ejecutar, probar, sustituir o reiniciar de forma independiente?**

### ⚠️ Error común

Crear “un nodo por función” de manera mecánica puede generar cientos de componentes sin una frontera conceptual clara. La división debe responder a responsabilidades, frecuencia de ejecución, aislamiento, reutilización y requisitos de fallo.

## 📝 Mini resumen del apartado 1

- ROS 2 aborda la integración de muchos componentes de un robot.
- La separación correcta facilita pruebas, reutilización y observación.
- Distribuir el software introduce nuevos problemas que deben diseñarse conscientemente.

---

<a id="2-que-es-y-que-no-es-ros-2"></a>

# 2. Qué es y qué no es ROS 2

## 📚 Bibliografía y enlaces de interés

- [ROS 2 Documentation](https://docs.ros.org/en/iron/index.html) — Referencia oficial.
- [ROS 2 Concepts](https://docs.ros.org/en/iron/Concepts.html) — Conceptos fundamentales.
- [REP 2000](https://www.ros.org/reps/rep-2000.html) — Plataformas objetivo por distribución.

## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    R["ROS 2"] --> L["Librerías"]
    R --> T["Herramientas"]
    R --> C["Convenciones"]
    R --> M["Middleware"]
    R -. no es .-> OS["Sistema operativo"]
```

<a id="2-1-un-framework-de-robotica"></a>

## 2.1. Un framework de robótica

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM2_2_1["2.1. Un framework de robótica"]
    RM2_2_1 --> RM2_2_1_1["Librerías"]
    RM2_2_1 --> RM2_2_1_2["Herramientas"]
    RM2_2_1 --> RM2_2_1_3["Convenciones"]
    RM2_2_1 --> RM2_2_1_4["Middleware"]
```


ROS 2 reúne bibliotecas de cliente, interfaces estándar, herramientas de construcción, una CLI, utilidades de lanzamiento, logging, parámetros, transformación de coordenadas y middleware. El valor no está en una única librería, sino en que todos esos elementos comparten convenciones.

<a id="2-2-no-es-un-sistema-operativo"></a>

## 2.2. No es un sistema operativo

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM3_2_2["2.2. No es un sistema operativo"]
    RM3_2_2 --> RM3_2_2_1["Ubuntu/Linux"]
    RM3_2_2 --> RM3_2_2_2["Procesos"]
    RM3_2_2 --> RM3_2_2_3["ROS 2 encima"]
    RM3_2_2 --> RM3_2_2_4["Separación de capas"]
```


Ubuntu continúa gestionando procesos, memoria, red, archivos y dispositivos. ROS 2 se ejecuta **encima** del sistema operativo. El nombre histórico “Robot Operating System” puede inducir a pensar lo contrario.

### 💡 Idea importante

Cuando un error pertenece a permisos, rutas, procesos o paquetes del sistema, probablemente se diagnostica primero como un problema de Linux; cuando pertenece al grafo, interfaces o middleware, se diagnostica como un problema ROS 2.

## 📝 Mini resumen del apartado 2

ROS 2 es un ecosistema de software y middleware para robótica, no un reemplazo del sistema operativo.

---

<a id="3-ros-graph"></a>

# 3. ROS Graph

## 📚 Bibliografía y enlaces de interés

- [Understanding ROS 2 nodes](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html) — Nodos y comandos de inspección.
- [Understanding topics](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html) — Topics y endpoints.
- [Understanding services](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Services/Understanding-ROS2-Services.html) — Servicios.
- [Understanding actions](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html) — Acciones.

## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    G["ROS Graph"] --> N["Nodos"]
    G --> T["Topics"]
    G --> S["Services"]
    G --> A["Actions"]
    G --> P["Parámetros"]
```

<a id="3-1-entidades-del-grafo"></a>

## 3.1. Entidades del grafo

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM4_3_1["3.1. Entidades del grafo"]
    RM4_3_1 --> RM4_3_1_1["Nodos"]
    RM4_3_1 --> RM4_3_1_2["Topics"]
    RM4_3_1 --> RM4_3_1_3["Services"]
    RM4_3_1 --> RM4_3_1_4["Actions"]
```


El **ROS Graph** es la red lógica de entidades ROS 2 activas. Desde terminal se puede observar, por ejemplo:

```bash
ros2 node list
ros2 topic list
ros2 service list
ros2 action list
```

El grafo es dinámico: cambia cuando aparecen o desaparecen procesos. Esto permite arrancar componentes por separado y descubrirse durante la ejecución.

<a id="3-2-discovery"></a>

## 3.2. Discovery

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM5_3_2["3.2. Discovery"]
    RM5_3_2 --> RM5_3_2_1["Participantes"]
    RM5_3_2 --> RM5_3_2_2["Descubrimiento"]
    RM5_3_2 --> RM5_3_2_3["Domain"]
    RM5_3_2 --> RM5_3_2_4["Red"]
```


En ROS 2 los participantes se descubren mediante el middleware. Para el principiante la consecuencia más importante es que **no existe un ROS Master central equivalente al de ROS 1**. Dos nodos pueden fallar al descubrirse por red, dominio, configuración RMW o políticas de discovery aunque ambos estén ejecutándose correctamente.

### ⚠️ Errores comunes

| Síntoma | Posible causa | Primer diagnóstico |
|---|---|---|
| ambos nodos funcionan pero no se ven | `ROS_DOMAIN_ID` diferente | `printenv ROS_DOMAIN_ID` |
| se ven localmente pero no entre equipos | red/firewall/discovery | comparar red y RMW |
| aparece el topic pero no llegan datos | QoS incompatible | `ros2 topic info -v` |

## 📝 Mini resumen del apartado 3

El ROS Graph es el mapa dinámico del sistema. Aprender a inspeccionarlo es tan importante como aprender a programar nodos.

---

<a id="4-capas-de-software"></a>

# 4. Capas de software

## 📚 Bibliografía y enlaces de interés

- [ROS 2 middleware implementations](https://docs.ros.org/en/iron/Concepts/Intermediate/About-Different-Middleware-Vendors.html) — Implementaciones de middleware.
- [About ROS 2 client libraries](https://docs.ros.org/en/iron/Concepts/Basic/About-Client-Libraries.html) — Librerías de cliente.
- [About ROS 2 interfaces](https://docs.ros.org/en/iron/Concepts/Basic/About-Interfaces.html) — Interfaces y generación de tipos.

## 🧠 Mapa del apartado 4

```mermaid
flowchart TB
    APP["Aplicación"] --> RCLCPP["rclcpp / rclpy"] --> RCL["rcl"] --> RMW["RMW"] --> DDS["Middleware / DDS"] --> NET["Red / transporte"]
```

<a id="4-1-aplicacion-y-client-libraries"></a>

## 4.1. Aplicación y client libraries

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM6_4_1["4.1. Aplicación y client libraries"]
    RM6_4_1 --> RM6_4_1_1["Aplicación"]
    RM6_4_1 --> RM6_4_1_2["rclcpp/rclpy"]
    RM6_4_1 --> RM6_4_1_3["rcl"]
    RM6_4_1 --> RM6_4_1_4["RMW"]
```


La mayor parte del código de esta wiki utilizará `rclcpp` en C++ o `rclpy` en Python. Ambas expresan conceptos equivalentes, aunque no son APIs idénticas.

<a id="4-2-rcl-y-rmw"></a>

## 4.2. `rcl` y RMW

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM7_4_2["4.2. `rcl` y RMW"]
    RM7_4_2 --> RM7_4_2_1["Client library"]
    RM7_4_2 --> RM7_4_2_2["rcl"]
    RM7_4_2 --> RM7_4_2_3["RMW"]
    RM7_4_2 --> RM7_4_2_4["Middleware"]
```


Las capas inferiores permiten que las librerías de cliente no dependan directamente de una única implementación de middleware. El programador normal no llama directamente a RMW para publicar un `Twist`, pero comprender la capa ayuda a diagnosticar discovery, QoS o cambios de proveedor.

<a id="4-3-dds-y-otras-implementaciones"></a>

## 4.3. DDS y otras implementaciones

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM8_4_3["4.3. DDS y otras implementaciones"]
    RM8_4_3 --> RM8_4_3_1["RMW"]
    RM8_4_3 --> RM8_4_3_2["DDS"]
    RM8_4_3 --> RM8_4_3_3["QoS"]
    RM8_4_3 --> RM8_4_3_4["Discovery"]
```


ROS 2 suele apoyarse en implementaciones DDS, aunque el diseño de RMW desacopla la API superior. El lector no necesita estudiar DDS antes de crear un publisher; sí debe saber que QoS y discovery tienen raíces en esta capa.

## 📝 Mini resumen del apartado 4

El código de aplicación utiliza APIs de alto nivel, pero la comunicación termina pasando por capas inferiores. Esta separación explica por qué puede cambiarse de RMW sin reescribir toda la aplicación.

---

<a id="5-los-tres-patrones-de-comunicacion"></a>

# 5. Los tres patrones de comunicación

## 📚 Bibliografía y enlaces de interés

- [Topics](https://docs.ros.org/en/iron/Concepts/Basic/About-Topics.html) — Comunicación publish/subscribe.
- [Services](https://docs.ros.org/en/iron/Concepts/Basic/About-Services.html) — Petición/respuesta.
- [Actions](https://docs.ros.org/en/iron/Concepts/Basic/About-Actions.html) — Objetivos de larga duración.
- [QoS](https://docs.ros.org/en/iron/Concepts/Intermediate/About-Quality-of-Service-Settings.html) — Políticas de entrega.

## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    C["Necesidad de comunicación"] --> T["Flujo continuo → Topic"]
    C --> S["Petición corta → Service"]
    C --> A["Tarea larga con progreso → Action"]
```

<a id="5-1-topics"></a>

## 5.1. Topics

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM9_5_1["5.1. Topics"]
    RM9_5_1 --> RM9_5_1_1["Publisher"]
    RM9_5_1 --> RM9_5_1_2["Topic"]
    RM9_5_1 --> RM9_5_1_3["Subscriber"]
    RM9_5_1 --> RM9_5_1_4["QoS"]
```


Adecuados para flujos de datos: sensores, estado, comandos periódicos. Un publisher no llama directamente a un subscriber concreto; publica en un nombre de topic y los subscribers compatibles reciben según discovery y QoS.

<a id="5-2-services"></a>

## 5.2. Services

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM10_5_2["5.2. Services"]
    RM10_5_2 --> RM10_5_2_1["Client"]
    RM10_5_2 --> RM10_5_2_2["Request"]
    RM10_5_2 --> RM10_5_2_3["Server"]
    RM10_5_2 --> RM10_5_2_4["Response"]
```


Adecuados para operaciones breves de petición/respuesta: resetear una estimación, consultar un valor, activar una función. El cliente espera una respuesta asociada a su petición.

<a id="5-3-actions"></a>

## 5.3. Actions

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM11_5_3["5.3. Actions"]
    RM11_5_3 --> RM11_5_3_1["Goal"]
    RM11_5_3 --> RM11_5_3_2["Feedback"]
    RM11_5_3 --> RM11_5_3_3["Result"]
    RM11_5_3 --> RM11_5_3_4["Cancel"]
```


Adecuadas para tareas que duran tiempo y necesitan feedback, resultado y cancelación. Por ejemplo, “recorre una distancia”, “navega a una pose” o “ejecuta una secuencia”.

### ⚠️ Error común

Elegir un service para una tarea de treinta segundos obliga a modelar mal el progreso o bloquear al cliente. Elegir una action para leer un valor instantáneo añade complejidad innecesaria.

## 📝 Mini resumen del apartado 5

Topics, services y actions no compiten: representan semánticas diferentes. La hoja de [Comunicación en ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2) desarrolla cada una en profundidad.

---

<a id="6-configuracion-lanzamiento-e-inspeccion"></a>

# 6. Configuración, lanzamiento e inspección

## 📚 Bibliografía y enlaces de interés

- [Parameters](https://docs.ros.org/en/iron/Concepts/Basic/About-Parameters.html) — Configuración de nodos.
- [Launch](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html) — Arranque coordinado.
- [ROS 2 CLI](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html) — Herramientas básicas de inspección.

## 🧠 Mapa del apartado 6

```mermaid
flowchart LR
    N["Nodo"] --> P["Parámetros"] --> L["Launch"] --> R["Sistema ejecutándose"] --> H["Herramientas de inspección"]
```

<a id="6-1-parametros"></a>

## 6.1. Parámetros

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM12_6_1["6.1. Parámetros"]
    RM12_6_1 --> RM12_6_1_1["Declarar"]
    RM12_6_1 --> RM12_6_1_2["Configurar"]
    RM12_6_1 --> RM12_6_1_3["YAML"]
    RM12_6_1 --> RM12_6_1_4["Validar"]
```


Permiten configurar comportamiento sin recompilar. Cada parámetro pertenece al contexto de un nodo y puede declararse, describirse, cargarse desde YAML o modificarse durante la ejecución si el nodo lo acepta.

<a id="6-2-launch"></a>

## 6.2. Launch

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM13_6_2["6.2. Launch"]
    RM13_6_2 --> RM13_6_2_1["Acciones"]
    RM13_6_2 --> RM13_6_2_2["Argumentos"]
    RM13_6_2 --> RM13_6_2_3["Composición"]
    RM13_6_2 --> RM13_6_2_4["Arranque"]
```


Un launch file describe cómo iniciar varios componentes, con argumentos, parámetros, namespaces, remappings, inclusiones y condiciones. Es la transición desde “ejecuto nodos sueltos” a “arranco un sistema”.

<a id="6-3-herramientas"></a>

## 6.3. Herramientas

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM14_6_3["6.3. Herramientas"]
    RM14_6_3 --> RM14_6_3_1["CLI"]
    RM14_6_3 --> RM14_6_3_2["RQt/RViz"]
    RM14_6_3 --> RM14_6_3_3["rosbag2"]
    RM14_6_3 --> RM14_6_3_4["Diagnóstico"]
```


La CLI, RQt, RViz, rosbag2 y `ros2 doctor` permiten inspeccionar la arquitectura mientras se ejecuta. En ROS 2, **observabilidad y depuración son parte del aprendizaje**, no un apéndice.

## 📝 Mini resumen del apartado 6

Un sistema ROS 2 útil no solo se programa: se configura, se lanza y se observa.

---

<a id="7-como-pensar-un-sistema-ros-2"></a>

# 7. Cómo pensar un sistema ROS 2

## 📚 Bibliografía y enlaces de interés

- [ROS 2 Concepts](https://docs.ros.org/en/iron/Concepts.html) — Referencia general.
- [ROS 2 Tutorials](https://docs.ros.org/en/iron/Tutorials.html) — Ejercicios progresivos.
- [ROS 2 Quality Guide](https://docs.ros.org/en/iron/The-ROS2-Project/Contributing/Quality-Guide.html) — Contexto sobre calidad del ecosistema.

## 🧠 Mapa del apartado 7

```mermaid
flowchart LR
    Q1["¿Qué responsabilidad? "] --> Q2["¿Qué datos intercambia?"] --> Q3["¿Topic, Service o Action?"] --> Q4["¿Qué QoS?"] --> Q5["¿Qué parámetros?"] --> Q6["¿Cómo se lanza?"] --> Q7["¿Cómo se inspecciona?"]
```

Cuando diseñes un componente, evita empezar por “¿qué clase escribo?”. Empieza por el comportamiento del sistema:

1. **Responsabilidad:** qué debe hacer el componente y qué no.
2. **Entradas y salidas:** qué información consume y produce.
3. **Semántica temporal:** flujo continuo, petición breve o tarea larga.
4. **Contrato:** interfaz y unidades de cada campo.
5. **Fiabilidad:** QoS, frecuencia y tolerancia a pérdida.
6. **Configuración:** qué debe ser parámetro en lugar de constante de código.
7. **Ejecución:** cómo arranca y con qué namespace/remapping.
8. **Observabilidad:** cómo verificarás desde CLI/RQt/RViz que hace lo esperado.

### 💡 Ideas importantes

- ROS 2 es una arquitectura, no una colección de comandos aislados.
- El grafo y las interfaces deben poder explicarse antes de programar.
- Elegir correctamente el patrón de comunicación evita diseños frágiles.
- Una aplicación que no puede inspeccionarse será difícil de depurar.

## 📝 Mini resumen del apartado 7

- Diseñar ROS 2 empieza por responsabilidades e interfaces, no por la sintaxis de una clase.
- La semántica temporal determina si corresponde Topic, Service o Action.
- QoS, parámetros, Launch y observabilidad deben pensarse como parte del sistema desde el principio.
- Un diseño que puede explicarse con su grafo y validarse desde herramientas es mucho más fácil de mantener.

### ➡️ Siguiente lectura recomendada

[Instalación →](https://github.com/IvanCS-Chenfu/ROS2/wiki/Instalacion)

---

[⬆️ Volver al índice](#indice)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
