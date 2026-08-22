<a id="inicio"></a>

# Proyecto Final

> Diseño pedagógico del futuro **robot móvil diferencial ROS 2 + Gazebo** que servirá como culminación de la disciplina. Esta versión **no implementa el proyecto**: define objetivos, arquitectura, conceptos que deberá integrar y criterios de validación para desarrollarlo más adelante sin improvisación.

---

## 📌 Ficha rápida

| Campo | Información |
|---|---|
| Tipo | Proyecto integrador futuro |
| Plataforma | ROS 2 Iron + Ubuntu 22.04 |
| Simulación | Gazebo |
| Robot | Móvil diferencial |
| Estado | Diseño; implementación pendiente |
| Objetivo | Integrar de forma coherente gran parte del temario ROS 2 |
| Disciplinas relacionadas | Gazebo, Métodos Matemáticos, Programación |

---

## 🧭 Antes de leer esta página

El proyecto se sitúa al final de la ruta de aprendizaje. Antes de implementarlo conviene dominar:

- [Workspace y Paquete](https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete)
- [Nodos](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos)
- [Interfaces y Tipos de Datos](https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos)
- [Comunicación en ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2)
- [Parámetros](https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros)
- [Archivo Launch](https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch)
- [Herramientas e Inspección](https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion)
- [TF2](https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2)
- [Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki)

---

<a id="indice"></a>

## 📑 Índice

1. [Objetivo del proyecto](#1-objetivo-del-proyecto)
   - [1.1. Qué debe demostrar](#1-1-que-debe-demostrar)
   - [1.2. Qué no se pretende hacer todavía](#1-2-que-no-se-pretende-hacer-todavia)
2. [Arquitectura prevista](#2-arquitectura-prevista)
   - [2.1. Robot y simulación](#2-1-robot-y-simulacion)
   - [2.2. Nodos ROS 2](#2-2-nodos-ros-2)
3. [Comunicación prevista](#3-comunicacion-prevista)
   - [3.1. Topics](#3-1-topics)
   - [3.2. Services](#3-2-services)
   - [3.3. Actions](#3-3-actions)
4. [Configuración y lanzamiento](#4-configuracion-y-lanzamiento)
   - [4.1. Parámetros y YAML](#4-1-parametros-y-yaml)
   - [4.2. Launch](#4-2-launch)
5. [TF2 y visualización](#5-tf2-y-visualizacion)
   - [5.1. Árbol de frames](#5-1-arbol-de-frames)
   - [5.2. RViz y Gazebo](#5-2-rviz-y-gazebo)
6. [Inspección y diagnóstico](#6-inspeccion-y-diagnostico)
7. [Mapa de conceptos integrados](#7-mapa-de-conceptos-integrados)
8. [Criterios para la futura implementación](#8-criterios-para-la-futura-implementacion)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    PF["Robot diferencial"]
    GZ["Gazebo"]
    N["Nodos"]
    T["Topics + QoS"]
    S["Services"]
    A["Actions"]
    P["Parámetros"]
    L["Launch"]
    TF["TF2"]
    H["Inspección"]

    GZ --> PF
    N --> PF
    T --> PF
    S --> PF
    A --> PF
    P --> PF
    L --> PF
    TF --> PF
    H --> PF
```

---

<a id="1-objetivo-del-proyecto"></a>

# 1. Objetivo del proyecto

## 📚 Bibliografía y enlaces de interés

- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials.html) — Base de mecanismos ROS 2.
- [Gazebo Wiki del ecosistema](https://github.com/IvanCS-Chenfu/Gazebo/wiki) — Simulación y recursos del proyecto.
- [ROS 2 Concepts](https://docs.ros.org/en/iron/Concepts.html) — Referencia para el diseño de componentes.

## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    O["Proyecto Final"] --> I["Integrar conceptos"] --> V["Validarlos en ejecución"] --> D["Diagnosticar el sistema"]
```

<a id="1-1-que-debe-demostrar"></a>

## 1.1. Qué debe demostrar

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM1_1_1["1.1. Qué debe demostrar"]
    RM1_1_1 --> RM1_1_1_1["Integración"]
    RM1_1_1 --> RM1_1_1_2["Semántica"]
    RM1_1_1 --> RM1_1_1_3["Ejecución"]
    RM1_1_1 --> RM1_1_1_4["Validación"]
```


El proyecto debe demostrar que el lector puede pasar de conceptos aislados a un **sistema ROS 2 coherente**. No basta con que aparezca un publisher, un service y una action de manera artificial. Cada mecanismo tendrá una responsabilidad que justifique su semántica.

Ejemplo de intención:

- Los **topics** transportan estado, sensores y comandos periódicos.
- Los **services** realizan operaciones breves y puntuales, como resetear una variable, activar una modalidad o consultar/configurar una propiedad.
- Las **actions** representan una orden de duración apreciable, por ejemplo recorrer una distancia o ejecutar una maniobra, con feedback y cancelación.
- Los **parámetros** configuran valores que no deberían estar codificados como constantes.
- **Launch** arranca el sistema como una unidad reproducible.
- **TF2** describe las relaciones entre robot y sensores.
- Las **herramientas** permiten demostrar que el sistema realmente tiene la arquitectura prevista.

<a id="1-2-que-no-se-pretende-hacer-todavia"></a>

## 1.2. Qué no se pretende hacer todavía

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM2_1_2["1.2. Qué no se pretende hacer todavía"]
    RM2_1_2 --> RM2_1_2_1["No implementar"]
    RM2_1_2 --> RM2_1_2_2["No fijar APIs"]
    RM2_1_2 --> RM2_1_2_3["Diseño previo"]
    RM2_1_2 --> RM2_1_2_4["Fase futura"]
```


En esta fase no se crearán paquetes nuevos, URDF, mundos, plugins, código de navegación ni vídeos. Tampoco se fijarán nombres definitivos de interfaces. Se deja el diseño suficientemente concreto para que la implementación futura tenga una dirección clara, pero sin construir ahora código que probablemente cambiará.

## 📝 Mini resumen del apartado 1

El Proyecto Final es una meta arquitectónica y pedagógica. Su implementación queda deliberadamente para una fase posterior.

---

<a id="2-arquitectura-prevista"></a>

# 2. Arquitectura prevista

## 📚 Bibliografía y enlaces de interés

- [Nodes](https://docs.ros.org/en/iron/Concepts/Basic/About-Nodes.html) — Papel de los nodos.
- [ROS 2 interfaces](https://docs.ros.org/en/iron/Concepts/Basic/About-Interfaces.html) — Contratos de datos.
- [Gazebo](https://github.com/IvanCS-Chenfu/Gazebo/wiki) — Simulación del robot.

## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    SIM["Gazebo"] --> SENS["Sensores simulados"] --> STATE["Nodo de estado"] --> CTRL["Nodo de control"] --> ROB["Base diferencial"]
    CMD["Nodo de órdenes"] --> CTRL
    MGR["Nodo de gestión"] --> CTRL
```

<a id="2-1-robot-y-simulacion"></a>

## 2.1. Robot y simulación

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM3_2_1["2.1. Robot y simulación"]
    RM3_2_1 --> RM3_2_1_1["Robot diferencial"]
    RM3_2_1 --> RM3_2_1_2["Gazebo"]
    RM3_2_1 --> RM3_2_1_3["Sensores"]
    RM3_2_1 --> RM3_2_1_4["Actuadores"]
```


El robot será diferencial porque ofrece una visualización clara y permite centrarse en ROS 2 sin introducir demasiado pronto una pila compleja de control de vuelo. Gazebo aportará un mundo, cinemática/dinámica, sensores y una representación visual inmediata de las órdenes ROS 2.

<a id="2-2-nodos-ros-2"></a>

## 2.2. Nodos ROS 2

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM4_2_2["2.2. Nodos ROS 2"]
    RM4_2_2 --> RM4_2_2_1["Responsabilidades"]
    RM4_2_2 --> RM4_2_2_2["Entradas"]
    RM4_2_2 --> RM4_2_2_3["Salidas"]
    RM4_2_2 --> RM4_2_2_4["Aislamiento"]
```


La implementación futura debería separar responsabilidades, por ejemplo:

| Nodo conceptual | Responsabilidad |
|---|---|
| `robot_command` | recibir órdenes de alto nivel y emitir comandos |
| `robot_state` | agrupar/derivar estado relevante |
| `mission_server` | ejecutar una tarea larga mediante action |
| `robot_manager` | exponer services de configuración o reset |
| componentes de simulación | puente entre Gazebo y ROS 2 según la arquitectura elegida |

Los nombres son provisionales. Lo importante es que cada nodo tenga una frontera explicable.

## 📝 Mini resumen del apartado 2

La arquitectura futura debe ser pequeña pero suficientemente rica para que cada mecanismo ROS 2 aparezca por una razón técnica, no como demostración artificial.

---

<a id="3-comunicacion-prevista"></a>

# 3. Comunicación prevista

## 📚 Bibliografía y enlaces de interés

- [Topics](https://docs.ros.org/en/iron/Concepts/Basic/About-Topics.html)
- [Services](https://docs.ros.org/en/iron/Concepts/Basic/About-Services.html)
- [Actions](https://docs.ros.org/en/iron/Concepts/Basic/About-Actions.html)
- [QoS](https://docs.ros.org/en/iron/Concepts/Intermediate/About-Quality-of-Service-Settings.html)

## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    C["Comunicación"] --> T["Topics: flujo"]
    C --> S["Services: petición corta"]
    C --> A["Actions: tarea larga"]
```

<a id="3-1-topics"></a>

## 3.1. Topics

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM5_3_1["3.1. Topics"]
    RM5_3_1 --> RM5_3_1_1["Publisher"]
    RM5_3_1 --> RM5_3_1_2["Topic"]
    RM5_3_1 --> RM5_3_1_3["Subscriber"]
    RM5_3_1 --> RM5_3_1_4["QoS"]
```


Candidatos: comandos de velocidad, odometría, estado de sensores y telemetría. Cada topic deberá justificar tipo, unidad, frecuencia y QoS.

<a id="3-2-services"></a>

## 3.2. Services

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM6_3_2["3.2. Services"]
    RM6_3_2 --> RM6_3_2_1["Client"]
    RM6_3_2 --> RM6_3_2_2["Request"]
    RM6_3_2 --> RM6_3_2_3["Server"]
    RM6_3_2 --> RM6_3_2_4["Response"]
```


Se prevén **un par de services** sencillos y útiles. Ejemplos posibles: resetear una referencia interna, cambiar un modo de operación que requiera respuesta inmediata o consultar una configuración calculada. La elección definitiva se hará cuando exista código real.

<a id="3-3-actions"></a>

## 3.3. Actions

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM7_3_3["3.3. Actions"]
    RM7_3_3 --> RM7_3_3_1["Goal"]
    RM7_3_3 --> RM7_3_3_2["Feedback"]
    RM7_3_3 --> RM7_3_3_3["Result"]
    RM7_3_3 --> RM7_3_3_4["Cancel"]
```


Una action puede representar “recorrer N metros” o “girar N grados”. Debe incluir goal, feedback periódico, resultado final y cancelación efectiva. No se considerará completa si el servidor acepta cancelación pero ignora `is_canceling()` durante la ejecución.

## 📝 Mini resumen del apartado 3

El proyecto utilizará los tres mecanismos según su semántica: flujo, petición breve y tarea larga.

---

<a id="4-configuracion-y-lanzamiento"></a>

# 4. Configuración y lanzamiento

## 📚 Bibliografía y enlaces de interés

- [Parameters](https://docs.ros.org/en/iron/Concepts/Basic/About-Parameters.html)
- [Launch](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html)
- [Using parameters in a class](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Using-Parameters-In-A-Class-CPP.html)

## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    YAML["YAML"] --> P["Parámetros"] --> N["Nodos"]
    L["Launch"] --> N
    L --> G["Gazebo"]
```

<a id="4-1-parametros-y-yaml"></a>

## 4.1. Parámetros y YAML

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM8_4_1["4.1. Parámetros y YAML"]
    RM8_4_1 --> RM8_4_1_1["Declarar"]
    RM8_4_1 --> RM8_4_1_2["Configurar"]
    RM8_4_1 --> RM8_4_1_3["YAML"]
    RM8_4_1 --> RM8_4_1_4["Validar"]
```


Velocidades máximas, tolerancias, frecuencias u otras configuraciones deberán vivir en parámetros cuando tenga sentido. El YAML permitirá reproducir configuraciones sin modificar código.

<a id="4-2-launch"></a>

## 4.2. Launch

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM9_4_2["4.2. Launch"]
    RM9_4_2 --> RM9_4_2_1["Acciones"]
    RM9_4_2 --> RM9_4_2_2["Argumentos"]
    RM9_4_2 --> RM9_4_2_3["Composición"]
    RM9_4_2 --> RM9_4_2_4["Arranque"]
```


El proyecto deberá poder arrancarse con un número reducido de comandos, idealmente un launch principal que incluya simulación y nodos propios o varios launch files bien compuestos. Namespaces, argumentos y remappings se usarán solo donde aporten valor.

## 📝 Mini resumen del apartado 4

Configuración y ejecución reproducible son requisitos del proyecto, no mejoras opcionales.

---

<a id="5-tf2-y-visualizacion"></a>

# 5. TF2 y visualización

## 📚 Bibliografía y enlaces de interés

- [tf2 tutorials](https://docs.ros.org/en/iron/Tutorials/Intermediate/Tf2/Tf2-Main.html)
- [REP 105](https://www.ros.org/reps/rep-0105.html)
- [Matrices de Transformación](https://github.com/IvanCS-Chenfu/M-todos-Matem-ticos/wiki/Matrices-de-Transformaci%C3%B3n)

## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    MAP["map"] --> ODOM["odom"] --> BASE["base_link"]
    BASE --> LIDAR["laser_link"]
    BASE --> CAM["camera_link"]
```

<a id="5-1-arbol-de-frames"></a>

## 5.1. Árbol de frames

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM10_5_1["5.1. Árbol de frames"]
    RM10_5_1 --> RM10_5_1_1["map"]
    RM10_5_1 --> RM10_5_1_2["odom"]
    RM10_5_1 --> RM10_5_1_3["base_link"]
    RM10_5_1 --> RM10_5_1_4["sensores"]
```


El árbol definitivo dependerá del modelo Gazebo, pero deberá respetar una estructura coherente y permitir inspección con TF2. La teoría matemática de transformaciones no se duplicará aquí.

<a id="5-2-rviz-y-gazebo"></a>

## 5.2. RViz y Gazebo

### 🧠 Mapa del subapartado

```mermaid
flowchart LR
    RM11_5_2["5.2. RViz y Gazebo"]
    RM11_5_2 --> RM11_5_2_1["Gazebo"]
    RM11_5_2 --> RM11_5_2_2["RViz"]
    RM11_5_2 --> RM11_5_2_3["TF"]
    RM11_5_2 --> RM11_5_2_4["Sensores"]
```


Gazebo mostrará el comportamiento físico y RViz podrá mostrar frames, sensores y otras representaciones ROS. La combinación hace el proyecto especialmente útil como demostración visual.

## 📝 Mini resumen del apartado 5

TF2 conecta la geometría del robot con los datos que viajan por ROS 2 y permite que distintas fuentes compartan referencias espaciales.

---

<a id="6-inspeccion-y-diagnostico"></a>

# 6. Inspección y diagnóstico

## 📚 Bibliografía y enlaces de interés

- [ROS 2 CLI tools](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html)
- [ros2doctor](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Getting-Started-With-Ros2doctor.html)
- [rosbag2](https://docs.ros.org/en/iron/Tutorials/Advanced/Recording-A-Bag-From-Your-Own-Node-Py.html)

## 🧠 Mapa del apartado 6

```mermaid
flowchart LR
    RUN["Sistema"] --> GRAPH["rqt_graph"]
    RUN --> CLI["ros2 ..."]
    RUN --> BAG["rosbag2"]
    RUN --> DOC["ros2 doctor"]
```

La demostración futura debe incluir una lista de pruebas reproducibles: observar nodos, comprobar tipos y QoS de topics, invocar services, enviar/cancelar goals, inspeccionar parámetros, visualizar TF y registrar una ejecución.

## 📝 Mini resumen del apartado 6

Un proyecto ROS 2 no se considera terminado únicamente porque “el robot se mueve”: debe poder explicarse y verificarse desde las herramientas del ecosistema.

---

<a id="7-mapa-de-conceptos-integrados"></a>

# 7. Mapa de conceptos integrados

## 📚 Bibliografía y enlaces de interés

- [ROS 2 Concepts](https://docs.ros.org/en/iron/Concepts.html)
- [Gazebo Wiki](https://github.com/IvanCS-Chenfu/Gazebo/wiki)
- [ROS2 Wiki — Home](https://github.com/IvanCS-Chenfu/ROS2/wiki)

## 🧠 Mapa del apartado 7

```mermaid
flowchart LR
    PF["Proyecto Final"]
    W["Workspace"] --> PF
    N["Nodos"] --> PF
    I["Interfaces"] --> PF
    T["Topics"] --> PF
    Q["QoS"] --> PF
    S["Services"] --> PF
    A["Actions"] --> PF
    P["Parámetros"] --> PF
    L["Launch"] --> PF
    H["Herramientas"] --> PF
    TF["TF2"] --> PF
    G["Gazebo"] --> PF

    click W "https://github.com/IvanCS-Chenfu/ROS2/wiki/Workspace-y-Paquete" "Workspace"
    click N "https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos" "Nodos"
    click I "https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos" "Interfaces"
    click T "https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2" "Comunicación"
    click P "https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros" "Parámetros"
    click L "https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch" "Launch"
    click H "https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion" "Herramientas"
    click TF "https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2" "TF2"
    click G "https://github.com/IvanCS-Chenfu/Gazebo/wiki" "Gazebo"
```

## 📝 Mini resumen del apartado 7

El proyecto está diseñado como punto de convergencia del temario, no como una hoja desconectada al final.

---

<a id="8-criterios-para-la-futura-implementacion"></a>

# 8. Criterios para la futura implementación

## 📚 Bibliografía y enlaces de interés

- [ROS 2 Tutorials](https://docs.ros.org/en/iron/Tutorials.html)
- [ROS 2 Concepts](https://docs.ros.org/en/iron/Concepts.html)
- [Guía de hojas explicativas](https://github.com/IvanCS-Chenfu/IvanCS-Chenfu/blob/main/03_guia_hoja_explicativa.md)

## 🧠 Mapa del apartado 8

```mermaid
flowchart LR
    D["Diseñar"] --> C["Implementar"] --> T["Probar"] --> O["Observar"] --> DOC["Documentar"]
```

Cuando se implemente:

- no reutilizar automáticamente el código `legacy` como si fuera canónico;
- escribir primero interfaces y responsabilidades;
- mantener un paquete de interfaces compartidas si se requieren tipos personalizados;
- asegurar cancelación real en actions;
- evitar listas anidadas o acciones mal compuestas en Launch;
- declarar todas las dependencias en `package.xml`/build system;
- acompañar cada bloque de código de explicación y validación;
- crear imagen/GIF/vídeo solo cuando muestre un resultado real;
- actualizar Home, mapas, enlaces y conexiones cuando el proyecto exista.

> **TODO:** desarrollar este proyecto únicamente en una fase posterior.

## 📝 Mini resumen del apartado 8

La implementación futura deberá tratar la arquitectura, pruebas y documentación como una única tarea de ingeniería.

---

[⬆️ Volver al índice](#indice)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
