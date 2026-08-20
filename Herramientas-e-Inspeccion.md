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
9. [RQt y rqt_graph](#9-rqt-y-rqt-graph)
10. [ros2 doctor](#10-ros2-doctor)
11. [rosbag2](#11-rosbag2)
12. [Discovery, ROS_DOMAIN_ID y diagnóstico](#12-discovery-ros-domain-id-y-diagnostico)
13. [Flujo de depuración recomendado](#13-flujo-de-depuracion-recomendado)

---

<a id="1-estructura-de-la-cli"></a>

# 1. Estructura de la CLI

## Bibliografía y enlaces de interés

- [ROS 2 command line tools](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html) — Tutoriales oficiales de la CLI.
- [ros2cli](https://github.com/ros2/ros2cli) — Implementación de la CLI ROS 2.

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

<a id="2-inspeccionar-nodos"></a>

# 2. Inspeccionar nodos

## Bibliografía y enlaces de interés

- [Understanding nodes](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Nodes/Understanding-ROS2-Nodes.html) — CLI de nodos.

```bash
ros2 node list
ros2 node info /nombre_nodo
```

`node info` permite descubrir publishers, subscriptions, services, actions y otras entidades asociadas al nodo.

---

<a id="3-inspeccionar-topics"></a>

# 3. Inspeccionar topics

## Bibliografía y enlaces de interés

- [Understanding topics](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Topics/Understanding-ROS2-Topics.html) — CLI y funcionamiento de topics.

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

<a id="4-inspeccionar-services"></a>

# 4. Inspeccionar services

## Bibliografía y enlaces de interés

- [Understanding services](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Services/Understanding-ROS2-Services.html) — CLI de servicios.

```bash
ros2 service list
ros2 service list -t
ros2 service type /servicio
ros2 service find paquete/srv/Tipo
ros2 service call /servicio paquete/srv/Tipo "{campo: valor}"
```

---

<a id="5-inspeccionar-actions"></a>

# 5. Inspeccionar actions

## Bibliografía y enlaces de interés

- [Understanding actions](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Actions/Understanding-ROS2-Actions.html) — CLI de acciones.

```bash
ros2 action list
ros2 action list -t
ros2 action info /accion
ros2 action type /accion
ros2 action send_goal --feedback /accion paquete/action/Tipo "{campo: valor}"
```

---

<a id="6-inspeccionar-interfaces"></a>

# 6. Inspeccionar interfaces

## Bibliografía y enlaces de interés

- [Custom interfaces tutorial](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Custom-ROS2-Interfaces.html) — Herramientas `ros2 interface`.

```bash
ros2 interface list
ros2 interface packages
ros2 interface package geometry_msgs
ros2 interface show geometry_msgs/msg/Twist
```

Antes de escribir una llamada manual a service/action conviene inspeccionar primero la interfaz.

---

<a id="7-inspeccionar-parametros"></a>

# 7. Inspeccionar parámetros

## Bibliografía y enlaces de interés

- [Understanding parameters](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Understanding-ROS2-Parameters/Understanding-ROS2-Parameters.html) — Comandos `ros2 param`.

```bash
ros2 param list
ros2 param get /nodo parametro
ros2 param set /nodo parametro valor
ros2 param describe /nodo parametro
ros2 param dump /nodo
ros2 param load /nodo archivo.yaml
```

---

<a id="8-paquetes-ejecucion-y-launch"></a>

# 8. Paquetes, ejecución y Launch

## Bibliografía y enlaces de interés

- [Creating a package](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Creating-Your-First-ROS2-Package.html) — Paquetes y `ros2 pkg`.
- [Launch](https://docs.ros.org/en/iron/Concepts/Basic/About-Launch.html) — Ejecución de sistemas Launch.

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

<a id="9-rqt-y-rqt-graph"></a>

# 9. RQt y `rqt_graph`

## Bibliografía y enlaces de interés

- [RQt](https://docs.ros.org/en/iron/Concepts/Intermediate/About-RQt.html) — Framework de herramientas gráficas Qt para ROS.
- [rqt_graph package](https://docs.ros.org/en/iron/p/rqt_graph/) — Visualización del grafo ROS.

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

<a id="10-ros2-doctor"></a>

# 10. `ros2 doctor`

## Bibliografía y enlaces de interés

- [Getting started with ros2doctor](https://docs.ros.org/en/iron/Tutorials/Beginner-Client-Libraries/Getting-Started-With-Ros2doctor.html) — Diagnóstico de una instalación ROS 2.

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

<a id="11-rosbag2"></a>

# 11. `rosbag2`

## Bibliografía y enlaces de interés

- [Recording and playing back data](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools/Recording-And-Playing-Back-Data/Recording-And-Playing-Back-Data.html) — Tutorial básico de rosbag2.
- [rosbag2 repository](https://github.com/ros2/rosbag2) — Implementación y documentación del sistema de bags.

Un bag guarda datos ROS para poder analizarlos o reproducirlos después. Es fundamental en robótica porque permite separar **captura de experimento** y **depuración/algoritmo**.

```mermaid
flowchart LR
    S[Sensores / Topics] --> R[ros2 bag record]
    R --> B[(Bag)]
    B --> P[ros2 bag play]
    P --> A[Algoritmo / visualización]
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

<a id="12-discovery-ros-domain-id-y-diagnostico"></a>

# 12. Discovery, `ROS_DOMAIN_ID` y diagnóstico

## Bibliografía y enlaces de interés

- [The ROS_DOMAIN_ID](https://docs.ros.org/en/iron/Concepts/Intermediate/About-Domain-ID.html) — Separación de dominios DDS/ROS 2.
- [Working with multiple RMW implementations](https://docs.ros.org/en/iron/How-To-Guides/Working-with-multiple-RMW-implementations.html) — Selección de middleware.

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

<a id="13-flujo-de-depuracion-recomendado"></a>

# 13. Flujo de depuración recomendado

## Bibliografía y enlaces de interés

- [ROS 2 CLI tutorials](https://docs.ros.org/en/iron/Tutorials/Beginner-CLI-Tools.html) — Conjunto de herramientas de introspección.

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

## ➡️ Continuación de la hoja

### [9. TF2 →](https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2)

> **Siguiente lectura recomendada:**  
> [9. TF2](https://github.com/IvanCS-Chenfu/ROS2/wiki/TF2)

---

[⬅️ Página anterior](https://github.com/IvanCS-Chenfu/ROS2/wiki/Archivo-Launch)  
[⬆️ Volver al índice](#indice)  
[🏠 Volver a ROS 2](https://github.com/IvanCS-Chenfu/ROS2/wiki)
