<a id="inicio"></a>

# Herramientas e Inspección

> ROS 2 incorpora herramientas para observar el grafo sin abrir el código fuente. Esta hoja organiza la CLI, RQt, `ros2 doctor` y `rosbag2` por la pregunta que intenta resolver el usuario.

---

## 📌 Ficha rápida

| Herramienta | Uso |
|---|---|
| `ros2 ...` | CLI principal |
| `rqt_graph` | visualizar relaciones del grafo |
| `ros2 doctor` | diagnosticar entorno |
| `ros2 bag` | grabar/reproducir datos |
| RViz2 | visualización 3D (se usa especialmente con TF2/sensores) |

---

## 🧭 Antes de leer esta página

Esta hoja funciona también como referencia rápida. Los conceptos se explican en sus hojas canónicas: [Nodos](https://github.com/IvanCS-Chenfu/ROS2/wiki/Nodos), [Interfaces](https://github.com/IvanCS-Chenfu/ROS2/wiki/Interfaces-y-Tipos-de-Datos), [Comunicación](https://github.com/IvanCS-Chenfu/ROS2/wiki/Comunicacion-en-ROS2), [Parámetros](https://github.com/IvanCS-Chenfu/ROS2/wiki/Par%C3%A1metros) y [Launch](https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch).

---

<a id="indice"></a>

## 📑 Índice

1. [Estructura de la CLI](#1-estructura-de-la-cli)
2. [Inspeccionar nodos](#2-inspeccionar-nodos)
3. [Inspeccionar topics](#3-inspeccionar-topics)
4. [Inspeccionar services](#4-inspeccionar-services)
5. [Inspeccionar actions](#5-inspeccionar-actions)
6. [Inspeccionar interfaces](#6-inspeccionar-interfaces)
7. [Inspeccionar parámetros](#7-inspeccionar-parametros)
8. [Paquetes, ejecución y Launch](#8-paquetes-ejecucion-y-launch)
9. [RQt y `rqt_graph`](#9-rqt-y-rqt-graph)
10. [`ros2 doctor`](#10-ros2-doctor)
11. [`rosbag2`](#11-rosbag2)
12. [Discovery, `ROS_DOMAIN_ID` y diagnóstico](#12-discovery-ros-domain-id-y-diagnostico)
13. [Flujo de depuración recomendado](#13-flujo-de-depuracion-recomendado)
14. [Playbook de diagnóstico reproducible](#playbook-diagnostico)

---

## 🧠 Mapa mental general de la hoja

```mermaid
flowchart LR
    H["Herramientas e Inspección"]
    H --> A1["1. Estructura de la CLI"]
    click A1 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion#1-estructura-de-la-cli" "Ir a 1"
    H --> A2["2. Inspeccionar nodos"]
    click A2 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion#2-inspeccionar-nodos" "Ir a 2"
    H --> A3["3. Inspeccionar topics"]
    click A3 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion#3-inspeccionar-topics" "Ir a 3"
    H --> A4["4. Inspeccionar services"]
    click A4 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion#4-inspeccionar-services" "Ir a 4"
    H --> A5["5. Inspeccionar actions"]
    click A5 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion#5-inspeccionar-actions" "Ir a 5"
    H --> A6["6. Inspeccionar interfaces"]
    click A6 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion#6-inspeccionar-interfaces" "Ir a 6"
    H --> A7["7. Inspeccionar parámetros"]
    click A7 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion#7-inspeccionar-parametros" "Ir a 7"
    H --> A8["8. Paquetes, ejecución y Launch"]
    click A8 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion#8-paquetes-ejecucion-y-launch" "Ir a 8"
    H --> A9["9. RQt y `rqt_graph`"]
    click A9 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion#9-rqt-y-rqt-graph" "Ir a 9"
    H --> A10["10. `ros2 doctor`"]
    click A10 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion#10-ros2-doctor" "Ir a 10"
    H --> A11["11. `rosbag2`"]
    click A11 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion#11-rosbag2" "Ir a 11"
    H --> A12["12. Discovery, `ROS_DOMAIN_ID` y diagnóstico"]
    click A12 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion#12-discovery-ros-domain-id-y-diagnostico" "Ir a 12"
    H --> A13["13. Flujo de depuración recomendado"]
    click A13 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion#13-flujo-de-depuracion-recomendado" "Ir a 13"
    H --> A14["14. Playbook de diagnóstico reproducible"]
    click A14 "https://github.com/IvanCS-Chenfu/ROS2/wiki/Herramientas-e-Inspeccion#playbook-diagnostico" "Ir a 14"
```
---


<a id="1-estructura-de-la-cli"></a>

# 1. Estructura de la CLI

## 📚 Bibliografía y enlaces de interés

- [ROS 2 command line tools](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html) — Tutoriales oficiales de la CLI.
- [ros2cli](https://github.com/ros2/ros2cli) — Implementación de la CLI ROS 2.


- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 1

```mermaid
flowchart LR
    S1["1. Estructura de la CLI"]
    S1 --> S1_1["Concepto"]
    S1 --> S1_2["Configuración"]
    S1 --> S1_3["Ejecución"]
    S1 --> S1_4["Verificación"]
```
Ayuda general:

```bash
ros2 --help
```

Ayuda de un subcomando:

```bash
ros2 topic --help
ros2 topic echo --help
```

La CLI está organizada por entidades:

```text
ros2
├── node
├── topic
├── service
├── action
├── interface
├── param
├── pkg
├── run
├── launch
├── bag
└── doctor
```

---


## 📝 Mini resumen del apartado 1

En este apartado se ha desarrollado **Estructura de la CLI**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **`ros2 <entidad> ...`:** la CLI se organiza alrededor de entidades como nodos, topics, services, actions, interfaces y parámetros.
- **`--help`:** debe utilizarse para descubrir la sintaxis real instalada, no memorizar comandos sin contexto.
- **Inspección antes de modificación:** primero conviene observar nombres, tipos y endpoints; después intervenir.
- **CLI como herramienta de aislamiento:** permite probar una parte del sistema sin depender de todos los nodos propios.

<a id="2-inspeccionar-nodos"></a>

# 2. Inspeccionar nodos

## 📚 Bibliografía y enlaces de interés

- [Understanding nodes](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html) — CLI de nodos.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 2

```mermaid
flowchart LR
    S2["2. Inspeccionar nodos"]
    S2 --> S2_1["Nombre"]
    S2 --> S2_2["Interfaces"]
    S2 --> S2_3["Callbacks"]
    S2 --> S2_4["Executor"]
```
```bash
ros2 node list
ros2 node info /nombre_nodo
```

`node info` permite descubrir publishers, subscriptions, services, actions y otras entidades asociadas al nodo.

---


## 📝 Mini resumen del apartado 2

En este apartado se ha desarrollado **Inspeccionar nodos**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="3-inspeccionar-topics"></a>

# 3. Inspeccionar topics

## 📚 Bibliografía y enlaces de interés

- [Understanding topics](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html) — CLI y funcionamiento de topics.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 3

```mermaid
flowchart LR
    S3["3. Inspeccionar topics"]
    S3 --> S3_1["Concepto"]
    S3 --> S3_2["Configuración"]
    S3 --> S3_3["Ejecución"]
    S3 --> S3_4["Verificación"]
```
```bash
ros2 topic list
ros2 topic list -t
ros2 topic type /topic
ros2 topic info /topic
ros2 topic info /topic -v
ros2 topic echo /topic
ros2 topic hz /topic
ros2 topic bw /topic
```

Publicar manualmente:

```bash
ros2 topic pub --once /topic paquete/msg/Tipo "{campo: valor}"
```

`-v` es especialmente útil para revisar QoS y endpoints.

---


## 📝 Mini resumen del apartado 3

En este apartado se ha desarrollado **Inspeccionar topics**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="4-inspeccionar-services"></a>

# 4. Inspeccionar services

## 📚 Bibliografía y enlaces de interés

- [Understanding services](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Services/Understanding-ROS2-Services.html) — CLI de servicios.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 4

```mermaid
flowchart LR
    S4["4. Inspeccionar services"]
    S4 --> S4_1["Concepto"]
    S4 --> S4_2["Configuración"]
    S4 --> S4_3["Ejecución"]
    S4 --> S4_4["Verificación"]
```
```bash
ros2 service list
ros2 service list -t
ros2 service type /servicio
ros2 service find paquete/srv/Tipo
ros2 service call /servicio paquete/srv/Tipo "{campo: valor}"
```

---


## 📝 Mini resumen del apartado 4

En este apartado se ha desarrollado **Inspeccionar services**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="5-inspeccionar-actions"></a>

# 5. Inspeccionar actions

## 📚 Bibliografía y enlaces de interés

- [Understanding actions](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html) — CLI de acciones.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 5

```mermaid
flowchart LR
    S5["5. Inspeccionar actions"]
    S5 --> S5_1["Concepto"]
    S5 --> S5_2["Configuración"]
    S5 --> S5_3["Ejecución"]
    S5 --> S5_4["Verificación"]
```
```bash
ros2 action list
ros2 action list -t
ros2 action info /accion
ros2 action type /accion
ros2 action send_goal --feedback /accion paquete/action/Tipo "{campo: valor}"
```

---


## 📝 Mini resumen del apartado 5

En este apartado se ha desarrollado **Inspeccionar actions**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="6-inspeccionar-interfaces"></a>

# 6. Inspeccionar interfaces

## 📚 Bibliografía y enlaces de interés

- [Custom interfaces tutorial](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html) — Herramientas `ros2 interface`.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 6

```mermaid
flowchart LR
    S6["6. Inspeccionar interfaces"]
    S6 --> S6_1["msg"]
    S6 --> S6_2["srv"]
    S6 --> S6_3["action"]
    S6 --> S6_4["rosidl"]
```
```bash
ros2 interface list
ros2 interface packages
ros2 interface package geometry_msgs
ros2 interface show geometry_msgs/msg/Twist
```

Antes de escribir una llamada manual a service/action conviene inspeccionar primero la interfaz.

---


## 📝 Mini resumen del apartado 6

En este apartado se ha desarrollado **Inspeccionar interfaces**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="7-inspeccionar-parametros"></a>

# 7. Inspeccionar parámetros

## 📚 Bibliografía y enlaces de interés

- [Understanding parameters](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html) — Comandos `ros2 param`.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 7

```mermaid
flowchart LR
    S7["7. Inspeccionar parámetros"]
    S7 --> S7_1["Declaración"]
    S7 --> S7_2["Lectura"]
    S7 --> S7_3["Cambio"]
    S7 --> S7_4["Persistencia"]
```
```bash
ros2 param list
ros2 param get /nodo parametro
ros2 param set /nodo parametro valor
ros2 param describe /nodo parametro
ros2 param dump /nodo
ros2 param load /nodo archivo.yaml
```

---


## 📝 Mini resumen del apartado 7

En este apartado se ha desarrollado **Inspeccionar parámetros**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="8-paquetes-ejecucion-y-launch"></a>

# 8. Paquetes, ejecución y Launch

## 📚 Bibliografía y enlaces de interés

- [Creating a package](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html) — Paquetes y `ros2 pkg`.
- [Launch](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html) — Ejecución de sistemas Launch.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 8

```mermaid
flowchart LR
    S8["8. Paquetes, ejecución y Launch"]
    S8 --> S8_1["package.xml"]
    S8 --> S8_2["Build type"]
    S8 --> S8_3["Código"]
    S8 --> S8_4["Recursos"]
```
```bash
ros2 pkg list
ros2 pkg prefix paquete_python
ros2 pkg executables paquete_python
ros2 run paquete_python python_node
ros2 launch paquete_python launch.launch.py
```

Ver argumentos Launch:

```bash
ros2 launch paquete_python launch.launch.py --show-args
```

---


## 📝 Mini resumen del apartado 8

En este apartado se ha desarrollado **Paquetes, ejecución y Launch**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **declarar:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **sustituir:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **aplicar:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **verificar:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="9-rqt-y-rqt-graph"></a>

# 9. RQt y `rqt_graph`

## 📚 Bibliografía y enlaces de interés

- [RQt](https://docs.ros.org/en/iron/Concepts/Intermediate/About-RQt.html) — Framework de herramientas gráficas Qt para ROS.
- [rqt_graph package](https://docs.ros.org/en/iron/p/rqt_graph/) — Visualización del grafo ROS.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 9

```mermaid
flowchart LR
    S9["9. RQt y `rqt_graph`"]
    S9 --> S9_1["Nodos"]
    S9 --> S9_2["Topics"]
    S9 --> S9_3["Services"]
    S9 --> S9_4["Actions"]
```
Abrir RQt:

```bash
rqt
```

Abrir directamente el grafo:

```bash
rqt_graph
```

Captura del proyecto:

<p align="center">
  <img width="996" alt="RQt Graph del repositorio" src="https://github.com/user-attachments/assets/c2f139df-55ad-4eb0-a505-39e850723642" />
</p>

`rqt_graph` es muy útil para verificar **topología**, pero no sustituye a `ros2 topic info -v` cuando el problema es de QoS o endpoints concretos.

> **TODO — imagen futura:** captura de la nueva demo completa con nombres y topics definitivos después de revisar el repositorio.

---


## 📝 Mini resumen del apartado 9

En este apartado se ha desarrollado **RQt y `rqt_graph`**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **grafo:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **plugins:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **observación:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **diagnóstico:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="10-ros2-doctor"></a>

# 10. `ros2 doctor`

## 📚 Bibliografía y enlaces de interés

- [Getting started with ros2doctor](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Getting-Started-With-Ros2doctor.html) — Diagnóstico de una instalación ROS 2.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 10

```mermaid
flowchart LR
    S10["10. `ros2 doctor`"]
    S10 --> S10_1["Concepto"]
    S10 --> S10_2["Configuración"]
    S10 --> S10_3["Ejecución"]
    S10 --> S10_4["Verificación"]
```
Chequeo:

```bash
ros2 doctor
```

Informe:

```bash
ros2 doctor --report
```

Puede detectar inconsistencias de distribución, plataforma, red, paquetes y configuración.

---


## 📝 Mini resumen del apartado 10

En este apartado se ha desarrollado **`ros2 doctor`**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **chequeos:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **report:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **entorno:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **red:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="11-rosbag2"></a>

# 11. `rosbag2`

## 📚 Bibliografía y enlaces de interés

- [Recording and playing back data](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html) — Tutorial básico de rosbag2.
- [rosbag2 repository](https://github.com/ros2/rosbag2) — Implementación y documentación del sistema de bags.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 11

```mermaid
flowchart LR
    S11["11. `rosbag2`"]
    S11 --> S11_1["Concepto"]
    S11 --> S11_2["Configuración"]
    S11 --> S11_3["Ejecución"]
    S11 --> S11_4["Verificación"]
```
Un bag guarda datos ROS para poder analizarlos o reproducirlos después. Es fundamental en robótica porque permite separar **captura de experimento** y **depuración/algoritmo**.

```mermaid
flowchart LR
    S["Sensores / Topics"] --> R["ros2 bag record"]
    R --> B["(Bag)"]
    B --> P["ros2 bag play"]
    P --> A["Algoritmo / visualización"]
```

Grabar topics:

```bash
ros2 bag record /nombre_topico
```

Grabar todos los topics:

```bash
ros2 bag record -a
```

Inspeccionar:

```bash
ros2 bag info <ruta_bag>
```

Reproducir:

```bash
ros2 bag play <ruta_bag>
```

> [!NOTE]
> El soporte exacto de algunas funciones de grabación de servicios evolucionó entre distribuciones. Esta wiki mantendrá los ejemplos básicos compatibles con Iron y no copiará opciones introducidas únicamente en versiones posteriores.

> **TODO — vídeo importante:** grabar el topic de la demo publisher/subscriber, detener los nodos y reproducir el bag mientras `ros2 topic echo` y `rqt_graph` muestran el sistema.

---


## 📝 Mini resumen del apartado 11

En este apartado se ha desarrollado **`rosbag2`**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **record:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **storage:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **play:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **reproducibilidad:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="12-discovery-ros-domain-id-y-diagnostico"></a>

# 12. Discovery, `ROS_DOMAIN_ID` y diagnóstico

## 📚 Bibliografía y enlaces de interés

- [The ROS_DOMAIN_ID](https://docs.ros.org/en/iron/Concepts/Intermediate/About-Domain-ID.html) — Separación de dominios DDS/ROS 2.
- [Working with multiple RMW implementations](https://docs.ros.org/en/iron/How-To-Guides/Working-with-multiple-RMW-implementations.html) — Selección de middleware.


- [ROS 2 Documentation — Iron](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 12

```mermaid
flowchart LR
    S12["12. Discovery, `ROS_DOMAIN_ID` y diagnóstico"]
    S12 --> S12_1["Concepto"]
    S12 --> S12_2["Configuración"]
    S12 --> S12_3["Ejecución"]
    S12 --> S12_4["Verificación"]
```
Dos procesos ROS 2 solo se descubrirán si su configuración de middleware/red es compatible. `ROS_DOMAIN_ID` permite separar grupos lógicos.

```bash
export ROS_DOMAIN_ID=10
```

Comprobar:

```bash
printenv ROS_DOMAIN_ID
printenv RMW_IMPLEMENTATION
```

> **Concepto de Linux:** `export` y variables de entorno se estudian en [Linux](https://github.com/IvanCS-Chenfu/Programacion/wiki/Linux). Aquí interesa su efecto sobre ROS 2.

---


## 📝 Mini resumen del apartado 12

En este apartado se ha desarrollado **Discovery, `ROS_DOMAIN_ID` y diagnóstico**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **domain:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **RMW:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **red:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **participantes:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="13-flujo-de-depuracion-recomendado"></a>

# 13. Flujo de depuración recomendado

## 📚 Bibliografía y enlaces de interés

- [ROS 2 CLI tutorials](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html) — Conjunto de herramientas de introspección.


- [ROS 2 Tutorials — Iron](https://docs.ros.org/en/iron/Tutorials.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.
- [ROS 2 Concepts / referencia complementaria](https://docs.ros.org/en/iron/index.html) — Referencia oficial/complementaria para situar este apartado en ROS 2 Iron.

## 🧠 Mapa del apartado 13

```mermaid
flowchart LR
    S13["13. Flujo de depuración recomendado"]
    S13 --> S13_1["Concepto"]
    S13 --> S13_2["Configuración"]
    S13 --> S13_3["Ejecución"]
    S13 --> S13_4["Verificación"]
```
Cuando “ROS 2 no funciona”, evitar cambiar código al azar. Seguir capas:

```text
1. ¿Está el proceso vivo?
          ↓
2. ¿Aparece el nodo?
          ↓
3. ¿Existe la entidad? topic/service/action
          ↓
4. ¿Coincide la interfaz?
          ↓
5. ¿Hay endpoints esperados?
          ↓
6. ¿QoS es compatible?
          ↓
7. ¿Llegan datos / request / feedback?
          ↓
8. ¿El callback ejecuta la lógica esperada?
```

Comandos típicos:

```bash
ros2 node list
ros2 node info /nodo
ros2 topic list -t
ros2 topic info /topic -v
ros2 topic echo /topic
ros2 doctor --report
rqt_graph
```

---

<a id="continuacion"></a>

---

## 📝 Mini resumen del apartado 13

En este apartado se ha desarrollado **Flujo de depuración recomendado**. Antes de continuar, el lector debería poder explicar su propósito y reconocer los siguientes puntos:

- **Qué representa:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se configura:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se utiliza:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.
- **Cómo se verifica:** forma parte de los elementos que deben entenderse y comprobarse en este apartado.

<a id="playbook-diagnostico"></a>


# 14. Playbook de diagnóstico reproducible

## 📚 Bibliografía y enlaces de interés

- [ROS 2 CLI tools](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html)
- [ros2doctor](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Getting-Started-With-Ros2doctor.html)
- [QoS settings](https://docs.ros.org/en/iron/Concepts/Intermediate/About-Quality-of-Service-Settings.html)

## 🧠 Mapa del apartado 14

```mermaid
flowchart LR
    P["Problema"] --> ENV["Entorno"] --> GRAPH["Grafo"] --> TYPE["Tipo"] --> QOS["QoS"] --> CB["Callbacks"] --> APP["Lógica"]
```

Cuando un sistema no funciona, evita saltar directamente al código. Recorre una secuencia observable:

```bash
printenv ROS_DISTRO
printenv ROS_DOMAIN_ID
ros2 node list
ros2 topic list -t
ros2 service list -t
ros2 action list -t
ros2 doctor --report
```

Después profundiza solo en la entidad afectada:

```bash
ros2 node info /nodo
ros2 topic info -v /topic
ros2 interface show paquete/msg/Tipo
```

### Hipótesis por capas

| Capa | Pregunta |
|---|---|
| Entorno | ¿Estoy en Iron y he hecho `source` del workspace correcto? |
| Discovery | ¿Los nodos se ven? ¿Mismo domain/RMW/red? |
| Grafo | ¿Existe la entidad con el nombre/FQN esperado? |
| Contrato | ¿El tipo e interfaz son los correctos? |
| QoS | ¿Los endpoints son compatibles? |
| Executor | ¿Se están procesando callbacks? |
| Aplicación | ¿La lógica interna hace lo que creo? |

Esta metodología evita confundir un problema de red con un bug de callback, o un namespace incorrecto con un error de serialización.

## 📝 Mini resumen del apartado 14

La herramienta más importante no es un comando concreto, sino el orden en que reduces hipótesis.

## ➡️ Siguiente lectura recomendada

### [9. TF2 →](https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2)

> [9. TF2](https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2)

---

[⬅️ Página anterior](https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch)  
[⬆️ Volver al índice](#indice)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
